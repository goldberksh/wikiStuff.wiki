1. ~Create master SSH keypair~

2. Create a root CA authrity [link](https://datacenteroverlords.com/2012/03/01/creating-your-own-ssl-certificate-authority/)

3. ~On hyper0 or hyper1 ... install mongo, speak with Pras > should be a vm host on hyperX server, with mongoDb instance~

4. Printers.conf/ppd's for all ubuntu 14.04 >> document
   * Started work with "Printer_Setup" VM. See more notes on [[printer project page]]

5. **BGprinter0.ber...com** , scan to email - LDAP or any other directory import. Using Office365 as LDAP server. 
   * I need a log from the ldaps server, the HP printer does not provide any error logging. 
* Printers run bg0-6
* Printer login:
 user: admin/root
 standard pass: " the classic"
* locations:
  1. bg0 (HP 577 DW), behind reception
  2. bg1 - Boston common, beneath the large display
  3.  bg2 - a Samsung M283x Series, same as bg1, **location unknown**
  4. bg3 Brother HL-3140CW **location unknown**
  5.  bg4 Brother MFC-L2700DW **location unknown**
  6. bg5 not available online, does not respond to ping
  7. bg6 a Samsung M283x Series, same as bg1, **location unknown**

6. Encryption methods for running docker containers



Misc:

* Infostructure website https://github.com/berkshiregrey/bg_infrastructure/wiki

* initramfs, boot with static IP and ssh: [link](https://billing.flokinet.is/index.php?rp=%2Fknowledgebase%2F14%2FRemote-unlock-encrypted-LVM.html) - **bote**: example IP is wrong, format is  
`IP=192.168.0.10::192.168.0.1:255.255.255.0:eugenemdavis.com:eth0 `(hostname is optional).

* TCP port hacks in Bash [link](http://xmodulo.com/tcp-udp-socket-bash-shell.html)

