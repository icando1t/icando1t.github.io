---
title: "AWS Web Identity Federation Explained with Azure OIDC"
description: "Understand how AWS STS validates Microsoft Entra ID tokens, evaluates IAM role trust policies, and issues temporary credentials. Reproduce the complete federation flow from a local Python application without provisioning an AWS access key for the application."
pubDate: "2026-12-24"
updatedDate: "2026-12-24"
heroImage: "../../assets/aws-web-identity-federation-with-azure-oidc-cover.png"
heroImageAlt: "Microsoft Entra ID sends an ID token to the Python client, which exchanges the JWT with AWS STS under the IAM role trust policy and uses temporary credentials to access S3."
tags: ["aws", "azure", "security", "python"]
devtoId: 5352602
---

Suppose a Python application authenticates users through Microsoft Entra ID (formerly Azure Active Directory) and needs to read data from Amazon S3. Distributing an AWS access key to the application creates a separate credential that must be protected and rotated. The application already has a trusted external identity, so it can use that identity to acquire temporary AWS credentials on demand.

**The practical solution** is to register the tenant-specific Entra OIDC issuer in AWS IAM, configure an IAM role with `sts:AssumeRoleWithWebIdentity` and exact `aud` and `sub` conditions, then exchange an Entra ID token for a role session. The role's permissions policy determines which AWS APIs that session can call. [Jump to the complete Python example](#complete-python-example).

This article explains the authorization decisions behind that exchange and provides a reproducible lab using a local application, Microsoft Entra ID, and the real AWS STS API.

## Contents

