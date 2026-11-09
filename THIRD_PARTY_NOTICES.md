# Third-party notices

Zyvek includes or uses the components and services below. Each is distributed under its own license. This list will be completed with exact versions and full license texts (in a `licenses/` folder inside the installer) with the first release.

## Components shipped with Zyvek

| Component | Use | License |
|---|---|---|
| [mpv / libmpv](https://mpv.io) | Video playback engine | GNU LGPL; the official LGPL build published by the mpv project, which states it as LGPL version 3 (built without GPL-only parts) |
| [FFmpeg](https://ffmpeg.org) | Audio and video decoding, inside libmpv | GNU LGPL, LGPL variant built without GPL-only parts (version 2.1 or later, or version 3; the exact configuration is listed with each release) |
| [libplacebo](https://code.videolan.org/videolan/libplacebo) | Rendering, HDR tone mapping, inside libmpv | GNU LGPL 2.1 or later |
| [.NET](https://dotnet.microsoft.com) | Runtime | MIT |
| [Avalonia](https://avaloniaui.net) | User interface | MIT |
| [Quicksand](https://fonts.google.com/specimen/Quicksand), [Manrope](https://fonts.google.com/specimen/Manrope) | Fonts | SIL Open Font License 1.1 |
| [SQLite](https://sqlite.org) | Local database | Public domain |
| [HueApi](https://github.com/michielpost/Q42.HueApi) | Philips Hue connection and Entertainment streaming | MIT |
| [Bouncy Castle for .NET](https://www.bouncycastle.org/csharp/) | DTLS for Hue Entertainment streaming | MIT |
| [Velopack](https://velopack.io) (planned) | Installer and updates | MIT |
| [VS Chamber Orchestra: Community Edition](https://github.com/sgossner/VSCO-2-CE) | Orchestral recordings used in the intro music and interface sounds | CC0 1.0 (public domain dedication) |

### Orchestral recordings

The intro music, the setup music and the interface sounds are built from recordings in **VS Chamber Orchestra: Community Edition** by Versilian Studios, recorded by Sam Gossner and Simon Dalzell, with sample cutting by Elan Hickler (Soundemote). The library is released under CC0 1.0, so no attribution is required; we credit it with thanks.

### LGPL components

Zyvek uses the official LGPL build of libmpv for Windows published with each stable mpv release (for example `libmpv-v0.42.0-x86_64-w64-mingw32-lgpl.zip`), which contains FFmpeg, libplacebo and other libraries under the LGPL or more permissive licenses. It ships as a separate file (`libmpv-2.dll`) and can be replaced by the user with a compatible build; Zyvek does not refuse a replaced library.

Each release's notes give the exact mpv release and archive used, and where to get the corresponding source code (the mpv release tag and the FFmpeg version and configuration of that build). The license texts ship in the installer's `licenses/` folder. As the public license says, the GNU LGPL rights (including modifying or replacing these libraries, and reverse engineering Zyvek to debug such modifications) apply to these components and are not limited by Zyvek's own license.

## Services

- **TMDB:** titles, images, cast and availability. *This product uses the TMDB API but is not endorsed or certified by TMDB.*
- **JustWatch:** "Available in" data is provided by JustWatch through TMDB. Zyvek does not connect to JustWatch directly.
- **Plex:** Plex is a trademark of Plex, Inc. Zyvek is not affiliated with, endorsed or sponsored by Plex, Inc.
- **Philips Hue:** Philips and Hue are trademarks of Koninklijke Philips N.V. / Signify. Zyvek is not affiliated with them.
- **Netflix, Prime Video, Disney+, HBO Max, Apple TV** and other platform names and logos are trademarks of their owners and are shown for information only.
