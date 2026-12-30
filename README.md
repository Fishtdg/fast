# Disc Menu

A chrome, early-2000s skin for [Spotifast](https://github.com/crmne/spotifast), as a patch on version 0.19.0.
Unofficial: not affiliated with Spotifast or Spotify.

## Get the Windows app

1. Create a GitHub repository and push these files to it, including the `.github` folder.
2. Open the **Actions** tab. The build starts by itself on the push.
3. When it finishes, open the run and download **disc-menu-windows** at the bottom.
4. Unzip it into its own folder. Close Spotifast, then run `spotifast.exe` from that folder.
5. In **Settings > Appearance > Theme**, choose **Disc Menu**.
   If it isn't listed, click **Open themes folder**, copy `Disc Menu.json` there and restart.

The chrome is on only while a theme whose file name starts with `Disc Menu` is selected.

## Change it

- Colours of text and icons: `Disc Menu.json`.
- Metal, screens, discs, buttons: `src/chrome.rs` in the patch. `SPIN` is the disc speed in turns per second.

## Licences

Spotifast is MIT, copyright Carmine Paolino. The Michroma font is under the SIL Open Font License.
