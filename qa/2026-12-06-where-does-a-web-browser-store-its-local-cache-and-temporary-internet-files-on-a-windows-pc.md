---
question: "Where does a web browser store its local cache and temporary internet files on a Windows PC?"
answer: "On a Windows PC, web browsers primarily store their local cache and temporary internet files within hidden user profile directories on the main system drive. Each browser, such as Google Chrome, Mozilla Firefox, or Microsoft Edge, maintains its own specific folder structure inside the logged-in user's AppData directory."
date: "2026-12-06T10:12:39.264Z"
slug: "where-does-a-web-browser-store-its-local-cache-and-temporary-internet-files-on-a-windows-pc"
keywords: "web browser cache, temporary internet files, Windows PC storage, AppData Local, Google Chrome cache, Microsoft Edge cache, Mozilla Firefox cache"
---

### Location by Browser
While Windows manages system-wide temporary files in the `C:\Windows\Temp` folder, modern web browsers store cached assets—like images, scripts, and web pages—inside the user's specific profile path. The default root directory for this data is `C:\Users\[Username]\AppData\`, which is hidden by default in File Explorer.

* **Google Chrome:** `C:\Users\[Username]\AppData\Local\Google\Chrome\User Data\Default\Cache`
* **Microsoft Edge:** `C:\Users\[Username]\AppData\Local\Microsoft\Edge\User Data\Default\Cache`
* **Mozilla Firefox:** `C:\Users\[Username]\AppData\Local\Mozilla\Firefox\Profiles\[Profile_Name]\cache2`

### Purpose of the Cache
The browser cache reduces bandwidth usage and speeds up page loading times. When a user visits a website, the browser downloads static elements such as logos, stylesheets, and frequently accessed scripts. On subsequent visits, the browser loads these assets locally rather than downloading them again from the web server.

### Example
If a user named "John" wants to inspect Google Chrome's temporary storage, he must first enable "Hidden items" in Windows File Explorer. He then navigates to `C:\Users\John\AppData\Local\Google\Chrome\User Data\Default\Cache` to view or delete the raw cached files.

### Limitations and Edge Cases
The default storage paths change if the user manually relocates their user profile directories during the initial Windows installation or utilizes directory junction points. Furthermore, users running portable browser versions store their cache within the specific folder where the portable application is extracted, rather than the standard AppData directory. Extensions and third-party cleanup utilities can also alter or clear these default paths automatically.