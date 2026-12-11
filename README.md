# OnigiriWrt releases

Firmware images and target package feeds for OnigiriWrt.

## Images

Images are published as [releases](../../releases). Each release lists the supported devices, the internal and upstream commits, and the pinned feeds.

## Target feeds

Each build pushes its kernel modules and target packages to branch `<build>/<revision>`, for example `ipq50xx_512/r39380-0f82c6190d`. Images point their target feed at the branch they were built from:

```
https://raw.githubusercontent.com/onigirisoftware/onigiriwrt-release/refs/heads/<build>/<revision>/targets/<target>/<subtarget>/packages/packages.adb
```

All other packages come from the OpenWrt snapshot feeds.

| Build | Devices |
|---|---|
| `en7523` | viettel_vgp-42x6v1, vnpt_gw040-ns |
| `ipq50xx_512` | cig_wf-810, cig_wf-810d, cig_wf-810df |
| `ipq50xx_256` | xiaomi_cr8806 |
| `ipq60xx_512` | jdcloud_re-ss-01 |
| `ipq60xx_1024` | jdcloud_re-cs-02 |
| `filogic` | sdmc_nr3053 |
| `filogic_lowmem` | viettel_vap-32x6 |
