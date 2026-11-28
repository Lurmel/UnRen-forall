# 📜 Changelog — UnRen Toolkit

All dates are in the format MM/DD/YY.

---

## 11/28/26:
	UnRen-forall.bat 0.92, UnRen-current.bat 9.8.26 & UnRen-legacy.bat 9.8.26

	Common modifications for all scripts:
	- Minor bugs corrected.
	- If LNG is set in UnRen-cfg.txt, it's now applied (corrected).
	-

	Modification for UnRen-forall.bat only:
	-

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- Fixed the bug that prevented the correct rpatool (Option 3) from being used if the header was modified.
	- Fixed a bug related to the game's python.exe file when there is a space in the directory tree.
	- Modified unrpyc 2.0.4 version to improve performance when processing a single file.
	- Fixed bug prevented the files overwrite in RPYC decompilation when it's set interactively.
	- Fixed bug about Menu option 4 & 6 does not pass the --try-harder to unrpyc.
	- Added the ability to set the extract directory via UnRen-cfg.txt (see EXTRACTDIR)
	-

---

## 10//05/26:
	UnRen-forall.bat 0.87, UnRen-current.bat 9.8.15 & UnRen-legacy.bat 9.8.15

	Common modifications for all scripts:
	- OVERWRITE bug correction.
	- UnRen-cfg.txt updated.

	Modification for UnRen-forall.bat only:
	-

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	-

---

## 09/29/26:
	UnRen-forall.bat 0.85, UnRen-current.bat 9.8.14 & UnRen-legacy.bat 9.8.14

	Common modifications for all scripts:
	- Fixed the bug related to the language test if it is set in UnRen-cfg.txt.
	- SPACE character support has been restored after it was temporarily removed for testing purposes.
	- Add languages for font installation and, most importantly, check whether the font is present.

	Modification for UnRen-forall.bat only:
	-

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	-

---

## 09/26/26:
	UnRen-forall.bat 0.82, UnRen-current.bat 9.8.11 & UnRen-legacy.bat 9.8.11

	Common modifications for all scripts:
	- Code partially rewritten with the goal of improving speed and eliminating bugs.
	- Fix for the “Date Not Set” Bug in Windows 11
	- New code to set the correct Python system if it differs from the game's version.
	- The log files contain more information to help diagnose the problem.
	- Added the “Z” option to replace your login name, which appears in the log files,
	  with “XXX.” This way, you'll remain anonymous on f95zone.to if you publish the file.
	- A new code for detecting PowerShell 7.
	- List of games for which RPA extraction failed an now can be extracted with the correct option:
	  Option	Game name
		3	CampBuddyScoutmasterSeason-1.7-pc
		3	Roommatesv1.6
		3	HardtoLove-0.013-pc
		3	Tenpure
		7	IndigoLane-0.6-pc

	Modification for UnRen-forall.bat only:
	-

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- Three new options have been added to UnRen-cfg.txt to skip the prompts:
	  PROCESSALL, NOBACKUP, and OVERWRITE. See UnRen-cfg.txt for details.
	  If you select all 3 options, the RPYC files will be decompiled with
	  a single call to unrpyc.py.
	- Created a new rpatool.py script for extracting standard and obfuscated RPA files
	  (should work in 99% of cases). To use it, select option 3.
	- In practice, use option 1 first, then option 3 if option 1 fails, and finally option 7.
	  If that still doesn't work, you'll need to ask me for help so I can add the extraction option.

---

