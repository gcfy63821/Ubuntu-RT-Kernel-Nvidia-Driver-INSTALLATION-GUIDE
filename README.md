# 配置 Franka Panda 及实时内核记录

## 设备信息

- **设备 a**: Ubuntu 22.04, 4090+集显, 控制 FR3 双臂
- **设备 b**: Ubuntu 20.04, 3090, FR3 单臂

参考文档: https://frankarobotics.github.io/docs/libfranka/docs/real_time_kernel.html#realtime-kernel-setup

---

## 安装 RT 内核

### 1. 安装依赖

```bash
sudo apt update
sudo apt upgrade -y
sudo apt-get install build-essential bc curl ca-certificates gnupg2 libssl-dev lsb-release libelf-dev bison flex dwarves zstd libncurses-dev
```

### 2. 下载内核文件

**注意**: 下载的内核版本应接近当前通用内核版本！

#### Ubuntu 20.04

使用 5.15.85 版本（推荐）：

```bash
curl -SLO https://www.kernel.org/pub/linux/kernel/v5.x/linux-5.15.85.tar.xz
curl -SLO https://www.kernel.org/pub/linux/kernel/v5.x/linux-5.15.85.tar.sign
curl -SLO https://www.kernel.org/pub/linux/kernel/projects/rt/5.15/older/patch-5.15.85-rt55.patch.xz
curl -SLO https://www.kernel.org/pub/linux/kernel/projects/rt/5.15/older/patch-5.15.85-rt55.patch.sign
```

#### Ubuntu 22.04

使用 6.8 版本：

```bash
curl -LO https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.8.tar.xz
curl -LO https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.8.tar.sign
curl -LO https://www.kernel.org/pub/linux/kernel/projects/rt/6.8/older/patch-6.8-rt8.patch.xz
curl -LO https://www.kernel.org/pub/linux/kernel/projects/rt/6.8/older/patch-6.8-rt8.patch.sign
```

解压文件：

```bash
xz -d *.xz
```

### 3. 验证文件完整性

#### 3.1 使用 gpg2 验证 .tar 归档文件

```bash
gpg2 --verify linux-*.tar.sign
gpg2 --verify patch-*.patch.sign
```

#### 3.2 下载公钥

如果输出类似以下内容：

```
gpg: assuming signed data in 'linux-4.14.12.tar'
gpg: Signature made Fr 05 Jan 2018 06:49:11 PST using RSA key ID 6092693E
gpg: Can't check signature: No public key
```

则使用上述输出中的密钥 ID 下载公钥：

```bash
gpg2 --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 6092693E
```

对于补丁文件，同样操作：

```bash
gpg2 --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 2872E4CC
```

最终应看到类似以下输出：

```
gpg: assuming signed data in 'linux-4.14.12.tar'
gpg: Signature made Fr 05 Jan 2018 06:49:11 PST using RSA key ID 6092693E
gpg: Good signature from "Greg Kroah-Hartman <gregkh@linuxfoundation.org>"
gpg:                 aka "Greg Kroah-Hartman <gregkh@kernel.org>"
gpg:                 aka "Greg Kroah-Hartman (Linux kernel stable release signing key) <greg@kroah.com>"
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
```

### 4. 编译内核

#### 4.1 解压源代码并应用补丁

```bash
tar xf linux-*.tar
cd linux-*/
patch -p1 < ../patch-*.patch
```

#### 4.2 复制当前启动的内核配置作为新 RT 内核的默认配置

```bash
cp -v /boot/config-$(uname -r) .config
```

#### 4.3 使用配置作为默认值来配置构建

```bash
make olddefconfig
make menuconfig
```

#### 4.4 配置抢占模型

1. **General Setup > Preemption Model** 选择 **Fully Preemptible Kernel (Real-Time)**

2. **Cryptographic API > Certificates for signature checking** (列表最底部) > **Provide system-wide ring of trusted keys > Additional X.509 keys for default system keyring**
   - 从提示中删除 "debian/canonical-certs.pem" 并按 Ok
   - 保存配置到 .config 并退出 TUI

3. **配置 config 文件**

```bash
gedit .config
```

注释掉包含以下参数的行：

```
CONFIG_SYSTEM_TRUSTED_KEYS=""
CONFIG_SYSTEM_REVOCATION_KEYS=""
CONFIG_MODULE_SIG_KEY=""
```

并修改以下行：

```
SYSTEM_BLACKLIST_KEYRING=N
```

参考: https://askubuntu.com/questions/1327749/error-in-compiling-installing-realtime-kernel-on-ubuntu-20-04-2-lts

#### 4.5 编译内核

```bash
make -j$(nproc) deb-pkg
```

**注意**: 对于注释的参数，选择默认值

**注意**: 如果遇到 git 相关错误，在 linux-6.8 文件夹中执行：

```bash
git init
git add .
git commit -m "Initial commit"
```

然后重新执行 `make`。

#### 4.6 安装新创建的包

```bash
sudo dpkg -i ../linux-headers-*.deb ../linux-image-*.deb
```

