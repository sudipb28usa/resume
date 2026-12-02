# Bitbucket Sandbox Remote Java Debugging

Dec 2, 2026 · @Sudip Biswas

## Overview

This runbook attaches IntelliJ to the Bitbucket JVM on the sandbox, so you can set breakpoints in plugin code (for example `bitbucket_project_config_lock` or Project Users). It turns on the Java debug agent (JDWP) on localhost only and reaches it through an SSH tunnel from your CloudPC.

| Item | Value |
| --- | --- |
| Sandbox host | `awsaldnval000d.jnj.com` (node `bitbucketsandbox-node1`) |
| Bitbucket URL | `http://awsaldnval000d.jnj.com:8080` |
| Install folder | `/app/bitbucket_installation/atlassian-bitbucket-10.2.9` |
| Bitbucket home / log | `/app/bitbucket-home` / `/app/bitbucket-home/log/atlassian-bitbucket.log` |
| Service | `bitbucket.service` (runs as user `bitbucket`) |
| Java | `/app/agile_tools/java/jdk-21.0.9+10` |
| Start chain | `bitbucket.service` → `bin/start-bitbucket.sh` → `bin/_start-webapp.sh` (line 13 sets `JVM_SUPPORT_RECOMMENDED_ARGS`) |
| Debug port | `127.0.0.1:5005` on the sandbox, never exposed to the network |

&#91;embedded content: debug path · CloudPC to sandbox JVM\]

IntelliJ connects through an SSH tunnel to the JVM's debug port on localhost; until sshd allows forwarding, jdb on the sandbox is the working path.

As of this writing, SSH port forwarding is **disabled** on the sandbox (`administratively prohibited`). Step 4 covers enabling it with approval; until then, use the `jdb` alternative on the server.

## Prerequisites and approvals

Get approval before you start: this restarts a shared Bitbucket and runs root commands on an audited server.

- [ ] SSH login to the sandbox with your primary account (not the `admin_` account). If you see `Corrupted MAC on input`, add `-m hmac-sha2-512` to `ssh`.
- [ ] Root through `sudo su -` (check with `sudo -l`: the line `(ALL) /bin/su -` must be listed).
- [ ] Manager approval, in writing (email or ticket), for the restart and the SSH forwarding change.
- [ ] Sandbox users told about a few minutes of downtime.
- [ ] IntelliJ with the plugin project open, and the jar installed on the sandbox built from that same code.

Policy notes from the root banner (`/etc/sudo_lecture`):

- Root sessions are recorded and can be reviewed.
- Changes to operating system files (anything under `/etc`) are reviewed and can cost root access. Step 4 changes an OS file, so it needs approval and should be coordinated with the Linux team.
- The server is managed by Chef/Cinc, which may overwrite manual changes.
- Leave the root shell (`exit`) as soon as each root step is done.
- Never bind the debug port to `0.0.0.0` or `*`: JDWP has no authentication, so anyone who can reach it can run code inside Bitbucket.

## Steps 1–2: enable the debug agent

The agent goes on line 13 of `_start-webapp.sh`, an application file under `/app`. A systemd `Environment=` override does not work here, because line 13 overwrites the variable.

**Step 1: become root and back up the script**

```bash
sudo su -
cd /app/bitbucket_installation/atlassian-bitbucket-10.2.9/bin
cp -p _start-webapp.sh _start-webapp.sh.bak-debug
ls -l _start-webapp.sh*
sed -n '13p' _start-webapp.sh
```

Line 13 should read:

```bash
JVM_SUPPORT_RECOMMENDED_ARGS="-Dcluster.node.name=bitbucketsandbox-node1 -Dlog4j2.formatMsgNoLookups=true"
```

If it differs, stop and adapt step 2 to the actual values. Leave any older backups (such as `_start-webapp.sh_bak`) alone.

**Step 2: add the agent to line 13** (paste as one line)

```bash
sed -i '13s|^JVM_SUPPORT_RECOMMENDED_ARGS=.*$|JVM_SUPPORT_RECOMMENDED_ARGS="-Dcluster.node.name=bitbucketsandbox-node1 -Dlog4j2.formatMsgNoLookups=true -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005"|' _start-webapp.sh
```

Verify:

```bash
sed -n '13p' _start-webapp.sh
diff _start-webapp.sh.bak-debug _start-webapp.sh
ls -l _start-webapp.sh
```

