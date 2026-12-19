# 校验安装文件

在同一版 Release 的 Assets 下载所需文件和 `SHA256SUMS.txt`，放入同一个文件夹。校验文件的每行左边是 SHA-256，右边是对应文件名。

## Windows PowerShell

在下载目录打开 PowerShell，按需执行对应行。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\WhiteSky-3.7.1-Windows-x64.zip'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\WhiteSky-0.3.0.apk'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\WhiteSky-0.3.0-Android-LGPL.zip'
```

只核对已下载的文件。哈希值应为 64 位十六进制字符，大小写不影响结果。请校验整个 ZIP 或 APK，不能把 ZIP 内 EXE 的值与压缩包相比。也可查看 [本版校验清单](../SHA256SUMS.txt)。

## Android 签名

使用 Android SDK Build Tools 的 [apksigner](https://developer.android.com/tools/apksigner) 可检查 APK。

```text
apksigner verify --verbose --print-certs WhiteSky-0.3.0.apk
```

要求验证通过，且签名证书 SHA-256 与本版指纹一致。证书指纹用于辨认签名，和安装文件本身的 SHA-256 是两个值。

```text
E36EA838A8EFD9D378A64EC260F2366A89FAB933C6DF7439C34C49B919330839
```

本版包名为 `com.whitesky.companion`，版本代码 4。Windows 主程序未做 Authenticode 签名。哈希只能核对文件是否和清单相同，请核实发布仓库、发布者和版本。若不一致或签名失败，请停止安装，重新从可信发布页下载并按 [安全反馈说明](../SECURITY.md) 报告。
