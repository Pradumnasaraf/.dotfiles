# .dotfiles

This repository contains my dotfiles for my macOS setup.

### Steps to setup a new mac

1. Install Apple's Command Line Tools, which are prerequisites for Git and Homebrew.

```bash
xcode-select --install
```

2. Clone repo into new hidden directory.

```bash
git clone https://github.com/Pradumnasaraf/.dotfiles.git ~/.dotfiles
```

3. Create symlinks in the Home directory to the real files in the repo.

```bash
ln -s ~/.dotfiles/.gitconfig ~/.gitconfig
ln -s ~/.dotfiles/.zprofile ~/.zprofile
```

4. Install Homebrew, followed by the software listed in the Brewfile.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

5. Add Homebrew's installed location to your `$PATH` in `~/.zprofile`:

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

6. Install all the software in the Brewfile located in the root of this repo.

```bash
brew bundle --file ~/.dotfiles/Brewfile
```

7. Install Oh My Zsh.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

8. Create symlinks for the zshrc file.

```bash
ln -sf ~/.dotfiles/.zshrc ~/.zshrc
```

Oh My Zsh creates its own `.zshrc`, so `-f` is needed to replace it. The Google API key in this repo is only a placeholder. Put the real one in `~/.zshrc` and never commit it.

9. Install zsh-autosuggestions extension.

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

10. Other nuances and quirks to be aware of:

- **Enable App Management permissions** so Homebrew can delete and reinstall apps.  
  - Go to **Settings > Privacy & Security > App Management** and add or enable your terminal.  

- **Disable the Keyboard Shortcut for Spotlight** to free up `⌘ + Space` for **Raycast**.  
  - Go to **System Preferences > Keyboard > Shortcuts > Spotlight** and uncheck:  
    - `Show Spotlight Search`  
    - `Show Finder Search Window`  

- **Import the Raycast config** (Raycast 2):  
  - Run the **Import Settings & Data** command in Raycast and select the newest `.rayconfig` file from the `Raycast` folder in iCloud Drive. It is not kept in this repo because it can include clipboard history and notes. You need the passphrase it was exported with.  
  - To make a new export, set a passphrase in **Raycast Settings > Advanced > Export**, then run the **Export Settings & Data** command.  

- **Import the mouse profile** (MX Master 4 Actions Ring):  
  - In **Logi Options+**, import `MX-Master-4-Profile_ring.lp5` from this directory.  

