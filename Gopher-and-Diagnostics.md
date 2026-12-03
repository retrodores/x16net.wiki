# X16 Gopher and diagnostics

The refreshed Gopher kit is available as the [standalone x16net 0.1.4 Gopher ZIP](https://github.com/retrodores/x16net/releases/download/v0.1.4/x16net-gopher-0.1.4.zip) and ships in [X16 For All Time v1.0.10](https://github.com/retrodores/x16-for-all-time/releases/tag/v1.0.10). In the launcher, open **Servers** to start the Gopher fixture and run a bundled program. Use the R49 Serial/Network overlay with **Serial Card** enabled for emulation. On a physical Commander X16, copy the PRGs and their matching `x16net.bin` to the same SD directory. Use a TexElec Serial & ESP32 Network Card with ZiModem connected to Wi-Fi.

Both kits include the matching library, fixture manifest, and standalone fixture servers. The v0.1.4 ZIP also includes a buildable source tree for all four programs. See the [bundled kit and its source manifest](https://github.com/retrodores/x16-for-all-time/tree/v1.0.10/DiagnosticKits/Gopher).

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