- [Identity federation and the authorization flow](#identity-federation-and-the-authorization-flow)
- [How AWS verifies an OIDC token](#how-aws-verifies-an-oidc-token)
- [Configure Microsoft Entra ID](#configure-microsoft-entra-id)
- [Configure IAM trust and permissions](#configure-iam-trust-and-permissions)
- [Complete Python example](#complete-python-example)
- [Verify the authorization decisions](#verify-the-authorization-decisions)
- [Troubleshooting](#troubleshooting)
- [Key takeaways](#key-takeaways)

## Identity federation and the authorization flow

Web identity federation allows AWS to establish a role session from an identity authenticated by an external OpenID Connect (OIDC) provider. In this example, Entra ID handles the user's sign-in and AWS IAM controls access to AWS resources.

```mermaid
sequenceDiagram
    participant App as Python client
    participant Entra as Microsoft Entra ID
    participant STS as AWS STS
    participant S3 as Amazon S3

    App->>Entra: Authorization code flow with PKCE
    Entra-->>App: Signed ID token
    App->>STS: AssumeRoleWithWebIdentity (JWT, role ARN)
    STS->>Entra: Retrieve OIDC discovery and JWKS as needed
    Entra-->>STS: Issuer metadata and public signing keys
    STS->>STS: Verify token and evaluate role trust policy
    STS-->>App: Temporary AWS credentials
    App->>S3: SigV4-signed request with session token
    S3->>S3: Evaluate applicable IAM policies
    S3-->>App: Return data or AccessDenied
```

There are three separate decisions along the request path.

| Decision | Responsible system | What is evaluated |
| --- | --- | --- |
| Authentication | Entra ID and AWS STS | Entra authenticates the user. STS verifies the resulting signed token against the trusted issuer. |
| Role assumption | AWS STS and IAM | The role trust policy determines which federated subjects can assume the role. |
| Resource authorization | AWS service and IAM | The role session's permissions and applicable resource and organization policies determine whether an action is allowed. |

`AssumeRoleWithWebIdentity` accepts a token and a target role ARN without requiring the caller to sign the request using AWS credentials. On success, AWS creates a role session and returns an access key ID, secret access key, session token, and expiration time. Those credentials sign subsequent AWS requests using Signature Version 4 (SigV4). The session token accompanies the signed request.

The detailed API contract is documented in [AWS STS AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html).

## How AWS verifies an OIDC token

An ID token is a signed JSON Web Token (JWT) with three Base64URL-encoded sections representing its header, payload, and signature.

An illustrative Entra v2 ID token payload looks like this:

```json
{
  "iss": "https://login.microsoftonline.com/<TENANT_ID>/v2.0",
  "aud": "<CLIENT_ID>",
  "sub": "<USER_SUBJECT>",
  "iat": 1798070400,
  "nbf": 1798070400,
  "exp": 1798074000,
  "ver": "2.0"
}
```

| Claim | Purpose |
| --- | --- |
| `iss` | Identifies the tenant-specific issuer that signed the token. |
| `aud` | Identifies the intended client application. For an Entra ID token, this is its application (client) ID. |
| `sub` | Identifies the authenticated subject within the context of that application. |
| `iat`, `nbf`, `exp` | Describe the issuance time, earliest usable time, and expiration time. |

The JWT header identifies the signature algorithm and signing key, typically through `alg` and `kid`. Microsoft keeps the signing private key. AWS can obtain the corresponding public key by following the `jwks_uri` in the issuer's discovery document.

The tenant-specific discovery endpoint is:

```text
https://login.microsoftonline.com/<TENANT_ID>/v2.0/.well-known/openid-configuration
```

AWS uses the registered issuer and signing keys to establish token authenticity and checks applicable token validity and audience requirements. Changing a claim in a decoded JWT invalidates its signature unless it is signed again with a trusted signing key. Decoding the payload is useful for inspecting configuration values, while signature verification is essential for establishing trust.

For this lab, use an ID token issued for the dedicated Entra application. Microsoft Graph access tokens have their own intended audience, and the `aud` value in this example is the Entra client ID. The audience is deliberately application-specific. See [Microsoft's ID token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/id-token-claims-reference) and [AWS IAM OIDC provider requirements](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html).

## Configure Microsoft Entra ID

The lab requires a Microsoft Entra tenant where you can register applications, a test user permitted to sign in, Python 3.10 or later, and an AWS provisioning identity with permission to configure IAM. Use an AWS sandbox account and a dedicated Entra test application. An existing S3 bucket in that account is optional for the resource authorization exercise.

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/) and go to **Entra ID → App registrations → New registration**.
2. Name the application `aws-web-identity-demo` and select the single-tenant account type.
3. Under **Authentication → Add a platform**, choose **Mobile and desktop applications** and register `http://localhost` as the redirect URI.
4. Under **API permissions**, confirm that the Microsoft Graph delegated permission `User.Read` is available and that the test user can consent to it, or obtain administrator consent if your tenant requires it.
5. Copy the application (client) ID and directory (tenant) ID from the application's Overview page.

The Python example uses MSAL's interactive public-client flow with a local browser callback. A client secret is unnecessary for this desktop application. MSAL requests OpenID Connect scopes automatically and returns the ID token after login. The `User.Read` scope is used for the login request in this example, while the script exchanges the ID token with AWS and makes no Graph API call.

See the [Microsoft desktop application registration guide](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-app-configuration) and [MSAL Python token acquisition guide](https://learn.microsoft.com/en-us/entra/msal/python/getting-started/acquiring-tokens).

Set the following environment variables locally. Replace the placeholders with your application's identifiers.

```bash
export ENTRA_TENANT_ID='<TENANT_ID>'
export ENTRA_CLIENT_ID='<CLIENT_ID>'
```

Run the Python example below once with `AWS_DEMO_ROLE_ARN` unset. It prints the actual `iss`, `aud`, and `sub` claims and exits before calling AWS. Use those values to configure IAM. The `sub` claim is application-specific, so obtain it using the same Entra application that will later request the role.

## Configure IAM trust and permissions

### Register the OIDC provider

Use your provisioning identity to register the Entra issuer in the AWS account where the role will reside. The issuer must exactly match the ID token's `iss`, including the `/v2.0` path. The provider's client ID list must contain the application audience.

```bash
ISSUER="https://login.microsoftonline.com/${ENTRA_TENANT_ID}/v2.0"

aws iam create-open-id-connect-provider \
  --url "$ISSUER" \
  --client-id-list "$ENTRA_CLIENT_ID"
```

For an existing provider, inspect its client ID list using `aws iam get-open-id-connect-provider` with its ARN. Add the client ID using `aws iam add-client-id-to-open-id-connect-provider` if it is missing.

AWS checks the certificate chain for the OIDC endpoints using trusted root CAs, with configured thumbprints used in applicable fallback cases. AWS retrieves signing keys from the provider. A private JWKS endpoint inaccessible to AWS would prevent token verification.

### Define who can assume the role

Save the following as `trust-policy.json`. Replace `<TENANT_ID>`, `<CLIENT_ID>`, `<USER_SUBJECT>`, and the example AWS account ID `123456789012`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/login.microsoftonline.com/<TENANT_ID>/v2.0"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "login.microsoftonline.com/<TENANT_ID>/v2.0:aud": "<CLIENT_ID>",
          "login.microsoftonline.com/<TENANT_ID>/v2.0:sub": "<USER_SUBJECT>"
        }
      }
    }
  ]
}
```

The `Federated` principal selects the trusted issuer. AWS uses the issuer host and path as the prefix for the supported OIDC condition keys. The `aud` condition binds the role to the dedicated application, and `sub` limits access to the intended user. Both conditions must match. A properly signed token from another user of the same Entra application fails this trust policy.

Create the role:

```bash
aws iam create-role \
  --role-name AzureWebIdentityDemo \
  --assume-role-policy-document file://trust-policy.json
```

The role trust policy enables the exchange itself. AWS evaluates supported claims according to the mappings documented in [IAM and AWS STS condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html). This example uses a standard Entra v2 ID token without a custom `azp` claim. If using a different token type, inspect its claims and confirm how IAM maps the audience before adapting the policy.

### Define what the role session can do

For the first test, the role can have no attached permissions policies. A successful `GetCallerIdentity` call establishes that the role session exists because that STS operation requires no permission grant.

To test resource authorization, optionally attach the following permissions policy to the role. Save it as `permissions-policy.json` and replace `<EXISTING_BUCKET_NAME>` with a test bucket in the same AWS account.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<EXISTING_BUCKET_NAME>"
    }
  ]
}
```

```bash
aws iam put-role-policy \
  --role-name AzureWebIdentityDemo \
  --policy-name ListDemoBucket \
  --policy-document file://permissions-policy.json
```

This permits listing object keys in one bucket. The policy provides no grant for `s3:ListAllMyBuckets`, `s3:GetObject`, or object modifications. Effective permissions also incorporate applicable resource policies, session policies, permissions boundaries, and AWS Organizations controls. Explicit denies take precedence. An optional session policy in the STS exchange can narrow the role's identity-based permissions further.

See the [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) and [permissions for STS role assumption](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_assumerole.html).

## Complete Python example

Install current compatible versions of MSAL and Boto3 in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install msal boto3
```

Save the following as `web_identity_demo.py`. It performs interactive login, exchanges the ID token, and verifies the resulting identity using only the credentials returned by STS. It keeps both the JWT and the temporary credentials in memory.

```python
import os

import boto3
import msal
from botocore import UNSIGNED
from botocore.config import Config
from botocore.exceptions import ClientError


def main():
    tenant_id = os.environ["ENTRA_TENANT_ID"]
    client_id = os.environ["ENTRA_CLIENT_ID"]
    role_arn = os.environ.get("AWS_DEMO_ROLE_ARN")
    region = os.environ.get("AWS_REGION", "us-east-1")

    app = msal.PublicClientApplication(
        client_id,
        authority=f"https://login.microsoftonline.com/{tenant_id}",
    )
    result = app.acquire_token_interactive(scopes=["User.Read"])
    if "id_token" not in result:
        raise RuntimeError(result.get("error_description", "Entra login failed"))

    claims = result["id_token_claims"]
    for key in ("iss", "aud", "sub"):
        print(f"{key}: {claims[key]}")

    # First run: inspect the claims needed for IAM provisioning.
    if not role_arn:
        return

    # The initial exchange uses the external JWT for authentication.
    sts = boto3.client(
        "sts", region_name=region,
        config=Config(signature_version=UNSIGNED),
    )
    response = sts.assume_role_with_web_identity(
        RoleArn=role_arn,
        RoleSessionName="azure-web-identity-demo",
        WebIdentityToken=result["id_token"],
        DurationSeconds=900,
    )

    credentials = response["Credentials"]
    session = boto3.Session(
        aws_access_key_id=credentials["AccessKeyId"],
        aws_secret_access_key=credentials["SecretAccessKey"],
        aws_session_token=credentials["SessionToken"],
        region_name=region,
    )

    identity = session.client("sts").get_caller_identity()
    print("Assumed role:", identity["Arn"])
    print("Session expires:", credentials["Expiration"])

    bucket_name = os.environ.get("AWS_DEMO_BUCKET")
    if bucket_name:
        s3 = session.client("s3")
        s3.list_objects_v2(Bucket=bucket_name, MaxKeys=1)
        print("ListObjectsV2: allowed")

        try:
            s3.list_buckets()
        except ClientError as error:
            if error.response["Error"]["Code"] != "AccessDenied":
                raise
            print("ListBuckets: denied")
        else:
            raise RuntimeError("Unexpected account-wide bucket listing grant")


if __name__ == "__main__":
    main()
```

Run it first to discover the claims, then configure the OIDC provider and role described above. Once the AWS configuration exists, point the script at the role and run again.

```bash
export AWS_DEMO_ROLE_ARN='arn:aws:iam::123456789012:role/AzureWebIdentityDemo'
export AWS_REGION='us-east-1'
python web_identity_demo.py
```

The first STS client uses `UNSIGNED` because the JWT authorizes the role exchange. The second session uses the three temporary credential fields explicitly and signs subsequent AWS API requests normally. The requested session duration is 900 seconds, the minimum duration accepted by this STS operation. The ID token and role session have separate lifetimes. Expiration of the original JWT does not automatically terminate an already issued AWS session.

Expected output (illustrative):

```text
iss: https://login.microsoftonline.com/<TENANT_ID>/v2.0
aud: <CLIENT_ID>
sub: <USER_SUBJECT>
Assumed role: arn:aws:sts::123456789012:assumed-role/AzureWebIdentityDemo/azure-web-identity-demo
Session expires: <AWS session expiration>
```

See the [Boto3 STS API reference](https://docs.aws.amazon.com/boto3/latest/reference/services/sts/client/assume_role_with_web_identity.html) and [GetCallerIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetCallerIdentity.html).

## Verify the authorization decisions

Use the following lab cases to identify which decision succeeds or fails. These are expected results for the example configuration, with no additional permission grants or restrictive policies. Actual results depend on your tenant and AWS account configuration.

| Test | Expected outcome |
| --- | --- |
| Correct issuer, audience, and subject | STS returns a role session. |
| Corrupt the signature or use an expired JWT | STS rejects token validation. |
| Sign in as a different user with the same application | STS rejects role assumption because `sub` differs. |
| Request a token for another client application | STS rejects the exchange when the audience fails the provider or role configuration. |
| Assume the role successfully, then list objects in the permitted bucket | S3 allows the request. |
| Use the same session to call `ListBuckets` | S3 denies account-wide bucket listing. |

To exercise the final two cases, attach the optional S3 policy, set the bucket name, and run the complete example again.

```bash
export AWS_DEMO_BUCKET='<EXISTING_BUCKET_NAME>'
python web_identity_demo.py
```

Expected additional output:

```text
ListObjectsV2: allowed
ListBuckets: denied
```

To inspect the exchange in CloudTrail, search for the `AssumeRoleWithWebIdentity` event using the provisioning identity. Inspect its event time, role ARN, session name, and available identity details. CloudTrail records can take time to appear. Avoid logging raw ID tokens or session credentials because a bearer token could be replayed and the temporary AWS credentials could be used until they expire or are otherwise restricted.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Entra redirect URI error | Register `http://localhost` under the mobile and desktop application platform. Confirm tenant and client IDs. |
| Entra consent or sign-in fails | Check application assignment, delegated permission consent, and tenant Conditional Access requirements. |
| STS `InvalidIdentityToken` or `IDPCommunicationError` | Confirm the complete issuer including `/v2.0`, supported token type, expiration, accessible discovery document and JWKS, and provider client ID list. |
| STS `AccessDenied` | Compare the actual `aud` and `sub` with the role trust policy and check the federated principal and applicable controls. |
| S3 `AccessDenied` after successful STS exchange | Check the role policy, bucket policy, session restrictions, and organization policies for the requested action and resource. |
| AWS `ExpiredToken` on a resource call | Obtain fresh AWS session credentials. Reauthenticate with Entra or acquire a fresh ID token whenever a new exchange requires one. |

After the lab, remove the test role and its inline policy if you no longer need them. Remove the OIDC provider only if no other role depends on it, and remove the dedicated Entra application when it is no longer in use.

## Key takeaways

- The OIDC provider establishes the identity and signs a token that AWS can verify using public keys.
- Registering an IAM OIDC provider establishes issuer and audience trust. A role trust policy then restricts which identities can assume a specific role.
- `AssumeRoleWithWebIdentity` exchanges external identity proof for temporary AWS credentials without requiring existing AWS credentials from the application.
- AWS resource authorization is a separate policy evaluation against the resulting role session. A successful exchange does not imply access to every service.
- Restricting the role to a specific issuer, application audience, and subject reduces the number of identities able to acquire credentials. Least-privilege permissions and short sessions limit the impact of a compromised session.
