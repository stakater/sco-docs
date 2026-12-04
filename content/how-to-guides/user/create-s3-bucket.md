# How to Create an S3 Bucket

Learn how to provision an S3-compatible object storage bucket in your project.

Emma, a developer at ACME Corp, needs persistent object storage for her application's file uploads. She can provision an S3 bucket and consume it from a workload in minutes, using any AWS SDK or S3 client.

## Prerequisites

- A [Project](create-project.md) already created
- The `s3bucket.storage.cloud.stakater.com` API available
- `kubectl` configured with your project kubeconfig
- To read the credentials: a device enrolled on the [Mesh](create-mesh.md), and membership of a group that the Mesh lets through to your organisation's [Vault](access-vault.md) (see [Who can reach the bucket and the Vault](#who-can-reach-the-bucket-and-the-vault))

## What Gets Created

When you create an S3Bucket claim, the platform provisions:

- An **S3-compatible bucket** in the platform's object storage, private by default
- **Access keys in your organisation's [Vault](access-vault.md)**, in your project's folder, at the path published in the claim's status

## In the Console

Buckets are under **Storage** in the sidebar. The standard create form asks only for a project and a name, and creates a private bucket.

![The Create S3 Bucket form]({{ screenshot: s3-create }})

## Step 1: Define an S3Bucket Claim

Create a file named `bucket.yaml`:

```yaml
apiVersion: storage.cloud.stakater.com/v1
kind: S3Bucket
metadata:
  name: my-bucket
spec:
  parameters:
    access: private
```

`access` is the only parameter:

| Value | Meaning |
|-------|---------|
| `private` (default) | The bucket is reachable only over your organisation's [Mesh](create-mesh.md), and only by members of the groups allowed to S3. See [Who can reach the bucket and the Vault](#who-can-reach-the-bucket-and-the-vault). |
| `public` | The bucket is reachable from the internet. |

You cannot change `access` after the bucket is created. To switch, create a new bucket and copy the data across.

### Who can reach the bucket and the Vault

Enrolling a device on the Mesh is not enough on its own. The Mesh only routes S3 and the Vault to members of the groups that the `access` list of your `Organization` allows, and an organisation administrator manages that list:

| To reach | Your group must be in `access` with role |
|----------|------------------------------------------|
| A private bucket | `storage-user`, `admin` or `cluster-admin` |
| The Vault, to read the keys | `secrets-user`, `admin` or `cluster-admin` |

Organisation administrators can always reach the Vault. They reach a private bucket only through a group in `access`, like everyone else.

