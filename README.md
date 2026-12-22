# Digital Forensic Acquisition and Integrity Verification

**Student / Examiner:** Redeemer Kekeli 
**Course / Module:** Digital Forensics  
**Date of Acquisition:** 22 December 2026  
**Forensic Tool:** Exterro® FTK® Imager 8.3.1.6  

---

## Acquisition Metadata

| Item | Details |
| :--- | :--- |
| **Case Number** | Forensic Image-001 |
| **Evidence Number** | Image-001 |
| **Examiner** | Redeemer Kekeli Yao Axame |
| **Source Device** | `\\.\PHYSICALDRIVE2` — Generic Flash Disk USB Device |
| **Interface** | USB (Removable: True) |
| **Source Data Size** | 1,901 MB |
| **Sector Count** | 3,893,248 sectors |
| **Bytes per Sector** | 512 bytes |
| **Drive Geometry** | 242 Cylinders × 255 Tracks × 63 Sectors |
| **Image Format** | E01 (EnCase Evidence File) |
| **Image File** | `E:\Flashdrive Forensic Image.E01` |
| **Compression** | Level 6 (lossless) |
| **Encryption** | None |
| **Workstation** | GAL1LE0 — Windows 11 Pro (Build 26300), Intel Core i5-8250U @ 1.60 GHz, 16 GB RAM |

---

## Task 1 & 2: Practical Forensic Imaging Using FTK Imager

### 1. Identifying and Selecting the Source Storage Device

In FTK Imager 8.3.1.6, I opened **File → Create Disk Image** and selected **Physical Drive** as the source evidence type. Selecting *Physical Drive* rather than *Logical Drive* ensures a bit-by-bit acquisition of the entire device, preserving deleted files, unallocated space, slack space, and partition structures.

I then selected the authorised removable USB device:

* **Device Path:** `\\.\PHYSICALDRIVE2`
* **Drive Model:** Generic Flash Disk USB Device
* **Drive Interface:** USB
* **Removable:** True
* **Sector Count:** 3,893,248
* **Source Data Size:** 1,901 MB

![Figure 1: FTK Imager File menu — selecting "Create Disk Image…"](images/figure1.png)  
*Figure 1: FTK Imager File menu — selecting “Create Disk Image…”*

![Figure 2: Select Source — choosing "Physical Drive"](images/figure2.png)  
*Figure 2: Select Source — choosing “Physical Drive”*

![Figure 3: Select Drive — selecting \\.\PHYSICALDRIVE2 - Generic Flash Disk USB Device [1GB USB]](images/figure3.png)  
*Figure 3: Select Drive — selecting `\\.\PHYSICALDRIVE2` - Generic Flash Disk USB Device [1GB USB]*

---

### 2. Selecting an Appropriate Forensic Image Format

I selected the **E01 (EnCase Evidence File)** format rather than Raw (dd), SMART, or AFF. E01 was chosen because it:

* Embeds acquisition metadata (case number, evidence number, examiner, timestamps, and hash values) inside the image file;
* Supports lossless compression (set to level 6) while preserving bit-level integrity;
* Stores verification hashes and supports court-admissible integrity checks;
* Allows segmentation (fragment size 8000 MB; the image remained a single segment because source size was 1,901 MB).

![Figure 4: Select Image Type — selecting E01 format](images/figure4.png)  
*Figure 4: Select Image Type — selecting E01 format*

---

### 3. Enabling Hash Calculation and Verification

In the *Create Image* window, I enabled **“Verify images after they are created.”** This causes FTK Imager to calculate MD5 and SHA-1 hashes of the source during acquisition and then independently re-read the resulting `.E01` image to confirm that the stored and computed hashes match.

I completed the **Evidence Item Information** fields as follows:

| Field | Value |
| :--- | :--- |
| **Case Number** | Forensic Image-001 |
| **Evidence Number** | Image-001 |
| **Unique Description** | Nil |
| **Examiner** | Redeemer Kekeli Yao Axame |
| **Notes** | Nil |

![Figure 5: Create Image window — "Verify images after they are created" enabled](images/figure5.png)  
*Figure 5: Create Image window — “Verify images after they are created” enabled*

![Figure 6: Evidence Item Information — case, evidence number, and examiner details](images/figure6.png)  
*Figure 6: Evidence Item Information — case, evidence number, and examiner details*

---

### 4. Selecting a Suitable Destination

