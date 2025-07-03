
![Base-logo-100px](https://github.com/user-attachments/assets/4638e7d2-8315-4456-9225-8a468061f8a8)

# Watcher Rev. 1 wiki!
This is the production release of Watcher 1.4 (Watcher 1.4/Prod)

## What is Watcher?
Watcher is a **system software for Linux servers** and is in particular designed for so-called 'root servers' - but it works on DMZ machines as well.
Watcher is a super-ordinated firewall manager to protect your services (login, mail transport [MTA], mailbox [IMAP/POP], and web server) from attacking IP addresses. IP addresses that conduct potential attacks on your server ('affairs' in Watcher nomenclature) are blocked by the firewall so that your services can do their jobs instead of fighting attackers by self-defence.

Watcher is not just a trivial script or monolithic program but a full-fledged '**modular program system**' comprising:

* Modules
* Dynloaders
* locally maintained black- and whitelists

that are filling your firewall dynamically with data **in realtime**.

With an efficiency of 85-95%, most attacks on your Linux server are history at the moment they occur.

***
`(Watcher-Report -e)`
`[ ... DETAILS ... ]`
`...`
`geo-br                                   108            5809`
`geo-cn                                  1137           66541`
`geo-eg                                    25            1248`
`geo-et                                     2              96`
`geo-in                                  1563           92336`
`geo-ir                                    10             516`
`geo-ru                                   802           42679`
`geo-za                                     8             374`
`spamhaus,drop                           5877          299500`
`–––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––`
          `Total DROPed connections:    25826         1554811`

`_____ Summary ________________________________________`
          `Total DROPed connections:    25826`
          `Total passed connections:     3545`
        `Total passthru connections:     5492`
         `Total records in firewall:    36712`
                        `Efficiency:    87.90% `
                          `.... min:    87.90% `
                          `.... max:    90.80% `

`_____ Legend _________________________________________`

	`passthru 	- Count of 'white bots'`
	`TD/TP 		~ Total dropped/passed `
	`Efficiency	= TD / (TD+TP)`
	
`[report_efficiency] took 1520 ms`
***