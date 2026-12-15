# S3 Bucket

Provisions an S3-compatible object storage bucket.

## API Details

| Field | Value |
|-------|-------|
| **API Group** | `storage.cloud.stakater.com` |
| **Version** | `v1` |
| **Kind** | `S3Bucket` |
| **Scope** | Namespace-scoped |

## Spec Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `access` | `string` | `private` | `private`: reachable only over your organisation's [Mesh](./mesh.md), by members of groups in the `Organization`'s `access` list with role `storage-user`, `admin` or `cluster-admin`. `public`: reachable from the internet. Cannot be changed after the bucket is created. |

## Status Fields

`status.bucket` carries non-sensitive bucket metadata plus where to find the access keys. The keys themselves are **not** placed here; they are stored in your organisation's Vault (see [Credentials](#credentials)).

| Field | Type | Description |
|-------|------|-------------|
| `status.bucket.name` | `string` | Provisioned bucket name |
| `status.bucket.endpoint` | `string` | S3 endpoint hostname to target with an S3 client |
| `status.bucket.access` | `string` | `private` or `public` |
| `status.bucket.credentials.delivered` | `boolean` | `true` once the keys are stored in your organisation's Vault |
| `status.bucket.credentials.secretStore` | `string` | Your organisation's Vault secret store holding them |
| `status.bucket.credentials.secretPath` | `string` | Vault path of the keys, `stakater/projects/<organisation>-<project>/buckets/<claim-name>` |
| `status.bucket.credentials.message` | `string` | Delivery state; says why when `delivered` is `false` |

## Credentials

When the bucket is ready, the platform writes its access keys into your organisation's [Vault](./vault.md), in your project's folder, at `status.bucket.credentials.secretPath`. Sign in with OIDC and one of your project's roles (see [Project access](./vault.md#project-access)), from a device enrolled on your organisation's Mesh. The Mesh routes the Vault only to members of groups in the `Organization`'s `access` list with role `secrets-user`, `admin` or `cluster-admin`; see [Reaching kcp over the Mesh](../../cloud-user-guide/authentication/organisation-identity.md#reaching-kcp-over-the-mesh) for how the `access` list works:

```bash
export BAO_ADDR=$(kubectl get project my-project -o jsonpath='{.status.openbao.address}')
bao login -method=oidc role=acme-my-project-rw
bao kv get -mount=stakater projects/acme-my-project/buckets/my-bucket
```

The entry holds two keys, named after the AWS SDK and CLI environment variables:

| Key | Description |
|-----|-------------|
| `AWS_ACCESS_KEY_ID` | Access key for the bucket |
| `AWS_SECRET_ACCESS_KEY` | Secret key for the bucket |

The bucket name and endpoint are not in the entry; take them from `status.bucket.name` and `status.bucket.endpoint`.

## Examples

### Minimal

```yaml
apiVersion: storage.cloud.stakater.com/v1
kind: S3Bucket
metadata:
  name: my-bucket
spec:
  parameters:
    access: private
```

### Consuming the credentials from a workload

Fetch the keys from the Vault and the name and endpoint from the bucket's status, create a Secret next to your workload, then mount it as environment variables:

```bash
bao kv get -mount=stakater -format=json projects/acme-my-project/buckets/my-bucket \
  | jq -r '.data.data' > creds.json
kubectl create secret generic my-bucket \
  --from-env-file=<(jq -r 'to_entries[] | "\(.key)=\(.value)"' creds.json) \
  --from-literal=BUCKET_NAME=$(kubectl get s3bucket my-bucket -o jsonpath='{.status.bucket.name}') \
  --from-literal=BUCKET_HOST=$(kubectl get s3bucket my-bucket -o jsonpath='{.status.bucket.endpoint}')
rm creds.json
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: s3-client
spec:
  replicas: 1
  selector:
    matchLabels:
      app: s3-client
  template:
    metadata:
      labels:
        app: s3-client
    spec:
      containers:
        - name: aws-cli
          image: amazon/aws-cli:latest
          command: ["sleep", "infinity"]
          envFrom:
            - secretRef:
                name: my-bucket
          env:
            - name: AWS_ENDPOINT_URL
              value: https://$(BUCKET_HOST)
```

## How-to Guide

[Create an S3 Bucket](../../how-to-guides/user/create-s3-bucket.md)

## Related

- [Vault](./vault.md) — where your bucket credentials live
- Platform-tier API: [S3 Bucket (Infrastructure)](../private-apis/s3-bucket-infrastructure.md)
