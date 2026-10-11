# LineageOS 23.2 (Android 16) for Google Trogdor

Local manifest to set up and sync repositories for building LineageOS 23.2 (Android 16) on Google Trogdor (`trogdor`).

---

## 1. Initialize LineageOS 23.2 Source Tree

```bash
mkdir -p lineage-23.2 && cd lineage-23.2
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs --depth=1
```

---

## 2. Add Local Manifest

```bash
curl -o .repo/local_manifests/local_manifest.xml -L https://raw.githubusercontent.com/YAJATapps/android_local_manifest_google_trogdor/refs/heads/lineage-23.2/local_manifest.xml --create-dirs
```

---

## 3. Sync Repositories

```bash
repo sync
```

This will pull:
- `device/google/trogdor` (Device tree & packaging tools)
- `kernel/google/trogdor` (Linux 6.12 Android Common Kernel)
- `vendor/google/trogdor` (Firmware blobs and prebuilts)
- `packages/apps/InstallAndroid` (Internal storage installer app)

---

## 4. Apply Patches

```bash
./device/google/trogdor/patches.sh
```
