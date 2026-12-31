# Umask and Default Permissions

## Objective
Understand how umask affects newly created files and directories without changing system-wide policy.

## Inspect

```bash
umask
umask -S
id
```

## Isolated experiment

```bash
lab_dir=$(mktemp -d)
(
  umask 027
  touch "$lab_dir/sample-file"
  mkdir "$lab_dir/sample-dir"
  stat -c '%A %a %n' "$lab_dir/sample-file" "$lab_dir/sample-dir"
)
rm -r -- "$lab_dir"
```

The cleanup command targets only the temporary directory created by this lab. Verify its value before removing it if you adapt the commands.

## Understand the result
Regular files normally start from mode 666 and directories from 777; umask removes permission bits. A umask of 027 commonly yields 640 files and 750 directories.

## Important distinction
Existing file permissions are not retroactively changed by umask. ACLs, default ACLs, application behavior and parent directory permissions can further affect access.

## Safety
Do not modify global shell profiles or service unit settings during this experiment.

## Completion criteria
Explain the observed file and directory modes and calculate the effect of a different umask value.