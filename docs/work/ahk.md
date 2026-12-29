# ahk


## change default inputmethod


```
TargetApps := ["Code.exe", "gvim.exe"]
global LastHwnd := 0
SetTimer(WatchWindowSwitch, 100)
WatchWindowSwitch() {
    global LastHwnd

    try {
        CurrentHwnd := WinGetID("A")
    } catch {
        return
    }


    if (CurrentHwnd != LastHwnd) {
        LastHwnd := CurrentHwnd

        try {
            CurrentProcess := WinGetProcessName(CurrentHwnd)
        } catch {
            return
        } 

        for app in TargetApps {
            if (CurrentProcess = app) {
                PostMessage(0x0050, 0, 0x0409, , CurrentHwnd)
                break
            }
        }

    }

}
```


## clipboardToImageFile

```
#Include "Gdip_All.ahk"
 ; https://github.com/buliasz/AHKv2-Gdip

^!q::
{
 Send "#{PrintScreen}"
Sleep 1000

FilePath := "D:\work_image\" A_Now ".png"
clipboardToImageFile(FilePath)
sleep 1000
}

clipboardToImageFile(filePath) {
 pToken  := Gdip_Startup()
 pBitmap := Gdip_CreateBitmapFromClipboard() ; Clipboard -> bitmap
 Gdip_SaveBitmapToFile(pBitmap, filePath)    ; Bitmap    -> file
 Gdip_DisposeImage(pBitmap)
Gdip_Shutdown(pToken)
}
```