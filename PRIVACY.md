# Privacy

*Applies to MultiPlayer for Android.*

MultiPlayer is built to work without an account and to keep your media on your phone.

## What stays on your phone
Your video and music files, playlists, favorites, history, saved songs, downloads and settings. They are not uploaded anywhere.

## Anonymous usage statistics
So the developer can see how many people use the app and which versions to support, MultiPlayer sends a small message to the developer's own website when you open the app, about every 5 minutes while it is on screen, and about once a week in the background. It contains:

- a random install id created on your phone (clearing the app's data creates a new one);
- app version, Android version, device type (phone or tablet), phone brand and model;
- language and region from your phone settings;
- whether music is playing at that moment.

It does **not** contain your name, e-mail, phone number, accounts, location, contacts, advertising id, hardware id, file names, song names, searches or anything you do in the app. **Your IP address is not stored.**

Turn it off at any time: **Settings → About → Share anonymous usage stats**.

## Network connections
MultiPlayer connects to the internet only for features you use:

- **Online music and downloads:** YouTube Music and its servers (as when you use them in a browser). If you sign in, the sign-in stays on your phone.
- **Updates:** the public GitHub API for this repository's Releases, and GitHub to download the APK.
- **Listen together over the internet:** a Supabase Realtime channel named after the session code carries small messages such as the song list and playback position. No audio or files are sent. Anyone who has the 8-character code can join that session, so share it only with people you trust.
- **Usage statistics:** described above.

Turning on *Data mode: off* in the app stops all of these.

## Contact
Questions or requests about your data: open an issue at <https://github.com/root-ilyas/multiplayer/issues> or use the contact form on <https://root-ilyas.vercel.app>.
