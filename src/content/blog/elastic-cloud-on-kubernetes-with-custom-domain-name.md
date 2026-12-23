---
title: "Custom HTTPS Domains for Elasticsearch and Kibana on Kubernetes (ECK)"
description: "Configure custom DNS names and publicly trusted TLS for ECK-managed Elasticsearch and Kibana, while retaining the operator-managed HTTPS connections to the backends."
pubDate: "2024-12-03T14:57:12Z"
updatedDate: "2026-12-24"
heroImage: "../../assets/elastic-cloud-on-kubernetes-with-custom-domain-name-cover.png"
heroImageAlt: "Clients connect through HTTPS to an ingress using a cert-manager certificate, then the ingress verifies HTTPS connections to ECK-managed Elasticsearch and Kibana."
tags: ["kubernetes", "elasticsearch", "security", "devops"]
devtoId: 2133880
---

How do you access Elasticsearch and Kibana on Kubernetes through your own HTTPS domains? Elastic Cloud on Kubernetes (ECK) already handles certificates for its internal HTTP endpoints, but external clients also need to resolve public hostnames and trust the certificate presented by the ingress.

**Quick answer:** Use a cert-manager Certificate for `es.example.com` and `kb.example.com` at the ingress. Keep ECK HTTP TLS enabled, configure HTTPS upstream connections with the correct CA and internal Service hostname, and verify authenticated application access. [Jump to the configuration](#3-route-https-to-the-eck-backends).

This guide connects custom DNS, cert-manager, and an HTTPS ingress to an ECK cluster. It also explains why the public-facing TLS certificate and the operator-managed upstream certificates have different responsibilities.

The original setup used ECK 2.15.0, Elastic Stack 8.16.1, cert-manager 1.16.2, and ingress-nginx in December 2024. The example below documents that existing deployment pattern. For a new deployment, choose currently supported ECK and cert-manager versions and a maintained ingress or Gateway API controller. Ingress NGINX was retired in March 2026; its annotations below are specific to existing installations. [Kubernetes project statement](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/)

**Contents**

- [Architecture and prerequisites](#architecture-and-prerequisites)
- [1. Configure DNS and a cert-manager issuer](#1-configure-dns-and-a-cert-manager-issuer)
- [2. Deploy Elasticsearch and Kibana](#2-deploy-elasticsearch-and-kibana)
- [3. Route HTTPS to the ECK backends](#3-route-https-to-the-eck-backends)
- [4. Verify the public and upstream connections](#4-verify-the-public-and-upstream-connections)
- [Troubleshooting](#troubleshooting)
- [Key takeaways](#key-takeaways)

## Architecture and prerequisites

```mermaid
flowchart LR
    C[Client] -->|HTTPS es.example.com or kb.example.com| I[Ingress controller]
    CM[cert-manager] -->|Public TLS Secret| I
    I -->|Verified HTTPS| ES[Elasticsearch Service :9200]
    I -->|Verified HTTPS| KB[Kibana Service :5601]
    ECK[ECK operator] -->|HTTP certificates and CA| ES
    ECK -->|HTTP certificates and CA| KB
    KB -->|Managed Elasticsearch connection| ES
```

You need:

- A domain you control and access to its DNS records.
- An existing ingress controller reachable on ports 80 and 443 for HTTP-01 validation and HTTPS.
- A Kubernetes cluster with cert-manager and ECK installed.
- An authentication and network access policy appropriate for Elasticsearch and Kibana.

The example uses `es.example.com` and `kb.example.com`, with all Elastic resources in the `default` namespace. Replace the hostnames, namespace and ingress class to match your environment.

## 1. Configure DNS and a cert-manager issuer

Find the ingress load balancer's public address. In the original setup, this was exposed by a Service in the `ingress-nginx` namespace.

```bash
kubectl -n ingress-nginx get svc
```

Create an A record if the address is an IP, or a CNAME if the provider returns a DNS name. Point both hostnames to the ingress controller, and verify that public DNS resolves them.

Configure an ACME ClusterIssuer. Replace the email and ingress class. For initial testing, use the Let's Encrypt staging endpoint and a separate issuer name and account Secret; switch to production after successful validation.

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

Create one explicit Certificate for the two public hostnames. The cert-manager controller obtains the certificate and writes the TLS Secret used by the ingress. Both names must be publicly reachable by their HTTP-01 solver during validation.

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: eck-edge-tls
  namespace: default
spec:
  secretName: eck-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - es.example.com
    - kb.example.com
```

## 2. Deploy Elasticsearch and Kibana

For an existing ECK installation, apply the following resources using versions compatible with your operator. The version fields reflect the original 2024 setup. Consult the current [ECK installation documentation](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/install) before installing or upgrading the operator.

ECK enables HTTPS for both applications by default. Keep those internal certificates so Kibana can continue connecting securely to Elasticsearch through its Kubernetes Service DNS name.

```yaml
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: quickstart
  namespace: default
spec:
  version: 8.16.1
  nodeSets:
    - name: default
      count: 3
      config:
        node.store.allow_mmap: false
---
apiVersion: kibana.k8s.elastic.co/v1
kind: Kibana
metadata:
  name: quickstart
  namespace: default
spec:
  version: 8.16.1
  count: 1
  elasticsearchRef:
    name: quickstart
```

The public edge certificate contains the external names, while ECK-managed HTTP certificates identify the Kubernetes Services. If you need a custom certificate directly in ECK, set `spec.http.tls.certificate.secretName` to a Secret with the appropriate certificate, private key and CA chain. Its SANs must cover the internal names used by clients including Kibana. Public ACME certificates cannot cover private `.svc` names. Setting `selfSignedCertificate.disabled: true` disables HTTP TLS when no custom certificate is configured, so leave the default TLS enabled for this ingress pattern. [Elastic HTTP certificate documentation](https://www.elastic.co/docs/deploy-manage/security/k8s-https-settings)

## 3. Route HTTPS to the ECK backends

There are two TLS connections to consider. External clients verify the public TLS certificate on the ingress. The ingress then connects to each ECK Service over HTTPS and verifies the certificate against that application's HTTP CA and Service hostname.

Check that the two Services and their public certificate Secrets exist:

```bash
kubectl -n default get svc quickstart-es-http quickstart-kb-http
kubectl -n default get secret quickstart-es-http-certs-public quickstart-kb-http-certs-public
```

For upstream trust, use the ECK public CA certificate (no private key). In the current ECK documentation, the `ca.crt` entry in each `*-http-certs-public` Secret holds the HTTP CA. If reproducing the older deployment, inspect the available keys and identify the CA certificate before creating the corresponding trust Secret. Name the Secrets `eck-es-upstream-ca` and `eck-kb-upstream-ca`, each containing the respective PEM-encoded `ca.crt`. Keep the copies synchronized if either CA rotates.

For example, after confirming the `ca.crt` keys exist, run the following in a fresh shell:

```bash
set -e
for app in es kb; do
  kubectl -n default get secret "quickstart-$app-http-certs-public" \
    -o go-template='{{index .data "ca.crt" | base64decode }}' > "eck-$app-ca.crt"
  test -s "eck-$app-ca.crt"
  kubectl -n default create secret generic "eck-$app-upstream-ca" \
    --from-file=ca.crt="eck-$app-ca.crt" --dry-run=client -o yaml | kubectl apply -f -
done
```

The following ingress-nginx configuration for the existing installation separates the two upstream trust policies while reusing the public edge TLS Secret. Confirm the upstream names against the certificates' SANs and the controller's supported TLS settings. If using a different controller, configure the equivalent backend TLS policy.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: eck-es
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    nginx.ingress.kubernetes.io/proxy-ssl-secret: "default/eck-es-upstream-ca"
    nginx.ingress.kubernetes.io/proxy-ssl-verify: "on"
    nginx.ingress.kubernetes.io/proxy-ssl-server-name: "on"
    nginx.ingress.kubernetes.io/proxy-ssl-name: "quickstart-es-http.default.svc"
spec:
  ingressClassName: nginx
  tls:
    - secretName: eck-tls
      hosts:
        - es.example.com
  rules:
    - host: es.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: quickstart-es-http
                port:
                  number: 9200
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: eck-kb
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    nginx.ingress.kubernetes.io/proxy-ssl-secret: "default/eck-kb-upstream-ca"
    nginx.ingress.kubernetes.io/proxy-ssl-verify: "on"
    nginx.ingress.kubernetes.io/proxy-ssl-server-name: "on"
    nginx.ingress.kubernetes.io/proxy-ssl-name: "quickstart-kb-http.default.svc"
spec:
  ingressClassName: nginx
  tls:
    - secretName: eck-tls
      hosts:
        - kb.example.com
  rules:
    - host: kb.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: quickstart-kb-http
                port:
                  number: 5601
```

The `backend-protocol` annotation selects HTTPS for the upstream hop. The `proxy-ssl-*` settings enable identity verification and select the internal service name for SNI. Use the actual backend certificate trust chain and confirm those settings are reflected in the controller configuration. [Ingress NGINX annotation reference](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/#backend-certificate-authentication)

## 4. Verify the public and upstream connections

Wait for the certificate and inspect ECK and ingress status:

```bash
kubectl -n default wait --for=condition=Ready certificate/eck-edge-tls --timeout=10m
kubectl -n default get elasticsearch,kibana,ingress
curl -sS -o /dev/null -w '%{http_code}\n' https://es.example.com/
curl -sS -o /dev/null -w '%{http_code}\n' https://kb.example.com/
```

An unauthenticated Elasticsearch request should normally return `401`, and Kibana should return an expected login response or redirect. Verify an authenticated read-only request using your approved credentials and confirm Kibana can reach its Elasticsearch backend. Keep certificate verification enabled and avoid exposing search endpoints without an appropriate access policy.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Certificate remains pending | Verify both DNS records, port 80 reachability, the ingress class, and cert-manager Challenge status. |
| Client sees a certificate error | Check the ingress TLS Secret, SANs, certificate chain, and requested hostname. |
| Ingress responds with `502` | Inspect Service endpoints, upstream HTTPS protocol, CA trust and SNI, then check ingress and ECK logs. |
| Kibana cannot connect to Elasticsearch | Inspect the ECK-managed Elasticsearch reference, endpoint health, and internal HTTP certificate trust. |

## Key takeaways

- Use cert-manager to issue a public certificate for the custom DNS names and leave ECK's internal HTTP TLS enabled.
- Configure the ingress to verify the HTTPS backends using their actual trusted CA and Service names.
- Verify both the public certificate and authenticated application response; manage edge renewals and internal CA rotation as distinct lifecycle operations.

## References

- [ECK HTTP certificates and custom domains](https://www.elastic.co/docs/deploy-manage/security/k8s-https-settings)
- [ECK installation documentation](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/install)
- [cert-manager HTTP-01 solver](https://cert-manager.io/docs/configuration/acme/http01/)
- [Ingress NGINX annotation reference](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/)
