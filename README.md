<h1 align="center"><img src="assets/logo.png" alt="conv2x265-ps" width="800"></h1>

<p align="center">
<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/DcBexter/conv2x265-ps?label=Version" alt="Version"></a>
<a href="../../actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/DcBexter/conv2x265-ps/ci.yml?branch=master&amp;label=Build" alt="Build"></a>
<a href="../../actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/DcBexter/conv2x265-ps/codeql.yml?branch=master&amp;label=Security" alt="Security"></a>
<a href="https://ko-fi.com/DcBexter"><img src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
</p>

<p align="center"><b>Converts a whole video collection to H.265, so it needs less space</b></p>

A PowerShell script for Windows. It goes through all subfolders and saves the videos as MKV with H.265 video and AAC audio.

> **Back up your videos first.** After a successful conversion the script deletes the original. If you want to keep it, use [this command](#keep-the-originals).

## Install

1. Install [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows), [FFmpeg](https://ffmpeg.org/download.html) and [HandBrakeCLI](https://handbrake.fr/downloads2.php).
2. Download the [script as a ZIP](https://github.com/DcBexter/conv2x265-ps/archive/refs/heads/master.zip) and extract it.
3. Open `cfg_conv2x265-ps.ps1` with a text editor and set these paths:

   | Setting | Meaning |
   |---|---|
   | `$mediaPath` | Folder with your videos |
   | `$ffmpegBinDir` | Folder with `ffmpeg.exe` and `ffprobe.exe` |
   | `$handbrakeDir` | Folder with `HandBrakeCLI.exe` |

**Updates:** Download the ZIP again and replace `conv2x265-ps.ps1`. Keep your `cfg_conv2x265-ps.ps1`.

## Start

Open PowerShell 7 in the extracted folder and run:

```powershell
pwsh -NoProfile -File .\conv2x265-ps.ps1
```

Try it with a small folder first.

### Keep the originals

```powershell
pwsh -NoProfile -File .\conv2x265-ps.ps1 -KeepOriginal
```

The new file is saved next to the original: `film.mp4` becomes `film.mkv`, and `film.mkv` becomes `film.h265.mkv`. You need enough free space for both. This applies only to this run; without `-KeepOriginal` the script deletes the originals again.

If you no longer need the originals, delete them yourself. A later run does not delete an original whose new file already exists; only a `film.mkv` is converted again and then replaced.

### Run it regularly

To run it regularly, create a task in the Windows Task Scheduler with the program `pwsh.exe` and the arguments `-NoProfile -File "C:\path\to\conv2x265-ps.ps1"`.

## More settings

| Setting | Meaning |
|---|---|
| `$useOutPath`, `$outPath` | Save the new files in another folder. The originals are deleted then too, unless you use `-KeepOriginal`. |
| `$keepSubs` | Keep subtitles (`$True`) or remove them (`$False`) |
| `$fileTypes` | File types to look for |
| `$maxHevcMBPerHour` | Also shrink H.265 videos that are larger than this many MB per hour. `0` leaves them alone. |
| `$plexIP` | Address of your Plex server, to refresh its library afterwards. Put the token into the environment variable `PLEX_TOKEN`. |
| `$logPath`, `$logName`, `$appendLog` | Where the log is saved |
| `$collectGarbage`, `$script:garbage` | Also delete leftover files such as `*.nfo`. Off by default. |

## Good to know

- **Is my original safe?** It is deleted only after the new file was checked completely. If anything fails, the original stays. With `-KeepOriginal` it always stays.
- **Existing files** are never overwritten.
- **After a power cut** a lock file or a temporary file can remain. Delete it only when the script is not running.

---

[Report a problem](../../issues) · [Technical details](CONTRIBUTING.md) · Based on [BrianDMG/conv2mp4](https://gitlab.com/BrianDMG/conv2mp4) · [More software](https://dcbexter.github.io/en/)