- Line 13 ends with `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005"`.
- `diff` shows only line 13 (`13c13`).
- The owner is still `bitbucket bitbucket` with `-rwxr-xr-x`. If it shows `root`, run `chown bitbucket:bitbucket _start-webapp.sh`.

`suspend=n` lets Bitbucket start without waiting for a debugger. `127.0.0.1` keeps the port off the network.

## Step 3: restart Bitbucket and check the port

Still as root:

```bash
systemctl restart bitbucket.service
systemctl status bitbucket.service --no-pager
ps -ef | grep [j]dwp | grep -o "agentlib:jdwp[^ ]*"
ss -ltnp | grep 5005
```

Expected:

- Status `active (running)`, and `The Bitbucket webapp has been started` in the journal lines. The restart can take a few minutes (stop timeout is 300 s).
- `agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005`
- `LISTEN ... 127.0.0.1:5005 ... users:(("java",pid=<main Bitbucket pid>,...))`

The Mesh sidecar (the `-Xmx768m` java process) also inherits the agent and opens a random local port. Confirm it is local only with `ss -ltnp | grep <sidecar pid>`: every line must show `127.0.0.1` or `::ffff:127.0.0.1`.

The `ulimit ... open files` warnings in the journal were there before this change and are unrelated.

Open `http://awsaldnval000d.jnj.com:8080` to confirm Bitbucket is up, then `exit` the root shell.

If the service does not come back, restore the backup at once and restart:

```bash
cp -p _start-webapp.sh.bak-debug _start-webapp.sh
systemctl restart bitbucket.service
journalctl -u bitbucket.service -n 50 --no-pager
```

## Step 4: allow SSH port forwarding (approval required)

The sandbox's sshd refuses tunnels (`channel 2: open failed: administratively prohibited`). This step allows **one user**, **local forwards only**, **only to 127.0.0.1:5005**. It changes an OS file, so do it only with written approval, preferably through or with the Linux team.

**4a. Check whether Chef owns the SSH config** (as root):

```bash
head -5 /etc/ssh/sshd_config
grep -n "^Include" /etc/ssh/sshd_config
ls -l /etc/ssh/sshd_config.d/
```

If the file says it is generated or managed by Chef/Cinc, stop: ask the Linux team to add the rule through Chef. Otherwise continue only if an `Include /etc/ssh/sshd_config.d/*.conf` line exists.

**4b. Add a drop-in file** (replace `sbiswa69` with the user who debugs, and fill in the approver):

```bash
cat > /etc/ssh/sshd_config.d/99-sbiswa69-debug-forward.conf <<'EOF'
# Temporary: Bitbucket plugin remote debugging (AELA-3195). Approved by <manager>, <date>. Remove after use.
Match User sbiswa69
    AllowTcpForwarding local
    PermitOpen 127.0.0.1:5005
EOF
chmod 600 /etc/ssh/sshd_config.d/99-sbiswa69-debug-forward.conf
```

**4c. Validate before applying.** Keep your current SSH session open in case you need to undo.

```bash
sshd -t && echo "config OK"
sshd -T -C user=sbiswa69,host=localhost,addr=127.0.0.1 | grep -iE "allowtcpforwarding|permitopen"
```

Expected: `config OK`, `allowtcpforwarding local`, `permitopen 127.0.0.1:5005`. If it still says `allowtcpforwarding no`, an earlier rule wins: stop and involve the Linux team.

**4d. Apply** with a reload (existing sessions stay connected), then leave root:

```bash
systemctl reload sshd
exit
```

## Steps 5–6: tunnel and attach IntelliJ

**Step 5: open the SSH tunnel** from a new PowerShell window on your CloudPC, and leave it open:

```powershell
ssh -m hmac-sha2-512 -N -L 5005:127.0.0.1:5005 sbiswa69@awsaldnval000d.jnj.com
```

After the password, the window stays on a blank line (`-N` = no shell). That is expected. If port 5005 is busy on your PC, use `-L 5006:127.0.0.1:5005` and connect IntelliJ to 5006.

Check from a second window:

```powershell
Test-NetConnection localhost -Port 5005
```

`TcpTestSucceeded : True` only proves your local end is listening. If IntelliJ then fails with `Connection reset`, look at the tunnel window for an `open failed` message (see Troubleshooting).

**Step 6: attach IntelliJ**

