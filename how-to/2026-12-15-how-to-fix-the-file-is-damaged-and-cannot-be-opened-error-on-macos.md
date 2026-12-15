---
title: "How to Fix \"The file is damaged and cannot be opened\" Error on macOS"
date: "2026-12-15T07:20:06.163Z"
slug: "how-to-fix-the-file-is-damaged-and-cannot-be-opened-error-on-macos"
type: "how-to"
description: "Learn how to easily fix the frustrating \"The file is damaged and cannot be opened\" error on macOS using Terminal commands and Gatekeeper settings."
keywords: "mac error file is damaged and cannot be opened, fix mac file damaged error, macos gatekeeper workaround, terminal xattr command mac"
---

## Problem Explanation

Few things are more frustrating than downloading an application or a document on your Mac, double-clicking it to open, and being instantly stopped by a frustrating dialog box. The message reads: **"The file is damaged and cannot be opened. You should move it to the Trash."** 

Often, this happens right after you download a legitimate software installer, a utility tool, or an older application from the internet. Despite the alarming wording of the prompt, the file itself is rarely actually corrupted or broken. Instead, your Mac is refusing to open it due to built-in security features designed to protect your system from untrusted software. 

## Why It Happens

The root cause of this error is a macOS security feature called **Gatekeeper**, working in tandem with an attribute known as a **quarantine flag**. When you download any file from the internet using a web browser or a third-party app, macOS automatically attaches a metadata tag to that file identifying it as coming from an untrusted or unknown source. 

If the application is not downloaded directly from the official Mac App Store, or if the developer does not have a paid and properly configured developer ID recognized by Apple, macOS triggers a safeguard. However, because Apple's security policies have become increasingly strict over the years, legitimate open-source software, older applications, or niche utilities often get falsely flagged. The operating system defaults to assuming the file is unsafe and presents the "damaged" warning message to scare you into deleting it, even though the file code is completely intact.

## Step-by-Step Solution

You can easily bypass this false-positive error by instructing macOS to remove the quarantine flag or by temporarily adjusting your security settings. Here is how to fix the problem step-by-step.

### Step 1: Open the Terminal Application
To fix the file metadata, you will need to use the command line. Press **Command + Spacebar** to open Spotlight Search, type `Terminal`, and press **Return** to open the Terminal application. You can also find it by navigating to **Finder > Applications > Utilities > Terminal**.

### Step 2: Type the Removal Command
In the Terminal window, type the `xattr` command to remove the quarantine attribute. Type `xattr -cr ` (make sure to include a space after `-cr`). Do not press Enter just yet. 

### Step 3: Drag and Drop the Problem File
To avoid typing out a long file path and risking typos, simply click and drag the problematic file or application from your Finder window or Desktop and drop it directly into the Terminal window. The file path will automatically populate right after the command you typed in the previous step. Your command should look something like this:
`xattr -cr /Users/username/Downloads/ExampleApp.app`

### Step 4: Execute the Command
Press **Return** on your keyboard to run the command. If the file is located in a protected system directory, you may need to type your Mac's login password (note that characters will not show on the screen as you type them for security reasons) and press **Return** again. If the command runs silently with no error messages returned, it means the quarantine flag was successfully wiped.

### Step 5: Check Your Gatekeeper Security Settings
If you prefer a graphical method or if the command line did not resolve the issue, open **System Settings** (or System Preferences on older macOS versions), navigate to **Privacy & Security**, and scroll down to the **Security** section. If a recently blocked app was just prevented from opening, you will often see a notice stating that the application was blocked because it is from an unidentified developer, accompanied by an **Open Anyway** button. Click that button to bypass the restriction.

### Step 6: Launch the File Normally
Return to the application or file in Finder and double-click it. macOS will prompt you one final time asking if you are sure you want to open an application downloaded from the internet. Click **Open**, and the file will launch normally without throwing the "damaged" error message.

## Common Mistakes

When trying to resolve this issue, people often make a few common mistakes that lead to unnecessary frustration. The biggest mistake is blindly trusting the error message and immediately deleting the file, assuming it is actually corrupted. If you downloaded the file from a trusted developer's official website, the file is safe, and you should not throw it away.

Another common pitfall is forgetting to include the space between the `-cr` flag and the file path in the Terminal command, which results in a syntax error. Additionally, users sometimes try to drag the file into Terminal *before* typing the command, which will not yield the correct syntax. Always type the command prefix first, leave a trailing space, and then drop the file into the window.

## Prevention Tips

To minimize the chances of encountering this error in the future, always download your software directly from the developer's official website or trusted repositories like GitHub. Avoid third-party download aggregation sites, which often bundle unwanted adware or modify installers, triggering harsher security responses from macOS.

If you frequently work with open-source tools, developer builds, or legacy applications that consistently trigger Gatekeeper, you can manage your workflow more efficiently by keeping the Terminal command handy or by using reputable package managers like Homebrew, which handle application installations and metadata management automatically in the background.