## 05/18/26:
	UnRen-forall.bat 0.77, UnRen-current.bat 9.7.80 & UnRen-legacy.bat 9.7.60

	Common modifications for all scripts:
	- Added support for Windows 7 via Ansicon project (https://github.com/adoxa/ansicon/releases)
	  Extract the content from x86 or x64 according to your OS to your Windows directory only.
	- Solved an old nasty corruption bug when you decrypt base64 from an echo longer than 8191 chars.
	  It's hard to find because it appears randomly in Windows 10, but thanks to Windows 7, it's always there.
	- Fixed a bug that prevented users from specifying a game directory,
      if the script was run from a directory other than the game directory.
	- Added the orange color to the list of messages (my preferred).
	- Added new option n for removing the sync folder in %APPDATA%\roaming\renpy\-gamename-
	- Finally found a way for checking all invalid characters in the PATH.
	- Safer new Python script for decoding embedded Base64.
	- Updated detect_renpy_version.py to include support of modified game.
	- Corrected some typos...
	- Fixed a bug that prevented to run with Admin rights.

---

## 03/21/26:
	UnRen-forall.bat 0.70, UnRen-current.bat 9.7.73 & UnRen-legacy.bat 9.7.53

	Common modifications for all scripts:
	- Optimisation code, relooking and bug fixes.
	- You can now replace any character name with a new name.
	- Added the r option to restore .org files.
	- Added the s option for deleting .org files.
	- Rewriting sentences for greater clarity.
	- Added support for Python system. Ideally Python 2.7 and Python >= 3.9 is preferred.
	- Base64 are now decrypted with Python instead of PowerShell to improve speed.
	- A one shot surprise 8-).
	- For your privacy, entry added to the registry are now in the HKCU section instead of HKCR.
	  Check the message above + - option in the menu to know if admin right are required.

	  You have to delete with Admin rights the old entry, quit the script and relaunch into your account
	  to add each script you need in the proper registry section.

	  YOU DON'T NEED ADMIN RIGHTS FOR EACH SCRIPT ANYMORE.


	Modification for UnRen-forall.bat only:
	- If the program is launched with a valid game directory,
	  it automatically runs the appropriate legacy/current script.


	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- RPA files are no longer moved to rpa directory, but are renamed with .org extension.
	- Improved processing speed for RPA files.
	- Added support for Windows Terminal screen, use Ctrl + - to adjust the Police.
	- Added RPYC format version detection RPC2/RPC3 to warn before decompilation.
	- Rewrite the WOS decrypt to have a status of what is decrypted.

---

## 03/21/26:
	UnRen-forall.bat 0.56, UnRen-current.bat 9.7.59 & UnRen-legacy.bat 9.7.39

	Common modifications for all scripts:
	- Optimisation code and bug fixes.
	- Each UnRen script have now there specific log file
	- You can now specify the 7z.exe location in UnRen-cfg.txt (Renamed from the .bat as it is no more necessary)

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- Added support for decompressing RPA files (format RWA-3.0) from World of Secrets.

---

## 03/19/26:
	UnRen-forall.bat 0.53, UnRen-current.bat 9.7.56 & UnRen-legacy.bat 9.7.36

	Common modifications for all scripts:
	- Optimisation code and bug fixes.
	- Another new code to detect the Ren'Py version, in case the script_version.txt file is not present.
	- Improved detection of the Python version running on x86 and x64 architectures,
	  and fixed the bug related to selecting the wrong version with Ren'Py 8.3.x.
	- Removed the wrong chcp 937 for Chinese language.
	- No more call of UnRen-cfg.bat, it's now read as a standard text file.

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- File size are now displayed for all RPA and RPYC, to explain why sometime it's slow.
	- Added support for the new .jas format, from JASON game.
	- Added decryption support for RPYC with WOS SHIELD, from World of Secrets game.

---

## 03/03/26:
	UnRen-forall.bat 0.50, UnRen-current.bat 9.7.51 & UnRen-legacy.bat 9.7.31

	Common modifications for all scripts:
	- Optimisation code and bug fixes.
	- All commands are now launched with the full path, to avoid overly long PATHs.
	- PowerShell Core are now searched and used instead of PowerShell .NET in order to improve speed.
	- Added additional code for debugging assistance.
	- Chinese added to the list of languages.
	- Move the auto-update from startup to manual update with the ‘u’ option.
	- Improved detection of prohibited characters in the tree structure and improved display of these characters.
	- New code to detect the Ren'Py version, in case the script_version.txt file is not present.
	- Replacing the choice.exe command with a Python script, so that the timer can be interrupted if a keyboard action occurs.

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- No more check presence of all files at startup, so legacy and current can be used alone.
	- New improved RPA archive type to add support of SVAC-1.0 true and fake.
	- Added new beta code for supporting the new Ren'Py format SVAC-1.0.
	- Updated CensoredUsername unrpyc.py to the master 2.0.4 version.

---

