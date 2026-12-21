# Crusoe (CMK + Crusoe Object Storage)

What differs from the general setup. Everything else follows SKILL.md as written.

## Cluster

- **StorageClass.** The CSI add-on installs the `ssd.csi.crusoe.ai` driver but no StorageClass,
  so Step 2 finds none. Offer this one as the default [confirm]:

  ```bash
  K apply -f - <<'YAML'
  apiVersion: storage.k8s.io/v1
  kind: StorageClass
  metadata:
    name: crusoe-ssd
    annotations: {storageclass.kubernetes.io/is-default-class: "true"}
  provisioner: ssd.csi.crusoe.ai
  reclaimPolicy: Delete
  volumeBindingMode: WaitForFirstConsumer
  allowVolumeExpansion: true
  YAML
  ```

  Then register it in Step 5 with `--storage-class crusoe-ssd`.
- **Node labels.** Set the role labels and `oh-instance-type` on the node pools in the Crusoe
  console, so they survive node replacement. A 4 vCPU / 16 GiB node type fits every role.

## Storage

- **Endpoint:** `https://object.<location>.crusoecloudcompute.com`, in the cluster's location.
  It is **private**: it answers only from inside that location, so take Step 3's
  [Private endpoint](../../SKILL.md#private-endpoint) path.
- **Region:** leave it blank (`us-east-1`).
- **Bucket:** create `<customer_bucket_name>` in the Crusoe console, in the cluster's location,
  before `storage connect`.
- **Access key:** in the Crusoe console, **Admin** (bottom left) → **Security** → **Object Storage
  Keys** → **Create**. A key works for every bucket in the organization.

## Spark jobs

Crusoe Object Storage rejects `If-Match` on reads. When you create a Spark job after setup, add
this to its Spark configuration:

```
spark.hadoop.fs.s3a.change.detection.mode=client
```

Size executors to fit what the worker nodes have left after the data plane's own pods: on 4 vCPU
nodes, 1 core and 2g per executor.
