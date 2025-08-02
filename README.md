# Secure-Multimodal-Assistant-for-IoT-Access-in-Noisy-Urban-Environments
An offline-first secure assistant combining voice, face, and PIN authentication to control IoT devices, launch apps, and interact via chatbot. Features noise-resistant recognition, intrusion detection with alerts, role-based access, and privacy-focused local storage, operating reliably in noisy urban settings with online and offline resilience.

This project develops a multimodal, privacy-first secure assistant for access control in noisy urban environments, combining voice recognition, face authentication, protected command semantics, and IoT device orchestration. It functions as both an intelligent unlock system and a contextual personal/admin assistant—authenticating users, executing commands, detecting intrusions, and handling fallback scenarios, all with strong security and resilience.
Key Features:

#Multimodal Authentication: Voice, face recognition, and PIN code are fused to verify identity. High-risk or sensitive commands (e.g., launching communication apps) require the personalized wake keyword (“Jumana”) plus secondary confirmation to thwart spoofing. The system computes similarity/confidence scores for face and voice matches; ambiguous cases trigger escalation (extra factor or admin review).

Noise-Resistant Voice Interface: Real-time noise cancellation enables reliable speech-based control despite traffic, crowds, or construction noise. Wake-word detection (“Jumana”) activates the assistant; if voice fails, typed input is available as graceful degradation.

Face Recognition with Confidence Metrics: Live captures are compared against encrypted local face templates. Matches include accuracy percentages, and low confidence invokes additional challenges to prevent unauthorized entry.

IoT Integration & Control: Authenticated users can operate connected IoT devices (locks, sensors, lights, etc.) through voice or typed commands, mediated by a Raspberry Pi. Access is role-based: admins, regular users, guests have differentiated privileges.

Conversational Assistant: After authentication, users can interact via a chatbot-like interface—ask questions, receive personalized greetings, open apps (WhatsApp, YouTube), place calls (e.g., admin or police), or fetch system status. Interaction is both audio (speech synthesis feedback) and visual (on-screen dashboard).

Intrusion Detection System (IDS): Monitors for anomalies or invalid access attempts. On detection, it captures voice/face samples of the intruder, logs contextual metadata, and sends alerts via email and SMS (with offline fallback), including evidence for admin review or escalation.

Protected Keyword Enforcement: Sensitive operations require the wake term and may demand re-authentication—e.g., “Jumana open WhatsApp” rather than plain “open WhatsApp.” If the system suspects misuse, it blocks or prompts for PIN entry.

Local-First Security & Privacy: All biometric data (voiceprints, facial embeddings), logs, and profiles are stored locally and encrypted, eliminating dependence on third-party cloud services to reduce attack surface and protect user privacy.

Offline/Online Resilience: Core authentication and decision-making work offline. Alerts and external integrations use online connectivity when available; when Wi-Fi or main power fails, fallback channels (SMS, local notification, solar-assisted power backup) keep critical capabilities alive.

Power Reliability: Incorporates auxiliary power ideas (e.g., small photovoltaic panel and buffering) to ensure uptime during grid instability.

Role-Based Admin Controls: Admins can view logs, override anomalies, remove system prompts/ads, access chat histories, and manually intervene. They can also receive real-time intruder evidence and take corrective actions.

User Experience Enhancements: Personalized greetings (by name and time), clear visual feedback (auth status, confidence scores), alternate input when voice is degraded, and dynamic response adaptation based on behavior.

Security Hardening: Anti-spoofing via pattern/matrix analysis (face movement, voice cadence), threshold-based multi-factor enforcement, and audit trails for all sensitive actions.

Architecture Overview:

Input Layer: Wake-word detection (Porcupine), microphone with noise filtering, camera feed, and text fallback.

Authentication Engine: ML-based embedding generation for voice/face, PIN verification, protected keyword logic, confidence fusion.

Command Dispatcher: Maps authenticated intents to IoT actuations, application launches, communications, or conversational replies.

IDS & Logging: Tracks suspicious behavior, unauthorized attempts, and aggregates evidence.

Communication Layer: Email/SMS alerts (including intruder samples), audio feedback (pyttsx3), visual dashboard (Eel + frontend), emergency call capabilities.

Storage: Encrypted local database (e.g., SQLite) for profiles, logs, history, and biometric metadata.

Power Management: Monitors and switches between main and backup (solar/voltage buffer) seamlessly.

Applications:

Smart homes/offices needing secure, convenient access amid urban noise.

High-security entry points demanding multi-factor, spoof-resistant authentication.

Privacy-sensitive deployments where cloud reliance is unacceptable.

Administrative environments where real-time intrusion detection and auditability are critical.
