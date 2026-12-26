# GKI 2.0 通用内核 — 6.6.165

面向 GKI 2.0（`android15-6.6`、4 KiB 页）Android 设备的单片内核。基线为 AOSP ACK `android15-6.6` 提交 `24ed9ed6cd5a870ca1d9053c5df39830c31aa767`（`SUBLEVEL=165`），特性在构建时集成，本仓库不提交内核源码。版本串 `6.6.165-android15-8[-后缀]-4k`（KMI generation + 页大小）；Actions 默认后缀为 `-ElysiaKernel`，即 `6.6.165-android15-8-ElysiaKernel-4k`。

## 仓库结构

| 路径 | 作用 |
| --- | --- |
| `.github/workflows/` | `kernel-android15-6-6.yml` 手动入口按矩阵调用 `build.yml` |
| `data/android15/6.6.json` | 基线 commit、子版本与快照 |
| `patches/` | 固定 ACK 基线的 7 个补丁：vermagic/CRC 绕过、版本串、FUSE 属性校验、virtiofs UAF、Renesas IRQC 泄漏、ThinLTO/AutoFDO 配置与 static 符号修正 |
| `scripts/` | 集成、编译、打包、校验与宿主回归 |
| `tests/` | boot 脚本测试与 LZ4KD 宿主回归 |
| `third_party/` | LZ4KDS+SDDC 驱动、BBRv3/fusebpf/ADIOS/Unicode 补丁、AnyKernel3 模板 |

BakaSU 与 SUSFS 由脚本按选定分支拉取，其余依赖均已内置。

## 内核特性

| 特性 | 说明 |
| --- | --- |
| BakaSU / KernelSU | 内建 `CONFIG_KSU=y`；SUSFS 开启时走 `KSU_SUSFS` Inline Hook，否则走 tracepoint；管理器显示版本带 `@BakaSU` |
| SUSFS | 路径/符号隐藏、日志隐藏等 |
| fusebpf | FUSE lookup revalidate BPF 挂接；部分 `EEXIST` 归一化为 `ENOENT` |
| ADIOS | 默认 IO 调度器；`--adios-lock` 取 `off`、`cpq`、`all`（本地脚本默认 `off`，Actions 默认 `all`）控制运行时切换拦截 |
| Unicode 绕过 | UTF-8 归一化不再忽略零宽字符，防止绕过路径隐藏 |
| LZ4KDS + SDDC | 内建私有 `crystal_hybridswap` zram，默认 `lz4kds`；SDDC 以 `REF / ALIAS / DELTA` 对相似页去重 |
| BBRv3 | 第三方实验性 TCP backport（13 个文件）；默认编入并设为默认拥塞控制，`--no-bbrv3` 跳过，`--no-bbrv3-default` 仅编入不改默认；仅影响本机发送端 |

### zram

