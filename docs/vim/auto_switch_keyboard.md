# auto switch keyboard

## vim

smartim.vim

## vscode


### macos

Auto Switch Input Method: Obtain IMCmd

```
/usr/local/bin/im-select
```


Auto Switch Input Method: Switch IMCmd

```
/usr/local/bin/im-select {im} && /usr/local/bin/im-select com.apple.keylayout.ABC
```

### windows

download im-select.exe from [here](https://github.com/daipeihust/im-select/raw/master/win/out/x86/im-select.exe)


configuration in vim plugin


```
"vim.autoSwitchInputMethod.enable": true,
"vim.autoSwitchInputMethod.defaultIM": "1033",
"vim.autoSwitchInputMethod.obtainIMCmd": "C:\\Git\\cmd\\im-select.exe",
"vim.autoSwitchInputMethod.switchIMCmd": "C:\\Git\\cmd\\im-select.exe {im}",
```



## pycharm

install `ideavim` and `ideavim extensions`

open ~/.ideavim

```
set keep-english-in-normal
```

其它可选指令:

set keep-english-in-normal 开启输入法自动切换功能(默认)

set keep-english-in-normal-and-restore-in-insert 回到insert模式时恢复输入法

set nokeep-english-in-normal-and-restore-in-insert 保留输入法自动切换功能，但是回到insert模式不恢复输入法

set nokeep-english-in-normal 关闭输入法自动切换功能
