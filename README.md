# Rehab Vision

**Camera-guided home rehabilitation tracking for stroke patients — no wearables, no clinic visit required.**

## Problem Statement
Omni_BioTech_13 — Home Rehabilitation Tracking for Stroke Patients
BioTech & HealthTech Track (Software)

## Overview
Stroke recovery depends on consistent, correctly-performed physiotherapy — but most patients can't access a therapist daily, especially in rural or under-resourced areas. Rehab Vision turns a patient's own smartphone or laptop camera into a real-time physiotherapy assistant, using on-device pose estimation to track exercise form, count repetitions, and give plain-language feedback, with progress synced to a caregiver/therapist dashboard.

## Team
**RecoVerse**
- Janani S (Team Lead) — [janani.s.2024.it@rajalakshmi.edu.in]

## Tech Stack (planned)
- **Pose Estimation:** MediaPipe Pose
- **Frontend:** React + Webcam API
- **Backend:** Node.js (Express) / Flask
- **Database:** MongoDB / PostgreSQL
- **Analytics:** Plotly / Chart.js

## Status
📄 Phase 1 — Idea Submission (see `Rehab_Vision_Idea_Submission.pdf` in this repo)
Code development begins after Phase 1 shortlisting.

## Key Features (planned)
- Live pose overlay with real-time skeleton tracking
- Exercise-specific scoring rubric (joint-angle based, not generic motion detection)
- Automatic rep counting with jitter smoothing
- Plain-language real-time feedback cues
- Session history & progress trend charts
- Read-only caregiver/therapist dashboard
- Privacy-first: video processed on-device, never uploaded
