# Isolated restore verification

A checklist for testing a Proxmox backup without replacing the running guest.

1. Record the guest type, backup timestamp, archive size and required storage. Check free disk space and RAM on the target.
2. Select an unused guest ID. Keep automatic startup disabled and isolate the restored guest from the production network before booting.
3. Start the copy and check the boot log, expected filesystems and application services.
4. Open a known test file or run a read-only application check. Compare the result with a reference from the backup date.
5. Record the elapsed time, missing dependencies and any manual steps. Shut down the test copy after verification.

| Evidence | Record during the test |
| --- | --- |
| Recovery point | Archive timestamp and age |
| Recovery time | Start of restore to first successful application check |
| Integrity | Expected and observed result |
| Decision | Pass, partial or failed, with reason |

A ZFS mirror protects against a disk failure. The restore check covers a different question — whether an earlier application state can be recovered.
