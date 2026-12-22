---
title: "How to Fix High CPU Usage Caused by \"System and Compressed Memory\" in Windows 10/11"
date: "2026-12-22T05:36:59.397Z"
slug: "how-to-fix-high-cpu-usage-caused-by-system-and-compressed-memory-in-windows-10-11"
type: "how-to"
description: "Learn how to troubleshoot and fix high CPU usage caused by the System and Compressed Memory process in Windows 10 and Windows 11 with this step-by-step guide."
keywords: "System and Compressed Memory high CPU, Windows 10 high CPU usage, Windows 11 fix high CPU, reduce compressed memory CPU usage, Windows performance troubleshooting"
---

## Problem Explanation

When opening the Windows Task Manager to investigate sluggish performance, freezing, or loud fan noise, users frequently encounter a process named **System and Compressed Memory** (or simply **System** in Windows 11) consuming a disproportionate amount of processing power. Under normal operating conditions, this process should sit quietly in the background, utilizing minimal CPU cycles and a modest amount of RAM. However, when the issue strikes, users observe the CPU utilization pegged consistently between 15% and 100%, even when no demanding applications are actively running. 

This abnormal spike severely degrades overall system responsiveness. Opening web browsers, launching productivity suites, or executing simple file transfers can become excruciatingly slow or cause the system to freeze entirely. Furthermore, the persistent CPU load forces the computer's cooling fans to run at maximum RPM, generating excessive noise and elevated hardware temperatures. 

## Why It Happens

The root cause of this behavior lies in how Windows manages physical RAM. Beginning with Windows 10, Microsoft introduced memory compression. Instead of immediately writing inactive or rarely used memory pages to the slower page file on the hard drive or SSD—a process known as paging—Windows compresses those pages and stores them in physical RAM. This allows the operating system to fit more data into memory simultaneously, theoretically improving multitasking and performance.

However, the "System and Compressed Memory" process continuously monitors memory pressure and dynamically compresses or decompresses pages on the fly. When a memory leak occurs in a poorly coded third-party driver, a malfunctioning background service, or a faulty application, the demand on the memory manager skyrockets. The operating system enters a continuous loop of compressing and decompressing memory blocks to keep up with the erratic memory allocations, driving CPU usage to maximum capacity. Faulty storage drivers, corrupted system files, and aggressive virtual memory page file configurations can also trigger this runaway feedback loop.

## Step-by-Step Solution

Resolving high CPU usage from memory compression requires addressing the underlying memory leaks and adjusting how Windows handles virtual memory and background services. Execute the following steps sequentially to restore normal performance.

## Step 1: Run System File Checker and DISM Scans
Corrupted core operating system files can cause the memory manager to behave erratically. Repairing these files is the safest starting point.
1. Press the **Windows Key**, type `cmd`, right-click on **Command Prompt**, and select **Run as administrator**.
2. Type the following command to check the image health and press **Enter**:
   `DISM.exe /Online /Cleanup-image /Restorehealth`
3. Wait for the process to reach 100%. This may take several minutes.
4. Once completed, type the following command to scan and repair system files and press **Enter**:
   `sfc /scannow`
5. Restart the computer after the scan finishes and monitor Task Manager to see if the CPU usage drops.

## Step 2: Adjust Performance Options for Background Services
Windows allows users to prioritize processor resources for background services rather than active programs, which can occasionally stabilize the system memory manager.
1. Press the **Windows Key + R**, type `sysdm.cpl`, and press **Enter** to open **System Properties**.
2. Navigate to the **Advanced** tab and click the **Settings** button under the **Performance** section.
3. In the **Performance Options** window, click the **Advanced** tab.
4. Under **Adjust for best performance of**, ensure that **Programs** is selected rather than Background services (selecting programs keeps the CPU focused on foreground tasks, preventing the compression thread from hogging resources).
5. Click **Apply** and then **OK**.

