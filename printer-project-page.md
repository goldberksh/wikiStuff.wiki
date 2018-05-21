In order to add printers in a sane and durable way:
1. Being a preliminary samsung driver was installed on printer-setup, we must first test a samsung printer setup on a fresh installation of 14.04, to make sure the "add printer" wizard is capable of adding the samsung printer.
   1. If the driver is absent, then the preliminary driver's installation needs to be a part of the script.

**list of printers**
* Printers run bg0-6
* Printer login: **user:** admin/root pass: **site standard**

* locations:
  1. bg0 (HP 577 DW), behind reception
  2. bg1 - Boston common, beneath the large display **Samsung M283x**
  3.  bg2 - a Samsung M283x Series, same as bg1, **location unknown**
  4. bg3 Brother HL-3140CW **location unknown**
  5.  bg4 Brother MFC-L2700DW **location unknown** **This is a private printer, no driver work is required"
  6. bg5 not available online, does not respond to ping **This is the plotter, no driver work is required"
  7. bg6 a Samsung M283x Series, same as bg1, **location unknown**

### Samsung M283x printers
from the uld packages, (stored in gold-laptop:/usr/src/samsungPrinter/uld_v1.00.36_00.91.tar.gz) it seems that running 

`sudo sh ./noarch/package_install.sh printer-meta `

commenting the section  # Setup firewall support in file

`noarch/security.pkg`

mutes the firewall user input, and moves forward with the installation of the driver package. 

Running these commands seems to installed the printer correctly

`sudo cp x86_64/rastertospl /opt/smfp-common/printer/bin/`

`ln -s /opt/smfp-common/printer/bin/rastertospl /usr/lib/cups/filter/rastertospl`