然后重启进入实时内核。

**注意**: 如果无法进入 grub，请在 UEFI 中禁用 Fast Boot。

### 5. 验证新内核

```bash
uname -a
cat /sys/kernel/realtime
```

`/sys/kernel/realtime` 应存在并输出数字 `1`。

### 6. 允许用户为其进程设置实时权限

```bash
sudo addgroup realtime
sudo usermod -a -G realtime $(whoami)
```

在 `/etc/security/limits.conf` 中为 realtime 组添加以下限制：

```
@realtime soft rtprio 99
@realtime soft priority 99
@realtime soft memlock 102400
@realtime hard rtprio 99
@realtime hard priority 99
@realtime hard memlock 102400
```

---

## 安装 NVIDIA 驱动

参考: 
- https://codeleading.com/article/88935871644/
- https://blog.csdn.net/heqingchun16/article/details/133785391

### 1. 在通用内核上安装 NVIDIA 驱动

到英伟达官网下载 `.run` 文件，在非 RT 内核上手动安装。

- 在 22.04 电脑上选择 **580.95.05**

### 2. 在实时内核上安装 NVIDIA 驱动

**注意**: 驱动版本应与通用内核中的版本相同。

创建脚本并使用 bash 运行（`sudo bash *.sh`）：
修改文件名与安装文件对应。

```bash
#!/bin/bash

BUILD_BASE=`pwd`
NV_FILE="NVIDIA-Linux-x86_64-535.65.01.run"  # modify this .run file to what you downloaded and installed before
# NV_URL="https://us.download.nvidia.cn/XFree86/Linux-x86_64/430.50/${NV_FILE}"  # If you have downloaded the installation file before, you don't have to download from the Internet again. Otherwise, it will be very slow.
NEED_TO_COMPILE_NV_KO=1

function clean_env() {

    [ -d ./${NV_DIR} ] && rm -rf ./${NV_DIR}
}

function check_env() {
    
    # check if in rt kernel
    uname -r | grep rt 1>/dev/null 2>&1 
    if [ $? -ne 0 ]
    then
        echo "Not in rt kernel, Please install apollo kernel and reboot machine first."
        exit 2
    fi

    # check if nv ko already in kernel
    if [ ! -f /lib/modules/`uname -r`/kernel/drivers/video/nvidia.ko ]
    then
        export NEED_TO_COMPILE_NV_KO=1
    fi
}

function prepare_nv() {

    ## download nv install file from nvidia home page 
    #if [ ! -f ./${NV_FILE} ]
    #then
    #   echo "Downloading ${NV_FILE} from nvidia website..."
    #    wget ${NV_URL} -O ${NV_FILE}
    #    if [ $? -ne 0 ]
    #    then
    #        echo "Downloading ${NV_FILE} failed, please check your network connection!"
    #        rm -rf ./${NV_FILE}
    #        exit 1
    #    fi
    #fi
    ########### You do not need this function if you have already download the .run file ############

    # +x 
    chmod +x ./${NV_FILE}
    echo "Extracting nvidia install run file..."
    ./${NV_FILE} -x 1>/dev/null 2>&1
    NV_DIR="`echo ${NV_FILE} | awk -F '.run' '{print $1}'`"
    NV_VERSION="`echo ${NV_FILE} | awk -F '-' '{print $4}' | awk -F '.run' '{print $1}'`"

    export NV_DIR
    export NV_VERSION
    export NVIDIA_SOURCE="${NV_DIR}/kernel"
}

function install_lib() {
   
    NV_LIB_OUTPUT_PATH="/usr/lib/x86_64-linux-gnu/"
    NV_BIN_OUTPUT_PATH="/usr/bin/"

    [ -f ./${NV_DIR}/libnvidia-ml.so.${NV_VERSION} ] && /bin/cp -f ./${NV_DIR}/libnvidia-ml.so.${NV_VERSION} ${NV_LIB_OUTPUT_PATH}
    [ -f ./${NV_DIR}/libnvidia-fatbinaryloader.so.${NV_VERSION} ] && /bin/cp -f ./${NV_DIR}/libnvidia-fatbinaryloader.so.${NV_VERSION} ${NV_LIB_OUTPUT_PATH}
    [ -f ./${NV_DIR}/libnvidia-ptxjitcompiler.so.${NV_VERSION} ] && /bin/cp -f ./${NV_DIR}/libnvidia-ptxjitcompiler.so.${NV_VERSION} ${NV_LIB_OUTPUT_PATH}
    [ -f ./${NV_DIR}/libcuda.so.${NV_VERSION} ] && /bin/cp -f ./${NV_DIR}/libcuda.so.${NV_VERSION} ${NV_LIB_OUTPUT_PATH}
    [ -f ./${NV_DIR}/nvidia-modprobe ] && /bin/cp -f ./${NV_DIR}/nvidia-modprobe ${NV_BIN_OUTPUT_PATH}
    [ -f ./${NV_DIR}/nvidia-smi ] && /bin/cp -f ./${NV_DIR}/nvidia-smi ${NV_BIN_OUTPUT_PATH}

    chmod +x /usr/bin/nvidia*
    chmod +s /usr/bin/nvidia-modprobe

    # link for nvidia
    /bin/rm -rf /usr/lib/x86_64-linux-gnu/libnvidia-ml.so.1  /usr/lib/x86_64-linux-gnu/libnvidia-ml.so
    /bin/ln -s /usr/lib/x86_64-linux-gnu/libnvidia-ml.so.${NV_VERSION} /usr/lib/x86_64-linux-gnu/libnvidia-ml.so.1
    /bin/ln -s /usr/lib/x86_64-linux-gnu/libnvidia-ml.so.1 /usr/lib/x86_64-linux-gnu/libnvidia-ml.so

    /bin/rm -rf /usr/lib/x86_64-linux-gnu/libcuda.so  /usr/lib/x86_64-linux-gnu/libcuda.so.1
    /bin/ln -s /usr/lib/x86_64-linux-gnu/libcuda.so.${NV_VERSION} /usr/lib/x86_64-linux-gnu/libcuda.so.1
    /bin/ln -s /usr/lib/x86_64-linux-gnu/libcuda.so.1 /usr/lib/x86_64-linux-gnu/libcuda.so

    # take effect
    /sbin/ldconfig 1>/dev/null 2>&1
}

function build_nv() {

    if [ ${NEED_TO_COMPILE_NV_KO} == 0 ]
    then
        return
    fi

    NVIDIA_MOD_REL_PATH='kernel/drivers/video'
    NVIDIA_OUTPUT_PATH="/lib/modules/`uname -r`/${NVIDIA_MOD_REL_PATH}"
    CPUNUM=`cat /proc/cpuinfo | grep processor | wc | awk -F " " '{print $1}'`

    export IGNORE_PREEMPT_RT_PRESENCE=true
    cd ${NVIDIA_SOURCE} && make -j ${CPUNUM} module
    cd ${BUILD_BASE}

    unset IGNORE_PREEMPT_RT_PRESENCE

    mkdir -p ${NVIDIA_OUTPUT_PATH}

    [ -f ${NVIDIA_SOURCE}/nvidia.ko ] && cp ${NVIDIA_SOURCE}/nvidia.ko ${NVIDIA_OUTPUT_PATH}
    [ -f ${NVIDIA_SOURCE}/nvidia-modeset.ko ] && cp ${NVIDIA_SOURCE}/nvidia-modeset.ko ${NVIDIA_OUTPUT_PATH}
    [ -f ${NVIDIA_SOURCE}/nvidia-drm.ko ] && cp ${NVIDIA_SOURCE}/nvidia-drm.ko ${NVIDIA_OUTPUT_PATH}
    [ -f ${NVIDIA_SOURCE}/nvidia-uvm.ko ] && cp ${NVIDIA_SOURCE}/nvidia-uvm.ko ${NVIDIA_OUTPUT_PATH}

    depmod -a
}

# check environment
check_env

# prepare for nvidia
prepare_nv

# build nvidia.ko
build_nv

# install user lib
install_lib

# clean environment
clean_env

echo "Done to install nvidia kernel driver and user libraries."
```

