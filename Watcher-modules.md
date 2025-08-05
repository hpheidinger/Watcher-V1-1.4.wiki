This section discusses modules in a little more detail.

There are two general types of module:
* regular modules
* pseudo modules

All module types have a common mark. They are fed by a FiFo in /var/log/.pipes/<_module name_> from which the module reads the information that is passed to it.


## Regular modules
Regular modules are **fed by the system logger**; e.g., _syslog-ng_ (recommended).

The system logger reads log lines from the service processes (sshd, postfix, dbmail/dovecot, apache) and writes them to the log file in /var/log/... The log-line then goes in real-time to the Watcher's particular module FiFo for processing by the module.

## Pseudo modules
Pseudo modules are **_not_ fed by the system logger** but are a sink for other resources; e.g., the regular modules.
They have an exclusive database to store and retrieve information, and they have their individual trace files in the module path.
But they do not have rules/rulesets under the module path and are configured by variables in their *.conf file.
For instance, the pseudo mode GeoTrack is configured by a 'ZONES=' variable in its _GeoTrack.conf_ module configuration file.

## General module architecture
All 'regular modules' have the same architecture as shown in the following diagram.

<img width="945" height="811" alt="Module-Architecture" src="https://github.com/user-attachments/assets/8a901041-18e7-483f-a17f-10a151fbb688" />

Regular modules read service logs in real-time from the system logger and have service-specific rules attached in a ../rules directory for filtering service logs for malicious 'affairs'. The filter rules then call filter functions if a 'pattern' matches the log line and immediately react on the 'affair'.

Example for the Login scanner (LG):
```text
[root@vmd123606 rules]# cat 100-root-login.rule 
RULE=root-login
Pattern=': Failed password for root'
#---------------
if [[ "$REPLY" =~ "$Pattern" ]]; then inject 3; return $?; fi
```

## Module WatchLG (Token lg)
The module WatchLG (LG) is the simplest module.
Fed by the system logger with log lines from 'sshd', it chiefly reacts to
': Failed password ...' log lines and reacts accordingly to these.

(excerpt)
```text
filter() {
...
RULE=root-login
Pattern=': Failed password for root'
#---------------
if [[ "$REPLY" =~ "$Pattern" ]]; then inject 3; return $?; fi

RULE="NonPriv-login-pwd"
Pattern=': Failed password for invalid user'
#---------------
if [[ "$REPLY" =~ "$Pattern" ]]; then inject; return $?; fi

RULE="NonPriv-login-none"
Pattern=': Failed none for invalid user'
#---------------
if [[ "$REPLY" =~ "$Pattern" ]]; then inject; return $?; fi
...
RULE=NO_MATCH
return 0     # Tell to post-processor
}
```

As you see, such rule sets are organized as a simple 'rope ladder' that can be traversed hell-fast, and the filter() function is left on a match with 'Pattern' and immediately returns control to the post-processor of the scanner module.


## Module WatchMX (Token mx)

## Module WatchMB (Token mb)

## Module WatchWB (Token wb)

## Pseudo Module GeoTrack (Token ge*)
Pseudo modules are much simpler but conduct special tasks in the background (asynchronously).
- They don't have rules but are configured by variables in the <module>.conf file. 'ZONES=...' in case of GeoTrack'
- They have an exclusive FiFo but are not fed by the system logger (rsyslog, syslog-ng)

Like every module, they have their individual trace files and an exclusive database as well.

<img width="800" height="566" alt="Watcher-GeoTrack-Struktur" src="https://github.com/user-attachments/assets/597a5680-a233-4c9f-8891-8027a48f0795" />

The GeoTrack module takes a single 'sample IP address' and retrieves a CIDR by calling WHOIS servers to **block entire networks registered for countries** specified in the 'ZONES=...' variable in the configuration file.

```text
sqlite> select route,ip,country,origin,provider from geotrack ;
┌────────────────┬───────────────┬─────────┬─────────┬──────────┐
│     route      │      ip       │ country │ origin  │ provider │
├────────────────┼───────────────┼─────────┼─────────┼──────────┤
│ 196.242.0.0/15 │ 196.242.141.2 │ ZA      │ WatchLG │ AFRINIC  │
└────────────────┴───────────────┴─────────┴─────────┴──────────┘
```



## Dynamic Rule System
Regular modules use rules to match a log line from the related service process (sshd, postfix, WEB server).
These rules live in a sub-directory '.../rules' below the module path.

