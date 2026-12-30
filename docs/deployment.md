# Deployment guide

The bot runs as the systemd service `cimb-agent` on a small Linux server (Debian 13, Python 3.13), in `/opt/cimb-rate-sgd-myr`.

[`deploy.yml`](../.github/workflows/deploy.yml) runs on every push to `main`, except when only documentation changed. It runs the tests, updates the code and packages on the server, restarts the bot, and fails if the bot doesn't stay up for 20 seconds. It never touches `.env` or `data/`.

## First-time setup

### On the server

```bash
sudo useradd --system --home-dir /opt/cimb-rate-sgd-myr --shell /usr/sbin/nologin cimbagent
sudo git clone https://github.com/<you>/cimb-rate-sgd-myr.git /opt/cimb-rate-sgd-myr
sudo chown -R "$USER" /opt/cimb-rate-sgd-myr
cd /opt/cimb-rate-sgd-myr
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env             # then put your bot token in .env
chmod 600 .env                   # systemd reads it as root
mkdir data
sudo chown cimbagent data        # the bot writes its database here
sudo cp cimb-agent.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now cimb-agent
```

The user that GitHub signs in as needs to own the folder and to run `sudo` without a password.

### A key for GitHub

Make a key used only for deploying. Don't reuse your own.

```bash
ssh-keygen -t ed25519 -f deploy_key -N "" -C github-deploy
ssh-copy-id -i deploy_key.pub <user>@<server>
```

In the repository, go to **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
| --- | --- |
| `VM_HOST` | The server's address |
| `VM_USER` | The user you copied the key to |
| `VM_SSH_KEY` | Everything in the `deploy_key` file |
| `VM_FINGERPRINT` | The server's fingerprint, from the command below |

```bash
# On the server. Prints SHA256:...
ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub | cut -d ' ' -f 2
```

Then delete both `deploy_key` files from your computer.

## When something goes wrong

Run these on the server:

```bash
sudo systemctl status cimb-agent        # is it running?
sudo journalctl -u cimb-agent -n 50     # the latest log lines
sudo systemctl restart cimb-agent
```

- **"The bot did not stay up"**: the log lines above say why. A wrong token in `.env` is a common cause.
- **The deploy can't sign in**: check the four secrets, and that the server's address hasn't changed. A rebuilt server has a new fingerprint.
- **You need to deploy by hand**: run the commands under `script:` in `deploy.yml` on the server.

## Never commit

- `.env`, `data/`, bot tokens or SSH keys
- The server's address
- Screenshots that show Discord names, IDs or other chats
