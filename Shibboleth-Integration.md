# Shibboleth / DFN AAI Integration

This page describes the optional SAML authentication via Shibboleth (DFN-AAI / eduGAIN) using `omniauth-saml`.

> [!NOTE]
> If enabled, Shibboleth login options are automatically shown to participants on the registration/login pages. This feature can be turned on/off under features in Site Settings or via the `.env` file.

## Configuration via Environment Variables

The app reads the Shibboleth configuration from the `.env` file or directly from system environment variables. Adjust these values inside your `.env` file:

- `SHIBBOLETH_ENABLED=false` - Set to `true` to enable SAML/Shibboleth logins and register the OmniAuth strategy on boot.
- `ENROLLMENT_VERIFICATION_ENABLED=true` - Controls whether identity/enrollment verification is required.
- `SHIBBOLETH_USE_DISCOVERY_SERVICE=false` - Set to `true` to use a discovery service instead of a single fixed IdP.
- `SHIBBOLETH_DS_URL=https://wayf.example.com/DFN-AAI/wayf` - URL of the identity discovery service.
- `SHIBBOLETH_SP_ENTITY_ID=https://sp.example.com/shibboleth` - Your Service Provider (SP) entity ID.
- `SHIBBOLETH_IDP_ENTITY_ID=https://idp.example.com/shibboleth` - The target Identity Provider (IdP) entity ID.
- `SHIBBOLETH_IDP_SSO_TARGET_URL=https://idp.example.com/idp/profile/SAML2/Redirect/SSO` - The SSO endpoint URL of the IdP.
- `SHIBBOLETH_CERT_PATH=/rails/certs/sp-cert.pem` - Absolute path to the Service Provider certificate file.
- `SHIBBOLETH_KEY_PATH=/rails/certs/sp-key.pem` - Absolute path to the Service Provider private key file.
- `OMNIAUTH_FULL_HOST=https://hroot.example.com` - The full domain and protocol matching your Service Provider metadata.
- `SHIBBOLETH_IDP_CERT` (Optional) - Can be specified to override the IdP certificate instead of using the default configuration files.

## Example `.env` Configuration

```dotenv
SHIBBOLETH_ENABLED=true
ENROLLMENT_VERIFICATION_ENABLED=true
SHIBBOLETH_USE_DISCOVERY_SERVICE=false
SHIBBOLETH_SP_ENTITY_ID=https://sp.example.com/shibboleth
SHIBBOLETH_IDP_ENTITY_ID=https://idp.example.com/shibboleth
SHIBBOLETH_IDP_SSO_TARGET_URL=https://idp.example.com/idp/profile/SAML2/Redirect/SSO
SHIBBOLETH_CERT_PATH=/rails/certs/sp-cert.pem
SHIBBOLETH_KEY_PATH=/rails/certs/sp-key.pem
OMNIAUTH_FULL_HOST=https://hroot.example.com
```

## Attribute Mapping

The attributes returned by your IdP may vary. The default mapping in `User.from_omniauth` handles standard attributes (such as `info.email`, `info.first_name`, and `info.last_name`). If your IdP uses custom field names (for example, `mail`, `givenName`, `sn`, or `eduPersonPrincipalName`), you can adjust the attribute mapping to match your university's Identity Provider schema.

## User Linking Flow

When a participant authenticates via Shibboleth:
1. **Existing Account Linking**: If the email matches an existing account, the user is prompted to link their account to Shibboleth.
2. **Account Creation**: If no account exists, a new hroot account is created automatically using details retrieved from the Shibboleth metadata (first name, last name, email).

## Troubleshooting

1. **Verify Routes**:
   Verify that the Shibboleth routes are loaded by running:
   ```bash
   bin/rails routes | grep saml
   ```
2. **Check Strategy Registration**:
   To confirm that the OmniAuth strategy successfully loaded on boot, run:
   ```bash
   bin/rails runner "puts Rails.configuration.x.shibboleth_enabled; puts defined?(OmniAuth) ? OmniAuth.strategies.inspect : 'OmniAuth not loaded'"
   ```
3. **Check Logs**:
   If redirects fail or the signature verification fails, check the logs in `log/production.log` or `log/development.log` and make sure your `OMNIAUTH_FULL_HOST` and SP certificates match the metadata uploaded to the DFN/eduGAIN registry.
