# MatriPulse

**Continuous risk monitoring for high-risk pregnancies — built for Omnikon National Hackathon 2026**

MatriPulse turns an expectant mother's own smartphone into a daily maternal-health check-in tool. It logs vital signs, scores them against clinically validated high-risk pregnancy thresholds, and automatically alerts caregivers and health workers the moment a danger sign appears — closing the monitoring gap for women in remote or under-resourced areas.

---

## Problem Statement

**Omni_BioTech_4 — Continuous Monitoring for High-Risk Pregnancies**

High-risk pregnancies need frequent monitoring that is often inaccessible to women in remote areas. Most existing tools are either static logging calendars or generic pregnancy-week trackers — neither scores data against real clinical risk thresholds or alerts a caregiver in time.

## Our Solution

MatriPulse is a **hybrid, low-cost vitals companion**:

- **Manual entry is the core input method**, with optional low-cost Bluetooth BP / glucose / pulse-ox devices for higher accuracy — no clinical-grade wearables required, and it runs on any existing smartphone.
- **Vitals tracked:** blood pressure, heart rate, weight, blood glucose, temperature, and fetal movement counts — scored against a clinically defined, trimester-specific risk rubric.
- **Fetal movement tracking** uses the validated **Cardiff "Count-to-Ten" method**: the mother taps once per felt movement, and the app times how long it takes to reach 10 movements, flagging a danger sign if it exceeds 2 hours.
- **Immediate, plain-language feedback** (e.g. *"Your blood pressure is high — rest and recheck in 30 minutes"*) plus automatic danger-sign flagging.
- **Privacy by design:** only aggregated risk scores and summaries sync to the caregiver/ASHA/doctor dashboard. Raw vitals stay on-device, encrypted with AES-256, and any data in transit uses TLS.

### What makes this different

| | Generic pregnancy trackers | ASHA-worker registers | MatriPulse |
|---|---|---|---|
| Logs vitals | ✅ | ✅ (manual, periodic) | ✅ (continuous) |
| Scores against clinical thresholds | ❌ | ❌ | ✅ |
| Real-time caregiver alerts | ❌ | ❌ | ✅ |
| Works offline | ❌ | ✅ | ✅ |
| Hardware required | Varies | None | None (optional BLE) |

---

## System Architecture

```
Mother App (client)              Risk Scoring Engine           Alert & Feedback Engine
 Vitals entry + kick-count   →    Clinical threshold rules  →   Danger-sign detection
 + BLE sync                              │                              │
      │                                  │                              ▼
      ▼                                  ▼                     Real-time feedback
 Backend API (Node.js/Flask)  →     Database                   Risk alert, care guidance
      │                        (Vitals history, risk logs)
      ▼                                  │
                                          ▼
                              Caregiver / ASHA / Doctor Dashboard
                                          │
                                          ▼
                        Progress Analytics & Trend Visualization
                      (Chart.js — BP trend, glucose trend, kick-count adherence)
```

**Flow:** The mother logs or syncs vitals via the app, which works fully offline and syncs when connectivity returns. Values are checked against trimester-specific clinical thresholds to compute a risk score. If a danger sign is detected, an automatic SMS/push alert is sent to the caregiver and nearest health worker, alongside plain-language self-care guidance.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React Native (mobile-first, offline-first) |
| Vitals capture | Manual entry + optional Bluetooth BP / glucose / pulse-ox devices |
| Risk scoring | Rule-based clinical thresholds + trend detection (JavaScript / Python) |
| Backend | Node.js (Express) / Flask |
| Database | MongoDB / PostgreSQL |
| Alerts | Twilio SMS + push notifications (low-connectivity fallback) |
| Analytics | Chart.js / Plotly |

## Sample Risk-Scoring Rule

```
IF systolic BP ≥ 140 OR diastolic BP ≥ 90
   AND confirmed on 2 consecutive readings
   → Moderate Risk: self-care guidance + recheck timer

IF systolic BP ≥ 160 OR diastolic BP ≥ 110  (ACOG severe-feature criteria)
   → High Risk: immediate SMS alert to caregiver + ASHA worker
```

---

## Hackathon MVP Scope

The demo build focuses on **one indicator done well**: blood pressure / preeclampsia screening, end-to-end from entry → risk score → SMS alert. Multi-vital tracking, glucose/pulse-ox device integration, and full trend analytics are on the post-hackathon roadmap.

## Roadmap

- [ ] Blood pressure entry + risk scoring engine (MVP)
- [ ] SMS/push alert pipeline (Twilio)
- [ ] Fetal movement (Count-to-Ten) tracker
- [ ] Bluetooth device integration (glucose, pulse-ox)
- [ ] Caregiver/ASHA dashboard with trend analytics
- [ ] Multi-language support for regional deployment

---

## Feasibility

- Low-cost Bluetooth BP/glucose/pulse-ox monitors are already widely available, and the app also supports manual entry — no dependency on expensive or specialised hardware.
- The Cardiff Count-to-Ten method requires no hardware at all, keeping the highest-value feature dependency-free.
- Offline-first design with SMS fallback handles rural connectivity gaps.
- Guided input UI with built-in sanity-check ranges reduces manual entry errors.

## Impact

- **Mothers** in rural or under-resourced areas get continuous monitoring without frequent, costly clinic visits.
- **Caregivers**, who are usually not medically trained, get an objective early-warning system instead of relying on the mother reporting symptoms late.
- **Doctors and ASHA workers** get longitudinal vitals data between visits, enabling earlier intervention instead of relying on recall at the next appointment.

---

## Disclaimer

MatriPulse is a **screening and support tool**, not a diagnostic replacement. All clinical thresholds are based on published WHO / FOGSI / ACOG guidelines, and the app is designed to support — not replace — professional clinical judgement.

## References

- World Health Organization — [WHO Recommendations on Antenatal Care for a Positive Pregnancy Experience](https://www.who.int), 2016
- FOGSI–GESTOSIS–ICOG — Good Clinical Practice Recommendations on Hypertensive Disorders in Pregnancy (HDP), 2019
- American College of Obstetricians and Gynecologists — [ACOG Practice Bulletin No. 222](https://www.acog.org), "Gestational Hypertension and Preeclampsia," 2020
- Cardiff "Count-to-Ten" Fetal Movement Method — validated clinical protocol for maternal self-monitoring of fetal movement

---

## Team

**Team Nexus** — Omnikon National Hackathon 2026, BioTech & HealthTech track

- Janani S — Team Lead
- Yogeshwaran S

---

## License

This project was built for the Omnikon National Hackathon 2026. License to be finalized post-submission.
