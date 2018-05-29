1. ~Create master SSH keypair~

2. Create a root CA authrity [link](https://datacenteroverlords.com/2012/03/01/creating-your-own-ssl-certificate-authority/)

3. ~On hyper0 or hyper1 ... install mongo, speak with Pras > should be a vm host on hyperX server, with mongoDb instance~

4. ~Printers.conf/ppd's for all ubuntu 14.04 >> document See more notes on [[printer project page]]~

5. ~**BGprinter0.ber...com** , scan to email - LDAP or any other directory import. Using Office365 as LDAP server.~ 

  ~* I need a log from the ldaps server, the HP printer does not provide any error logging.~

6. Encryption methods for running docker containers
    * email was sent to Kyle, Pras was cc'ed, with initial offer to consider encrypted home directory.

7. Ben - asked for a password solution for mongoDB

8. Backups: [Initial discussion documented here](https://docs.google.com/document/d/1dUPz0ApGVxxiq1I7ggIrX9E7cjadMR0cB2iEv_Qv7Zo/edit#heading=h.mqaycsvzm9yt)

   * Base requirement spreadsheet - [here](https://docs.google.com/spreadsheets/d/1DKJYRcNuHcAWvb10GjMo4QQPbGk9o9xDmMHAg-Zumyg/edit#gid=0)

9. Esxi - does it support ldap authentication (to its web interface)


Misc:

* Infrastructure website https://github.com/berkshiregrey/bg_infrastructure/wiki

* initramfs, boot with static IP and ssh: [link](https://billing.flokinet.is/index.php?rp=%2Fknowledgebase%2F14%2FRemote-unlock-encrypted-LVM.html) - **bote**: example IP is wrong, format is  
`IP=192.168.0.10::192.168.0.1:255.255.255.0:eugenemdavis.com:eth0 `(hostname is optional).

* TCP port hacks in Bash [link](http://xmodulo.com/tcp-udp-socket-bash-shell.html)
