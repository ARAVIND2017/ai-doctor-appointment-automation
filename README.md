# AI-Powered Doctor Appointment Automation (n8n)

This project is an end-to-end automation system designed to manage doctor appointment bookings, payments, reminders, and user interactions through a conversational AI workflow.

---

## Overview

The system automates the complete flow:

User → WhatsApp → AI Agent → Decision → Action → Response

It reduces manual effort by enabling real-time booking, payment processing, and automated reminders.

---

## Features

- Appointment booking through WhatsApp  
- AI-based conversational assistant  
- Payment handling using Stripe (online and cash options)  
- Automated appointment reminders  
- Data management using Google Sheets  
- Rescheduling and cancellation functionality  
- Refund handling for cancelled appointments  

---

## Architecture

- AI Agent: Handles user interaction and decision-making  
- Payment Flow: Integrated with Stripe for processing payments  
- Data Layer: Google Sheets (Patients, Appointments, Config)  
- Triggers: WhatsApp messages, scheduled events, and Stripe updates  

---

## Tech Stack

- n8n (workflow automation)  
- OpenAI / LLM  
- WhatsApp Cloud API  
- Stripe API  
- Google Sheets API  

---

## Project File

- doctor-appointment-workflow.json — import this into n8n  

---

## Setup Guide

### 1. Import Workflow in n8n
- Open n8n  
- Go to Workflows → Import  
- Upload the JSON file  

---

### 2. Connect WhatsApp API
- Create an app in Meta Developer Dashboard  
- Add WhatsApp product  
- Obtain Phone Number ID and Access Token  
- Configure these in WhatsApp nodes in n8n  

---

### 3. Connect Google Sheets
- Create a project in Google Cloud Console  
- Enable Google Sheets API  
- Create OAuth credentials  
- Connect Google Sheets in n8n  
- Ensure the following sheets exist:
  - Patients  
  - Appointments  
  - Config  

---

### 4. Connect OpenAI (AI Agent)
- Generate an API key from OpenAI  
- Add it to the OpenAI node in n8n  

---

### 5. Connect Stripe
- Create a Stripe account  
- Get your Secret Key  
- Replace it in HTTP request nodes  
- Enable checkout and payment features  

---

### 6. Configure Stripe Webhook
- Go to Stripe Dashboard → Developers → Webhooks  
- Add endpoint from n8n Stripe Trigger  
- Select event: payment_intent.succeeded  

---

### 7. Run the Workflow
- Activate the workflow in n8n  
- Test by sending a message on WhatsApp  
- Verify booking, payment, reminder, and cancellation flows  

---

## Workflow Logic

1. User sends a message via WhatsApp  
2. AI agent processes the request  
3. Data is stored and retrieved from Google Sheets  
4. User selects date and time  
5. Payment method is chosen (cash or online)  
6. Stripe processes payment (if online)  
7. Confirmation is sent to the user  
8. Reminder is triggered automatically  

---

## Key Highlights

- The system performs actions, not just responses  
- Fully automated workflow with minimal manual involvement  
- Real-time decision-making using AI  
- Modular and scalable design  

---

## Important Notes

- Do not expose API keys in public repositories  
- Replace all credentials before running the workflow  
- Keep all tokens and keys secure  

---
## Resources

Google Sheets (Data Storage):  
https://docs.google.com/spreadsheets/d/11a9mArKlD1UDUIoDX4AFJjQAkUs2O0CZ0zCIhiiScSg/edit?usp=sharing  

Project Documentation:  
https://docs.google.com/document/d/1oSvIZ-T6AKsYqZ1H15hhRGCPohJDldhQ7RX3fYdvbl4/edit?tab=t.0  

