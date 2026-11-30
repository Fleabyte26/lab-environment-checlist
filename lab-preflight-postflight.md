# Lab Walkaround Card — Pre-Flight / Post-Flight

Clean the room when the lab finishes. Check the room before starting a new lab.

The golden question, asked before you build any payload:
*Which of my interfaces can THIS target actually route back to?*
Set LHOST and your listener bind to that exact address. Never `0.0.0.0` and hope.

---

## PRE-FLIGHT — Check the room (before you touch a VM)

### Interfaces
- [ ] `ip a` on Kali — confirm every interface you expect is up with the IP you expect
- [ ] No surprise DHCP drift on the NAT legs (10.0.2.x / 10.0.3.x can move)

### Today's target
- [ ] Name the target and the subnet it lives on
- [ ] Decide which Kali interface routes to it (see table below)
- [ ] Reachability in the boring direction first: `ping <target>` from Kali on the intended subnet
- [ ] If callback matters: confirm target can reach Kali on that same IP before sending any buffer

### Payload / handler
- [ ] LHOST = the Kali IP on the subnet the target can see (not a stale one from the last lab)
- [ ] Listener bound to that same specific IP, not all interfaces
- [ ] LPORT set, and matching on both payload and handler
- [ ] WAN labs only: confirm the D-Link 4444 → 192.168.0.105 forward is still in place
- [ ] Kill any stale sessions / handlers left running from last time

### Target state
- [ ] Target is on a known-clean snapshot (no leftover persistence from a prior lab)

---

## POST-FLIGHT — Clean the room (before you walk away)

### Tear down the attack side
- [ ] Exit meterpreter/shell sessions
- [ ] Kill handlers and background jobs (`jobs -K` in msfconsole)
- [ ] Stop any staging server (Apache, python http.server) you spun up

### Clean the target
- [ ] Revert the target VM to its baseline snapshot — this is the real cleanup
- [ ] If not reverting, manually pull what you planted: cron entries, `/etc/profile.d` triggers, `@reboot` jobs, registry persistence, timestomped files
- [ ] Reason it matters: last lab's backdoors poison next lab's enumeration — you'll "find" IOCs that are your own, or miss a real one in the noise

### Payload hygiene
- [ ] Delete payloads with a baked-in LHOST, OR rename them by subnet (e.g. `rev_5602.exe`, `rev_wan.exe`) so a stale one can never sneak into the next lab
- [ ] Note where you stopped and what actually worked

---

## Lab reference — targets and the right LHOST

Confirm these against `ip a`; the NAT legs can drift.

| Target | Host-only IP | Other legs | Use LHOST (host-only work) |
|---|---|---|---|
| Kali (you) | 192.168.56.102 | eth1 10.0.3.x, eth2 192.168.0.105 (bridged) | — |
| Metasploitable2 | 192.168.56.100 | — | 192.168.56.102 |
| OWASP BWA | 192.168.56.101 | — | 192.168.56.102 |
| Windows 10 | 192.168.56.104 | NAT 10.0.2.15 | 192.168.56.102 |
| Windows 7 (vulnserver) | 192.168.56.105 | NAT 10.0.3.15 | 192.168.56.102 |
| Server 2016 (victim.local) | 192.168.56.110 | — | 192.168.56.102 |

WAN / internet-facing labs only: LHOST = public IP, callback rides eth2 (192.168.0.105) through the D-Link 4444 forward. Host LAN is 192.168.0.150, router 192.168.0.1.

---

## "Shell didn't come home" — fast triage

Exploit fired, EIP was right, nothing caught. In order of likelihood:

1. LHOST wrong — target can't route to the address in the payload (stale from last lab)
2. Listener bound to the wrong interface, or not running before the buffer was sent
3. Host firewall on the target dropped the outbound connection
4. Exploit-side issue (bad char in the decoder, JMP ESP from a module that moved) — only after 1–3 are ruled out

Prove the path works in the boring direction first. If the target can reach Kali on the intended IP and the shell still won't land, the problem is the exploit. If it can't, no amount of mona will save you.
