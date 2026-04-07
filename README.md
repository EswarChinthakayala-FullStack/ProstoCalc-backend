# ProstoCalc Backend Server

A high-performance Node.js/Express backend for the **ProstoCalc** dental clinic management and AI-assisted treatment platform.

## 🚀 Overview

This repository contains the primary backend infrastructure for ProstoCalc, handling everything from user authentication and clinic management to integrated AI treatment analysis and automated PDF generation.

---

## 🛠 Tech Stack

- **Runtime**: Node.js (Express.js)
- **Database**: MySQL (using `mysql2`)
- **Authentication**: JWT (JSON Web Tokens) & BcryptJS
- **AI/ML**:
  - Transformers (via `@huggingface/transformers`)
  - Matrix operations (`ml-matrix`)
  - Random Forest modeling (`ml-random-forest`)
  - ONNX Runtime for edge AI inference
- **Integrations**:
  - **Nodemailer**: Automated OTP and communication emails.
  - **PDFKit**: dynamic generation of dental reports.
  - **QRCode**: Integrated QR generation for patient check-ins.
  - **Puter.js**: Cloud computing integration.

---

## ✨ Key Features

### 1. **User & Authentication**
- Secure account creation and login for both patients and clinicians.
- OTP-based password recovery and verification.
- Role-based access control (RBAC).

### 2. **Clinical Management**
- **Dental Consultation**: Detailed tracking of treatments and consultations.
- **Health Tracking**: Integrated monitoring for exercises, habits, and risks.
- **Analytics**: Data-driven insights into clinic performance and patient health trends.

### 3. **AI-Assisted Diagnostics**
- **Chat & AI Proxy**: Direct integration with local and remote AI models.
- **RAG Engine**: Information retrieval and generation for clinical support.
- **Automated Analysis**: Using machine learning to predict risks and recommend treatments.

### 4. **Reporting & Utilities**
- **PDF Reports**: Automated generation of professional dental reports.
- **QR Operations**: Seamless integration for easy patient tracking.
- **Email Notifications**: Real-time communication via SMTP.

---

## 📦 Installation & Setup

### Prerequisites
- [Node.js](https://nodejs.org/) (v16+)
- [MySQL/MariaDB](https://www.mysql.com/)

### Steps
1. **Clone the repository**:
   ```bash
   git clone https://github.com/EswarChinthakayala-FullStack/ProstoCalc-backend.git
   cd ProstoCalc-backend
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Environment Setup**:
   Create a `.env` file in the root directory (refer to `.env.example` if available) with the following variables:
   ```env
   DB_HOST=127.0.0.1
   DB_USER=root
   DB_PASSWORD=
   DB_DATABASE=prostocalc_db
   JWT_SECRET=your_jwt_secret
   EMAIL_USER=your_email
   EMAIL_PASS=your_email_app_password
   ```

4. **Initialize Database**:
   Import `prostocalc_db.sql` into your MySQL instance.

5. **Run the Server**:
   ```bash
   npm start
   ```

---

## 🧪 Migration & Maintenance

The server includes several maintenance scripts:
- `npm run migrate`: Migrate AI session data.
- `npm run fix-tables`: Resolve potential database schema inconsistencies.

---

## 🔒 Security

- Sensitive keys are managed via environment variables.
- Passwords are hashed using Blowfish-based hashing (Bcrypt).
- Requests are protected by JWT-based middleware.

---

## 🌐 API Structure

The server exposes routes under:
- `/api/auth`: Login, Register, OTP.
- `/api/clinic`: Clinic-specific operations.
- `/api/treatment`: Patient treatment history.
- `/api/ai`: AI diagnostic endpoints.
- `/api/reports`: Report generation and downloads.

---

Developed with ❤️ for ProstoCalc.
