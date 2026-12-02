# exe.dev VM Checklist

## 1. Documented References
- General VM docs: `https://exe.dev/docs.md`
- HTTPS proxy behavior & port forwarding: `https://exe.dev/docs/proxy.md`

## 2. Systemd Service Template (`/etc/systemd/system/<app>.service`)
```ini
[Unit]
Description=<App Name>
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
# Default user on exe.dev VMs is typically `exedev`
User=<vm-user>
WorkingDirectory=/home/<vm-user>/<app>
Environment=PORT=8000
# Prefer fnox exec or an EnvironmentFile with chmod 0600
ExecStart=/home/<vm-user>/<app>/bin/<app>
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Enable & check:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now <app>
sudo systemctl status <app> --no-pager
journalctl -u <app> -n 50 --no-pager
```

## 3. Secrets & Auth Guardrails
- Keep `.env` / `EnvironmentFile` at `0600` (`chmod 600`), owned by the service user, outside git.
- Prefer `fnox` for encrypted env management across machines.
- Never print raw API keys, passwords, or session secrets in stdout or chat replies.

## 4. Dedicated Soak / Test Offload VM Checklist
- Clone clean branch on the dedicated VM; keep dev VM untouched.
- Run heavy endurance soaks (`30–60 min`) under `systemd-run` or `nohup` logging to `./tmp/soak.log`.
- Verify `free -h` / RSS ceiling and exit code upon completion.
- Copy summary artifacts back if needed and shut down/clean up soak processes when done.