## Step 3: Disable Fast Startup
Fast Startup is a hybrid hibernation feature designed to speed up boot times, but it frequently preserves corrupted kernel states and memory routines across reboots.
1. Press the **Windows Key**, type `Control Panel`, and press **Enter**.
2. Navigate to **Hardware and Sound** > **Power Options**.
3. Click on **Choose what the power buttons do** in the left-hand menu.
4. Click **Change settings that are currently unavailable** (administrator permissions required).
5. Uncheck the box labeled **Turn on fast startup (recommended)**.
6. Click **Save changes** and perform a complete system reboot.

## Step 4: Configure Virtual Memory (Page File) Settings Manually
Leaving the page file size set to "System managed" can cause the memory compression engine to thrash when physical RAM utilization fluctuates wildly. Setting a fixed size often resolves this.
1. Open **System Properties** again by pressing **Windows Key + R**, typing `sysdm.cpl`, and pressing **Enter**.
2. Go to the **Advanced** tab, click **Settings** under **Performance**, and select the **Advanced** tab in the new window.
3. Under the **Virtual memory** section, click the **Change...** button.
4. Uncheck **Automatically manage paging file size for all drives**.
5. Select your primary drive (usually C:), click **Custom size**, and set both the **Initial size (MB)** and **Maximum size (MB)** to the recommended value shown at the bottom of the window (or 1.5 times your total physical RAM).
6. Click **Set**, then click **OK**, and restart the computer.

## Step 5: Identify and Update Faulty Drivers
Outdated or poorly written hardware drivers—especially network interface cards (NICs) and graphics drivers—are notoriously common culprits for kernel-level memory leaks.
1. Right-click the **Start** button and select **Device Manager**.
2. Expand categories, specifically **Network adapters**, **Display adapters**, and **IDE ATA/ATAPI controllers**, looking for yellow exclamation marks.
3. Right-click your primary network or graphics driver and select **Update driver**.
4. Choose **Search automatically for drivers**. Alternatively, visit the manufacturer's official website (e.g., Intel, Realtek, NVIDIA) to download and install the latest stable driver package.

## Step 6: Disable SuperFetch (SysMain) Service
In Windows 10 and 11, the SysMain service (formerly known as SuperFetch) preloads frequently used applications into RAM. This service often interacts poorly with memory compression, driving up CPU usage.
1. Press **Windows Key + R**, type `services.msc`, and press **Enter**.
2. Scroll down the list of services and locate **SysMain** (or **SuperFetch** on older builds).
3. Right-click **SysMain** and select **Properties**.
4. Change the **Startup type** dropdown menu to **Disabled**.
5. Click **Stop** to halt the service immediately, then click **Apply** and **OK**.

## Common Mistakes

When troubleshooting this issue, users often make several counterproductive mistakes. The most frequent error is attempting to forcefully disable memory compression via Windows PowerShell commands or registry hacks that worked on older Windows 10 iterations. Microsoft has since deprecated or locked down these registry keys and commands; forcing them off often results in system instability, application crashes, or sudden Blue Screens of Death (BSOD) when physical RAM runs low.

Another common pitfall is purchasing and installing third-party "RAM booster" or "CPU optimizer" utilities. These applications run constantly in the background, consuming additional system resources and often exacerbating the memory compression loop rather than fixing the underlying leak. Relying on built-in Windows diagnostics and native configuration settings is always the safest and most effective approach.

## Prevention Tips

Preventing the "System and Compressed Memory" process from consuming excessive CPU resources relies primarily on maintaining software hygiene and monitoring memory pressure. First, regularly update your operating system and hardware drivers. Microsoft frequently patches memory management bugs in cumulative Windows updates, and hardware vendors release updated drivers that resolve kernel-level leaks.

Second, audit your installed applications and startup programs. Avoid running resource-heavy software that consistently pushes your physical RAM utilization past 85%. If your workflow regularly demands heavy memory usage—such as video editing, software development, or virtualization—consider upgrading your physical RAM capacity. Giving Windows more breathing room physically reduces the need for the operating system to aggressively compress memory blocks in the background.