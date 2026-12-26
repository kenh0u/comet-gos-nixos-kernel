# comet-gos-nixos-kernel — GrapheneOS (Pixel 9 Pro Fold / comet) 向け KSU + NixOS コンテナ拡張カーネル差分

GrapheneOS 公式カーネルツリー（branch `17`, `6.1.193` / tag `2026113000` (`kernel_pixel_6.1` `0f4cb2762`, `common/ack` `683243df516a`)）に対して、KernelSU (LKM) と NixOS systemd コンテナ（`barec`）稼働に必要なカーネル構成・パッチをまとめた差分リポジトリです。

対象デバイス: Google Pixel 9 Pro Fold (`comet` / Tensor G4 / `zumapro`)

> **検証状況**: 実機確認は `2026112603` 系が最新です。GrapheneOS フルビルド（`user` バリアント）との組み合わせで実機ブート、KernelSU full モード（`lkm: true`, `late_load: false`）、および NixOS 26.05 (`systemd` PID 1) コンテナ + Termux-X11 GUI の稼働を実機で確認済みです。K5 (ksud 自己復旧) は `user` 版 `2026112603` + relocked bootloader で、userdata wipe 直後の初回起動と Recovery からの無 wipe OTA (`adb sideload`) の両方で検証済みです。対象 tag `2026113000` の現行シリーズ (A1-A7 / K1-K5 / C1-C4 / kleaf) については、2026-12-26 に kernel_pixel_6.1 tag `2026113000` のツリーで kleaf ビルドが通り (kernelsu.ko を含む dist を生成)、comet-gos-build の手順どおり署名と modules.load 編集を行った dist に `verify-kernel.sh` が全項目 ok を返しました。**`2026113000` 系の実機ブート確認は未実施です。**

## 構成

2026-12-26 の LKML 品質監査を受けてシリーズを再構成した。旧シリーズ
(0001-0017 等) は `archive/legacy-2026113000/` に処分理由付きで保管してある。
著者表記と Signed-off-by は GitHub アカウント kenh0u の identity (`kenh0u <21225079+kenh0u@users.noreply.github.com>`、本 repo の git config と同一) に統一した。

```
patches/aosp/     カーネルツリー (GrapheneOS kernel_common-6.1, tag 2026113000) 向け
                  A1 udmabuf VM_PFNMAP 化 (upstream 7d79cd7844703955... の cherry-pick)
                  A2 filemap: still-mapped folio の参照を落とさない
                  A3 filemap: 上記レポートの ratelimit
                  A4 genirq/proc: 古い affinity_hint ポインタを許容
                  A5 GKI: USB serial/network/CAN/BT を =m でモジュール一覧へ
                  A6 kernel: KernelSU モジュール用の symbol export
                  A7 GKI: KernelSU をモジュールとして配線
patches/kernelsu/ KernelSU 上流 v3.3.0 (932014ab5b2c) への小パッチ
                  K1 in-tree ビルド対応 / K2 late load 判定を tgid で
                  K3 MTE タグ保持 / K4 syscall hook の faulting uaccess
                  K5 ksud 自己復旧 (downstream 専用)
patches/device/   private/devices/google/comet 向け (fragment の実体はこちらのツリー)
                  C1 fragment 登録 + namespace/tmpfs/VT
                  C2 USB =m 群 / C3 CONFIG_KSU=m / C4 CFI_PERMISSIVE
patches/kleaf/    NixOS ホストビルド対応 (hermetic_tools, ddk_uapi_headers, build-tools cp)
nixos/            nixos_gki.fragment (C1-C4 を当てた結果と同一内容の正本コピー)
ksu/              UPSTREAM (固定参照) + kernelsu-src (v3.3.0 + K1-K5 適用済みコピー)
                  (ksu_module_exports.c の正本は A6。以前置いていた repo 側コピーは
                  二重管理を避けるため削除した)
```

