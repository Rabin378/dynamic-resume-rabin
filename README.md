# dynamic-resume-rabin
A database-driven curriculum vitae (CV) built with **PHP 8**, **MySQL**, and **PDO**. The public page reads all of its content from the database. A protected admin dashboard lets the owner edit the profile, upload a photo, manage skills and social media links, and create, edit, or delete résumé entries.

Built as Web Programming II, Assignment 2, at Dong-eui University. It extends the static HTML/CSS résumé from Web Programming I.

**Author:** Rabin Thapa

---

## Features

**Public résumé (`public/index.php`)**
- Profile header with name, headline, photo, and career goal.
- Contact block with icons: email, phone, location, and address.
- Social media links with icons (GitHub, LinkedIn, Instagram, X, YouTube, Facebook).
- Skills with animated progress bars.
- Experience, education, and project sections, newest first.
- GitHub link on each project.
- Friendly empty-state messages when a section has no entries.
- Entrance and hover animations, disabled automatically when the visitor prefers reduced motion.

**Admin dashboard (`public/admin.php`)**
- Edit name, headline, email, location, address, phone, career goal, and summary.
- Upload a profile photo. It is checked, cropped to a square, and resized to 150 × 150 px.
- Add and delete skills.
- Add and delete social media links, each limited to its platform's domain.
- Create, edit, and delete résumé entries.

**Security**
- Passwords are hashed with `password_hash()` and checked with `password_verify()`.
- Login rotates the session ID, and the form locks for five minutes after five failed attempts.
- Every database query uses a PDO prepared statement.
- All output is escaped with `htmlspecialchars()`.
- Every form and the logout action carry a CSRF token.
- Uploads are checked for size, real MIME type, and upload errors. Filenames are random.
- Only HTTPS links to allowed hosts are accepted.

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.0+ |
| Database | MySQL 8 or MariaDB 10.5+ |
| Data access | PDO (`ERRMODE_EXCEPTION`, emulated prepares off) |
| Image processing | PHP GD |
| Frontend | HTML5, CSS3, Font Awesome 6.5 icons (CDN) |

---

## Requirements

- PHP 8.0 or newer, with these extensions enabled:
  - `pdo_mysql`
  - `gd`
  - `fileinfo`
  - `mbstring`
- MySQL 8 or MariaDB 10.5 or newer
- Apache (XAMPP, MAMP, or similar)
- Write permission on the `uploads/` folder
- An internet connection for the icons (Font Awesome CDN)

---

## Installation

### 1. Get the code

```bash
git clone https://github.com/<your-username>/<your-repo>.git
```

Move the folder into your web server's document root:

- **XAMPP (Windows/macOS):** `htdocs/`
- **MAMP:** `htdocs/`
- **Linux (Apache):** `/var/www/html/`

Use one folder with one name. Don't nest the project inside another folder of the same name.

### 2. Create the database

Fresh install: import `resume_db.sql`. It creates the `resume_db` database, all tables, and sample data.

```bash
mysql -u root -p < resume_db.sql
```

Or in phpMyAdmin: **Import**, choose `resume_db.sql`, then **Go**.

> **Warning:** this file drops and recreates the tables. Only use it on a new or disposable database.

### 3. Configure the connection

Edit `config/database.php` if your database user or password differs from the defaults:

```php
$dbHost = 'localhost';
$dbName = 'resume_db';
$dbUser = 'root';
$dbPass = '';        // XAMPP default is empty
```

### 4. Set folder permissions

The web server must be able to write photos to `uploads/`. On macOS with XAMPP, run:

```bash
cd /Applications/XAMPP/xamppfiles/htdocs/<project-folder>
sudo chown -R daemon:daemon uploads
sudo chmod -R 775 uploads
```

On Linux, the web server user is usually `www-data`:

```bash
sudo chown -R www-data:www-data uploads
sudo chmod -R 775 uploads
```

### 5. Open the site

- Public résumé: `http://localhost/<project-folder>/public/index.php`
- Admin login: `http://localhost/<project-folder>/public/login.php`

### 6. Log in and change the sample data

| Field | Value |
|---|---|
| Email | `rabin@example.com` |
| Password | `ChangeMe#Resume2026` |

**Change the password immediately** and replace the sample text, entries, and links with your own.

---

## Upgrading an existing database

