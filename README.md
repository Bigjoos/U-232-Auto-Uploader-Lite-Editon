# U-232-Auto-Uploader-Lite-Edition

> **Lightweight PHP auto-uploader for U-232 V5.5 “Chaos Edition”**  
> No daemons. No dependencies. No nonsense.

[![PHP](https://img.shields.io/badge/PHP-8.4-777BB4.svg)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-UTF8MB4-4479A1.svg)](https://www.mysql.com/)
[![U-232](https://img.shields.io/badge/Tracker-U--232%20V5.5-red.svg)]()
[![Status: Stable](https://img.shields.io/badge/Status-Stable-brightgreen.svg)]()

-----

## What is this?

The **Lite Edition** is a clean, dependency-free PHP uploader built specifically for U-232 V5.5. Where the [MBS-AutoUploader-V3](https://github.com/Bigjoos/MBS-AutoUploader-V3) is a full Python/Flask platform with a real-time dashboard, this is the opposite — a focused, surgical PHP tool that gets torrents onto your tracker without ceremony.

Staff uploaders, power users, and automated pipelines that just need `.torrent` → tracker with correct metadata and no overhead. That’s the remit.

-----

## Features

- **Direct PHP upload** — hooks into U-232’s native upload pipeline via PDO/MySQL, no HTTP round-trips to itself
- **Torrent file parsing** — extracts announce URL, info hash, file list, and piece data natively in PHP
- **Metadata auto-population** — category, tags, description, and torrent name resolved from filename patterns and embedded torrent data
- **Duplicate detection** — checks `torrents` table by info hash before insert, no double-uploads
- **Freeleech / token flags** — supports setting FL status, silver, or neutral at upload time
- **CSRF-safe** — integrates with U-232’s `verify_csrf_token()` / `csrf_input()` stack
- **PHP 8.4 clean** — no deprecated functions, strict types, PDO with prepared statements throughout
- **Cron-friendly** — drop it on a schedule, point it at a watch folder, walk away

-----

## How It Works

```
Watch Folder / Upload Trigger
        │
        ▼
  Parse .torrent file
  (info hash, name, files, announce)
        │
        ▼
  Duplicate check → torrents table
        │
        ▼
  Metadata resolution
  (category, tags, description)
        │
        ▼
  PDO INSERT → torrents, files tables
        │
        ▼
  Optional: set FL/silver flags
  Notify via tracker announce
```

-----

## Requirements

- PHP **8.4+**
- U-232 V5.5 database (MySQL/MariaDB, UTF8MB4)
- Access to U-232’s `bittorrent.php` / `config.php` includes
- Write access to the tracker’s torrent storage path

No Composer. No external libraries. Pure PHP.

-----

## Installation

```bash
git clone https://github.com/Bigjoos/U-232-Auto-Uploader-Lite-Edition.git
cd U-232-Auto-Uploader-Lite-Edition
cp config.example.php config.php
```

Edit `config.php` with your U-232 database credentials and paths:

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'u232');
define('DB_USER', 'tracker_user');
define('DB_PASS', 'your_password');
define('TORRENT_STORE', '/var/www/u232/torrents/');
define('WATCH_FOLDER', '/home/uploader/watch/');
define('DEFAULT_UPLOADER_ID', 1); // Staff user ID
```

-----

## Usage

### Manual upload

```bash
php upload.php --file="/path/to/release.torrent" --category=5 --freeleech=1
```

### Watch folder mode (cron)

```bash
# Add to crontab — runs every 5 minutes
*/5 * * * * php /var/www/u232/uploader/watch.php >> /var/log/u232-uploader.log 2>&1
```

### Programmatic

```php
require_once 'uploader.php';

$result = AutoUploader::upload([
    'file'       => '/path/to/release.torrent',
    'category'   => 5,
    'uploader'   => 42,
    'freeleech'  => true,
    'tags'       => 'electronic,ambient,lossless',
    'description'=> 'Auto-uploaded via Lite Edition',
]);

if ($result['success']) {
    echo "Uploaded: torrent ID " . $result['torrent_id'];
}
```

-----

## Compared to MBS-AutoUploader-V3

|Feature                |Lite Edition (PHP) |V3 (Python/Flask)     |
|-----------------------|-------------------|----------------------|
|Language               |PHP 8.4            |Python 3 + Flask      |
|Dashboard              |None               |Real-time Socket.IO UI|
|FTP monitoring         |No                 |Yes                   |
|RSS monitoring         |No                 |Yes                   |
|qBittorrent integration|No                 |Yes                   |
|AI duplicate detection |No                 |Yes                   |
|JWT API auth           |No                 |Yes                   |
|Setup complexity       |Drop-in            |Full deployment       |
|Best for               |Staff / power users|Automated pipelines   |

**Rule of thumb:** if you need a GUI or multi-source automation, use V3. If you need something that just works with a cron job and no infrastructure, use Lite.

-----

## Integration with U-232 V5.5

Lite Edition is built to sit inside the U-232 directory tree and share its database config and include files. It is not a standalone application — it’s a staff tool that knows exactly what tracker it’s talking to.

Tested against U-232 V5.5 with:

- PDO + prepared statements throughout
- UTF8MB4 collation
- U-232’s `torrents`, `files`, `users`, `categories` schema

-----

## License

GPL v3 — consistent with the U-232 V5.5 project.

-----

*Part of the U-232 V5.5 “Chaos Edition” open-source tracker ecosystem.*  
*For the full automation stack, see [MBS-AutoUploader-V3](https://github.com/Bigjoos/MBS-AutoUploader-V3).*
