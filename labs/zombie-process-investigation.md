# Zombie Process Investigation

## Objective
Identify zombie processes and determine which parent process must reap them.

## Inspect

```bash
ps -eo pid,ppid,stat,etime,cmd | awk '$3 ~ /^Z/'
ps -o pid,ppid,stat,cmd -p ZOMBIE_PID
ps -o pid,ppid,stat,cmd -p PARENT_PID
pstree -aps ZOMBIE_PID
```

Replace the example identifiers with observed PIDs.

## Understand
A zombie has exited but its parent has not yet collected its exit status. It does not consume normal running CPU time, but retains a process-table entry. Killing the zombie itself is not effective because it has already exited.

## Diagnose
Inspect the parent process, its logs and whether it is responsive. Determine whether the condition is transient or recurring and whether many zombies are accumulating.

## Safety
Do not kill a parent process without understanding its role and impact. For a managed service, follow its restart and recovery procedure.

## Completion criteria
Record zombie PID, parent PID, state, count and a justified remediation path—or document that no zombies were present.