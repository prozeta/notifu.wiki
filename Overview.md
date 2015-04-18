## Features
- Modular Sensu event handling service
- Highly-Available
- Contacts
- Groups
- Escalations
- Analysis logging
- API (TBD)
- Handling by configurable jobs (called *actors*)

## Actors (workers for sending notifications)
- STDOUT
- SMTP (via Sendmail)
- Gammu SMS bridge
- Twilio Call (calls custom HTTP API)