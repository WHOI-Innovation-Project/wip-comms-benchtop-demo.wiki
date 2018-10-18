## Bench test (IFCB 102)

- Install driver for [Anker USB Ethernet Adapter](https://www.anker.com/products/variant/usb-3-0-to-gigabit-ethernet-adapter/A7610011)
- Internet Connection Sharing for the internet enabled adapter ("Local Area Connection 2", then set "Home networking connection: Local Area Connection 3"). Win7 machine is 192.168.137.1/24 and other machines are DHCP (assigned to 192.168.137.x/24, but GobySoft payload is statically assigned to 192.168.137.10).
- Tested OpenVPN connectivity, unplugged Win7 and ensured OpenVPN resumed when Win7 did.
- Read-only Samba mount to `/media/data/ifcb`
```
//192.168.137.1/data /media/data/ifcb cifs username={user},password={password},vers=2.0,dir_mode=0555,file_mode=0444,x-systemd.automount,x-systemd.device-timeout=30 0 0
```

## Install Python code

Dependencies (in live-build image now):
```
# for pyifcb
sudo apt install python3 python3-scipy python3-pandas python3-h5py python3-requests python3-pil python3-skimage python3-pip
sudo -H python3 -m pip install rectpack pysmb

# for wip-comms-ifcb-imagedb
sudo apt install python3-psycopg2
```

```
git clone https://github.com/joefutrelle/pyifcb.git
sudo python3 -m pip install pyifcb
git clone https://github.com/WHOIGit/wip-comms-ifcb-imagedb.git
```

## Setup database

```
postgres@wip-pi-0:~$ createuser --interactive
Enter name of role to add: wipcomms
Shall the new role be a superuser? (y/n) y
postgres@wip-pi-0:~$ createdb wipcomms
postgres@wip-pi-0:~$ psql

https://www.howtoforge.com/tutorial/postgresql-on-ubuntu-16-04/

```
