# IIS (Internet Information Services)

IIS is the cornerstone of .NET application hosting on Windows.

## 1. The Architecture of IIS
- **W3SVC (World Wide Web Publishing Service)**: The management service that controls IIS.
- **HTTP.sys**: A kernel-mode driver that listens for HTTP requests. It's extremely fast because it processes requests before they even reach the user-mode application.

## 2. Application Pools (Isolation)
Every .NET app in IIS runs inside an **Application Pool**.
- **Process Isolation**: Each App Pool has its own `w3wp.exe` worker process.
- **Security**: You can assign a different user identity to each App Pool (e.g., one app can access a folder, another cannot).
- **Recycling**: You can set an App Pool to restart automatically every 24 hours to clear memory leaks.

## 3. Management via CLI (appcmd)
As a developer, you might need to automate IIS. `appcmd` is the tool for this.
```powershell
# List all websites
appcmd list site

# Stop a website
appcmd stop site "MyWebsite"

# Change an App Pool setting
appcmd set apppool "MyAppPool" /managedRuntimeVersion:v4.0
```

## 4. Key Configuration Files
- **applicationHost.config**: The master configuration for the whole server (found in `C:\Windows\System32\inetsrv\config`).
- **web.config**: The specific configuration for your application (found in your app's root folder).