## 🟢 12/30/25:
	UnRen-forall.bat 0.42, UnRen-current.bat 9.7.38 & UnRen-legacy.bat 9.7.18

	Common modifications for all scripts:
	- Microsoft has removed wmic from certain versions of Windows because it can be used by malware.
	  I have therefore added powershell code to replace it so that UnRen scripts can be displayed in your language.
	- Correction of the code page that was not applied to UnRen scripts calls from forall.
	  This could cause Latin or Slavic characters to display incorrectly.
	-

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- Minor bug & typo fixes
	- Add the CTIME option in UnRen-cfg.bat if you want to stay longer on the choice questions (Default 5s).
	- Unrpyc print now the version number and issue/PR applied by me.
	- Removed Cyrillic character from choice and updated sentences to remove bug in a non UTF-8 system.
	- Activation of option 6 to chain deobfuscation and decompilation.
	- Added option 7 to force extraction of RPA archives that still have an intact header.
	- Added processing in the order you enter it, whereas previously it was processed alphanumerically.
	  Now you can enter 72k1 for a game where the RPA archives would be encrypted,
	  follow up with decompilation, add 0x52_urm, then decompress it if the game no longer supports
	  standard RPAs. All in one go.
	- The choice.exe command is now launched with the full path to avoid using another program.
	- I have improved the altrpatool.py for extracting RPA archives crypted.

---

## 🟢 12/24/25:
	UnRen-forall.bat 0.40, UnRen-current.bat 9.7.27b & UnRen-legacy.bat 9.7.6b

	Common modifications for all scripts:
	- Fixed a bug that sometimes prevented the entered game directory from being processed correctly.
	- Added detection of prohibited characters when used with a Windows batch file
	  However, the characters & ! ^ are completely prohibited and cannot be included in the detection

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
  - Bug correction about the improper detection of the extension RPA archive name
	- Add the ability to force RPA archive unpack if it's not properly identified
	- Fixed bug with RPA archive type detection not working with Python 2.7
	- A better Python script for detectng RPA extensin archive name, even if dev have modified the Ren'Py shipped
	- Added code to prohibit the use of UnRen[legacy|current].bat in the wrong environment.
	- Added more infos in the UnRen-forall.log

---

## 🟢 12/11/25: My biggest update since the beginning !
	UnRen-forall.bat 0.38, UnRen-current.bat 9.7.23 & UnRen-legacy.bat 9.7.4

	Common modifications for all scripts:
	- Minor bug fixes, like Developer mode and the installation of TextBox mod...
	- Code optimization and convergence of the three scripts for common parts.
	- Added new code for changing MC name when you can't change it in the game.
	  (works with MidnightParadise-1.1b-pc-elite and several other tested games)
	- New code for extracting text, it now provide your language by default instead of French
	- Added full support for spaces and () in the directory tree (very difficult)

	UnRen-legacy.bat 9.7.4:
	- Is now based from the same code as UnRen-current.bat (provisional situation before final version)

	Common modifications for UnRen-current.bat & UnRen-legacy.bat:
	- Script authors are now notified internally
	- New code for decrypting base64 for all Python scripts
	- Moving RPYC decompilation messages out of the loop to improve speed
	- Use the download link on F95zone for 0x52_urm to avoid interception by antivirus software
	  on the original dynamic download.
	- Add 3 new Python scripts for the extract RPA fonction
	- The 1st to detect the extension name more quickly
	- The 2nd to determine whether the header is modified by the developer
	- the 3rd to extract modified RPA files (tested with Jason & Lab Rats)

---

## 🟢 09/30/25 — UnRen-forall.bat (launcher) version 0.35 and UnRen-current.bat version 9.7.15:
  - minor bugs fixes and optimizations
  - More robust mcname change
  - URLlink for UnRen-link.txt moved to Google Drive
  - No more colors for Windows 7
  - The Add entry to registry will now add the script currently running. So i you have only Ren'Py game version >= 8 just add it and you will skip the laucher.

Specific for UnRen-current.bat:
  - Added multi-lingual support
  - Some options are grayed out because I haven't done enough testing with unrpa, which allows extraction with a special key
  -  I started putting locks in place to limit usage on Ren'Py >= 8. So if all goes well, this will serve as the basis for the new UnRen-legacy.bat. This will make it easier for me to remove what is no longer necessary in each UnRen.
  -  You can select multiple options from main menu. By default you have the equivalent of option 9 from the old UnReb-forall.bat
  -  You can manage the default execution by downloading UnRen-cfg.zip, extract to where the scripts are and edit to modify MDEFS2 to reflect what you want to be the default action when UnRen-current.bat is launched
  -  After the first execution, the default entry for main menu will be x (Exit).

