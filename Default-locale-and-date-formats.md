> [!NOTE]
> This page has been superseded. In HROOT v4+, language management, default locales, and date/time formats are configured directly in the Web UI under **Options → Translations** (`/admin/options/translation`) or via the `.env` file.
>
> Please refer to the updated guide: **[[Language configuration and timezone]]**.

---

### Legacy (v3 / Manual Setup)

In older versions of HROOT, the default locale was set in `config/application.rb` and email date formats were customized directly in `config/locales/en.yml`. In modern Docker installations, manual changes inside container files are overwritten during updates. Please use the Web UI or `.env` configuration instead.
