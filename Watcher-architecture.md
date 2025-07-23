As already stated in the README, Watcher is not just a simple script.
Watcher is a **program system** and a **complex framework** built by several components.


<img width="680" height="680" alt="Watcher-Architecture-1 4" src="https://github.com/user-attachments/assets/b7506c65-cb94-414a-82d3-f4fba7c56cde" />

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

## Dynloaders
Dynloaders are individual programs that retrieve external data from information providers (e.g., SpamHaus, IPdeny) and integrate such information with the firewall.
Dynloaders are essentially CRON-driven, relating to the schedule of external providers. But Dynloaders are also run once during Watcher startup to retrieve the actual lists of the provided data.

## Manually maintained lists
The manually maintained lists:
- blacklist
- whitelist

are maintained by the Watcher administrator and allow individual entries.
These lists can be found in MASTER_PATH.
Entries in these lists can be:
- simple IP addresses
- CIDRs

In case of CIDRs, entire network ranges can be blocked or whitelisted.

```text
#
# Permanent manual blackouts
#
224.0.0.0/8             # First of all: block all multicast requests permanently by CIDR

# ----[ Nets CIDR ]-----
5.44.104.0/22           # Dogado GmbH, rats nest of spammers
89.22.96.0/19           # Dogado GmbH, rats nest of spammers 
47.128.0.0/16           # Bytespider bots; block entire CIDR 47.128/16
...
# ----[ Hosts (simple IPs) ]---------
94.102.56.215           # POP3/IMAP breaker
45.227.254.240          # tries to log in brute-force to every login possibility

```

## Modules/system-logger relation 

<img width="1024" height="724" alt="Watcher-Syslog-Relation-small" src="https://github.com/user-attachments/assets/5e4984e6-ccfb-4015-9820-5f94e3d2bf1a" />
