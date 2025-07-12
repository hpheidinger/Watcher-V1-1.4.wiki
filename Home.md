
![Base-logo-100px](https://github.com/user-attachments/assets/4638e7d2-8315-4456-9225-8a468061f8a8)

# Watcher Rev. 1 wiki!
This is the production release of Watcher 1.4 (Watcher 1.4/Prod)

This Wiki is _not_ meant to replace the official PDF documentation. It is just a gist to get you a concise overview of Watcher. See the README on how to get the detailed PDF docs from the official resources.

## What is Watcher?
Watcher is a **system software for Linux servers** and is in particular designed for so-called 'root servers' - but it works on DMZ machines as well.
Watcher is a super-ordinated firewall manager to protect your services (login, mail transport [MTA], mailbox servers [IMAP/POP], and web server) from attacking IP addresses. IP addresses that conduct potential attacks on your server ('affairs' in Watcher nomenclature) are blocked by the firewall so that your services can do their jobs instead of fighting attackers by self-defence over and over.

Watcher is not just a trivial script or monolithic program, but a full-fledged '**modular program system**' comprising:

* Modules
* Dynloaders
* locally maintained black- and whitelists

that are filling your firewall dynamically with data **in real-time**.

With an efficiency of 85-95%, most attacks on your Linux server are history at the moment they occur.
