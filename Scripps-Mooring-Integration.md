## Bench test (IFCB 102)

- Install driver for [Anker USB Ethernet Adapter](https://www.anker.com/products/variant/usb-3-0-to-gigabit-ethernet-adapter/A7610011)
- Internet Connection Sharing for the internet enabled adapter ("Local Area Connection 2", then set "Home networking connection: Local Area Connection 3"). Win7 machine is 192.168.137.1/24 and other machines are DHCP (assigned to 192.168.137.x/24, but GobySoft payload is statically assigned to 192.168.137.10).
- Tested OpenVPN connectivity, unplugged Win7 and ensured OpenVPN resumed when Win7 did.
