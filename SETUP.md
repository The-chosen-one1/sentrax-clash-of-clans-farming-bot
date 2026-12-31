# Setup guide

About 20 minutes on Windows, most of it waiting for installers. The same guide with more detail is on https://sentrax.cc/tutorial.

Bots break the terms of service of Clash of Clans, and an account can be banned. Use one you can afford to lose.

## Windows

### 1. Check your PC

You need Windows 10 (version 2004) or 11, 8 GB RAM, 4 CPU cores, 10 GB free on an SSD and virtualization switched on.

Press `Ctrl + Shift + Esc`, open **Performance**, then **CPU**. At the bottom right it should say **Virtualization: Enabled**.

### 2. Turn on virtualization (only if it says Disabled)

1. Open the BIOS. On Windows 11: **Settings > System > Recovery > Restart now**, then **Troubleshoot > Advanced options > UEFI Firmware Settings > Restart**.
2. Find the setting, usually under **Advanced > CPU Configuration**. On Intel it is called **Intel Virtualization Technology** or **VT-x**, on AMD **SVM Mode** or **AMD-V**.
3. Set it to **Enabled**, press `F10` and confirm. Change nothing else.
4. If Google Play Games still complains: press `Win + R`, type `optionalfeatures`, tick **Windows Hypervisor Platform** and restart. Other emulators can stop working while it is on.

### 3. Install the game

1. Get Google Play Games for PC from https://play.google.com/googleplaygames and sign in with Google.
2. Search for Clash of Clans, install it and press Play.
3. Load your village in the game: **Settings > Supercell ID > Log in**.
4. Set the game to English: **Settings > Language > English**. Sentrax reads the English texts.

It is the same village as on your phone. It can only be open on one device at a time.

### 4. Sign in: two free days or a plan

Sign in on https://sentrax.cc with Google, Discord or an e-mail address. A new account gets two free days, once per player and PC: with Google or Discord at once, with an e-mail address when you connect Sentrax in step 6. They begin when you first press Play, within 30 days. Or pick a plan.

### 5. Install Sentrax

1. In the dashboard, open **Account** and download the bot for Windows.
2. Open `SentraxSetup.exe`. It needs no administrator rights.
3. Windows may show "Windows protected your PC". That is normal for new programs: **More info > Run anyway**. Do this only for the file from your own dashboard, never for a copy from somewhere else.

If your antivirus blocks the file, do not switch the antivirus off. Write to support instead.

### 6. Connect the app

Click **Connect with sentrax.cc**. Your browser opens with a short code. Check that it is the same as in the app, then confirm it. Only confirm codes you started yourself.

### 7. Set your army and press Play

1. Train an army in the game as always. Sentrax uses what is in your troop bar.
2. In the app, set the minimum loot under **Attacks** and what should be upgraded under **Upgrades**. You can also leave everything as it is.
3. Press **Play**. Stop with the red button or the `Pause` key.

The screen may turn off, but the PC must not go to sleep.

## Android (beta)

You need Android 7.0 or newer, 64-bit ARM and a screen of 16:10 or longer. 4:3 tablets and unfolded foldables are not supported.

1. Install Clash of Clans from the Play Store, log in to your village and set the game to English.
2. Sign in on https://sentrax.cc with Google or Discord. A new account has its two free days at once. (With only an e-mail address the free days come on a Windows PC, not on the phone.) Open the dashboard on the phone and tap **Download for Android**. Allow your browser to install apps when Android asks.
3. Follow the start screen of the app: allow restricted settings, switch on Accessibility for Sentrax, then allow battery use and notifications.
4. Tap **Start**, then **Connect with sentrax.cc**, and confirm the code.
5. Choose what to farm and press **Play**. Keep the phone charging and do not lock it by hand.

Sentrax uses Accessibility to see the game and to tap for you. Install the app only from your own dashboard.

## Updates and uninstalling

On Windows the app shows every update by itself, one click installs it. To uninstall: **Windows Settings > Apps > Installed apps > Sentrax > Uninstall**, then remove the PC under **Devices** in your dashboard.

## It does not work?

See [Known problems](KNOWN_PROBLEMS.md).