旧 `patches/device-os/` (ksud の Android.bp 等) は comet-gos-build 側
(`os-patches/vendor/google_devices/comet/ksud/`) に一本化した。

## 主なカーネル拡張ポイント

- **NixOS systemd コンテナ要件**: `CONFIG_TMPFS_XATTR=y`, `CONFIG_TMPFS_POSIX_ACL=y`, `CONFIG_CGROUP_PIDS=y`, `CONFIG_PID_NS=y`, `CONFIG_USER_NS=y` 等を有効化。
- **KernelSU 方案 C′ (`tgid != 1` 対応)**:
  - K2 (`patches/kernelsu/`) で `current->tgid != 1` 判定に変更し、first-stage init の
    ワーカースレッドからのモジュールロードを late load と誤判定しないようにした。
    旧シリーズではこの修正が同梱コピーにしか無く、パッチ列からは再現できなかった。
  - `kernelsu.ko` を `system_dlkm` ではなく `vendor_kernel_boot`（`vendor_kernel_boot.modules.load`）から初期読み込みし、full モード（`late_load: false`）で動作。
- **`.ko` モジュール署名**: ビルド後の未署名 `.ko` は該当ビルドの `scripts/sign-file` と `certs/signing_key.{pem,x509}` で再署名して `comet-kernels` に反映。
  - **注意**: kleaf はカーネルをビルドするたびに `certs/signing_key.*` を新規生成します (bazel-out の `kernel_aarch64/certs/` にのみ存在)。ビルド直後に `certs/signing_key.{pem,x509}` と `scripts/sign-file` を bazel-out の外へ退避し、署名前に「退避した x509 が dist の `Image` 内に埋め込まれているか」を確認してください。別ビルドの鍵で署名すると lockdown 下で insmod が EPERM になり起動しません。
- **ksud 自己復旧 (userdata wipe 対応, K5)**: `user` 版 + relocked 端末で userdata wipe 直後の初回起動から KernelSU を有効にします。詳細 (失敗した試みの内訳、OS 側の組み込み方、署名鍵の罠) は [docs/ksud-self-restore.md](docs/ksud-self-restore.md) を参照。
  - OS 側に `ksud` を `cc_prebuilt_binary` として `/system/bin/ksud` に同梱
    (正本は comet-gos-build の `os-patches/vendor/google_devices/comet/ksud/`)。
  - カーネル注入の `on post-fs-data` 冒頭で、`ksu` ドメインの `exec` として `toybox cp -f` で `/data/adb/ksud` へ同期し、`toybox chcon` で `ksu_file` へ relabel してから `ksud post-fs-data` を起動。

- **udmabuf 起因の kernel panic 対処 (A1)**: GTK4-X11 + llvmpipe の Ghostty が `/dev/udmabuf` を mmap すると、アプリ終了頃に `Bad page map` → `list_del corruption` → panic していました。upstream の `VM_PFNMAP` 化を backport して根治します。原因解析・却下した代替案・検証手順は [docs/udmabuf-panic-fix.md](docs/udmabuf-panic-fix.md) を参照。**`2026112604` として OTA 生成済みですが、実機適用はまだ (2026-11-27 時点)**。
- **パッチシリーズの脱落に注意**: `2026112601`〜`2603` のビルドでは旧 `0010`/`0011`/`0014` (現シリーズの A2/A4/A3) がツリーに入っていませんでした (`git status` には KSU 系しか出ないため気付けない)。ビルド後に `comet-gos-build` の `tools/verify-kernel.sh <dist>` で確認してください。

## 基点

対象 tag `2026113000` での各シリーズの基点:

- aosp (A1-A7): GrapheneOS/kernel_common-6.1 tag `2026113000` (`683243df516a`)
- device (C1-C4): GrapheneOS/kernel_pixel_6.1 tag `2026113000` (`0f4cb2762`) の `private/devices/google/comet` (`BUILD.bazel` blob `6c69917d`、`device.bazelrc` blob `7e62694f`)
- kernelsu (K1-K5): tiann/KernelSU tag `v3.3.0` (`932014ab5b2c`)
- kleaf: kernel_pixel_6.1 tag `2026113000` のツリー (ファイル毎の blob は各パッチの `Base:` 行)

