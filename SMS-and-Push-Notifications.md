# SMS Reminders, SMS Messages and Push Notifications

This page describes the **SMS Reminders**, **Custom SMS Messages**, and **Web Push Notifications** systems in `hroot` version 4.0.

> [!NOTE]
> All SMS and Push notifications features can be toggled on/off in Site Settings (Features switches) and are subject to user-specific preference toggles inside their participant profiles.

---

## 1. SMS Reminders (SMS-Reminder)

To improve attendance rates, `hroot` can automatically send text message reminders to participants before a session begins.

- **Dual Reminders**: The system supports two separate reminder triggers:
  - **First SMS Reminder**: Sent at a configured number of hours before the session start (e.g. 48 hours).
  - **Second SMS Reminder**: Sent closer to the session start (e.g. 2 hours) as a final warning.
- **Custom Templates**: Default SMS text templates can be defined globally under Site Settings (Options > Emails) and overridden on a per-experiment level.
- **Opt-In/Out**: Participants can manage their mobile numbers and opt in or out of SMS reminders under their profile settings (`account/sms_reminder`).

---

## 2. Custom SMS Messages (SMS-Nachrichten)

Experimenters with the `send_session_messages` privilege can send direct custom SMS messages to participants:
- **Individual SMS**: Send a custom text message to a specific registered participant via the session participants action menu.
- **Bulk SMS**: Send a text announcement to all participants registered in a session at once.

---

## 3. Web Push Notifications

Participants using modern desktop or mobile browsers can subscribe to Web Push Notifications.

- **VAPID Keys**: Built-in VAPID keys (`VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` in `.env`) handle encryption handshake between the server and the browser push service.
- **Subscription Prompt**: Users are prompted to allow push notifications when logging in or via a prompt on their account panel (`account/push_prompt`).
- **Push Notification Types**:
  - **Invitations**: Notifies when invited to a new experiment.
  - **Digests**: Notifies when a new digest list is compiled.
  - **Confirmations**: Triggers upon registration confirmation.
  - **Waiting List**: Alerts when a seat becomes available on a session's waiting list.
  - **Reminders**: Standard browser-level session reminders.
  - **Warnings**: Alerts on no-shows or account retention (e.g., 1-year inactivity warnings).

---

## 4. Gateway Integration & Developer Interception

## 4. Gateway Integration & Developer Interception

### API-based SMS Gateway (`sms-gate.app`)
Outbound SMS is handled via direct API integrations to external gateways like [sms-gate.app](https://sms-gate.app).

#### Option A: Docker Deployment (Pre-Configured)
If deploying via Docker Compose, the `sms-gateway` and `sms-gateway-worker` services are **fully configured out-of-the-box**. 
1.  In your `.env` file, configure the following variables:
    *   `SMS_FEATURE_ENABLED=true`
    *   `SMS_SEND_MODE=api`
    *   `SMS_GATEWAY_DOMAIN=sms.your-hroot-domain.com` (Subdomain for the gateway)
    *   `SMS_GATEWAY_API_URL=https://sms.your-hroot-domain.com/api/3rdparty/v1/messages`
    *   `SMS_GATEWAY_API_PASSWORD=your-secret-gateway-password`
    *   `SMS_GATEWAY_API_USERNAME=hroot`
2.  MySQL automatically handles the `sms_gateway` database creation if configured. Run `docker compose up -d` to launch.

#### Option B: Manual / Non-Docker Setup
If you are hosting the gateway manually, create a `config.yml` configuration file based on the template:

```yaml
database:
  host: "localhost"           # Database IP/hostname
  port: 3306
  user: "your-db-username"
  password: "your-db-password"
  database: "sms_gateway"
  timezone: "UTC"

gateway:
  mode: "private"
  private_token: "your-secret-gateway-password" # Must match SMS_GATEWAY_API_PASSWORD

http:
  listen: "0.0.0.0:3000"
  proxies:
    - "0.0.0.0/0"
  api:
    path: "/api"

jwt:
  secret: "your-custom-jwt-secret-key"
  access_ttl: "15m"
  refresh_ttl: "720h"
```

---

## 5. Developer Interception (Non-Production)
In development or staging environments, real SMS and Push notifications are intercepted to avoid spamming actual phone numbers:
*   **SMS Interception**: Configured via `SMS_INTERCEPTOR_NUMBER` in `.env`.
*   **Push Interception**: Configured via `INTERCEPTOR_EMAIL` in `.env`.
*   When active, real outbound messages are blocked, and notification payloads are printed directly to the environment logs for verification.
