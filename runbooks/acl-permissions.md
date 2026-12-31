# ACL and Permission Diagnosis

## Inspect path traversal and ownership
```bash
namei -l /path/to/target
stat /path/to/target
getfacl -p /path/to/target
id service-user
```

## Diagnose
Linux access depends on directory traversal permissions, file mode bits, ownership, ACLs, and possibly SELinux/AppArmor policy. Inspect every parent directory, not only the final file.

## Remediate safely
- Confirm the intended service account and required access.
- Prefer a narrow owner/group or ACL change.
- Avoid `chmod -R 777` and broad recursive ownership changes.
- Preserve existing ACLs and document the exact path changed.
- Check mandatory access control logs if Unix permissions look correct.

## Verify
Test access as the actual service identity where safe, then check application logs. Confirm unrelated paths did not become more permissive.