`kernel_pixel_6.1` は GitHub には無く、GitLab (`https://gitlab.com/GrapheneOS/kernel_pixel_6.1`) で公開されています。

## ビルド (NixOS ホスト)

NixOS ホストでは kleaf の `hermetic_tools` が `PATH` を切り離すため、`patches/kleaf/hermetic_tools-nixos-host.patch` と適切な `bwrap` 環境を用いてビルドします。

```bash
# 1. KernelSU を固定参照から用意する (ksu/UPSTREAM 参照)
#    git clone https://github.com/tiann/KernelSU && git checkout 932014ab5b2c
#    git am /path/to/patches/kernelsu/K*.patch
#    kernel/ を aosp/drivers/kernelsu へコピーし、include/uapi の symlink を
#    上流 uapi/ のコピーで置き換える (.vscode と .clangd.example は除く)
#    ※ ksu/kernelsu-src はこの手順の適用済みコピー (検証済み) なので、
#      オフラインではそのままコピーしてもよい
# 2. GrapheneOS kernel tree (tag 2026113000) にパッチを適用
#    aosp:   git am patches/aosp/A*.patch
#    device: private/devices/google/comet 側で git am patches/device/C*.patch
#            し、nixos/nixos_gki.fragment を同ディレクトリへ配置
#    kleaf:  kernel_pixel_6.1 ツリーのルートで git am patches/kleaf/*.patch
#            (パスはツリー全体の接頭辞付き。git apply でも可)
# 3. ビルドは comet-gos-build の build/build-kernel.sh を使う
#    (KLEAF_REPO_MANIFEST の指定や kleaf-env.sh 経由の bwrap 実行を含む。
#     bazel の引数に KLEAF_REPO_MANIFEST=... を書くと対象名と解釈されて
#     エラーになるので、直接 bazel を叩く形は案内しない)
export COMET_KERNEL_TREE=/path/to/kernel_pixel_6.1   # 手順 2 まで適用済みのツリー
/path/to/comet-gos-build/build/build-kernel.sh /path/to/dist
```

## 注意事項

- A6 で追加する `security/selinux/ksu_module_exports.c` のシンボルは、ツールチェイン更新等で strict KMI チェックに引っかかる場合、`android/abi_gki_aarch64_*` への追記が必要になります。
- A6 の TU が参照する `flask.h` / `av_permissions.h` はビルド時に `scripts/selinux/genheaders` が生成します (旧シリーズにあった固定コピーは廃止したので、SELinux policy 更新時の手動整合確認は不要)。依存は `security/selinux/Makefile` に宣言済みです。KernelSU モジュール側の objsec.h 経由の参照については、K1 が同じ genheaders 呼び出しでモジュール側 `$(obj)` 配下に専用コピーを生成します (並行ビルドで selinux 側の生成前にコンパイルされるため。selinux 側のファイルへ直接書く形は、別 make プロセスとの競合になるので採りません)。
- C4 (`CONFIG_CFI_PERMISSIVE=y`) は vendor module との CFI hash 不一致を許容するための設定で、カーネル全体の CFI 執行を弱めます。全 vendor モジュールを同一ビルド系で揃えた場合は落としてください。

## ライセンス

- カーネル側差分: GPL-2.0-only（上流 Linux カーネルに準拠）
- KernelSU (`ksu/kernelsu-src`): 上流 KernelSU のライセンスに準拠

## ライセンスに関する補足

- `ksud` バイナリは KernelSU 由来です。ライセンスは上流 KernelSU に準拠します。本リポジトリはバイナリを頒布せず、組み込み方 (`Android.bp` / `comet.mk`) のみを収録しています。バイナリは使用する `kernelsu.ko` と同じバージョンの公式 release から入手してください。