- **Restore the Lunar config** (display brightness and hotkeys):  
  - The saved settings are from the **Lunar 7 beta** (7.0.0b45), but Homebrew installs the stable version. Install the [beta](https://files.lunar.fyi/releases/Lunar-7.0.0b45.dmg) over it first, otherwise the hidden menu items may not carry over.  
  - Launch Lunar once, quit it, then run `./scripts/lunar-restore.sh`.  
  - Grant Lunar the **Accessibility** permission first, otherwise the hotkeys will not register.  

- **Install apps from the App Store (not available on Homebrew):**  
  - [Launchy](https://apps.apple.com/in/app/launchy-app-launcher-switcher/id6739782043) - A Flywheel app launcher.
  - [AnySwitch](https://apps.apple.com/in/app/anyswitch-powerful-switches/id6444313776)  - Helps lock keyboard, turn off display, and more.
  - [Amphetamine](https://apps.apple.com/in/app/amphetamine/id937984704?mt=12) - Keeps the Mac awake without changing energy settings.
  - [PDFgear](https://apps.apple.com/in/app/pdfgear-pdf-editor-reader/id6469021132?mt=12) - PDF Editor

- **Install apps from the web:**  
  - [One Menu](https://www.withmarko.com/one-menu) - Turn off keyboard for cleaning
  - [OBSBOT Center](https://www.obsbot.com/download) - Controls the OBSBOT webcam.

- **Extras (That I don't use, but you might find useful):**
  - [Blip](https://blip.net) - A file sharing app, similar to Airdrop. But supports all platforms.
  - [Pure Paste](https://apps.apple.com/in/app/pure-paste/id1611378436) - Paste text without formatting.
  - [Gifski](https://apps.apple.com/in/app/gifski/id1351639930) - Convert videos to HD GIFs.
  - [Usage](https://apps.apple.com/in/app/usage-device-monitor/id1561788435) - Monitor your Mac's CPU, memory, and disk usage.

- **Set Mouse Scrolling to Natural:**
  - **System Preferences > Mouse > Scroll Direction: Natural**  

- **Enable Path Bar and Status Bar in Finder:**  
  - **View > Show Path Bar**  
  - **View > Show Status Bar**  

- **Adjust Control Center settings:**  
  - **Settings > Control Center**  
    - **Control Center Modules:** Set **Display, Sound, and Focus** to _Always Show in Menu Bar_.  
    - **Other Modules:**  
      - Enable `Show Percentage` for **Battery**.  
      - Enable `Show in Control Center` for **Keyboard Brightness**.  
    - **Menu Bar Only:**  
      - Hide **Spotlight** (`Don't Show in Menu Bar`).  
      - Show **Weather** (`Show in Menu Bar`).  

- **Disable startup apps:**  
  - Go to **System Preferences > General > Login Items and Extensions**.  
  - Uncheck apps like **Warp, Canva, Docker**, etc.  

- **Set Trackpad settings:**  
  - **Tap to Click:** **System Preferences > Trackpad > Point & Click > Tap to Click**.  
  - **Secondary Click:** **Click in bottom right corner**.  

- **Link the monitor fix skill** so Claude Code can use it from any folder:  
  - `mkdir -p ~/.claude/skills && ln -s ~/.dotfiles/.claude/skills/fix-monitor ~/.claude/skills/fix-monitor`  

- **Install Grammarly Extension** for [Dia.](https://chromewebstore.google.com/detail/kbfnbcaeplbcioakkpcpgfkobkghlhen?utm_source=item-share-cb)

- **Set Hot Corners:**  
  - **System Preferences > Mission Control > Hot Corners**.  
    - **Top Right:** **Notification Center**.

- **iCloud Desktop and Documents sync:**  
  - **System Preferences > Apple ID > iCloud > Drive**
    - Enable **Desktop & Documents Folders**.

### Steps to Update or Create the Brewfile

```bash
brew bundle dump --file ~/.dotfiles/Brewfile --force
```

Homebrew 7 dropped the `--describe` flag, so do not pass it any more. Descriptions are written by default now, which is where the comment above each entry comes from. Without `--force` the command refuses to run when the Brewfile already exists, so keep that flag to regenerate the file in place.

The dump also picks up VS Code and Cursor extensions, `go install` binaries, and global `npm` and `uv` tools, so those lines at the bottom of the Brewfile are generated too. Nothing needs to be added by hand.

### Saving Lunar display settings

Lunar keeps its config in a binary plist at `~/Library/Preferences/fyi.lunar.Lunar.plist`. To export it into this repo as readable XML, run:

```bash
./scripts/lunar-backup.sh
```

The script strips the local API key, the coordinates used for solar mode, the cached sunrise and sunset times those coordinates produce, and the per-install activation keys before writing `lunar/fyi.lunar.Lunar.plist.xml`, so nothing private ends up in this public repo. Run it again after changing any Lunar setting you want to keep.

To apply the saved settings back onto a machine:

```bash
./scripts/lunar-restore.sh
```

It backs up the current plist next to the original, quits Lunar so it cannot overwrite the file on exit, keeps this machine's own API key and coordinates, then relaunches Lunar.

One thing to know: the saved config binds all four **BlackOut** actions to the `6` key, so `Ctrl + Cmd + 6` blanks the display and can look exactly like the external monitor dying. If the monitor is really not detected, the steps are in the Claude Code skill at `.claude/skills/fix-monitor/SKILL.md`.

### Setting up a GPG Key for signing commits

Follow the steps mentioned in the link below to setup a GPG key for signing commits.
https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key

After setting up to sign commits, run the following commands to configure git to sign all commits by default.

```bash
git config --global user.signingkey <GPG Key ID>
git config --global commit.gpgsign true
```

### Security

If you discover any security related issues, please check the [security policy](SECURITY.md) for more information.
