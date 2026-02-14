To create a vendored tarball for the Flatpak (on Flathub) use:

```shell
tar --format=gnu -czf simpliplay-vendor-v2.tar.gz ~/Downloads/simpliplay
```

or wherever the vendored folder is on your machine - it should include the subfolder 'simpliplay' inside the folder to be compressed to avoid build conflicts with current YAML