# Eng. Mohamed Adel

IT Supervisor at Meraki and White Hills hotels in Sharm El-Sheikh, Egypt. I keep the systems a hotel runs on every day working: the property management system at the front desk, the network under it, the cameras, the guest room phones and TVs, and the backups.

**[Portfolio and CV: mohamedadel50.github.io](https://mohamedadel50.github.io/)**

## Start here

**[switch-health-check](https://github.com/MohamedAdel50/switch-health-check)**
The problem: finding the switch that is down, or the port taking errors, meant logging into every switch in turn. What I built: one Python command that polls every Cisco and Aruba switch over SNMPv3, lists what needs attention, and traces an IP address back to the switch port it is on. Standard library only, with a simulator so it runs with no hardware.

**[ip-device-checker](https://github.com/MohamedAdel50/ip-device-checker)**
The problem: a ping sweep reports half the hotel as dead, because cameras and phones often answer nothing while they are working perfectly. What I built: a PowerShell script that tests ping and a TCP port per device, sorts the results into online, port closed, ICMP blocked and offline, and writes a CSV. The exit codes make it usable from Task Scheduler.

**[hotel-it-toolkit](https://github.com/MohamedAdel50/hotel-it-toolkit)**
The problem: the daily, weekly and monthly checks a hotel's systems need lived in one supervisor's head and a few old notes. What I built: checklists for each round, device onboarding, and outage runbooks for the PMS, the network and the camera recorder, written for the first ten minutes of a fault.

**[checkmk-network-runbook](https://github.com/MohamedAdel50/checkmk-network-runbook)**
The problem: a monitor that alerts on everything gets ignored, and then hides the one fault that mattered. What I built: a six-part runbook for watching a hotel network with Checkmk, from hosts and SNMP to service discovery, notifications and cutting the noise.

## Other repositories

- [car-health-diagnostics](https://github.com/MohamedAdel50/car-health-diagnostics): OBD-II diagnostics in the browser, with a simulator that works without a car.
- [aman-sitter-poc](https://github.com/MohamedAdel50/aman-sitter-poc): a working prototype of a babysitting app, simulated data only.
- [phone-shop](https://github.com/MohamedAdel50/phone-shop): inventory and sales for a phone shop, installable on a phone, Arabic and English.
- [report-template](https://github.com/MohamedAdel50/report-template): the daily operations report template, with a filled example.

## Systems I work with

Opera Cloud (system administrator), Sun & Vision, System Solution, eSignature, SRP, Material Control, Cisco IOS and IOS-XE, Aruba ArubaOS-Switch and ArubaOS-CX, FortiGate, iVMS, IP telephony, IPTV, GoodSync. Python and PowerShell for the small tools.

## Contact

- Email: [mo.adel2091@gmail.com](mailto:mo.adel2091@gmail.com)
- Portfolio: [mohamedadel50.github.io](https://mohamedadel50.github.io/)
- Location: Sharm El-Sheikh, Egypt
