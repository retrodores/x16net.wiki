# X16 Gopher and diagnostics

**Released kit.** x16net v0.1.4 contains the TexElec Gopher browser and three diagnostic programs. The ZIP includes their buildable sources, matching library, fixture manifest, and standalone fixture servers. X16 For All Time v1.0.10 also bundles the TexElec browser. For emulation, enable **Serial Card** with the R49 overlay. On hardware, keep the PRGs and matching `x16net.bin` in the same SD directory and connect the card’s ZiModem to Wi-Fi. [Standalone v0.1.4 Gopher ZIP](https://github.com/retrodores/x16net/releases/download/v0.1.4/x16net-gopher-0.1.4.zip) · [X16 For All Time v1.0.10](https://github.com/retrodores/x16-for-all-time/releases/tag/v1.0.10)

**Three-browser draft.** All three builds share the x16net browser UI, Gopher protocol code, and Diagnostics menu. The portable build uses the same PRG on either card. Local R49 emulator checks passed for all four card and access-method combinations. Windows installed-kit hashes and SD export verified. An intermittent delayed-response failure in the Windows portable probe remains open, and physical-card validation is pending. [x16net development source](https://github.com/retrodores/x16net/tree/native-calypso-gopher) · [X16 For All Time draft kits](https://github.com/retrodores/x16-for-all-time/tree/three-x16net-gophers/DiagnosticKits) · [Windows CI evidence](https://github.com/retrodores/x16-for-all-time/actions/runs/47616551474)

| Build | Runtime files | Prog8 build command |
| --- | --- | --- |
| TexElec native | `GOPHER.PRG`, `x16net.bin` | `make examples` |
| Calypso native | `GOPHER.PRG`, stock release-9 `NET.BIN` | `make calypso-gopher` |
| Portable sockets | `GOPHER.PRG`, `sockets.bin`, and `x16net.bin` or `NET.BIN` for the chosen card | `make portable-gopher` |

The draft uses R49 [Serial/Network overlay 0.3.0](https://github.com/oodler577/x16-emulator/releases/tag/serial-network-v0.3.0), with `-serialcard` for TexElec and `-calypsocard` for Calypso. Portable runs select the card with ASCII `T` or `C` in `CARD.CFG`. The native Calypso build calls the vendored Gillham bindings directly. The x16net vendoring directory records upstream revisions, licenses, and driver source. [Third-party files and credits](https://github.com/retrodores/x16net/tree/native-calypso-gopher/third_party) · [Gillham’s original browser and bindings](https://github.com/gillham/X16/tree/5c159183c57444e2a54ebb270f2736937133dd45/gopher) · [Calypso driver source](https://codeberg.org/smrobtzz/x16-esp-fw/src/tag/9)

## Released TexElec programs

| Program | Use | Output |
| --- | --- | --- |
| `GOPHER.PRG` | Browse Gopher sites and inspect or retry the last page request. | `GOPHER.LOG` |
| `GDIAG.PRG` | Run Gopher transfer diagnostics, including public tests when no local fixture is available. | `GDIAG.LOG` |
| `GCOMPARE.PRG` | Compare raw TCP and ZiModem `AT&G` against the same fixture. Enter the fixture address when `FIXTURE.CFG` is absent or invalid. | `COMPARE.LOG` |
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

For the standalone build, use the `source/` directory in the Gopher ZIP or check out [x16net v0.1.4](https://github.com/retrodores/x16net/tree/v0.1.4). With Prog8, 64tass, and Python installed, run `make gopher-kit` from that directory. For the exact binaries shipped with launcher v1.0.10, use the x16net revision and patches in the [launcher kit manifest](https://github.com/retrodores/x16-for-all-time/blob/v1.0.10/DiagnosticKits/Gopher/source.json).


## Draft diagnostic source map

| Program | Canonical source |
| --- | --- |
| `GDIAG.PRG`, `GCOMPARE.PRG`, `GTIMING.PRG` | Three build modes of [x16net `examples/gopher_diag.p8`](https://github.com/retrodores/x16net/blob/fe4e9e491bdec6149018edcfdc8d649bcc379f1c/examples/gopher_diag.p8) |
| `SPROBE.PRG` | [x16net `examples/socket_probe.p8`](https://github.com/retrodores/x16net/blob/fe4e9e491bdec6149018edcfdc8d649bcc379f1c/examples/socket_probe.p8) |
| `TPROBE.PRG`, `CPROBE.PRG` | Two builds of [X16 For All Time `Scripts/GopherProbe/probe.asm`](https://github.com/retrodores/x16-for-all-time/blob/084eb910430c24ba56ce00ba90d55f354c786bd6/Scripts/GopherProbe/probe.asm) |

Start, export, and retrieve logs from the launcher’s **Servers**, **Bundled
programs**, and **History** pages. Each kit’s `source.json` records its exact
build inputs and SHA-256 hashes. [X16 For All Time source](https://github.com/retrodores/x16-for-all-time) · [Draft kit manifests](https://github.com/retrodores/x16-for-all-time/tree/three-x16net-gophers/DiagnosticKits)
