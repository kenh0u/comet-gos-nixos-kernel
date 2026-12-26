# Legacy series (pre-restructure, base tag 2026113000)

This directory keeps the patch files as they were published before
the LKML-quality restructure of 2026-12-26 (branch `lkml-fix-round1`).
Nothing here is part of the current series any more; the files are
kept so the history of what was dropped, and why, stays traceable.
Do not apply these together with the new series.

## aosp/ 0001-0017 → disposition

| old | disposition |
|---|---|
| 0001, 0002 | Squashed to their net effect and moved to the device tree series (C1). The aosp-side root fragment and its BUILD.bazel filegroup are dropped: the fragment is now registered by the device tree (C1) and the canonical copy is `nixos/nixos_gki.fragment`. |
| 0003 | Split: module list → A5, fragment entries → C2. The `# keep sorted` marker removal, the 8-space indent damage and the unrelated `net/can/can.ko` reorder were reverted in A5. |
| 0004 | DRM logging part **dropped**: its premise was wrong (DRM_DEBUG_KMS is controlled by the `drm.debug` parameter, not dynamic debug; see the audit report). The VT fragment entries moved to C1. |
| 0005 | **Dropped** as a patch: vendoring upstream KernelSU as a 15k-line patch hides the local changes. Replaced by the pinned upstream reference (`ksu/UPSTREAM`) plus K1-K5. |
| 0006 | Folded into K1 (include paths, KSU_VERSION fallback). Placing the sources into a kernel tree still requires materialising the uapi headers (see `ksu/UPSTREAM`, step 3). |
| 0007 | Split: `CONFIG_KSU=m` → C3, version pin → K1. |
| 0008 | Split: symbol exports → A6, module wiring → A7. **Dropped**: the modpost error-limit change (analysis-only), the fixed copies of the generated SELinux headers `flask.h`/`av_permissions.h` (the build generates them; fixed copies silently drift), and the duplicate `kernelsu.ko` registration in BUILD.bazel (modules.bzl is the connected list). |
| 0009 | **Dropped** as a patch: it replaced 0005/0006 wholesale. The v3.3.0 content is now the pinned upstream itself. |
| 0010 | Split into A2 (don't drop references) and A3 (ratelimit). |
| 0011 | Rewritten as A4 (the "linear map address" comment was wrong; the incident log moved to the commit message). |
| 0012 | Moved to C4, with the commit message corrected: CFI_PERMISSIVE disables enforcement kernel-wide, it does not "keep CFI in effect". |
| 0013 | **Dropped** together with 0004 (and it did not ratelimit all the log sites it claimed to). |
| 0014 | Folded into A2 (comment-only fix; the leak/no-leak case split is now written in A2 itself). |
| 0015 | Moved to K5 (English translation of the message kept). |
| 0016 | Re-taken as A1 by applying the upstream commit itself: the old file cited a non-existent full SHA (`7d79cd7844709b7c...`) and dropped the original author (Vivek Kasireddy) and trailers. Correct upstream commit: `7d79cd784470395539bda91bf0b3505ff5b2ab6d`. |
| 0017 | Split into K3 (MTE tag preservation + NULL checks on the execve paths) and K4 (faulting uaccess in the syscall hooks and the sulog capture, with its own NULL checks and the check_argv() return-value fix). An English version of the message existed in ba2f702 and was used as the base. |

## device/comet-nixos-build.patch → disposition

Superseded by C1. Its `device.bazelrc` hunk also pinned
`/home/<user>/.nix-profile/bin` in PATH, which is dropped (host-local
state does not belong in the patch; `build-kernel.sh` in
comet-gos-build already overwrites that line). The home path in this
archive was redacted to `/home/<user>/` when this branch was prepared
for publication; the unredacted original is in main commit `ba2f702`
(`patches/device/comet-nixos-build.patch`).

## device-os/ → disposition

Removed from this repo: the same `ksud/Android.bp` content exists in
comet-gos-build (`os-patches/vendor/google_devices/comet/ksud/`),
which is now the single canonical copy. The `comet.mk.fragment`
(`PRODUCT_PACKAGES += ksud`) is kept here in the archive; apply it
together with the build repo's Android.bp.

## Also dropped in the restructure (was not a patch file)

- `# CONFIG_MODULE_SIG_FORCE is not set` in `nixos_gki.fragment`:
  ineffective, because with the base defconfig's
  `LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY=y` and no
  `MODULE_SIG_PROTECT`, `module_sig_check()` still ends in
  `security_locked_down()`. The fragment and its comment were removed
  (see C1 and `docs/ksud-self-restore.md`, whose EPERM description is
  the accurate one).
