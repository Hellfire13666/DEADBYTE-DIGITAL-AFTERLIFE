# ☠ DEADBYTE // DIGITAL AFTERLIFE
## INSTALL THE REAPER DECK

**GitHub:** https://github.com/Hellfire13666/DEADBYTE-DIGITAL-AFTERLIFE

**DEADBYTE** is a local Linux terminal research suite for historical archives, vintage newspapers, public records, geo-storm intelligence and privately saved research sessions.

> **DIG UP THE PAST. RESURRECT THE RECORD.**  
> One-word launch: `deadbyte`. No public hosting or browser automation required.

## Guest quick start | Windows (WSL) and Ubuntu Linux

Windows 10/11: use Ubuntu in WSL, not native PowerShell for the Linux installer. If WSL is not installed, open administrator PowerShell and run `wsl --install -d Ubuntu`. Restart if prompted, complete Ubuntu setup, then open Ubuntu. Native Windows Python installation has not been verified.

In Ubuntu or Debian, install Git and Python if missing: `sudo apt update && sudo apt install -y git python3`.

### 📦 EASY FOUR

```bash
git clone https://github.com/Hellfire13666/DEADBYTE-DIGITAL-AFTERLIFE.git
cd DEADBYTE-DIGITAL-AFTERLIFE
sh install.sh
deadbyte
```

If needed, add `$HOME/.local/bin` to PATH using the command below before launching.

**One paste (fresh installation, in Ubuntu/Linux):**

```bash
git clone https://github.com/Hellfire13666/DEADBYTE-DIGITAL-AFTERLIFE.git && (cd DEADBYTE-DIGITAL-AFTERLIFE && sh install.sh) && export PATH="$HOME/.local/bin:$PATH"
```

**Start:**

```bash
deadbyte
```

If a new terminal cannot find the command, run `export PATH="$HOME/.local/bin:$PATH"` in that terminal. The installer deliberately stops if existing application or vault files are present. Do not delete previous research to force installation.

### 🎮 HOW TO USE // First run

Open your Linux or Ubuntu terminal and type `deadbyte`. When the menu appears, type `01` and press Enter. At the search prompt, type `1906 San Francisco earthquake` and press Enter. Read the returned records. Use the menu to choose another research bay; switch `12` reviews saved sessions and `00` exits. Results depend on provider availability. Research sessions may be saved locally by DEADBYTE.

## 20 REAL HEXCODEX RECIPES // COPY DIRECTLY FROM GITHUB

**No HTML viewer required.** GitHub displays a **Copy** button on each command block. Copy a recipe into a local Linux terminal after installing DEADBYTE. Recipes 01–14 launch the interactive menu; **select the numbered switch and enter the suggested query**. These are not automated background scans. Recipes 15–20 run local checks and vault utilities. Some local maintenance examples save text output; use a private working directory.

> **Current source compatibility note:** Recipe 08 uses `example.com` because Common Crawl expects a domain or URL, not a keyword. This corrects the older HEXCODEX sample without changing the original archived HTML recipe file.

### 01 // INTERNET ARCHIVE

SELECT 01 IN THE REAPER DECK · QUERY 1906 San Francisco earthquake

```bash
printf '%s\n' 'SELECT SWITCH 01  |  ENTER: 1906 San Francisco earthquake'
deadbyte
```

### 02 // OPEN LIBRARY

SELECT 02 IN THE REAPER DECK · QUERY San Francisco earthquake

```bash
printf '%s\n' 'SELECT SWITCH 02  |  ENTER: San Francisco earthquake'
deadbyte
```

### 03 // LIBRARY OF CONGRESS

SELECT 03 IN THE REAPER DECK · QUERY 1906 earthquake photographs

```bash
printf '%s\n' 'SELECT SWITCH 03  |  ENTER: 1906 earthquake photographs'
deadbyte
```

### 04 // WIKISOURCE

SELECT 04 IN THE REAPER DECK · QUERY San Francisco earthquake

```bash
printf '%s\n' 'SELECT SWITCH 04  |  ENTER: San Francisco earthquake'
deadbyte
```

### 05 // GUTENDEX

SELECT 05 IN THE REAPER DECK · QUERY earthquake

```bash
printf '%s\n' 'SELECT SWITCH 05  |  ENTER: earthquake'
deadbyte
```