---

## 🟢 09/12/25 — Launcher Version 0.28

  - Important change to the update procedure
  - Users can now choose whether or not to perform the update
  - `UnRen-link.txt` now points to a GitHub repository
  - Archive hosted on Google Drive to avoid false [VIRUS] warnings on f95zone.to

---

## 🟢 09/01/25 — Launcher Version 0.25

  - Fixed Python 3.x bug introduced by previous fix for Python 2.7
  - Added option: Universal Choice Descriptor ZLZK (for games without WT-mod)
  - Added option: Universal Textbox mod by Penfold Mole
  - External files now downloaded from source automatically
  - Auto-update function added (runs at each launch)
  - Improved debug mode, especially with `powershell.exe`
  - Reorganized menu option letters

---

## 🟢 08/21/25 — Launcher Version 0.14

  - Fixed bug preventing Universal Gallery Unlocker installation
  - Fixed Extract Text bug with Python 2.7
  - Code optimizations
  - Added minimal hints for menu actions and reference URLs

---

## 🟢 08/20/25 — Launcher v0.9, Legacy v9.6.43, Current v9.6.57

  - Created multilingual launcher with new features:
  - Force Quick Menu
  - Universal Unlock Gallery (ZLZK)
  - Change MC name if named `mcname`
  - Renamed:
    - `UnRen-forall.bat v9.6.43` → `UnRen-legacy.bat`
    - `UnRen-forall.bat v9.6.57` → `UnRen-current.bat`
  - Minor bug fixes and initial cleanup (not finalized)

---

## 🟢 08/13/25 — Version 9.6.57

  - Added support for renamed RPA extensions
  - Added ability to select which RPA archive to extract

---

## 🟢 08/12/25 — Version 9.6.53

  - Minor bug fixes
  - Added checks for `script_version.txt` and `renpy_version.txt`
  - Added download/extract of `0x52_URM` (thanks InfiniteCanvas)
  - Added text extraction for translation purposes

---

## 🟢 08/09/25 — Version 9.6.50

  - Integrated PR #251 (Madeddy) and PR #248
  - Added `.rpy.org` backup for original files before rewriting
  - Allows comparison between original and decompiled versions

---

## 🟢 08/07/25 — Version 9.6.48

  - Improved decompiler logic for `else` statements

---

## 🟢 07/28/25 — Version 9.6.47

  - Temporary support for Ren'Py 8.4
  - Added decompilation for Inceton games (option 7)

---

## 🟢 07/27/25 bis — Version 9.6.44

  - Temporary solution from dev branch (CensoredUsername)

---

## 🟢 07/27/25 — Version 9.6.42

  - Added support for LittleMan (Python without multiprocessing)

---

## 🟢 07/25/25 — Version 9.6.41

  - Support for Ren'Py 8.4.1 (Python 3.12)
  - Scalable code for future Python versions

---

## 🔧 Initial Public Release — Version 9.6.39

  - Integrated Shizmob’s latest `rpatool` (RPA v3 support, not yet implemented)
  - Replaced `unrpyc` with latest versions:
    - v1.3.2 for Ren'Py ≤ 7
    - v2.0.2 for Ren'Py ≥ 8
  - Fixed bug with spaces in folder paths (e.g. MyBimbo Beta)
  - Improved Python version detection (e.g. Milfania)
  - Verified command execution
  - RPA files moved to `game/rpa` to avoid duplicate labels
  - Option to skip rewriting `.rpy` files if already present
  - Added 5-second timeout on Y/N prompts (default: No)
  - Color-coded output:
    - 🟩 Green = success
    - 🟨 Yellow = info/warning
    - 🟥 Red = error
  - Created `UnRen-forall.log` in game directory
  - Added right-click registry add/remove (admin rights required)
  - Total of 39 changes in this version

---

If you encounter any issues, please refer to the `UnRen-forall.log` file and let me know. I’ll make corrections as needed.