- 驱动源自 [COMICFLY-zram-lz4kds](https://github.com/COMICFLY/COMICFLY-zram-lz4kds) 的 `ce913f7`，已迁移到 ACK 6.6 并做本地审计加固；GPL-2.0 及版权声明保留在源码和 `third_party/lz4kds/LICENSE`。
- 仅支持内建 `bool=y`；关闭通用 `CONFIG_ZRAM`，并由内建模块替代补丁处理厂商 `zram`、`zsmalloc`、`lzo`、`lzo_rle` 模块加载请求。默认 `lz4kds`，`lz4kd` 为无 delta 的纯普通后端。
- 非完整 drop-in ABI：`ZRAM_MULTI_COMP` 默认关闭，无 `recomp_algorithm` / `recompress`；不注册 per-memcg hybridswap cftype；ZMS 写回需配置 `backing_dev`，默认未启用；ZMS 后台 GC 默认仅外部供电时运行，可设 `zms_gc_on_battery=1`。

### BBRv3

补丁取自 [WildKernels/kernel_patches](https://github.com/WildKernels/kernel_patches) 的 `common/bbrv3/`，按 ACK `24ed9ed6` 重基线后内置于 `third_party/networking/bbrv3/`。集成脚本校验 SHA-256 与 `SUBLEVEL=165`，`git apply` 失败即终止，不静默回退 BBRv1；网络增强仅保留 BBRv3。

## 构建与发布

工具链为 clang/lld 19、`ARCH=arm64 LLVM=1`；CI 固定 AOSP build-tools commit 并使用 ccache。BakaSU/SUSFS 每次构建记录实际 commit，失败不静默复用旧副本。

- **`kernel-android15-6-6.yml`**：手动触发，从构建矩阵调用 `build.yml`。输入 `ksu_branch`（默认 `main`）、`susfs_branch`（默认 `gki-android15-6.6`）、`adios_lock`（`off|cpq|all`，默认 `all`）、`custom_suffix`（默认 `-ElysiaKernel`，可留空恢复无额外后缀）、`build_time`（`N` 为当前时间）。
- **`build.yml`**：校验输入 → 宿主回归 → 拉取并核对 ACK → `git am patches/*.patch` → `ci-integrate.sh` 集成特性 → 断言最终 `.config` → 固定 AutoFDO profile 编译 `Image` → 符号/字符串校验 → 打包并校验 AnyKernel3。
- **Actions 产物**：仅上传 `android15-6.6.165-<snapshot>-AnyKernel3.zip`（当前 `android15-6.6.165-2026-12-AnyKernel3.zip`，保留 30 天），原始直传，下载即可刷。包内含 `Image`、运行时文件及 `build-info.txt`（ACK、build-tools、BakaSU/SUSFS 实际 commit）；不生成独立 `Image` 或 `kernel.release`。

### 本地脚本

- `scripts/ci-integrate.sh --gki-root "$HOME/gki-kernel"`：在已应用补丁的 ACK 树上集成并写入 defconfig。可用 `--no-fusebpf`、`--no-susfs`、`--no-adios`、`--no-unicode`、`--no-lz4kds`、`--no-bbrv3` 跳过特性；完整选项见 `--help`。开关组合记录于 `$GKI_ROOT/.ci-integrate.state`：同一组合可重跑，切换需全新内核树；出现 `.rej` 即失败，必须重基。
- `scripts/build.sh`：本地编译 `Image`，传空 `LOCALVERSION=` 防止后缀重复；AutoFDO profile 必须是绝对路径；LTO+AutoFDO 并行峰值内存约 15 GB，OOM 时用 `JOBS=N` 降低并行度。
- `scripts/pack-boot.sh <stock boot.img> <Image> <out.img>`：仅支持 header v4、空 boot ramdisk、有效末尾 AVB footer 且 Image 不超过原内核槽；否则不生成输出。`scripts/verify.sh [Image] [stock boot.img]` 比较 vermagic（仅必要条件）。
- `scripts/test-lz4kd-host.sh`：用宿主 GCC 跑实际标量编解码源码，`SANITIZE=1` 启用 ASan/UBSan。`python3 tests/test_boot_scripts.py`：boot 打包与 vermagic 测试。

```bash
bash scripts/test-lz4kd-host.sh
SANITIZE=1 bash scripts/test-lz4kd-host.sh  # 需要宿主 ASan/UBSan 运行库
python3 tests/test_boot_scripts.py
```

回归覆盖 1231 次普通与 400 次 DELTA 往返；boot 测试覆盖合法替换、超大 Image、坏 magic、缺失 AVB footer 与空 vermagic 假阳性。

### AnyKernel3

`third_party/AnyKernel3` 仅保留 busybox、magiskboot 等运行时文件，不修改 ramdisk，直接 `split_boot; flash_boot`。刷入只校验当前运行内核符合 `6.6.*-android15-*4k*`，不校验 Android 用户态版本（`supported.versions` 留空），KMI 匹配即可在系统升级后刷入。若加入 vendor_boot/dlkm/dtbo 载荷须重评分区工具；刷前保留 stock boot 备份。

## 注意事项

- zram/hybridswap 与 BBRv3 均为实验性功能。6.6.165 已通过 CI 编译、产物校验及 Redmi miro 实机只读检查，宿主 LZ4KD 回归 0 失败；这不代表长期稳定，Unicode 绕过用户态行为、ZMS 写回/断电、长稳/QEMU 及 BBRv3 弱网性能/功耗等仍需专项验证。
- Root 管理器可能伪装 `uname -r`，真实版本以 `/proc/version` 或 dmesg 的 `Linux version ...` 为准。
- 通用补丁绕过 vermagic/CRC 加载厂商模块存在 KMI 不匹配风险，不是官方 GKI 认证。
- 本仓库根目录许可证为 [LICENSE](LICENSE)（**GPL-3.0**）；Linux 内核源码与 LZ4KDS 等第三方组件各自遵守其原有许可证（主要为 GPL-2.0，见各文件头部声明及 `third_party/lz4kds/LICENSE`）。
