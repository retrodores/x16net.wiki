# X16 Gopher and diagnostics

**Released kit.** x16net v0.2.1 includes all three Gopher builds, shared diagnostics for all four card and driver combinations, their buildable source and bindings, and the fixture and decoder. The native TexElec browser and diagnostics are in the ZIP root. Open `CALYPSO/` for the direct Calypso build or `SOCKETS/` for the portable build. Keep each browser with its matching driver files. [Standalone v0.2.1 Gopher ZIP](https://github.com/retrodores/x16net/releases/download/v0.2.1/x16net-gopher-0.2.1.zip) · [Release notes and checksums](https://github.com/retrodores/x16net/releases/tag/v0.2.1)

**Launcher kits.** X16 For All Time 1.0.11 bundles all three browser builds and uses the same fixture in **Servers**. The expanded v0.2.1 suite passed the Linux R49 matrix and an interrupted-run resume on Calypso sockets. Windows launcher integration of the expanded suite and physical-card testing are pending. [X16 For All Time 1.0.11](https://github.com/retrodores/x16-for-all-time/releases/tag/v1.0.11) · [Diagnostic suite and journal names](https://github.com/retrodores/x16net/blob/v0.2.1/diagnostics/gopher/README.md)

| Build | Runtime files | Prog8 build command |
| --- | --- | --- |
| TexElec native | `GOPHER.PRG`, `x16net.bin` | `make examples` |
| Calypso native | `GOPHER.PRG`, stock release-9 `NET.BIN` | `make calypso-gopher` |
| Portable sockets | `GOPHER.PRG`, `sockets.bin`, and `x16net.bin` or `NET.BIN` for the chosen card | `make portable-gopher` |

For emulation, use R49 [Serial/Network overlay 0.3.0](https://github.com/oodler577/x16-emulator/releases/tag/serial-network-v0.3.0), with `-serialcard` for TexElec and `-calypsocard` for Calypso. Portable runs select the card with ASCII `T` or `C` in `CARD.CFG`. The native Calypso build calls the vendored Gillham bindings directly. The x16net vendoring directory records upstream revisions, licenses, and driver source. [Third-party files and credits](https://github.com/retrodores/x16net/tree/v0.2.1/third_party) · [Gillham’s original browser and bindings](https://github.com/gillham/X16/tree/5c159183c57444e2a54ebb270f2736937133dd45/gopher) · [Calypso driver source](https://codeberg.org/smrobtzz/x16-esp-fw/src/tag/9)

## Browser and diagnostic programs

| Program | Use | TexElec native journal |
| --- | --- | --- |
| `GOPHER.PRG` | Browse Gopher sites and inspect or retry the last page request. | `GOPHER.LOG` |
| `GDIAG.PRG` | Run Gopher transfer diagnostics, including public tests when no local fixture is available. | `GDIAG.LOG` |
| `GCOMPARE.PRG` | Compare four raw TCP cases. Native TexElec adds five ZiModem `AT&G` checks. Enter the fixture address when `FIXTURE.CFG` is absent or invalid. | `COMPARE.LOG` |
| `GTIMING.PRG` | Run twelve passes covering immediate and delayed sends and closes. | `TIMING.LOG` |

## Reproduce an incomplete response

1. Start the launcher’s Gopher listener and note its IP and port. For a physical X16, select a LAN address reachable from the card. With the standalone Perl fixture, run `perl gopher_diag_fixture.pl --bind <address> --port 0` beside its matching `fixture.json` and use the endpoint it prints.
2. Start `GOPHER.PRG`. Enter the listener’s address and port at the separate prompts, then enter `/lab` as the selector.
3. Open **Replay the short response**. The fixture sends 4,476 bytes without the final dot. The browser restores the menu, keeps the selected link, and shows a magenta error. If the first page you open is incomplete, the browser can display it as a partial page. A completed response that exceeds the display limit gets a preview-limit message.
4. Press **D**. Use the arrow keys and Enter to open **Technical details** or **Save report to GOPHER.LOG**. The report shows `/cut` as the attempted selector and `/lab` as the displayed selector. Press Esc to return to the same link. Use **Retry request** in Diagnostics or **R** from the browser to retry.
5. Choose **Open the full response** to compare. In X16 For All Time, use **History → Open run folder** to retrieve the log. On physical hardware, retrieve it from the SD directory used for the run.

The browser automatically logs unsuccessful page requests and can append the full report from Diagnostics. If using an existing log, decline overwrite to keep the earlier sessions. The emulator checks cover recovery, retry, report saving, and the preview limit. The refreshed interface’s physical 8 MHz check is pending.

## Prog8 source and builds

The browser entry point is `examples/gopher.p8`. The three diagnostic utilities share `examples/gopher_diag.p8`, with mode 0 for GDIAG, 1 for GCOMPARE, and 2 for GTIMING. Imported modules live in `examples/`. The Prog8 bindings live in `prog8/x16net.p8` and the 65C02 library source is `src/x16net.asm`.

For the standalone build, use the `source/` directory in the Gopher ZIP or check out [x16net v0.2.1](https://github.com/retrodores/x16net/tree/v0.2.1). With Prog8, 64tass, and Python installed, run `make gopher-kit` from that directory. The target builds all three browsers and all supported builds of GDIAG, GCOMPARE, GTIMING and SPROBE, along with the two network libraries.


## Diagnostic source map

| Program | Canonical source |
| --- | --- |
| `GDIAG.PRG`, `GCOMPARE.PRG`, `GTIMING.PRG` | Three build modes of [x16net `examples/gopher_diag.p8`](https://github.com/retrodores/x16net/blob/v0.2.1/examples/gopher_diag.p8) |
| `SPROBE.PRG` | [x16net `examples/socket_probe.p8`](https://github.com/retrodores/x16net/blob/v0.2.1/examples/socket_probe.p8) |
| `TPROBE.PRG`, `CPROBE.PRG` | Two builds of [X16 For All Time `Scripts/GopherProbe/probe.asm`](https://github.com/retrodores/x16-for-all-time/blob/084eb910430c24ba56ce00ba90d55f354c786bd6/Scripts/GopherProbe/probe.asm) |

Start, export, and retrieve logs from the launcher’s **Servers**, **Bundled
programs**, and **History** pages. Each kit’s `source.json` records its exact
build inputs and SHA-256 hashes. [X16 For All Time source](https://github.com/retrodores/x16-for-all-time) · [Launcher kit manifests](https://github.com/retrodores/x16-for-all-time/tree/v1.0.11/DiagnosticKits)
