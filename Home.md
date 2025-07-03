# Welcome to the Watcher Rev. 1 wiki!
This is the production release of Watcher 1.4 (Watcher 1.4/Prod)

## What is Watcher?
Watcher is system-software for Linux servers and is in particular designed for so-called 'root servers' - but works on DMZ machines as well.
Watcher is a super-ordinated firewall manager to protect your services (login, mail transport [MTA], mailbox [IMAP/POP], and web server) from attacking IP addresses. IP addresses that conduct potential attacks on your server ('affairs' in Watcher nomenclature) are blocked by the firewall so that your services can do their jobs instead of fighting attackers by self-defence.

Watcher is not just a trivial script or monolytic program but a full-fledged '**modular program system**' comprising of:

* Modules
* Dynloaders
* locally maintained black- and whitelists

that are filling your firewall dynamically with data **in realtime**.
