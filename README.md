# Sunrise Dental Clinic — Online Appointment & Patient Management System

A full-stack Java coursework project for **CIS6003 Advanced Programming**
(Cardiff Metropolitan University / ICBT Campus), implementing a distributed,
three-tier appointment and billing system with a Spring Boot REST API, a
MySQL database (via XAMPP), and a static HTML/CSS/JS client.

**Student:** Kirisha – JF/BSCSD/19/33 – BSc SE (Top-Up)

## Project layout

```
sunrise-dental-clinic/
├── backend/              Spring Boot 3 (Java 17) REST API — Maven project (use ./mvnw)
├── frontend/              Static HTML/CSS/JS client (Bootstrap 5, vendored locally)
├── database/              MySQL schema.sql (tables, triggers, procedure, views, seed data)
└── testing/postman/       Postman collection used for API testing
```

## Quick start

```
1. Start MySQL (XAMPP) and import database/schema.sql
2. cd backend && ./mvnw.cmd spring-boot:run        (API on http://localhost:8082)
3. Serve frontend/ via XAMPP Apache (or any static server) on http://localhost/sunrise-dental-clinic-client/
4. Log in with admin / admin123 or kirisha / Kirisha@123
```

## What's implemented

Every functionality from the assignment brief (login, register a new
appointment, search/display appointment details, calculate & print a bill, a
help section, and a safe exit/logout) plus a distributed REST API, five GoF
design patterns, a three-tier architecture, and a MySQL database with
triggers/a stored procedure/views for advanced reporting.

## Branching

This repository uses a `dev` / `release` branching model: `dev` is the
active development branch, `release` tracks the latest stable snapshot.
