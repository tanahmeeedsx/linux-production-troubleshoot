# Access Control List Inspection

## Objective
Inspect POSIX ACLs when traditional owner/group/other mode bits do not explain access.

## Inspect a known path

```bash
getfacl -p /path/to/approved/file
namei -l /path/to/approved/file
stat -c '%A %a %U:%G %n' /path/to/approved/file
```

Use a file you own or are explicitly authorized to inspect.

## Isolated ACL experiment
If the `acl` package is installed, create a temporary directory and test ACL behavior there. First check `command -v setfacl getfacl`; do not install packages on a production host without approval.

```bash
lab_dir=$(mktemp -d)
touch "$lab_dir/sample"
setfacl -m u:$(id -un):rw "$lab_dir/sample"
getfacl -p "$lab_dir/sample"
```

Remove only the temporary lab directory after verifying its path.

## Interpretation
- A trailing `+` in `ls -l` often indicates extended ACLs.
- The ACL mask can limit effective named-user and group permissions.
- Parent directory execute/search permission is required to traverse a path.

## Safety
Do not apply recursive ACL changes to system paths. Record existing ACLs before any approved modification.

## Completion criteria
Explain the owner mode, named entries, mask and effective permissions from the output.