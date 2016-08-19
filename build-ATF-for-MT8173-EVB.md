## Steps for Builing MT8173 BL31 image

0. get branch v20160328 of my evb-utils (https://github.com/freedomtan/evb-utils.git) and update the preloader and the BL31 image with '[./update-notee.sh](https://github.com/freedomtan/evb-utils/blob/v20160328/update-notee.sh)'
1. get aarch64 toolchain and added it to your $PATH. I used Linaro's toolchain (https://releases.linaro.org/components/toolchain/binaries/latest-5.1/aarch64-linux-gnu/gcc-linaro-5.1-2015.08-x86_64_aarch64-linux-gnu.tar.xz)
2. get patched ATF (https://github.com/freedomtan/arm-trusted-firmware): 
'make CROSS_COMPILE=aarch64-linux-gnu- PLAT=mt8173 DEBUG=1'
3. pack 'build/mt8173/debug/bl31.bin' to an image with the 'mkbl31image' from my evb-utils (e.g., '../evb-utils/mkbl31image build/mt8173/debug/bl31.bin ATF 0xFFFFFFFF 0 bl31-debug.img') and flash it (e.g., 'fastboot flash TEE1 bl31-debug.img')


## Dirty hacks to remove ENABLE_PLAT_COMPAT (see [the migration guide](https://github.com/ARM-software/arm-trusted-firmware/blob/master/docs/platform-migration-guide.md) for more details of API changes)
1. check out the [hacks-for-8173evb-no-compat](https://github.com/freedomtan/arm-trusted-firmware/tree/hacks-for-8173evb-no-compat) branch
2. 'make CROSS_COMPILE=aarch64-linux-gnu- PLAT=mt8173 DEBUG=1'; then pack the image

## Dirty hacks to enable PSCI_EXTENDED_STATE_ID and a bit cleanup
Removed all calls to deprecated functions

1. check out the [hacks-for-8173evb-w-extended-id](https://github.com/freedomtan/arm-trusted-firmware/tree/hacks-for-8173evb-w-extended-id) branch
2. 'make CROSS_COMPILE=aarch64-linux-gnu- PLAT=mt8173 DEBUG=1  ERROR_DEPRECATED=1 PSCI_EXTENDED_STATE_ID=1'; then pack the image

## Dirty hacks to enable OS Initiated mode
need more works to have a real one, but this one somehow works with [a 4.6-rc4 branch](https://git.linaro.org/people/freedom.tan/linux-8173.git/shortlog/refs/heads/v4.6-rc4-mt8173-soc-idle) + SoC idle patches

1. check out the [hacks-for-8173evb-os-initiated-mode](https://github.com/freedomtan/arm-trusted-firmware/tree/hacks-for-8173evb-os-initiated-mode) branch
2. 'make CROSS_COMPILE=aarch64-linux-gnu- PLAT=mt8173 DEBUG=1  ERROR_DEPRECATED=1 PSCI_EXTENDED_STATE_ID=1'; then pack the image

