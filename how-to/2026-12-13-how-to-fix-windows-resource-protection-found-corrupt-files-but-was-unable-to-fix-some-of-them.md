---
title: "How to Fix 'Windows Resource Protection Found Corrupt Files But Was Unable to Fix Some of Them'"
date: "2026-12-13T01:48:04.599Z"
slug: "how-to-fix-windows-resource-protection-found-corrupt-files-but-was-unable-to-fix-some-of-them"
type: "how-to"
description: "Learn how to fix the Windows Resource Protection error when SFC fails to repair corrupt system files. Follow this step-by-step guide using DISM and PowerShell."
keywords: "Windows Resource Protection, CBS.log error, SFC Scannow failed, DISM restorehealth, fix corrupt system files Windows 10 Windows 11"
---

## Problem Explanation

When troubleshooting instability, missing features, or blue screen errors in Windows 10 or Windows 11, IT professionals and advanced users frequently turn to the System File Checker utility. By opening an elevated command prompt and running the command `sfc /scannow`, the operating system scans all protected system files and replaces corrupted versions with cached copies located in a compressed folder at `%WinDir%\System32\dllcache`.

However, the scanning process occasionally reaches 100% completion only to return a frustrating message: **"Windows Resource Protection found corrupt files but was unable to fix some of Them."** The command line tool also informs the user that details are included in the `CBS.Log` file, typically found at `%WinDir%\Logs\CBS\CBS.log`. This error indicates that the utility successfully identified system integrity violations, but the local component store lacked the pristine backup files required to perform the necessary replacements.

## Why It Happens

The root cause of this persistent error lies in the disconnect between the System File Checker and the Windows Component Store (WinSxS folder). When `sfc /scannow` runs, it relies on the local component store to provide healthy copies of damaged or modified system binaries. If the component store itself has become corrupted—often due to sudden power outages, faulty storage drives, interrupted Windows updates, or aggressive third-party registry cleaners—the backup files are either missing, altered, or marked as permanently damaged. 

Because the utility cannot pull clean files from a compromised source, it aborts the repair operation for those specific items and throws the error. To resolve this, you must first repair the underlying component store before attempting to run the system file scan again.

## Step-by-Step Solution

### Step 1: Open an Elevated Command Prompt
To execute administrative repair commands, you must run the Command Prompt with full administrative privileges. 
1. Press the **Windows Key** on your keyboard.
2. Type `cmd` in the search bar.
3. Right-click on **Command Prompt** in the search results and select **Run as administrator**.
4. Click **Yes** if the User Account Control (UAC) prompt appears asking for permission to make changes to your device.

### Step 2: Run the DISM CheckHealth Command
Before attempting a full repair, check the health state of the Windows image to determine if corruption is detected.
1. In the elevated command prompt window, type the following command and press **Enter**:
   ```cmd
   DISM.exe /Online /Cleanup-image /CheckHealth
   ```
2. Wait for the process to complete (it usually takes less than a minute). This command quickly scans the component store for any flag indicating that the image is corrupted, though it does not perform any repairs.

### Step 3: Run the DISM ScanHealth Command
If the quick check passes or you want a more thorough analysis, perform a deeper component store inspection.
1. Type the following command into the command prompt and press **Enter**:
   ```cmd
   DISM.exe /Online /Cleanup-image /ScanHealth
   ```
2. Allow the scan to finish. This operation checks the component store for component store-specific corruption and may take several minutes depending on your system's performance and drive speed.

### Step 4: Run the DISM RestoreHealth Command
This is the most critical step for resolving the underlying issue. The Deployment Image Servicing and Management (DISM) tool will use Windows Update (or a designated source) to replace corrupted files in the local component store with healthy versions downloaded from Microsoft servers.
1. Type the following command and press **Enter**:
   ```cmd
   DISM.exe /Online /Cleanup-image /Restorehealth
   ```
2. Be patient; this process can take anywhere from 10 to 30 minutes. 
3. *Note:* If your computer lacks an active internet connection, the repair may fail. In this scenario, you must mount a Windows installation media ISO, extract the `install.wim` file, and run DISM with a source flag pointing to that file: 
   `DISM.exe /Online /Cleanup-Image /RestoreHealth /Source:C:\RepairSource\Windows /LimitAccess`

### Step 5: Run the System File Checker Again
Once DISM successfully repairs the component store, you must run the original file checker utility again to fix the files it could not repair previously.
1. In the same command prompt window, type the following command and press **Enter**:
   ```cmd
   sfc /scannow
   ```
2. Allow the scan to reach 100%. If the component store repair was successful, you should now see the message: **"Windows Resource Protection found corrupt files and successfully repaired them."**

### Step 6: Review the CBS.log (Optional Troubleshooting)
If the error persists despite running DISM, you can isolate the exact files that failed to repair by extracting the relevant entries from the CBS log.
1. Open PowerShell as an administrator and run the following command to filter the log into a readable text file on your desktop:
   ```powershell
   findstr /c:"[SR]" %windir%\Logs\CBS\CBS.log > "$env:userprofile\Desktop\sfclogs.txt"
   ```
2. Open the `sfclogs.txt` file on your desktop and search for the word "Cannot repair" to identify the specific DLLs or drivers causing the block. You may need to manually replace these files using a known-good installation.

## Common Mistakes

A frequent mistake users make is attempting to run `sfc /scannow` repeatedly without addressing the underlying DISM component store corruption. Running the scan multiple times yields the exact same error because the local source files remain broken. 

Another pitfall is interrupting the DISM process or closing the command prompt window prematurely. Both DISM and SFC perform deep read-and-write operations across critical system directories; shutting down the PC or canceling the task mid-stream can cause severe operating system instability or render the system unbootable. Always allow these utilities to run to completion.

## Prevention Tips

To minimize the chances of encountering system file corruption in the future, practice good system maintenance habits. Always shut down your computer properly through the Start menu rather than holding down the physical power button or pulling the plug, which frequently corrupts files currently being written to disk. 

Additionally, ensure your storage drives are healthy by periodically running disk diagnostics (`chkdsk`). If you experience frequent unexpected power cuts, invest in an Uninterruptible Power Supply (UPS) to protect your workstation from sudden electrical disruptions that compromise operating system integrity.