---

## 注意事项

### NVIDIA 驱动安装

- 安装 NVIDIA 驱动时需要先禁用 nouveau。如果禁用后，HDMI 线插在主板上，可能重启会没有显示，这时需要把 HDMI 插在显卡上。当卡在 tty 界面无法操作时，重启或按 `Ctrl+Alt+Del`。

- 在安装了 RT 内核后，在安装 NVIDIA 驱动的第二步时如果发现无法进入系统（HDMI 插在显卡上时循环登录，插在主板上时黑屏），这时可以使用命令行界面（按 `Ctrl+Alt+F3` 从当前会话切换到 tty3 文本控制台，按 `Ctrl+Alt+F2` 切换回来）来执行 `sudo bash *.sh`。也就是说，先在 generic 内核上把文件拷进去，再进入 RT 内核的命令行界面执行。

### 网络驱动

- 安装完 RT 内核后，无线网卡驱动可能会失效，可以使用有线网。

- 安装 RT 内核后若也连不上有线网，进行有线网卡驱动更换：
  - 参考: https://zhuanlan.zhihu.com/p/609383857
  - 驱动下载方式: 在 Google 搜索网卡型号，找到对应的 https://www.realtek.com/ 中的下载链接
  - 修改配置: 按照专栏步骤操作即可，如果 `/etc/netplan/` 中找不到 `00-installer-config.yaml`，打开更改路径中已经存在的 networkmanager 文件。如未进行过手动配置 IP，设置为自动。

- 重启后如仍连不上有线网，可在图形化界面的有线网中将更换网卡时手动添加的内容删掉。

### 编译错误

- 如果编译时出现错误，首先检查下载文件的大小（与官方在线大小比较），然后尝试下载 binutils: https://blog.csdn.net/weixin_44733606/article/details/132664226
