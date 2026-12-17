# CFReDS Data Leakage Investigation

**Sergio Alejandro Perez | Digital Forensics & Incident Response (DFIR)**

## Overview

This portfolio project documents a forensic investigation of the NIST Computer Forensic Reference Data Sets (CFReDS) 2015 Data Leakage scenario. The examination focused on a simulated insider data-leakage incident involving Company OOO and the user account associated with Iaman Informant.

The objective was to determine whether confidential project documents were potentially transferred to removable storage, identify indications of file concealment or deletion, correlate artifacts across forensic images, and reconstruct relevant user activity.

## Project highlights

| Indicator | Result |
| --- | --- |
| Evidence entries documented | 20 |
| Files of interest recovered from RM#2 | 17 |
| Recovered files with MD5 and SHA-256 values recorded | 17 |
| Supporting screenshots | 76 |
| Principal dates of interest | March 23–24, 2015 |
| Direct file transfer verified by hash comparison | No |

## Tools

- **Autopsy** — forensic image examination, keyword searches, deleted-file recovery, file metadata, hexadecimal signatures, extracted text, and Windows artifact analysis.
- **Windows PowerShell** — generation of MD5 and SHA-256 hashes for extracted files.
- **Microsoft Excel** — evidence correlation, documentation of timestamps, paths, hash values, and screenshot references.

## Investigation methodology

1. **Examine evidence images:** Review the Windows workstation image and RM#2 removable-storage image for relevant allocated and unallocated artifacts.
2. **Discover and recover files:** Search for confidential filenames and investigate the removable image's orphaned-file directories for deleted and disguised documents.
3. **Identify file types:** Compare extensions against MIME types, file signatures, metadata, and extracted content to identify mismatches.
4. **Correlate cross-device evidence:** Compare filenames, artifact paths, timestamps, document content, and available hashes. Record MD5 and SHA-256 values of the 17 extracted files and distinguish confirmed observations from inferred relationships.
5. **Analyze Windows artifacts:** Examine Recent Documents and Office LNK files, SYSTEM registry USB records, SetupAPI installation logs, ShellBags in UsrClass.dat, the NTFS change journal ($UsnJrnl:$J), and Syscache.hve slack space.
6. **Reconstruct activity:** Build a chronological timeline using available artifact timestamps and assess the associations between the investigated account, confidential directories, and removable storage.
7. **Report findings:** Document the evidence, supporting screenshots, attribution assessment, and investigative limitations.

## Selected findings

| Evidence ID | RM#2 filename | Forensic observation |
| --- | --- | --- |
| E-004 | `landscape.png` | File content and metadata indicate a Word document associated with a confidential proposal rather than a PNG image. |
| E-005 | `winter_storm.amr` | MIME type and hexadecimal signature indicate a PowerPoint presentation; extracted text supports a relationship with the Revised Points document. |
| E-006 | `winter_whether_advisory.zip` | Metadata identifies a Detailed Design PowerPoint document; a Windows Recent shortcut referencing the disguised filename supports correlation with the informant profile. |

Additional Registry and SetupAPI artifacts identified two USB devices associated with the investigated workstation. ShellBag records documented confidential directory references, while Recent Document shortcuts and NTFS journal references provided additional context for document activity.

Taken together, the evidence supports the possibility that confidential documents were moved to removable storage and subsequently disguised or deleted. The findings associate relevant activity with the investigated Windows profile but do not independently establish who performed each action.

## Repository contents

| Deliverable | Description |
| --- | --- |
| [Final forensic report](Final_Forensic_Report.pdf) | Executive summary, investigation methodology, artifact discovery, evidence correlation, attribution, timeline, and conclusions. |
| [Evidence correlation table](Evidence_Correlation_Table.xlsx) | Twenty evidence entries with source paths, available hashes, timestamps, findings, and screenshot references. |
| [Attribution analysis](Attribution_Analysis_Report.docx) | User-profile associations, Registry and USB artifacts, confidential file references, and limitations. |
| [User activity timeline](User_Activity_Timeline.pdf) | Chronological reconstruction of relevant artifact timestamps and supporting evidence. |
| [Evidence screenshots](Evidence_Screenshots.pdf) | Seventy-six numbered screenshots documenting forensic observations. |

Start with the final report, then consult the evidence correlation table and screenshots to trace individual findings.

## Investigative limitations

- Original workstation-side document hashes were not available for direct comparison with the recovered files. Hash values recorded for extracted files document their integrity; they do not prove a transfer.
- Specific authentication sessions, USB removal times, and application execution times were not independently verified.
- Artifact timestamps represent recorded file or Registry properties and are not necessarily the exact time of the underlying user action. The time zone of the embedded SetupAPI installation timestamp was not independently verified.
- Attribution is based on corroborating artifacts associated with the user profile, not conclusive proof of a human actor's intent or actions.
- Further examination of original documents, authentication records, and endpoint monitoring logs would strengthen the conclusions.

## Skills demonstrated

Digital forensics · Windows artifact analysis · Data leakage investigation · Deleted-file recovery · File signature analysis · Evidence integrity and hashing · Cross-device correlation · Timeline reconstruction · Technical reporting

## Dataset and publication note

Source scenario: NIST CFReDS 2015 Data Leakage reference dataset, a simulated forensic training case. The repository contains the author's investigative documentation only; original forensic disk images and extracted files are not included.

This is a portfolio copy of the original investigation. Academic identifiers and an unrelated third-party contact block in screenshot 40 have been removed. Case-specific evidence identifiers, filenames, hashes, timestamps, and investigative limitations are retained. Some screenshots display historical source documents from the training dataset; these are not presented as original work by the investigator.
