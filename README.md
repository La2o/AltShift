<h1 align="center"><kbd>Alt</kbd> + <kbd>Shift</kbd></h1>

<p align="center">
  <strong>Familiar software. Reimagined at the speed of AI.</strong><br>
  AltShift tracks alternatives to everyday apps and shows how developers use AI to improve them.
</p>

<p align="center">
  <a href="#find-an-alternative">Find an alternative</a> &nbsp;·&nbsp;
  <a href="#inside-the-improvements">Inside the improvements</a> &nbsp;·&nbsp;
  <a href="#suggest-a-project">Suggest a project</a>
</p>

## Find an alternative

| If you use | Try | What you can do | Get it |
| --- | --- | --- | --- |
| 7-Zip or WinRAR | **[QuarkFold](https://github.com/La2o/QuarkFold)** | Try up to ten archive formats on the same files and automatically keep the smallest result. | [Releases](https://github.com/La2o/QuarkFold/releases/latest) |
| Internet Download Manager | **[Mister Download Manager (MDM)](https://github.com/anefzaoui/misterdownloadmanager)** | Queue downloads overnight and resume a transfer even after the original link expires. | [Releases](https://github.com/anefzaoui/misterdownloadmanager/releases/latest) |
| Windows File Explorer | **[Files](https://github.com/files-community/Files)** | Tag files by project so you can organize them without moving them out of their folders. | [Download](https://files.community/download) |
| Windows Task Manager | **[Argus](https://github.com/Ray-lea/Argus/blob/main/readme/README.en.md)** | Go back to yesterday’s CPU spike and see which processes were busiest at that moment. | [Releases](https://github.com/Ray-lea/Argus/releases/latest) |

**Platform guide** &nbsp; All four run on Windows. QuarkFold and MDM also run on macOS and Linux. MDM has an Android app, and QuarkFold offers an Android preview.

## Inside the improvements

### QuarkFold · How much is a faster ZIP worth?

In a [Windows benchmark across three public datasets](https://github.com/La2o/QuarkFold/blob/main/benchmarks/43321a8/README.md), QuarkFold took **69–80% less time** to create ZIP files than 7-Zip at their respective defaults. Its archives were **4.6–9.4% larger**. That tradeoff matters if you have a slow upload or a strict attachment limit.

### MDM · Fewer requests while you type

On Android, editing a download URL used to trigger a file lookup on every keystroke. MDM now waits one second after the last edit and cancels stale requests. Pasting a link still works immediately. [The change credits Codex and Claude](https://github.com/anefzaoui/misterdownloadmanager/commit/0ee28bf42de42484c079006fb5a338196e8917b2). [See the fix and tests](https://github.com/anefzaoui/misterdownloadmanager/pull/2506).

### Files · A smoother finish when opening large folders

Files used to ask the disk about every item while checking for a solution file. It now reuses the file extensions it already knows. In [six tests with 100,000 files](https://github.com/files-community/Files/pull/19371), **that check** dropped from 1.2–1.8 seconds to 10–26 milliseconds.

### Argus · A quicker first reading

Argus moved the DirectX version check out of the startup path so it could display system activity sooner. In the developer’s tests, the median time to collect the first snapshot fell from **922 ms to 697 ms**. [Read the commit co-authored with Claude](https://github.com/Ray-lea/Argus/commit/2717b456743133c4e12f8e095d6345b09638e8ab).

## How we choose projects

We look for a familiar app you can replace, active development, and public evidence of how the team works with AI. Some changes credit an assistant directly. Other projects publish instructions for coding agents, like [QuarkFold](https://github.com/La2o/QuarkFold/blob/main/AGENTS.md) and [Files](https://github.com/files-community/Files/blob/main/AGENTS.md). Those instructions alone don’t tell us who wrote a particular change.

Performance figures come from the linked projects’ own tests. Results depend on the build, hardware and workload.

## Suggest a project

[Open an issue](https://github.com/La2o/AltShift/issues/new?title=Project%20suggestion%20%E2%80%94%20) or send a pull request. Include the project link, the app it could replace, supported platforms, and one improvement a user would notice. Link a release, benchmark or contribution that shows how the team uses AI.

---

<p align="center"><sub>Curated by <a href="https://github.com/La2o">La2o</a> · AltShift is a directory. Each project maintains its own code, license and downloads.</sub></p>
