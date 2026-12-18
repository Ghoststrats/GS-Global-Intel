GS Global Intel v1.0 | GhostStrats
==================================

Windows x64: run GS-Global-Intel-v1.0-Windows-x64-Setup.exe. The installer
adds Start menu and desktop shortcuts for the current user. It does not add a
service, run at login, or require administrator access. Close any open copies
before updating. Remove it from Settings > Apps > Installed apps. Uninstall
preserves the custom logo in %LOCALAPPDATA%\GhostStrats\GS Intel.
The portable Windows executable is also available in a separate ZIP.

Linux x64: install the .deb (Debian/Ubuntu family) or extract the portable
tar.gz and run ./gs-global-intel. The package adds an application menu item.
Linux opens the default browser through xdg-open. Go and Python are not runtime
requirements. Use EXIT GS GLOBAL INTEL before closing the default-browser tab.

Both platforms serve the dashboard only on loopback (127.0.0.1). The Windows
desktop window uses installed Edge or Chrome, with a browser-tab fallback.
Settings on Linux use the standard user configuration directory; briefings
and search results are session-only. TEST DEMO works offline with fictional
reports. Live collection requires internet access and shares topic queries
with public search providers.

This is a public-source reading and mapping tool, not emergency dispatch,
official warning delivery, a verified threat assessment, or an investigative
evidence system. Map pins describe reported or approximate places; they are
not operational coordinates. Check official sources for consequential use.

The Windows installer and executable are unsigned. Verify SHA256SUMS.txt and
follow your organization's software policy. Do not bypass security warnings.
See README.md in the source package for features and build instructions.