Don't re-import `resume_db.sql` on a database that already has your data, because it drops the tables. Run the migration files in order, once each:

```bash
mysql -u root -p resume_db < migrate_v2_github_social.sql   # GitHub links + social links
mysql -u root -p resume_db < migrate_v3_profile.sql         # address + phone
```

Running a migration a second time produces a "duplicate column" or "table exists" error. That's harmless.

---

## Project structure

```
rabin-dynamic-resume/
├── config/
│   └── database.php          PDO connection (exceptions on, emulated prepares off)
├── includes/
│   ├── functions.php         escaping, CSRF, validation, session setup,
│   │                         photo processing, social platform list
│   ├── header.php            shared <head>, admin navigation
│   └── footer.php            shared footer with dynamic copyright year
├── public/
│   ├── index.php             public résumé
│   ├── login.php             admin login
│   ├── logout.php            POST-only logout
│   ├── admin.php             dashboard: profile, photo, skills, social, entries
│   ├── entry_form.php        create and edit résumé entries
│   ├── delete_entry.php      POST-only delete for entries
│   └── assets/
│       ├── css/style.css
│       └── img/avatar-placeholder.svg
├── uploads/                  processed profile photos (git-ignored)
├── resume_db.sql             full schema and sample data (fresh install)
├── migrate_v2_github_social.sql
├── migrate_v3_profile.sql
└── README.md
```

Only the `public/` folder should be reachable from the web. Keep `config/` and `includes/` out of the public URL space by setting the document root to `public/`, or by adding this `.htaccess` to each of those folders:

```apache
Require all denied
```

---

## How it works

**Public page.** `index.php` reads the profile, the three entry types, skills, and social links with parameterized queries. Each section loops over its rows, or shows an empty-state message.

**Admin login.** `login.php` checks the email and password against the `users` table, then calls `session_regenerate_id(true)` and stores the user ID in the session. Each admin page calls `requireLogin()` first.

**Photo upload.** `processAvatarUpload()` in `includes/functions.php`:
1. Checks the PHP upload error code.
2. Checks that the file came from an HTTP upload.
3. Rejects files over 2 MB.
4. Reads the MIME type from the file's contents with `finfo`, not from the browser or the extension.
5. Centre-crops the image to a square, then resamples it to 150 × 150 px with GD.
6. Saves it as `uploads/<32 random hex chars>.jpg` and stores that path in the database.
7. Deletes the old photo file only after the new path is saved.

**Forms.** Every POST handler checks the CSRF token, validates the input, and then redirects. A flash message on the next page confirms the change.

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| **403 Forbidden** when opening the project | The URL points to the project folder, not `public/`. Open `.../public/index.php`, or add an `index.php` redirect in the project root. |
| **"Database connection failed"** | MySQL isn't running, or the credentials in `config/database.php` are wrong. |
| **"The uploads folder is missing or not writable"** | Fix the permissions in step 4 of the installation. |
| **"The GD extension is not enabled"** | Enable `extension=gd` in `php.ini`, then restart Apache. |
| **"Only JPEG and PNG images are allowed"** | Convert the image to `.jpg` or `.png`. iPhone `.HEIC` files are not accepted. |
| **Photo doesn't appear on the public page** | Check `SELECT avatar_path FROM users;`. If the value is `NULL`, the upload didn't save. |
| **Icons are missing** | The Font Awesome CDN needs an internet connection. |

---

## Security notes for deployment

This project is built for coursework and local use. Before putting it on a public server:

- Change the sample admin password, and never commit real credentials.
- Use a dedicated MySQL user with access only to `resume_db`, instead of `root`.
- Serve the site over HTTPS. The session cookie is marked `Secure` automatically on HTTPS.
- Replace the session-based login lockout with server-side rate limiting, because clearing cookies resets it.
- Keep PHP's error display off in production (`display_errors=0`).

---

## Known limitations

- Only one resume owner is supported. `PROFILE_ID` in `public/index.php` is fixed to `1`.
- Login lockout is stored in the session, so it slows down casual guessing but doesn't stop a determined attacker.
- Skills can be added and deleted, but not edited. Delete and re-add to change one.
- Photos are always saved as JPEG, so transparent PNG backgrounds become white.

---

## License

This project was created for academic coursework. Add a license of your choice (for example MIT) before reusing the code.

