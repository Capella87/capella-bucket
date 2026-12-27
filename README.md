# Capella87's Scoop Bucket

[![Tests](https://github.com/Capella87/capella-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Capella87/capella-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Capella87/capella-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Capella87/capella-bucket/actions/workflows/excavator.yml) [![License](https://img.shields.io/badge/license-unlicense-blue)](./LICENSE)

This Scoop bucket contains various apps that are missing from major Scoop buckets, as well as my self-developed applications.

Because of Scoop's autoupdate feature, The auto-update action is triggered to fetch version information automatically every 4 hours.

## Getting Started
Prior to importing this bucket, [Scoop package manager](https://scoop.sh) and [Git](https://git-scm.com) must be installed in your system.

Then, add this bucket to Scoop:
```powershell
scoop bucket add capella-bucket https://github.com/Capella87/capella-bucket
```

Note that when there are manifests with the same name in default buckets (e.g. Main) and any arbitrary buckets, Scoop prefers to use their default bucket version. So to install any packages using my bucket's version exactly, you have to prefix the bucket name and slash to every package's name you want to download. This does not apply in my bucket's exclusive packages.
```pwsh
scoop install capella-bucket/garnet
```

## Troubleshooting
If you have any problems using my bucket, please open a new issue. The most frequent type of issue is hash problem, it is automatically processed by GitHub Actions as you open.

## Catalog

### My Apps
* Fnorm (Unicode normalization tool for filenames)

### Bioinformatics
* FastQC (A quality control tool for high throughput sequence data)
* Picard-Tools (Tools for high-throughput sequencing (HTS) data and formats such as SAM/BAM/CRAM and VCF)
* PLINK 1.9 (Whole genome association analysis toolset)
* SeqKit (A toolkit for FASTA/Q file manipulation)
* SeqMonk (Mapped Sequence Analysis Tool)
* SRAToolkit (A collection of tools and libraries for using data in the INSDC Sequence Read Archives)

### Development Tools
* BaseX (Lightweight, high-performance and scalable XML Database and XQuery 4.0 Processor)
* BLEConsole (Bluetooth Low Energy console)
* Busybox (Single binary that provides several stripped-down Unix tools in a single executable)
* Busyboxu (Busybox with native Unicode support for Windows 10 1903 or later)
* DBDelve (Fast and lightweight DB Client made in Rust and GPUI)
* Garnet (Cache store faster than Redis)
* Geolibre (Cloud-native GIS platform)
* Geoserver (Geospatial data sharing server)
* Jetty (Java-based web server and servlet container)
* Kiota (OpenAPI HTTP client code generator)
* Libsndfile (C library for reading and writing files containing sampled sound through one standard library interface)
* Lua (5.4.x with MinGW)
* Lua (5.1.x)
* Lua (5.2.x)
* LuaRocks (Lua package manager)
* Odin (Data-Oriented Programming Language)
* OpenSSL 1.1.1 (Old LTS)
* OpenSSL 1.1.1 (Old LTS, Light)
* OpenSSL 3.2.X (Current)
* OpenSSL 3.2.X (Current, Light)
* OpenSSL 3.0.X (LTS)
* OpenSSL 3.0.X (LTS, Light)
* Poetry (New Python package manager)
* Pororoca (Postman Replacement)
* Quicreach (Ping equivalent for QUIC with msquic)
* RabbitMQ (Message broker)
* Racket (PLT Scheme)
* Raptor (Flowchart-based programming environment)
* Raylib (Programming library to enjoy videogames programming)
* Raylib-mingw (MinGW build of Raylib)
* Redis (In-memory Key-Value database; Windows Port)
* SDL2 (Simple DirectMedia Layer)
* SDL2_image
* SDL2_mixer
* SDL2_ttf
* Sollang (A bright, harmonious native language)
* SpiderFire (SpiderMonkey based JavaScript Runtime)
* SQLite
* SQLite3MultipleCiphers (Encryption support for SQLite3)
* Sslyze (SSL/TLS scanner)
* SWC (Speedy Web Compiler, a Rust-based JavaScript/TypeScript compiler)
* Termix (A web-based SSH platform)
* Txiki.js (A tiny JavaScript Runtime with QuickJS-Ng engine)
* USBAsp-flash (Programming tool for Flash memory. Supports CH341A and so on)
* uv (Python package manager built with Rust)
* Vim (Vi IMproved)
* WAMR (WebAssembly Micro Runtime)
* WasmEdge (WebAssembly runtime by WasmEdge)
* Wasmer (WebAssembly runtime by Wasmer)
* Wasmtime (WebAssembly runtime by Bytecode Alliance)
* Win-ACME (ACMEv2 client for Windows with Cloudflare plugin)
* WinPrint (Advanced source code, html, markdown, and text file printing tool)

### Games
* Connectagram (Word unscrambling game)
* CuteChess (GUI chess game and library)
* CuteMaze (Maze game)
* Gottet (Tetris clone)
* Hexalate (Color matching game)
* LucasChess (Chess game powered by Stockfish and with smart tutor)
* Peg-E (Peg solitaire game)
* PySolFC (PySol Fan Club Edition)
* Simsu (Basic Sudoku game)
* Tanglet (Word finding game)
* Tetzle (Jigsaw puzzle game)

### Game Tools
* Advanced Genie Editor (Tool for Age of Empires II)
* CryBarEditor (Age of Mythology: Retold resource manager, BAR editor, modding tool)
* DBPF Viewer (DBPF file viewer for The Sims 2)
* DepotDownloader (Steam depot downloader)
* HaCreator (MapleStory level editor)
* HaRepacker (MapleStory file editor)
* HPK (HPK archiver for Haemimont Engine game files)
* LotAdjuster (Map editor for The Sims 2)
* SimPe (Data editor for The Sims 2)
* SMAPI (Stardew Valley modding API)

### Education
* Avogadro 2 (A chemical editor and visualization application)
* Digital (Circuit simulator)
* Jmol (Viewer for 3D chemical structures written in Java)
* Logisim (Circuit design and simulation tool)
* Logisim-evolution (Improved version of Logisim)

### Tools
* Aaru (Data Preservation Suite)
* Bloatynosy (Windows debloater)
* Double Commander (Total Commander alternative)
* Dummy DLL Generator
* EventLogViewer (Event log viewer for Windows)
* FluentCleaner (A real WinUI desktop cleaner)
* KakaoTalk Adblock (Ad blocker for KakaoTalk Desktop)
* Libarchive (Compression tool and library)
* Locale Remulator (Locale Emulator alternative for 64-bit programs)
* Mubeng (An incredibly fast proxy checker & IP rotator with ease)
* noMeiryoUI (Meiryo UI font replacement)
* NoVideo_sRGB (Color calibration tool for NVIDIA GPU)
* RegCool (Advanced registry editor)
* Unicodia (Unicode character map)
* ViVeTool (Settings tweak tool for Windows 10 20H1 or later)
* Weathr (An ASCII terminal weather app)
* xd-AntiSpy (Bloatware removal tool)

### Productivity
* Flowkeeper (Pomodoro desktop timer)
* FocusWriter (Distraction-free writing tool)
* Freeplane (Mind mapping software)
* Hyperbox (Hyper fast email client)
* Kapow (Punch clock program for tracking work hours)
* Lifeograph (Private digital diary)
* NClass (UML editor written in C#)
* NovProg (NaNoWriMo Progress Meter)
* Symphytum (Personal database software for everyone who desires to manage and organize data in an easy and intuitive way)
* Tidemail (Keyboard-first terminal email client)
* Zim (Desktop Wiki with GTK)

### Multimedia
* AirPodsDesktop (AirPods desktop user experience enhancement program)
* ExifGlass (Tool of ImageGlass, But standalone)
* Flac (FLAC tools)
* GalaxyBudsClient (Unofficial open-source Galaxy Buds manager)
* ImageGlass (Image viewer)
* Jeongganbo-Editor (Jeongganbo notation editor)
* Libation (Audible audiobook manager)
* LRCGET (Lyrics downloader)
* MP3Gain (MP3 volume normalizer)
* Music Presence (The Discord music status that works with any media player)
* Musikcube (CLI music player)
* Ogg (Ogg Vorbis codec tools built by jeremylee)
* Opus-tools-chocobo1 (Opus codec tools built by Chocobo1)
* Polyphone (SoundFont editor)
* Qaac (AAC/ALAC encoder CLI frontend)
* TiMidity (TiMidity++; Software MIDI synthesizer)
* Vgmstream (A library for playback of various streamed audio formats used in video games)
