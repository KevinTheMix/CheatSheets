# Windows

* [Microsoft Windows Download](https://www.microsoft.com/software-download)

## Quick Tips

* *con.txt* file = [forbidden file name](https://www.reddit.com/r/todayilearned/comments/a0zht/til_that_you_cant_create_a_file_in_windows_called/c0fcr5n)
* *nul.txt* & *foo* = [forbidden file names](https://old.reddit.com/r/programming/comments/9bzrx/wtf_the_maximum_path_length_in_win32_is_260_chars)
* Search by file size = `size: >1000MB AND < 3GB` (or `size:` and select listed proposition)
* View current **CD Key**
  * CMD = `wmic path softwareLicensingService get OA3xOriginalProductKey`
  * PowerShell = `(Get-WmiObject -query 'select * from SoftwareLicensingService').OA3xOriginalProductKey`
  * Registry = `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SoftwareProtectionPlatform` > *BackupProductKeyDefault*
* [How to turn a PC into a Wi-fi hotspot](http://www.reddit.com/r/YouShouldKnow/comments/2bqfvi/ysk_how_to_turn_your_pc_into_a_wifi_hotspot)
* Create an invisible/hidden folder = name a folder `" "` (ie a no-Break Space, CharMap *U+00A0*, *Alt+255* or *Alt+0160*), then change folder icon to a blank one
* `Shift + Right-Click` = old context menu (alternatively, run `reg add HKCU\Software\Classes\CLSID{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32 /ve /d "" /f` as admin)

## Glossary

* *.bat* = old legacy DOS/Win9x-era script (for compatibility)
* *.cmd* = newer Windows NT-specific style script for modern Windows command (ie *cmd.exe*) processor
* **BitLocker** = logical volume & full disk encryption (FDE) using a Volume Master Key (VMK), ie everything is encrypted including OS itself
* **BitLocker To Go** = encrypt removable USB flash drives
* **Encrypting File System** (EFS) = NTFS 3.0 feature providing FS-level encryption to specific files/folders (using user username/password, while OS is running, in file/folder Properties > (Attributes:) Advanced)
* **Hyper-V** = native hypervisor for (Windows 8+, Pro & Enterprise editions), which can create VMs (eg required to run Linux Containers)
  * Hyper-V containers don't share host OS kernel, they each run in its own separated (optimized) VM (kernel), providing better isolation
* **Integrated Windows Authentication** (IWA) = authentication method that uses logged-in user's domain credentials (Kerberos/NTLM) for silent SSO into apps (eg user must not re-login into WPF app)
* **Microsoft Copilot** = Windows-integrated LLM based on OpenAI GPT-4/5 developed by Microsoft AI, replacing discontinued Cortana
* **Microsoft Defender** (aka **Windows Defender**) = replaces Microsoft Security Essentials from Win 8
* **Microsoft Graph** = central REST API gateway (ie <https:///graph.microsoft.com>) into Microsoft 365 & related Microsoft cloud services (eg Outlook, Excel, Teams, SharePoint, OneDrive, OneNote, Entra ID, Intune, To Do)
* **Microsoft PowerToys** = free open-source official utilities to help power users & developers (advanced paste, always on top, keep awake, color picker, file locksmith)
* **MSMQ** (Microsoft Message Queuing) = native message queueing (between applications/machines) system (uses disk-backed queues for durability, mostly considered legacy)
* **Reliability Monitor** = review computer reliability/problem history
* **Safe Mode** (FR: Mode Sans Échec) = loads bare minimum OS to troubleshoot/remove malware
* **Sysinternals** = various semi-official Microsoft system utilities (Process Explorer, Windows Task Manager, Autoruns, RootkitRevealer, defragmentation tools)
  * *sdelete* = securely delete files
* **User Account Control** (UAC) = popup dialog when an action requires elevated privilege (user must be logged as admin or be presented with credentials, exactly à la Unix `sudo`)
* **Windows ADK** (Assessmant & Deployment Kit) = create your own Windows PE
* **Windows Features** = turn Windows features on/off (Windows Media Player Legacy, MSMQ, Print to PDF, XPS, PowerShell, WSL)
* **Windows Hello** = sign-in options (facial, fingerprint, PIN, physical security key, password, picture)
* **Windows Hypervisor Platform** = API layer that allows hypervisor-based virtualization (used eg by WSL2, Docker Desktop)
* **Windows PE** (Pre-installation Environment) = recovery console booted from CD/DVD/USB when even Safe Mode isn't available, able to repair boot records/sectors
* **Windows Recovery Environment** = GUI-based recovery menu loaded before OS is loaded (eg repair startup, restore system, uninstall updates, Command Prompt **warning** with full FS access)
  * Access via *Settings > System > Recovery > Advanced startup > Restart now* (or hold `Shift` while clicking Restart)
* **Windows Subsystem for Linux** (WSL) = component that allows use of a Linux environment from within Windows without a full VM or dual boot, requires a distribution to be downloaded & installed
  * **WSL 1** = uses a compatibility layer to run Linux (ELF) executables via Linux system calls implemented in Windows kernel
  * **WSL 2** = uses a real Linux kernel via a managed VM (Hyper-V)
* **Windows Terminal** = a tabbed GUI-based terminal emulator (click the `v` to access various consoles/shells)
  * `Ctrl + Shift + F` = search in terminal content

### Network

* Shares ending with *$* are hidden (from discovery, but can be still accessed by name)
* **Active Directory** (AD) = LDAP-based directory service for Windows domain networks using a number of standardized protocols to provide a variety of network services (eg DNS-based naming)
* **Active Directory Federation Services** (ADFS) = provides claims-based SSO across organizational boundaries
* **NTFS** = per user/group permissions on local file system (in file/folder Properties > Security)
  * Same file/folder may be accessed from outside as a network share, and therefore have share permission (more restrictive permissions win)
* **NTLM** (New Technology LAN Manager) = obsolete Microsoft security protocols suite providing authentication, security, confidentiality (vulnerable to brute-force attacks)
* **Organizational Unit** (OU) = keep very large DB organized by subdividing related entities into groups (appearing as folders) of users, computers, countries, states, buildings, departments
* **Security Group** = logical grouping of users together to simplify their permission attribution (ie by whole group)
* **SID** (Security IDentifier) = Windows NT OS family unique, immutable identifier of a user account, user group, or other security principal
* **Windows Domain** = business network configuration, with centralized authentication & device access
* **Windows Workgroups** = home network configuration, logical groups of network devices that act as standalone systems, each peers connecting with their own set of ID/password

* *hosts* (file) = local DNS rules file (edit in `C:\Windows\System32\drivers\etc` with admin privileges, then run `ipconfig /flushdns`)

### Versions

* **Windows XP** end-of-support = 08/04/2014
* **Windows Vista** end-of-support = 11/04/2017
* **Windows 7** end-of-support = 14/01/2020
* **Windows 8** end-of-support = 12/01/2016 (unusually quickly upgraded to Windows 8.1)
* **Windows 8.1** end-of-support = 10/01/2023 (service pack for Windows 8)
* **Windows 10** end-of-support = 10/10/2025
* **Windows 11 Home** = core Windows experience, app store, gaming (S mode restricts app installation to app store)
* **Windows 11 Pro** = Bitlocker, Domains/Group Policy management, Hyper-V, Remote Desktop host (**Pro for Workstations** for server-grade hardware support)
* **Windows 11 Enterprise** = all Pro features plus advanced security, mangement, deployment, update controls
* **Windows 11 Education** = similar to Enterprise
* **Windows 11 SE** (deprecated) = low-cost devices in education (support end 2026.10)

## Shortcuts

* `Alt + Left/Right` = go back/forward
* `Alt + Up`  = go folder up one level
* `Alt + Winkey` = window menu (Restore, Minimize, Maximize, Close)
* `Ctrl + Alt + Arrow` = rotate Screen
* `Ctrl + Arrows` = move cursor in folder while keep current files selection
  * `Space` = add file to selection
* `Ctrl + Esc` == `Winkey`
* `Ctrl + Shift + N` = create new folder
* `Ctrl + Shift + V` = paste without formatting
* `Ctrl + Wheel` (in a folder window) = cycle through window views
* `Shift + F10` = right-click (at cursor location)
* `Shift + F10` (during install) = open command prompt
* `Shift + Restart` = access Advanced Startup Options (ASO Boot Menu)
* `F8` (during booting) = VGA mode (works with any monitor)
* `Winkey + +` = Magnifier
* `Winkey + Left/Right/Up` = move Window around desktop
* `Winkey + Shift + Left/Right` = send Window to other screen
* `Winkey + Space` = peek at desktop (make all winkey transparent)
* `Winkey + <#>` = open docked application
* `Winkey + Ctrl + <#>` = hides all instances of docked application
* `Winkey + Shift + <#>` = open docked application in new Window
* `Winkey + Ctrl + Shift + <#>` = opens docked application as admin in new window
* `Winkey + (Shift +) Tab` = window switching & virtual desktops
* `Winkey + Pause/Break` = System Properties
* `Winkey + Space` = Change language (à la `Alt + Shift`)
* `Winkey + ,` = peek at desktop (while Winkey is held)
* `Winkey + ;` = emojis & more
* `Winkey + A` = quick settings (Wi-Fi, Flight mode, Night light, Mobile hotspot, Accessibility, Volume, Project)
* `Winkey + B` = focus on system tray
* `Winkey + C` = Copilot (substitute for physical Copilot key)
* `Winkey + D` = show Desktop
* `Winkey + G` = Game capturing
* `Winkey + H` = Microsoft Speech Services (voice typing)
* `Winkey + I` = Settings
* `Winkey + K` = Miracast
* `Winkey + L` = lock workstation
* `Winkey + M` = minimize all windows (except full-screen)
* `Winkey + N` = Notifications
* `Winkey + P` = Project (quick selection)
* `Winkey + R` = Run
* `Winkey + S` = Search
* `Winkey + T` = focus on dock applications
* `Winkey + U` = Accessibility settings
* `Winkey + V` = Clipboard history
* `Winkey + W` = window tiling
* `Winkey + X` = Start Menu shortcuts
* `Winkey + Z` = desktop Widgets
* `Winkey + Ctrl + Left/Right` = Switch Virtual Desktop
* `Winkey + Shift + S` = Snipping Tool (screenshots & color picker)
* `Multi-select Files > Rename` = group renaming
* `Drag (file) + Ctrl/Shift/Alt` = copy/move/shortcut
* `Drag (file) to <program>.exe` = open file with program
* `Drag (file) to (opened/pinned) program in Windows Bar` = pin the file to that program's Windows bar tab's (right-click) context menu
* `Drag (file) to command prompt` = pastes file path

### Mouse

* `2 fingers` = Scroll
* `3 fingers up` == `Windows + Tab`
* `3 fingers Left/Right` == `Alt + Tab`
* `3/4 fingers down` = Minimize everything
* `4 fingers left/right` = Cycle virtual desktop
* `Middle-click docked app` = open docked application in new Window
* `Middle-Click docked app thumbnail` = closes app instance

## Run (Win +R or Start Menu)

* `Ctrl + Shift + Enter` = Run as administrator
* *%APPDATA%* = `C:\Users\<user>\AppData\Roaming\`
* *%LOCALAPPDATA%* = `C:\Users\<user>\AppData\Local\`
* *%TEMP%* = `C:\Users\<user>\AppData\Local\Temp`
* *%USERPROFILE%* or simply `.` = user folder
* *%WINDIR%* = Windows folder

* `appwiz.cpl` = Programs & Features (add/uninstall an application)
* `certmgr.msc` = Certificates (Current User)
* `certlm.msc` = Certificates (Local Computer)
* `cleanmgr` = Disk Cleanup
* `compmgmt.msc` = Computer Management (Event Viewer, Shared Folders, Disk Management, Services)
* `control(.exe)` = Control Panel
  * `control srchadmin.dll` = Indexing Options (delete & rebuild index)
  * `control userpasswords2` = User Accounts (& passwords)
  * Set view to small icons
* `devmgmt.msc` = Device Manager
* `dxdiag` = DirectX Diagnostic Tool
* `eventvwr(.msc)` = Event Viewer
* `explorer .` = open explorer window at current path
* `gpedit.msc` = Local Group Policy Editor (ie granular rules/permissions)
* `gpmc.msc` = Group Policy Management Console (ie enterprise-wide policies, integrated with AD)
* `inetcpl.cpl` = Internet Properties
* `lusrmgr.msc` (Local Users and Groups) = manage admin, regular & guest users, and their groups
* `mmc(.exe)` (Microsoft Management Console) = customizable view of system properties (event viewer, certificates, tasks, performances, policies)
* `msconfig` = System Configuration (Boot, Services, Startup)
* `msinfo32` = System Information (Hardware Resources, Components aka devices, Software Environment eg drivers, environment variables, print jobs)
* `mstsc(.exe)` = Remote Desktop Connection
* `optionalfeatures` = Turn Windows features on or off
* `perfmon(.msc)` (Performance Monitor) = customizable long-term OS metrics/statistics with save-able reports & alerts/automated actions
* `pnputil` = drivers/Plug&Play utility (can force-delete drivers, run as admin)
* `regedit` = Registry Editor (export/restore to a *.reg* file)
  * *HKEY_CLASSES_ROOT*
  * *HKEY_CURRENT_USER*
  * *HKEY_LOCAL_MACHINE*
  * *HKEY_USERS*
  * *HKEY_CURRENT_CONFIG*
* `resmon` = Resource Monitor (CPU, Disk, Memory, Network)
* `services(.exe)` = component services, Event viewer, Windows Services
* `services.msc` = Services
* `shell:appsfolder` = opens Apps folder (Windows 10+ only)
* `shell:startup` = opens Startup folder (Windows launch applications)
* `taskmgr -d` = *classic* Task Manager
* `taskschd.msc` (Task Scheduler) = run applications at a particular date/time & on a recurring basis
* `tpm.msc` = Trusted Platform Module (TPM) Management
* `winver` = About Windows (version, build, etc)

## [Cmd.exe](https://en.wikipedia.org/wiki/Cmd.exe#Windows_NT_family)

Commands are fully case-insensitive.

* `@` = suppresses command echoing (*obsolete*, eg in old scripts, `@echo off` was used to prevent displaying *echo off* once before command effect applies)

* `arp` = display/modify IP-to-Physical (ie MAC) address translatin tables used by Address Resolution Protocol (ARP)
  * `-a` = display current ARP entries
* `cd` or `chdir` = change directory (`\` for root folders, hit tab to cycle)
* `certutil -hashfile <file> [MD5|SHA256]` = generates checksum for given file using provided algorithm
* `chkdsk (<volume>)` (*as admin*) = check (current if none specified) disk
  * `/f` = scan & fixes errors (requires volume not in use, or run at next start)
  * `/r` = locate bad sectors, one by one (much longer, implies `/f`)
* `cls` = clear screen
* `cmdkey` = creates/displays/deletes stored user names & passwords
  * `/list` = lists available credentials
* `copy <file(s)> <destination>` = copy one or more files (destination can be a file or volume)
  * `/b <image> + <hidden> <destination>` = hide file in an image file (destination image must be same extension/type as input)
  * `/v` = verifies files are written correctly (ie files diff source vs destination)
  * `/y` = suppresses overwrite existing file warning (ideal for non-interactive scripts)
* `date`
* `defrag <volume>` = degragmenter
* `del <file(s)>` = delete one or more files
* `dir` = lists files (`/B` show only names)
* `diskpart` (**Microsoft DiskPart**, *as admin*) = disk/partition/volume management CLI utility (`help` to list available commands)
  * `list disk` = displays (physical) disks (with size)
  * `list partition` = displays partitions on selected disk
  * `list volume` = displays volumes (with letter, label, FS, size)
  * `select disk <#>` = shift focus on an object
  * `select partition <#>`
  * `select volume <#|letter>`
  * `delete partition override` (**Warning: Danger**)
* `echo` = indicate whether prompt is on/off
  * `<on|off>` = toggles prompt on/off
  * `<value>` = display a value
  * `%<variable>%` = display a variable
* `for %i in (<pattern>) do <statement>` (pattern can be files/strings of fixed words eg `(Debug Release)` or matching expression eg `(*.json)`)
* `format <volume>` (*as admin*) = format volume (`/FS:<filesystem>` uses given filesystem ie FAT, FAT32, exFAT, NTFS, UDF, ReFS)
* `goto <label>` goes to `:<label>`
* `gpresult` = displays AD policies information for a target user & computer
  * `/r` = shows Resultant Set of Policy aka RSoP summary
* `gpupdate /target:<computer|user> (/force)` = update multiple Group Policy settings (synchronizes latest group-wide changes)
* `help (<command>)` = list available commands or display help on given command (similar to `/?`)
* `hostname` = displays current device name (can be changed in System Settings)
* `if <condition> <statement>` (condition can be eg `exist <path>`)
* `md` or `mkdir` = make directory
* `mklink <source> "<target path>"` = creates a symbolic link
  * `/D` = directory
  * `/J` = directory junction (ie a symbolic link for directories)
  * `/H` = hard link (not symbolic)
* `netstat - ano` = affiche les connexions réseaux actives
* `nslookup (<host|ip> (<dns resolver up))` = query any (CNAME, NS, SOA, TXT) DNS records (interactve mode without arguments)
* `pause`
* `powercfg` = power system settings (eg `/A` lists available sleep states)
* `rd` or `rmdir` = remove directory
* `robocopy <source> <destination> (/MIR)` (**Robust File Copy for Windows**, included with Windows 10/11) = copy with many more options (eg retries, `MIR` copies complete directory tree)
* `set` = list environment variables
  * `set <VAR>=<value>` = assign environment variable (local to current session)
  * `set <VAR>=` = unassign variable
  * `setlocal` & `endlocal` = declares a scope in a script for defining environment variables undone at scope (or script) end
  * `setx <VAR> "<value>"` = sets variable permanently in user's environment (outlives current command prompt session, `/M` to make it system-wide with admin rights)
* `sfc (/scannow)` (System File Checker aka **Resource Checker**) = scan integrity of all protected system files & replace incorrect with correct Microsoft versions
* `start` = launch a new process (à la Unix `bash`)
* `time`
* `type <file(s)>` = display contents of text (or not) file(s)
* `where <command(s)>` = display command paths (searching via wildcarded patterns)
* `whoami` = displays user name (in NTLM format eg *domain\username*), group, SID, privileges (`/all`)
* `winget` (**Windows Package Manager**) = FOSS package manager CLI for Windows 10+ to install applications (2020)
* `wsl` (Windows Subsystem for Linux) = run a GNU/Linux environment in Windows 10+ (without VM/dualboot)
  * `--install` = initialize (run as admin)
  * `--install (-)-d(istribution) <distro>` = install given distribution
  * `--unregister <distro>` = irreversibly deletes distro & its filesystem (also via Windows Settings > Installed Apps > Uninstall)

### Network

* `ipconfig` = display IP configuration (IP address, default gateway, subnet mask)
  * `/all` = show full detailed configuration information
  * `/flushdns` = purges DNS Resolver cache
  * `/release(6) (<connection>)` = release IPv4(/6) addresses for matching (with `*` wildcard) or all adapters
  * `/renew(6) <adapter>` = renew IPv4(/6) addresses for matching (with `*` wildcard) or all adapters
* `net` = Windows network commands
  * `send <message>` = send messages (via NetBIOS) to other users/computers (until Windows XP)
  * `stop spooler` = stops printer jobs queue (then `cd \windows\system32\spool\printers`, then  `del *.*`, then `net start spooler`, then go to Printers window & hit `F5` to refresh)
  * `use <new_volume> \\<share>` = maps/mounts a network share to a drive letter (ie set shared network folder as local volume, à la Unix `mount`)
  * `user (<user>) (* /domain)` = view user account information & reset passwords
  * `view \\<server>` or `view /workgroup:<workgroup>` = view network resources
* `netsh` (Network Shell) = CLI to reset config, change IP address, or edit wireless settings (eg SSID)
  * `winsock reset` = reset TCP/IP stack to default known-good parameters to resolve issues
  * Certificate Registration = `netsh http <option>`
    * `show urlacl`
    * `show sslcert`
    * `add urlacl url=https://+:8081/ user=Everyone` (or `"Tout le monde"` with spaces)
    * `add urlacl url=https://+:8081/ user=<domain>\<user>`
    * `add sslcert ipport=0.0.0.0:8081 certhash=<hash> appid=<GUID> certstorename=MY`
    * `delete urlacl url=https://+:8081/`
    * `delete sslcert ipport=0.0.0.0:8081`
* `netstat` (Network Statistics) = display active connections
  * `-a` = all connections & listening ports
  * `-b` (*as admin*) = show executables involved in creating each connection
  * `-n` = does not DNS-resolve foreign addresses & port numbers (ie display in numerical form)
* `nslookup` = name server lookup from DNS servers (CName, IP addresses, cache timers)
* `pathping` = runs traceroute to establish a map, then runs ping at each hop (25s per hop) to measure round-trip time & packet loss
* `ping <host>` = ping host to determine round-trip time (uses ICMP, `-t` indefinitely)
* `tracert` = determines route a packet takes to a destination (uses ICMP)
  * `-h <#>` = specifies TTL (ie number of hops/routers)
  * For each hop/router, (by default) three round-trip measurements are sent (*** is a lost packet, as some routers don't reply to ICMP requests - but it still goes through them)
