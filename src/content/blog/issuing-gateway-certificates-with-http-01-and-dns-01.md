---
title: "HTTP-01 vs DNS-01: Issue Gateway TLS Certificates Before an EKS Cutover"
description: "Compare ACME HTTP-01 and DNS-01 for Envoy Gateway, issue wildcard certificates with Route 53, and verify trusted TLS on a new NLB before moving application traffic."
pubDate: "2026-11-30T15:32:11Z"
updatedDate: "2026-12-24"
heroImage: "../../assets/issuing-gateway-certificates-with-http-01-and-dns-01-cover.png"
heroImageAlt: "ACME HTTP-01 validates through a public HTTP endpoint, while DNS-01 validates a Route 53 TXT record; cert-manager stores the issued certificate in a TLS Secret."
tags: ["kubernetes", "aws", "security", "devops"]
devtoId: 5152962
---

How do you prepare a trusted TLS certificate for a replacement Gateway while public DNS still points to an old load balancer? Certificate validation introduces an important ordering dependency during an ingress migration. HTTP-01 follows the public hostname to the current HTTP listener, whereas DNS-01 validates a TXT record independently of the application's existing DNS target.

**Quick answer:** Use DNS-01 for a wildcard certificate or when application DNS must stay on the old load balancer during issuance. Use HTTP-01 for a hostname that can reach the public solver on port 80. Bind the issued Secret to the new Gateway and test with `curl --connect-to` before moving traffic. [Jump to the configuration](#dns-01-with-route-53).

In an EKS migration, we used Route 53 to issue a shared wildcard certificate for Envoy Gateway before moving application DNS. This article compares both ACME challenges, provides staging examples, and explains how to verify the certificate and the new traffic path before cutover.

The EKS case study uses anonymized hostnames under `example.com`. The configuration and commands below illustrate the workflow. Substitute a domain you control before requesting any certificate.

**Contents**

- [Where validation and TLS termination happen](#where-validation-and-tls-termination-happen)
- [HTTP-01 through Envoy Gateway](#http-01-through-envoy-gateway)
- [DNS-01 with Route 53](#dns-01-with-route-53)
- [Request the shared wildcard certificate](#request-the-shared-wildcard-certificate)
- [Bind the wildcard certificate to Envoy Gateway](#bind-the-wildcard-certificate-to-envoy-gateway)
- [Verify the certificate before moving traffic](#verify-the-certificate-before-moving-traffic)
- [Keep renewal working after cutover](#keep-renewal-working-after-cutover)
- [Key takeaways](#key-takeaways)

## Where validation and TLS termination happen

![HTTP-01 validates through a public HTTP listener and temporary solver; DNS-01 validates a public Route 53 TXT record before cert-manager writes the TLS Secret.](../../assets/issuing-gateway-certificates-with-http-01-and-dns-01-1.png)

In the migration, an AWS Network Load Balancer forwarded TCP connections to Envoy. Envoy terminated TLS and then routed HTTP requests to application Services. On the Kubernetes side, a cert-manager `Certificate` requested DNS names through an ACME issuer. Once the certificate authority validated those names and issued the certificate, cert-manager stored the signed certificate and private key in a Kubernetes TLS Secret. The Gateway's HTTPS listener referenced that Secret. This arrangement gives cert-manager responsibility for issuance and renewal and gives Envoy responsibility for the certificate presented to a client. [cert-manager Certificate resource](https://cert-manager.io/docs/usage/certificate/) · [Gateway API TLS configuration](https://gateway-api.sigs.k8s.io/guides/user-guides/tls/).

ACME provides two ways to prove control in this setup. With HTTP-01, the certificate authority fetches a token-specific response from `http://<hostname>/.well-known/acme-challenge/<token>`, starting on port 80. This fits an individual hostname that already reaches a public HTTP listener. With DNS-01, the authority looks for a TXT record at an `_acme-challenge` name. This fits both individual names and wildcards, and it lets the hostname's application records keep serving the previous endpoint during issuance. A DNS provider API allows cert-manager to present and remove the temporary record automatically. [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/).

## HTTP-01 through Envoy Gateway

This complete staging example creates a separate Gateway on EKS to demonstrate issuance without modifying the migration's `default/eg-nlb`. It assumes Gateway API CRDs, Envoy Gateway, AWS Load Balancer Controller, and cert-manager are installed. Enable Gateway API support in cert-manager with the Helm setting `config.gatewayAPI.enabled=true`. Restart the cert-manager controller if the Gateway API CRDs were installed after it started. The EnvoyProxy settings request a public NLB with IP targets, so applying the example can provision a billable AWS resource. [cert-manager HTTP-01 Gateway API solver](https://cert-manager.io/docs/configuration/acme/http01/#configuring-the-http-01-gateway-api-solver) · [Envoy Gateway quickstart](https://gateway.envoyproxy.io/docs/tasks/quickstart/) · [AWS Load Balancer Controller NLB guide](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/service/nlb/).

Save the following as `http01-example.yaml`. Replace both occurrences of `http01.example.com` with a non-wildcard hostname in a public domain you control. For a new Gateway, apply the documents through the Gateway first, point public DNS at its assigned NLB hostname, and verify that port 80 is reachable. Then apply the entire file to start issuance. If reusing an existing Gateway, keep its current listeners and infrastructure configuration, and update the issuer's parent reference to the actual port 80 listener. [Let's Encrypt HTTP-01 validation](https://letsencrypt.org/docs/challenge-types/#http-01-challenge).

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: http01-demo
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: http01-envoy
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: http01-nlb
  namespace: http01-demo
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyService:
        type: LoadBalancer
        loadBalancerClass: service.k8s.aws/nlb
        annotations:
          service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
          service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: http01-gateway
  namespace: http01-demo
spec:
  gatewayClassName: http01-envoy
  infrastructure:
    parametersRef:
      group: gateway.envoyproxy.io
      kind: EnvoyProxy
      name: http01-nlb
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      hostname: http01.example.com
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: letsencrypt-http01-staging
  namespace: http01-demo
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-http01-staging-account
    solvers:
      - http01:
          gatewayHTTPRoute:
            serviceType: ClusterIP
            parentRefs:
              - group: gateway.networking.k8s.io
                kind: Gateway
                name: http01-gateway
                namespace: http01-demo
                sectionName: http
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: http01-demo-tls
  namespace: http01-demo
spec:
  secretName: http01-demo-tls
  issuerRef:
    group: cert-manager.io
    kind: Issuer
    name: letsencrypt-http01-staging
  dnsNames:
    - http01.example.com
```

The Certificate and listener share a namespace, so `allowedRoutes.namespaces.from: Same` admits the temporary solver route. cert-manager creates and cleans up the solver Pod, ClusterIP Service, and HTTPRoute. The issuer's account Secret holds the ACME account key. The separate `http01-demo-tls` Secret holds the issued certificate and its private key. After issuance, add a port 443 HTTPS listener in the same namespace with `tls.mode: Terminate` and a `certificateRefs` entry naming `http01-demo-tls`. Keep port 80 available for renewal. Staging certificates are for testing issuance and require the staging trust roots for client-side verification. [cert-manager Certificate resource](https://cert-manager.io/docs/usage/certificate/) · [Gateway API TLS configuration](https://gateway-api.sigs.k8s.io/guides/user-guides/tls/) · [Let's Encrypt staging environment](https://letsencrypt.org/docs/staging-environment/).

```bash
kubectl -n http01-demo get gateway http01-gateway
kubectl -n http01-demo wait --for=condition=Ready \
  certificate/http01-demo-tls --timeout=10m
```

Finally, verify that public DNS for the requested name leads to the entry point that serves the solver route. During a parallel cutover, a hostname can resolve perfectly and still point to the old load balancer. In that situation, a public challenge request goes to the old proxy, even if the new Gateway accepts the route and the solver Pod is healthy. Check the DNS answer, the listener's reachability on port 80, and the exact response body. Keep redirects and authentication rules in mind when examining what a public request actually receives. [Let's Encrypt HTTP-01 validation](https://letsencrypt.org/docs/challenge-types/#http-01-challenge) · [cert-manager ACME troubleshooting](https://cert-manager.io/docs/troubleshooting/acme/).

While the challenge is pending, use `kubectl describe challenge -n <namespace> <name>` to find its token and reported failure reason. Check the temporary route's parent status for the expected Gateway and listener, including whether the route was accepted. From outside the cluster, request the full challenge URL with the reported token and compare the body with the challenge's expected key authorization. If the request times out, start with the public listener and network path. If it returns the application's page or a 404, check which proxy answered and whether the solver route matched. The temporary resources are easiest to inspect while issuance is still pending. [cert-manager ACME troubleshooting](https://cert-manager.io/docs/troubleshooting/acme/).

## DNS-01 with Route 53

In the migration, a `ClusterIssuer` referenced AWS credentials stored in a Kubernetes Secret. A dedicated DNS-01 issuer handled the shared wildcard certificate. A second issuer used a DNS zone selector to choose the Route 53 solver for matching names, with an HTTP-01 solver available for eligible unmatched names. Solver selection happens for each identifier. Once cert-manager selects DNS-01, an unsuccessful DNS challenge stays on that validation path. The HTTP solver is a choice for an eligible name at selection time.

This complete staging example models the dedicated wildcard issuer. It assumes cert-manager is installed and both challenge records belong to the same public Route 53 hosted zone. Replace the example domain, hosted zone ID, and credential placeholders before use. The AWS credentials need permission to read records and change the required TXT records in that zone, and to check the status of Route 53 changes. With an explicit `hostedZoneID`, the solver can skip hosted-zone discovery. If `eu.api.example.com` has a separately delegated public hosted zone, add a second solver with its own `dnsZones` selector and hosted zone ID so its challenge goes to the correct zone. [cert-manager Route 53 permissions and configuration](https://cert-manager.io/docs/configuration/acme/dns01/route53/) · [cert-manager solver selection](https://cert-manager.io/docs/configuration/acme/#adding-multiple-solver-types).

Save the manifests as `dns01-example.yaml`. The Secret uses placeholders to show the required keys. Populate it through your normal secret delivery workflow and keep real credentials out of source control. The credentials Secret belongs in the cluster resource namespace, which defaults to `cert-manager`. The resulting TLS Secret belongs in the Certificate's namespace, `default` in this example, where the migration Gateway can reference it. [cert-manager ClusterIssuer namespace](https://cert-manager.io/docs/configuration/#cluster-resource-namespace) · [cert-manager Certificate resource](https://cert-manager.io/docs/usage/certificate/).

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: route53-dns01-demo-credentials
  namespace: cert-manager
type: Opaque
stringData:
  access-key-id: "REPLACE_WITH_AWS_ACCESS_KEY_ID"
  secret-access-key: "REPLACE_WITH_AWS_SECRET_ACCESS_KEY"
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-route53-dns01-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-route53-dns01-staging-account
    solvers:
      - selector:
          dnsZones:
            - example.com
        dns01:
          route53:
            region: eu-west-2
            hostedZoneID: "REPLACE_WITH_PUBLIC_HOSTED_ZONE_ID"
            accessKeyIDSecretRef:
              name: route53-dns01-demo-credentials
              key: access-key-id
            secretAccessKeySecretRef:
              name: route53-dns01-demo-credentials
              key: secret-access-key
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: route53-dns01-demo-wildcards
  namespace: default
spec:
  secretName: route53-dns01-demo-tls
  issuerRef:
    group: cert-manager.io
    kind: ClusterIssuer
    name: letsencrypt-route53-dns01-staging
  dnsNames:
    - "*.example.com"
    - "*.eu.api.example.com"
```

Apply the manifests and wait for the issuer and certificate to become ready. cert-manager creates the ACME account Secret and writes the signed certificate and its private key to `route53-dns01-demo-tls`. DNS-01 validates the public TXT records, so application DNS can stay pointed at the old entry point and the new Gateway needs no port 80 listener for this solver. Use the staging certificate to rehearse issuance. For publicly trusted TLS, create a production issuer with a separate account Secret and issue into a new TLS Secret before updating the Gateway listener. [Let's Encrypt DNS-01 validation](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) · [Let's Encrypt staging environment](https://letsencrypt.org/docs/staging-environment/).

```bash
kubectl apply -f dns01-example.yaml
kubectl wait --for=condition=Ready \
  clusterissuer/letsencrypt-route53-dns01-staging --timeout=5m
kubectl -n default wait --for=condition=Ready \
  certificate/route53-dns01-demo-wildcards --timeout=10m
kubectl -n default get secret route53-dns01-demo-tls
```

In this example, the wildcard identifiers `*.example.com` and `*.eu.api.example.com` produce challenge lookups under `_acme-challenge.example.com` and `_acme-challenge.eu.api.example.com`, respectively. During a pending challenge, query an authoritative nameserver directly and compare the published TXT value with the expected value shown on the Challenge. After validation, cert-manager cleans up the temporary record, so an empty answer after successful issuance is expected. [Let's Encrypt DNS-01 validation](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) · [cert-manager ACME troubleshooting](https://cert-manager.io/docs/troubleshooting/acme/).

```bash
dig @"${AUTHORITATIVE_NS}" TXT _acme-challenge.example.com
dig @"${EU_AUTHORITATIVE_NS}" TXT _acme-challenge.eu.api.example.com
```

If the TXT record is absent, inspect the Challenge events for an access error and check the public delegation. A successful write to a private or incorrectly selected hosted zone can still leave the public answer empty. If authoritative servers return the expected value while cert-manager reports a pending DNS self-check, compare the response from the recursive resolvers cert-manager uses and look for caching or split-horizon DNS. Check the first failing resource in the `Certificate`, `CertificateRequest`, `Order`, and `Challenge` chain before opening another issuance attempt. [cert-manager DNS-01 self-check](https://cert-manager.io/docs/configuration/acme/dns01/#setting-nameservers-for-dns01-self-check) · [cert-manager ACME troubleshooting](https://cert-manager.io/docs/troubleshooting/acme/).

## Request the shared wildcard certificate

We requested two Subject Alternative Names on the shared certificate. The first, `*.example.com`, covers `dashboard.example.com`. The second, `*.eu.api.example.com`, covers `adapter.eu.api.example.com`. A certificate wildcard matches one hostname label, so the deeper name requires its own wildcard. If clients also use the zone apex, request that exact name as an additional SAN. DNS-01 let us prepare both wildcards while the application records still pointed at the old entry point. [RFC 9525 service identity and wildcard matching](https://www.rfc-editor.org/rfc/rfc9525.html#section-6.3).

This illustrative resource uses the dedicated DNS-01 issuer. The Secret and Gateway share a namespace in the example, so the listener can reference the Secret by name.

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: shared-gateway-wildcard
  namespace: default
spec:
  secretName: shared-gateway-tls
  issuerRef:
    kind: ClusterIssuer
    name: route53-wildcard
  dnsNames:
    - "*.example.com"
    - "*.eu.api.example.com"
```

## Bind the wildcard certificate to Envoy Gateway

After the Certificate is ready, both HTTPS listeners can reference the same Secret because it contains both wildcard SANs. Merge these entries into `spec.listeners` on `default/eg-nlb`. Keep the existing listener named `https` for routes that already select it, and copy the appropriate `allowedRoutes` policy to any new listener. Attach the exact application hostnames through HTTPRoutes whose `parentRefs.sectionName` selects the corresponding listener. [Gateway API wildcard TLS listeners](https://gateway-api.sigs.k8s.io/guides/user-guides/tls/#wildcard-tls-listeners).

```yaml
# Merge into default/eg-nlb
spec:
  listeners:
    - name: https
      hostname: "*.example.com"
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: shared-gateway-tls
    - name: https-eu-api
      hostname: "*.eu.api.example.com"
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: shared-gateway-tls
```

This example uses the Secret from the preceding Certificate. If you ran the DNS-01 staging example, it writes `route53-dns01-demo-tls`. Use the publicly trusted certificate Secret for production traffic.

## Verify the certificate before moving traffic

On each HTTPS listener that serves these names, configure TLS termination and set `certificateRefs` to the Secret produced by the Certificate. Wait for `Ready=True` on the Certificate and check the Gateway's listener status for unresolved references. The client-side test comes next. Set `NEW_NLB_HOSTNAME` to the new load balancer's assigned hostname and make a request using the real application hostname in the URL. curl makes the TCP connection to the new NLB while preserving the application's hostname for Server Name Indication (SNI), certificate verification, and HTTP routing. [Gateway API TLS configuration](https://gateway-api.sigs.k8s.io/guides/user-guides/tls/) · [curl `--connect-to` reference](https://curl.se/docs/manpage.html#--connect-to).

```bash
kubectl -n default wait --for=condition=Ready \
  certificate/shared-gateway-wildcard --timeout=5m
curl --fail-with-body --show-error \
  --connect-to "dashboard.example.com:443:${NEW_NLB_HOSTNAME}:443" \
  https://dashboard.example.com/
```

Repeat with a representative hostname for each wildcard and choose a path with a known response. A certificate mismatch calls for checking the presented names, the selected listener, and its Secret reference. An unexpected HTTP status after a successful handshake calls for checking the attached route and upstream behavior. After cutover, repeat the request through ordinary public DNS so it follows the same path as clients.

Plan the verification around the migration's rollback path. Before updating application DNS, capture the response from the old endpoint and compare it with the forced connection to the new NLB. Use a read-only route whose behavior you can recognize, such as a health endpoint or a known login page. Check for the expected response as well as a valid certificate. A distinctive, expected application response provides evidence that the new path handled the hostname through TLS termination and reached the intended route. If the HTTPS request reaches the wrong route, fixing its listener attachment before the DNS change keeps the old endpoint available to customers throughout the repair.

A shared certificate also needs a clear owner. Record the issuer, owning namespace, Secret name, listener references, and supported hostnames next to the Gateway configuration. When adding a new hostname, review both the listener's hostname scope and the certificate's SANs. A route may match a proposed hostname even when the certificate fails client verification for that name. This is especially easy to miss when a new service introduces another level of subdomain.

## Keep renewal working after cutover

For future deployments on EKS, a workload IAM role can supply short-lived AWS credentials to cert-manager. Scope Route 53 permissions to the relevant public hosted zone and challenge record changes. Limit who can read the TLS Secret, and decide who can request certificates from the shared wildcard issuer. A wildcard private key can serve every matching hostname, so its access and ownership deserve review alongside the list of SANs. Rehearse new solver configurations against the CA's staging environment before requesting a production certificate. [cert-manager Route 53 credentials](https://cert-manager.io/docs/configuration/acme/dns01/route53/#credentials) · [Let's Encrypt staging environment](https://letsencrypt.org/docs/staging-environment/).

Track both cert-manager's renewal state and certificate expiration at the public listener. A change to DNS delegation, IAM permissions, listener policy, or public port 80 can break renewal long after initial issuance. Before retiring an old ingress, verify that the replacement solvers can complete validation with the intended routing and DNS configuration. Test a representative client connection after renewal as well. Issuance, Secret updates, and the certificate Envoy serves are independently observable, and checking all three shows where to investigate if a future renewal appears to stall. [cert-manager Certificate renewal](https://cert-manager.io/docs/usage/certificate/#reissuance-triggered-by-expiry-renewal).

## Key takeaways

- HTTP-01 is useful when the public hostname already reaches an appropriate HTTP solver; DNS-01 supports wildcard certificates and issuance before application DNS cutover.
- A Ready Certificate and a valid certificate served by the intended Gateway listener are separate verification steps.
- Plan renewal and rollback around your actual solver, DNS delegation, listener configuration, and certificate ownership.
