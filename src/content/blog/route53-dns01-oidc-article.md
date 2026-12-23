---
title: "Keyless ACME DNS-01 with AWS Route 53 and Web Identity"
description: "Configure cert-manager on AKS to solve ACME DNS-01 challenges using AWS STS and Kubernetes ServiceAccount tokens, without long-lived AWS access keys."
pubDate: "2026-12-21"
updatedDate: "2026-12-24"
heroImage: "../../assets/route53-dns01-oidc-article-cover.png"
heroImageAlt: "AKS cert-manager exchanges a ServiceAccount JWT for temporary AWS credentials, writes a Route 53 DNS-01 TXT record, and receives a certificate after ACME validation."
tags: ["kubernetes", "aws", "security", "devops"]
devtoId: 5322260
---

When cert-manager uses Amazon Route 53 for ACME DNS-01 challenges, it needs AWS credentials to create and remove public TXT records.

**Quick answer:** Use `auth.kubernetes.serviceAccountRef` and an IAM role ARN in the Route 53 solver. The controller requests a short-lived ServiceAccount token, AWS STS exchanges it for temporary credentials, and Route 53 handles the DNS-01 challenge. No long-lived AWS access key is required. [Jump to the configuration](#3-configure-the-route-53-dns-01-solver).

A common approach is to store an AWS access key ID and secret access key (AK/SK) in a Kubernetes Secret. That introduces a long-lived credential that needs to be protected, rotated, and eventually revoked.

With AWS Web Identity federation, cert-manager can exchange a short-lived Kubernetes ServiceAccount token for temporary AWS credentials through AWS STS. It can obtain fresh credentials during certificate issuance and renewal.

This walkthrough configures that flow on Azure Kubernetes Service (AKS), with Route 53 hosting the public DNS zone. By the end, cert-manager can solve DNS-01 challenges without storing a long-lived AWS access key in the cluster.

**Contents**

- [Why move away from static AWS access keys?](#why-move-away-from-static-aws-access-keys)
- [How AWS Web Identity works with cert-manager](#how-aws-web-identity-works-with-cert-manager)
- [Architecture and authentication flow](#architecture-and-authentication-flow)
- [1. Configure the AWS OIDC provider and IAM role](#1-configure-the-aws-oidc-provider-and-iam-role)
- [2. Configure Kubernetes ServiceAccount and RBAC](#2-configure-kubernetes-serviceaccount-and-rbac)
- [3. Configure the Route 53 DNS-01 solver](#3-configure-the-route-53-dns-01-solver)
- [4. Request and verify certificate issuance](#4-request-and-verify-certificate-issuance)
- [Troubleshooting](#troubleshooting)
- [Key takeaways](#key-takeaways)

## Why move away from static AWS access keys?

The Route 53 solver supports both IAM user access keys and Web Identity federation. Both authenticate the solver's Route 53 calls. Let's Encrypt validates the same public DNS-01 TXT record with either method.

| | Static access keys (AK/SK) | Web Identity |
| --- | --- | --- |
| Credential source | cert-manager reads an IAM user's access key ID and secret access key from a Kubernetes Secret using `accessKeyIDSecretRef` and `secretAccessKeySecretRef`. | cert-manager requests a token for a Kubernetes ServiceAccount and exchanges it with AWS STS for temporary IAM role credentials. |
| Credential lifetime | The IAM user key can be reused until it is disabled or deleted. Rotation requires updating the Kubernetes Secret and retiring the old key. | The ServiceAccount token and STS session have their own expiration times. cert-manager can obtain fresh credentials as needed for issuance and renewal. |
| AWS permissions | The IAM user's policies govern direct Route 53 access. The solver can also use the key to assume a separate IAM role. | The role trust policy checks the OIDC provider, token audience and ServiceAccount subject. The role permissions policy governs Route 53 access. |
| Setup and dependencies | The direct-access setup works outside AWS and requires an IAM user key, a Kubernetes Secret and access to Route 53. | The setup requires Kubernetes TokenRequest RBAC, an AWS IAM OIDC provider, a matching role trust policy and access to AWS STS. AWS must be able to retrieve the issuer metadata and signing keys. |

Web Identity is a good fit for a long-running cert-manager deployment on AKS. It removes the need to distribute and rotate a long-lived AWS key in Kubernetes. If temporary AWS session credentials leak, they remain usable only within the session's lifetime and permissions. Binding the role to a dedicated ServiceAccount makes it possible to give each cluster its own AWS identity. A policy scoped to the hosted zone and exact TXT record limits what that identity can change. Apply the same DNS scope when using static credentials.

The trade-off is an additional dependency during issuance and renewal. A broken token permission, OIDC trust relationship or STS connection can prevent cert-manager from updating DNS. Static keys have fewer moving parts when a cluster cannot use OIDC federation, but they require ongoing key rotation and control over who can read the Secret.

## How AWS Web Identity works with cert-manager

1. **Kubernetes issues a token.** The cert-manager controller uses the Kubernetes TokenRequest API to obtain a short-lived token for a dedicated ServiceAccount named `route53-dns01` in the `cert-manager` namespace. A namespaced Role and RoleBinding grant the controller permission to request tokens for that account.
2. **AWS STS exchanges the token for a role session.** cert-manager calls `AssumeRoleWithWebIdentity`. AWS uses the registered AKS OIDC issuer and its signing keys to validate the token. The IAM role trust policy checks the audience `sts.amazonaws.com` and subject `system:serviceaccount:cert-manager:route53-dns01`.
3. **Route 53 authorizes the DNS change.** cert-manager uses the temporary role credentials to present and remove the challenge TXT record. The role permissions policy scopes changes to the chosen public hosted zone, the TXT record type, and the exact challenge record name.

The trust policy governs who can assume the role. The permissions policy governs what the resulting session can do. Each environment can have its own role scoped to its cluster's issuer and challenge record. No long-lived AWS access key needs to be stored in Kubernetes. The ClusterIssuer's `privateKeySecretRef` stores the ACME account key used to identify the ACME account.

## Architecture and authentication flow

### How DNS-01 fits in

For `app.example.com`, cert-manager publishes a public TXT record at `_acme-challenge.app.example.com`. Let's Encrypt checks that record and issues the certificate after successful validation. The solver then cleans up the TXT record. The example uses a private AKS Gateway, so VPN clients can still resolve the application to a private IP while public DNS handles the ACME challenge.

If a private DNS zone shadows the public zone, make sure cert-manager's DNS self-check can resolve the public challenge record.

```mermaid
sequenceDiagram
    participant CM as cert-manager
    participant K as Kubernetes API
    participant STS as AWS STS
    participant OIDC as AKS OIDC issuer
    participant DNS as Route 53
    participant ACME as Let's Encrypt

    CM->>ACME: Create order for app.example.com
    ACME-->>CM: Return DNS-01 challenge
    CM->>K: Request route53-dns01 token for sts.amazonaws.com
    K-->>CM: Return short-lived ServiceAccount token
    CM->>STS: AssumeRoleWithWebIdentity
    STS->>OIDC: Retrieve issuer metadata and signing keys as needed
    OIDC-->>STS: Return metadata and public keys
    STS->>STS: Validate token and evaluate role trust policy
    STS-->>CM: Return temporary role credentials
    CM->>DNS: Publish challenge TXT using role credentials
    CM->>DNS: Check TXT visibility via DNS
    CM->>ACME: Signal challenge is ready
    ACME->>DNS: Resolve challenge TXT through public DNS
    DNS-->>ACME: Return TXT value
    ACME-->>CM: Report successful validation
    CM->>ACME: Finalize order with CSR and fetch certificate
    ACME-->>CM: Return issued certificate
    CM->>K: Store certificate and private key in TLS Secret
    CM->>DNS: Remove challenge TXT during cleanup
```

## 1. Configure the AWS OIDC provider and IAM role

You need an AKS cluster with an enabled OIDC issuer, cert-manager installed, a public Route 53 hosted zone, and provisioning access through Azure CLI, AWS CLI and kubectl. The provisioning identity is used to configure AWS; cert-manager receives its own temporary credentials at runtime.

### Find the hosted zone and register the AKS issuer

```bash
export AWS_PROFILE='<DNS account provisioning profile>'
aws sts get-caller-identity
aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[?Name==`example.com.` && Config.PrivateZone==`false`].[Id,Name]' \
  --output table
dig +short NS example.com

AKS_RESOURCE_GROUP='<AKS resource group>'
AKS_CLUSTER='<AKS cluster name>'
OIDC_ISSUER=$(az aks show --resource-group "$AKS_RESOURCE_GROUP" \
  --name "$AKS_CLUSTER" --query oidcIssuerProfile.issuerUrl --output tsv)
printf '%s\n' "$OIDC_ISSUER"
aws iam list-open-id-connect-providers
```

If several public zones match, select the one whose name servers match the public delegation. Confirm the AKS issuer URL is nonempty and preserve its trailing slash if present. If the issuer has no IAM OIDC provider in this account, register it.

```bash
PROVIDER_ARN=$(aws iam create-open-id-connect-provider \
  --url "$OIDC_ISSUER" --client-id-list sts.amazonaws.com \
  --query OpenIDConnectProviderArn --output text)
```

For an existing provider, set `PROVIDER_ARN` to its ARN and run the first command below. Run the second command only if `ClientIDList` lacks `sts.amazonaws.com`.

```bash
aws iam get-open-id-connect-provider --open-id-connect-provider-arn "$PROVIDER_ARN"
aws iam add-client-id-to-open-id-connect-provider \
  --open-id-connect-provider-arn "$PROVIDER_ARN" --client-id sts.amazonaws.com
```

### IAM role trust policy

Register the full AKS issuer URL as an IAM OIDC provider with `sts.amazonaws.com` as its audience. In the example, replace `123456789012` with the AWS account ID and `<AKS issuer host and path>` with the provider ARN suffix after `oidc-provider/`. Use that same suffix in both condition keys.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::123456789012:oidc-provider/<AKS issuer host and path>"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {"StringEquals": {
      "<AKS issuer host and path>:aud": "sts.amazonaws.com",
      "<AKS issuer host and path>:sub": "system:serviceaccount:cert-manager:route53-dns01"
    }}
  }]
}
```

### IAM role permissions policy

Attach this policy to the role and substitute the ID of the authoritative public hosted zone for `<PUBLIC_ZONE_ID>`. The controller can list record sets in that zone and check Route 53 change status. The write permission covers only the named TXT record, including cleanup. Setting `hostedZoneID` in the solver avoids hosted-zone discovery.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "route53:GetChange",
      "Resource": "arn:aws:route53:::change/*"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ListResourceRecordSets",
      "Resource": "arn:aws:route53:::hostedzone/<PUBLIC_ZONE_ID>"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ChangeResourceRecordSets",
      "Resource": "arn:aws:route53:::hostedzone/<PUBLIC_ZONE_ID>",
      "Condition": {"ForAllValues:StringEquals": {
        "route53:ChangeResourceRecordSetsRecordTypes": ["TXT"],
        "route53:ChangeResourceRecordSetsNormalizedRecordNames": ["_acme-challenge.app.example.com"]
      }}
    }
  ]
}
```

### Provision the IAM role

Save the JSON snippets above as `route53-trust.json` and `route53-permissions.json`. Use the ARN in `PROVIDER_ARN` as the federated principal and its suffix after `oidc-provider/` in both condition keys. Substitute the hosted zone ID selected above in the permissions policy.

```bash
ROLE_NAME=cert-manager-route53
aws iam create-role --role-name "$ROLE_NAME" \
  --assume-role-policy-document file://route53-trust.json &&
aws iam put-role-policy --role-name "$ROLE_NAME" --policy-name Route53DNS01 \
  --policy-document file://route53-permissions.json &&
aws iam get-role --role-name "$ROLE_NAME" --query Role.Arn --output text
```

If the intended role already exists, review it and use `aws iam update-assume-role-policy --role-name "$ROLE_NAME" --policy-document file://route53-trust.json` in place of the create command. Use the resulting role ARN in the ClusterIssuer.

## 2. Configure Kubernetes ServiceAccount and RBAC

Use a cluster with cert-manager installed and select its kubeconfig context. Discover the controller's actual ServiceAccount before binding the token permission.

```bash
KUBE_CONTEXT='<AKS kubeconfig context>'
kubectl --context "$KUBE_CONTEXT" -n cert-manager get deployment cert-manager
CONTROLLER_SA=$(kubectl --context "$KUBE_CONTEXT" -n cert-manager \
  get deployment cert-manager -o jsonpath='{.spec.template.spec.serviceAccountName}')

kubectl --context "$KUBE_CONTEXT" -n cert-manager create serviceaccount route53-dns01 \
  --dry-run=client -o yaml |
  kubectl --context "$KUBE_CONTEXT" apply -f -

kubectl --context "$KUBE_CONTEXT" -n cert-manager create role route53-dns01-tokenrequest \
  --verb=create --resource=serviceaccounts/token --resource-name=route53-dns01 \
  --dry-run=client -o yaml |
  kubectl --context "$KUBE_CONTEXT" apply -f -

kubectl --context "$KUBE_CONTEXT" -n cert-manager create rolebinding route53-dns01-tokenrequest \
  --role=route53-dns01-tokenrequest --serviceaccount="cert-manager:$CONTROLLER_SA" \
  --dry-run=client -o yaml |
  kubectl --context "$KUBE_CONTEXT" apply -f -
```

## 3. Configure the Route 53 DNS-01 solver

This example uses the Let's Encrypt staging endpoint. Replace the contact email and account ID, and use the same hosted zone ID as in the IAM permissions policy. Create the dedicated ServiceAccount and grant the cert-manager controller `create` on its `serviceaccounts/token` subresource using a namespaced Role and RoleBinding. This snippet assumes the default cluster resource namespace, `cert-manager`.

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-route53-staging
spec:
  acme:
    email: "ops@example.com"
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-route53-staging-account
    solvers:
      - selector:
          dnsNames:
            - app.example.com
        dns01:
          route53:
            region: us-east-1
            hostedZoneID: "<PUBLIC_ZONE_ID>"
            role: "arn:aws:iam::123456789012:role/cert-manager-route53"
            auth:
              kubernetes:
                serviceAccountRef:
                  name: route53-dns01
```

A `Certificate` with `app.example.com` in `spec.dnsNames` and an `issuerRef` pointing to the `letsencrypt-route53-staging` ClusterIssuer starts the sequence above. The Certificate's `spec.secretName` identifies the TLS Secret consumed by the Gateway.

## 4. Request and verify certificate issuance

Save the ClusterIssuer example as `cluster-issuer.yaml` and fill in the contact email, hosted zone ID and role ARN. Then apply it and request a staging certificate.

```bash
kubectl --context "$KUBE_CONTEXT" apply --dry-run=server -f cluster-issuer.yaml &&
kubectl --context "$KUBE_CONTEXT" apply -f cluster-issuer.yaml &&
kubectl --context "$KUBE_CONTEXT" wait --for=condition=Ready \
  clusterissuer/letsencrypt-route53-staging --timeout=2m &&
kubectl --context "$KUBE_CONTEXT" -n default apply -f - <<'YAML'
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: app-staging
  namespace: default
spec:
  secretName: app-staging-tls
  dnsNames:
    - app.example.com
  issuerRef:
    name: letsencrypt-route53-staging
    kind: ClusterIssuer
YAML
```

```bash
kubectl --context "$KUBE_CONTEXT" -n default wait --for=condition=Ready \
  certificate/app-staging --timeout=10m
kubectl --context "$KUBE_CONTEXT" -n default get secret app-staging-tls
kubectl --context "$KUBE_CONTEXT" -n default get certificaterequests,orders,challenges
# Run while the challenge is pending to observe the TXT record.
dig +short TXT _acme-challenge.app.example.com
```

Start with the Let's Encrypt staging endpoint. Follow the `Certificate` through its `Order` and `Challenge`, then check for `Ready=True` and confirm that the TLS Secret exists. After switching to the production ACME endpoint, verify that the Gateway presents the trusted certificate from a VPN-connected client.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Kubernetes rejects the token request | Check the controller's actual ServiceAccount and the RoleBinding for `serviceaccounts/token`. |
| STS rejects the token | Check the AKS issuer URL, IAM OIDC provider, token audience, and exact ServiceAccount subject in the trust policy. |
| Route 53 denies the change | Check the hosted zone ID, TXT record name, and permissions attached to the assumed role. |
| The challenge waits for propagation | Query the public authoritative name servers for the TXT record, then compare the result with what cert-manager's resolver sees. |

## Key takeaways

- Configure AWS IAM to trust the AKS OIDC issuer and a dedicated Kubernetes ServiceAccount.
- Give cert-manager permission to request a token for that ServiceAccount.
- Configure the Route 53 solver with the IAM role ARN and `auth.kubernetes.serviceAccountRef`.
- Scope the role's DNS permissions to the intended hosted zone and challenge records.
- Verify issuance against Let's Encrypt staging before moving to production.

## References

- [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)
- [cert-manager DNS-01 self-check](https://cert-manager.io/docs/configuration/acme/dns01/#setting-nameservers-for-dns01-self-check)
- [cert-manager Route 53 solver](https://cert-manager.io/docs/configuration/acme/dns01/route53/#iam-role-with-dedicated-kubernetes-serviceaccount)
- [AKS OIDC issuer](https://learn.microsoft.com/en-us/azure/aks/use-oidc-issuer)
- [AWS STS token exchange](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
- [Route 53 solver IAM permissions](https://cert-manager.io/docs/configuration/acme/dns01/route53/)
- [AWS IAM OIDC provider setup](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [cert-manager Certificate resources](https://cert-manager.io/docs/usage/certificate/)
- [cert-manager Route 53 solver with a long-term access key](https://cert-manager.io/docs/configuration/acme/dns01/route53/#iam-user-with-long-term-access-key)
