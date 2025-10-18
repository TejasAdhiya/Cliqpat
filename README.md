# 🩺 Cliqpat - AI-Powered Virtual Clinic Assistant

> Transforming Indian healthcare through real-time AI conversational calls and I-EHR integration 💚

## 🎯 Problem Statement

Doctors waste valuable time in preliminary interviews of patients and lack quick access to patient medical history. With 50+ daily patients, doctors lose 5-6 minutes per patient on repetitive questioning, totaling 250+ precious minutes that could be spent on actual treatment.

## 💡 Our Solution - VIRAT AI Assistant

We built an AI-powered Virtual Clinic Assistant that transforms Indian healthcare through real-time AI conversational calls and I-EHR (Indian Electronic Health Records) integration.

**VIRAT** conducts automated preliminary patient interviews via smart live calls, collecting symptoms and medical history. It instantly generates structured summaries for doctors, eliminating 5-6 minutes of questioning time per patient.

## 🚀 Key Features

- ✨ **AI-Powered Preliminary Assessment** - Comprehensive 2-3 minute interviews using trained medical datasets
- 📋 **Patient-Controlled EHR Integration** - Lifetime medical history database with selective document sharing
- 🏥 **Smart Scheduling System** - Dual-portal with clinic discovery and doctor verification
- 🔒 **ABDM-Compliant Security** - Healthcare data protection aligned with Ayushman Bharat Digital Mission
- ⚡ **Time Efficiency** - Reduces preliminary assessment from 5-6 minutes to 20-25 seconds

## 📁 Project Structure

```
Cliqpat/
├── 🏥 patient_portal/          # Patient registration & clinic finder
│   ├── auth.js                 # Login/Signup system
│   ├── clinic_finder.js        # Find & select clinics
│   └── ehr_upload.js           # Medical history upload
│
├── 👨‍⚕️ doctor_portal/          # Doctor dashboard & management
│   ├── clinic_register.js      # Clinic registration & verification
│   ├── patient_view.js         # View registered patients
│   └── consultation.js         # Patient consultation interface
│
├── 🤖 ai_virat/                # AI calling agent
│   ├── preliminary_call.js     # Automated patient interviews
│   ├── report_generator.js     # AI summary generation
│   └── ehr_processor.js        # Patient history analysis
│
├── 💳 payment_booking/         # Appointment & payment system
│   ├── booking.js              # Pay & book appointments
│   └── confirmation.js         # Appointment management
│
└── 🗄️ database/                # Data management
    ├── patient_ehr.js          # EHR storage & retrieval
    └── appointments.js         # Appointment tracking
```

## 🛠️ Technology Stack

### Core Stack
- **Backend:** Node.js + Express
- **Frontend:** HTML5 + CSS3 + Vanilla JS
- **Database:** MongoDB Atlas + Microsoft Azure

### AI & Development Tools
- **AI Calling:** ElevenLabs Conversational AI
- **AI Processing:** OpenAI API for medical data analysis
- **Development:** Warp Terminal + Augment

### Healthcare Integration
- **I-EHR System:** Indian Electronic Health Records management
- **Security:** End-to-end encryption for patient data protection
- **Compliance:** ABDM-aligned healthcare data standards

## 🚀 Quick Installation

**Clone & Install:**
```bash
git clone https://github.com/TejasAdhiya/Cliqpat
cd cliqpat
npm install
```

**Setup Environment:**
Configure your `.env` file with API keys (OpenAI, ElevenLabs, MongoDB)

**Launch Platform:**
```bash
npm start
```
Access patient portal at `localhost:3000`, doctor portal at `localhost:3000/doctor`

## 💰 Revenue Model

We've built a **PRODUCT**, not just a project 🚀

### Unit Economics (100 Doctors)
- **Revenue:** ₹9,00,000/month (₹300/doctor/day × 30 patients × 2% commission)
- **EBITDA:** ₹2,07,000/month (~23% margin)
- **Scale Potential:** 500 doctors = ₹45 Lakhs/month with 30-35% margins

### Cost Breakdown
- Server & Infrastructure: 17%
- AI Calling APIs: 10%
- Development Team: 20%
- Marketing: 15%
- Legal/Compliance: 10%
- Maintenance: 5%

## 🌟 Revolutionary Impact

**First in India:** AI completely replaces preliminary questioning while patients control lifetime health records.

### Real-World Use Cases
- **Busy Clinics:** Save 5+ hours daily, improve patient satisfaction
- **Specialist Care:** Instant access to years of patient medical history
- **Healthcare Chains:** 70% reduction in staff workload across multiple locations

**Our Vision:** Transform healthcare efficiency nationwide while maintaining the human touch in patient care.

## 🔒 Security & Compliance

- **Healthcare Data Privacy:** End-to-end patient information encryption
- **ABDM Compliance:** Aligned with Ayushman Bharat Digital Mission standards
- **Data Protection:** Secure cloud infrastructure with selective sharing controls

---

Made with ❤️ by **Team Carpediem** - Jeel Nandha, Tejas Adhiya, Shardul Narvekar

**Join the Cliqpat revolution and experience the future of healthcare efficiency! 🩺✨**
