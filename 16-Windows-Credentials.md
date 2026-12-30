### 1. Local Windows Credentials & SAM Database

* **Storage & Format:** Local credentials are stored in the Security Account Manager (SAM) database (`C:\Windows\System32\config\SAM`) as **NTLM hashes** (based on the MD4 algorithm), which can be reused across machines sharing the same local credentials.


* **RID 500 (Administrator):** Every account has a Security Identifier (`S-R-I-S`). The built-in local Administrator account always ends in Relative Identifier (RID) **500**. It is disabled by default on desktop editions (Vista+) but enabled on servers; admins often enable it on desktops with a shared password.


* Check via PowerShell/WMI: `[wmi] "Win32_userAccount.Domain='$env:computername',Name='Administrator'"`.




* **Extracting the Locked SAM & SYSTEM Files:** Because `SYSTEM` holds an exclusive lock on both `SAM` and `SYSTEM` (which holds the RC4 or AES-1607+ encryption keys for SAM), they cannot be copied directly. Workarounds include:


1. **Physical access:** Booting from a Linux live USB.


2. **Volume Shadow Copy (VSS):** Create a snapshot via `wmic shadowcopy call create Volume='C:\'` (works on Windows 10, unlike `vssadmin create shadow` which is server-only), list it with `vssadmin list shadows`, and copy `SAM` and `SYSTEM` from `\\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\windows\system32\config\` using `cmd.exe` (not PowerShell).


3. **Registry Hives:** Export via `reg save HKLM\sam <path>` and `reg save HKLM\system <path>` (requires admin privileges).




* **Decrypting Hashes:** Transfer `SAM` and `SYSTEM` to Kali and use **Creddump7** (`python pwdump.py system sam`) or **Mimikatz** to extract the NTLM hashes.



### 2. Hardening the Local Administrator Account (GPP & LAPS)

* **Group Policy Preferences (GPP):** Introduced in Server 2008 to centrally manage local admin passwords via XML files in `SYSVOL`. Although AES-256 encrypted (`cpassword`), Microsoft published the private key on MSDN, making them trivially decryptable with tools like `Get-GPPPassword`. Patch **MS14-025** blocked creating new GPP passwords, though legacy files may still exist in the wild.


* **LAPS (Local Administrator Password Solution):** Released in 2015 to store unique, rotating cleartext local admin passwords in Active Directory on computer objects using two attributes:


* `ms-mcs-AdmPwd` (confidential; requires specific read permissions)
* `ms-mcs-AdmPwdExpirationTime`


* **Enumerating LAPS:** Using `LAPSToolkit.ps1` (with PowerShell `-exec bypass`):


* `Get-LAPSComputers`: Lists LAPS-managed hosts, expiration times, and passwords (if the current user has read rights).


* `Find-LAPSDelegatedGroups`: Identifies AD groups with read permissions to LAPS attributes.


* `Get-NetGroupMember -GroupName "<Group>"` (PowerView): Enumerates users inside those delegated groups (e.g., help desk or admins) to target for compromise.





### 3. Access Tokens & Privileges

* **Token Structure:** Created by the kernel upon authentication, stored in kernel space, and tied to a user's SID.


* **Integrity Levels:** *Low* (sandboxes/browsers), *Medium* (regular users), *High* (elevated admins), and *System* (SYSTEM services). A lower-integrity process cannot modify a higher-integrity process.


* **UAC & Split-Token Admins:** Local admins receive two tokens—a Medium-integrity token by default, and a High-integrity elevated token used when running as administrator.


* **Privileges:** Controlled by two bitmasks in the token (present vs. enabled/disabled). View them with `whoami /priv`. Present-but-disabled privileges can be enabled dynamically using the Win32 `AdjustTokenPrivileges` API; new privileges added via `LsaAddAccountRights` or `secpol.msc` only take effect after a new logon session.


* **Token Types:**
* *Primary Token:* Assigned to a process from the user's logon session.


* *Impersonation Token:* Allows acting on behalf of another user across four levels: *Anonymous*, *Identification* (enumeration only), *Impersonation* (act as client locally), and *Delegation* (act as client across multiple machines).





### 4. Privilege Escalation with Impersonation (PrintSpoofer)

* **Target Privilege:** `SeImpersonatePrivilege` (held by default by *Network Service*, *Local Service*, and *IIS* accounts) allows impersonating any token handle obtained, and using `DuplicateTokenEx` + `CreateProcessWithTokenW` to spawn a SYSTEM process.


* **Named Pipes & MS-RPRN:** Named pipes (`\\.\pipe\<name>`) support impersonation via `ImpersonateNamedPipeClient`. The Print Spooler service (`spoolsv.exe`, running as SYSTEM) can be coerced to authenticate to an attacker-controlled named pipe using the **MS-RPRN** protocol (`RpcOpenPrinter` and `RpcRemoteFindFirstPrinterChangeNotification`, implemented in `SpoolSample.exe`).


* **Path Normalization Bypass:** By default, the spooler validates that the client pipe matches `\pipe\spoolss` (which is already in use locally). Supplying a forward slash in the capture server name (`appsrv01/pipe/test`) bypasses validation; the spooler appends `\pipe\spoolss` and normalizes `/` to `\`, connecting to `\\.\pipe\test\pipe\spoolss`.


* **Exploitation Flow (C# Proof of Concept):**
1. Call `CreateNamedPipe` (mode `3` for duplex, `0` for byte/wait) and `ConnectNamedPipe` to listen on `\\.\pipe\test\pipe\spoolss`.


2. Trigger the callback with `SpoolSample.exe appsrv01 appsrv01/pipe/test`.


3. Call `ImpersonateNamedPipeClient` to assign the SYSTEM token (`S-1-5-18`) to the current thread.


4. Verify (optional) with `OpenThreadToken` (`0xF01FF`), `GetTokenInformation` (`TokenUser`), and `ConvertSidToStringSid`.


5. Convert the impersonation token to a primary token using `DuplicateTokenEx` (`SecurityImpersonation = 2`, `TokenPrimary = 1`).


6. Spawn a SYSTEM `cmd.exe` using `CreateProcessWithTokenW`.




* **Alternative Techniques:** `RpcSs` impersonation (Network Service only), **Juicy Potato** (COM MitM, blocked on Win 10 1809+ / Server 2019), **RoguePotato** (updated Juicy Potato via `RpcSs`), and **Beans** (WinRM MitM on Windows clients).



### 5. Impersonating Users with Incognito

* Using a SYSTEM Meterpreter shell, load the extension (`load incognito`) to steal tokens from other logged-in users without touching disk or running Mimikatz.


* `list_tokens -u`: Displays available delegation and impersonation tokens by unique username.


* `impersonate_token corp1\\admin`: Impersonates the target's delegation token via `ImpersonateLoggedOnUser`, allowing local and remote actions in their context.



### 6. Kerberos & Domain Credentials

* **Kerberos Authentication Flow (KDC / Domain Controller):**
1. **AS_REQ:** Client sends a timestamp encrypted with a hash of the user's password.


2. **AS_REP:** KDC returns a **session key** (encrypted with the user's hash) and a **TGT** (Ticket Granting Ticket, valid for 10 hours by default, encrypted with the KDC's secret key).


3. **TGS_REQ:** To access a service (SPN), client sends the TGT, target SPN, and username/timestamp encrypted with the session key.


4. **TGS_REP:** KDC validates and returns the SPN, a new client-service session key, and a **Service Ticket** (encrypted with the service account's password hash).


5. **AP_REQ:** Client sends the Service Ticket and encrypted username/timestamp to the target service, which decrypts the ticket, checks group memberships, and grants access.




* **Mimikatz & LSASS:** Because Kerberos caches credentials/hashes in `lsass.exe` (SYSTEM) for TGT renewal, Mimikatz can extract them:


* `privilege::debug`: Enables `SeDebugPrivilege` to read SYSTEM process memory.


* `sekurlsa::logonpasswords`: Dumps cached NTLM, SHA1, and DPAPI keys (plus cleartext passwords if WDigest caching is enabled via `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest\UseLogonCredential = 1`).




* **Bypassing LSA Protection (PPL):** Enabled via `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\RunAsPPL = 1`, PPL prevents even SYSTEM processes from reading `lsass.exe` memory (Error `0x00000005`).


* In Mimikatz, load its signed kernel driver with `!+` (`mimidrv.sys`, requires `SeLoadDriverPrivilege`), then strip PPL protection with `!processprotect /process:lsass.exe /remove`, and re-run `sekurlsa::logonpasswords`. *(Note: Dropping `mimidrv.sys` to disk may trigger AV.)*





### 7. Processing Credentials Offline (LSASS Dumping)

To avoid uploading Mimikatz to the target, dump `lsass.exe` memory and parse it offline on a **matching OS and architecture** (no elevation or `privilege::debug` needed for offline parsing):

* **Dumping Methods:**
* **Task Manager (GUI):** *Details* tab → right-click `lsass.exe` → *Create dump file*.


* **ProcDump (CLI):** Sysinternals tool (may be flagged by AV signatures).


* **Custom C# `MiniDumpWriteDump`:** Uses `Dbghelp.dll` to evade static signatures:


1. Find PID via `Process.GetProcessesByName("lsass")[0].Id`.


2. Obtain a handle with `OpenProcess(0x001F0FFF, false, lsass_pid)`.


3. Create an output file via `FileStream` and pass `dumpFile.SafeFileHandle.DangerousGetHandle()` to `MiniDumpWriteDump` with `DumpType = 2` (`MiniDumpWithFullMemory`).






* **Offline Parsing in Mimikatz:**
1. `sekurlsa::minidump lsass.dmp`
2. `sekurlsa::logonpasswords`
