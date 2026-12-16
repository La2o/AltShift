<h1 align="center"><kbd>Alt</kbd> + <kbd>Shift</kbd></h1>

<p align="center">
  <strong>Familiar software. Reimagined at the speed of AI.</strong><br>
  AltShift tracks alternatives to everyday apps and shows how developers use AI to improve them.
</p>

<p align="center">
  <a href="#find-an-alternative">Find an alternative</a> &nbsp;·&nbsp;
  <a href="#inside-the-improvements">Inside the improvements</a> &nbsp;·&nbsp;
  <a href="#development-activity">Activity</a> &nbsp;·&nbsp;
  <a href="#suggest-a-project">Suggest a project</a> &nbsp;·&nbsp;
  <a href="https://ko-fi.com/ygsnaffy">☕ Support on Ko-fi</a>
</p>

## Find an alternative

[Files and downloads](#files-and-downloads) · [System utilities](#system-utilities) · [Images, video and music](#images-video-and-music) · [Productivity](#productivity)

### Files and downloads

| If you use | Try | What you can do | Get it |
| --- | --- | --- | --- |
| 7-Zip or WinRAR | **[QuarkFold](https://github.com/La2o/QuarkFold)** | Try up to ten archive formats on the same files and automatically keep the smallest result. | [Releases](https://github.com/La2o/QuarkFold/releases/latest) |
| Internet Download Manager | **[Mister Download Manager (MDM)](https://github.com/anefzaoui/misterdownloadmanager)** | Queue downloads overnight and resume a transfer even after the original link expires. | [Releases](https://github.com/anefzaoui/misterdownloadmanager/releases/latest) |
| Windows File Explorer | **[Files](https://github.com/files-community/Files)** | Tag files by project so you can organize them without moving them out of their folders. | [Download](https://files.community/download) |

### System utilities

| If you use | Try | What you can do | Get it |
| --- | --- | --- | --- |
| Windows Task Manager | **[Argus](https://github.com/Ray-lea/Argus/blob/main/readme/README.en.md)** | Go back to yesterday’s CPU spike and see which processes were busiest at that moment. | [Releases](https://github.com/Ray-lea/Argus/releases/latest) |
| AIDA64 SensorPanel | **[Libre Panel](https://github.com/syntensa/libre-panel)** | Display CPU and GPU readings, fan speeds and network activity on a compatible USB monitor. | [Releases](https://github.com/syntensa/libre-panel/releases/latest) |
| TeamViewer or AnyDesk | **[RustDesk](https://github.com/rustdesk/rustdesk)** | Control a remote computer and choose whether to host your own connection server. | [Releases](https://github.com/rustdesk/rustdesk/releases/latest) |
| Logi Options+ | **[OpenLogi](https://github.com/AprilNEA/OpenLogi)** | Assign different shortcuts to a tap and a long press on supported Logitech mouse buttons. | [Releases](https://github.com/AprilNEA/OpenLogi/releases/latest) |
| Epic Pen | **[PowerToys ZoomIt](https://github.com/microsoft/PowerToys)** | [Zoom in, draw on the screen and record](https://learn.microsoft.com/en-us/windows/powertoys/zoomit) during a live demo. | [Releases](https://github.com/microsoft/PowerToys/releases/latest) |

### Images, video and music

| If you use | Try | What you can do | Get it |
| --- | --- | --- | --- |
| Microsoft Photos | **[PicView](https://github.com/Ruben2776/PicView)** | Browse images inside ZIP archives and comic books in CBZ or CBR format. | [Releases](https://github.com/Ruben2776/PicView/releases/latest) |
| Adobe Lightroom | **[Rembrandt](https://github.com/thesnarkitecht/rembrandt)** | Develop RAW photos, adjust exposure and color, and compare edits with the original. | [Releases](https://github.com/thesnarkitecht/rembrandt/releases/latest) |
| Snagit or ShareX | **[Jiffshot](https://github.com/Devolutions/jiffshot)** | Capture a scrolling page, add arrows and labels, and save an editable copy for later revisions. | [Releases](https://github.com/Devolutions/jiffshot/releases/latest) |
| Loom | **[Cap](https://github.com/CapSoftware/Cap)** | Record a walkthrough, edit it locally and share a link for comments. | [Download](https://cap.so/download) |
| Premiere Pro or CapCut | **[WeftCut](https://github.com/WeftCut/WeftCut)** | Trim clips, mix audio and edit captions by hand or ask a connected AI assistant to make changes on the timeline. | [Releases](https://github.com/WeftCut/WeftCut/releases/latest) |
| Bandicut | **[LosslessCut](https://github.com/mifi/lossless-cut)** | Trim a long recording or join compatible clips without re-encoding them. | [Releases](https://github.com/mifi/lossless-cut/releases/latest) |
| MusicBee or Winamp | **[Tauon](https://github.com/Taiko2k/Tauon)** | Drag a music folder into a playlist and listen to live albums without gaps between tracks. | [Releases](https://github.com/Taiko2k/Tauon/releases/latest) |

### Productivity

| If you use | Try | What you can do | Get it |
| --- | --- | --- | --- |
| Adobe Acrobat Reader | **[PDF Scholar](https://github.com/emilmsh/pdf-scholar)** | Read papers side by side, annotate passages and preview references without losing your place. | [Releases](https://github.com/emilmsh/pdf-scholar/releases/latest) |
| Wispr Flow | **[Handy](https://github.com/cjpais/Handy)** | Press a shortcut to dictate into a text field with speech recognition running on your computer. | [Releases](https://github.com/cjpais/Handy/releases/latest) |
| YNAB | **[Actual Budget](https://github.com/actualbudget/actual)** | Keep a budget on your computer and optionally run your own sync server. | [Download](https://actualbudget.org/download/) |

**Desktop support** · All 18 projects run on Windows. Files, Argus and PowerToys ZoomIt are Windows-only. PicView also runs on macOS, and Libre Panel also runs on Linux. The remaining 13 support Windows, macOS and Linux.

**Mobile** · MDM and RustDesk offer Android apps. QuarkFold has an Android preview.

## Inside the improvements

These examples come from project benchmarks and development commits. Some changes may still be waiting for a stable release.

### QuarkFold · How much is a faster ZIP worth?

In a [Windows benchmark across three public datasets](https://github.com/La2o/QuarkFold/blob/main/benchmarks/43321a8/README.md), QuarkFold took **69–80% less time** to create ZIP files than 7-Zip at their respective defaults. Its archives were **4.6–9.4% larger**. That tradeoff matters if you have a slow upload or a strict attachment limit.

### MDM · Fewer requests while you type

On Android, editing a download URL used to trigger a file lookup on every keystroke. MDM now waits one second after the last edit and cancels stale requests. Pasting a link still works immediately. [The change credits Codex and Claude](https://github.com/anefzaoui/misterdownloadmanager/commit/0ee28bf42de42484c079006fb5a338196e8917b2). [See the fix and tests](https://github.com/anefzaoui/misterdownloadmanager/pull/2506).

### Files · A smoother finish when opening large folders

Files used to ask the disk about every item while checking for a solution file. It now reuses the file extensions it already knows. In [six tests with 100,000 files](https://github.com/files-community/Files/pull/19371), **that check** dropped from 1.2–1.8 seconds to 10–26 milliseconds.

### Argus · A quicker first reading

Argus moved the DirectX version check out of the startup path so it could display system activity sooner. In the developer’s tests, the median time to collect the first snapshot fell from **922 ms to 697 ms**. [Read the commit co-authored with Claude](https://github.com/Ray-lea/Argus/commit/2717b456743133c4e12f8e095d6345b09638e8ab).

### PDF Scholar · Reading PDFs while working in another app

When PDF Scholar was minimized, its assistant could take 17–21 seconds to retrieve a passage from an unopened file. The app now briefly lifts background limits while a request is pending. The same test took **0.3–0.6 seconds**. [Change co-authored with Claude](https://github.com/emilmsh/pdf-scholar/commit/2a8b2240034dbe233e6127ab5df406e7c46d4ce8)

### Actual Budget · Opening a large budget

On a budget with about 514,000 cells, a cold load fell from **134 seconds to about 6 seconds**. The new calculation order avoids repeatedly scanning the remaining work. The team reported identical cell values. [Benchmark and Claude credit](https://github.com/actualbudget/actual/commit/cf34c0e3b448c61077f08ad29f90e6387b82eb2f)

### Handy · Muting music before dictation

On macOS, Handy used to launch two scripts that took about 140 ms each. On supported devices, the replacement CoreAudio call took **under 1 ms** in the developer’s test. That timing covers the mute switch alone. [Change co-authored with Claude](https://github.com/cjpais/Handy/commit/ac669351b6e9541dfed831bf9dddeab453893ec4)

### Libre Panel · Smoother hardware monitoring

Libre Panel now sends only changed sensor readings to its plugins. In a test with 263 readings, a widget targeting 30 frames per second went from about **5 fps to nearly 30 fps**. [Change co-authored with Claude](https://github.com/syntensa/libre-panel/commit/fd8b3f7e1125cfe8a97911845ffb40dcb0065561)

### PicView · Scrolling through a gallery

A profiler traced a three-second freeze to thumbnail extraction and motion photo detection. PicView moved both jobs to background threads so the interface can keep responding. [Investigation and fix with Claude](https://github.com/Ruben2776/PicView/commit/0a8941cba71b9663bdad56e1e9636fd66001dbb0)

### Rembrandt · Reopening RAW photos

Rembrandt saves processed RAW images in a disk cache of up to 6 GB. When you reopen a cached photo, even after restarting the app, it can display the full-size image without processing the RAW file again. [Change co-authored with Claude](https://github.com/thesnarkitecht/rembrandt/commit/75cea0c74cd5b0ba7c6bd750578f5973b47c43c2)

### Jiffshot · Less memory while waiting for a screenshot

Jiffshot now waits until you need the capture window or editor to load it. In the team’s Windows background startup test, the app’s private memory fell from **150.4 MB to 38.3 MB** before any screenshots were taken. [Measurements and changes co-authored with GitHub Copilot](https://github.com/Devolutions/jiffshot/commit/0cc7270dec420ffe097f66fd0d9175291c987f12)

### Cap · Opening a long recording

Cap used to read an entire video to locate keyframes. On compatible MP4 and MOV recordings, it can now read that information from the file’s index. It still scans the video when the index is insufficient. [Change co-authored with Claude](https://github.com/CapSoftware/Cap/commit/9792edeb3b85d604996101e14836637ffc831971)

### WeftCut · Faster 1080p exports

WeftCut reuses memory for video frames during export. In the team’s Windows test, a 1080p export ran **23% faster** and produced identical frames. [Change co-authored with Claude](https://github.com/WeftCut/WeftCut/commit/17bff2a4b78bc39fc98ccafa28581ef144d3484f)

### LosslessCut · Keeping previews in sync

When a preview drifts slightly ahead of or behind the playhead, LosslessCut adjusts its speed by 5% until the gap is within 30 ms. This lets small delays correct themselves during playback. [Change co-authored with Claude](https://github.com/mifi/lossless-cut/commit/deab1d85f82934ca41cf6ab1d0786f1d75e71628)

### Tauon · Changing tracks without waiting for cover art

Tauon used to wait up to two seconds for album artwork while updating the Windows media controls. It now loads covers in the background and reuses the image when you pause or resume the same track. [Change co-authored with Claude](https://github.com/Taiko2k/Tauon/commit/c4ada5ecff5dc48f38b19830eb5f7f29bd1299ee)

### RustDesk · Sharing an Android screen

RustDesk removed a second full copy of each captured frame by alternating between two buffers. It also releases the spare buffer when capture stops. [Change co-authored with Claude](https://github.com/rustdesk/rustdesk/commit/55786aaa5709ac0a450aabcf06f9d1fee3119908)

### OpenLogi · Drawing device icons

OpenLogi resizes images in the background and reuses the results. When an icon is already cached, the interface can draw it without reading the file again. [Change co-authored with Cursor Agent](https://github.com/AprilNEA/OpenLogi/commit/5e4e163d39216c2885f1891cc9e89bdd0f6337da)

### PowerToys ZoomIt · Trimming a screen recording

ZoomIt keeps trim edits in memory and waits until you save to render the video. Canceling the save dialog leaves the edits intact. [Change co-authored with GitHub Copilot](https://github.com/microsoft/PowerToys/commit/1fe15a521dbab7b16b93fe40a1d055268b9f31c0)

## Development activity

<details>
<summary><strong>30-day snapshot · 16 November – 15 December 2026</strong></summary>

GitHub commit counts for each repository’s default branch over the same 30 days (UTC). Counts include merges, documentation and automation. They show how often a project changed. They don’t measure speed gains or how much code AI wrote.

| Project | Commits | History |
| --- | ---: | --- |
| QuarkFold | 68 | [View commits](https://github.com/La2o/QuarkFold/commits/main/?since=2026-11-16&until=2026-12-15) |
| MDM | 770 | [View commits](https://github.com/anefzaoui/misterdownloadmanager/commits/main/?since=2026-11-16&until=2026-12-15) |
| Files | 140 | [View commits](https://github.com/files-community/Files/commits/main/?since=2026-11-16&until=2026-12-15) |
| Argus | 958 | [View commits](https://github.com/Ray-lea/Argus/commits/main/?since=2026-11-16&until=2026-12-15) |
| Libre Panel | 283 | [View commits](https://github.com/syntensa/libre-panel/commits/main/?since=2026-11-16&until=2026-12-15) |
| RustDesk | 143 | [View commits](https://github.com/rustdesk/rustdesk/commits/master/?since=2026-11-16&until=2026-12-15) |
| OpenLogi | 61 | [View commits](https://github.com/AprilNEA/OpenLogi/commits/master/?since=2026-11-16&until=2026-12-15) |
| PowerToys (whole suite) | 173 | [View commits](https://github.com/microsoft/PowerToys/commits/main/?since=2026-11-16&until=2026-12-15) |
| PicView | 494 | [View commits](https://github.com/Ruben2776/PicView/commits/dev/?since=2026-11-16&until=2026-12-15) |
| Rembrandt | 41 | [View commits](https://github.com/thesnarkitecht/rembrandt/commits/main/?since=2026-11-16&until=2026-12-15) |
| Jiffshot | 60 | [View commits](https://github.com/Devolutions/jiffshot/commits/master/?since=2026-11-16&until=2026-12-15) |
| Cap | 6,137 | [View commits](https://github.com/CapSoftware/Cap/commits/main/?since=2026-11-16&until=2026-12-15) |
| WeftCut | 220 | [View commits](https://github.com/WeftCut/WeftCut/commits/main/?since=2026-11-16&until=2026-12-15) |
| LosslessCut | 72 | [View commits](https://github.com/mifi/lossless-cut/commits/master/?since=2026-11-16&until=2026-12-15) |
| Tauon | 263 | [View commits](https://github.com/Taiko2k/Tauon/commits/master/?since=2026-11-16&until=2026-12-15) |
| PDF Scholar | 198 | [View commits](https://github.com/emilmsh/pdf-scholar/commits/master/?since=2026-11-16&until=2026-12-15) |
| Handy | 24 | [View commits](https://github.com/cjpais/Handy/commits/main/?since=2026-11-16&until=2026-12-15) |
| Actual Budget | 239 | [View commits](https://github.com/actualbudget/actual/commits/master/?since=2026-11-16&until=2026-12-15) |

</details>

## How we choose projects

We look for a familiar app you can replace, active development, and public evidence of how the team works with AI. Some changes credit an assistant directly. Other projects publish instructions for coding agents, like [QuarkFold](https://github.com/La2o/QuarkFold/blob/main/AGENTS.md) and [Files](https://github.com/files-community/Files/blob/main/AGENTS.md). Those instructions alone don’t tell us who wrote a particular change.

Performance figures come from the linked projects’ own tests. Results depend on the build, hardware and workload.

## Suggest a project

[Open an issue](https://github.com/La2o/AltShift/issues/new?title=Project%20suggestion%20%E2%80%94%20) or send a pull request. Include the project link, the app it could replace, supported platforms, and one improvement a user would notice. Link a release, benchmark or contribution that shows how the team uses AI.

---

<p align="center"><sub>Curated by <a href="https://github.com/La2o">La2o</a> · AltShift is a directory. Each project maintains its own code, license and downloads.</sub></p>
