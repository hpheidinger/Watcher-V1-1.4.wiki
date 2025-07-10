As already stated in the README, Watcher is not just a simple script.
Watcher is a **program system** and a **complex framework** built by several components.


![Watcher-Architecture-1 4](https://github.com/user-attachments/assets/4e7fd4a4-d3f0-402d-9cb0-94434c685438)

# Watcher components
The Watcher core components are:
- Modules
- Dynloders
- manually maintained 'blacklist' and 'whitelist' (in MASTER_PATH)

## Modules
Modules are the real workhorses in the Watcher framework.
Modules are service-related (login, MTA, POP/IMAP, WEB service) and are fed in real-time by the system logger (syslog-ng recommended)
Modules comprise the RIDS/RIPS (Real-time Intrusion Detection and Prevention) part of Watcher.
The system logger forwards everything going to log files for the system services to individual FiFos in /var/log/.pipes/<module>. Here, the module reads the replicated service log lines, which can be read in real-time. 

## Dyloaders
Dyloaders are individual programs that retrieve external data from information providers (e.g. SpamHaus, IPdeny) and integrate such information with the firewall.
Dynloaders are CRON-driven, relating to the schedule of external providers. But Dynloaders are run once during Watcher startup to retrieve the actual list status of the provided data.

## Manually maintained lists
The manually maintained lists:
- blacklist
- whitelist

are maintained by the Watcher administrator and allow individual entries.
These lists can be found in MASTER_PATH.
