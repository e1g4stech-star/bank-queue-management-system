# bank-queue-management-system
# 🏦 Bank Queue Management System Enterprise (BQMS)

![Laravel](https://img.shields.io/badge/Laravel-12-red)
![PHP](https://img.shields.io/badge/PHP-8.4-blue)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple)
![MySQL](https://img.shields.io/badge/MySQL-8-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

Bank Queue Management System Enterprise (BQMS) adalah aplikasi antrian bank berbasis web yang dirancang untuk mendukung operasional bank modern.

Sistem ini mendukung:

- Multi Branch
- Multi Counter
- Multi Service
- Real Time Queue
- Display TV
- Voice Calling
- Dashboard
- Report
- REST API
- WebSocket

---

## Technology

| Component | Technology |
|------------|------------|
| Backend | Laravel 12 |
| Frontend | Bootstrap 5 |
| Database | MySQL 8 |
| Cache | Redis |
| Websocket | Laravel Reverb |
| Permission | Spatie Permission |
| Queue | Redis Queue |
| Export PDF | DomPDF |
| Export Excel | Laravel Excel |

---

## Modules

### Authentication

- Login
- Logout
- Reset Password

### Master Data

- Branch
- Counter
- Service
- User
- Role
- Permission

### Queue

- Take Queue
- Call Queue
- Recall
- Hold
- Skip
- Finish

### Display

- TV Display
- Running Text
- Voice Calling
- Video Promotion

### Report

- Daily
- Monthly
- Yearly
- Teller Performance
- SLA

---

## Project Structure

/backend
/docs
/database
/deployment
/docker

---

## Installation

```bash
git clone https://github.com/e1g4stech-star/bank-queue-management-system.git

cd bank-queue-management-system

composer install

cp .env.example .env

php artisan key:generate

php artisan migrate

npm install

npm run dev

php artisan serve
```

---

## Roadmap

- [x] Project Planning
- [ ] SRS
- [ ] UML
- [ ] ERD
- [ ] Authentication
- [ ] Dashboard
- [ ] Queue Management
- [ ] Display TV
- [ ] Report
- [ ] REST API
- [ ] WebSocket

---

## License

MIT License

---

## Developer

Agus Soleh

Powered by Laravel 12