1. Open the plugin project (for example `bitbucket_project_config_lock`).
2. Run → Edit Configurations → **+** → **Remote JVM Debug**.
3. Name `Sandbox Bitbucket debug`, mode `Attach to remote JVM`, host `localhost`, port `5005`, module classpath = the plugin module.
4. Select the configuration and click **Debug** (the bug icon), not Run.
5. The Debug window shows `Connected to the target VM, address: 'localhost:5005', transport: 'socket'`.
6. Set breakpoints, then trigger the code in the sandbox UI (for example, flip **Add Shared AS-Groups** on a Project Users page).

Tips:

- Breakpoints show as unverified or land on wrong lines when the installed jar was built from different code. Rebuild and reinstall first.
- A hit breakpoint pauses that Bitbucket request for everyone using the sandbox. Keep stops short, or use conditional breakpoints (right-click → Condition, e.g. `event.getProject().getKey().equals("ITX-ALT")`).
- Listeners that run on an executor thread (such as `SSHModificationRequestedEventListener.handleEvent`) do not block the request; put the breakpoint in the synchronous listener to see a cancel decision.

## Alternative without forwarding: jdb on the server

While forwarding is still blocked, debug directly on the sandbox with `jdb`, the command-line debugger in the JDK. It attaches to `127.0.0.1:5005` locally, so no tunnel and no root are needed (steps 1–3 must be done).

```bash
/app/agile_tools/java/jdk-21.0.9+10/bin/jdb -attach 127.0.0.1:5005
```

At the `>` prompt, set breakpoints by class and method, then trigger the code in the UI:

```
stop in com.jnj.vpcx.stash.SSHConfigurationLock.ProjectPermissionRequestedEventListener.onProjectPermissionRequestedEvent
stop in com.jnj.vpcx.stash.SSHConfigurationLock.SSHModificationRequestedEventListener.handleEvent
```

| Command | What it does |
| --- | --- |
| `print event.getAffectedGroup()` | Evaluate an expression |
| `locals` | Show local variables |
| `where` | Show the stack |
| `next` / `step` | Step over / step into |
| `cont` | Continue running |
| `clear` | List breakpoints (`clear <class>.<method>` removes one) |
| `exit` | Detach and leave jdb |

The same rule applies as in IntelliJ: a hit breakpoint pauses that request on the shared sandbox, so continue quickly.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Corrupted MAC on input` when connecting with SSH | Default MAC algorithm fails on the network path | Add `-m hmac-sha2-512`, or `MACs hmac-sha2-512` in `~/.ssh/config` |
| IntelliJ: `Unable to open debugger port ... Connection reset` | The tunnel window shows `channel 2: open failed: administratively prohibited` | sshd forwarding is disabled: do step 4 with approval, or use jdb |
| Tunnel window: `open failed: connect failed: Connection refused` | Nothing listens on 127.0.0.1:5005 on the server | Check `ss -ltn \| grep 5005`; redo step 3 |
| `bind: Address already in use` when starting the tunnel | Port 5005 is busy on your PC | Use `-L 5006:127.0.0.1:5005` and port 5006 in IntelliJ |
| No `-agentlib:jdwp` in `ps` after the restart | Line 13 unchanged, or edited in the wrong file | Recheck step 2 with `sed -n '13p'` |
| Breakpoints unverified or on wrong lines | Installed jar built from different code | Rebuild, reinstall, reattach |
| Breakpoint never hit | Code path not triggered, or plugin installed on another instance | Check the install URL printed by your install tool; trigger the action on that instance |
| `sudo systemctl edit` / `sudo vi` refused | Only `sudo su -` is allowed for your user | Use `sudo su -`, then run the commands as root |

## Cleanup when you are done

Never leave the debug agent or the forwarding rule in place after a session.

```bash
sudo su -
# 1. Remove the SSH forwarding rule (only if step 4 was done)
rm /etc/ssh/sshd_config.d/99-sbiswa69-debug-forward.conf
sshd -t && systemctl reload sshd
# 2. Restore the original start script and restart Bitbucket
cd /app/bitbucket_installation/atlassian-bitbucket-10.2.9/bin
cp -p _start-webapp.sh.bak-debug _start-webapp.sh
sed -n '13p' _start-webapp.sh
systemctl restart bitbucket.service
exit
```

- [ ] Line 13 no longer contains `-agentlib:jdwp`.
- [ ] `ss -ltn | grep 5005` returns nothing after the restart.
- [ ] Bitbucket loads at `http://awsaldnval000d.jnj.com:8080`.
- [ ] Tunnel window on the CloudPC closed (Ctrl+C).
- [ ] Sandbox users told that Bitbucket is back.
