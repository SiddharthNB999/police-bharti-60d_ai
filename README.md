# SHADOW — Police Bharti 60-Day AI Training Tracker

<p align="center">
  <strong>An intelligent, safety-first training and performance tracking platform for Maharashtra Police Bharti aspirants.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-22c55e?style=flat-square" alt="Project Status: Active">
  <img src="https://img.shields.io/badge/Platform-Android%20PWA%20%7C%20Web-3b82f6?style=flat-square" alt="Platform: Android PWA and Web">
  <img src="https://img.shields.io/badge/Offline-Capable-f59e0b?style=flat-square" alt="Offline Capable">
  <img src="https://img.shields.io/badge/License-Personal%20%26%20Non--Commercial-a855f7?style=flat-square" alt="Personal and Non-Commercial License">
</p>

---

## Overview

**SHADOW** is a mobile-first, offline-capable Progressive Web Application (PWA) developed to support candidates preparing for the physical examination of the Maharashtra Police Bharti recruitment process.

The platform combines structured physical training, performance analytics, daily readiness monitoring, nutrition tracking, and AI-assisted coaching into a single training management system.

Designed with practical training conditions in mind, SHADOW supports athletes training on mud and dirt grounds with minimal equipment and accessible resources. Its primary objective is to help candidates monitor their progress, maintain training consistency, identify performance gaps, and make informed training decisions throughout a structured 60-day preparation cycle.

**Live Application:** [https://siddharthnb999.github.io/police-bharti-60d_ai/](https://siddharthnb999.github.io/police-bharti-60d_ai/)

---

## Core Capabilities

### 1. Structured 60-Day Training Programme

A sequential training programme designed to support progressive physical development. Features include:

- Day-by-day training schedules.
- Structured warm-up and cool-down routines.
- Exercise sets, repetitions, and rest intervals.
- Technique instructions and training cues.
- Exercise modification options.
- Workout completion and consistency tracking.

### 2. Safety-First Readiness Monitoring

An intelligent readiness monitoring system that evaluates daily training conditions.

| Status | Meaning |
| :--- | :--- |
| 🟢 **Green** | Suitable for planned training |
| 🟡 **Yellow** | Reduced intensity or modified training may be appropriate |
| 🔴 **Red** | Training should be stopped or avoided pending appropriate assessment |

The readiness engine considers:

- Sleep quality and duration.
- Daily energy levels.
- Muscle soreness.
- Fatigue.
- Hydration.

> **Safety override:** Symptoms such as joint pain, fever, dizziness, chest pain, or significant injury indicators trigger **RED** status regardless of the numerical readiness score.

### 3. Event-Specific Performance Analytics

SHADOW provides dedicated tracking and analysis for the major physical examination events.

#### 1600-Metre Running
- Records four individual 400-metre lap splits.
- Calculates average pace per kilometre.
- Identifies the fastest and slowest laps.
- Evaluates split consistency.
- Preserves missing split data instead of generating artificial values.

#### 100-Metre Sprint
- Tracks sprint performance over time.
- Distinguishes between:
  - Hand-timed results.
  - Electronically timed results.
  - Estimated results.
- Maintains timing-method distinctions for more meaningful comparisons.

#### Shot Put — 7.50 kg
- Records individual attempts.
- Separates legal attempts from fouls.
- Calculates performance averages.
- Tracks personal-best distances.
- Monitors shoulder and elbow discomfort.
- Fouled attempts are excluded from valid performance records.

#### Strength and Mobility
Supports four workout completion states:
- **Completed**
- **Modified**
- **Partially Completed**
- **Skipped**

Original training prescriptions are preserved to maintain historical accuracy and distinguish planned training from actual performance.

### 4. Affordable Indian Nutrition Planner

A practical nutrition tracking system based on commonly available and affordable Indian food sources.

**Tracked nutritional parameters:**
- Total calories.
- Protein intake.
- Carbohydrate intake.
- Fat intake.
- Daily water consumption.

**Supported everyday food examples:** Eggs, soy chunks, dal, chana, peanuts, milk, curd, rice, and chapati.

The system is designed to help candidates monitor their nutritional habits without depending on expensive supplements or complicated meal-planning systems.

### 5. SHADOW AI Coach

An AI-assisted coaching system designed to provide training-related guidance using available performance and training records.

**Online mode:**
- Integrates with Gemini AI through a securely configured backend or proxy.
- Uses verified local records as its contextual data source.
- Provides contextual training and performance guidance.

**Offline mode:**
- Automatically switches to a deterministic fallback engine when an internet connection is unavailable.
- Provides rule-based responses using locally available records.
- Maintains core coaching functionality without depending on an external AI service.

### 6. Data Management and Portability

SHADOW follows a local-first data management approach. Key capabilities:

- Local data persistence using `localStorage` and `IndexedDB`.
- Versioned data schema and migration support.
- JSON-based data backup.
- JSON data restoration.
- Backup and restore without embedding API keys.

Users retain access to their locally stored training records without requiring a permanent internet connection.

### 7. Progressive Web Application (PWA)

Built to provide an accessible mobile-first experience. Features include:

- Android home-screen installation support.
- Responsive user interface.
- Dark and light themes.
- Offline-capable functionality.
- Support for screen widths starting at `360px`.
- Web-based accessibility without requiring a traditional application installation.

---

## Technology and Architecture

SHADOW is designed around a local-first application architecture with optional online AI integration.

| Component | Implementation |
| :--- | :--- |
| **Application Type** | Progressive Web Application (PWA) |
| **Primary Platform** | Android and Web |
| **Data Persistence** | `localStorage` / `IndexedDB` |
| **Backup Format** | JSON |
| **AI Integration** | Gemini AI |
| **Offline Coaching** | Deterministic fallback engine |
| **Deployment** | GitHub Pages |
| **Interface** | Responsive, mobile-first UI |

### Architecture Principles

1. **Offline-first:** Core application functionality remains accessible without continuous internet connectivity.
2. **Data integrity:** Training records and performance calculations preserve actual user-entered information.
3. **Safety-oriented:** Readiness monitoring prioritises significant warning symptoms over numerical scores.
4. **Performance transparency:** Different measurement methods and incomplete records remain distinguishable.
5. **Data portability:** Users can export and restore their training information.

---

## Project Structure

```text
police-bharti-60d_ai/
├── .gitignore
├── CHANGELOG.md
├── LICENSE
├── README.md
├── SECURITY.md
├── icon-192.svg
├── icon-512.svg
├── index.html
└── manifest.json
