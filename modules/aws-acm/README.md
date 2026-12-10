# AWS Certificate Manager (ACM)

`autocert.aws-acm` · version 0.2.0 · target system · category `cloud` · vendor Amazon Web Services

Imports the certificate into ACM (e.g. for load balancers and CloudFront). With an ARN the existing certificate is reimported so all its uses keep it.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | ACM endpoint of the region – For CloudFront: https://acm.us-east-1.amazonaws.com. | required |
| `region` | Region | required |
| `certificate_arn` | ARN of the existing certificate – Empty the first time; then enter the ARN so it is reimported instead of created again. |  |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `access_key_id` | Access key ID | required |
| `secret_access_key` | Secret access key – IAM user with acm:ImportCertificate. | required, secret |
| `session_token` | Session token (optional, STS) – Only required for temporary AWS STS credentials. | secret |

## Calls

**deploy**

1. `reimport` – `POST /` (only if `cfg.certificate_arn`)
2. `import` – `POST /` (only if `!cfg.certificate_arn`)

