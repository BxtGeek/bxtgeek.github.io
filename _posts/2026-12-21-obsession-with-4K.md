---
title: "Obsession with 4K"
date: 2026-12-21 00:00:00 +0530
categories: 
  - "linux"
image:
  path: /assets/img/posts/distrobox-the-linux-tool-everyone-should-know.webp
---
# Obsession with 4K
# The Obsession with 4K: Why Computers Love This One Number
 
## It starts with an empty folder
 
Open a terminal, anywhere — your laptop, a server, a Raspberry Pi — and type this:
 
```
mkdir test
ls -ld test
```
 
You'll likely see something like:
 
```
drwxr-xr-x  2 manoj manoj 4096 Dec 21 10:00 test
```
 
Wait — **4096 bytes**? For a folder with *nothing* in it?
 
You didn't put a single file inside. No text, no data, nothing. And yet your filesystem is telling you it already takes up 4 kilobytes of space. That's not a bug, and it's not Linux being weird. It's your first brush with one of the most quietly influential numbers in all of computing: **4K** (4096 bytes, or 4 KiB).
 
Once you notice it, you start seeing it everywhere — in your SSD's spec sheet, in your RAM, inside your database, even in how virtual machines manage memory. This article is one long "aha" about why that is.
 
## First, let's get our units straight
 
Before going further, a quick but important detour, because this trips almost everyone up.
 
- **KB (kilobyte)**, strictly, means 1000 bytes — the "decimal" definition marketers love, especially on hard drive boxes.
- **KiB (kibibyte)** means 1024 bytes — the "binary" definition computers actually use internally, because computers think in powers of two.
 
So when people casually say "4K" or "4KB," they almost always mean **4096 bytes (4 KiB)**, not 4000 bytes. This article uses "4K" the same casual way everyone else does — just know that under the hood, it's 4096.
 
A few more building blocks you'll need:
 
- **Block (filesystem block):** the smallest chunk of disk space a filesystem will hand out to a file. Even a 1-byte file gets a whole block.
- **Sector:** the smallest unit a physical disk reads or writes in one go — historically 512 bytes, now often 4096 bytes on modern drives.
- **Memory page:** the smallest unit your CPU's memory management hands out — commonly 4096 bytes on most systems.
 
Notice the pattern already? Block, sector, page — three completely different layers of a computer, and the same number keeps showing up.
 
## Why 4K shows up at every layer of computing
 
Think of it like parking spaces in a parking lot. Even if you drive a motorcycle, you still get allocated one full parking spot — the lot wasn't designed to subdivide spaces for smaller vehicles. Computers do the same thing with storage and memory: they hand out space in fixed-size "spots," and 4K has become the most common spot size across the industry.
 
**On storage devices.** Older hard drives used 512-byte sectors — the physical unit the drive's spinning platters were divided into. As drives grew bigger, 512 bytes became inefficient (more overhead per byte stored), so the industry moved to **Advanced Format** drives with native 4096-byte sectors (called **4Kn**). Many drives still pretend to use 512-byte sectors for compatibility while secretly using 4K internally — this is called **512e** (512-byte emulation).
 
SSDs add their own twist: NAND flash memory reads and writes in **pages** (often 4KB–16KB) but can only *erase* in much larger chunks called **erase blocks** (often 128KB–256KB+). This mismatch is a big part of why SSDs need background housekeeping (garbage collection, TRIM) that hard drives never needed.
 
**In filesystems.** Linux filesystems like ext4 default to a 4KB block size. When you save a 10-byte text file, the filesystem doesn't carve out exactly 10 bytes — it reserves one full 4KB block. This is also why your empty folder "costs" 4KB: directories themselves are stored as data (a list of filenames and the inodes they point to), and that data lives in at least one block — the minimum unit the filesystem can allocate.
 
**In your CPU and operating system.** RAM is managed in **memory pages**, typically 4KB each. When a program asks for memory, the OS doesn't hand out exact byte counts — it hands out whole pages, tracked via **page tables**. If a program touches memory that isn't currently loaded, you get a **page fault**, and the OS fetches the right 4K page from disk or elsewhere.
 
**In virtualization.** Run a VM (via QEMU/KVM, VMware, etc.) and you get another layer of the same idea: the guest OS has its own 4K pages, which the host OS also manages in its own 4K pages. For performance-sensitive workloads, both layers can switch to larger memory pages to reduce overhead.
 
**In databases.** Database engines (PostgreSQL, MySQL/InnoDB, SQLite) organize data into **pages** too — often 4KB, 8KB, or 16KB — the unit they read from and write to disk, and the unit their in-memory **buffer pool** caches.
 
