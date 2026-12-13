## Free Geode Install Guide for iOS

1. Confirm you have an iOS device running iOS 16 or newer with a passcode set, connected to Wi-Fi, and with the full App Store version of Geometry Dash installed.
2. Confirm you have a computer and USB cable (Windows PC with iTunes installed, Mac, or Linux with `usbmuxd` installed) for the one-time SideStore and pairing file install.
3. Download `iloader` from the official SideStore / `iloader` GitHub releases on your computer.
4. Install the official **WireGuard** app (by WireGuard Development Team) from the App Store on your iPhone or iPad.
5. Prepare a free Apple ID (a secondary Apple ID is recommended, though your primary account works).
6. Connect your iPhone or iPad to your computer via USB and tap **Trust** on your device if prompted.
7. Open `iloader`, sign in with your Apple ID (case-sensitive), select your device, and click **Install SideStore (Stable)** until SideStore appears on your Home Screen.
8. Open **Settings > General > VPN & Device Management**, tap your Apple ID under **Developer App**, and tap **Trust**.
9. Go to **Settings > Privacy & Security**, scroll to the bottom, toggle **Developer Mode** on, and restart your device when prompted.
10. After rebooting, confirm **Turn On**, enter your passcode, and verify that **Developer Mode** shows **On** in Privacy & Security.
11. Stay connected to Wi-Fi, open **SideStore**, and go to the **Settings** tab.
12. Under User Customizations, enable **EMProxy (WireGuard) Server** and tap **Export WireGuard Config** to save the `.conf` file to your **Files** app.
13. Open **Connection Config** in SideStore Settings, turn on **Use Local VPN**, confirm **Device IP** is `10.7.0.1` and **Bind Host / IP** is `127.0.0.1`, and tap **Confirm** (verifying the `.conf` file is saved in Files and EMProxy is toggled on).
14. Open the **WireGuard** app, tap **+** (or **Add a Tunnel**), select **Create from file or archive**, and choose the exported SideStore `.conf` file.
15. Tap **Allow** when iOS asks to add VPN configurations, then toggle the SideStore tunnel **On** until WireGuard shows **Active** and the **VPN** icon appears in your status bar.
16. Switch back to **SideStore** while the WireGuard tunnel is active, sign in with the same Apple ID you used in `iloader`, open the **My Apps** tab, and tap the **7 DAYS** badge next to SideStore to refresh it until it reloads cleanly and resets its countdown to **7 DAYS**.
17. Keep Wi-Fi on and the WireGuard tunnel active, open the **Sources** tab in SideStore, tap **+** in the top corner, and add **Geode** from the recommended sources (or download the non-jailbroken `.ipa` from `geode-sdk/ios-launcher` on GitHub and import it via **My Apps > +**).
18. Go to **Browse > Games > Geode** and tap **Free** to install it, then verify that the **Geode** icon appears on your Home Screen.
19. Open **Geode**, tap **Verify Geometry Dash**, and let it finish downloading required resources.
20. *Option A (JIT-Less Mode):* In Geode, open **Settings**, enable **JIT-Less**, and tap **Import SideStore Certificate**.
21. *Option A (JIT-Less Mode):* Select your SideStore certificate file, then tap **Test JIT-Less Mode**.
22. *Option A (JIT-Less Mode):* Exit Geode settings and tap **Launch**, verifying that Geometry Dash opens with the Geode button on the main menu.
23. *Option B (Full JIT Mode via StikDebug):* In SideStore (with WireGuard active), go to **Sources > +**, add the **StikDebug** repository, then go to **Browse > Other > StikDebug** and tap **Free** (noting SideStore + Geode + StikDebug uses all 3 free Apple ID app slots).
24. *Option B (Full JIT Mode via StikDebug):* Connect your iPhone or iPad to your computer via USB, open `iloader`, go to **Manage Pairing File**, and click **Place** next to **StikDebug**.
25. *Option B (Full JIT Mode via StikDebug):* Make sure Wi-Fi and the WireGuard tunnel are on, open **StikDebug** once to initialize it (on iOS 26, enable **Silent Audio** and **Background Location** inside StikDebug settings), then open **Geode** and tap **Launch**.
26. *Weekly Refresh:* Connect to Wi-Fi every 5–6 days (since free Apple ID signatures expire after 7 days), open **WireGuard** and toggle the SideStore tunnel **On**, then open **SideStore > My Apps** and tap **Refresh All** so SideStore and Geode stay signed.

*Guide by [CJTG999](https://github.com/CJTG999)*