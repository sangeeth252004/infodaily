---
question: "Where does a web browser store its local cache data on a Windows 10 computer?"
answer: "On a Windows 10 computer, web browsers store their local cache data inside specific user profile directories on the primary drive. Each browser uses its own dedicated folder to save temporary files, images, and scripts retrieved from visited websites."
date: "2026-12-19T07:45:18.975Z"
slug: "where-does-a-web-browser-store-its-local-cache-data-on-a-windows-10-computer"
keywords: "Windows 10, web browser cache, AppData directory, Chrome cache location, Firefox cache, Edge temporary files, browser storage"
---

### Default Storage Locations
Modern web browsers isolate their temporary files within the logged-in user's `AppData` directory. Because `AppData` is a hidden folder by default, users must enable hidden items in File Explorer or type the path directly into the address bar to access these locations.

* **Google Chrome:** `C:\Users\[Username]\AppData\Local\Google\Chrome\User Data\Default\Cache`
* **Mozilla Firefox:** `C:\Users\[Username]\AppData\Local\Mozilla\Firefox\Profiles\[ProfileName]\cache2`
* **Microsoft Edge:** `C:\Users\[Username]\AppData\Local\Microsoft\Edge\User Data\Default\Cache`

### Purpose of the Local Cache
The cache functions as a temporary storage repository designed to speed up browsing performance. When a user visits a webpage, the browser downloads static assets like logos, stylesheets, and scripts to the local drive. On subsequent visits, the browser loads these assets from the local machine rather than downloading them again from the web server.

### Example of Customization
While the default path relies on the `C:` drive, administrators and advanced users can relocate these files. For instance, a user can create a symbolic link (symlink) to redirect the Chrome cache folder to a secondary `D:` drive to conserve solid-state drive (SSD) space.

### Limitations and Edge Cases
Several factors can alter how and where cache data is stored:
* **Custom Installation Paths:** Enterprise deployments or manual installer configurations during setup can place browser data on a different drive or partition.
* **Profile Management:** Users with multiple profiles or guest accounts will find their cache data isolated in subfolders named accordingly, rather than the default `Default` directory.
* **Temporary Files Deletion:** Automated maintenance software, disk cleanup utilities, or privacy extensions frequently clear these directories, meaning cache contents are volatile and subject to sudden deletion.