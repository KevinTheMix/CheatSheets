# KeePass

Open-source password manager with plugin extensibility and an active community.
Saves its data in a .kdbx file, that can be published to the cloud, as long as its master password is strong.

## Quick Tips

* [Computerphile: Password Cracking](https://www.youtube.com/watch?v=7U-RbOKanYs)
* [Computerphile: How to Choose a Password](https://www.youtube.com/watch?v=3NjQ9b3pgIg)
* Websites (Hotmail, Google, Facebook, etc.) offer 2FA via phone, QR code, or in our case a **key**
  * Use that key to initialize a TOTP generator for that site (it is often offered as an alternative step further more hidden than Phone & QR Code options)
  * Also save the associated recovery codes if provided (in the same KeePass entry for the site)

## Glossary

* **KeePass 1.x** = C++ basis, stores DB in KDB database format (*.kdb* extension)
* **KeePass 2.x** = C# basis, stores DB in KDBX database format (*.kdbx* extension), includes extra features (Windows user account, remote/shared DB editing, many plugins)
* **Keepass2Android** = Android
* **KeePassDX** = FOSS KeePass fork designed for Android, writen in Kotlin/Java/C
* **KeePassX** = FOSS cross-platform (runs natively on Linux/macOS/Windows) KeePass clone written in C++/Qt libraries, no longer developed (since 2021)
* **KeePassXC** = FOSS KeePassX fork, actively maintained

## API

* **File** > *Database Settings…* > *Security*
  * *Key transformation* = Argon2id > Argon2d > AES-KDF (from best to worse)
  * *Iterations* = 10000077 (depends on the DB file itself)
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
* [KeePassRPC](https://keepass.info/plugins.html#keepassrpc) = Used to communicate with the FireFox extension
* [KeeOtp2](https://github.com/tiuub/KeeOtp2) = 2FA (TOTP) for KeePass (desktop)
* [Keepass apps for Android](https://github.com/PhilippC/keepass2android/blob/master/docs/Comparison-of-Keepass-apps-for-Android.md)
  * *Keepass2Android* vs *Keepass2Android Offline* (both have built-in TOTP)
