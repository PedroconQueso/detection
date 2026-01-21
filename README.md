📌 Project Summary — Intelligent Behavior-Based Video Monitoring MVP
Purpose

To build a video analytics system that uses AI models to detect high-risk interactions (e.g., violent, coercive behavior) in public camera feeds without facial recognition or identity tracking. The goal is to generate real-time risk scores from behavioral patterns and notify human operators when dangerous situations may be unfolding so help can be sent quickly.

Key Principles
❌ Not Detecting Crimes Semantically

The system does not and should not attempt to label something “sexual abuse” directly because:

AI cannot determine consent or legality reliably.

This avoids dangerous legal and ethical territory.

✅ Focus on Behavioral Patterns

The system instead detects deviations from normal human movement and interaction, e.g.:

Restraining movements

Falls

Rapid asymmetric motion

Prolonged close contact with resistance-like signals

This builds alerts around risk patterns, not crime labels.

High-Level Architecture
[Camera (RTSP/ONVIF)]
       ↓
[Edge Video Processing Node]
   - Frame Sampler
   - Pose Estimation
   - Multi-Person Tracking
   - Feature Extraction
       ↓ (Skeleton JSON only)
[Cloud Backend]
   - Temporal Anomaly Model (LSTM Autoencoder)
   - Risk Scoring
   - Alert Rules
       ↓
[Alert & Human Review]
   - Dashboard
   - Notifications (Email / SMS / Slack)
   - Human confirmation before escalation


Key decisions:

No video stored — only pose/keypoints and behavior vectors preserved.

Human-in-loop alerts — automatic dispatch only after operator review.

Modules & Responsibilities
✅ 1. Frame Sampler

Pulls video frames at moderate FPS (5–10 FPS).

Downscales for performance.

Discards raw images after pose extraction.

✅ 2. Pose Estimation

Converts each person into a skeleton (keypoints) representation.

Libraries: MediaPipe Pose (open-source, real-time)

✅ 3. Multi-Person Tracking

Maintains consistent skeleton tracks over time.

Can be built with DeepSORT variants that focus on motion only.

✅ 4. Feature Extraction

Computes movement and interaction features:

Distances between skeletons

Relative velocities

Contact/close proximity features

Fall or abrupt motion patterns

✅ 5. Temporal Behavior Model

Learns what “normal” motion looks like and highlights deviations.

MVP approach: LSTM Autoencoder that outputs anomaly score.

✅ 6. Risk Scoring Engine

Combines:

Anomaly score

Rule-based triggers

Interaction flags

Outputs risk score used for alerts.

✅ 7. Alerts & Human Review

Displays skeleton sequences only.

Sends alerts with risk explanation.

Operator confirms or dismisses — no automatic dispatch without human oversight.

Primary Tools & Libraries
Component	Suggested Tools
Frame sampling	opencv-python, ffmpeg
Pose estimation	MediaPipe Pose (fast, edge-capable)
Tracking	DeepSORT variants
Temporal modeling	PyTorch (+ LSTM autoencoder)
Backend API	FastAPI
Notifications	SMTP, Twilio, Slack/PagerDuty, Redis queues
Dashboard	Web frontend (React / simple template)
Ethics, Privacy & Safety

No facial features processed or stored.

No identity tracking — only anonymized skeletons.

Human review required before any emergency response dispatch.

Design for explainability (feature vectors + risk flags).

Similar Existing Research / Systems

There are existing research efforts on automated behavior and violence detection from video, but no mainstream production system that reliably detects specially sexual abuse behavior in real public CCTV:

✔ Violence / abnormal behavior detection research

Deep learning models that detect violence in surveillance using CNN + RNN architectures.

Skeleton-based interaction features for violence detection research (e.g., DIFEM).

Surveys on abnormal human behavior detection in videos indicate many academic approaches and open datasets.

✔ Commercial platforms exist

Video analytics vendors that detect aggression and abnormal behavior in real environments (e.g., aggression detection modules in industrial, airport settings)

✔ DARPA / research projects on automated CCTV analysis

Older programs like DARPA’s VIRAT focused on search and automated activity detection from surveillance.

❗ But none currently available that reliably detect sexual abuse behavior without heavy legal and technical risk — which is why focusing on patterns rather than crime labels is important.

Estimated Time & Cost (Summary)
🧑‍💻 Solo Specialist (Strong ML + Backend skills)

4 months MVP

Approx: $3,000–$6,000 (hardware + cloud)

👥 Small Team (2–3 developers)

10–12 weeks

Approx: $70k–$105k (engineering + infra + legal advice)

🏙️ City Pilot (Production)

6+ months

Approx: $200k–$250k (hardware, engineering, ops, legal)
