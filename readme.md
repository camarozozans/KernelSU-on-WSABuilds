# KernelSU on WSABuilds

一个基于 KernelSU 的 WSA root 方案；基于[WSABuilds](https://github.com/MustardChef/WSABuilds)修改

> [!Caution]
> 该方案存在主动绕过或削弱一项用于防御推测执行漏洞的缓解措施。请勿在生产环境或者对侧信道安全有严格的要求下使用！
> 参阅[x86_64支持](https://kernelsu.org/zh_CN/guide/x86_64-support.html)

## 使用
从[此处](https://github.com/MustardChef/WSABuilds/releases/download/Windows_11_2407.40000.4.0_LTS_8/WSA_2407.40000.4.0_x64_Release-Nightly-NoGApps-NoAmazon.7z)下载无magisk的构建版本
用[initrd-wsa-ksu.img](initrdLoader/initrd-wsa-ksu.img)替换 Tools/initrd.img
双击run.bat安装

若无法使用请自行构建 initrd.img
完整构建见 [Fullbuild.md](Fullbuild.md)
