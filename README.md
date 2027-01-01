<p align="center">
  <img src="src-tauri/icons/128x128@2x.png" width="128" alt="">
</p>
<h1 align="center">Patchbay</h1>
<p align="center">An SSH manager for macOS and Windows that shows which key opens which server.</p>

<p align="center">
  <a href="#getting-started">Download</a> · <a href="#how-to-use">How to use</a> · <a href="#features">Features</a> · <a href="#build-it-yourself">Build</a> · <a href="#contributing">Contributing</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hosts-dark.png">
  <img src="docs/hosts-light.png" alt="A list of servers in large type, each followed by a coloured cursor, with the details of one beside it">
</picture>

Every server is a name with a cursor after it. The colour of the cursor is the key that opens the server. A line means you are not connected, a block means you are. Click a name to see its address, key and last lines of its terminal, and click again to connect.

The name comes from the panel in a studio or telephone exchange where cables join one socket to another. This one joins your keys to your servers.

Everything stays on your computer. There is no account, sync or analytics.

## What it does

- **Keys:** see which key opens which server, and who else can get in
- **Terminals:** tabs and split panes, with reconnect and `tmux` support
- **Files:** drag between your computer and servers, over SFTP, SCP or FTP
- **Databases:** open one on a server with one click
- **Alerts:** get told when a long command finishes or a GPU is free
- **Private:** everything stays on your computer, with no account or analytics

## Getting started

### macOS

You need macOS 13 or newer.

