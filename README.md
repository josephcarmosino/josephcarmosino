# Hi, I'm Joseph Carmosino 👋

I'm a fourth-year Computing and Information Technologies student at [Rochester Institute of Technology](https://www.rit.edu/) with a focus on systems administration and infrastructure automation.

At RIT's ITS Service Desk and during two internships at Sierra Nevada Corporation, I've worked on endpoint lifecycle management, user access, and PowerShell automation. At home, I run a homelab and build tools that let me check on my network from my iPhone, Apple Watch, or Discord.

[Website](https://josephcarmosino.com) · [LinkedIn](https://www.linkedin.com/in/josephcarmosino/) · [Documentation](https://docs.josephcarmosino.com) · [Email](mailto:jc@josephcarmosino.com)

## Featured projects

### Speedtest Tracker App for iPhone and Apple Watch

I wanted to check my internet connection without opening a web dashboard, so I built a native, unofficial companion app for self-hosted [Speedtest Tracker](https://github.com/alexjustesen/speedtest-tracker) instances.

- Start a test from your iPhone or from your Apple Watch through your paired iPhone.
- Scroll through up to 100 tests and compare two results to see how speed, ping, jitter, and packet loss changed.
- Filter results by health, review statistics for a custom date range, and export results as CSV.
- Search for servers by name, location, host, or ID and save a favorite.
- Check your latest result from a Home Screen widget or your watch.

[App Store](https://apps.apple.com/us/app/speedtest-tracker-app/id6755368150) · [Documentation](https://docs.josephcarmosino.com/speedtesttrackerapp) · [Support](https://josephcarmosino.com/speedtesttrackerapp)

### Speedtest Tracker Bot for Discord

I built a self-hosted Discord bot that connects to the Speedtest Tracker REST API. Use `/latest` to check the last test, `/stats` to see trends, or `/result` to look up a specific test. You can also browse servers with `/servers` and start a test with `/run`.

[GitHub](https://github.com/josephcarmosino/SpeedtestTrackerBot) · [Documentation](https://docs.josephcarmosino.com/speedtesttrackerbot)

### My homelab

My homelab doubles as my home network. It's where I practice Linux administration, manage access to self-hosted services, and test changes across development and production environments.

| Area | How I use it |
| --- | --- |
| Networking | OPNsense handles routing and firewall rules. I use Unbound for internal DNS and NextDNS for external lookups. |
| Remote access | Tailscale lets me reach internal services away from home, and Wake-on-LAN lets me power on machines remotely. |
| Identity and web access | I use Authentik for single sign-on and NPMplus as a reverse proxy for internal services. |
| Virtualization and containers | I run virtual machines on Proxmox VE, host services like Jellyfin, and manage Docker containers with Arcane. |
| Monitoring and maintenance | Uptime Kuma checks service availability, Gotify delivers notifications, and PatchMon helps me manage system updates. |

## Technologies I work with

- **Endpoint management and support** · Microsoft Intune, Microsoft Configuration Manager (SCCM), Group Policy, ServiceNow
- **Identity and access** · Active Directory, Quest Active Roles, Bitwarden Enterprise, Authentik
- **Systems and automation** · PowerShell, Linux, VMware, Proxmox VE, Docker, Portainer, Raspberry Pi
- **Networking** · OPNsense, WireGuard, Tailscale, DNS, DHCP
