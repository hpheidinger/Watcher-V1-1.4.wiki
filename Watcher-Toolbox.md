Watcher comes with a set of over 30 tools for information, navigation and maintenance.
For instant access these tools are all linked to $TOOLPATH (/usr/local/sbin)

Watcher - Master Manual - [DRAFT]
6.2.1 Informational commands
6.2.1.1 Trace
Trace [LG|MX|MB|WB|GE]
Trace [lg|mx|mb|wb|ge]
The ‘Trace’ command directly shows the module’s trace file of choice. You don’t have to go to the
module’s path or have to type in the module’s trace file path.
6.2.1.2 Watcher-Report
Watcher-Report (no options)
Watcher-Report -d
Watcher-Report is a complete rewrite in Watcher-1,4 to provide information of records with
separation of CIDRs, nIPs (normal/single IPs) and xIPs (extended IP range of CIDRs)
Watcher-Report without options prints out a list with the current filling state of IPSETs, databases
and contribution by dynloaders. It summarizes the detail values in the ‘Grand totals’ section at the
end and points out the manually maintained black- and white-list.
This is useful for a quick ad-hoc overview at a console.
===============================================================================
Watcher-Report2 of vmd123606.contaboserver.net, almalinux 9.5
Date: 2025-03-12 16:14:54
===============================================================================
_____ Internal IP sets ________________________________________________________
| Records CIDRs nIPs xIPs
Internal IPset 'custody' : 176 0 176 0
Internal IPset 'tarpit' : 1 0 1 0
_______________________________________________________________________________
Totals internal IPsets » 177 0 177 0
_____ Dynloader _______________________________________________________________
| Records CIDRs nIPs xIPs
DROPS contrib. by 'spamhaus' : 1352 1352 0 15,458,048
DROPS contrib. by 'spamhaus-asn' : 174 0 174 0
_______________________________________________________________________________
Total DROPS from dynloaders » 1526 1352 174 15,458,048
_____ Module databases ________________________________________________________
----- Login ------------------------
| Records CIDRs nIPs xIPs
NX Domains . 217 0 217 0
Fake hosts . 96 0 96 0
True hosts . 37 0 37 0
Watcher Master 1.4 Page 31 of 52
Watcher - Master Manual - [DRAFT]
DROPs in module DB 'WatchLG-DB' : 350 0 350 0
----- Mail -------------------------
| Records CIDRs nIPs xIPs
NX Domains . 1240 0 1240 0
Fake hosts . 51 0 51 0
True hosts . 115 0 115 0
----- Mailbox ----------------------
| Records CIDRs nIPs xIPs
NX Domains . 5 0 5 0
Fake hosts . 1 0 1 0
True hosts . 20 0 20 0
DROPs in module DB 'WatchMX-DB' : 1432 0 1432 0
----- WEB --------------------------
| Records CIDRs nIPs xIPs
Aggressor . 57 0 57 0
Bot . 5414 0 5414 0
Destroyer . 27 0 27 0
Exploits . 11 0 11 0
Forbidden . 35 0 35 0
Illegal-joomla . 496 0 496 0
Illegal-Wordpress . 7 0 7 0
DROPs in module DB 'WatchWB-DB' : 6047 0 6047 0
_______________________________________________________________________________
Total of module DBs » 7829 0 7829 0
_____ Geo Tracker _____________________________________________________________
| Records CIDRs nIPs xIPs
Pseudo module DB 'GeoTrack-DB' : 1 0 1 0
_______________________________________________________________________________
Total DROPs in GeoTrack » 1 0 1 0
_____ Geo blockings ___________________________________________________________
(ZONES='cn ru kp by er br in za ir eg et')
| Records CIDRs nIPs xIPs
DROPs contrib. by ipdeny 'geo-cn' : 5500 5500 0 343,160,576
DROPs contrib. by ipdeny 'geo-ru' : 8383 8383 0 44,948,224
DROPs contrib. by ipdeny 'geo-kp' : 1 1 0 1,024
DROPs contrib. by ipdeny 'geo-by' : 95 95 0 1,789,440
DROPs contrib. by ipdeny 'geo-er' : 1 1 0 4,096
DROPs contrib. by ipdeny 'geo-br' : 4604 4604 0 81,499,904
DROPs contrib. by ipdeny 'geo-in' : 6726 6726 0 41,673,472
DROPs contrib. by ipdeny 'geo-za' : 1499 1499 0 27,087,104
DROPs contrib. by ipdeny 'geo-ir' : 1629 1629 0 10,953,984
DROPs contrib. by ipdeny 'geo-eg' : 171 171 0 24,147,968
DROPs contrib. by ipdeny 'geo-et' : 15 15 0 368,640
_______________________________________________________________________________
Total geo blockings » 28624 28624 0 575,634,432
##### Grand totals ############################################################
###############################################################################
_____ Blacklist (manually maintained in /root/bin/Watcher) ____________________
| Records CIDRs nIPs xIPs
DROPs in 'blacklist' : 14 12 2 33,714,688
Watcher Master 1.4 Page 32 of 52
Watcher - Master Manual - [DRAFT]
_______________________________________________________________________________
Blacklist totals » 14 12 2 33,714,688
===== Total firewall ==========================================================
| Records CIDRs nIPs xIPs
_______________________________________________________________________________
Total drops in firewall » 38171 29988 8183 624,807,168
_____ Whitelist (manually maintained in /root/bin/Watcher) ____________________
| Records CIDRs nIPs xIPs
ACCEPTS in 'whitelist' : 18 1 17 16,777,216
_______________________________________________________________________________
Whitelist totals » 18 1 17 16,777,216
===== [ Watcher-Report2 finished! ] ===========================================