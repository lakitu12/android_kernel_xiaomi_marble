# 基底：LineageOS android_kernel_xiaomi_sm8450

仓库根目录那棵内核树的来历、导入方式、上游更新时怎么重做。

## 身份

| 项 | 值 |
|---|---|
| 仓库 | `https://github.com/LineageOS/android_kernel_xiaomi_sm8450` |
| 分支 | `lineage-24.0` |
| 提交 | `eff4b40407a1b6f1b1ab84554cbb540bcb495175` |
| 版本 | Linux 5.10.269（`Makefile` 里 `VERSION=5 PATCHLEVEL=10 SUBLEVEL=269`） |
| 规模 | 68,756 个被跟踪文件，加我们自己的 8 个；`.git` 打包后约 450MB |

选它的理由：这就是 marble 的 LineageOS 24.0 ROM 出厂内核，ROM 里 `vendor_dlkm`、
`vendor_boot` 的几百个 `.ko` 都是对着这棵树编的，vermagic、KMI、CFI 天然对齐。

## 导入

```bash
git clone --depth=1 -b lineage-24.0 https://github.com/LineageOS/android_kernel_xiaomi_sm8450
cd android_kernel_xiaomi_sm8450 && git fetch --depth=1 origin eff4b40407a1b6f1b1ab84554cbb540bcb495175
git checkout FETCH_HEAD
rsync -a --exclude=.git ./ <本仓库>/ && cd <本仓库> && git add -A
```

### 导入后必须核对文件集

`git add -A` 会被内核树自己的 `.gitignore` 静默吃掉文件，包括上游其实有跟踪的。
第一次导入就丢了 7 个，其中一个让 `make Image` 直接失败：

```
techpack/stub/{Makefile,stub.c,include/uapi/stub/Kbuild}   # techpack/.gitignore 里有 "*/" 规则
arch/arm/boot/dts/vendor, arch/arm64/boot/dts/vendor       # 上游跟踪的符号链接
tools/testing/selftests/bpf/test_progs.c
tools/testing/selftests/tc-testing/plugins/__init__.py
```

症状是本地编得过（工作树里有 tarball 带进来的那份），CI 报
`scripts/Makefile.build:45: .../techpack/stub/Makefile: No such file or directory`。

导入或换基底之后跑这两条：

```bash
# 1) 文件集：上游跟踪的有没有丢
git -C <上游 clone> ls-files | sort > /tmp/up.txt
git ls-files | sort > /tmp/ours.txt
comm -23 /tmp/up.txt /tmp/ours.txt          # 输出必须为空，该补的用 git add -f

# 2) 内容：逐字节比对
rsync -rcnl --exclude=.git --exclude=.github --exclude=docs \
      --exclude=README.md --exclude=marble_gki.fragment --exclude=.scmversion \
      <上游 clone>/ ./
# 输出必须为空
```

补回来的文件要写进提交信息，说明为什么被 ignore、为什么仍然要跟踪，不要只 `add -f`
了事，否则下次换基底还会丢。

## 换行符：别让 autocrlf 改上游的 blob

上游树里有 10 个头文件是 CRLF：`drivers/input/touchscreen/fst2/fts_fw.h`、
`fts_limits.h`、`include/linux/battmngr/` 下 7 个、`umc_8_7_0_sh_mask.h`。
本机全局 `core.autocrlf=input`，导入时 `git add` 把它们规范成 LF 入库，工作树仍是
CRLF，所以编译和 `git diff` 工作树都看不出来；代价是 `git diff eff4b404..main` 多出
5.6 万行假改动，上游 merge 时这些文件全线冲突。

`.gitattributes` 已给这 10 个路径加 `-text`，blob 按原字节存。换基线或重新导入后验证：

```bash
git diff <新基线>..main --name-only | grep -E 'fts_(fw|limits)|battmngr|umc_8_7_0'   # 必须为空
```

## 历史

导入时只写一个快照提交：marble 只有一个上游修订，没有要合的东西；真历史当时帮不上忙，
浅拉取进来的 Linux 100 万 commit 还会把仓库撑到几个 GB。provenance 写在提交信息和本文里。