### 06 // HISTORICAL NEWSPAPERS

SELECT 06 IN THE REAPER DECK · QUERY 1906 San Francisco earthquake

```bash
printf '%s\n' 'SELECT SWITCH 06  |  ENTER: 1906 San Francisco earthquake'
deadbyte
```

### 07 // WAYBACK MACHINE

SELECT 07 IN THE REAPER DECK · QUERY https://www.noaa.gov/

```bash
printf '%s\n' 'SELECT SWITCH 07  |  ENTER: https://www.noaa.gov/'
deadbyte
```

### 08 // COMMON CRAWL

SELECT 08 IN THE REAPER DECK · ENTER A PUBLIC DOMAIN: example.com

```bash
printf '%s\n' 'SELECT SWITCH 08  |  ENTER: example.com'
deadbyte
```

### 09 // ARCHIVE-IT

SELECT 09 IN THE REAPER DECK · QUERY national parks

```bash
printf '%s\n' 'SELECT SWITCH 09  |  ENTER: national parks'
deadbyte
```

### 10 // WIKIMEDIA COMMONS // HERITAGE IMAGES

SELECT 10 IN THE REAPER DECK · QUERY 1906 San Francisco earthquake photographs

```bash
printf '%s\n' 'SELECT SWITCH 10  |  ENTER: 1906 San Francisco earthquake photographs'
deadbyte
```

### 11 // MULTI-SOURCE FUSION

SELECT 11 IN THE REAPER DECK · QUERY astronomy

```bash
printf '%s\n' 'SELECT SWITCH 11  |  ENTER: astronomy'
deadbyte
```

### 12 // DEAD VAULT INDEX

SELECT 12 IN THE REAPER DECK · QUERY /

```bash
printf '%s\n' 'SELECT SWITCH 12  |  ENTER: /'
deadbyte
```

### 13 // PROVIDER FIELD NOTES

SELECT 13 IN THE REAPER DECK

```bash
printf '%s\n' 'SELECT SWITCH 13'
deadbyte
```

### 14 // DEAD ARCHIVES / NOAA

SELECT 14 IN THE REAPER DECK · QUERY 1980 storms of america

```bash
printf '%s\n' 'SELECT SWITCH 14  |  ENTER: 1980 storms of america'
deadbyte
```

### 15 // LAUNCHER CHECK

RUN DIRECTLY IN RAINBOW · No changes to the DEADBYTE code.

```bash
command -v deadbyte && command -v deadbyte | tee -a './DEADBYTE-RECIPE-15.txt'
```

### 16 // VAULT SESSION COUNT

RUN DIRECTLY IN RAINBOW · No changes to the DEADBYTE code.

```bash
find "$HOME/.local/share/deadbyte" -type f \( -iname '*.json' -o -iname '*.txt' \) -printf '%f\n' | awk 'END {print "VAULT FILES //", NR}' | tee -a './DEADBYTE-RECIPE-16.txt'
```

### 17 // LATEST SAVED RESEARCH

RUN DIRECTLY IN RAINBOW · No changes to the DEADBYTE code.

```bash
find "$HOME/.local/share/deadbyte" -type f \( -iname '*.json' -o -iname '*.txt' \) -printf '%T@ %TY-%Tm-%Td %TH:%TM %p\n' | sort -nr | head -n 10 | tee -a './DEADBYTE-RECIPE-17.txt'
```

### 18 // SEARCH SAVED EVIDENCE

RUN DIRECTLY IN RAINBOW · No changes to the DEADBYTE code.

```bash
printf 'Enter a research keyword: '; IFS= read -r term; if [ -n "$term" ]; then grep -RinF --include='*.json' --include='*.txt' -- "$term" "$HOME/.local/share/deadbyte" | tee -a './DEADBYTE-RECIPE-18.txt' || true; else printf 'No keyword entered.\n'; fi
```

### 19 // PROVIDER FIELD GUIDE

RUN DIRECTLY IN RAINBOW · No changes to the DEADBYTE code.

```bash
guide="$HOME/.local/share/deadbyte/PROVIDER-FIELD-GUIDE.txt"; if [ -f "$guide" ]; then cat "$guide" | tee -a './DEADBYTE-RECIPE-19.txt'; else printf 'Guide not installed at expected location. Try DEADBYTE switch 13.\n'; fi
```

### 20 // VAULT SAFETY BACKUP

