# marble LineageOS 24.0 内核（DroidSpaces + SukiSU Nova）

Redmi Note 12 Turbo / POCO F5（marble，SM8450）的 LineageOS 24.0 内核，带 DroidSpaces
容器支持、SukiSU Nova root（SUSFS + KPM）。

内核源码整个在仓库根目录，CI 编的就是仓库里提交的东西。构建期只从外部拉 SukiSU 和
KernelPatch 两样，都不入库，按 commit 钉死。

## 内容

- 基底：LineageOS [`android_kernel_xiaomi_sm8450`](https://github.com/LineageOS/android_kernel_xiaomi_sm8450)
  `lineage-24.0` @ `eff4b404`，Linux 5.10.269
- DroidSpaces：namespace / SysV IPC / netfilter 配置，加 kABI padding
  （`include/linux/sched.h`、`sched/user.h`），开 `SYSVIPC` 不改结构体布局
- SUSFS 2.4.0：树内提交 `5332250` + 2.4.0 升级
- SukiSU Nova `builtin` 3.0.0：构建期注入 `drivers/kernelsu`，UAPI 6
- KernelPatch：构建期把 kpimg 预补丁进 Image，KPM 才能用

基底就是 ROM 出厂用的那棵树，vermagic、KMI、CFI 天然对齐，不需要补 vendor hook。

`main` 的历史已接到上游 `lineage-24.0`（1,044,931 个提交），`git blame` 能越过导入点；
代价是首次 clone 约 2.6GB，日常看改动用 `git log --first-parent`。

## 仓库结构

| 路径 | 内容 |
|---|---|
| 仓库根 | 完整内核树，68,710 个文件 |
| `arch/arm64/configs/marble_gki.fragment` | 配置增量（DroidSpaces 的 namespace / SysV IPC / netfilter 集合，LTO FULL→THIN）。KSU/SUSFS 的符号由 CI 注入，它们要等 `setup.sh` 放好 `drivers/kernelsu` 才存在 |
| `include/linux/sched.h`、`sched/user.h` | DroidSpaces kABI padding |
| `.github/scripts/gen-config.sh` | 配置入口：vendor 配置链 + fragment，本地和 CI 同一份 |
| `.github/scripts/verify-tree.sh` | 源码门禁：树身份、kABI padding、`gki_defconfig` 未被改动、SUSFS 钩子在位 |
| `.github/scripts/kabi-layout-diff.py` | 比对两份 vmlinux 的同名类型尺寸，证明 kABI 未破 |
| `.github/scripts/patch-ksu-mount-hide.py` | 让注入的 SukiSU `mount_hide` 在这棵 5.10 CFI 内核上真正装上过滤器 |
| `docs/` | 基底来历、版本冻结、上游 README 原文 |

树里的 delta 只有四组提交：kABI padding（`4da795e`）、SUSFS 2.3.0 导入（`5332250`）、
SUSFS 2.4.0 升级、配置与 CI（`14ce48f`）。改动全在提交里，review 用 `git log`，回滚用
`git revert`。

## 构建

CI 在 push 到 `main` 或手动 `Run workflow` 时跑，矩阵两个变体：

- `ksu`：SukiSU Nova builtin 3.0.0（UAPI 6）+ 11 个 SUSFS 功能 + KernelPatch 预补丁
- `bypass`：同一棵树，KSU 关掉

产物是 AnyKernel3 zip 和裸 `Image`。

本地构建与 CI 等价：

```bash
export PATH=<clang-r596125>/bin:$PATH    # clang r596125 (22.0.2)
bash .github/scripts/verify-tree.sh .

# 注入 SukiSU builtin，修 mount_hide 的符号解析，打开 KSU/SUSFS 配置
# 仓库已改名 SukiSU-Ultra -> SukiSU-Nova；按新名 clone，setup.sh 里的旧地址只当兜底
KSU_PIN=4bec532dd447e2852aa8932afa768255350c103a
git clone https://github.com/SukiSU-Nova/SukiSU-Nova KernelSU
curl -LSs "https://raw.githubusercontent.com/SukiSU-Nova/SukiSU-Nova/$KSU_PIN/kernel/setup.sh" | bash -s "$KSU_PIN"
python3 .github/scripts/patch-ksu-mount-hide.py .
bash .github/scripts/gen-config.sh . out -lakitu
for c in KSU KPM KSU_SUSFS KSU_SUSFS_SUS_PATH KSU_SUSFS_SUS_MOUNT KSU_SUSFS_SUS_KSTAT \
        KSU_SUSFS_SPOOF_UNAME KSU_SUSFS_ENABLE_LOG KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS \
        KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG KSU_SUSFS_OPEN_REDIRECT KSU_SUSFS_SUS_MAP \
        KSU_SUSFS_PRIORITY_UID_FILTER; do
  sed -i "/^# CONFIG_${c} is not set/d; /^CONFIG_${c}=/d" out/.config; echo "CONFIG_${c}=y" >> out/.config
done
make O=out ARCH=arm64 TARGET_PRODUCT=marble LLVM=1 LLVM_IAS=1 olddefconfig
make O=out ARCH=arm64 TARGET_PRODUCT=marble LLVM=1 LLVM_IAS=1 -j$(nproc) Image
```

`TARGET_PRODUCT=marble` 不能省，`drivers/input/Makefile` 按它加 `-DCONFIG_TARGET_PRODUCT_MARBLE`。

KPM 还需要一步 KernelPatch 预补丁（`kptools -p -i Image -k kpimg -S <superkey> -o Image`），
完整步骤见 `.github/workflows/build.yml`。

## 刷入

- AnyKernel3 zip：用 SukiSU 管理器或支持 AK3 的刷写器刷，保留原 ramdisk
- 裸 Image：用旧 boot 镜像的 ramdisk + 新 `Image` 用 `magiskboot` 重打，`fastboot flash`；
  A/B 设备两个槽都要刷
- 管理器用 Nova 3.0.0（包名 `com.sukisu.nova`，UAPI 6）；旧管理器 v4.3.0 同为 UAPI 6，也能连

## 注意事项

**clang 必须是 r596125 (22.0.2)**，与 ROM 出厂内核同一个 release。CFI/BTI 的代码生成
与校验只在这个范围内兼容，用别的版本编出来的内核会在第一次调用 vendor 模块时触发
`Bad mode ... BTI` 然后 panic 重启。

**`mount_hide` 要跑 `patch-ksu-mount-hide.py`**。关闭这条补丁不会编不过，也不会崩，
只是过滤永远装不上：5.10 的 `CONFIG_CFI_CLANG` 把函数的跳表项（`.cfi_jt`）写进
`proc_mounts.show`，上游按函数本体比对，于是每一行都是
`mount_hide: proc_mounts show mismatch, not filtering`，功能静默失效。脚本改成按
functable 解析（pre-KCFI 优先 `.cfi_jt`，6.1+ 取本体）。详见 `docs/version-pins.md`。

LTO 用 `LTO_CLANG_THIN`（stock 是 FULL）：FULL 链接阶段要 16GB 以上，GitHub runner 只有 7GB。

`/data` 是 `nosuid,nodev`（Android 设计），容器 rootfs 放在 `/data` 里时 setuid 程序
（su、sudo、passwd）不可用；需要这类功能用 `--rootfs-img` 稀疏镜像。

## 来源

- 内核：<https://github.com/LineageOS/android_kernel_xiaomi_sm8450>（`lineage-24.0` @ `eff4b404`）
- DroidSpaces：<https://github.com/ravindu644/Droidspaces-OSS>（kABI 补丁在 `GKI/below-kernel-6.12/`）
- SukiSU-Nova（原 SukiSU Ultra）：<https://github.com/SukiSU-Nova/SukiSU-Nova>（`builtin` 分支）
- SUSFS：<https://gitlab.com/simonpunk/susfs4ksu>（`gki-android12-5.10-dev` @ `1904690c`）
- KernelPatch：<https://github.com/bmax121/KernelPatch>（`d4c88d6`）
- kpimg：<https://github.com/SukiSU-Nova/SukiSU_patch>（`eec45788`）
- AnyKernel3 模板：<https://github.com/Numbersf/AnyKernel3>
- 基底导入流程：[docs/upstream-base.md](docs/upstream-base.md)
- 版本冻结与理由：[docs/version-pins.md](docs/version-pins.md)
