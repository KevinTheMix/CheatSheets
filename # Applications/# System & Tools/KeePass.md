# KeePass

Open-source password manager with plugin extensibility and an active community.

## Quick Tips

* [Computerphile: Password Cracking](https://www.youtube.com/watch?v=7U-RbOKanYs)
* [Computerphile: How to Choose a Password](https://www.youtube.com/watch?v=3NjQ9b3pgIg)
* Websites (Hotmail, Google, Facebook, etc.) offer 2FA via phone, QR code, or in our case a **key**
  * Use that key to initialize a TOTP generator for that site (it is often offered as an alternative step further more hidden than Phone & QR Code options)
  * Also save the associated recovery codes if provided (in same KeePass entry for that site)

## Glossary

* *.kdbx* = database file with configurable settings (eg encryption & key transformation algorithms, number of iterations)
* **Emergency Sheet** = contains all important information that is required to open your database (should be printed, filled out and stored in a secure location)
* **KeePass 1.x** = C++ basis, stores DB in KDB database format (*.kdb* extension)
* **KeePass 2.x** = C# basis, stores DB in KDBX database format (*.kdbx* extension), includes extra features (Windows user account, remote/shared DB editing, many plugins)
* **Keepass2Android** = Android
* **KeePassDX** = FOSS KeePass fork designed for Android, writen in Kotlin/Java/C
* **KeePassX** = FOSS cross-platform (runs natively on Linux/macOS/Windows) KeePass clone written in C++/Qt libraries, no longer developed (since 2021)
* **KeePassXC** = FOSS KeePassX fork, actively maintained

## Menus

* **File**
  * *Database Settings…* > *Security*
    * *Key transformation* = Argon2id > Argon2d > AES-KDF (from best to worse)
    * *Iterations* = 10000077 (depends on the DB file itself)
  * *Print* > *Print Emergency Sheet…*
  * *Import* = pulls data one-way into currently open database
  * *Synchronize* = two-way merge so both copies end up identical (see [Synchronization](https://keepass.info/help/v2/sync.html))
* **Find** > *History…*
* **Tools**
  * *Generate Password…*
    * Length = 20 characters
    * Upper-case, Lower-case, Digits, Underline (`_`)
    * Special
      * include `%!&@#~$*`
      * include `!&@#~$*`
      * include `#$`
    * Brackets
  * *Options*
    * Security > *Lock workspace after global user inactivity (seconds)*
    * Interface (1) > *Minimize to tray instead of taskbar*
    * Interface (2) > *Esc keypress in main window*
    * Advanced > *Automatically save when/after …*

## [Plugins](https://keepass.info/plugins.html)

Place plgx plugin files in *C:\Program Files\KeePass Password Safe 2\Plugins*

* [Kee](https://www.kee.pm) = browsers extension performing DOM manipulation to generate, save & auto-fill passwords (requires *KeePassRPC*)
* [KeeAnywhere](https://keeanywhere.de) = open/save DBs directly in cloud storage (Google Drive, OneDrive, Dropbox, S3…) without a sync client, with offline cache & auto-backup
* [KeePassRPC](https://keepass.info/plugins.html#keepassrpc) = Used to communicate with the FireFox extension
* [KeeOtp2](https://github.com/tiuub/KeeOtp2) = 2FA (TOTP) for KeePass (desktop)
* [Keepass apps for Android](https://github.com/PhilippC/keepass2android/blob/master/docs/Comparison-of-Keepass-apps-for-Android.md)
  * *Keepass2Android* vs *Keepass2Android Offline* (both have built-in TOTP)
