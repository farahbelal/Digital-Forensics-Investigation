# Digital Forensics — Investigation Summary

## Executive summary

This coursework documents two distinct forensic exercises: analysis of a Windows 7 SP1 x86 memory image using Volatility, and analysis of a separate Windows registry acquisition using FTK Imager and a registry viewer. The original 14-page report contains screenshots of selected outputs. This public summary omits identifying details and treats all findings as reported rather than independently validated.

## Investigation A — Memory

**Integrity:** The report records an MD5 value of `d2d6369341982e59b2bf0c77e4a0d820`, said to match the assignment reference. Without the original image, this cannot be independently checked.

**Platform:** The Volatility screenshot reports `win7sp1`, an x86 Windows build, and `Is64Bit: False`.

**Timestamp:** The image reports system time `2018-09-30 09:47:54+00:00`. This is not independently verified as the exact acquisition time.

**User and process artifacts:** The report identifies a user profile and two Notepad instances (PIDs 3432 and 3736). It associates them with `vip.txt` and `evilscript.py`. The report does not provide extracted file content, so no conclusions about the contents or intent can be made. PID 5300 is inconsistently labeled in the report and requires re-investigation.

**Acquisition clue:** `DumpIt.exe` appears in a process screenshot; the tool and version should be verified against acquisition notes.

## Investigation B — Registry

**Acquisition:** The report documents obtaining registry files using FTK Imager.

**SYSTEM:** It reports local network settings, a laptop hardware profile, a shutdown timestamp and one observed Lexar USB storage record.

**SOFTWARE:** It reports a Windows product name, build 26100, installation date, and 61 installed software entries. The product name/build combination requires validation; the published summary does not reproduce the owner's identity.

**SAM:** It reports five account records and selected password-set timestamps. Built-in and service accounts should be distinguished from ordinary interactive user accounts.

## Limitations and next steps

The underlying memory image, registry hives, and extracted suspect files were not provided. Reproduce key results from source evidence, reconcile PID 5300, validate Windows version and timezones, and redact personal information before publishing any additional evidence.

## Conclusion

The exercise demonstrates forensic workflow familiarity: hash verification, OS and process profiling, file-reference investigation, registry acquisition and artifact interpretation. The documentation is a useful coursework case study, but it should not be described as a fully independently validated investigation.
