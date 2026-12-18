---
title: "How to Fix \"Volume Shadow Copy Service Error 8193\" in Windows Server and Windows 10/11"
date: "2026-12-18T23:20:42.396Z"
slug: "how-to-fix-volume-shadow-copy-service-error-8193-in-windows-server-and-windows-10-11"
type: "how-to"
description: "A comprehensive technical guide to fixing Volume Shadow Copy Service (VSS) Error 8193 in Windows operating systems with step-by-step resolution methods."
keywords: "Volume Shadow Copy Service, Error 8193, VSS error, Windows Server troubleshooting, Event Viewer ID 8193, COM+ permissions, system restore fix"
---

## Problem Explanation

Volume Shadow Copy Service (VSS) Error 8193 is a persistent issue that frequently surfaces in the Windows Event Viewer under the Application log. When this error occurs, it generally indicates that the VSS writer or service failed to start or complete a backup, snapshot, or restore operation. Users typically notice the problem when third-party backup software fails, System Restore points cannot be created, or Windows Server Backup jobs abort unexpectedly with generic failure codes. 

Upon opening the Event Viewer (eventvwr.msc) and navigating to **Windows Logs > Application**, administrators will find a Critical or Error entry originating from **VSS** (Volume Shadow Copy Service) with **Event ID 8193**. The accompanying text usually reads: *"Volume Shadow Copy Service error: Unexpected error calling routine CoCreateInstance... [0x80040154, Class not registered]"* or points to a security permission denial such as *Access is denied (0x80070005)*. This disrupts scheduled data protection routines and leaves systems vulnerable to data loss until resolved.

## Why It Happens

The root cause of VSS Error 8193 almost always ties back to security permission mismatches, corrupted COM+ components, or missing registry keys within the Windows operating system. Specifically, the service account running the Volume Shadow Copy Service—often `NT AUTHORITY\NETWORK SERVICE` or `SYSTEM`—lacks the necessary read/write permissions to access specific registry keys or COM+ applications required to initialize a snapshot. 

Another primary catalyst is permission corruption within Component Services. VSS relies heavily on COM+ services to coordinate backups with databases, file systems, and applications like Hyper-V or Microsoft Exchange. If local security policies, group policy objects (GPOs), or aggressive registry cleaners strip out the default Access Control Lists (ACLs) for the Network Service account on the COM+ System Application, the VSS framework collapses upon invocation, triggering Error 8193.

## Step-by-Step Solution

### Step 1: Verify and Start Dependent Services
Before troubleshooting complex permissions, ensure that the foundational services required by VSS are running and set to the correct startup type.

1. Press `Windows Key + R`, type `services.msc`, and press **Enter**.
2. Locate **Volume Shadow Copy**. Right-click it, select **Properties**, set the **Startup type** to **Manual**, and click **Start** (if it is stopped).
3. Locate **COM+ System Application**, set its **Startup type** to **Automatic**, and ensure it is running.
4. Locate **Remote Procedure Call (RPC)**, set it to **Automatic**, and ensure it is running.

### Step 2: Grant Network Service Full Control over COM+ Applications
Permission issues in COM+ are the leading cause of the 8193 error. Resetting these permissions via the Component Services management console resolves the access denial.

1. Press `Windows Key + R`, type `dcomcnfg`, and press **Enter** to open Component Services.
2. Navigate to **Component Services > Computers > My Computer > COM+ Applications**.
3. Right-click **COM+ System Application** and select **Properties**.
4. Go to the **Identity** tab. Ensure that **This user account** is selected, and it points to `NT AUTHORITY\NetworkService` (or change it temporarily to `Local System` if testing, though Network Service is standard). 
5. Next, expand **My Computer**, right-click it, and select **Properties**. Go to the **COM Security** tab.
6. Under **Access Permissions**, click **Edit Default**. Ensure that **NETWORK SERVICE** and **SYSTEM** are present and have **Allow** checked for **Local Access** and **Remote Access**. Do the same for **Launch and Activation Permissions**.

### Step 3: Check and Fix Registry Permissions
If the error persists, specific registry hives related to COM+ and VSS may lack the proper access rights for the Network Service account.

1. Press `Windows Key + R`, type `regedit`, and press **Enter**.
2. Navigate to the following registry key:
   `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\COM3`
3. Right-click the **COM3** folder and select **Permissions**.
4. Click **Add**, type `NETWORK SERVICE`, click **Check Names**, and hit **OK**.
5. Select **NETWORK SERVICE** from the list of users and check the box for **Full Control** under the **Allow** column.
6. Click **Apply** and **OK**, then restart the computer.

### Step 4: Run the System File Checker and DISM Tools
Corrupted operating system files can break the DLL registrations required by the Volume Shadow Copy Service.

1. Press `Windows Key + X` and select **Terminal (Admin)** or **Command Prompt (Admin)**.
2. Type the following command to check for system file corruption and press **Enter**:
   ```cmd
   sfc /scannow
   ```
3. Wait for the scan to complete. If corrupted files were found and repaired, run the Deployment Image Servicing and Management tool next:
   ```cmd
   DISM /Online /Cleanup-Image /RestoreHealth
   ```
4. Reboot the machine once both scans finish.

### Step 5: Register VSS DLL Files Manually
Unregistered or broken dynamic-link libraries can cause routine routine calls like `CoCreateInstance` to fail.

1. Open **Command Prompt as an administrator**.
2. Run the following commands one by one, pressing **Enter** after each:
   ```cmd
   net stop vss
   net stop swprv
   regsvr32 /s ole32.dll
   regsvr32 /s oleaut32.dll
   regsvr32 /s vss_ps.dll
   vssvc /register
   ```
3. Restart the Volume Shadow Copy service by running:
   ```cmd
   net start vss
   ```

### Step 6: Test the VSS Configuration
Verify whether the system can successfully enumerate and build a list of VSS writers without throwing errors.

1. In the administrative Command Prompt, type:
   ```cmd
   vssadmin list writers
   ```
2. Review the output. Ensure that the state for all listed writers reads **[1] Stable** and the last error reads **No error**. If any writer is in a failed state, note its name for targeted resetting.

## Common Mistakes

A frequent mistake administrators make when confronting Error 8193 is blindly running permission-reset scripts downloaded from unverified forums without checking the exact Event Viewer details first. While COM+ permissions are the primary culprit, ignoring sub-errors pointing to specific VSS writers (such as the Hyper-V VSS Writer or SQL Writer) leads to wasted time troubleshooting the core OS instead of the affected application layer.

Another pitfall is changing service accounts to the Administrator account permanently. While running COM+ or VSS under an explicit domain or local administrator account may bypass immediate permission blocks, it introduces severe security vulnerabilities and violates the principle of least privilege. Always utilize `NETWORK SERVICE` or `LOCAL SYSTEM` as intended by the Windows architecture.

## Prevention Tips

To keep VSS running smoothly and prevent Error 8193 from returning, maintain strict change-management protocols around service accounts and local security policies. Avoid using aggressive third-party registry cleaners or system "optimizers," as these tools frequently strip out essential security descriptors and COM+ access controls required by Windows background services.

Regularly monitor the Event Viewer Application log as part of daily or weekly administrative routines rather than waiting for a catastrophic backup failure. Ensure that backup software agents are updated to their latest patches, as outdated backup vendors often make non-standard calls to the VSS framework that trigger unexpected permission clashes on modern Windows Server and Windows 10/11 builds.