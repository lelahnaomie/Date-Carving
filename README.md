# WADF202 Lab 3: Data Carving with xxd, Binwalk and Scalpel

Hands-on data carving work completed on Kali Linux in VirtualBox as part of the WADF202 Practical Laboratories course at ICDFA. Every step is documented with the commands used, hash values, screenshots and a written report, so that another examiner can repeat the work.

**Author:** Lelah Nde Ide Naomie

## Goal

Recover and identify file content when file system metadata is missing, damaged or unreliable. The lab covers reading raw bytes and file signatures, reading data units with The Sleuth Kit, finding an embedded file with Binwalk, and carving deleted files from a USB image with Scalpel. Every recovered item is checked with cryptographic hashes.

## Environment and tools

Kali Linux in Oracle VirtualBox. Tools: `xxd`, `strings`, The Sleuth Kit 4.15.0, Binwalk 2.4.3, Scalpel 1.60, 7-Zip 26.06, and GNU `md5sum`, `sha1sum` and `sha256sum`.

## Evidence

Authorised training evidence only. No real case data was used. The files are not stored in this repository because they belong to the course material; hash them after download and compare with the table below.

| File | Size (bytes) | MD5 |
| --- | --- | --- |
| `Ch01InChap01.dd` | 1,474,560 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| `J_ub_law.jpg` | 1,692,150 | `83a360ac7f7e0ca318e5bfe39f95f137` |
| `120M.7z` | 36,720,470 | `dfe7b5424e54cd1bf50d5df47aceeb3c` |

SHA-256 values:

- `Ch01InChap01.dd`: `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122`
- `J_ub_law.jpg`: `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468`
- `120M.7z`: `2d2a3d93c9ec65bcad9f89c9894429ea72caa8add07726a3b96ec9a6ab6a58ce`

The originals were made read-only (`chmod a-w *`) after hashing, and all analysis used read-only access.

## Method and results

### Part A: file signatures and hex round trip (`J_ub_law.jpg`)

- The file starts with `ff d8 ff e1` (Start of Image, then the Exif segment) and ends with `ff d9` (End of Image).
- A plain hex dump (`xxd -p`) was joined into one line (`tr -d '\n'`) so signatures are not split by line breaks. The header is at character 0 and the last footer at character 3,384,296, which is byte 1,692,148 (file size minus 2).
- `xxd -r -p` rebuilt the image. The MD5 and SHA-256 of the rebuilt file are identical to the original.

### Part B: metadata-like content

Found with `strings` and a hex view: NIKON CORPORATION and NIKON D4, Adobe Photoshop 21.1 (Macintosh), the name HOWARD KORN, dates 2013:10:08 18:56:21 and 2020:08:20 10:20:05, and a lens of 17.0-35.0 mm f/2.8. A text string stored with two bytes per character ("2013, campus, Merrick School of Business") appears only in the hex view. GPS data and a phone model were not found (a search returned 0 matches).

### Part C: The Sleuth Kit on `Ch01InChap01.dd`

- Raw image of 1,474,560 bytes, 2,880 sectors of 512 bytes. `mmls` prints nothing because a floppy image has no partition table.
- FAT12 file system: FAT 0 at sectors 1 to 9, FAT 1 at 10 to 18, root directory at 19 to 32, cluster area from 33.
- Deleted entries: `Billing Letter.doc` (inode 8), `confirmation.txt` (11), `letter1.txt` (15), `Regrets.doc` (17). Inode 8 occupies sectors 237 to 283 (47 sectors, 24,064 bytes). Inodes 8 and 11 were recovered with `icat` and hashed.
- Sector 33 (`blkcat`) starts with `Standard Jet DB`, the text that identifies a Microsoft Jet (.mdb) database.

### Part E: preparing the USB image (`120M.7z`)

- The extracted image `usb_fat_carving.001` is 124,780,544 bytes. Its MD5 `ba4a1d0ba49f4a6667b00a3b3e85e604` and SHA-1 `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` match the acquisition record that comes with the archive.
- `mmls` shows a FAT16 partition (0x0e) starting at sector **128**, so all Sleuth Kit commands use `-o 128`.

### Part D: Binwalk on `File_carving.docx`

