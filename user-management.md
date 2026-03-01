#  User & Group Management

## User Commands

| Command           | Description          |
| ----------------- | -------------------- |
| `sudo`            | Run command as admin |
| `useradd -m user` | Create new user      |
| `su user`         | Switch user          |
| `whoami`          | Current user         |

## User Information Files

```
cat /etc/passwd
cat /etc/group
```

## Group Management

| Command                  | Description       |
| ------------------------ | ----------------- |
| `groupadd devops`        | Create group      |
| `gpasswd -a user devops` | Add user to group |

## Permissions

| Command            | Description  |
| ------------------ | ------------ |
| `chown user file`  | Change owner |
| `chgrp group file` | Change group |

