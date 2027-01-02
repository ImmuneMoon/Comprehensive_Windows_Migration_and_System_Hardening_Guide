# Comprehensive Windows Migration & System Hardening Guide

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white)
![Migration: HDD to NVMe SSD](https://img.shields.io/badge/Migration-HDD%20%E2%86%92%20NVMe%20SSD-6f42c1)
![Hardening: BitLocker, Secure Boot, TPM](https://img.shields.io/badge/Hardening-BitLocker%20%7C%20Secure%20Boot%20%7C%20TPM-d73a49)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Comprehensive_Windows_Migration_and_System_Hardening_Guide?label=updated)](https://github.com/ImmuneMoon/Comprehensive_Windows_Migration_and_System_Hardening_Guide/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 Download the PDF:** [Full guide](Comprehensive_Windows_Migration_and_System_Hardening_Guide.pdf) | [BIOS checklist](ASRock_A520M-HVS_BIOS_Setup_Checklist.pdf)

A step-by-step walkthrough for moving a Windows install off an old mechanical hard drive onto a new NVMe M.2 SSD — safely, without a reinstall — then optimizing, backing up, and hardening the fresh system. It's written as a complete worked example on one real build, with **"Adapting to your hardware"** notes throughout so it applies to almost any Windows desktop.

**Companion checklist:** [ASRock_A520M-HVS_BIOS_Setup_Checklist.md](ASRock_A520M-HVS_BIOS_Setup_Checklist.md) is a one-pass BIOS/UEFI checklist for the example board (ASRock A520M-HVS). Board-specific, but easy to adapt to yours.

**Moving to a new PC or motherboard instead of a new drive?** See [Move Windows to a New PC](https://github.com/ImmuneMoon/Move-Windows-to-a-New-PC). It covers checking whether your license can move, BIOS and storage settings on new hardware, and reactivating Windows.

## Who it's for

Anyone doing an HDD-to-SSD migration on a Windows desktop who wants to keep their existing install rather than start over. The example build is a **SIX X4000 512GB NVMe** on an **ASRock A520M-HVS** with a **CyberPower CP1500PFCLCD** UPS, but every hardware-specific step is flagged with what to check on your own machine, so the procedure carries over to other builds.

---

<!-- guide:start -->

This guide details how to securely migrate a Windows operating system installation from an unstable, mechanical Hard Disk Drive (HDD) connected via SATA over to a high-speed NVMe M.2 SSD. It also covers post-migration optimization, space reclamation, user folder re-routing, weekly secondary backups, game library management, and system safety configurations using an uninterruptible power supply (UPS).

> **How to read this guide:** It's written as a complete worked example on one specific build — a **SIX X4000 512GB NVMe SSD**, an **ASRock A520M-HVS** motherboard, and a **CyberPower CP1500PFCLCD** UPS. The procedure applies to almost any Windows desktop; wherever a step depends on specific hardware, an **"Adapting to your hardware"** note tells you what to check on your own machine. Follow the example steps and substitute your own models.

> **Match your drive to your slot.** A drive runs at the *lower* of its own PCIe generation and the slot's. In this example the SIX X4000 is a PCIe **Gen3 x4** drive and the A520M-HVS M.2 slot is also Gen3 x4, so it runs at full speed with no bottleneck.
>
> *Adapting to your hardware:* Check your motherboard's M.2 slot generation (Gen3 / Gen4 / Gen5) against your SSD's spec. A higher-generation drive in a lower-generation slot still works — it just caps at the slot's speed. That's expected, not a fault.

---

## Phase 1: Hardware Pre-Flight & Integration

## 1\. Safety & Physical Installation

1. Shut down your PC completely. Flip the rocker switch on the back of your Power Supply Unit (PSU) to the OFF (O) position and unplug the main AC cable from the wall.  
2. Press and hold your case's physical power button for 10 seconds to fully discharge lingering electrical capacity on the motherboard.  
3. Open your computer side panel. Locate your motherboard's M.2 slot. On the A520M-HVS it's the Ultra M.2 slot (PCIe Gen3 x4), silkscreened **"M2_1"** — identify it by that label rather than by position, since exact placement varies. It is that board's single M.2 socket. *Adapting to your hardware: find the slot in your board's manual by its silkscreen label (M2_1, M2A_1, etc.). Boards with multiple M.2 slots usually reserve the fastest, CPU-connected slot for the boot drive — use that one.*  
4. Insert your SIX X4000 M.2 NVMe SSD at a slight 30-degree angle into the slot until it seats cleanly. Press the tail end down flat against the standoff and secure it down firmly using the specialized M.2 anchor screw packaged with your ASRock motherboard.  
5. Leave your original mechanical Windows HDD and any secondary storage HDDs plugged into their standard SATA ports. In this example, the A520M-HVS M2_1 slot is **CPU-connected** and is the board's only M.2 slot, so an NVMe drive there does **not** disable or share bandwidth with any of its four SATA ports.  

   > **Adapting to your hardware — check this before you assume your SATA drives stay active; it varies a lot between boards.** Many budget and mid-range motherboards *do* disable one or more SATA ports (or a second M.2 slot) when certain M.2 slots are populated — most often the chipset-connected ones. Look for a "lane sharing" or "shared with SATA" footnote in your motherboard manual's storage or specifications section. (Also note: a slot that accepts a *SATA-type* M.2 drive may borrow a SATA port for that drive — but only for a SATA M.2, not an NVMe one.)  
6. Reattach your case panel, reconnect cables, and boot the system normally into your existing Windows HDD workspace.

## 2\. Disk Initialization

1. Once booted, right-click the Start Menu icon and select Disk Management. The Start Menu icon is the Windows logo button on the taskbar at the bottom of the screen. The **Disk Management** window opens, with your drives listed along the bottom as **Disk 0**, **Disk 1** and so on.  
2. A popup window should automatically detect the uninitialized drive. Select GPT (GUID Partition Table) as the partition style and click OK. The popup is titled **Initialize Disk** and lists only drives that have never been set up, so your new SSD is the one ticked. If no popup appears, find the disk whose grey label on the left says **Not Initialized**, with a size a little under the box's figure (about 476 GB for a 512GB drive), right-click that label, and choose **Initialize Disk**.  
3. Note: Leave the bar labeled "Unallocated Space" untouched. Do not create new volumes or format partitions yet; the sector cloning process will completely overwrite this space.

---

## Phase 2: OS Health Check & Capacity Optimization

Abrupt power losses cause mechanical HDD arms to snap back violently, causing logical sectors to mismatch. Compounding this, cloning directly onto a new drive will clone the file corruption along with it. Run these maintenance utilities first:

1. Click the Windows Start menu, type cmd, right-click Command Prompt, and select Run as Administrator. A **User Account Control** box asks "Do you want to allow this app to make changes to your device?": click **Yes**. A black window titled **Administrator: Command Prompt** opens.  
2. Input the volume validation utility (**chkdsk** — Check Disk) and press Enter:  
   chkdsk c: /f /r  
   This tells Windows to check drive C: for errors. `/f` fixes the errors it finds, and `/r` also looks for damaged spots (bad sectors) on the disk and recovers what it can read from them.  
3. The prompt will state that the volume is locked and ask to schedule validation upon the next restart. Type Y, press Enter, and immediately restart your computer. Let the black loading screen completely finish scanning and repairing disk sectors. On a large mechanical drive the /r surface scan can take a while — let it run to completion rather than interrupting it.  

   - **Went well:** after you type Y, the window says "This volume will be checked the next time the system restarts." On restart, a black screen shows the scan's progress as a percentage before Windows loads (unsure of the exact wording).
   - **If you see "Access Denied":** the window isn't running as administrator. Close it and open it again as in step 1.
   - **The window:** once the check is scheduled, close it with the **X** at the top right, then restart from the Start button: **Power** → **Restart**.

4. Once back on your desktop, re-open an Administrator Command Prompt and first repair the Windows component store with **DISM** (Deployment Image Servicing and Management). Input the following and press Enter:  
   DISM /Online /Cleanup-Image /RestoreHealth  
   This repairs the underlying store of known-good system files (using Windows Update as the source). Running it first matters, because the next command draws its repairs from this store — if the store itself is corrupt, the repair cannot work.  
   In the command, `/Online` means the copy of Windows you are running now, and `/Cleanup-Image /RestoreHealth` means check it and repair what is damaged. It needs an internet connection.

   - **Went well:** a progress bar fills to 100.0% and the window says "The restore operation completed successfully." and then "The operation completed successfully." The bar can sit on one figure (often 62.3%) for several minutes; that is normal.
   - **If you see "Error: 0x800f081f" or "The source files could not be found":** check that the PC is online, then run the same command again.
   - **The window:** leave it open until it's back at the prompt (a line ending in `>`). Closing it stops the repair. Use the same window for the next step.

5. When DISM reports "The operation completed successfully," run the **System File Checker (SFC)** to scan and repair protected Windows system files, and press Enter:  
   sfc /scannow  
   `sfc` is the System File Checker, and `/scannow` tells it to scan every protected system file now and repair any that are damaged.  
6. Allow the scanner to reach 100%. If it finds corrupted files, it will overwrite and fix them using the now-repaired local component store.  

   - **Went well:** the window shows "Verification 100% complete." and then either "Windows Resource Protection did not find any integrity violations." (nothing to fix) or "Windows Resource Protection found corrupt files and successfully repaired them." (fixed; restart the PC once).
   - **If you see "found corrupt files but was unable to fix some of them":** restart, run the DISM command from step 4 again, then `sfc /scannow` again.
   - **If you see "You must be an administrator running a console session":** the window isn't an administrator one. Close it and open one as in step 1.
   - **The window:** once it's back at the prompt, you can close it.

7. Open This PC via File Explorer and confirm your active C: drive consumption metrics. Your current data must fit on the new SSD with room to spare — aim to leave **at least ~10–15% of the SSD free** for performance and overhead. (On the 512GB example drive, that means keeping usage under ~450 GB.) Manually cut and paste non-essential storage folders (such as heavy game directories, media archives, or downloads) onto your alternate secondary storage drive if required. (Press **Windows key + E** to open File Explorer, then click **This PC** in the left-hand pane. The line under **Local Disk (C:)** reads like "120 GB free of 931 GB".)

---

## Phase 3: Bit-Level Operating System Migration

Some SSDs (including the SIX X4000 in this example) don't include a dedicated cloning suite. If yours does — Samsung Data Migration, Crucial's Acronis edition, WD/SanDisk Dashboard, and so on — you can use it. Otherwise, use a platform-agnostic tool like **DiskGenius** or **Hasleo Disk Clone**.

> **Which free tool?** There's a meaningful difference between the two for this job:
> - **Hasleo Disk Clone** clones whole disks and partitions for free, but its **OS/System Transfer feature is paywalled** — migrating *just the OS* to another drive requires the paid version.
> - **DiskGenius** can do the OS migration on its **free tier**, and during the process it **offers to automatically reassign the C: drive letter** to the new SSD for you. Taking that option can save you the manual boot/drive-letter juggling in Phase 4.

**Using DiskGenius (free):**

1. Download [DiskGenius](https://www.diskgenius.com/download.php), install the free edition, and open it. Click the link, or open your web browser, type `diskgenius.com` in the address bar at the top, press **Enter**, and open its download page (unsure of the menu name). Open the downloaded file from your **Downloads** folder and step through the setup wizard (unsure of each screen's wording). If a **User Account Control** box asks to allow changes, click **Yes**.
2. Click **OS Migration** on the toolbar, or go to **Tools** > **System Migration**.
3. Select your unallocated SIX X4000 NVMe SSD as the target disk and click **OK**. Double-check this by size, because everything on the target disk gets erased.
4. Review the layout. By default, DiskGenius copies your system and boot partitions, and you can resize them by dragging the boundary on the target disk. Leave this alone unless the target is short on space.
5. Leave **When finished, change computer boot sequence** unchecked, since you'll set the boot order yourself in Phase 4.
6. Click **Start**, then click **OK** at the warning that the target disk will be overwritten.
7. When asked how to migrate, choose **Hot Migration**. This lets Windows clone itself in the background without restarting. If it fails, run the migration again and choose **Reboot to WinPE**, which restarts the PC and does the copy outside Windows.
8. Keep your PC idle and don't open other programs until DiskGenius says the migration is complete. (Unsure of the exact message; it appears in DiskGenius's own progress window.)

**Using your SSD maker's tool or another program:** The wizard will look different, but the job is the same. Open its System Migration or OS Migration option, set your old HDD as the source and your new SSD as the target, and start it.

---

## Phase 4: UEFI Boot Selection & C-Drive Assignment

Windows assigns the C: drive letter at runtime to the hardware device that handles the initial system boot. To shift your target SSD to primary position:

> **Adapting to your hardware:** BIOS access keys and menu layout differ by vendor. This example uses ASRock (**F2 / Delete** to enter, **F7** for Advanced Mode, **F10** to save). ASUS, MSI, and Gigabyte also generally use **Delete**; some prebuilts and laptops use **F2**, **F10**, or **Esc**. The boot splash usually shows the key for a second, or check your board/PC manual.

1. Restart your machine and immediately spam the F2 or Delete key until you pull up the UEFI BIOS Menu (ASRock's, on the example board).  
2. Press F7 to transition out of standard mode and enter Advanced Mode.  
3. Navigate with your directional keys to the Boot configuration tab.  
4. Scroll down to line item Boot Option \#1 and modify it from your legacy mechanical HDD over to your new NVMe SSD (the SIX X4000, in this example). Pick your SSD by its model name in the list; on many UEFI boards it shows as **Windows Boot Manager** followed by the drive's name (unsure of the exact entry on your board).  
5. Save your alterations and close out the BIOS environment by pressing F10, then select Yes.

## Critical Drive Collision Isolation Step:

After a clone, the SSD and the old HDD carry an identical disk signature, which is exactly what causes the board to boot the wrong drive. If your motherboard defaults back to pulling data paths from your old HDD bootloader record during the reboot sequence, use this absolute isolation method:

1. Power down the system completely and detach the main power cord from the wall.  
2. Temporarily pull the physical SATA data cable connection clean out of your original Windows HDD. (Leave your other auxiliary storage drives attached).  
3. Connect power and start your machine. Windows will be forced to map the NVMe SSD as the undisputed primary device, hard-coding its identifier as the C: drive.  
4. Once you boot up successfully to your new blazing-fast desktop layout, execute a standard shutdown sequence, pull the power cord, and plug your old Windows SATA HDD right back into its lane.  
5. Restart your PC. Windows will hold fast to the newly established SSD architecture as C:, and safely assign your legacy mechanical drive to a secondary position down the alphabet line (such as D: or E:).  
6. **If the old drive does not appear:** because of the shared disk signature, Windows may show the reconnected HDD as "Offline" on this first boot. Open Disk Management, right-click the offline disk, and select **Online**. Windows resolves the signature collision and the drive returns with its own letter — this is normal and does not mean the drive has failed. To open Disk Management, right-click the Start button and choose **Disk Management**. The offline disk is the one whose grey label on the left says **Offline** and shows your old HDD's size; right-click that label.

---

## Phase 5: SSD Space Reclamation & User Path Routing

## 1\. Disable Hibernation & Fast Startup (Reclaim ~40% of your RAM in space)

By default, Windows creates a hidden system file (hiberfil.sys) sized at roughly **40% of your installed RAM** to handle hybrid sleep and Fast Startup. Disabling it frees that space on your SSD (about 6–7 GB on a 16 GB system, 12–13 GB on 32 GB, and so on) and ensures every shutdown is a true, full shutdown rather than a hibernated kernel state that can carry stale data across hardware changes.

1. Right-click the Start menu button and select Terminal (Admin) or Command Prompt (Admin). If a **User Account Control** box asks to allow changes, click **Yes**.  
2. Paste the following command and hit Enter:  
   powercfg \-h off  
   `powercfg` is Windows' power settings tool, and `-h off` turns hibernation off, which also deletes the hiberfil.sys file.  
3. This instantly deletes the hibernation file, drops your SSD usage metrics, and disables Windows Fast Startup—ensuring every shutdown is a true, clean reset.

   - **Went well:** no message at all; the window goes straight back to the prompt.
   - **If you see an error about permission:** the window isn't running as administrator. Close it and open it again as in step 1 (unsure of the exact error text).
   - **The window:** you can close it.

### Or keep hibernation, and stop it starting by itself

Hibernation saves everything you have open to the SSD and turns the PC off, so you can pick up where you left off. If you use it, keep it, and turn off the two things that can start it without you: Fast Startup, and a battery running low. If the PC stops partway through hibernating, the next start can fail. On one PC that was short on memory, that start stopped with error `0xC0000225`.

**The trade-off:** the hiberfil.sys file stays, so this doesn't free any space. If you already ran the command above, turn hibernation back on first: in the same administrator window, type `powercfg /h on` and press **Enter**. It prints nothing when it works.

**Turn off Fast Startup:**
1. Press the **Windows key**, type `Control Panel`, and press **Enter**.
2. Click **Hardware and Sound**, then **Power Options**. (If Control Panel shows small icons instead of groups, click **Power Options** directly.)
3. On the left, click **Choose what the power buttons do**.
4. Click **Change settings that are currently unavailable**. If a **User Account Control** box appears, click **Yes**.
5. Under **Shutdown settings**, untick **Turn on fast startup (recommended)**, then click **Save changes**.

**Make a low battery shut the PC down instead.** Do this on a laptop, or on a desktop whose UPS is plugged in by USB, because Windows treats that UPS as a battery. On any other desktop, skip to the check.
1. Right-click the **Start** button, choose **Terminal (Admin)**, and click **Yes** at **User Account Control**.
2. Paste these three lines and press **Enter**:

   ```powershell
   powercfg /setacvalueindex SCHEME_CURRENT SUB_BATTERY BATACTIONCRIT 3
   powercfg /setdcvalueindex SCHEME_CURRENT SUB_BATTERY BATACTIONCRIT 3
   powercfg /setactive SCHEME_CURRENT
   ```

   - The first line is for when the PC is plugged in (`ac`), and the second for when it's on battery (`dc`).
   - `SCHEME_CURRENT` is the power plan you're using, `SUB_BATTERY` is its battery settings, and `BATACTIONCRIT` is what Windows does when the battery is critically low.
   - `3` means shut down. (`0` is do nothing, `1` is sleep, and `2` is hibernate.)
   - The third line applies the change.
   - **Went well:** no message at all.
   - **If you see an error about permission:** the window isn't running as administrator. Close it and start again from step 1 (unsure of the exact error text).
   - **The window:** keep it open for the check.

If your UPS has its own software, such as PowerPanel (**Phase 7, section 2**), make sure it's also set to shut down, not hibernate.

**Check it:** in the same window, type `powercfg /a` and press **Enter**. It lists the ways this PC can sleep, and changes nothing.
- **Went well:** **Hibernate** is in the first list, of states that **are available**. **Fast Startup** is in the second list, of states that **are not available**.
- **If Fast Startup is still in the first list:** go back through its steps, and make sure you clicked **Save changes**.
- **If Hibernate is in the second list:** it's turned off. Run `powercfg /h on`.
- **The window:** you can close it.

**To hibernate when you want to,** open a Terminal window, type `shutdown /h`, and press **Enter**. The PC saves everything and turns off straight away, without asking. Press the power button to carry on where you left off.

## 2\. Relocate Windows User Paths to Secondary HDDs

To protect your new SSD from filling up with massive download pipelines, temporary desktop assets, or document folders, natively route your user directories onto an alternative drive. (Note: these folders will live on a slower mechanical drive, which trades a little speed for a lot of free SSD space — a reasonable choice for bulky, infrequently-accessed files.)

1. Open File Explorer, go to This PC, and enter your secondary storage drive (e.g., D: or E:). (Press **Windows key + E** to open File Explorer.)  
2. Create a folder named exactly after your profile (e.g., D:\\Storage\_HDD). Inside it, create three subfolders: Downloads, Documents, and Desktop.  
3. Navigate to your primary C:\\Users\\YourUsername folder. A quick way: click in File Explorer's address bar at the top, type `%USERPROFILE%` (Windows' short name for your own user folder), and press **Enter**.  
4. Right-click the Downloads folder and select Properties.  
5. Move to the Location tab at the top and select Move...  
6. Browse to your new target subfolder (e.g., D:\\Storage\_HDD\\Downloads), choose Select Folder, and click Apply.  
7. Confirm the security prompt with Yes to transfer all active data. Repeat this exact process for your Documents and Desktop folders.
   The box asks "Do you want to move all of the files from the old location to the new location?"; **Yes** moves your existing files along with the folder.

### If a program still looks in the old place

Most programs ask Windows where Downloads is, so they follow the move. A few have `C:\Users\YourUsername\Downloads` written into them. For those, leave a **junction** at the old place: a folder that opens another folder. Skip this if nothing complains.

1. Close the programs that use the folder.
2. Press the **Windows key**, type `cmd`, and press **Enter** to open Command Prompt. It doesn't need to be an administrator one. Use Command Prompt, not PowerShell, because `mklink` only works there.
3. Type this, with your own new folder as the second path, and press **Enter**:

   ```cmd
   mklink /J "%USERPROFILE%\Downloads" "D:\Storage_HDD\Downloads"
   ```

   `mklink /J` makes the junction. The first path is where it goes, and the second is the real folder it opens. `%USERPROFILE%` is Windows' short name for your own user folder.

   - **Went well:** a line starting **Junction created for**, showing both paths.
   - **`Cannot create a file when that file already exists.`:** the old folder is still there. Rename it with the line below, then run the `mklink` line again:

     ```cmd
     ren "%USERPROFILE%\Downloads" Downloads-old
     ```

     `ren` renames the folder and deletes nothing. It prints nothing when it works. Look inside `Downloads-old` later, and delete it once you're sure nothing in it is needed.
   - **The window:** you can close it.

**The junction isn't a copy.** Deleting a file through the old path deletes the real file.

## 3\. Find What's Filling C:

Programs keep caches and temporary files in your user folder on C:, even when your projects and games are on another drive. Find the biggest ones before you delete anything.

**Start with Windows' own list:**
1. Press **Windows key + I** to open Settings, click **System**, then **Storage**. Wait for the bars to finish loading.
2. Click **Temporary files**. If it isn't shown, click **Show more categories** first.
3. Read each ticked line. **Untick Downloads** if it's ticked, because that's your own Downloads folder. **DirectX Shader Cache** and **Temporary files** are safe to leave ticked.
4. Click **Remove files**, then **Continue**.

**Then see which folders are biggest.** This only reads sizes, and deletes nothing:
1. Press the **Windows key**, type `PowerShell`, and press **Enter**. It doesn't need to be an administrator window.
2. Paste this and press **Enter**:

   ```powershell
   $folder = $env:LOCALAPPDATA
   Get-ChildItem $folder -Directory -Force -ErrorAction SilentlyContinue |
     Where-Object { -not $_.LinkType } |
     ForEach-Object {
       $files = Get-ChildItem $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue
       $bytes = ($files | Measure-Object Length -Sum).Sum
       [pscustomobject]@{ GB = [math]::Round($bytes / 1GB, 1); Folder = $_.Name }
     } | Sort-Object GB -Descending | Select-Object -First 15
   ```

   - `$folder` is where to look. `$env:LOCALAPPDATA` is Windows' short name for `C:\Users\YourUsername\AppData\Local`, where most programs keep their caches.
   - The middle lines skip junctions, then add up the size of every file in each folder, hidden ones included.
   - The last line shows the 15 biggest, largest first.
   - **Went well:** a table with two columns, **GB** and **Folder**. It can take a few minutes, and nothing shows until it's done.
   - **To look somewhere else,** change the first line and paste it all again. `$folder = $env:USERPROFILE` covers your whole user folder, and takes longer.
   - **The window:** you can close it.

**What to do with what you find:**

| Folder | What it is | What to do |
|---|---|---|
| `Temp` | Programs' temporary files, often left behind | Clear the old ones (below) |
| `NVIDIA`, `AMD`, `D3DSCache` | Graphics caches, rebuilt when needed | Use **DirectX Shader Cache** in the list above. Delete an `NVIDIA` folder only if you no longer have an NVIDIA card |
| `npm-cache`, `pip` | Downloaded packages for Node.js and Python | Clear them with the tool itself: `npm cache clean --force` or `pip cache purge` |
| A program's or game's own folder | Its settings, saves or data | Leave it. Clear or move it from inside the program, or uninstall the program if you don't use it |

**Clear the old temporary files:**
1. Close your programs, so they aren't using any.
2. Press **Windows key + R**, type `%TEMP%`, and press **Enter**. File Explorer opens your Temp folder.
3. Choose **View** ▸ **Details**, then click the **Date modified** heading until the newest are at the top.
4. **Leave anything changed today or yesterday.** A program may still need it. Click the first older item, scroll to the end, hold **Shift**, and click the last one.
5. Press **Delete**. If Windows says a file or folder is in use, tick **Do this for all current items** and click **Skip**.
6. The space comes back only once the Recycle Bin is empty. Look through it first, because this removes everything in it for good: on the desktop, right-click **Recycle Bin**, choose **Empty Recycle Bin**, and click **Yes**.

**If Temp keeps filling up,** look at the names of the newest folders. Thousands with the same start usually come from one program that doesn't clean up after itself. Update it, or report it to whoever makes it.

---

## Phase 6: Automated Weekly Backups (SSD to HDD)

Since you have extra drives inside the computer case, configuring automated local snapshot utilities keeps your fresh user data heavily redundant without costing cloud subscription fees.

1. Press the Windows Key, type Control Panel, and select it.  
2. Under the System and Security column, click on Backup and Restore (Windows 7).  
3. On the right side of the window, click Set up backup.  
4. Select one of your secondary storage HDDs as your backup destination and click Next. Pick the drive by its letter and name (such as **D:**), not by where it sits in the list.  
5. When asked what to back up, choose Let me choose so you can keep the backup file targeted and compact. Click Next.  
6. Uncheck "Include a system image" (since your Windows is safely configured now, you only need to protect data files). Check the boxes for your user folders and libraries.  
7. Click Change schedule right above the save options.  
8. Set the frequency to Weekly, select your preferred day (e.g., Sunday), and pick a time when your PC is typically turned on. Click OK.  
9. Click Save settings and run backup. Windows will seamlessly build an automated schedule that keeps your files backed up locally. The window shows the backup's progress while it runs (unsure of the exact wording); leave the PC on until it finishes.

> **Modern alternative — File History:** "Backup and Restore (Windows 7)" still works in Windows 11 but is a legacy tool that Microsoft has deprecated, and it can be occasionally flaky. If you'd rather use the current supported method for backing up user files, enable **File History** and point it at one of your secondary HDDs. In Windows 11, File History lives in Control Panel, not Settings: press the **Windows key**, type `File History`, and press **Enter** to open the **File History** window. (Or open **Control Panel** ▸ **System and Security** ▸ **File History**.) Click **Select drive** on the left, pick your secondary HDD by its letter and name, click **OK**, then click **Turn on** (unsure of the exact labels on your version). It pairs naturally with the folder redirection you set up in Phase 5 and can keep versioned copies more frequently than once a week. Either approach works — this is offered as an option, not a required change.

---

## Phase 7: Post-Migration Cleanup & System Hardening

## 1\. Legacy HDD Decommissioning

* Staging Window: Leave your historical Windows folders intact on the secondary mechanical HDD partition for roughly 3 to 5 days to confirm the long-term integrity of your fresh NVMe architecture.  
* Format Command: Once you verify total system stability, harvest any leftover text archives or personalized folders out of the old user pathways. Open up Disk Management, identify the secondary disk partitions belonging to that old OS drive, right-click, and select Format to reclaim the full capacity of that spinning drive as pure secondary storage. Pick the old drive's partitions by their drive letter and size, not by where they sit. The **Format** box asks for a **Volume label** (any name you like, such as Storage), a **File system** (keep **NTFS**), and an **Allocation unit size** (keep **Default**), and offers **Perform a quick format** (leave it ticked). Click **OK**, then **OK** again at the warning that formatting erases all data on the volume.
* Partitions Disk Management won't format: the old drive also has small partitions with no drive letter, such as **EFI System Partition** and **Recovery Partition**. Right-clicking them offers only **Help**, so Disk Management can't format or delete them. They take up well under 1 GB, so leaving them is harmless. To remove them too, see [Remove the Old Hidden Partitions](https://github.com/ImmuneMoon/Remove-Old-Windows-Install-Keep-Your-Files#optional-remove-the-old-hidden-partitions), or, once everything you want is copied off the old drive, wipe the whole drive as in [Another Way](https://github.com/ImmuneMoon/Remove-Old-Windows-Install-Keep-Your-Files#another-way-if-you-have-somewhere-to-put-everything) in the same guide.

## 2\. CyberPower UPS Software Configuration

To completely safeguard your system from crashing or corrupting during a storm blackout, link your CyberPower CP1500PFCLCD UPS to interface with your operating system dynamically:

> **Adapting to your hardware:** These steps use CyberPower's PowerPanel software. For a different UPS brand, install *its* monitoring app instead — **APC → PowerChute**, **Eaton → Intelligent Power Manager**, **Tripp Lite → PowerAlert**. The concept is identical: connect the data cable, install the vendor app, and set it to trigger an automatic Windows shutdown after a set time on battery.

1. Connect the bundled **USB A-to-B communication cable** (packaged inside the UPS box) — the flat Type-A end goes into an open USB port on the back of your motherboard, and the square Type-B end goes into the communication port on the rear of the UPS.  
2. Download and install **PowerPanel Personal**, CyberPower's free consumer software for a single home PC. (Your CP1500PFCLCD is HID-compliant, so it works with it out of the box. CyberPower's site also offers *PowerPanel Business*, but that is aimed at IT/server setups and is overkill here — stick with Personal.) To get it, open your web browser, type `cyberpowersystems.com` in the address bar, press **Enter**, and search the site for **PowerPanel Personal** (unsure of the site's menu labels). Run the downloaded file from your **Downloads** folder, click **Yes** if User Account Control asks, and step through the installer (unsure of its questions).  
3. Open the PowerPanel interface dashboard. The software will display your utility input power status, battery charge level, and expected emergency runtime. To open it, click the Start button, type `PowerPanel`, and press **Enter**.  
4. Go to the software's power/shutdown settings. The exact menu labels vary between software versions, so follow the on-screen wording — you are looking for the option that governs behavior on battery power (formerly shown as **Settings > Runtime**).  
5. Choose the mode that preserves battery power / triggers an automatic shutdown on outage (formerly labeled **Preserve Battery Power**).  
6. Set the shutdown timer delay to about 5 minutes.  
7. How it works: If a storm breaks the electric mains at your house, the UPS battery bank takes the full load without your PC stuttering. After ~5 minutes on battery power, the software automatically closes your active applications, saves open work, and performs an orderly, fully protected Windows shutdown before the battery depletes.

## 3\. Firmware & Boot Security (BIOS/UEFI)

Your board supports the security features Windows 11 relies on. Set these once in the ASRock UEFI (F2 or Delete at boot, then F7 for Advanced Mode):

> **Adapting to your hardware:** The settings below are universal Windows 11 requirements, but these menu paths are ASRock/AMD-specific (and match the companion BIOS checklist). On Intel boards the TPM is called **Intel PTT** rather than AMD fTPM; on ASUS, MSI, and Gigabyte the wording and menu locations differ. Search your board manual for "TPM" and "Secure Boot" if the paths don't match.

* **AMD fTPM:** Advanced → CPU Configuration → **AMD fTPM switch** → set to "AMD CPU fTPM." This is the on-board TPM 2.0 module Windows 11 (and drive encryption) uses.  
* **Secure Boot:** Security tab (or Boot tab) → **Secure Boot** → Enabled. This blocks unsigned bootloaders and rootkits from loading before Windows. It works because you installed to a GPT disk in UEFI mode (Phase 1).  
* **Keep the BIOS updated:** Check ASRock's A520M-HVS support page for the latest BIOS every so often; firmware updates patch security flaws and AGESA-level bugs. Suspend BitLocker first if any drive is encrypted (`manage-bde -protectors -disable C: -rebootcount 1`), or Windows asks for the recovery key after the update. A BIOS update can also reset the fTPM, so Windows may ask you to set up your Windows Hello PIN again, and you'll need to turn EXPO or XMP back on.  
  To run that command: right-click the Start button, choose **Terminal (Admin)**, click **Yes** at User Account Control, type it, and press **Enter**. It turns off BitLocker's protection on drive C: for one restart only (`-rebootcount 1`), then Windows turns it back on by itself. If it works, the window reports that the key protectors are disabled for volume C:; if it says the drive isn't encrypted, BitLocker is off and you can skip it (unsure of both exact wordings). You can close the window afterwards. To find the BIOS, open your web browser, type `asrock.com` in the address bar, and search for your board's model (unsure of the site's labels).  
* **Optional — UEFI supervisor password:** Under the Security tab you can set a password that stops anyone with physical access from changing boot order or disabling Secure Boot. Write it down somewhere safe; there is no easy recovery if you forget it.

> **Critical warning before you touch fTPM:** On Windows 11 24H2/25H2, drive encryption is often turned on automatically (see section 7.6). Clearing the TPM or flipping the fTPM switch **invalidates the encryption keys** and will demand your 48-digit recovery key at the next boot. Confirm you have that key saved (section 7.6) *before* changing any TPM or Secure Boot setting, or you can lock yourself out of your own drive.

## 4\. Windows Update & Driver Currency

An unpatched system is the single most common way home PCs get compromised. After the migration:

1. Go to Settings → Windows Update → **Check for updates**, install everything, and reboot until it comes back clean. (To open Settings, click the Start button, type `Settings`, and press **Enter**, or press **Windows key + I**. **Windows Update** is in the list on the left.)  
2. Turn on **Get the latest updates as soon as they're available** (the toggle on the same screen).  
3. Update your chipset and GPU drivers from the vendors directly — AMD chipset drivers from AMD's site, and your graphics driver from NVIDIA/AMD — rather than relying only on Windows Update. Open your web browser and type `amd.com` (AMD chipset or AMD graphics) or `nvidia.com` (NVIDIA graphics) in the address bar, then find the drivers page and pick your board's chipset or your graphics card's model (unsure of the sites' menu labels).

## 5\. Accounts & Sign-In

1. Use a **strong, unique password** on your Windows account, and add a **Windows Hello PIN** (Settings → Accounts → Sign-in options). The PIN is tied to this specific device's TPM, so it's safer than a reusable password. In **Sign-in options**, click **PIN (Windows Hello)**, then **Set up**.  
2. Leave **User Account Control (UAC)** at its default level. Do **not** disable it — that prompt before admin actions is a real barrier against silent malware installs.  
3. For best practice, consider using a **Standard** (non-administrator) account for everyday use and keeping a separate Administrator account for installs. This limits the damage any single program can do. Optional, but it's the biggest single hardening step for daily safety.

## 6\. Microsoft Defender & Drive Encryption

**Antivirus (built in, no third-party needed):** Open **Windows Security** → Virus & threat protection → Manage settings, and confirm these are **On**: Real-time protection, Cloud-delivered protection, and **Tamper Protection** (Tamper Protection stops malware from switching your defenses off). Then under App & browser control → Reputation-based protection, make sure **SmartScreen** is on. Run one **Full scan** after the migration to establish a clean baseline. (To open **Windows Security**, click the Start button, type `Windows Security`, and press **Enter**. **Manage settings** sits under **Virus & threat protection settings**.)

**Drive encryption:** Check Settings → Privacy & security → **Device encryption** (or search "BitLocker"). 

* If encryption is already **On** (common on newer Windows 11 installs), immediately **back up your recovery key** — sign in at https://aka.ms/myrecoverykey to view it, and also save a copy somewhere offline. Without it, a BIOS/TPM change or a failed boot can permanently lock your data.  
  To view the key: open your web browser, type `aka.ms/myrecoverykey` in the address bar, press **Enter**, and sign in with the Microsoft account you use on this PC. Find the key by the device name that matches this PC, not by its place in the list (this PC's name is shown in Settings → **System** → **About**; unsure of the page's labels). Write it down or print it, then close that browser tab.  
* If it's **Off** and you want it on: full **BitLocker** management requires Windows 11 **Pro**; Windows 11 **Home** offers the simpler automatic "Device Encryption" when the hardware qualifies. For a **desktop that never leaves your house**, drive encryption is optional — its main benefit is protecting data if the machine is physically stolen. If you do enable it, save the recovery key first.

## 7\. Ransomware Resilience

1. **Keep one backup offline.** The in-case HDD backup from Phase 6 is always connected, which means ransomware could encrypt it too. Rotate an **external drive that you unplug** between backups, or add a cheap cloud copy, so you always have one copy malware can't reach. This is the single most effective ransomware protection.  
   Each time before you unplug the external drive, eject it: in File Explorer, right-click the drive, choose **Eject**, and wait for the "Safe to remove hardware" notice. A "Problem Ejecting" notice means something still has a file open on it; close that program and try again.  
2. **Optional — Controlled Folder Access.** Windows Security → Virus & threat protection → Ransomware protection lets you lock your Documents/Desktop folders so only approved apps can write to them. Be aware it can block games and apps from saving files until you whitelist them, so enable it only if you're willing to manage the occasional "allow this app" prompt.

## 8\. Reduce the Attack Surface

1. **Remote Desktop / Remote Assistance:** Confirm Settings → System → **Remote Desktop is Off** unless you specifically use it. Turn off Remote Assistance in the classic System Properties → Remote tab. To turn off Remote Assistance: press **Windows key + R**, type `SystemPropertiesRemote`, press **Enter**, untick **Allow Remote Assistance connections to this computer**, and click **OK**.  
2. **Startup & installed apps:** Open Task Manager → Startup apps and disable anything you don't recognize or need; review Settings → Apps → Installed apps and uninstall bloat. Fewer running programs means fewer things that can be exploited. (Press **Ctrl + Shift + Esc** to open Task Manager, click **Startup apps** on the left, then right-click an app and choose **Disable**.)  
3. **Core Isolation / Memory Integrity:** Windows Security → Device security → Core isolation → **Memory integrity**. It blocks a class of driver-based attacks. It can conflict with some older drivers or a few games/anti-cheat systems and cost a little performance, so enable it and test your games — if something breaks, turn it back off.

---

## Phase 8: Appendix \- Gaming Layout & Volume Management

## 1\. Re-Routing Game Launchers Off the SSD

To keep your 512GB C: drive clear of heavy modern games, configure your launchers to install to your secondary storage drives by default:

* Steam Configuration: Open Steam \> Go to Settings \> Storage. Click the drop-down menu at the top, select Add Drive, and choose your secondary storage partition. Set this secondary drive as your Default location. You can also click on existing games here and choose Move to shift them instantly without re-downloading. (In Steam, click the **Steam** menu at the top left, then **Settings**, then **Storage** in the list on the left.)  
* Epic Games Launcher: When installing any game, click Browse on the installation prompt and choose a folder on your secondary HDD (e.g., D:\\Games\\EpicGames).  
* Xbox / Microsoft Store App: Open the Xbox App \> Click your profile name \> Settings \> Install Options. Change the default drive under "Change where this app installs games by default" to your secondary HDD.

## 2\. Windows Storage Spaces (Optional Multi-Drive Pooling)

If you have two secondary storage HDDs and want to combine them into one seamless folder structure rather than managing separate drive letters, you can use a native Windows Storage Pool:

1. Open the Start Menu, search for Storage Spaces, and select it.  
2. Click Create a new pool and storage space.  
3. Select the check boxes for the two secondary HDDs you want to merge and click Create pool. Pick them by their size and name, not by where they sit in the list. If a **User Account Control** box asks to allow changes, click **Yes**.  
4. Warning: This action completely formats those specific drives. Make sure your data is cleared off them first.  
5. Choose a drive letter, then choose your resiliency type: **Two-way mirror** (safest — keeps a duplicate copy, but halves your total usable capacity) or **Simple** (no resiliency — gives you the maximum pooled space of both drives combined, but a single drive failure loses everything). Click Create storage space. They will now appear as a single large drive in File Explorer.

---

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. Released under the CC BY 4.0 License.
