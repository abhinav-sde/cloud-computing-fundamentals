# Linux for .NET Developers

Modern .NET development often involves Linux, especially when using Docker or Azure App Service for Linux.

## 1. The Linux File System
Unlike Windows (`C:\`), Linux starts at the **root (`/`)**.
- `/etc`: Configuration files.
- `/var/log`: Logs for applications and the system.
- `/home`: User folders.
- `/bin`: Executable programs.

## 2. Core Commands (Crucial List)
| Command | What it does | .NET Context |
| :--- | :--- | :--- |
| `ls -la` | List files with details | Check permissions on your published DLLs. |
| `cd` | Change directory | Navigate to your app folder. |
| `grep` | Search text | Find errors in a huge log file. |
| `top` or `htop` | Task Manager | Check CPU/RAM usage of your .NET process. |
| `systemctl` | Manage Services | Start/Stop your .NET service. |
| `chown` / `chmod` | Permissions | Fix "Access Denied" errors. |

## 3. Managing Services (systemd)
In Linux, you don't use the Windows "Services" UI. You use `systemctl`.
```bash
# Check if your .NET app is running
sudo systemctl status my-dotnet-app

# View live logs
journalctl -u my-dotnet-app -f
```

## 4. SSH: The Remote Desktop of Linux
Since Linux servers often don't have a GUI, we use **SSH (Secure Shell)** to log in via terminal.
- Use tools like **PuTTY** or the built-in Windows terminal (`ssh user@ip`).

