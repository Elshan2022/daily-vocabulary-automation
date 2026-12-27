# Daily Vocabulary Automation

![Workflow Overview](Screenshot%202026-12-27%20at%2016.23.04.png)

An automated daily vocabulary email system built with **n8n**, **Google Cloud Firestore**, **JavaScript**, and **Gmail**.

## Overview

This workflow automatically retrieves English vocabulary from Firestore, randomly selects 10 words, formats them into an HTML email, and delivers the email to the user's inbox every day at 9:00 AM (Baku time).

## Workflow Architecture

1. **Schedule Trigger** – Starts the workflow every day at 9:00 AM.
2. **Google Cloud Firestore** – Retrieves vocabulary documents.
3. **JavaScript Code Node** – Randomly selects 10 words.
4. **JavaScript HTML Formatter** – Generates a formatted email.
5. **Gmail** – Sends the daily vocabulary email.

## Technologies

- n8n – Workflow automation
- Google Cloud Firestore – NoSQL database
- JavaScript – Data processing
- Gmail – Email delivery
- HTML/CSS – Email formatting

## Vocabulary Data Structure

Each vocabulary document contains:

- `word` – English vocabulary item
- `description` – Azerbaijani meaning
- `examples` – Example sentences
- `category` – Vocabulary category
- `media` – Related media

## Features

- Daily automated execution
- Random selection of 10 vocabulary items
- HTML-formatted email
- Azerbaijani translations
- Example sentences
- Firestore read-only workflow operation

## Security

Credentials and private keys are not included in this repository. Replace the placeholder values in the exported workflow before configuring your own credentials.

## Future Improvements

- Prevent previously sent words from being selected again
- Track delivery history
- Add AI-powered vocabulary explanations
- Support multiple users and personalized vocabulary delivery

## Author

Elshan Huseynov
