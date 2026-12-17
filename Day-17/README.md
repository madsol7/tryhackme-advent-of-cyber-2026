# Day 17 – Advent of Cyber 2026

## Challenge overview

**Room:** Unwrap the Evidence

**Topic:** Digital Forensics

**Difficulty:** easy

**Date completed:** 16 December 2026

## Objectives ##
- Understand how a computer really identifies a file, and why a file can appear "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Uncover and extract data secretly hidden inside a file
# Study notes
## What is digital forensics
The art of examining a file the way a detective examines a crime scene, looking for what was left behind, what was hidden, and what it can tell us about what happened.
## How computers know what a file is 
The name of a  file, including its extension like .jpg, is really just a label, and anyone can rename it. Different systems decide what a file is in different ways, and forensic tools in particular look inside the file rather than trusting its name. What they read are the very first few bytes of the file, a hidden signature called the magic bytes (sometimes called a "file signature"). Every file type begins with its own unique signature, and this is what lets an investigator identify a file no matter what its name says.
File Type    -  Magic Bytes (HEX)  - Readable Marker
JPEG image - FF D8 FF - JFIF / Exif
PNG image - 89 50 4E 47 - PNG
PDF document - 25 50 44 46 - %PDF
ZIP archive - 50 48 03 04 - PK

Sometimes an attacker only damages part of the signature, so a few of the original magic bytes survive, and you can match those surviving bytes directly against the table


## Hidden data is called metadata which means data about data
- For photos it is stored in a standard called EXIF (Exchangeable Image File Format), which cameras and phones automatically write into every picture
- metadata can be read with a tool called exiftool, this command reads and displays the hidden metadata within the file

## DateTimeOriginal and -GPSPosition
Tells the precise moment the phoo was captured and GPS position provides the locaton (degrees, minutes, seconds)
## Commands

cd Desktop
ls
file grid_dump
xxd -l 64 grid_dump
hexedit grid_dump
file grid_dump
eog grid_dump
exiftool grid_dump
binwalk grid_dump
unzip grid_dump
unzip -P PASSWORD grid_dump
cat orders.txt
