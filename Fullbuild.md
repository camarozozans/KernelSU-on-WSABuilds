# KernelSU on WSABuilds

一个基于 KernelSU 的 WSA root 方案；基于[WSABuilds](https://github.com/MustardChef/WSABuilds)修改

> [!Caution]
> 该方案存在主动绕过或削弱一项用于防御推测执行漏洞的缓解措施。请勿在生产环境或者对侧信道安全有严格的要求下使用！

## 构建

> 该构建仅在内核版本 `5.15.104-windows-subsystem-for-android-20230927+` 证实有效

### 环境

准备依赖与工具链
```bash
sudo apt update
sudo apt install -y \
  build-essential git bc bison flex \
  libssl-dev libelf-dev libncurses-dev \
  python3 rsync cpio kmod binutils \
  curl xz-utils zlib1g-dev
```
确保你的系统具有Clang-12环境 `clang version 12.0.1`；如果没有，则从官方库拉取
```bash
wget https://github.com/llvm/llvm-project/releases/download/llvmorg-12.0.1/clang+llvm-12.0.1-x86_64-linux-gnu-ubuntu-16.04.tar.xz
tar xf clang+llvm-12.0.1-x86_64-linux-gnu-ubuntu-16.04.tar.xz
export PATH="$HOME/clang+llvm-12.0.1-x86_64-linux-gnu-ubuntu-/bin:$PATH"

clang --version
ld.lld --version
llvm-ar --version
```

### 从官方库拉取 `对应版本的WSA内核` & `KernelSU` 源码

```bash
git clone --depth 1 --branch android-lts/latte-2/5.15.104.4 https://github.com/microsoft/WSA-Linux-Kernel.git

git clone https://github.com/tiann/KernelSU.git
git -C ./KernelSU checkout --detach cfc60f8d9a29a5e7a5d458e04b8810af6123f72b
```
### 应用补丁
从仓库下载并应用patch
```bash
git -C ./KernelSU apply --check \
  "$(realpath 0001-wsa-5.15.104-kernelsu.patch)" &&
git -C ./KernelSU apply \
  "$(realpath 0001-wsa-5.15.104-kernelsu.patch)"

git -C ./KernelSU diff --stat
```

### 完整编译 WSA 内核构建树

从["此处"(https://github.com/MustardChef/WSABuilds/releases)]下载无magisk的构建版本备用 (当前版本为 `WSA_2407.40000.4.0_x64` )
复制 `Tools/kernel` 到你看得到的的地方

提取.config并放到ksu目录
```bash
./WSA-Linux-Kernel/scripts/extract-ikconfig ./kernel > wsa-build.config
cp wsa-build.config ./WSA-Linux-Kernel/.config
```

编译`WSA-Linux-Kernel`
```bash
cd ./WSA-Linux-Kernel
make ARCH=x86_64 LLVM=1 LLVM_IAS=1 olddefconfig
make -j"$(nproc)" ARCH=x86_64 LLVM=1 LLVM_IAS=1

make \
  ARCH=x86_64 LLVM=1 LLVM_IAS=1 \
  INSTALL_HDR_PATH="./usr" \
  headers_install
```

检查构建版本
```bash
make -s -C "$KERNEL_DIR" \
  ARCH=x86_64 LLVM=1 LLVM_IAS=1 \
  kernelrelease

test -s "./vmlinux"
test -s "./Module.symvers"
test -s "./usr/include/linux/unistd.h"
```

```
5.15.104-windows-subsystem-for-android-20230927+
```

### 编译.ko

返回上级目录，编译.ko和MODPOST：
```bash
bash verify-wsa-core-symbols.sh ./KernelSU ./WSA-Linux-Kerne
```
如果完成，你应该会看到
```
PASS: all 59 bridged symbols and kallsyms direct references are absent.

PASS: complete module build and final symbol check.
Module: /path/to/kernelsu.ko  # 编译后得到的产物
```
检查 `vermagic`
```bash
modinfo -F vermagic ".KernelSU/kernel/kernelsu.ko"
sha256sum ".KernelSU/kernel/kernelsu.ko"
```

```
5.15.104-windows-subsystem-for-android-20230927+ SMP preempt mod_unload modversions
```

### 打包并替换initrd.img

从 `WSA_2407.40000.4.0_x64` 中复制 `Tools/initrd.img` 到 `initLoader` 目录

开始打包initrd.img
```bash
cp ./KernelSU/kernel/kernelsu.ko ./initrdLoader/kernel.ko
bash ./initrdLoader/initrdLoader.sh "initrd.img"
```

```
PASS: non-PID-1 loader guard; no module loaded during this check.
PASS: original init preserved byte-for-byte; static ELF64 x86_64 loade
```

用生成的 `initrd-wsa-ksu.img` 替换掉 `WSA_2407.40000.4.0_x64` 的 `Tools/initrd.img`
运行 `run.bat`
