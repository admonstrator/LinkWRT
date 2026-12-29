# Decisions of this fork

One line per decision: what holds and, where it is not obvious, one sentence of reasoning. No dates and no
history; an outdated line is changed or deleted, the past is in Git. Code only points here: "see" and the number.
Upstream numbers its own decisions in [DECISIONS.md](DECISIONS.md): M for Multi-Link, C for Cloudflare Tunnel,
U for LinkUI. They hold here too and are not repeated. Rules for every task are in [CLAUDE.md](../CLAUDE.md).

<!-- zaehler: E38 -->

## fork
- **E1** This project knowledge is about the fork and stays in the fork. It is never part of a pull request to upstream. Only `main` and branches named `fork/…` carry it.
- **E2** Work for upstream follows the flow for outside contributors: a branch from the newest upstream main, pushed to the fork, then a pull request. Why: the owner of the fork can only read upstream, so labels, boards and releases there belong to its maintainers.
- **E3** The fork builds no firmware. Firmware builds, VM tests and the security watch run only in the upstream repository; the UI, router and network tests also run in a fork. A pull request says which of them did not run.

## product
- **E4** The interface is for everyday administration by people without network knowledge: clear words, sensible defaults, and an explanation where a wrong choice hurts. Not every switch gets an explanation. Why: too many are noise.
- **E5** Full LuCI is opt-in, off by default, and can turn itself off after a time. Only its own page links to it.
- **E6** No account and no cloud. The router itself asks GitHub for new releases; an address from the Firewall Log goes to an outside lookup only when the person asks for it.
- **E7** A page or package for hardware that a router does not have is left out of the image of that router.
- **E8** The pages are at the new address, and the old address forwards to the same page. Why: bookmarks and browsers with an old start page must keep working.
- **E9** The default theme is Link. A theme that a person chose is kept in an upgrade, and the Milk themes stay selectable.

## safety
- **E10** A change that can cut the person off (network, Wi-Fi, firewall, HTTPS) goes back by itself unless the page confirms it in time. This also holds after a power cut.
- **E11** What a person set up by hand is kept. A page changes only the entries it owns and never quietly rewrites or removes the others.
- **E12** The last SSH key cannot be removed while password sign-in is off.
- **E13** Tokens and passwords of outside services (tunnel, notifications, Dynamic DNS) are not sent back to the browser; a page says only that one is set. VPN keys never go on a command line, and only the profile editor gets them back. Secret files are readable by root only.
- **E14** The Terminal opens no port of its own. It runs inside the signed-in session and ends with it.

## upgrade
- **E15** Keep settings works from the last Milk release of the same router and from every LinkWRT release. From GL.iNet firmware, official OpenWrt or MilkFlint4 1.x it stays off.
- **E16** An image that the router downloads is installed only when its checksum is right, and every image is tested for this router first. For an uploaded file the page shows the checksum to compare. Forcing an image is a separate, explicit choice.
- **E17** An upgrade never writes the bootloader.
- **E18** A router is offered only a release that has an image for it, and never a beta.
- **E19** History and settings that people expect to keep are on the keep list, and a check guards the important ones. A new store of this kind is added there in the same change.
- **E20** A service that is off by default is turned on again after an upgrade from the saved settings. Why: an upgrade does not keep which services start.

## network
- **E21** A USB modem or phone is only a backup line. Its setup never writes the settings of the main internet connection, and removing it leaves Multi-WAN on.
- **E22** Smart Queue is off by default. While it is on, hardware offload must not carry traffic past it. The same holds for speed limits of single devices.
- **E23** Performance recipes of another router or another firmware are not copied. Tuning uses the standard settings of OpenWrt. Why: offload and steering behave differently on each chip.
- **E24** Fan control stays in the kernel. The interface changes only the temperatures of the fan steps within the limits of the router, never the critical one.
- **E25** The workarounds for the 10G internet port of the Flint 4 stay until upstream OpenWrt has a real fix and it passed on a router. They ease the fault but do not cure it: a hard hang can need a power cycle.

## wifi
- **E26** The three radios of the Flint 4 share one device. Code finds the radio by its band and never assumes one device per band. Why: otherwise a setting of one band replaces that of the others.
- **E27** Guest Wi-Fi, mesh, VLANs and Multi-Link each own their networks. No page takes over a network of another page.

## dns and vpn
- **E28** AdGuard Home is part of the image and never updates itself. New versions come with the firmware.
- **E29** A failed read or save of the VPN profiles changes nothing. A damaged file is kept beside the new one, and the VPN can still be turned off.

## storage
- **E30** Background services save their history to flash at most every five minutes. Why: flash wears out with each write.
- **E31** USB sharing offers only USB disks, never the storage of the router itself.

## build and upstream
- **E32** mt76, hostapd, mac80211, wifi-scripts, netifd, uci and firewall4 move only together, from one OpenWrt commit, on a branch of their own and after a test on a router. Why: partial upgrades broke earlier builds.
- **E33** A newer upstream version is a notice, not a reason to take it. A security advisory is either fixed or recorded as reviewed with its reason.
- **E34** Kernel modules come only from the build of the image. Modules of the public OpenWrt snapshots are never installed. Why: they do not match this kernel.
- **E35** Every feed is pinned to a commit.

## ui and tests
- **E36** The built pages are committed with their source. A change to the interface includes the rebuilt pages, and after a merge they are built again instead of merged by hand.
- **E37** Every page has a test on the virtual router or a line that says why it has none. When a page saves something new, its test changes in the same pull request.
- **E38** Components hold no color or size of their own; both come from the theme. A theme that ships passes the contrast checks in each scheme it has.
