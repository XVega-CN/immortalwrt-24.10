# 红米 AX6000 512ROM 精简配置

仅适用于 `xiaomi,redmi-router-ax6000-512rom` 的 512 MB NAND 分区布局，不适用于普通版或原厂分区。升级前先核对 `ubus call system board` 的 `board_name` 和 `/proc/mtd` 中的 `ubi` 分区。

## 从源码构建

在本仓库 `openwrt-24.10` 分支的干净工作树根目录执行。以下步骤会生成 `.config`，已有自定义配置时请另用工作树。Tailscale 管理页面使用 [whzhni1/luci-app-tailscale v2.0.4](https://github.com/whzhni1/luci-app-tailscale/tree/v2.0.4)，不要同时引入同名插件或另一个 `tailscale` 服务。

```sh
set -e
./scripts/feeds update -a
./scripts/feeds install -a
ts=package/openwrt-packages/whzhni1
git clone --depth 1 --branch v2.0.4 https://github.com/whzhni1/luci-app-tailscale.git "$ts"
test "$(git -C "$ts" rev-parse HEAD)" = d09205fa6ba82f25f843900207e4c36b6f2e67ce

profile=profiles/ax6000-512rom
cp "$profile/lite.config" .config
make defconfig
grep -Fx 'CONFIG_TARGET_PROFILE="DEVICE_xiaomi_redmi-router-ax6000-512rom"' .config
grep -Fx 'CONFIG_PACKAGE_luci-app-tailscale=y' .config
grep -Fx 'CONFIG_PACKAGE_luci-i18n-tailscale-zh-cn=y' .config
```

在开始编译前，可按需加入下面的网络预设或离线核心。两者相互独立，均可跳过。

### 可选：网络预设

```sh
install -Dm755 profiles/ax6000-512rom/files/etc/board.d/99-xvega files/etc/board.d/99-xvega
```

仅在此型号首次生成配置时使用 `10.0.1.1/24`，2.4 GHz 和 5 GHz 的 SSID 均为 `XVega`。预设不含密码，**两路无线初始关闭**。请先通过有线 LAN 登录 LuCI，设置管理密码、当地无线区域和两路 Wi-Fi 密码，再启用无线。WAN 默认为 DHCP，需要 PPPoE 时自行设置。保留配置升级不会重写现有的 LAN、WAN 或已配置的无线接口。

该预设依赖本分支的 `wifi-scripts` 对 `wlan.defaults.disabled` 的支持，不要单独复制到旧固件。

### Tailscale 核心

`lite.config` 选中 LuCI 插件、中文包、`kmod-tun` 和运行依赖。默认不内置核心，可联网后从插件的「核心」页面安装，随后单独授权该设备。不要把节点状态、登录凭据或授权密钥放进 `files/`。

若要与参考镜像一样离线内置核心，可在本机准备经过验证的 [ARM64 合并版](https://github.com/whzhni1/tailscale) `tailscaled`。下面的校验值只适用于参考镜像的 `1.106.7`，不适用于分离的 CLI 和守护进程。

```sh
set -e
core=/path/to/tailscaled
printf '%s  %s\n' 1ffcbbe820f7c7b874a9b5352b1f647830affd875206763880f0512dc6db313a "$core" | sha256sum -c -
install -Dm755 "$core" files/usr/sbin/tailscaled
mkdir -p files/usr/bin
ln -s tailscaled files/usr/sbin/tailscale
ln -s /usr/libexec/tailscale/cli-dispatch.sh files/usr/bin/tailscale
```

### 编译与检查

```sh
make download -j4
make -j"$(nproc)"
ls bin/targets/mediatek/filogic/*ax6000-512rom*sysupgrade.bin
```

- [lite.config](lite.config) 是精简选包起点，不是完整的构建锁文件。保留 Dropbear 和 SFTP 子系统，不额外启动 OpenSSH 服务端占用 22 端口。保留 `socat` 命令，当前配置不依赖第三方 Socat 管理页面。
- [installed-packages.txt](installed-packages.txt) 记录参考镜像的 234 个已安装包和版本。参考镜像基于 `6afd1f5bca`、Linux 6.6.95 和 mt76 r2；新编译的依赖版本、包数可能随 feeds 变化。
- [excluded-packages.txt](excluded-packages.txt) 记录精简时移除的 38 个包，包括 ZeroTier、PassWall、SmartDNS、网络唤醒、DDNS-Go 和 Vlmcsd 相关组件。可用它与生成的 `*.manifest` 第一列比较。

## 驱动维护

[mt7915 源码](../../package/kernel/mt76/src/mt7915) 基于 [openwrt/mt76 e5fef138](https://github.com/openwrt/mt76/tree/e5fef138524e63314cb96ff8314048d175294e95)，由构建系统在解包后复制到源码树。升级 `PKG_SOURCE_VERSION` 时应同步更新这五个文件，避免覆盖新版实现。

双频 CCA 复位、重试计数、空口时间基线、异步 WA 发送统计和 SMPS 状态处理来自或适配自上游的 `818ef5f246d9`、`748311faa56c`、`22f7ff9be598`、`6cff76a431fa` 和 `791b1baeeac7`。本分支还统一了 debugfs 发送统计的采样时机，并使用宽整数计算聚合比例。
