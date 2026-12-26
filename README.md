# ChargeLimit

**ChargeLimit charges your MacBook's battery only as far as you want, for example to 50%.** That is easier on the battery if
your MacBook is plugged in almost all the time.

Your Mac can do this without the app too, but only from 80% up. With ChargeLimit you can go as low as 30%.

Website: [chargelimit.com](https://chargelimit.com) · [Deutsche Fassung](README.de.md)

<p align="center"><img src="docs/screenshot-en.png" width="300" alt="The ChargeLimit window: the limit of 40% at the top, green and blue number buttons below"></p>

## What is it good for?

A battery that is always full ages faster. That is exactly what happens when a MacBook is plugged in all day, or connected to a
monitor that supplies it with power. ChargeLimit stops charging earlier. Your MacBook then runs on power from the wall,
and the battery rests. Before a trip, set it to 100%, ideally the evening before, and afterwards back to your limit.

## What the app does

- **You choose the limit:** 30 to 65% in steps of five (the green buttons). The blue buttons from 80 to 100% are the levels
  your Mac already offers on its own.
- **Set it once:** the limit stays in place, even if you quit the app or restart your Mac.
- **Never below 30%:** you cannot set the limit any lower.
- **English and German:** change the language with the flags at the top of the window.
- **Free.** The app sends nothing over the internet.

## Will it run on my Mac?

ChargeLimit is for MacBooks. An iMac, Mac mini or Mac Studio has no battery.

Click the Apple logo in the top left corner of your screen, then **About This Mac**.

- Next to **Chip** it must say "Apple M" and a number, for example "Apple M2". If it says "Processor" and "Intel", ChargeLimit
  does not run on this Mac.
- Next to **macOS** the number must be 27 or higher. If it is lower, an update may help: System Settings → General →
  Software Update.

You also need the password you use to log in to your Mac. If someone else set up your Mac, such as your company, you may need a
different password. In that case, ask them first.

## Install

1. **Download and open.** Click
   [**Download ChargeLimit**](https://github.com/chargelimit/chargelimit/releases/latest/download/ChargeLimit.dmg). If Safari
   asks whether you want to allow downloads, click **Allow**. Then open the **Downloads** folder in the Finder (the blue face
   at the bottom of your screen) and double-click **ChargeLimit.dmg**.
2. **Drag it to "Applications".** A small window opens. In it, drag ChargeLimit onto the **Applications** folder with the
   mouse. That is where the apps on your Mac are kept. You can then close the small window.
3. **Open it for the first time.** The first time, your Mac blocks the app. It says that Apple could not verify that it is free
   of malware (harmful software). This does not mean that anything was found: we have not sent the app to Apple to be
   checked, because that costs money and ChargeLimit is a free spare-time project. The complete program code is public here,
   so anyone can read what the app does.
   So click the blue face at the bottom of your screen, then **Applications** in the list on the left, and double-click
   ChargeLimit. In the message, click **Done**, not the blue button *Move to Trash* (or *Move to Bin*).
4. **Choose "Open Anyway".** Click the Apple logo in the top left corner, then **System Settings**, then **Privacy & Security**
   on the left. Scroll all the way down. Click **Open Anyway** next to ChargeLimit. Another warning with the same meaning
   appears: click **Open Anyway** there too, again not the blue button. If your Mac asks for a password, it is the one you use
   to log in to your Mac.

ChargeLimit is now running. No window opens, and no icon appears at the bottom of your screen. You find the app at the very top
of your screen, on the right in the row with the clock: a small battery.

## Set the limit

1. **Plug in the power adapter.** You can only change the limit while your MacBook is getting power.
2. **Click the small battery** at the top, in the row with the clock. If you see two, one of them belongs to your Mac. The
   correct one opens a window with green and blue buttons. If it says "Battery" at the top, it was the other one.
3. **Click a number.** If your MacBook is plugged in almost all the time, 50 or 60 is a good choice. Then click the wide button
   below, for example **Set limit to 50%**.
4. **Enter your password.** Your Mac now asks whether to "allow administrator access for a script". It warns that the script can
   access and change your data, and that Apple could not verify it is free of malware. That sounds worse than it is: this text
   comes from your Mac, not from ChargeLimit, and appears because Apple has not checked the app. All ChargeLimit does here is set
   the charge limit. The app never sees your password; you give it only to your Mac. It is the password you use to log in to your
   Mac. Then click **Allow Access**.

**You are done when your number appears in large type at the top of the window,** for example "50%". This is usually quick, but
sometimes takes a few minutes. Until then, the old number stays at the top, with "50% requested" below it. Click **Done** to close the window.

If your battery is currently above your limit, it drains slowly even though the power adapter is plugged in. The window then
says, for example, "Discharging to 50%". That is normal and can take a few hours.

**To charge fully again:** click **100**, then **Set limit to 100%**. You don't need a password for this.

## Good to know

- **After a restart** your limit still applies, but the small ChargeLimit battery is missing at the top. If you want it to
  always be there, click **Open at login** at the bottom of the window. A green check mark means it is on.
- **In System Settings, the charge limit under "Battery" shows "0%"** if you have chosen a green value. Your battery is not empty:
  Apple's display only works for limits of 80% or more.
- **Now and then your Mac charges to 100% anyway.** It does this by itself to keep the battery reading accurate. After that,
  your limit applies again.
- **"Optimized battery charging"** in System Settings can stay on. In two nights of testing, the limit held with it.
- **After a macOS update,** ChargeLimit may stop working. Apple has not officially approved the way the app sets the limit.
- **Tested** on a MacBook Pro with M5 Max and macOS 27.2.1. We have not tried other MacBooks yet.

## If something goes wrong

- **There is no "Open Anyway" button:** double-click ChargeLimit once more, as in step 3 of the installation. Then look in System
  Settings again.
- **I can't find the small battery:** open the "Applications" folder in the Finder and double-click ChargeLimit.
- **The numbers are pale and can't be clicked:** plug in the power adapter and wait a few seconds.
- **The window says "Couldn't set the limit", or "requested" does not go away:** click the number again and set the limit once more.
- **"This computer has no battery.":** ChargeLimit only works on a MacBook.
- **"ChargeLimit is damaged":** move ChargeLimit and "ChargeLimit.dmg" to the Trash, then download the app again.

## Remove

1. Plug in the power adapter, set the limit to **100%** and wait until it says "100%" in large type at the top. Otherwise your
   last limit stays in place even without the app.
2. If there is a green check mark next to **Open at login** at the bottom of the window, click it. It turns into a red cross.
3. Click **⏻ Quit app** at the very bottom, then **Quit** when asked.
4. Drag ChargeLimit from the "Applications" folder to the Trash.

## For experts

- **What happens with the password:** ChargeLimit uses `osascript` to run one command with administrator rights. It writes the limit
  into Apple's charge limit setting and notifies the system service, nothing else. See
  [`Setzen.swift`](Sources/ChargeLimitKit/Setzen.swift). For 100%, a call without a password is enough.
- **No background service:** after you quit, nothing keeps running. There is no network code. macOS alone controls the charging.
- **Undocumented Apple interface:** Apple can change it at any time.
- **Not notarized:** the app is ad-hoc signed, not notarized by Apple and not in the App Store.
- **Thanks to [batt](https://github.com/charlie0129/batt):** its research on macOS 27 showed which Apple interfaces control the
  charge limit. ChargeLimit is a separate, much smaller implementation.

### Build from source

You need the Xcode Command Line Tools (`xcode-select --install`).

```
swift test
bash bauen.sh
```

The app and the DMG end up in `build/`.

## Feedback

Found a bug, or tried it on another MacBook? Please open an [issue](https://github.com/chargelimit/chargelimit/issues) and
mention your Mac model and macOS version. You need a free GitHub account for this. ChargeLimit is a spare-time project, so we
can't promise response times.

## License

[MIT](LICENSE): free to use, change and share. Provided as is, without warranty.
