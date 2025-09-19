# 🏗️ System Blueprint

## **Core Features (MVP)**

1. **Chatbot Personalization**

   * User creates profile (age, gender, medical history, preferred language).
   * LLM tailors Q\&A → *“For women 40+, chest pain → more urgent recommendation.”*

2. **Manual Doctor Search (Fallback)**

   * Filters: specialization, location, consultation mode (tele/physical), cost.
   * Provides safety if chatbot fails / user doesn’t trust AI.

3. **Consultation + Local Support**

   * In-app video/voice (via WebRTC or Teleconsult API).
   * Map view of **nearby pharmacies** with medicine stock info (basic first).

---

## **EDGE (Enhancements & Extensions)**

### 1. **External APIs**

* **Teleconsultation API** → Twilio / Jitsi / Daily.co.
* **Pharmacy Integration** → REST endpoints for local chemists.
* **Alerts/Reminders** → SMS/WhatsApp via Gupshup / Twilio.
* **Multilingual Support** → Indic NLP / Google Translate.

---

### 2. **Microservices (for Scaling & Flexibility)**

* **AI Symptom Checker Service** → Node.js or FastAPI + vector DB.
* **Pharmacy Stock Service** → CRUD for medicine inventory.
* **Notification Service** → decoupled SMS/WhatsApp/email system.
* **Analytics Service** → dashboards (patients served, doctor load, medicine shortages).

---

### 3. **Advanced Features (Roadmap)**

* **Offline Mode (PWA)** → cache health records & consult notes.
* **AI Medicine Explainability** → *“Paracetamol helps reduce fever, not a cure.”*
* **Ambulance Routing** → map integration + emergency alert.
* **Doctor Availability Prediction** → AI scheduling for hospital load balancing.
* **Role-Based Dashboards**

  * Gov → shortage & trend reports.
  * NGOs → outreach tracking.

---

⚡ So the **narrative** becomes:

* *MVP solves the access gap (chatbot + doctor recommendation + consults).*
* *Edge layer future-proofs it with APIs, microservices, offline support, and advanced AI.*

---