RUN DIRECTLY IN RAINBOW · No changes to the DEADBYTE code.

```bash
mkdir -p "$HOME/Documents/DEADBYTE-VAULT" && cp -an "$HOME/.local/share/deadbyte/." "$HOME/Documents/DEADBYTE-VAULT/" && printf 'VAULT BACKUP // copied missing files only\n' | tee -a './DEADBYTE-RECIPE-20.txt'
```


### ☣ Before installing

- Linux with Python 3, Git, a POSIX-compatible `sh` and the `install` utility
- Internet access for live archive and weather-provider searches
- Internet access to the public GitHub repository; no owner credentials are needed for public source cloning.
- A **new** DEADBYTE installation. The installer is not an updater and deliberately refuses to overwrite an existing app or local evidence vault.

No `sudo` is required. The installer places files under `$HOME/.local/`, using the current user's home directory.

### 01 // CLONE THE REAL GITHUB REPOSITORY

Open a terminal in a directory where you want to keep the source checkout:

```sh
git clone https://github.com/Hellfire13666/DEADBYTE-DIGITAL-AFTERLIFE.git
cd DEADBYTE-DIGITAL-AFTERLIFE
```

**Public repository note:** if cloning fails, check the URL and network connectivity. Never put credentials or tokens in a command you share publicly.

### 02 // INSTALL THE REAPER DECK

From the root of the cloned repository, run:

```sh
sh install.sh
```

The script installs the main terminal application and seven research modules, the local `deadbyte` starter command and the HEXCODEX guest-recipes page. It checks for an existing installation **before** copying files and stops rather than overwriting your private work.

Expected completion text:

```text
DEADBYTE // FILES INSTALLED
START COMMAND // deadbyte
```

If you see `STOP // Existing DEADBYTE files detected`, **do not delete your old installation or vault** just to force the installer to run. This package is intended for fresh installations, not upgrades.

### 03 // ONE-WORD LAUNCH

```sh
deadbyte
```

If your shell reports `command not found`, add the standard local executable directory to **the current terminal session** and retry:

```sh
export PATH="$HOME/.local/bin:$PATH"
deadbyte
```

Your shell's persistent PATH configuration may differ. The installation itself does not rewrite shell startup files.

### 04 // OPEN THE RECIPES

The companion offline HTML guide is installed at:

```text
$HOME/.local/share/deadbyte-hexcodex/DEADBYTE-HEXCODEX-GUEST-20-RECIPES.html
```

On a Linux desktop, open it with:

```sh
xdg-open "$HOME/.local/share/deadbyte-hexcodex/DEADBYTE-HEXCODEX-GUEST-20-RECIPES.html"
```

Or view the [HEXCODEX source page](recipes/DEADBYTE-HEXCODEX-GUEST-20-RECIPES.html) in this repository.

### 05 // REAPER DECK RESEARCH BAYS

| Switch | Research module |
|:---:|---|
| 01–05 | Internet Archive, Open Library, Library of Congress, Wikisource and Project Gutenberg |
| 06 | Historical Newspapers |
| 07 | Wayback Machine |
| 08 | Common Crawl |
| 09 | Archive-It |
| 10 | Wikimedia Commons heritage images |
| 11 | Multi-source research |
| 12 | Private DEAD VAULT |
| 13 | Provider Field Notes |
| 14 | DEAD ARCHIVES and historical NOAA storm intelligence |
| 15–16 | Reserved / future bays, not live research engines |

Live provider availability and coverage vary. A timeout isn't proof that an event or source record does not exist. Capture and upload dates are not automatically historical event dates.

### 🔐 PRIVATE DEAD VAULT // NEVER PUBLISH

The research vault stays in the local user account under `$HOME/.local/share/deadbyte`. **Private session data and backups are not shipped with the GitHub source package.** Do not commit your vault JSON, saved results, local configuration or personal logs.

The installer was tested with a disposable home directory and verified to display the main menu and exit. **This is not an assertion that every provider or dependency has been tested on every Linux distribution.** The software code is distributed under [MIT](LICENSE), subject to ownership and third-party rights; historical images and external research records have their own licenses.

---

**☠ DEADBYTE // DIGITAL AFTERLIFE**  
[Repository front page](README.md) · [Reaper Deck showcase](showcase/index.html) · [Privacy information](PRIVACY.md)
