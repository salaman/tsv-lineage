# Building ThinkSmart View images

## 1. Set up the build host

Use x86-64 Linux, Bash and a case-sensitive filesystem with at least **350 GiB
free**. Dependencies are listed in the [Dockerfile](Dockerfile).

From this checkout, start the Docker builder:

```sh
docker compose build
docker compose run --rm builder
```

Docker starts in `/android`, a persistent source volume. This checkout is
mounted at `/integration`. Set `HOST_UID` / `HOST_GID` before building the
container if needed. On Apple Silicon, enable Docker's amd64/Rosetta emulation.

On native Linux, install the Dockerfile dependencies and create an empty
Android source directory instead:

```sh
mkdir android-tsv
cd android-tsv
```

Run the remaining build commands from a new Android source root in the same
Bash session. In Docker, that is `/android`.

## 2. Fetch sources and apply patches

```sh
DEVICE=device/lenovo/thinksmart
mkdir -p device/lenovo
git clone --recurse-submodules https://github.com/salaman/tsv-lineage.git "$DEVICE"
```

To build from this checkout instead, replace the `git clone` command with:

```sh
cp -a /integration "$DEVICE"
git -C "$DEVICE" submodule update --init --recursive
```

Outside Docker, replace `/integration` with this checkout's absolute path.
Use a real device directory, not a symlink.

Commit any local device-tree edits, then sync sources and apply the patch queues:

```sh
SOURCE_REV=$(git -C "$DEVICE" rev-parse HEAD)
repo init -u "file://$PWD/$DEVICE" \
  -b "$SOURCE_REV" -m manifests/locked.xml --git-lfs
repo sync -c --no-tags --no-clone-bundle --fail-fast -j4
bash "$DEVICE/tools/apply-patches.sh" "$PWD"
```

Apply queues **once to clean projects**. Patches run in numbered filename order
within each project; there are no `series` files. The helper
leaves uncommitted changes and stops on errors without resetting sources.

Scripts and patches require LF line endings; `.gitattributes` enforces this
for new checkouts.

### Update an existing source tree

When `manifests/locked.xml` changes (for example after pulling a newer
revision of this repository), reset the patched projects first, because the
patch helper leaves its changes uncommitted:

```sh
find "$DEVICE/patches" -name '*.patch' -exec dirname {} \; | sort -u \
  | sed "s#^$DEVICE/patches/##" | while read -r project; do
    git -C "$project" reset -q --hard && git -C "$project" clean -fdq
  done
```

Then repeat the `repo init` and `repo sync` commands above with the new
`SOURCE_REV`, and apply the patch queues again. If `repo sync` reports that a
project's hooks or remote differ, LineageOS has moved that project to a fork of
its own (as some security-bulletin projects were in December 2026): rerun the
sync with `--force-sync` after confirming the project has no local changes.

## 3. Extract firmware

### Firmware inputs

