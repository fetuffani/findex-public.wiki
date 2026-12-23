<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/fetuffani/findex-public/images/logo-dark.png">
    <img src="https://raw.githubusercontent.com/wiki/fetuffani/findex-public/images/logo.png" alt="Findex" width="420">
  </picture>
</p>

<p align="center"><b>Instant file search for Linux and Windows</b><br>
Created by <a href="https://github.com/fetuffani">fetuffani</a></p>

# About findex

findex finds files and folders by name as you type, across millions of files. It keeps a compact index in
memory, follows changes on disk as they happen, and works entirely on your computer.

| | |
|---|---|
| **Author** | [fetuffani](https://github.com/fetuffani) |
| **Systems** | Windows and Linux, x86_64. ARM64 and [macOS](#macos) are planned |
| **Languages** | English and Brazilian Portuguese |
| **Written in** | Rust, with a [Slint](https://slint.dev) desktop interface |
| **Licence** | [Freeware](License): free for everyone, including companies |
| **Source code** | Not public at the moment. This repository holds the downloads, the documentation and the issue tracker |
| **Price** | Free, with every feature included. [Supporting it](Donate) is optional |
| **Privacy** | No telemetry and no account. The index stays on your computer; findex contacts GitHub at most once a day to look for a new version (can be turned off) ([details](FAQ#is-my-data-sent-anywhere)) |
| **Downloads** | [Releases](https://github.com/fetuffani/findex-public/releases) |
| **What's new** | [Changelog](Changelog) |

## Why findex exists

I use [*Everything*](https://www.voidtools.com) regularly on Windows, and it became part of how I work. When I
migrated to Linux, my workflow demanded an app like it. findex was designed to be that app on Linux.

It is **not intended to be a replacement for Everything**. If you are on Windows and Everything already does what you
need, keep using it.

## Made with AI

Yes, findex is made with AI: the code is written with Claude and Codex, under my direction. It is also
maintained, because it is the app I use every day: when something breaks, it breaks for me too.

If you would rather not use it only because it is made with AI, that is fine, no problem.

## macOS

A macOS version is planned and may come soon. There is no download and no date yet. News will appear in the
[Changelog](Changelog).

## In the app

**Help → About** (Ctrl+F1) shows the version you are running. **Help → Check for Updates…** looks for a newer
one: see [Updating](Updating).

## Reporting a problem

Open an [issue](https://github.com/fetuffani/findex-public/issues) with the findex version, your system and
the steps to reproduce it. If findex closed unexpectedly, attach `crash.log` from the
[data folder](FAQ#where-are-the-index-and-the-logs). Check both for file names you would rather not share.

## Thanks

- [voidtools *Everything*](https://www.voidtools.com), whose instant search and search syntax inspired findex.
  findex is an independent project and is not affiliated with voidtools.
  It is not intended to be a replacement for voidtools Everything: it is just another app that coexists with it
  and may be helpful to anyone willing to use it.
- The authors of the open-source Rust libraries findex is built on. Their licences come with each download, in
  `THIRD-PARTY-NOTICES.txt`.
- [Slint](https://slint.dev), the toolkit behind the desktop interface, used under the Slint Royalty-free Desktop,
  Mobile, and Web Applications License.

<a href="https://slint.dev"><img src="https://raw.githubusercontent.com/wiki/fetuffani/findex-public/images/made-with-slint.png" alt="Made with Slint" height="80"></a>

## Logo and icon

<img src="https://raw.githubusercontent.com/wiki/fetuffani/findex-public/images/icon-256.png" alt="findex icon" width="96">

The findex logo and icon identify this project. Please do not use them for modified versions or in a way that
suggests an endorsement.