2026-11-17 把这层历史补上了：`git merge -s ours --allow-unrelated-histories eff4b404`，
`eff4b404` 和它的 1,044,931 个祖先成为 `main` 的第二父，树一个字节没动。现在：

- `git log` / `git blame` / `git show` 能越过导入点看到上游提交
- 上游更新以 `eff4b404` 为 merge base，`git merge lineage/lineage-24.0` 是正常三方合并
- `git log --first-parent` 仍是 marble 自己的 30 个提交，日常看改动用它

代价是 `.git` 从 217MB 变成约 2.6GB（lineage-24.0 全历史），第一次 clone 会慢。

## 上游更新时怎么重做

上游只是往前走几步、基底还是这棵树时，直接 `git fetch lineage lineage-24.0` 后
`git merge lineage/lineage-24.0`：历史已经接上，冲突只会落在我们改过的文件上。

上游把整个基底换了（换 Android 版本、换 KMI）时，按下面重做：

```bash
# 1) 拿新的 lineage-24.0，先看相对我们基底改了什么
git remote add lineage https://github.com/LineageOS/android_kernel_xiaomi_sm8450
git fetch lineage lineage-24.0
git log --oneline eff4b40407a1..lineage/lineage-24.0 | head -50
git diff --stat eff4b40407a1..lineage/lineage-24.0 | tail -5

# 2) 判断两条 delta 还在不在（在就别动）
git show lineage/lineage-24.0:include/linux/sched.h      | grep -n ANDROID_KABI_RESERVE
git show lineage/lineage-24.0:include/linux/sched/user.h | grep -n ANDROID_KABI

# 3) 换基底，重放 delta
git checkout -b bump lineage/lineage-24.0
git cherry-pick 4da795e
git checkout main -- .github .gitignore arch/arm64/configs/marble_gki.fragment README.md docs
git add -A && git commit
```

几个要重新确认的点：

- kABI padding 的上下文：`ANDROID_KABI_RESERVE(3..5)`、`KABI_USE(1)` 那几行位置可能变，
  `git cherry-pick` 冲突时按「字段进预留位」的语义解，不要改结构体顺序
- `CONFIG_LTO_CLANG_FULL=y` 是否还在 `gki_defconfig`：`verify-tree.sh` 拿它当「这确实是
  上游文件」的指纹，上游若自己换成 THIN，断言要跟着改
- vendor 配置链：`gen-config.sh` 里写死了 `waipio_GKI → xiaomi_GKI → marble_GKI → debugfs`，
  上游增删 fragment 要同步
- 工具链：stock 内核换 clang 版本时 `CLANG_URL` 跟着换，见
  [version-pins.md](version-pins.md)

## 我们改了什么

相对上游 `eff4b404`，`main` 的树改了 46 个文件：

```bash
git diff --stat eff4b404..main
```

分三块：

- **SUSFS 2.4.0**（`5332250` 是 2.3.0，2.4.0 升级叠在它上面，共 31 个文件）：
  `fs/susfs.c`、`include/linux/susfs.h`、`include/linux/susfs_def.h`，挂进
  `fs/`、`mm/`、`security/selinux/`、`block/ioprio.c`、
  `drivers/input/input.c` 的钩子，以及 2.4.0 把符号隐藏挪到构建期后新增的
  `scripts/kallsyms.c`、`scripts/link-vmlinux.sh`（2.3.0 对
  `kernel/kallsyms.c` 的改法已还原）
- **DroidSpaces kABI padding**（提交 `4da795e`，2 个文件）：`include/linux/sched.h`、
  `include/linux/sched/user.h`，来自 Droidspaces-OSS `GKI/below-kernel-6.12/` 的
  `001`、`002`，原样应用
- **构建、配置与文档**：`arch/arm64/configs/marble_gki.fragment`、`.github/`、
  `.gitignore`、`.gitattributes`、`docs/`、`README.md`

`gki_defconfig` 没有改动（`verify-tree.sh` 断言），这是和上游之间唯一需要保持的契约。
