# Postmortem: Cockpit Web Console Exposed to the Internet 🚨🔓

| | |
|---|---|
| **Found** | 2026-10-01, ~01:55 UTC, during a routine listener sweep 🔎 |
| **Fixed** | 2026-10-01, 02:02 UTC (7 minutes later) 🛠️ |
| **Exposure window** | Most likely since Cockpit was installed on **2025-04-18** (~17.5 months) ⏳ |
| **Impact** | Sustained password brute force. **No successful login found** in any retained log ✅ |
| **Severity** | High (full admin console reachable from the internet), no confirmed compromise |

## 📋 Summary

The host behind the T-Pot honeypot also runs **Cockpit**, a web-based server admin console that can do anything `root` can. Cockpit listens on **every network interface** by default. On this host that default was never changed, and the cloud firewall let its port (`9090`) through. So the console was reachable from anywhere on the internet for most of the server's life.

It was found while checking which *real* (non-honeypot) services listen publicly. One source IP had been guessing the `root` password roughly every 100 seconds. Cockpit was rebound to `127.0.0.1` within minutes, and the logs that still exist show **no successful Cockpit login**.

This is the gap the [Secure Remote Access Strategy](./Secure_Remote_Access_Strategy.md) is meant to prevent ("all internal management tools via a single SSH tunnel"). Every other admin UI was correctly localhost-only. Cockpit was the one that slipped through.

## 🕒 Timeline (UTC)

| When | What |
|---|---|
| 2023-12 | Cloud network and its security list created on OCI. |
| 2024-09 | Host (OCI Ampere A1, Ubuntu 22.04) created. |
| **2025-04-18** | Cockpit installed with its default config: `cockpit.socket` → `ListenStream=9090` (all interfaces). Never overridden afterwards. |
| 2026-07-18 | Earliest retained login history (`wtmp`). |
| 2026-08-30 | Earliest retained `auth.log`. |
| 2026-08-31 20:14 | First failed Cockpit login in the retained logs. |
| 2026-09-28 → 10-01 | One source IP guesses `root` about every 100 s. |
| **2026-10-01 ~01:55** | Listener sweep shows `cockpit-tls` on `*:9090`. A TCP connect from outside succeeds. 🚨 |
| **2026-10-01 02:02** | Cockpit rebound to `127.0.0.1:9090`. External connect now fails; the SSH-tunnel path still works. ✅ |

## 🔍 Root Cause: Four Things Lined Up

1. **Default-open install.** Cockpit's systemd socket listens on all interfaces unless you override it. No override existed.
2. **The host firewall accepts everything, on purpose.** A honeypot has to look open, so the host's `INPUT` chain accepts all TCP. That makes the **cloud firewall the only gate** for the real services sharing the box.
3. **The cloud firewall let 9090 in.** The [hardening baseline](./OCI_Ubuntu_Hardening_Baseline.md) describes the OCI rules as allowing only SSH, web and specific honeypot ports. The live rule set also had a broad **`TCP 8000–9100` "web range" rule** opened for honeypot HTTP services, and that range contains Cockpit's default port. Only one honeypot actually listens in that range. The same list also held **four admin-interface rules open to `0.0.0.0/0`** (web UI, container manager, remote desktop, and a legacy console port). Those services were only safe because they bind to loopback.
4. **The tunnel hid the problem.** Cockpit was always used through an SSH `LocalForward` to `localhost:9090`. That path works the same whether or not 9090 is also public, so daily use never revealed the exposure.

## 💥 Impact Assessment

* **Attack volume:** 23,322 failed Cockpit password logins between 2026-08-31 and 2026-10-01. Suricata logged ~13,700 flows and ~8,100 alerts against port 9090 in the final 7 days.
* **Compromise check:**
  * **0** Cockpit sessions opened in `auth.log` (retained from 2026-08-30).
  * **0** web-console logins in `wtmp` (retained from 2026-07-18).
  * The targeted account (`root`) has a **locked password**, so it can never log in with one.
  * SSH remains key-only, with 0 failed logins on the real SSH port in the same week.
* **Unknown:** 2025-04-18 to 2026-07-17. Those logs have aged out, so a login in that period can be neither shown nor ruled out. Nothing found so far points to one.

## 🛠️ The Fix

A systemd drop-in clears Cockpit's default listener and binds it to loopback only:

```ini
# /etc/systemd/system/cockpit.socket.d/listen.conf
[Socket]
ListenStream=
ListenStream=127.0.0.1:9090
```

```bash
sudo systemctl daemon-reload
sudo systemctl stop cockpit.service cockpit.socket && sudo systemctl start cockpit.socket
```

**Verified:**
* 🌍 From the internet: TCP connect to 9090 fails.
* 🖥️ On the host: `https://127.0.0.1:9090/` returns `200`, so the existing SSH tunnel keeps working unchanged.

## 🔎 Same-Day Exposure Sweep

The same check covered every real service listening on a non-loopback address:

| Service | Listening on | Reachable from internet? | Status |
|---|---|---|---|
| SSH (`[ADMIN_SSH_PORT]`) | all interfaces | Yes (intended) | ✅ Key-only |
| Nginx web (80/443) | all interfaces | Yes (intended) | ✅ |
| **Cockpit (9090)** | all interfaces → **loopback** | Yes → **No** | ✅ Fixed |
| PCP metrics daemons, `rpcbind` | all interfaces | No (blocked at the cloud firewall) | ⚠️ Bind to loopback (defense in depth) |
| Portainer, Grafana, Coroot, T-Pot UI, RDP | loopback only | No | ✅ Already correct |

## ✅ Follow-Up Actions

* [x] Bind Cockpit to `127.0.0.1` (2026-10-01).
* [x] Cloud firewall cleaned up (2026-10-01): removed the `8000–9100` range (its one honeypot port already had its own rule), the four admin-interface rules and a duplicate rule. Every remaining rule is a honeypot port or the SSH admin port, and each removed port was verified as blocked from outside.
* [ ] Bind the PCP daemons to loopback and disable `rpcbind`.
* [ ] Rotate the admin password that Cockpit authenticates against, as a precaution.
* [ ] Add an **exposure check** to the ops repo: list non-loopback listeners (excluding honeypot containers), probe each from outside, and run it after every change.
* [ ] Evaluate Tailscale for admin access, with the honeypot host tagged and blocked from reaching other tailnet devices.
* [ ] Keep auth logs longer (about 13 months) so "since when?" questions can be answered.

## 📚 Lessons Learned

* **On a honeypot, the cloud firewall is the only wall for real services.** Since the host firewall has to accept everything, every admin service must also bind to loopback on its own. Don't rely on one layer.
* **Test exposure from outside, not through your own tunnel.** A tunnel to `localhost` proves nothing about what the internet can reach.
* **Defaults deserve an inventory.** Anything installed "just to try it" (Cockpit, metrics daemons, RPC services) keeps its default listener until someone checks.
* **Documentation drifts.** The baseline doc said the cloud rules were restrictive. Only a live check showed they weren't.

*(Note: Sanitized placeholders like `[ADMIN_SSH_PORT]` are used. Server addresses, hostnames and attacker IPs are omitted.)*