1. **Check which Mac you have.** Apple menu → About This Mac. If it says "Chip" (Apple M1, M2…) you have Apple Silicon. If it says "Processor" (Intel Core…) you have Intel.
2. **Download the zip** from the [latest release](https://github.com/ips610/patchbay/releases/latest), under Assets:
   - `patchbay-apple-silicon.zip` for Apple Silicon
   - `patchbay-intel.zip` for Intel

   If you want to check the download first, get `SHA256SUMS` from the same place and run this in Terminal, in the folder with both files. It should say `OK`. (Safari unzips by itself and moves the zip to the Trash, so drag the zip back out first.)

   ```sh
   shasum -a 256 -c SHA256SUMS --ignore-missing
   ```
3. **Unzip it.** Safari does this by itself. Otherwise double-click the zip in Downloads. You get `Patchbay.app`.
4. **Move it to Applications.** Drag `Patchbay.app` onto Applications in the Finder sidebar.
5. **Open it the first time.** Double-click Patchbay in Applications. macOS says it can't check the app for malware, because the app isn't notarised by Apple. Click **Done** (not Move to Trash). Then open System Settings → Privacy & Security, scroll down to Security, and next to "Patchbay was blocked" click **Open Anyway**. Enter your password and click **Open Anyway** once more. You only do this once per download.
6. **Use it.** Patchbay lists the keys in `~/.ssh` and the servers in `~/.ssh/config`. Click a name, and click it again to connect. If you have neither, press **New host**. The first time you open Desktop, Documents or Downloads on the Files page, macOS asks whether Patchbay may read that folder.

**Updating:** Patchbay asks once whether it may look for new versions every day. If you say yes, **Update to …** appears at the top when there is one. You can also look yourself in Settings → Updates.

### Windows

You need Windows 10 or 11. There is no ready-made download yet, so [build the installer yourself](#build-it-yourself). It installs for your account only and needs no administrator rights. It is not signed, so on another computer Windows shows "Windows protected your PC" until you choose More info, then Run anyway.

**Updating:** Patchbay tells you when there is a new version and opens it on GitHub. Run the new installer over the old one.

## How to use

It works the same way on macOS and Windows.

1. **Add a server.** Press **New host**, enter the address and username, and choose **SSH key**, **SSH agent** or **Password** under **Sign in with**. You can also paste a whole `ssh user@host -p 2222` command into **Address**. Servers already in `~/.ssh/config` are listed from the start.
2. **Connect.** Press **Save and connect**. The first time, check the server's fingerprint and press **Trust and connect**. Later, click the server's name, and click it again to connect.
3. **Set up a key** (optional). On **Keys**, press **Generate a key**. Then use **Put on a server**, so you can sign in with the key.
4. **Copy files.** Open **Files**, choose your computer on one side and a server on the other, and drag files across. The originals stay where they are.
5. **Open a port.** On **Ports**, press **New port**. To reach a notebook on the server, choose the server, enter port `8888` and press **Save and open**.
6. **Run a command on several servers.** On **Commands**, press **Run on hosts**, type the command and pick the servers.
7. **See who can get in.** The **Access** page lists every key that opens a server.

To find or connect quickly, press `⌘K` on a Mac or `Ctrl+Shift+K` on Windows. More are under [Shortcuts](#shortcuts).

## Features

<details>
<summary><b>Hosts</b></summary>

- Name, address, username, port, tags, notes, workspaces and pinning.
- Start typing anywhere to find one, and filter by tag, sign-in method and status
- Several profiles for one server, such as direct, through a bastion, or as another user
- Jump hosts, proxy commands, startup commands, environment variables, agent forwarding, and X11 forwarding with [XQuartz](https://www.xquartz.org) on a Mac or an X server such as [VcXsrv](https://github.com/marchaesen/vcxsrv) on Windows
- Test a connection before saving it
- Telnet and serial ports too, for switches, boards and older machines, with the same tabs and saved passwords. Patchbay says so wherever nothing is encrypted
- Paste a whole `ssh user@host -p 2222 -J bastion` command, or a link such as `ftps://user@host`, and the form fills itself in
- See what each server has in one place: its IP address, key, saved password, sudo password and databases

</details>

<details>
<summary><b>Databases</b></summary>

- Open MySQL, MariaDB, PostgreSQL, MongoDB, Cassandra or Redis on a server with one click. Patchbay connects, starts the client that is installed there and signs in
- With a username and password, or as a user of the server such as `root` or `postgres` through `sudo`
- Inside a Docker or Podman container, or on another machine that only the server can reach
- Or open its port on your computer, for the database app you like

</details>

<details>
<summary><b>SSH keys</b></summary>

- Finds the keys in `~/.ssh` and shows type, fingerprint and every server each one opens
- Points out missing halves, mismatched pairs and files other accounts can read
- Generates Ed25519, RSA and ECDSA keys, and imports existing ones without overwriting anything
- Puts a key on a server and checks that it works before using it
- Warns about weak and old keys, and replaces one everywhere it is used
- Copies, exports and shares public keys. Private keys cannot be shown, copied or shared
- Uses a certificate that lies beside a key, and says when it has expired

</details>

<details>
<summary><b>Who can get in</b></summary>

- Lists every key that opens a server, says which ones are yours, and when each was last used if the server's log can be read
- Find a name to see every server that person can still get in to
- Takes an old key off one server or all of them, with Undo. It never removes the key you are signed in with

</details>

<details>
<summary><b>Sessions</b></summary>

- Several terminals at once in tabs and split panes, with find, resize and full colour
- Type in all panes at once
- Sign in with a key, a passphrase, the SSH agent, a password, or a one-time code
- Where `sudo` asks for your password, a button enters the saved one
- Reconnects by itself when the network drops, and keeps the scrollback
- Keeps programs running on the server between visits, with `tmux`
- Brings back your tabs next time, if you like
- A terminal on your own computer, if you allow it
- Or open any server in another terminal instead, once or always: iTerm, Terminal, Warp or kitty on a Mac, and Windows Terminal, PowerShell or Command Prompt on Windows

</details>

<details>
<summary><b>Files</b></summary>

- Two places side by side: this computer or any server. Drag files across to copy them
- Copy from one server to another. The files pass through your computer without being saved on it
- See the files of `root` or any other user, with that user's password through `su`, or your own through `sudo`
- When a name is taken, replace the file, keep both, or skip it
- Drop files in from the Finder or File Explorer, rename, delete, or edit one in your own editor
- Uses SFTP, and SCP on servers that have no SFTP
- FTP servers too, encrypted with TLS unless you choose otherwise, and through jump hosts if needed
- Or keep a server's files open beside its terminal

</details>

<details>
<summary><b>Ports and commands</b></summary>

- Open a port with one click: a notebook on the server in your browser, a page on your computer for the server, or a SOCKS proxy
- Save commands, and run one on several servers with the results side by side
- See processor, memory, disk and GPU use as it changes, and open a shell in a Docker or Podman container

</details>

<details>
<summary><b>Telling you when it's done</b></summary>

- When a command has run for a while and you are doing something else, a notification says that it is done. Click it to go there. Nothing has to be installed on the server
- Watch a server for a free GPU, a disk that is nearly full, or the end of a program you started earlier, even in `nohup` or `tmux`
- Copies and commands on several servers count too, and scripts can send a notification themselves: `printf '\e]9;Model saved\a'`

</details>

<details>
<summary><b>Protection</b></summary>

- Touch ID or Windows Hello before a saved password is used, if you like, and always before one is shown or copied
- Encrypted backups, which never contain private keys
- Trust a certificate authority once, and every server it vouches for is known

</details>

<details>
<summary><b>Looks</b></summary>

- Light and dark, following your computer or not
- One setting for the size of the whole interface, and another for the terminal

</details>

<details>
<summary><b>~/.ssh/config</b></summary>

- Imported on first launch, including aliases, `IdentityFile`, `ProxyJump`, `ProxyCommand`, forwarded ports and more
- Watched for new entries, and never written to

</details>

## Screenshots

### Windows

![The list of servers on Windows, each with a coloured cursor showing which key opens it](docs/windows-servers.png)

| Files | Terminals |
|---|---|
| ![Files of a Windows PC and of a server side by side, with files being dragged across](docs/windows-files.png) | ![Two terminals side by side](docs/windows-terminals.png) |

### macOS

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/copying-dark.png">
  <img src="docs/copying-light.png" alt="Files of this Mac on the left and of a server on the right. Four files are being dragged onto a folder of the server">
</picture>

| Terminal | Keys |
|---|---|
| ![A terminal session in the dark theme](docs/sessions-dark.png) | ![A key, and the servers it opens](docs/keys-light.png) |
| **Files beside a terminal** | **Server status** |
| ![A folder on the server next to a terminal](docs/files-light.png) | ![Processor, memory, GPUs and containers](docs/server-dark.png) |
| **One command on several servers** | **Ports** |
| ![The output of a command from two servers](docs/commands-light.png) | ![A port that leads to a notebook on the server](docs/ports-dark.png) |
| **Databases of a server** | **Who can get in** |
| ![A server with its key, saved password and three databases](docs/databases-light.png) | ![Every key that opens a server, and which ones are yours](docs/access-dark.png) |

## Build it yourself

You need [Rust](https://rustup.rs) and Node 22 or later. The first build takes several minutes.

### On a Mac

You also need the Xcode command line tools (`xcode-select --install`).

```sh
git clone https://github.com/ips610/patchbay.git
cd patchbay
npm install
scripts/release.sh
cp -R target/app.noindex/Patchbay.app /Applications/
```

To sign with your own certificate, pass its name: `scripts/release.sh "My Certificate"`. `scripts/package.sh` makes the two zips of a release.

### On Windows

You also need the [C++ build tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/), with "Desktop development with C++" ticked.

```powershell
git clone https://github.com/ips610/patchbay.git
cd patchbay
npm install
npm run release:windows
```

Then run the installer in `target\release\bundle\nsis`.

## Shortcuts

<details>
<summary>Show keyboard shortcuts</summary>

| Mac | Windows | Action |
|---|---|---|
| `⌘K` | `Ctrl+Shift+K` | Find or connect |
| `⌘N` / `⇧⌘N` | `Ctrl+Shift+N` / `Ctrl+Shift+G` | New host / new key |
| `⌘1` to `⌘9`, `⌃Tab` | `Ctrl+Alt+1` to `Ctrl+Alt+9`, `Ctrl+Tab` | Switch tab |
| `⌘D` / `⇧⌘D` | `Ctrl+Shift+D` / `Ctrl+Shift+E` | Split right / down |
| `⌘]` / `⌘[` | `Ctrl+Alt+→` / `Ctrl+Alt+←` | Next / previous pane |
| `⌥⌘I` | `Ctrl+Alt+Shift+I` | Type in all panes |
| `⇧⌘F` / `⇧⌘I` | `Ctrl+Shift+O` / `Ctrl+Shift+I` | Files beside the terminal / server status |
| `⌘→` / `⌘←` | `Ctrl+→` / `Ctrl+←` | Copy the chosen files to the other side |
| `Esc` while dragging | `Esc` while dragging | Put the files back |
| `⇧⌘T` | `Ctrl+Shift+L` | Terminal on this computer |
| `⌘W` | `Ctrl+Shift+W` | Close pane |
| `⌘R` | `Ctrl+Shift+R` | Reconnect. `Enter` in an ended session does the same |
| `⌘⏎` | `Ctrl+Shift+Enter` | Enter the saved password where `sudo` asks |
| `⌘F` | `Ctrl+Shift+F` | Find in the terminal or the list |
| `⌘C` / `⌘V` | `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / paste in the terminal |
| `⌘+` / `⌘-` / `⌘0` | `Ctrl++` / `Ctrl+-` / `Ctrl+0` | Bigger / smaller / usual text: the terminal's when one is in front, the interface's elsewhere |
| `↑` `↓`, `Enter` | `↑` `↓`, `Enter` | Choose a name in a list, then open it |

On Windows, Ctrl with a letter always goes to the shell. The one exception is `Ctrl+C`, which copies when text is selected.

</details>

## Security

- Private keys are read only to sign in. Nothing in the app can return their contents to the interface.
- Passwords and passphrases are saved only in the macOS Keychain or Windows Credential Manager, and only when you ask.
- Servers are checked against `~/.ssh/known_hosts`. If a server's key changes, the connection stops with a clear warning. The certificate of an FTP server is checked by the system, or shown to you before your password is sent.
- The app keeps no log.

Details are in [docs/security.md](docs/security.md). Please report security problems privately through GitHub's security advisories, not in a public issue.

## Development

Built with Rust ([russh](https://github.com/Eugeny/russh)), [Tauri](https://tauri.app), React and [xterm.js](https://xtermjs.org). See [how it is built](docs/architecture.md) and [the design](docs/design.md).

```sh
npm run app                       # run it with live reload

npm test                          # parsing, search, layout, formatting

e2e/sshd/up.sh                    # throwaway SSH server in Docker, local only
e2e/databases/up.sh cassandra     # another one with real databases on it, about 2 GB
e2e/engine.sh                     # every engine test, most of them against those servers
cargo build -p patchbay-bridge
npx playwright-core install webkit
npm run test:ui                   # the real interface against that server, headless
                                  # (BROWSER=chromium for the engine Windows uses)
npm run test:app                  # a session inside the real app window
docker compose -f e2e/sshd/compose.yml down
docker compose -f e2e/databases/compose.yml --profile cassandra down
```

The tests make their own throwaway keys in `e2e/.run`, which git ignores. They never touch `~/.ssh`.

### Where things are

| Folder | What's inside |
|---|---|
| `src/` | The interface: screens, buttons and terminals |
| `src-tauri/` | The desktop window around it |
| `crates/patchbay-core/` | The engine: SSH, keys, config and saved passwords |
| `crates/patchbay-bridge/` | Test only: lets a headless browser drive the engine |
| `e2e/` | Test servers and interface tests |
| `docs/` | How it is built, design and security |

## Not supported yet

Remote desktops (RDP, VNC). FTP works in passive mode only. Config entries that use an unsupported option are imported with a note saying what was left out. Files can be dropped in from the Finder or File Explorer but not dragged out to it. The share sheet and "Update now" are only on macOS. Linux has not been built as an app or tested.

## Contributing

Bug reports, ideas and pull requests are welcome.

1. For a large change, open an issue first so we can talk it through.
2. Fork the repository and make a branch.
3. Run `npm test` before you push.
4. Open a pull request against `main` and say what you changed and why.

Report security problems privately, as described under [Security](#security).

## Contributors

- [Ishpuneet Singh](https://github.com/ips610): Patchbay, for macOS
- [Harnoor Singh Khalsa](https://github.com/Harnoor001): the Windows version

## Licence

[MIT](LICENSE). Fonts, terminal colours and libraries by others are listed in [THIRD-PARTY.md](THIRD-PARTY.md).
