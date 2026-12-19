# Local Manifest - POCO F3 / Redmi K40 / Mi 11X (alioth)

## Clone Local Manifest

```bash
git clone -b alioth-shinkai https://github.com/romiyusnandar/android_local_manifest.git .repo/local_manifests
```

## Sync

```bash
repo sync -c --no-clone-bundle --no-tags -j$(nproc --all)
```
