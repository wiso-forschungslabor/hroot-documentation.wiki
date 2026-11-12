### Language & Timezone Configuration

HROOT provides full multi-language capabilities and configurable timezone handling. In modern Docker-based installations (v4.0+), both languages and timezones are managed seamlessly via the **Web UI** and the **`.env` configuration file**—editing backend Ruby files is no longer necessary.

---

## 1. Language Configuration

HROOT allows participants and administrators to use the system in English, German, Spanish, French, Italian, and Czech, or add custom translations.

### Method A: UI-Based Management (Recommended)

Administrators can configure languages dynamically without restarting the server:

1. Navigate to **Options → Translations** (`/admin/options/translation` via *Optionen → Sprache & Übersetzung*).
2. **Manage Active Languages:** Check or uncheck languages in the table to control which languages are displayed in the language selector dropdown for users.
3. **Set Default Language:** Select the radio button in the **Default** column next to your preferred language (e.g. German or English) and click **Update Language Settings**. When a new participant visits HROOT for the first time, this language will be selected automatically.
4. **Custom Formats:** Adjust date formats (e.g. `DD.MM.YYYY` vs `YYYY-MM-DD`), 12h/24h time display, and currency symbols per language under the format settings.
5. **Add New Languages:** Use the **Add Language** button to introduce a new language code and copy strings from an existing template.
6. **Live-Edit Translation Mode:** Activate the *Live-Edit Mode* to display clickable pencil icons next to any UI label and translate strings directly on the screen (saved as database overrides).
7. **Current System Time & Timezone Display:** A live system clock and timezone indicator are displayed directly above the format settings, showing the exact server time that controls invitation dispatching, reminders, and deadline enforcement.

### Method B: Environment-Based Default (`.env` / Setup Assistant)

The global fallback locale used before database initialization is defined in `.env`:

```ini
# Default system fallback language (en, de, es, fr, it, cs)
I18N_FALLBACK_LOCALE=en
```

You can also adjust this setting in the **Setup Assistant** (`/setup`) under the general settings tab.

> [!NOTE]
> **Legacy / Developer Note:**  
> In older HROOT v3 setups, locales had to be hardcoded in `config/application.rb` (`config.locales = [...]`). In HROOT v4+, locales are loaded dynamically from YAML files and database settings. **Do not edit `config/application.rb` in Docker deployments**, as manual file edits inside containers are overwritten during updates.

---

## 2. Server Timezone Configuration

Accurate timezone configuration ensures that experiment session schedules, calendar exports (ICS), participant reminder emails, and automated cancellation deadlines reflect your laboratory's local time.

### Method A: `.env` File (Recommended)

In modern HROOT installations, the timezone is configured in `.env` using standard IANA timezone identifiers:

```ini
# Timezone for database timestamps, calendar schedules, and notifications
APP_TIMEZONE=Europe/Berlin
```

When started via Docker Compose, this environment variable is automatically passed to:
- The Linux system clock of all containers (`TZ: ${APP_TIMEZONE}`)
- The Rails application runtime (`config.time_zone`)
- The internal Cron scheduler for invitation dispatching

After modifying `APP_TIMEZONE` in `.env`, restart your containers to apply the change:
```bash
docker compose up -d
```

### Method B: Web-Based Setup Assistant (`/setup`)

Banking administrators (or during first-run deployment) can also configure the timezone via the browser wizard without opening a terminal:
1. Open the Setup Assistant at `/setup` (or `/setup?view=tabs`).
2. Navigate to the **Basic Configuration** tab.
3. Choose your laboratory's local timezone from the **APP_TIMEZONE** dropdown list.
4. Save settings (the wizard validates the timezone, writes it to `.env`, and reloads the application environment).

> [!NOTE]
> The server timezone cannot be changed in the regular **Options** (`/admin/options`) area, as changing the runtime timezone affects container system clocks, database timestamp parsers, and cron scheduling jobs.

### Finding Supported Timezone Identifiers

Common timezone identifiers:
- `Europe/Berlin` (Central European Time)
- `Europe/London` (Greenwich Mean Time / British Summer Time)
- `Europe/Zurich` (Swiss Time)
- `America/New_York` (Eastern Time)
- `America/Chicago` (Central Time)
- `America/Los_Angeles` (Pacific Time)
- `UTC` (Universal Coordinated Time)

To view the complete list of available timezone names supported by your system, run:
```bash
docker compose exec web bin/rails time:zones:all
```
