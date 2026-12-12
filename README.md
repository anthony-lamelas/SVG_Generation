# Remote Access Setup (<remote-user>)

> `<remote-user>` and `<gpu-host-tailscale-ip>` are placeholders. Ask Anthony for the real values privately; do not commit them.


## Friend setup (The user is called <remote-user>)

### A. Install and sign in to Tailscale
- Install from: https://tailscale.com/download
- Sign in to the same tailnet/account.
- Confirm it works:
```bash
tailscale status
```

- Then give anthony your tailscale email so he can invite you.

### B. Create an SSH key (if they do not already have one)
macOS/Linux:
```bash
ssh-keygen -t ed25519 -C "friend-device"
cat ~/.ssh/id_ed25519.pub
```

Windows PowerShell:
```powershell
ssh-keygen -t ed25519 -C "friend-device"
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

Friend sends you the single-line public key output (`.pub` key).

## Add friend's public key on host (FOR ANTHONY NOT BOLAJI)

Paste the received public key into `authorized_keys` for `<remote-user>`:

```bash
sudo mkdir -p /home/<remote-user>/.ssh
sudo nano /home/<remote-user>/.ssh/authorized_keys
```

Then set permissions:
```bash
sudo chown -R <remote-user>:<remote-user> /home/<remote-user>/.ssh
sudo chmod 700 /home/<remote-user>/.ssh
sudo chmod 600 /home/<remote-user>/.ssh/authorized_keys
```

## Friend connects

From friend device:
```bash
ssh <remote-user>@<gpu-host-tailscale-ip>
```


## VSCode Connect
- Make sure you have the **Remote - SSH** extension installed in VS Code.

### Update your SSH config

Use this host block:

```sshconfig
Host anthony-gpu
	HostName <gpu-host-tailscale-ip>
	User <remote-user>
	IdentityFile ~/.ssh/id_ed25519
```

Save it in your SSH config file:

- Linux/macOS: `~/.ssh/config`
- Windows: `C:\Users\<your-user>\.ssh\config`

If the file does not exist, create it. 
Ask chat if your are confused.

### Test from terminal first

```bash
ssh anthony-gpu
```

If it asks to trust the host key, type `yes`.

### 3) Connect from VS Code

1. Open Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`).
2. Run: `Remote-SSH: Connect to Host...`
3. Pick: `anthony-gpu`
4. Open the folder you want on the remote machine.