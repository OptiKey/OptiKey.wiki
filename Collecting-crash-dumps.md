If you are experiencing any crashes, we will first ask you to share logs. If these are not showing us the cause of the crash, it may be helpful to set up Windows error reporting as follows...

1. Open the Windows registry editor (press the Windows key and type "Registry" or press Win+R and type "regedit" and hit Enter)
2. Navigate to the following path: (you can paste this path into the registry editor at the top)

`HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`

3. Create a new key (right click on the right hand pane, New -> Key) and call it "LocalDumps"
   - (if it already exists, just click on it to navigate inside)
4. Inside LocalDumps, create a key named "OptikeyPro.exe" (or OptikeyChat.exe, OptikeyMouse.exe, etc)

<img width="1046" height="620" alt="screenshot showing context menu in Windows Registry Editor" src="https://github.com/user-attachments/assets/24c4b2d1-59c1-4100-9ccb-8e6d11b18950" />

## Optional config
- To get extra detailed logs, add a DWORD `DumpType=2`. This makes a file over 300MB per crash (compared to ~30MB for `DumpType=1`)
- To change the path where dumps are stored, add a String `DumpFolder`. Otherwise they will be saved in `%LOCALAPPDATA%\CrashDumps`.
- To change the number of crash dumps saved, add a `DWORD`. The default is 10 (after this, the oldest crash dump will be deleted).

<img width="499" height="185" alt="screenshot showing the optional config described in the text" src="https://github.com/user-attachments/assets/b6b2c1d3-5346-435c-a96b-f6a799ff2bf5" />


Next time you experience a crash, a dump file will be created in the following folder, or wherever you specified: 
`%LOCALAPPDATA%\CrashDumps`
