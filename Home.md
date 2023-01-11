This example is intended for usage with with KasperskyOS PSL (policy specification language) educational course - (link TBD).

## Overall example architecture

It consists of two processes - **echo.Server** and **echo.Client**. 
Both processes are declared and started statically from **einit/src/init.yaml**.
IPC has the name **server_connection** and in declared statically in the same file.

![app_structure.puml](https://www.plantuml.com/plantuml/png/JOun3e9044NxESKcDZf7M1g85p2XD1QuV62Dp6w60UFjNQdeVjvBNdwzMAVsUIwkoTcrfckmLK7iiwONWZb2c595p1vYqRwEMkW6_IFs8SqvIJ5qYpBkZ7qKWmvTm07o_JGg80y_mwRKx-fyEOJf-evbLLH3-lBe1m00)

Once in ... Client makes a request to Server with...
Server replies with...

## Example build process

> ℹ️  Each KasperskyOS app should have three layers of sources:
> 1. Functional code sources
> 2. Process declarations (for building IPC communications)
> 3. Security policy (for controlling IPC communications)

This example like other KasperskyOS apps is built with CMake.

![app_build_cmake.puml](https://www.plantuml.com/plantuml/png/RP0n3i8m34Ntdi9pX_GAHLr1Gk84RMAGHKWhsmLwUsW2I0dTlj-NdYsteZthOn3OJHCCCtbNrT1qX_wAUn8Leq-jwXeOPPpPeZH72XT3pczGMz8JyXtPOCaxJnZqossS_fV-6c7Rf6Xiv8ndq15oZSHbMvfFisfIp3NvbKY1Dez9nIfPWrdwco-ue9sPT36J-Ah5uDwFVG40)

## Principle of policy control

KasperskyOS security system controls five system-wide events.
All rules (policies) can be attached to 

## Principle of policy debugging

TBD

## Per-lesson policy modifications

TBD