I saved the forensic image to a separate destination drive (`E:\`) to avoid writing to the source USB device and to prevent accidental overwriting:

* **Image Destination Folder:** `E:\`
* **Image Filename:** `Flashdrive Forensic Image`
* **Image Fragment Size:** 8000 MB
* **Compression:** 6 (0 = None, 1 = Fastest, 9 = Smallest)
* **AD Encryption:** Unchecked
* **Resulting Segment:** `E:\Flashdrive Forensic Image.E01`

![Figure 7: Select Image Destination — filename, path, compression, and fragment size](images/figure7.png)  
*Figure 7: Select Image Destination — filename, path, compression, and fragment size*

---

### 5. Completing the Imaging and Verification Process

The acquisition completed successfully. According to the FTK Imager acquisition report (`Flashdrive Forensic Image.E01.txt`):

| Stage | Timestamp (UTC) | Duration |
| :--- | :--- | :--- |
| **Acquisition started** | Tue Dec 22 15:36:57 2026 | — |
| **Acquisition finished** | Tue Dec 22 15:38:31 2026 | 1 min 34 sec |
| **Verification started** | Tue Dec 22 15:38:31 2026 | — |
| **Verification finished** | Tue Dec 22 15:38:40 2026 | 9 sec |

The image file created was:

* **Segment List:** `E:\Flashdrive Forensic Image.E01`
* **Bad Blocks:** None found

![Figure 8: Creating Image — acquisition in progress](images/figure8.png)  
*Figure 8: Creating Image — acquisition in progress*

![Figure 9: Drive/Image Verify Results — MD5 hash match and sector count](images/figure9.png)  
*Figure 9: Drive/Image Verify Results — MD5 hash match and sector count*

![Figure 10: Drive/Image Verify Results (scrolled) — SHA-1 hash match and "No bad blocks found in image"](images/figure10.png)  
*Figure 10: Drive/Image Verify Results (scrolled) — SHA-1 hash match and “No bad blocks found in image”*

---

## Task 3: Hash Verification and Evidence Integrity

### Documented Hash Values

| Evidence | MD5 Hash | SHA-1 Hash |
| :--- | :--- | :--- |
| **Original Source Device (`\\.\PHYSICALDRIVE2`)** | `101d486b70e3e9391e726db8b510627d` | `7f57286f4c3e482bbc7eaff1e5c961f56f2eaf94` |
| **Forensic Image (`Flashdrive Forensic Image.E01`)** | `101d486b70e3e9391e726db8b510627d` | `7f57286f4c3e482bbc7eaff1e5c961f56f2eaf94` |

### Verification Results from FTK Imager

| Hash Type | Hash Category | Value | Status |
| :--- | :--- | :--- | :--- |
| **MD5** | Computed hash | `101d486b70e3e9391e726db8b510627d` | Verified |
| **MD5** | Stored verification hash | `101d486b70e3e9391e726db8b510627d` | Verified |
| **MD5** | Report hash | `101d486b70e3e9391e726db8b510627d` | Verified |
| **SHA-1** | Computed hash | `7f57286f4c3e482bbc7eaff1e5c961f56f2eaf94` | Verified |
| **SHA-1** | Stored verification hash | `7f57286f4c3e482bbc7eaff1e5c961f56f2eaf94` | Verified |
| **SHA-1** | Report hash | `7f57286f4c3e482bbc7eaff1e5c961f56f2eaf94` | Verified |

* **Bad Blocks in Image:** No bad blocks found
* **Overall Verify Result:** Match

### Comparison and Explanation

The MD5 and SHA-1 values calculated from the original source USB device are identical to the values stored inside the forensic image and recorded in the acquisition report. FTK Imager marked all six verification fields as “verified”, and the overall verification result is “Match.”

A cryptographic hash acts as a unique digital fingerprint of the entire bitstream. If even one bit on the 3,893,248 sectors had changed during acquisition—through read error, accidental write, or hardware fault—the hashes would not match. The fact that both MD5 and SHA-1 match exactly across computed, stored, and report values confirms that:

* The forensic image is a bit-for-bit accurate copy of the original USB drive;
* The source evidence was not modified during acquisition or verification;
* No bad sectors were encountered, meaning the device was fully readable;
* The image is forensically sound and can be used as an exact substitute for the original device during analysis and court presentation.

---

## Task 4: Importance of Forensic Copies

Digital forensic investigators work with forensic copies (images) rather than original evidence for four core reasons:

### 1. Evidence Integrity
Examining an original device directly can alter it. Simply mounting a filesystem updates access timestamps, opening files changes metadata, and booting a system writes logs or temporary files. By acquiring a write-protected, bit-by-bit image and verifying it with cryptographic hashes, investigators demonstrate that the evidence has not been altered and preserve its integrity from acquisition through analysis.

### 2. Preservation of the Original Evidence
Original devices are fragile. USB drives, hard disks, and mobile phones can suffer physical failure, bad sectors, electrostatic damage, or loss during transport. The original exhibit is therefore sealed and stored securely as the master copy, while all analysis is conducted on verified working images. If a working copy becomes corrupted, a fresh copy can be regenerated from the preserved original.

### 3. Repeatability of Examinations
A forensic image is an exact replica, so any examiner using any validated tool can re-mount the same E01 file and reproduce the analysis. This repeatability is essential for peer review, quality assurance, and independent verification by opposing experts. If the defence wishes to test the findings, they can verify the hash and re-examine the same image without disturbing the original evidence.

### 4. Maintaining Evidential Value and Admissibility
Courts require proof that the digital evidence presented is the same evidence that was seized and that it has not been tampered with. The chain of custody, combined with matching hash values between the source device and the forensic image, provides this assurance. Using verified forensic copies preserves the evidential value of the original exhibit and supports admissibility under cross-examination.

---

## Appendix A: FTK Imager Acquisition Report Summary

The full report (`Flashdrive Forensic Image.E01.txt`) records the following key data:

* **Tool:** Exterro® FTK® Imager 8.3.1.6
* **Case Number:** Forensic Image-001
* **Evidence Number:** Image-001
* **Examiner:** Redeemer Kekeli
* **Computer Name:** GAL1LE0
* **Source Type:** Physical
* **Drive Model:** Generic Flash Disk USB Device
* **Interface:** USB (Removable: True)
* **Sector Count:** 3,893,248
* **Bytes per Sector:** 512
* **Source Data Size:** 1,901 MB
* **MD5 Hash:** `101d486b70e3e9391e726db8b510627d` — Verified
* **SHA-1 Hash:** `7f57286f4c3e482bbc7eaff1e5c961f56f2eaf94` — Verified
* **Bad Blocks:** None found
* **Image File:** `E:\Flashdrive Forensic Image.E01`
