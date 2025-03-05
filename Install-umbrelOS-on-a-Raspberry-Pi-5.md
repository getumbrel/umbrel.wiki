> [!NOTE]
> umbrelOS is designed for the [Umbrel Home](https://umbrel.com/umbrel-home). Support for other devices is best-effort and not guaranteed. Some features like external storage support and Migration Assistant are not available - see our [feature comparison](https://github.com/getumbrel/umbrel/wiki/umbrelOS-on-Umbrel-Home-vs.-DIY) for more details.

umbrelOS can be installed on a Raspberry Pi 5 in a number of configurations. The two most common are:

1. **Recommended:** [Installing umbrelOS on the NVMe or USB drive](#installing-umbrelos-on-the-nvme-or-usb-drive)
2. **Not recommended:** [Installing umbrelOS on a microSD card and using an external SSD for storage](#installing-umbrelos-on-a-microsd-card-and-using-an-external-ssd-for-storage)

# Installing umbrelOS on the NVMe or USB drive
In this configuration, you will install umbrelOS directly on an NVMe drive or USB drive, which will be automatically partitioned to store umbrelOS and your data.

> [!NOTE]
> Booting from NVMe or USB instead of a microSD card is only supported on Raspberry Pi 5 for umbrelOS 1.2.0 and later. Booting from NVMe or USB is not supported on Raspberry Pi 4. Additionally, certain NVMe drives may not be compatible with specific NVMe HATs. It is crucial to check the compatibility of your NVMe drive with the HAT you are using before proceeding. HAT manufacturers typically provide lists of compatible drives and known quality issues on their websites. Using a drive not on the compatible list may result in instability or failure to boot. Also, make sure to check the quality of your NVMe SSD, as some drives are of poor quality or have reported issues that could affect performance and reliability.

## What you will need
- Raspberry Pi 5
- Official Raspberry Pi power supply
- Ethernet cable
- Either an NVMe drive + HAT or USB drive (depending on your preference)

## Steps
> [!NOTE]
> If you have an early Raspberry Pi 5 model, you may need to update the bootloader firmware in order to be able to boot from NVMe. If this is the case, please follow the official Raspberry Pi documentation on how to update the bootloader firmware: https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#bootloader_update_stable

1. Download the latest [umbrelOS image](https://download.umbrel.com/release/latest/umbrelos-pi5.img.zip) for Rasberry Pi 5.

2. Download [Balena Etcher](https://etcher.balena.io/) on your computer. It is required to flash the umbrelOS image that you downloaded in the previous step to your NVMe or USB drive.

3. Attach your NVMe drive or USB drive to your computer. For the NVMe drive, you will need to use a USB adapter to connect it to your computer.

4. Flash the umbrelOS image to your NVMe drive or USB drive using Balena Etcher. Once the flashing process is complete, safely eject the drive from your computer.

5. Attach the NVMe drive or USB drive to your Raspberry Pi 5.

6. Connect your Raspberry Pi 5 to your network using an Ethernet cable.

7. Power on your Raspberry Pi 5 using the official Raspberry Pi power supply. Third-party power supplies often cannot deliver the required current or maintain a stable voltage, leading to system instability, microSD card corruption, and corruption or data loss on connected hard drives.

8. And that's it! Wait for a few minutes for umbrelOS to boot up. You can access umbrelOS by navigating to http://umbrel.local on any device connected to the same network.

> [!WARNING]
> The boot order on your Raspberry Pi 5 is set to boot from a microSD card preferentially before booting from NVMe or USB. Make sure that you do not have a bootable microSD card inserted when booting from NVMe or USB. If you have a microSD card inserted, the Raspberry Pi 5 will boot from the microSD card instead of the NVMe or USB drive.


***


# Installing umbrelOS on a microSD card and using an external SSD for storage

> [!WARNING]
> Installing umbrelOS on a microSD card is not recommended primarily because microSD cards have a limited number of write cycles. Over time, frequent read and write operations can cause the microSD card to wear out and fail, leading to system instability, data corruption, and potential data loss. Also, microSD cards generally offer lower performance and durability compared to NVMe or USB drives, which are better suited for the continuous operation required by umbrelOS. For a more reliable and long-lasting setup, it is advisable to boot from NVMe or USB storage.

In this configuration, you will install umbrelOS on a microSD card and then use a separate external SSD to store your data.

## What you will need
- Raspberry Pi 5
- Official Raspberry Pi power supply
- Ethernet cable
- microSD card (32GB or larger)
- External SSD

## Steps
1. Download the latest [umbrelOS image](https://download.umbrel.com/release/latest/umbrelos-pi5.img.zip) for Rasberry Pi 5.

2. Download [Balena Etcher](https://etcher.balena.io/) on your computer. It is required to flash the umbrelOS image that you downloaded in the previous step to your microSD card.

3. Attach your microSD card to your computer (you may need a microSD card reader).

4. Flash the umbrelOS image to your microSD card using Balena Etcher. Once the flashing process is complete, safely eject the card from your computer.

5. Insert the microSD card into your Raspberry Pi 5.

6. Attach your external SSD to your Raspberry Pi 5 using an available USB port.

7. Connect your Raspberry Pi 5 to your network using an Ethernet cable.

8. Power on your Raspberry Pi 5 using the official Raspberry Pi power supply. Third-party power supplies often cannot deliver the required current or maintain a stable voltage, leading to system instability, microSD card corruption, and corruption or data loss on connected hard drives.

9. And that's it! Wait for a few minutes for umbrelOS to boot up. You can access umbrelOS by navigating to http://umbrel.local on any device connected to the same network.