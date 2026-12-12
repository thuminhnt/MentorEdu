# MentorEdu

MentorEdu is a web application for finding mentors, requesting sessions, and managing mentoring activity.

[Live demo](https://mentoredu-demo.onrender.com/) · [Backend](https://github.com/thuminhnt/MentorEdu) · [Frontend](https://github.com/thuminhnt/my-app) · [Local configuration](CONFIGURATION.md)

## Video walkthrough

**Student · 0–14s** — Ask the AI Assistant how to find a React mentor. It explains how to search by skill, send a booking request and track the reply.

**Admin · 14–27s** — Open a sample mentor application and inspect the AI assessment. The reviewer can see why the AI recommends a manual check when it cannot verify the CV.

![Animated walkthrough of MentorEdu, its AI Assistant, and Admin AI review](https://cdn.jsdelivr.net/gh/thuminhnt/my-app@eadf8f8/docs/demo/mentoredu-walkthrough.gif)

## What to try

| Role | Features |
| --- | --- |
| Student | Browse mentor profiles, request a session, check order history, and use the wallet. |
| Mentor | Manage a mentor profile, review requests, and communicate with students. |
| Admin | Review mentor applications and inspect the AI score, reasoning, and flags. |
| AI Assistant | Ask questions about finding mentors, booking, and using MentorEdu. |

### AI CV review and chatbot

- **CV review** reads supported application attachments, summarizes strengths and concerns, and produces an assessment for Admin. Try **Mentor Applications → AI Analysis** with authorized Admin access.
- **AI Assistant** opens from the chat button. Try asking “How do I find a React mentor?”
- The hosted demo can fall back to **Groq** when Gemini is unavailable or reaches quota.

![MentorEdu AI Assistant answering a question about finding a React mentor](https://cdn.jsdelivr.net/gh/thuminhnt/my-app@077cd9c/docs/screenshots/ai-assistant.png)

### Demo access

The seeded Mentor demo uses `mentorTest@example.com-pwd: Mentor123!`. Contact the repository owner for the demo password or to arrange an Admin walkthrough.

## VNPay sandbox

From a signed-in student or mentor account, open **Wallet → Deposit → VNPay**. On the VNPay **Test** page, choose a domestic card and select **NCB**.

| Field | Sandbox value |
| --- | --- |
| Card number | `9704198526191432198` |
| Cardholder | `NGUYEN VAN A` |
| Issue date | `07/15` |
| OTP | `123456` |

The test card is for VNPay Sandbox only. See the [VNPay sandbox guide](https://sandbox.vnpaytest.vn/apis/docs/gioi-thieu/).

## This repository

ASP.NET Core 8 Web API, Entity Framework Core, and SignalR. The React interface lives in the [frontend repository](https://github.com/thuminhnt/my-app).
