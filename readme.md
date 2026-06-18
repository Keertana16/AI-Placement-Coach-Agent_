# AI Placement Coach Agent

An AI-powered placement preparation agent built using n8n, Google Gemini, Google Sheets, Google Forms, and Gmail.

## Features

- Generates daily placement questions
- Sends 1 Java question, 1 DSA question, and 1 Aptitude MCQ via email
- Collects student answers through Google Forms
- Stores responses in Google Sheets
- Evaluates answers using Google Gemini
- Identifies strengths and weak areas
- Generates personalized feedback
- Creates adaptive questions based on weak topics
- Sends detailed performance reports automatically

## Workflow

1. Scheduler triggers every day at 6 PM.
2. AI generates placement questions.
3. Questions are emailed to students.
4. Students submit answers through Google Forms.
5. Responses are stored in Google Sheets.
6. Google Gemini evaluates performance.
7. Weak areas are identified.
8. Next day's questions are adjusted based on weak topics.
9. Performance report is sent via email.

## Tech Stack

- n8n
- Google Gemini
- Google Sheets
- Google Forms
- Gmail

## Screenshots

(Add workflow screenshots here)

## Future Improvements

- Leaderboard
- Student Dashboard
- Progress Analytics
- Multi-student Support