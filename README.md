# AWS MGN Windows EC2 Migration

Migrate a Windows EC2 instance from AWS Account A to AWS Account B using AWS Application Migration Service (MGN).

## Overview

This repository documents a real-world migration performed using AWS MGN.

### Migration Flow

```text
Source EC2
    ↓
MGN Agent
    ↓
Replication Server
    ↓
Staging Volumes
    ↓
Test Instance
    ↓
Cutover Instance
```

## Lifecycle

```text
Not Ready
↓
Ready for Testing
↓
Test in Progress
↓
Ready for Cutover
↓
Cutover in Progress
↓
Cutover Complete
```

## Lessons Learned

- Linux replication server is expected
- Source EC2 is not deleted after cutover
- MGN uses the DEFAULT launch template version
- Public IP and key pair must be configured before test launch
- Same Windows credentials are preserved after migration

## Documentation

| Document | Description |
|-----------|-------------|
| Prerequisites | Environment preparation |
| Agent Installation | Register source server |
| Replication | Monitor replication lifecycle |
| Test Launch | Validate migration |
| Cutover | Production migration |
| Troubleshooting | Common issues and fixes |

## Migration Outcome

✅ Replication Successful

✅ Test Launch Successful

✅ RDP Validation Successful

✅ Applications Preserved

✅ Credentials Preserved

✅ Cutover Successful