| Input | Origin |
|---|---|
| ADSP, Venus, Bluetooth | Stock `modem` partition |
| GPU zap | Stock `vendor` partition; not `modem/image/gfx.mdt` |
| Wi-Fi | Stock modem board/firmware/OTP; the helper creates the ath10k container |
| Speaker DSP tuning | [Community board firmware](https://gitlab.com/kaechele/postmarketos-vendor-lenovo-cd-18781y), `sound/tas5728m_dsp_lenovo_cd-18781y.bin` |

Recorded checksum sets are listed in [`config/firmware-*.sha256`](config/).
Use modem and vendor files from the same stock release and the separately
sourced community speaker tuning file. The helper converts the stock register
pairs to `qcom/msm8953/lenovo/cd-18781y/tas5782mRCA1.bin` for `tas2781` and
verifies the calibrated output. Use this converter rather than a prebuilt RCA:
the generated profiles keep the amp soft-muted until the playback DAI starts.
It requires a complete checksum match and refuses an existing output directory.

For [211116.114](config/firmware-CD_18781Y.211116.114.sha256), the source is
`ota.211116.1637047970.V114-user.zip` (SHA-256:
`c41625b1ce3ee125841a524f8f7d80c166bff2937da328b5badf54ca38b1bf29`).
Use `firmware-update/NON-HLOS.bin` as the modem image and reconstruct the raw
vendor image from `vendor.transfer.list` and `vendor.new.dat.br` for `--stock`.
The OTA does not include the separate DSP partition image used for Fluence.

For the [mixed 211116.114 profile](config/firmware-CD_18781Y.211116.114-v111-adsp-wifi.sha256),
extract each release separately first. Use the complete `adsp.*` set and
`ath10k/QCA9379/hw1.0/firmware-sdio-5.bin` from `210507.111`, which has newer
Lenovo ADSP and Wi-Fi builds. Use the 211116.114 outputs for the other paths.
Run `sha256sum -c` against the mixed profile from the assembled firmware
directory before building.

For another stock version, put `--allow-unknown` before `--stock` or
`--android-vendor` to bypass known-set checksums with a warning. Missing or empty
files still fail, and the calibrated speaker RCA checksum cannot be bypassed.
This override does not establish compatibility.
Keep firmware private; redistribution permission is not assumed.

With Docker, keep inputs in this checkout's `private/` directory, mounted at
`/integration/private` in the builder. In the build shell, set:

```sh
PRIVATE=/integration/private
```

On native Linux, set `PRIVATE` to the directory holding your private inputs.

### Read stock partitions with EDL

Run these on the host from this checkout, using your configured EDL installation:

```sh
mkdir -p private
edl r modem private/modem.img
edl r vendor private/vendor.img
```

Put the community speaker DSP file listed above in the same directory. Then,
in the build shell:

```sh
bash "$DEVICE/tools/extract-firmware.sh" --stock \
  "$PRIVATE/modem.img" "$PRIVATE/vendor.img" "$PRIVATE/tas5728m_dsp_lenovo_cd-18781y.bin" \
  "$DEVICE/firmware"
```

### Read firmware with root ADB

Alternatively, for a device already running this port, read its vendor partition
on the host. The helper uses the calibrated RCA if present or converts the raw
speaker tuning from an older vendor image. This requires root ADB and a
read-only `/vendor` mount:

```sh
mkdir -p private
adb exec-out cat /dev/block/by-name/vendor > private/vendor.img
```

Then, in the build shell:

```sh
bash "$DEVICE/tools/extract-firmware.sh" --android-vendor \
  "$PRIVATE/vendor.img" "$DEVICE/firmware"
```

For stock Android, also read `modem` on the host and use the `--stock` extraction
command above with the speaker DSP file:

```sh
adb exec-out cat /dev/block/by-name/modem > private/modem.img
```

### Add the private Fluence firmware

Fluence is included in the standard build. Use a raw stock Android vendor
image and Lenovo's `adspso.bin` (or read `dsp` with `edl r dsp private/dsp.img`)
as the inputs below. Move any existing
`$DEVICE/firmware/thinksmart/fluence` directory aside first; the extractor
will not overwrite it.

```sh
python3 "$DEVICE/tools/extract-fluence.py" --stock-dsp "$PRIVATE/dsp.img" \
  "$PRIVATE/stock-vendor.img" "$DEVICE/firmware"
```

To reuse the packaged files from a private vendor image with both Fluence
routes, pass that image and omit `--stock-dsp`. For older or recognition-only
vendor images, use the stock inputs. The extractor requires matching hashes.
Keep the inputs and built vendor images private. See [Fluence audio](audio/fluence/README.md)
for runtime behavior and diagnostics.

## 4. Build Android images

```sh
source build/envsetup.sh
lunch lineage_thinksmart cp2a userdebug
m bootimage recoveryimage systemimage vendorimage
```

Use `vendorimage`, not `vendorimage-nodeps`, to include required build
dependencies such as kernel modules.

Boots are quiet by default; ADB `logcat` and `dmesg` remain available. For
on-screen diagnostics, export `THINKSMART_BOOT_CONSOLE=true` before `lunch`.

For the experimental software echo cancellation build, export
`THINKSMART_VOICE_AEC=true` before `lunch` and build `vendorimage`.
Unset the variable for the standard build.

Set the output paths and add Android's host tools to `PATH`:

```sh
PRODUCT="$PWD/out/target/product/thinksmart"
FLASH="$PWD/flash-images"
export PATH="$PWD/out/host/linux-x86/bin:$PATH"
mkdir "$FLASH"
```

## 5. Build lk2nd (optional)

Skip this step if you will preserve the installed lk2nd. To build a new loader,
install the ARM32 toolchain and Python signing dependencies listed in the
[upstream build guide](https://github.com/msm8916-mainline/lk2nd/blob/main/Documentation/building.md).
Clone lk2nd, or set `LK2ND` to an existing checkout:

```sh
LK2ND="$HOME/lk2nd"
git clone https://github.com/msm8916-mainline/lk2nd.git "$LK2ND"
make -C "$LK2ND" SIGN_BOOTIMG=1 LK2ND_QCDTBS= DEBUG=0 lk2nd-msm8953
```

Signing and empty QCDT are required for this model. `DEBUG` defaults to `1`;
display logging is off unless `DEBUG_FBCON=1`, so `DEBUG_FBCON=0` is unnecessary.
The loader is `build-lk2nd-msm8953/lk2nd.img` inside the lk2nd checkout.
Upstream uses public test signing credentials, not a private secure-boot key.

## 6. Prepare boot, system and vendor images

The Android build's `boot.img` is a payload, not a full physical boot image.
Use the matching DTB from the same build:

```sh
DTB="$PRODUCT/obj/KERNEL_OBJ/arch/arm64/boot/dts/qcom/apq8053-lenovo-cd-18781y.dtb"
```

Choose one of the following boot-image recipes.

### Preserve the installed lk2nd

Use this device's full physical 32 MiB boot backup containing lk2nd, never
another unit's. Reuse an existing backup while the installed lk2nd is unchanged.

If you need a new backup, read it on the host from this checkout with root ADB,
or use the EDL backup command in [FLASHING.md](FLASHING.md):

```sh
mkdir -p private
adb exec-out cat /dev/block/by-name/boot > private/original-physical-boot.img
```

Then, in the build shell:

```sh
python3 "$DEVICE/tools/prepare-boot.py" \
  --existing-boot "$PRIVATE/original-physical-boot.img" \
  --payload "$PRODUCT/boot.img" --dtb "$DTB" --output "$FLASH/boot.img"
```

### Include a new lk2nd

Use the signed loader from step 5. The helper checks layout, not signature
authenticity.

```sh
python3 "$DEVICE/tools/prepare-boot.py" \
  --lk2nd "$LK2ND/build-lk2nd-msm8953/lk2nd.img" \
  --payload "$PRODUCT/boot.img" --dtb "$DTB" --output "$FLASH/boot.img"
```

### Convert system and vendor to raw images

```sh
simg2img "$PRODUCT/system.img" "$FLASH/system.img"
simg2img "$PRODUCT/vendor.img" "$FLASH/vendor.img"
```

## 7. Generate clean-install wipe images

Skip this step for data-preserving updates. Generate fresh filesystems, never
use device userdata or metadata snapshots.

```sh
m userdataimage cacheimage
```

### Userdata

Enable ext4 encryption and per-file verity before first boot:

```sh
simg2img "$PRODUCT/userdata.img" "$PRODUCT/userdata-fbe.raw.img"
tune2fs -O encrypt,verity "$PRODUCT/userdata-fbe.raw.img"
e2fsck -f -n "$PRODUCT/userdata-fbe.raw.img"
img2simg "$PRODUCT/userdata-fbe.raw.img" "$FLASH/userdata-wipe.img"
rm -- "$PRODUCT/userdata-fbe.raw.img"
```

### Cache

```sh
cp "$PRODUCT/cache.img" "$FLASH/cache-wipe.img"
```

### Metadata (OEM)

Create a journaled ext4 filesystem for the stock 100 MiB OEM partition, using
the compiled SELinux contexts from this Android build. Android initializes its
metadata state on first boot.

```sh
mkdir "$PRODUCT/empty-metadata"
mkuserimg_mke2fs -s -T 0 -I 256 -L metadata \
  "$PRODUCT/empty-metadata" "$FLASH/metadata-wipe.img" ext4 /metadata 104857600 \
  "$PRODUCT/obj/ETC/file_contexts.bin_intermediates/file_contexts.bin"
rmdir "$PRODUCT/empty-metadata"
```

Wipe OEM (`/metadata`) only alongside userdata/cache for a clean install,
never on its own during a data-preserving update.

## 8. Prepare recovery (optional)

Recovery does not contain lk2nd. Sign it separately for `/recovery` using the
lk2nd checkout and signing dependencies from step 5:

```sh
python3 "$LK2ND/lk2nd/scripts/bootsignature.py" -s -t /recovery \
  -k "$LK2ND/lk2nd/certs/verity.pk8" -c "$LK2ND/lk2nd/certs/verity.x509.pem" \
  -i "$PRODUCT/recovery.img" -o "$FLASH/recovery.img"
printf %s SEANDROIDENFORCE >> "$FLASH/recovery.img"
test "$(stat -c %s "$FLASH/recovery.img")" -le 33554432 \
  && truncate -s 33554432 "$FLASH/recovery.img"
```

This uses upstream public test credentials. Confirm recovery boots on this
device before distributing it; signing alone does not make it boot-compatible.

## 9. Add flashing instructions and checksums

Copy the flashing guide:

```sh
cp "$DEVICE/FLASHING.md" "$FLASH/FLASHING.md"
```

If you generated wipe images, append their expanded sizes and hashes for
readback verification:

```sh
(
  set -e
  printf '\n## Expanded wipe-image checksums\n\n'
  printf '| Image | Expanded bytes | SHA-256 |\n|---|---:|---|\n'
  for image in userdata cache metadata; do
    raw="$PRODUCT/$image-readback.raw.img"
    simg2img "$FLASH/$image-wipe.img" "$raw"
    bytes=$(stat -c %s "$raw")
    digest=$(sha256sum "$raw")
    printf '| `%s-wipe.img` | %s | `%s` |\n' "$image" \
      "$bytes" "${digest%% *}"
    rm -- "$raw"
  done
) >> "$FLASH/FLASHING.md"
```

Hash only the recorded expanded lengths when checking wipe-image readbacks;
userdata has an unwritten tail outside its filesystem.

Finally, checksum the prepared images and guide:

```sh
(cd "$FLASH" && sha256sum *.img FLASHING.md > SHA256SUMS)
```

The prepared files are in `flash-images/`. Follow [FLASHING.md](FLASHING.md)
for installation or updates. Keep firmware inputs and device backups outside
that directory.