**In networking — a deliberate non-match.** You might expect network packets to also be 4K, but they're not. Ethernet's standard **MTU (Maximum Transmission Unit)** is 1500 bytes, not 4096. Networking evolved under different constraints — error rates on early links, switch hardware limits — so it settled on its own number. It's a useful reminder: 4K isn't a universal law of computing, just a convention that happened to win in several unrelated layers.
 
## Why 4K specifically? Why not 512 bytes, or 8KB, or 16KB?
 
This is really an engineering trade-off between two opposing pressures:
 
**Too small a block (e.g., 512 bytes):** more "bookkeeping" overhead relative to actual data. Every block needs metadata to track it (is it free? which file owns it? etc.), so smaller blocks mean proportionally more metadata, more entries to manage, and more CPU time spent on bookkeeping rather than actual work.
 
**Too large a block (e.g., 64KB or more):** wastes space on small files (a 10-byte file would eat a 64KB block — that's 99.98% wasted space, called **internal fragmentation**), and can hurt performance because any small write forces a **read-modify-write** cycle (read the whole large block, change a tiny piece, write the whole thing back).
 
4K turned out to be a practical sweet spot: small enough to avoid excessive waste on typical files, large enough to keep metadata overhead low and match the sweet spot of 1980s–2000s hardware (memory page sizes, disk sector sizes, and CPU cache-line behavior all roughly converged here over time). It's less "4K is mathematically perfect" and more "4K is where several generations of hardware and software happened to agree, and now everything is built around that agreement" — which is itself a reason it persists: changing it means touching filesystems, disk firmware, CPU memory management, and decades of software assumptions all at once.
 
## Back to your empty folder — the full answer
 
Now you have all the pieces. When you ran `mkdir test`:
 
1. Linux created an **inode** — a metadata record describing the directory (permissions, owner, timestamps, and pointers to its content blocks).
2. The directory's *content* (even though it lists zero files) still needs to live somewhere, and the filesystem's minimum allocation unit is one block — 4096 bytes on ext4.
3. `ls -ld` shows you the **logical size** recorded in the inode (which on an empty directory is just the minimum block), not necessarily how much is *physically* occupied on disk.
 
To see the difference between "reported size" and "actual disk usage," compare two commands:
 
```
ls -ld test     # size and metadata
du -sh test     # actual disk usage
stat test       # full breakdown: size, blocks, inode details
```
 
On some filesystems these numbers will match (ext4 typically reports 4096 for both). On others — especially with compression or copy-on-write filesystems like **Btrfs** or **ZFS** — they can diverge, because those filesystems don't always use a fixed 4K block for everything.
 
**Does macOS behave the same way?** Not identically. macOS's modern filesystem, **APFS**, handles small directories more efficiently and often reports much smaller sizes for empty folders than ext4 does — a good example that "4K for an empty directory" is an ext4-family convention, not a universal law.
 
## Is 4K actually a standard?
 
Not in the sense of being mandated — it's a **convention that won by popularity**, reinforced across layers:
 
- Linux supports multiple page sizes depending on CPU architecture (4KB is default on x86-64, but ARM and others can support 4KB, 16KB, or 64KB pages).
- Apple Silicon (M-series Macs) actually uses **16KB memory pages**, not 4K — a deliberate break from the old convention, chosen for performance reasons on their custom hardware.
- Windows uses 4KB as its default allocation unit for NTFS too, but lets you choose larger cluster sizes when formatting a drive, which trades some space efficiency for better performance on large files.
 
So 4K is dominant, not universal — and exceptions exist precisely where someone had a good engineering reason to deviate.
 
## TL;DR
 
- **4K = 4096 bytes**, the de facto standard unit for filesystem blocks, memory pages, and (often) disk sectors.
- It exists as a **trade-off**: small enough to avoid wasting space, big enough to keep bookkeeping overhead low.
- An empty folder "costs" 4K because even zero files still need a minimum one block of storage for the directory's own metadata.
- 4K isn't a law — Apple Silicon uses 16K pages, networking uses 1500-byte MTUs, and filesystems can be configured with different block sizes.
- The pattern repeats at *every* layer (disk, filesystem, memory, VM, database) because they all solve the same underlying problem: how do you hand out space efficiently without drowning in bookkeeping?
 
## Quick FAQ
 
**Is 4K always exactly 4096 bytes?**
In computing contexts, yes — "4K" is shorthand for 4096 bytes (4 KiB), not the decimal 4000.
 
**Can I change my filesystem's block size?**
Usually only at format time (e.g., `mkfs.ext4 -b 1024` for a 1KB block size), not after the filesystem already exists.
 
**Why does my SSD spec sheet mention 512e?**
It means the drive's hardware uses 4K sectors internally but emulates old 512-byte sectors for compatibility with older software.
