# Emulation Box

This is a test of getting a cheap single board computer to run a PS1 emulator.  
I got a cheap [Amedia X98Q](https://x96mini.com/products/factory-sale-tv-box-x98q-amlogic-s905w2-quad-core-android-11-hdr-4k-video-play-2gb-16gb-wifi-5g-smart-ott-set-top-box-for-home)
Android TV box, and want to load a tiny linux distro to run DuckStation.

I found that the upstream linux support for this device is ongoing and might be patched in a year or more.
For now, [CoreELEC](https://coreelec.org/) seems to have great support for these Amlogic devices.

## Building CoreELEC

First apply the patches generated against the `coreelec-22` branch, on commit `b8fc31f312`:

```bash
git clone git@github.com:CoreELEC/CoreELEC.git
cd CoreELEC
git checkout b8fc31f312
git am ../*.patch 
```

I build on a remote machine, easiest way to copy over the sources is:

```bash
rsync -avz --delete --progress   --exclude 'build.*' --exclude 'CoreELEC-*.img.gz' --exclude 'target/' --exclude 'sources/' ~/Workspace/playstation-revival/emulation-box/  <remote>:~/Workspace/playstation-revival/emulation-box/
```

Then build the container with all the needed build tools, and create the image:

```bash
podman build -t coreelec-builder -f coreelec-build.containerfile .
podman run --rm --userns=keep-id -v ./CoreELEC:/home/builder/CoreELEC:z -w /home/builder/CoreELEC coreelec-builder make image
```

Note: to clean build a package use `./scripts/clean <package>`

The resulting firmware image should then be named something like:

```
target/CoreELEC-Amlogic-no.aarch64-22.0-Piers_devel_2026-Generic.img.gz
```

## Flashing CoreELEC Linux

Take built image and flash it onto a USB-thumbdrive or SD-card using:

```bash
zcat <image path>.img.gz | sudo dd of=<device path> bs=4M status=progress oflag=sync
```

After flashing, you might need to re-plug the device or force the kernel to scan the volumes again.
Then make sure to select the right device tree:

```bash
cp <media>/COREELEC/device_trees/<device>.dtb <media>/COREELEC/dtb.img
```

## Seting up games

After ripping your ROMs and dumping your console's BIOS, you can create a folder structure like:

```
ps1-dump
├── bios
│   └── bios.bin
├── covers
│   ├── SLES-02088.jpg
│   ├── <all game codes you care about>
│   └── SLES-02733.jpg
└── <game roms>
```

The cover pictures can come from a repo like [xlenore's psx-covers](https://github.com/xlenore/psx-covers).

Then to deploy this on the CoreELEC system:

```bash
sudo rsync -ah --info=progress2 ps1-dump <media>/STORAGE/roms/
sync
```

Note: you will need to boot the flashed CoreELEC image once, so that the storage partition is initialized.
Also when inserting the boot-media back into your PC, you might need to manually mount the storage partition.
