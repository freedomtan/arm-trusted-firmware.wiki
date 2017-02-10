## Steps for Builing MT8173 BL31 image

0. get branch v20160328 of my evb-utils (https://github.com/freedomtan/evb-utils.git) and update the preloader and the BL31 image with '[./update-notee.sh](https://github.com/freedomtan/evb-utils/blob/v20160328/update-notee.sh)'
1. get aarch64 toolchain and added it to your $PATH. I used Linaro's toolchain (https://releases.linaro.org/components/toolchain/binaries/latest-5.1/aarch64-linux-gnu/gcc-linaro-5.1-2015.08-x86_64_aarch64-linux-gnu.tar.xz)
2. get patched ATF (https://github.com/freedomtan/arm-trusted-firmware): 
'make CROSS_COMPILE=aarch64-linux-gnu- PLAT=mt8173 DEBUG=1'
3. pack 'build/mt8173/debug/bl31.bin' to an image with the 'mkbl31image' from my evb-utils (e.g., '../evb-utils/mkbl31image build/mt8173/debug/bl31.bin ATF 0xFFFFFFFF 0 bl31-debug.img') and flash it (e.g., 'fastboot flash TEE1 bl31-debug.img')

## ATF with OS Initiated mode
get linux kernel and related SoC idle patches, e.g., a [4.8-based branch](https://git.linaro.org/people/freedom.tan/linux-8173.git/log/?h=v4.8-mt8173-soc-idle) or a [4.10-rc7-based branch](https://git.linaro.org/people/freedom.tan/linux-8173.git/log/?h=v4.10-rc7-mt8173-soc-idle)

1. check out OSI-enabled ATF code from related branches, e.g., the recent [patches-for-8173evb-osi-0206-2017](https://github.com/freedomtan/arm-trusted-firmware/tree/patches-for-8173evb-osi-0206-2017), of my ATF fork
2. 'make CROSS_COMPILE=aarch64-linux-gnu- PLAT=mt8173 DEBUG=1  ERROR_DEPRECATED=1 PSCI_EXTENDED_STATE_ID=1'; then pack the image

