# *Core brain of the system*


## 🧠 Core Flow (LLM + Dataset)

1. **User Prompt (Symptom Input)**

   * Patient types: *“I have chest pain and difficulty breathing.”*

2. **AI Chatbot Layer**

   * First, runs **embedding-based similarity search** on your dataset (symptoms ↔ condition ↔ specialization).
   * Then, applies a **decision matrix** (rules/weights) to avoid pure hallucination.
   * Output: structured recommendation like →

     ```json
     {
       "condition_type": "Cardiac",
       "urgency_level": "High",
       "recommended_specialist": "Cardiologist"
     }
     ```

3. **Doctor Recommendation**

   * System fetches available **doctors in that specialization** from DB.
   * Adds **filters**: location, teleconsult availability, cost range.
   * Presents to user in ranked list.

4. **Next Actions**

   * Book consult → Video call / chat.
   * See nearby pharmacy / medicine info (optional for prototype).

---

## 🔧 Technical Architecture (Prototype MVP)

### **LLM + Dataset Approach**

* **Dataset**: curated mapping:

  * Symptoms → Possible conditions
  * Conditions → Specializations
  * (Optional later: Conditions → common meds)

* **Embedding Search**:

  * Use **OpenAI embeddings / HuggingFace models** for similarity search.
  * Store vectors in **Pinecone / Weaviate / Supabase pgvector**.

* **Decision Matrix**:

  * Hardcoded rules (eg: *chest pain + shortness of breath → always high priority + cardiology*).
  * Acts as a **safety net** against LLM drift.

* **LLM Role** (Prototype):

  * Conversational wrapper (chatbot feel).
  * Extracts structured intent → “symptom → condition → doctor”.

---

## ✅ Why This Works for Now

* **Safe scope** → only doctor recommendation (no risky prescriptions).
* **Hybrid AI** → LLM + rules + dataset → higher accuracy, judges trust.
* **Extensible** → can grow into medicines/prescriptions once validated.

---

⚡ So basically:
**User prompt → LLM extracts symptoms → Embedding search (symptoms ↔ conditions) → Decision matrix (adds guardrails) → Doctor recommendation (DB fetch + filters).**

---