Being a member of the project is not enough: without one of these groups, connections from your device time out. Only groups count, the group must exist, and a device picks up a new group membership only when it signs in again. [Reaching kcp over the Mesh](../../cloud-user-guide/authentication/organisation-identity.md#reaching-kcp-over-the-mesh) explains each of these, with an example `access` list.

## Step 2: Apply the Claim

```bash
kubectl apply -f bucket.yaml
```

## Step 3: Verify the Bucket

Check the claim status:

```bash
kubectl get s3bucket my-bucket
```

Wait for it to become ready:

```text
NAME        SYNCED   READY   AGE
my-bucket   True     True    1m
```

The list in the console shows the same readiness:

![The S3 Buckets list in the console]({{ screenshot: s3-list }})

Open the bucket to see its endpoint and generated bucket name:

![An S3 Bucket detail page, showing the endpoint and bucket name]({{ screenshot: s3-detail }})

Or inspect the same values with `kubectl`:

```bash
kubectl get s3bucket my-bucket -o jsonpath='{.status.bucket}'
```

```json
{"name":"my-bucket-0c1a2b3c","endpoint":"s3.example.stakater.cloud","access":"private","credentials":{"delivered":true,"message":"Stored in your organization's OpenBao","secretPath":"stakater/projects/acme-my-project/buckets/my-bucket","secretStore":"acme-bao"}}
```

## Step 4: Read the Credentials

The platform generates the bucket's access keys and stores them in your organisation's [Vault](access-vault.md), in your project's folder. `status.bucket.credentials` names the exact path:

```bash
kubectl get s3bucket my-bucket -o jsonpath='{.status.bucket.credentials}'
```

```json
{"delivered":true,"message":"Stored in your organization's OpenBao","secretPath":"stakater/projects/acme-my-project/buckets/my-bucket","secretStore":"acme-bao"}
```

Read the path from left to right:

| Part | Meaning |
|------|---------|
| `stakater` | The secrets engine (mount) that holds your organisation's secrets |
| `projects/acme-my-project` | Your project's folder, named `<organisation>-<project>` |
| `buckets/my-bucket` | The entry for this bucket |

Wait for `delivered` to be `true`, then read the entry. You need to sign in to the Vault with one of your project's roles first. Any role that can see the project folder works, including the read-only ones (see [Project access](../../api-reference/public-apis/vault.md#project-access)).

1. Find the Vault address and your role:

    ```bash
    kubectl get project my-project -o jsonpath='{.status.openbao}'
    ```

    ```json
    {"available":true,"address":"https://bao.acme.mesh.example.com","secretPath":"stakater/projects/acme-my-project/","roles":["acme-my-project-rw"],"message":"Log in to your organization's OpenBao with OIDC and one of the listed roles"}
    ```

1. Read the keys in the web UI or the CLI.

    **Web UI:** open the address, choose method **OIDC**, enter your role in **Role**, and sign in. Then open **Secrets engines** → `stakater` → `projects` → `acme-my-project` → `buckets` → `my-bucket`.

    **CLI:**

    ```bash
    export BAO_ADDR=https://bao.acme.mesh.example.com
    bao login -method=oidc role=acme-my-project-rw
    bao kv get -mount=stakater projects/acme-my-project/buckets/my-bucket
    ```

!!! note
    Signing in without a role succeeds but shows you nothing in your project's folder. A sign-in lasts one hour; sign in again with the role if the Vault stops showing the folder.

If `delivered` is `false`, the `message` field says why — most often, the organisation has no Vault.

The entry holds two keys, named after the AWS SDK and CLI environment variables:

| Key | Description |
|-----|-------------|
| `AWS_ACCESS_KEY_ID` | Access key |
| `AWS_SECRET_ACCESS_KEY` | Secret key |

The bucket name and endpoint are not in the Vault entry. Take them from `status.bucket.name` and `status.bucket.endpoint`.

### Mount the credentials into a workload

Create a Secret next to your workload from the Vault keys and the bucket's status, then reference it with `envFrom` so every key becomes an environment variable:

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

### Test from your workstation

Export the keys from the Vault and the name and endpoint from the bucket's status, then use the AWS CLI. For a private bucket, run this from a device enrolled on the [Mesh](create-mesh.md), signed in as a member of a group allowed to S3 (see [Who can reach the bucket and the Vault](#who-can-reach-the-bucket-and-the-vault)):

```bash
CREDS=$(bao kv get -mount=stakater -format=json projects/acme-my-project/buckets/my-bucket | jq -r '.data.data')
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | jq -r '.AWS_ACCESS_KEY_ID')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | jq -r '.AWS_SECRET_ACCESS_KEY')
export BUCKET_HOST=$(kubectl get s3bucket my-bucket -o jsonpath='{.status.bucket.endpoint}')
export BUCKET_NAME=$(kubectl get s3bucket my-bucket -o jsonpath='{.status.bucket.name}')

aws --endpoint-url https://$BUCKET_HOST s3 ls s3://$BUCKET_NAME/
echo "hello" > hello.txt
aws --endpoint-url https://$BUCKET_HOST s3 cp hello.txt s3://$BUCKET_NAME/
aws --endpoint-url https://$BUCKET_HOST s3 ls s3://$BUCKET_NAME/
```

## Step 5: Delete the Bucket

When you no longer need the bucket, delete the claim:

```bash
kubectl delete s3bucket my-bucket
```

The platform tears down the bucket and removes the credentials from your organisation's Vault. If you copied the credentials into Secrets next to your workloads, remember to delete those too:

```bash
kubectl delete secret my-bucket
```

!!! warning
    Bucket contents are deleted when the claim is removed. Export or migrate any data you need to keep before deletion.

## What's Next?

- [Create a Postgres Database](create-postgres.md) - Provision a PostgreSQL database alongside your bucket
- [Provision a Virtual Machine](provision-virtual-machine.md) - Run compute that consumes the bucket
- [Deploy Your First App](deploy-first-app.md) - Wire the bucket into an application deployment
