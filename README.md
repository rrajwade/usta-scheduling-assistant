# USTA Scheduling Assistant

An AI-powered Telegram bot that extracts USTA tennis schedules from screenshots and synchronizes them with Google Calendar.

## Overview

Managing USTA schedules manually is repetitive and error-prone. This project automates the process while keeping the user in control through an approval workflow.

The bot:

- Accepts schedule screenshots through Telegram
- Uses GPT-5 Vision to extract match information
- Presents the extracted schedule for confirmation
- Creates or updates Google Calendar events
- Prevents duplicate calendar updates through request tracking

---

## Features

- Telegram Bot interface
- GPT-5 Vision schedule extraction
- Google Calendar integration
- Human confirmation before calendar updates
- Duplicate protection
- Persistent request tracking
- Oracle Cloud deployment
- HTTPS with Caddy and Let's Encrypt

---

## Architecture

Telegram User
↓
Telegram Bot
↓
n8n Workflow
↓
GPT-5 Vision
↓
Extract Structured Matches
↓
Pending Confirmation
↓
User Approval
↓
Google Calendar

---

## Technology Stack

- n8n
- OpenAI GPT-5 Vision
- Telegram Bot API
- Google Calendar API
- PostgreSQL
- Oracle Cloud VM
- Docker
- Caddy
- DuckDNS

---

## Workflow

1. User uploads a schedule screenshot
2. GPT extracts structured match data
3. Matches are stored as a pending request
4. User reviews extracted schedule
5. User confirms
6. Calendar events are created or updated
7. Request marked as completed

---

## Project Structure

```
Workflows/
Infrastructure/
Docs/
```

---

## Future Roadmap

### v1.1

- Edit Telegram confirmation messages
- Better error handling
- Automatic cleanup of expired confirmations

### v2.0

- Multi-user support
- Google OAuth per user
- Team management

### v3.0

- Captain uploads one lineup
- Automatic player identification
- Personalized confirmations
- Team-wide calendar synchronization

---

## Screenshots

(Add Telegram screenshots here)

---

## License

Private project.