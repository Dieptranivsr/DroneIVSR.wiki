## The script runs automatically every time we start my computer.

Add the startup bat script to this folder: C:\Users\ ${User} \AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup

```shell
$drive = Get-CimInstance -ClassName Win32_DiskDrive | Where-Object { $_.Model -like "*1000*" }; wsl --mount $($drive.DeviceID) --partition 1 --type ext4
```