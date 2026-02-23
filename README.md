# AI-Powered Lead Support Automation (Salesforce)

##  Project Overview

This project implements an **AI-driven lead management solution** using Salesforce Agentforce and Flow automation. The system automatically captures customer interest through a conversational AI agent, creates and validates leads, intelligently assigns them to sales representatives, and provides real-time visibility through dashboards.

The solution demonstrates how modern AI capabilities can be integrated with core Salesforce automation to improve lead response efficiency and data quality.

---

##  Business Problem

Organizations often face:

-  Manual lead entry delays  
-  Incomplete or poor-quality lead data  
-  Slow lead assignment to sales teams  
-  Limited real-time visibility into lead pipeline  

**Solution:** An AI-powered automation that handles lead capture, validation, routing, and monitoring end-to-end.

---

##  Key Features

-  **Agentforce Conversational AI** for automated lead capture  
-  **Autolaunched Flow** for real-time lead creation  
-  **Dynamic Lead Assignment**
  - Web → Digital Rep  
  - Referral → Senior Rep  
-  **Validation Rules** to enforce data quality  
-  **Reports & Dashboards** for performance monitoring  
-  **Clean App Navigation** for focused user experience  

---

##  Process Flow

1. User interacts with Agentforce AI  
2. Agent performs slot filling to collect lead details  
3. Autolaunched Flow creates Lead record  
4. Validation rules ensure required data quality  
5. Record-triggered Flow assigns lead to correct rep  
6. Reports and dashboard provide real-time insights  

---

##  Project Screenshots
- Agentforce conversation
  <img width="1350" height="535" alt="image" src="https://github.com/user-attachments/assets/19a8accc-eaeb-4167-acfa-48a4fe87c4fd" />
 ---
 
- Autolaunched Flow
  <img width="1350" height="470" alt="image" src="https://github.com/user-attachments/assets/1a07bfaa-95e0-4445-9a67-a177078d6797" />
---

- Record-triggered Flow
  <img width="1359" height="576" alt="image" src="https://github.com/user-attachments/assets/9df18e42-4cb7-44ae-b557-0b85e12d3876" />
---

- Lead assignment result
  <img width="1355" height="565" alt="image" src="https://github.com/user-attachments/assets/7ff8a17d-50c7-4141-901d-b22a0b524c53" />
---

- Dashboard view
  <img width="1359" height="541" alt="image" src="https://github.com/user-attachments/assets/e5c6ea5b-1d9f-46ce-b768-4ba8d8584ac3" />
---

## Technologies Used

- Salesforce Lightning Experience  
- Salesforce Agentforce  
- Salesforce Flow (Autolaunched & Record-Triggered)  
- Validation Rules  
- Reports & Dashboards  
- Developer Edition Org

---

## Validation Implemented

- Email required for Web leads  
- AI-generated leads tagged via Description field  
- Controlled lead routing based on Lead Source  

---

## Sample Dashboard Metrics

- Leads by Source  
- Leads by Status  
- Leads by Owner  
- Total AI-generated Leads  

---
