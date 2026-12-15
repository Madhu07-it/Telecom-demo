# 📱 SmartTel – AI-Powered Telecom Customer Self-Care & Plan Management Portal

**SmartTel** is a full-stack telecom self-care platform that enables prepaid and postpaid customers to manage their mobile connections digitally without contacting customer support.

The platform provides usage monitoring, plan management, online recharge, bill payments, complaint tracking, family data management, and AI-powered assistance through a unified dashboard.

---

## 🚀 Project Overview

Traditional telecom services require customers to contact customer care for routine activities such as checking data balance, recharging, changing plans, and reporting network issues.

SmartTel solves this problem by providing a centralized self-service portal that improves customer experience and reduces customer-care workload.

### 🎯 Objectives

- Reduce routine customer-care calls through self-service.
- Provide near-real-time data, voice, and SMS usage tracking.
- Enable online recharge, bill payments, and plan changes.
- Provide complaint and service request tracking.
- Allow product managers to manage plans without changing application code.
- Introduce AI-powered usage predictions and personalized plan recommendations.

---

## ✨ Key Features

### 👤 1. Customer Portal
- Mobile number and simulated OTP login.
- Customer dashboard with balance and validity.
- Data, voice, and SMS usage monitoring.
- Usage history and interactive charts.
- Prepaid recharge and postpaid bill payments.
- Downloadable PDF bills.
- Plan comparison and subscription management.
- Data add-on purchases.
- Complaint registration and tracking.
- Notifications and usage alerts.

### 🤖 2. AI-Powered Features
- **AI Data Usage Predictor:** Predicts when the customer's data may run out.
- **Smart Plan Recommendation:** Suggests suitable plans based on usage and budget.
- **AI Customer Support Chatbot:** Answers common telecom-related questions.
- **Smart Usage Alerts:** Generates alerts when usage reaches 80% and 100%.

### 👨‍👩‍👧 3. Family Account Management
- Manage multiple mobile connections.
- Monitor family members' data usage.
- Set monthly data usage limits.
- Simulate data restriction when limits are reached.
- Notify account owners and family members.

### 🎧 4. Customer Care Agent Console
- Search customers using mobile numbers.
- View customer profiles and usage history.
- Manage complaints and service requests.
- Raise requests on behalf of customers.
- Apply goodwill credits with approval workflows.

### ⚙️ 5. Product Admin Console
- Create, update, and delete mobile plans.
- Configure pricing and validity.
- Manage prepaid and postpaid plans.
- Create data add-ons.
- Configure eligibility rules.
- Schedule future plan launches.
- View customer and transaction statistics.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| AI Integration | Python Flask / Rule-based AI |
| Charts | Chart.js |
| PDF Generation | PDFKit |
| Authentication | Simulated OTP |
| API Testing | Postman |

---

## 🏗️ System Architecture

```text
             SMARTTEL APPLICATION
                      |
          -------------------------
          |                       |
      FRONTEND                 BACKEND
     React + Vite           Node + Express
          |                       |
          |                REST APIs
          |                       |
          |          ------------------------
          |          |          |           |
          |       MongoDB    Mock APIs    AI Module
          |       Database   Services     |
          |                  |            |
          |             Billing       Prediction
          |             Payment       Recommendation
          |             Provisioning  Chatbot
          |             SMS Gateway
          |
       CUSTOMER / AGENT / ADMIN
```

---

## 📂 Project Structure

```text
SmartTel/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├──
