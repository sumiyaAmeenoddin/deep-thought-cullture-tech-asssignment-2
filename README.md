# deep-thought-cullture-tech-asssignment-2
Patient Care & Communication Control System
 Context

This system simulates the role of a Clinic Operations Analyst whose job is to:

Reduce doctor’s non-clinical workload

Structure patient follow-ups and communication

Eliminate WhatsApp chaos

Current Doctor Pain

Replies to patients individually on WhatsApp

Remembers follow-ups mentally

Sends ad-hoc messages

Loses time in context switching

Goal: Absorb this chaos into a system and return minimal, structured interaction to the doctor.

Objectives

Ensure patients receive correct messages at the right time

Limit doctor involvement to ≤10 minutes per review session

Automate routine communication

Escalate only exceptions to the doctor

Allowed Tools

Hospital Management Software (HMS)

Google Sheets

Google Forms

(Optional) Google Apps Script
No new software
No ERP changes

SYSTEM DESIGN & EXECUTION
STEP 1 — Message Type Classification (One-Time Setup | 20 mins)

Create a Message Type Master List

Message Type	Example	Doctor Input Needed
Follow-up Reminder	“Please visit on Aug 5”	No
Post-Procedure Care	“Mild swelling is normal”	No
Side-Effect Advisory	“Nausea may occur”	No
Custom Instruction	“Avoid sun exposure for 7 days”	Yes
Patient Question Response	“Regarding itching…”	Yes

 This table controls when the doctor is involved.

STEP 2 — Care Control Sheet (Daily Working Sheet)

Create one Google Sheet: Care_Control

Patient	Phone	Visit Type	Message Type	Message Text	Doctor Approval	Status
Ramesh K	9XXXX	OPD	Follow-up	Auto-filled	Not Required	Pending
Sita P	9XXXX	Procedure	Post-Procedure	Auto-filled	Not Required	Pending
Arjun M	9XXXX	OPD	Custom	Blank	Required	Waiting
Rules

Message Text auto-fills for standard message types

Custom messages require doctor approval

Status drives execution, not memory

STEP 3 — Doctor Review Window (Every 3–4 Hours)

Execution

Filter:

Doctor Approval = Required

Status = Waiting

Sit with doctor for 10 minutes

Doctor dictates or approves

Analyst types once

 Doctor never:

Opens WhatsApp

Types messages

Replies individually

STEP 4 — Patient Question Handling (Google Form Flow)
Setup

Create a Google Form for patient questions.

Form Fields

Name

Phone

Question

Urgency (Routine / Urgent)

Responses auto-fill another sheet: Patient_Questions

Patient	Phone	Question	Answer	Status
Lakshmi	9XXXX	Is itching normal?	—	Pending
Execution

Batch questions every 3 hours

One review session with doctor

Record answers once

Send replies in batch

STEP 5 — Message Dispatch Logic

Messages are sent only if:

Message Text is filled

Status = Pending

Doctor Approval = Not Required OR Approved

Status Flow
Pending → Sent → Closed


This prevents partial or accidental communication.

STEP 6 — Daily Closing Check (5 mins/day)

Before clinic closes:

Filter Status = Pending

Ensure no urgent or critical message is missed

Reschedule follow-ups if required

OPTIONAL STEP 7 — Automation (Differentiator)
Logic (Not Syntax)

Using Google Apps Script:

Read rows where:

Status = Pending

Message Text is not empty

Send WhatsApp message via API

Update:

Status → Sent

Timestamp logged

Human judgment remains before automation.
 WHY THIS SYSTEM WORKS

Doctor time protected by design

Clinic staff can run it daily

Routine communication is automated

Exceptions are cleanly escalated

WhatsApp chaos is eliminated

Doctor interacts with a list, not interruptions.


patient-care-communication-system/
│
├── README.md
├── sheets/
│   ├── care_control_sample.xlsx
│   └── patient_questions_sample.xlsx
│
└── forms/
    └── patient_question_form_structure.md

Evaluation Alignment

 Protects doctor time
 Runnable daily by staff
 Human judgment only where needed
✔ Absorbs errors and exceptions

 Does not rely on “be careful every time”
