# CassFr on phones and tablets

A phone can't run the CassFr program, so the plugin on your phone talks to the program running on a computer. Both need to be on the same Wi-Fi.

## Setup (iPhone, iPad, or any phone)

**On the computer**

1. Download the **1.4.0 Mobile** files from [Releases](../../releases) and unzip the one for your computer (Windows, Mac or Linux).
2. Open `config.ini` in a text editor and change these two lines:
   ```
   host=0.0.0.0
   access_token=pick-a-long-password
   ```
3. Run CassFr and paste your cookie when it asks.
4. Find the computer's Wi-Fi address, something like `192.168.1.20`. On Windows, type `ipconfig` in Command Prompt. On Mac, it's in System Settings > Wi-Fi > Details.

**On the phone**

5. Install the plugin file (`CassFr1.4.0.rbxm`) in Rustudio.
6. Open the plugin's **Settings** tab. Type the computer's address into **Host** and your password into **Token**. Press Enter after each.
7. Reupload as normal.

If it can't connect, check that both devices are on the same Wi-Fi and that your computer's firewall allows CassFr.

## No computer? Android only

Run CassFr on the phone itself with Termux (get it from F-Droid):

```
pkg update && pkg install golang git
git clone https://github.com/lindathefossil/CassFr
cd CassFr
go build -o cassfr ./cmd/assetreuploader
./cassfr
```

Leave **Host** as `localhost` in the plugin and skip the config changes.

## Good to know

- Only use this on a network you trust, and never open the port to the internet.
- Your cookie stays on the computer. The phone only sends asset ids.
- CassFr won't start with `host=0.0.0.0` unless `access_token` is set.
- This is new and hasn't been tested on a phone yet. Please report what works.
