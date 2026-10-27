To secure administrative accounts, hroot supports Time-based One-Time Passwords (TOTP) for two-factor authentication.

---

## 1. Enabling 2FA

- **Configuration Location**: Navigate to **Site Settings -> Plugins / Features** (`/admin/options/features` under *System & Plugins*).
- **Global Settings**: Check the box **Admin Zwei-Faktor-Authentifizierung (2FA)** (`enable_admin_2fa`). Once active, TOTP 2FA is required for all accounts with the roles `admin` and `banking_admin`.
- **Setup**: Upon logging in, staff members are prompted to scan a QR code using an authenticator app (e.g. Google Authenticator, Bitwarden) and verify the setup with a one-time code.
- **Remember Device**: Users can check "Trust this device" during login to remember the browser for 90 days.

---

## 2. Resetting 2FA Tokens

- **Admin Reset**: If a staff member loses access to their authenticator device, administrators can reset the 2FA configuration in the user's profile settings. This clears the TOTP secret and allows the user to re-register their device upon their next login.
