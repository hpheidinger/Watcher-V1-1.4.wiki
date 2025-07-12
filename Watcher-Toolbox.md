Watcher comes with a set of over 20 powerful tools for information, measuring, navigation, and maintenance.
For instant access these tools are all linked to $TOOLS_LINK (/usr/local/sbin) during Watcher startup.

So for integration, the superuser should extend the PATH with /usr/local/sbin; e.g. in ~/.bashrc to get convenient access to Watcher tools. 

Activated tools are defined in watcher.conf:

```text
#################################################################
# Watcher tools ..
#################################################################
# Path where common tools are linked by the master and modules
# Should be included in the PATH variable for 'root'
TOOLS_LINK=/usr/local/sbin
TOOLS='
Attackrate      Blacklist       Check           Dynload
Freeme          Huntip          Jump            Looprate
Masterpath      Module          MyFritzBox      MyRouter
Procrate        Refresh         Restart         Rules
SetDebug        Sqlrate         SqlTrace        TidyDB
Totalnodes      Trace           Untreated       Watcher-Report
Whitelist
'
```

All Watcher tools start with an upper-case Letter to avoid conflicts.
For a detailed explanation, see the appendix in the official "Watcher-Master" PDF documentation.

Example: Procrate

```text
[root@vmd123606 ~]# Procrate mx
-------------------------------------------------------------------------
Watcher 1.4Prod - Processing rate for module: MX
-------------------------------------------------------------------------
Records: 3532
-------------------------------------------------------------------------
      |           Min            Max            Avg |   Median proc/sec
Loop  |       21.00ms      1900.00ms       103.77ms |  46.00ms  21.74
Filter|        2.00ms      1878.00ms        72.32ms |  12.00ms  83.33
-------------------------------------------------------------------------
Median is what you get mostly
```

