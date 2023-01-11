This example is intended for usage with with KasperskyOS PSL (policy specification language) educational course - (link TBD).

## Overall example architecture

It consists of two processes - **echo.Server** and **echo.Client**. Both processes are declared and started statically from **einit/src/init.yaml**.
IPC has the name **server_connection** and in declared statically in the same file.

## Example build process

> <i class="fa-solid fa-circle-info"></i> Each KasperskyOS app should have three layers of sources:
> 1. Functional code sources
> 2. Process declarations (for building IPC communications)
> 3. Security policy (for controlling IPC communications)

This example like other KasperskyOS apps is built with CMake.


