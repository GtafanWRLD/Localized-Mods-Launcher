# Changelog

## v1.0.0

The first numbered release. The launcher has been rebuilt from scratch, and it does everything the old one did.

- **Smaller and faster:** a single 6 MB EXE that starts almost instantly. No Python, no unpacking at startup.
- **Updates itself:** this is the last launcher you download by hand. New versions install in the background, and a "Restart now" banner appears when one is ready.
- **Classic theme:** the original amber look is back as a theme. Choosing it turns on the Glass Effect, and choosing any other theme turns it off. You can still flip the switch yourself.
- **Glass Effect works with Windows transparency off.**
- **No more cache folder next to the EXE:** the browser cache now lives in `%LOCALAPPDATA%\LocalizedModsLauncher`. You can delete any old `LocalizedModsLauncher.exe.WebView2` folder.
