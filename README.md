# GS Global Intel

**GS Global Intel v1.0** is GhostStrats' standalone desktop dashboard for reading public reports, mapping reported locations, and checking weather in one workspace.

![GS Global Intel dashboard, showing the heat map with fictional demo data](dashboard.jpg)

*Screenshot: fictional demo, not live incidents.*

## Downloads

Get the v1.0 files from this repository's **Releases** tab. Check the matching SHA-256 in **SHA256SUMS.txt**.

| Platform | Package |
| --- | --- |
| Windows x64 | Setup EXE with desktop and Start menu shortcuts; no administrator access required |
| Windows x64 | Portable ZIP |
| Debian/Ubuntu-family Linux x64 | Debian package with an application-menu entry |
| Other Linux x64 desktops | Portable tar.gz |
| Developers | Full source and build scripts |

**Windows:** Close older copies and run the setup EXE. To remove the installed app, use **Settings → Apps → Installed apps**. Windows files are unsigned; verify their hashes and follow your software policy before installing.

**Linux:** Install the Debian package with **sudo apt install ./GS-Global-Intel-v1.0-Linux-x64.deb**, or extract the tar.gz and run **./gs-global-intel**. Linux opens the dashboard in your default browser; Windows prefers an installed Edge or Chrome app window. Use **Exit GS Global Intel** to stop the local engine.

## What it does

- **Regular briefing:** Mixes up to 270 reports across nine signal layers. Earthquake and power-blackout reports get priority. Earthquakes have their own map toggle. Unlocated reports stay in the list.
- **Deep Search:** Adds sources and can run up to five minutes. The progress bar counts completed source checks.
- **Topic Search:** Includes a 48-hour Cybersecurity Briefing and one-click preset searches.
- **Weather:** Lower-48 NOAA radar, NOAA space weather, and NASA satellite precipitation estimates. Satellite estimates are not live global radar.
- **Privacy:** Listens only on loopback at 127.0.0.1. Briefings and searches are session-only. A custom logo persists. Live searches send terms to applicable public providers, so don't enter sensitive information. The fictional demo runs offline.

## Limits

GS Global Intel is for public-source awareness. It does not verify incidents, replace official warnings or dispatch, or supply coordinates for field use. Agency-provided and approximate locations are labeled. An empty layer may mean the source was unavailable or the report did not have a usable location.

## Build from source

On Linux with Go 1.23 or newer, zip, tar, and dpkg-deb:

    go test ./...
    ./packaging/build-release.sh dist

The script produces the Windows installer and portable packages for both platforms. The dashboard assets are embedded in the application. See **README.txt** for usage and **THIRD-PARTY/** for Go runtime notices. No open-source license for GhostStrats code or branding is asserted here.
