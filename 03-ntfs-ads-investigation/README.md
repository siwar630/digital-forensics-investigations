# NTFS Alternate Data Streams (ADS) Investigation

## Overview

This lab investigates Alternate Data Streams (ADS) in the NTFS file system.

It demonstrates how named data streams can be attached to regular files and how Windows uses the `Zone.Identifier` stream to store information about downloaded files.

## Objectives

- Understand NTFS Alternate Data Streams.
- Create and identify a manually added ADS.
- Enumerate file streams using Windows tools.
- Examine the `Zone.Identifier` stream.
- Investigate download provenance metadata.
- Compare file hashes and understand their limitations.

## Case Studies

### 1. Manually Created ADS

- Created a normal text file.
- Added a named alternate data stream.
- Compared the output of `dir` and `dir /r`.
- Examined the stream content using Notepad and PowerShell.
- Calculated the SHA-256 hash of the main file stream.

### 2. Downloaded 7-Zip Installer

- Enumerated the streams of a downloaded executable.
- Identified the `Zone.Identifier` stream.
- Examined `ZoneId`, `ReferrerUrl`, and `HostUrl`.
- Calculated the executable's SHA-256 hash.

## Tools

- Windows Command Prompt
- Windows PowerShell
- Notepad
- `Get-Item`
- `Get-Content`
- `Get-FileHash`
- `dir /r`

## Key Concepts

- NTFS
- Alternate Data Streams
- Zone.Identifier
- Mark of the Web
- File Provenance
- SHA-256
- Digital Forensics


