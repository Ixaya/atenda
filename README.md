# Atenda — open source modules

Event management for [Ixaya Manager](https://github.com/Ixaya/Manager), published as one
package per module (`modules/atenda_*`):

| Module | What it does |
|---|---|
| `atenda_events` | Tenant, event series and events: the spine every other module hangs from. |
| `atenda_agenda` | Agenda, sessions and per-session capacity. |
| `atenda_speakers` | Speakers and their sessions. |
| `atenda_registrations` | Registration of attendees, without requiring an account. |
| `atenda_tickets` | Tickets, courtesy passes and QR check-in. |
| `atenda_memberships` | Membership levels and published attendee profiles. |
| `atenda_sponsors` | Sponsors, their level and their benefits. |
| `atenda_exhibitors` | Exhibitor companies, their stand, team and leads. |
| `atenda_b2b` | Attendee-to-attendee B2B chat. |
| `atenda_notifications` | Transactional email notifications. |
| `atenda_branding` | Tenant branding applied to panels and public pages. |
| `atenda_payments` | Payment gateway integration. |

Each module is an installable `ixaya-manager-module` Composer package: see its own `README.md`,
`composer.json` and `module.json`.

## What is NOT in this repository

The Atenda SaaS (control plane, tenant provisioning, billing, customer and attendee portals and the
marketing site) is closed source. It is not published here and never will be.

## License

MIT — see `LICENSE`. Each module carries its own `LICENSE` copy.
