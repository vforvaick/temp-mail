# Changelog

All notable changes to the "Cloudflare Temp Email" project will be documented in this file.

## [2025-12-28] - Initial Deployment
### Added
- **Full Deployment**: Deployed frontend to Cloudflare Pages and backend to Workers.
- **D1 Database**: Created and initialized `temp-mail-db`.
- **Email Routing**: Configured catch-all for `@mail.ahmari.my.id`.
- **Localization**: Set default language to English (`en`).
- **Security**: Configured secure JWT secret and admin password.

### Configuration
- **Domain**: `ahmari.my.id` (Mail subdomain: `mail.ahmari.my.id`)
- **Admin**: Enabled at `/admin` path.

### Reference
- Session: `a41f5a92`
