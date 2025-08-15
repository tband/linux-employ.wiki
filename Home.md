# Welcome to the linux-employ wiki!
The steps to do when a customer enters the Repair Cafe:

1. Introduce Linux. See if he/she understands what might not work. Have some PC's ready for demo. The installation server can be used as demo device, or you can boot the customer's laptop into a live Mint installation. In this way the customer can already see how Linux works on his/her PC.
2. Before installing Linux on a laptop, make sure the customer understands all his data will be lost! A dual boot installation is possible but takes much more time and it's not 100% sure no data is lost. Dual booting means making an existing partition smaller and that takes a lot of time/effort and is a small risk. Don't offer that. If the user insists he can of course do it himself with your help.
3. Connect the Ethernet adapter of the laptop with the server network with a patch cable (use an 8 port network switch for instance).
4. To enable network boot (PXE boot) on most computers, you typically need to access the BIOS or UEFI firmware settings during the boot process. The key sequence can vary depending on the manufacturer of your motherboard or computer. Here are some common key sequences for different brands:</p>

> 
> | Manufacturer      | Key Sequence         |
> |-------------------|----------------------|
> | Dell              | F2 or F12            |
> | HP                | F10 or Esc           |
> | Lenovo            | F1 or F12            |
> | ASUS              | F2                   |
> | Acer              | F2 or Del            |
> | Toshiba           | F2                   |
> | MSI               | Del or F2            |
> | Gigabyte          | Del or F2            |

### Steps to Enable Network Boot
1. **Restart your computer**.
2. **Press the appropriate key** during the boot process to enter the BIOS/UEFI settings.
3. **Navigate to the Boot menu**.
4. **Look for an option related to Network Boot or PXE Boot** and enable it.
5. **Save changes and exit** the BIOS/UEFI.
