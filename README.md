# Digital Forensics Investigation — Memory & Windows Registry

Academic forensic analysis of a **Windows 7 SP1 x86 memory image** and a **separate Windows registry acquisition**. The two evidence sources refer to different systems and are not presented as a single incident.

## Scope

**Memory analysis (Volatility):** reported MD5 integrity check; operating-system identification; process enumeration; user activity; inspection of two Notepad processes and files associated with them; and an acquisition-tool clue (`DumpIt.exe`).

**Registry analysis (FTK Imager and registry viewer):** acquisition of SYSTEM, SOFTWARE, and SAM hives; hardware/network settings; shutdown timestamp; USB history; installed applications; and local accounts.

## Selected findings

| Evidence | Reported observation | Verification status |
|---|---|---|
| Memory hash | MD5 `d2d6369341982e59b2bf0c77e4a0d820` | Report states match; source image unavailable for independent hashing |
| Memory OS | Windows 7 SP1, x86; `Is64Bit: False` | Supported by documented Volatility output; indicates OS/image architecture, not necessarily physical CPU capability |
| Memory timestamp | 2018-09-30 09:47:54 UTC | Reported system time, **not proof of exact acquisition time** |
| Processes | PID 3432 and 3736: Notepad; PID 5300: reported Explorer | PID 5300 needs rechecking: screenshot under acquisition-tool question shows `DumpIt.exe` at PID 5300 |
| Opened files | `vip.txt` and `evilscript.py` under a user Desktop | Paths reported; extracted file contents not provided |
| Acquisition utility | `DumpIt.exe` appears in process evidence | Presence suggests tool; executable identity and acquisition provenance not independently established |
| Registry hives | SYSTEM, SOFTWARE, SAM | Separate computer; report includes hardware, software and user-account findings |

## Methodology

1. Record evidence source, acquisition context and hashes.
2. Use Volatility to identify memory profile and enumerate processes.
3. Correlate process command lines and file references with supporting artifacts.
4. Acquire registry hives with FTK Imager; inspect SYSTEM, SOFTWARE and SAM.
5. Document findings, timestamps, limitations and reproducible commands.

## Repository contents

- `docs/technical-review.md` — discrepancies, corrections and limitations.
- `docs/investigation-report.md` — public-safe, evidence-qualified investigation summary.
- `evidence/README.md` — evidence collection checklist and privacy guidance.

**Not included:** original memory image, raw registry hives, user-identifying screenshots or recovered files. These were not supplied as separate verified artifacts and may contain sensitive data.

## Tools and concepts

Volatility 3, Windows memory forensics, process analysis, FTK Imager, Windows registry hives, MD5 verification, forensic documentation.

## Reproducibility

The original report includes screenshots of tool outputs, but the underlying evidence files and full command history are not available in this repository. Findings are therefore **reported observations, not independently reproduced results**.

## Ethical use

For academic and authorized forensic analysis only. Avoid uploading raw personal data, credentials, private registry hives or memory dumps to public repositories.
