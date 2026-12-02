---
name: exe-dev-deploy
description: >-
  Deploy, configure, secure, and verify a web app, daemon, or long-running
  test workload on a dedicated exe.dev (*.exe.xyz) VM with systemd, HTTPS
  proxy, fnox secrets, auth allowlists, and a ready-to-use login card. Use
  when deploying to an exe.dev VM or offloading heavy runs to a fresh VM.
---

# exe.dev VM Deploy & Offload

Provision, deploy, verify, and hand off live apps or long-running test workloads on fresh `*.exe.xyz` VMs with zero guesswork on logins or ops.

## Workflow

1. **Pre-Flight & Documented Proxy Rules**
   - Confirm the target `*.exe.xyz` host and verify SSH reachability (`ssh <host> true`). If the VM hasn't been created yet, give the user one concrete step to create/assign it and wait.
   - Use **documented exe.dev features only** (`https://exe.dev/docs.md` and `https://exe.dev/docs/proxy.md`). Never probe undocumented internal endpoints.
   - Follow [vm-checklist.md](./references/vm-checklist.md) for systemd unit setup, bind port, and reverse-proxy configuration.
2. **Secrets & Auth Wiring**
   - Store and inject secrets via `fnox` or `request_secret`—never hardcode or echo tokens/passwords in chat or git.
   - When deploying a private or personal/work app with email allowlists, confirm the exact allowlist emails (e.g., owner/family/team) before locking access.
3. **Build, Run & Verify Live**
   - Sync or clone the repo on the remote VM, build release artifacts (or set up a soak harness), and enable a `systemd` service (`Restart=always`).
   - Verify after deployment:
     - `systemctl is-active <service>` reports `active`.
     - Local health endpoint responds cleanly (`curl -fsS http://127.0.0.1:<port>/...`).
     - Public HTTPS proxy responds cleanly (`curl -fsSI https://<vm>.exe.xyz`).
   - Confirm mobile responsiveness (iPhone viewport) when deploying a web UI.
4. **Mandatory Live Access Card**
   Always conclude an app deployment with a **Live Access Card** (so the user never has to ask *"how do I log in?"*):
   - **Live URL:** `https://<vm>.exe.xyz`
   - **First-Time Sign-In / Setup:** Exact login URL, auth method/allowlist, or token bootstrap steps (referencing `fnox` key names, never raw secrets).
   - **Service Commands:** Copy-paste status, logs, and restart one-liners.
   - **Optional Team Demo Walkthrough:** Offer or generate a short team walkthrough (`stakeholder-report`) if this VM is for a live team demo.

## Output Contract

- Verified live health & `systemd` status output.
- Complete **Live Access Card** (or soak run PID/log/cleanup summary for test VMs).
