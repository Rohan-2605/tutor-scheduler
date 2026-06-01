# Tutor Scheduler

A web application to help a private tutor manage and auto-schedule classes for up to 30 students across primary and secondary school levels.

Built by **Rohan Krishna Prakash** (Sec 4, 2026) using [Kiro](https://kiro.dev), an AI-assisted IDE.

---

## The Problem

My private tutor teaches Maths and Science to around 30 students across primary and secondary school. Scheduling all these sessions manually — while avoiding conflicts, accounting for travel time between locations, and respecting time constraints — was tedious and error-prone.

I built this app to automate the scheduling process and give my tutor a simple interface to manage his students and timetable.

---

## Features

- **Student management** — add and edit student profiles including name, school level, subject, and pincode (location)
- **Auto-scheduling** — generates a 3-month class schedule automatically based on configurable rules
- **Smart scheduling rules:**
  - No classes on Sundays
  - Weekday sessions: 4:00 PM – 9:30 PM only
  - Saturday sessions: 9:00 AM – 9:30 PM
  - Each session is 2 hours long
  - 30-minute travel buffer between consecutive sessions
- **Schedule viewer** — browse upcoming classes by week or month
- **Edit function** — update student data including pincode field at any time

---

## How I Built It

I used **Kiro**, an AI-assisted IDE, to develop this application through structured prompt engineering. Rather than writing every line of code manually, I designed the logic, defined the rules, and expressed them as precise prompts — then refined the output iteratively.

### Prompts used

**Prompt 1 — Core app:**
> "I have a tuition teacher who has around 30 students. He conducts classes for students in primary and secondary school for subjects Maths and Science. Each subject session lasts for 2 hours. Create a simple web application for helping my tuition teacher to schedule the classes. He doesn't take classes on Sundays."

**Prompt 2 — Auto-scheduling logic:**
> "Students data is entered for this app, can you start scheduling for next 3 months and update the schedule. Ensure between the session there is about 30 mins of travel time. Ensure during weekdays the classes can only start from 04 PM."

**Prompt 3 — Refine time rules:**
> "Adjust the auto generate rules: Weekdays 4pm–9:30pm and Saturday 9 AM to 9:30 PM."

**Prompt 4 — Data editing:**
> "Can you give me an edit function to add data into the pincode field?"

This process taught me how to think about system design, break problems into clear requirements, and communicate logic precisely — skills that are directly applicable to software engineering and AI application development.

---

## Planned Enhancement

Integrate **live SBS Transit bus data** so the app can alert my tutor about the next available bus to his next student's location, based on the pincode entered for each student.

This will involve:
- Calling the SBS Transit / LTA DataMall API for real-time bus arrival data
- Matching bus stop data to student pincodes
- Displaying an alert after each session ends

---

## Tech Stack

- HTML / CSS / JavaScript (frontend)
- Built with Kiro AI-assisted IDE

---

## About the Developer

I'm a Sec 4 student in Singapore with a strong interest in AI and software development. This project was my first end-to-end web application. I'm currently studying Python through *Automate the Boring Stuff with Python* and *Data Science & AI Masters 2026* on Udemy, and I participated in the **International Junior Artificial Intelligence Olympiad (IJAIO)** Singapore Schools Pilot Run in March 2026.

I'm applying to TP's Diploma in Applied Artificial Intelligence (T69) to build on this foundation.

---

## Contact

Rohan Krishna Prakash
Singapore
@65-88746542 
