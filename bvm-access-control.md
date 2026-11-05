---

copyright:
  years: 2025
lastupdated: "2026-11-05"

keywords: bucket, vault, management, access control

subcollection: cloud-object-storage


---

{{site.data.keyword.attribute-definition-list}}

# Access control
{: #bvm-access-control}

Actions within a `BackupVault` are controlled in the same manner as other resources within {{site.data.keyword.cos_full}}.

See [Getting Started with IAM](/docs/cloud-object-storage?topic=cloud-object-storage-iam), [IAM overview](/docs/cloud-object-storage?topic=cloud-object-storage-iam-overview) and [Service credentials](/docs/cloud-object-storage?topic=cloud-object-storage-service-credentials) for general details on how IAM works with {{site.data.keyword.cos_short}}. IAM actions on `BackupVaults` are distinct from IAM actions on {{site.data.keyword.cos_short}} buckets. Permissions for actions on backup vaults are contained within the **Manager**, **Backup Reader** and **Backup Manager** roles.




## Granting permission for backup
{: #bvm-access-control-backup}

For a `BackupPolicy` on a source bucket to write backup data into a `BackupVault`, the source bucket must have permission to perform the `cloud-object-storage.backup-vault.sync` action on the `BackupVault`. It is done by granting the source bucket’s service-instance permission to perform this action against the `BackupVault's` service-instance. The permission is included within the **Manager**, **Backup Manager** and **Backup Reader** roles. This permission must always be present for a `BackupPolicy` to operate correctly. If this permission is revoked, then the `BackupPolicy` reports an error.


## Granting permission for restore
{: #bvm-access-control-restore}

For a Restore operation to write objects to the target bucket, the `BackupVault` must have permission to perform the `cloud-object-storage.bucket.restore_sync` operation on the target bucket. It is done by granting the source `BackupVault’s` service-instance permission to perform this action against the target bucket’s service-instance. The permission is included within the **Manager** and **Writer** roles.

