# m57-patents-forensics-audit #

## Internal Policy and Insider Activity Audit – The Charlie Files ##
-------------------------------------------------------------------
### This is a post-incident digital forensics and compliance audit examining workstation and USB disk images (`charlie-2009-12-11.E01` and `charlie-work-usb-2009-12-11.E01`) from the 2009 M57-Patents scenario. The focus of this investigation is policy-driven detective work, acceptable use compliance, and intellectual property protection rather than incident response. This repository includes a full forensic audit report featuring hash verification, artifact screenshots, an event timeline, investigative Q&A, and policy remediation recommendations. ###
-------------------------------------------------------------------
### Objective ###
### Evaluate employee workstation activity on host M57-CHARLIE (Windows XP SP3) to identify potential policy violations, unauthorized software usage, anti-forensic behavior, and improper handling of confidential client research. ###
-------------------------------------------------------------------
### Tools and Methodology ###
- **FTK Imager:** Verified MD5 and SHA1 hashes and checked for bad blocks to confirm disk image integrity and maintain chain of custody.
- **Autopsy (v4.23.1):** Parsed file systems, USB registry artifacts, Thunderbird email databases, browser search history, EXIF metadata, and raw hexadecimal data.
-------------------------------------------------------------------
### Summary of Findings ###
- Exfiltration and sale of confidential client research (Nitroba) to an external competitor (`project2400.com`) using steganography (Invisible Secrets 2.1) embedded inside image attachments.
- Direct blackmail attempt against an external contact (`andy@swexpert.com`) involving prior-art patent documents stored in a password-protected archive on a company USB drive, with the password hidden in image hex data.
- Installation of unauthorized steganography software, personal correspondence on company email, and explicit instructions to delete incriminating messages.
-------------------------------------------------------------------
### Dataset Attribution ###
Disk images analyzed in this project are sourced from the 2009 M57-Patents Scenario provided by Digital Corpora.
