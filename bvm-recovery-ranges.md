---

copyright:
  years: 2025
lastupdated: "2026-11-05"

keywords: bucket, vault, management, recovery

subcollection: cloud-object-storage


---

{{site.data.keyword.attribute-definition-list}}

# Recovery range
{: #bvm-recovery}

When periodic backup solutions take individual **snapshots** of data for a particular point-in-time, {{site.data.keyword.cos_full_notm}} produces backup coverage of a bucket over a range of time, which provides users the ability to restore to any specific point in time contained within a `RecoveryRange`. A more granular approach provides more flexibility for users, and the ability to achieve lower Recovery Point Objectives that are not limited by the amount of time it takes to scan a bucket for changes since the last backup.

`RecoveryRanges` are created within a `BackupVault` whenever a new `BackupPolicy` targeting the `BackupVault` is set on a {{site.data.keyword.cos_full_notm}} bucket. `RecoveryRanges` receives new data as long as the associated `BackupPolicy` is enabled and active. For more information on creating and monitoring a `BackupPolicy`, see [Configuring backups](/docs/cloud-object-storage?topic=cloud-object-storage-bvm-configure).



Users can list the `RecoveryRanges` present within a `BackupVault` when using the following commands:

**Example request**

```http
GET /backup_vaults/myBackupVault/recovery_ranges HTTP/1.1
Authorization: Bearer {token}
Content-Type: application/json
Host: config.cloud-object-storage.cloud.ibm.com
```
{: codeblock}

**Example response**

```json
{
  "crn": "crn:v1:bluemix:public:cloud-object-storage:global:a1229395:8dfbcba4-e6a7-40e3-8660-20847e525436:backup-vault:mybackupvault",
  "service_instance_crn": "crn:v1:bluemix:public:cloud-object-storage:global:a1229395:8dfbcba4e6a740e3866020847e525436::",
  "time_created": "2024-06-02T12:00:00.000Z",
  "time_updated": "2024-06-02T12:00:00.000Z",
  "bytes_used": 0,
  "region": "us-south",
  "backup_vault_name": "mybackupvault"
}
```



## A RecoveryRange Retention
{: #bvm-recovery-range-retention}

`RecoveryRanges` have a mandatory retention configuration that is set initially that uses the `BackupPolicy`, and can be updated afterward on the `BackupVault`. The retention configuration consists of a `DeleteAfterDays` value, which controls the number of days to retain backup coverage for a particular point-in-time. It effectively limits the number of days into the past that the `RecoveryRange`’s startTime can extend to. Data that falls past the `RecoveryRanges` startTime is deleted in the background. Full deletion of a RecoveryRange occurs when the associated `BackupPolicy` is deleted and all data in the `RecoveryRange` is deleted by using its retention configuration.

**Example request**

```http
GET /backup_vaults/myBackupVault/recovery_ranges/44d3dd41-d616-4d25-911a-9ef7fbf28aef HTTP/1.1
Authorization: Bearer {token}
Content-Type: application/json
Host: config.cloud-object-storage.cloud.ibm.com
```
{: codeblock}

**Example response**

```json
{
  "recovery_range_id": "6ff0d31c-7583-4463-8ae5-208752f5769c",
  "source_resource_crn": "crn:v1:bluemix:public:cloud-object-storage:global:a1229395:8dfbcba4e6a740e3866020847e525436:bucket:sourcebucket",
  "backup_policy_name": "myBackupPolicy",
  "range_start_time": "2024-06-04T12:00:00.000Z",
  "range_end_time": "2024-06-05T12:00:00.000Z",
  "range_create_time": "2024-06-04T12:00:00.000Z",
  "retention": {
    "delete_after_days": 100
  }
}
```

---


