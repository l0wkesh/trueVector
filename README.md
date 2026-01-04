# LiminaL

> *A threshold between autopilot and awareness.*

**Liminal** is a quiet web application designed to help people notice when their days begin to blur, reflect on how their time is experienced, and gently interrupt patterns of drift caused by constant digital consumption.

It does not optimize productivity.
It does not gamify self-care.
It does not offer advice.

It exists to make lived time visible.

---

## Why Liminal exists

In a digital environment of infinite scrolling and fragmented attention, many people don’t feel *unproductive* — they feel **unpresent**.

Days pass quickly.
Memories thin.
Weeks collapse into each other.

Liminal treats this not as a motivation problem, but as a **perception problem**.

The goal is simple:

> Create a daily threshold where a person briefly meets themselves again.

---

## Core ideas

Liminal is built around three principles:

### 1. Time is experienced, not measured

Clock time alone does not explain why life feels fast or empty.
Liminal tracks *perceived* time, not just elapsed time.

### 2. Reflection anchors memory

A day that is acknowledged is less likely to disappear.
Short, low-friction reflection is enough to create a memory trace.

### 3. Awareness precedes change

Liminal does not try to fix behavior.
It helps users notice patterns and choose whether to intervene.

---

## What the app does (v0)

* Daily check-in (30–120 seconds)

  * Did the day feel lived or did it slip by?
  * Rough estimate of unintentional time (e.g. doom scrolling)
  * One-line text or short voice reflection
  * Optional stillness / pause

* Calendar as a **witness map**

  * Days are marked when they are acknowledged
  * No streaks, no penalties, no “missed day” guilt

* Drift detection (lightweight, non-judgmental)

  * Identifies patterns where days consistently feel fast, unremembered, or unintentional
  * Responds with minimal language and optional pauses

---

## What Liminal is *not*

* Not a productivity tool
* Not a habit tracker
* Not a meditation app
* Not a screen blocker
* Not a mental health replacement

Liminal is a **mirror**, not a coach.

---

## Tech stack

**Frontend**

* Next.js (React)
* Tailwind CSS (minimal usage)
* SVG-based visualizations
* Framer Motion (subtle transitions)

**Backend**

* FastAPI (Python)
* SQLite (initially)
* PostgreSQL (planned)

**Data & Analysis**

* Pandas / NumPy
* Classical statistical methods
* ML integration planned (scikit-learn)

---

## ML roadmap (planned, not hype)

Liminal is designed to be **ML-ready**, but avoids premature complexity.

Planned applications include:

* Pattern clustering of time-perception states
* Drift risk prediction based on recent behavior
* Personalized intervention effectiveness (what slows time for *this* user)

No deep learning.
No black-box models.
Only interpretable, applied ML.

---

## Design philosophy

* Fewer features, deeper intention
* Silence over stimulation
* No dashboards by default
* One metaphor, consistently applied
* If it feels slightly empty, it’s working

---

## Status

Liminal is currently in **active development**.

This project is intentionally built in public, evolving slowly and deliberately.

---

## Closing note

> A lapse noticed is no longer a lapse.

Liminal exists for that noticing.
