# DBGridy

**DBGridy** is a powerful and versatile Database Grid Editor designed for Windows. It provides a unified interface to manage and edit data across multiple database systems, bridging the gap between SQL and NoSQL environments.

![DBGridy Light Theme](dbgridy-light.png)
_Light Theme_

![DBGridy Dark Theme](dbgridy-dark.png)
_Dark Theme_

## 🚀 Key Features

- **Multi-Database Support:** Seamlessly connect to and manage:
  - **MySQL**
  - **MongoDB**
  - **Redis**
  - **ClickHouse**
  - **MS-SQL (SQL Server)**
  - **PostgreSQL**
  - **Oracle**
  - **SQLite** (including remote SQLite files over SSH)
- **Grid-Based Editing:** Edit database records directly within a user-friendly grid interface.
- **Connections Without a Database:** SSH terminal, SFTP and FTP/FTPS connections sit in the same connection list (see [SFTP / FTP File Transfer](#-sftp--ftp-file-transfer)).
- **Advanced Query Editor:**
  - Syntax highlighting for SQL, JSON, and more.
  - Multiple query tabs for multitasking.
  - "Merge INSERT Statements" tool to optimize bulk data operations.
- **Visualization:**
  - **JSON Formatting:** Built-in pretty-print for JSON data.
  - **Theme Support:** Choose between Light and Dark themes for visual comfort.
- **Data Management:**
  - Export data to CSV, SQL or JSON.
  - Blob to Hex conversion.
  - Visual Tree View for database schemas and Redis keys.
  - Database Filter to limit which databases appear in the tree.


### 📝 Editor & Documents
- **Editor Mode (F11):** Turns DBGridy into a full-window text editor by hiding the connection list, result grid, log panel and toolbar.
- **CSV / TSV / JSON Editing:** Open files as documents and edit them as text or as a spreadsheet-style grid (`F12` switches views); saves back to the original file with the delimiter, BOM and quoting preserved. Includes multi-cell copy/paste, Undo/Redo, row/column operations, bookmarks and duplicate-cell navigation.
- **Tabs:** Rename and color tabs, file-backed tabs with `Ctrl+S` write-back, reopen closed tab (`Ctrl+Shift+T`), jump to tab with `Ctrl+1` ... `Ctrl+0`.
- **Drag & Drop:** Drop one or many files on the headline or the result grid to open them in new tabs.
- **Line Processor, UUID Visualizer, ANSI Color Viewer** and a **System Information** dialog.

### 🌐 REST API Client
A built-in HTTP workbench (**Ctrl+Shift+R**):
- Collections, history and workspace import/export (JSON)
- Multiple request tabs, restored on the next launch
- Environments with `{{variable}}` substitution (`{{$guid}}`, `{{$timestamp}}`, ...)
- Params / Headers / Body / Auth (Bearer, Basic, API Key); secrets are stored encrypted
- Response viewer with Pretty / Raw / **Tree**, Headers and Cookies

### 📁 SFTP / FTP File Transfer
Connect to a file server **without an SSH terminal**. Choose **SFTP / FTP** in *New Connection* and pick the protocol with the **Protocol** option:

- **SFTP** (password or private key), **FTP**, and **FTPS** (FTP over explicit TLS) in one dialog
- Switching between SSH / SFTP / FTP in *Edit Connection* keeps host, user and password
- **Test connection** performs a real login, so a wrong password is reported as a failure
- Browse remote folders in the tree, upload / download / rename / delete / create folders, and drag & drop between the local browser and the remote tree
- Works with servers that reject `MLSD` / `EPSV` (the listing automatically falls back to `LIST` / `PASV`)
- Local browser keeps a **recent folders** list (the ▼ button next to the path)

#### Compare Folder
Right-click a remote folder and choose **Compare with Local Folder...** to compare it with a local folder:
- Status per file: *Same*, *Size differs*, *Local newer*, *Remote newer*, *Local only*, *Remote only*
- Optional modified-time comparison and **Hide identical**
- Dark/Light theme aware colors

#### Compare File Content
Select a file in the folder comparison and click **View / Compare Content...** (or double-click):
- **Side-by-side** view, local on the left and remote on the right, with changed / added / removed lines colored
- Line numbers, a difference summary and **Show unchanged lines** toggle
- **Alt+Up / Alt+Down** jump to the previous / next difference
- Korean text is displayed correctly (BOM, UTF-8 and CP949 are detected automatically); line-ending-only differences are reported
- Binary files are shown as a **hex** comparison (16 bytes per row)
- Files that exist on only one side (*Local only* / *Remote only*) and identical files can be opened too

### 🛠 Utility Tools
A comprehensive collection of developer tools has been added to the **"Convert Util"** menu to assist with data manipulation and inspection directly within the editor:

#### Text & Case Transformation
* **Case Conversion**: Quickly convert text to **UPPERCASE** or **lowercase**.
* **Whitespace Management**: Added "Remove Whitespace" utility.

#### Date & Time Operations
* **Unix Timestamp**: Insert current UnixTimestamp and convert between UnixTimestamp <-> UTC DateTime.
* **Date Formats**: Convert between ISO8601 <-> DB DateTime formats.

#### Encoding & Decoding
* **Base64**: Support for Base64 Encode, Decode, and toggling between Text <-> Base64.
* **URL**: Support for URL Encode, Decode, and toggling between Text <-> URL.
* **UTF-8**: Bidirectional conversion between Text <-> UTF-8 Hex.

#### Numeric & Data Conversion
* **Hex/Decimal**: Convert values between Hex <-> Decimal.

#### UUID Management
* **Generation**: Generate New UUIDs instantly.
* **Formatting**: Toggle UUIDs between "No Hyphens" and "Uppercase/Lowercase" formats.
* **Inspection**: View UUID Summary.

#### Security, Web & Developer Tools
* **JWT Tools**: Full support for **JWT Generate** and **JWT Decode**.
* **Encryption & Hash**:
    * **AES Encrypt/Decrypt**: Encrypt and decrypt text using AES.
    * **Hash**: Generate hash values.
* **JSON**: **JsonPath Tester** to evaluate expressions against JSON data.
* **More**: Variable Case (PascalCase / camelCase / snake_case), Excel Serial Date, IP CIDR <-> Range, JSON/CSV to MySQL `CREATE TABLE`, JWT Verify, HTML/XML formatting.


![Convert Util](convertutil-menu.png)


### 🛠 Compare Mode

- **Character-Level Diff Highlighting**
  - Differences are now highlighted at the character level, including whitespace (spaces and tabs)
  - Uses distinct colors for added (green) and removed (red) characters

- **Line Copy Between Editors**
  - Alt+Right: Copy current line from left editor to right editor
  - Alt+Left: Copy current line from right editor to left editor

- **Diff Navigation**
  - Alt+Up: Navigate to previous difference
  - Alt+Down: Navigate to next difference

- **Manual Refresh**
  - F5: Manually refresh diff comparison (replaces auto-refresh on line change)

![Compare Mode](comparemode.png)


### 🛠 Tab Management Improvements

- **Right Panel Tab**
  - Added functionality to move query tabs to the right panel.


### 🖥 SSH Terminal

DBGridy includes a built-in SSH terminal with full xterm.js integration, allowing you to manage servers directly within the application.

![Terminal](terminal.png)

#### Features
- **Integrated Terminal Tabs**: Open SSH terminals as tabs alongside your query editors
- **SFTP Integration**: Right-click on SFTP connections to open terminal in the current directory
- **Fast Async Connection**: Terminal tabs appear instantly with background SSH connection
- **Session Persistence**: Terminal sessions are saved and restored on application restart
- **Full Terminal Emulation**:
  - xterm-256color support
  - Vi/Nano editor compatibility
  - Mouse support
  - Clipboard integration (Ctrl+Shift+C/V)
- **WSL Support**: Connect to Windows Subsystem for Linux distributions
- **SCP Transfer**: Upload / download from the terminal with progress dialogs
- **Keep-Alive and Reconnect**: Per-tab keep-alive toggle, automatic disconnect detection and a Reconnect menu

#### Keyboard Shortcuts
- **Ctrl+W**: Close current terminal tab
- **Ctrl+N**: Create new terminal tab

> Need only file transfer? Use an SFTP / FTP connection instead - no terminal is opened.

---

## 📥 Installation & Requirements

- **OS:** Windows (WinForms Application)
- **Framework:** .NET 6.0 or later (depending on build)
- **Installation:** simply download the release, unzip, and run `DBGridy.exe`.

## 📄 License

**DBGridy** is proprietary software.

- ✅ **Permitted:** Personal use, Educational use, Internal business use (management/development).
- ❌ **Prohibited:** Commercial redistribution, Resale, SaaS, Modification, Reverse engineering.

See the LICENSE.txt file for full details.

---

https://dbgridy.com

## Website maintenance

The English homepage is `index.html`; the Korean homepage at `ko/index.html` is generated as static HTML so both languages are readable without JavaScript.

- Edit shared layout and styles in `index.html`.
- Edit localized text in `scripts/home-translations.json`. Text marked with `data-i18n` is replaced during generation.
- Run `node scripts/build-home.cjs` and include both generated HTML files when deploying. No packages are required.
- Keep visible product facts, structured data in the generator, and the optional `llms.txt` summary consistent with the README, license and releases. `llms.txt` is a supplementary summary, not a requirement or guarantee for AI search visibility.
- Update sitemap `lastmod` only when the corresponding page changes meaningfully.
- After deployment, submit `https://dbgridy.com/sitemap.xml` in Google Search Console and Bing Webmaster Tools, inspect `/` and `/ko/`, and validate the SoftwareApplication structured data. Search ranking, indexing and AI citations are not guaranteed by these changes.

_Copyright © 2025 BrianMSon. All Rights Reserved._
