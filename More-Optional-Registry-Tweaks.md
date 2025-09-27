#### Registry tweaks you might want to add based on personal preference
Just add the respective line to your startup script file

-----------


## Taskbar Alignment (Windows 11)
#### Left: 
```cmd
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v "TaskbarAl" /t REG_DWORD /d 0 /f
```

#### Center:
```cmd
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v "TaskbarAl" /t REG_DWORD /d 1 /f
```