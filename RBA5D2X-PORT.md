# RB-A5D2X bootstrap port (work in progress)

This tree is based on Microchip AT91Bootstrap commit `661b4d4f`, used by
the local Scarthgap meta-atmel recipe. It includes SD1 and QSPI defconfigs
derived from the custom 3.8 branch `at91bootstrap-rba5d2x_v3.8.12`.

The board's legacy DDR2 controller geometry, refresh setting, timings and
control-register bits have a dedicated `DDR_RBA5D2X` configuration. The
UART1 I/O set 1 and SDMMC1 pins correspond to the legacy board code. QSPI
uses bus 1, I/O set 2, image offset 0x20000 and image size 0x80000. The
upstream SPI-NOR table already recognizes JEDEC ID 0xc22019.

The SD1 and QSPI configurations were cross-compiled using GCC 11 in an Ubuntu
22.04 container. Compilation does not prove correct DDR initialization or boot.
The port must be checked against the board hardware and both boot paths
must be tested before deployment. Yocto integration is still outstanding.


build command

cd C:\Deva_Workspace\Training\RB-a5d2x

podman run --rm --user root `
  -v C:/Deva_Workspace/Training/RB-a5d2x/at91bootstrap-scarthgap:/src `
  -v C:/Deva_Workspace/Training/RB-a5d2x/migration-inputs/build-bootstrap.sh:/tmp/build-bootstrap.sh `
  docker.io/phybuilder/yocto-ubuntu-22.04:latest `
  sh /tmp/build-bootstrap.sh