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

## Module WatchLG (Token lg)

## Module WatchMX (Token mx)

## Module WatchMB (Token mb)

## Module WatchWB (Token wb)

## Pseudo Module GeoTrack (Token ge*)

<img width="800" height="566" alt="Watcher-GeoTrack-Struktur" src="https://github.com/user-attachments/assets/597a5680-a233-4c9f-8891-8027a48f0795" />