The deleted `File_carving.docx` (inode 714) was recovered from the USB image with `icat`. Binwalk found a stored (uncompressed) image at offset 3882. The image data starts at 3882 + 52 (ZIP local header) = 3934 and is 85,046 bytes long.

```bash
icat -o 128 usb_fat_carving.001 714 > File_carving.docx
binwalk File_carving.docx
dd if=File_carving.docx skip=3934 of=cat_again.jpg count=85046 bs=1
md5sum cat_again.jpg        # 597cef9fa6bab3b73312e8e274364b04
binwalk -e File_carving.docx
```

`binwalk -e` printed a "failed to extract" warning for one signature, but it still extracted the ZIP content, and the image extracted this way has the same MD5 as the hand-carved one.

### Part F: Scalpel on the USB image

The two `jpg` rules in a local copy of `scalpel.conf` were enabled and the image was carved twice.

```bash
cp /etc/scalpel/scalpel.conf .
sed -i -E '/^#\s*jpg/ s/^#\s*//' scalpel.conf
scalpel -c scalpel.conf -o out_default ../usb/usb_fat_carving.001

sed -i -E '/^jpg/ s/\s+REVERSE\s*$//' scalpel.conf
scalpel -c scalpel.conf -o out_fixed ../usb/usb_fat_carving.001
```

| Run | Files carved | Result |
| --- | --- | --- |
| Default (`REVERSE`) | 17 | Mostly 1.6 to 5.2 MB each. `REVERSE` uses the last footer in the size window, so a carved file takes in data from later files. Not reliable. |
| `REVERSE` removed | 17 | Realistic sizes, from 2,268 to 292,225 bytes. The 9 files from the JFIF rule open as images. The 8 files from the Exif rule hold only the Exif header segment and do not open. |

Hash comparison with the deleted files recovered through the file system (`icat -o 128`):

| Carved file | Matches | MD5 |
| --- | --- | --- |
| `00000008.jpg` | `CarvedImage.jpg` (inode 711) | `597cef9fa6bab3b73312e8e274364b04` |
| `00000009.jpg` | the image inside `File_carving.docx` | `597cef9fa6bab3b73312e8e274364b04` |
| `00000010.jpg` | `i-love-cats-cute-cats.jpg` (inode 720) | `e833e245176b08a46508e26961116bb4` |

### Key finding: two large JPEGs were cut short

`J_ub_law.jpg` (inode 41) was **not** recovered exactly. Carved file `00000004.jpg` starts at the first byte of that file but is only 6,132 bytes long. A camera JPEG contains a small embedded thumbnail with its own `FF D8` and `FF D9` markers. In `J_ub_law.jpg` the first `FF D9` is at byte 6,130, the end of the thumbnail, and Scalpel without `REVERSE` stops at the first footer. The first 6,132 bytes of the real file have the same MD5 as `00000004.jpg` (`4bb8e5f851e0a824d204b7e49db8e8f1`). `00000005.jpg` behaves the same way for `J_ub_night.jpg` (inode 44).

```bash
grep -ob 'ffd9' J_ub_law_oneline.txt | head -1     # 12260:ffd9  (byte 6130)
head -c 6132 J_ub_law.jpg | md5sum                 # 4bb8e5f8...
```

## Limitations

- `mmls` gives no output for the floppy image, and `fsstat` shows a garbled OEM name and Volume ID 0x0, so its boot sector is not standard.
- `File_carving.docx` was recovered from the deleted entry in the USB image, not from a separate copy.
- Carving cannot recover file names, dates or folder paths, and simple header and footer carving does not handle fragmented files.
- Only the `jpg` rules were enabled, so the many other deleted file types in the USB image were not carved.
- Twelve of the 17 carved JPEG files were not matched to a named file, so no claim is made about what they are.
- Times come from the Kali VM clock (EST), not local time.

## Reproduce

1. Download the three evidence files and compare their hashes with the table above.
2. Extract `120M.7z` and confirm the image hashes against the acquisition record.
3. Confirm the partition offset with `mmls`.
4. Run the commands above in order and compare your output with the values in this README.

## Report

The full report with screenshots is in the report PDF submitted with this lab.

## Note

This work uses authorised training evidence for educational purposes only.
