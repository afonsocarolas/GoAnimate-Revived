<div class="head" align="center">
  <img src="public/img/logo_full.png" alt="GoAnimate Revived" width="600"/>
  <h1>GoAnimate Revived</h1>
  <p><b>This project is not affiliated with or endorsed by GoAnimate Inc., or their product, Vyond. GoAnimate Revived is a fan-made, non-profit fork of <a href="https://github.com/wrapper-offline/wrapper-offline">Wrapper: Offline</a> 2.1.0, made for archival and fun.</b></p>
  <br/>
</div>

GoAnimate Revived is a fork of Wrapper: Offline 2.1.0 that brings back the GoAnimate look and the classic **Submissions** tab, featuring Caillou Perkyshitz. Like Wrapper: Offline, it runs the legacy GoAnimate editor and themes entirely on your own computer.

### What's different from Wrapper: Offline 2.1.0
- GoAnimate Revived branding, logo and app icon
- A **Submissions** tab in the sidebar: a featured Caillou Perkyshitz submission, and a board where you can submit your own videos, play them and remove them

## Downloads / Installation
To run GoAnimate Revived, download the [latest release](https://github.com/afonsocarolas/GoAnimate-Revived/releases) (or build it yourself, see Development below). The installation process is pretty straightforward; you extract the archive and run the executable inside.

## Updates & Support
For issues with GoAnimate Revived, open an issue on [this repository](https://github.com/afonsocarolas/GoAnimate-Revived/issues). Most general questions are answered in the [Wrapper: Offline wiki](https://github.com/wrapper-offline/wrapper-offline/wiki).

## Development
To run Offline with a development server, run the following under the root folder of Offline:
```
npm run dev
```

### Previewing
To run Offline without starting a development server:
```
npm run preview
```

### Packaging
To build a full copy of Offline:
```
npm run package
```
*You will need to copy the `resources` folder manually. It needs to go in the resources folder of the build.*

## License
Most of this project is free/libre software[1] under the MIT license. You have the freedom to run, change, and share this as much as you want.
FFmpeg is under the GNU GPLv2 license, which grants similar rights, but has some differences from MIT. Flash Player (`resources/plugins`) and GoAnimate's original assets (`resources/static`) are proprietary and do not grant you these rights, but if they did, this project wouldn't need to exist.

## Credits
These are unaffiliated people that they haven't directly done anything for the project but still deserve credit for their things. Kinda like a shoutout but in a project's readme. ***Please do not contact them about Wrapper: Offline.***

Name | Contribution
---- | ----
[Wrapper: Offline](https://github.com/wrapper-offline/wrapper-offline) | The project this is forked from (v2.1.0)
[Vyond](https://vyond.com) | Creators of the themes we love
[VisualPlugin](https://github.com/Windows81) | GoAnimate Wrapper, character dump
[It'sJay](https://github.com/PoleyMagik) | Asset store archive, client modifications

No members of the original GoAnimate Wrapper team are officially working on Offline, even if they have contributed. Some members of the original team have asked to not be given credit, and they have been removed.

## Footnotes
[1] - See <https://www.gnu.org/philosophy/free-sw.html> for a better definition of free software.
