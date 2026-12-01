# Set up Jellyfin on Windows 11

Turn a Windows 11 PC into a media server and watch your own movies and TV shows from another device at home. The PC stores the files and runs Jellyfin Server. Your phone, TV, or browser acts as the player. Start with one video you can already play on the PC so you can test the whole setup before adding a large collection.

## 1. Prepare your media folders

1. Open File Explorer. On the drive where you keep your media, create a folder named **Media**. Inside it, create **Movies** and **Shows**.
2. For each movie, create a folder with its title and release year. For example, put **Big Buck Bunny (2008).mp4** inside **Movies → Big Buck Bunny (2008)**. Keep the file’s actual extension.
3. For a series, create a folder for the show and a folder for each season. For example, inside **Shows → Example Show (2024) → Season 01**, name the first episode **Example Show (2024) S01E01.mkv**. The season and episode numbers help Jellyfin match it to the right listing.

## 2. Install and open Jellyfin Server

1. On the Windows PC, download the stable Windows installer for **Jellyfin Server** that matches your PC. [Official server downloads](https://jellyfin.org/downloads/server/)
2. Run the installer and choose the basic installation if offered. Finish the installer, then open **Jellyfin Tray App** from Start if Jellyfin hasn’t started.
3. On that same PC, open [the local Jellyfin setup page](http://localhost:8096). The setup wizard should appear. Keep the server PC awake while you set up and watch videos.

## 3. Create the administrator account and libraries

1. Choose the wizard language. Give the server a recognizable name if prompted. Create an administrator username and a strong password. Save them for the first sign-in.
2. On the media libraries screen, select **+** to add a library. Choose **Movies** as the content type. Under **Folders**, select **+**, browse to the **Movies** folder you prepared, and confirm. Save the library.
3. Repeat for **Shows** if you have episodes, choosing **Shows** as the content type and selecting the **Shows** folder. Point each library at the folder containing all its titles.
4. Choose the language and region you want Jellyfin to use for descriptions and other title information.
5. For this home-network setup, turn off **Allow remote connections to this server** and leave automatic port mapping off if offered. Finish the wizard and sign in.

## 4. Check playback on the PC

1. Open **Movies** from the Jellyfin home screen. Allow the first scan to finish. If the movie hasn’t appeared, open the administrator **Dashboard → Libraries** and start a library scan.
2. Open your test movie and select **Play**. Check the picture and sound, then skip ahead and resume. Once this works, you know the server can read and play that file.

## 5. Watch from a second device

1. On the server PC, open **Settings → Network & internet**. Open the properties for the active Wi-Fi or Ethernet connection and find **IPv4 address**.
2. Connect your phone or TV to the same home network as the PC. Open a browser or a [Jellyfin client](https://jellyfin.org/downloads/clients/). If the app asks for a server, choose the manual address option.
3. Enter the server address. For example, if the PC’s IPv4 address is **192.168.1.20**, enter **http://192.168.1.20:8096**. Substitute your PC’s actual address. The localhost link in step 2 works only on the server PC.
4. Sign in and play the same movie. For other household members, open **Dashboard → Users** on the PC and add a user. Give them access to the libraries they need and leave administrator privileges off.

## If something goes wrong

| What you see | What to check |
| --- | --- |
| The setup page won’t open on the PC | Open the Jellyfin tray icon and check that the server is running. Try the local setup page again, including port 8096. |
| The library is empty | Open the library settings and verify the selected folder. In File Explorer, check that the Windows account running Jellyfin can open the file. Scan the library again. |
| A title has the wrong poster | Check the title, year, and episode numbering. Open the item’s menu, select **Identify**, and choose the correct match. |
| Playback works on the PC, but the phone cannot connect | Check the PC’s current IPv4 address and make sure the phone is on home Wi-Fi. Guest Wi-Fi can isolate devices. On a trusted home network, check that Windows Firewall allows Jellyfin on the **Private** network profile. |
| Playback stops when the PC is idle | Check the PC’s sleep settings. The server must stay awake while other devices stream. |

## Further reading

[Windows installation](https://jellyfin.org/docs/general/installation/windows/) · [Setup wizard](https://jellyfin.org/docs/general/post-install/setup-wizard/) · [Jellyfin networking](https://jellyfin.org/docs/general/post-install/networking/)

## Support the guide

If this guide helped you get your first movie playing, you can support my next tech walkthrough. [Buy me a coffee](https://buymeacoffee.com/DeshaunDoesTech)

## License

This independent guide by DeshaunDoesTech is licensed under [Creative Commons Attribution 4.0 International](LICENSE.md).
