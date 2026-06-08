# n8n Automation Workflows Collection

This repository contains three AI-powered automation workflows built with n8n. These workflows automate invoice processing, LinkedIn content creation, and news aggregation using Gemini AI, Gmail, Google Sheets, Telegram, RSS feeds, and external APIs.

---

# 1. Invoice Reminder & Duplicate Detection Workflow

## Overview

This workflow automates invoice email processing by:

- Reading incoming emails
- Extracting invoice/payment information
- Checking for duplicate records
- Storing data in Google Sheets
- Generating AI-powered reminder emails
- Sending payment status notifications

## Workflow Architecture

Gmail Trigger → Extract Data → Duplicate Check → Google Sheets → Payment Status Check → Gemini AI → Gmail Notification

## Features

- Automatic email monitoring
- Duplicate invoice detection
- Google Sheets integration
- Pending/Paid status tracking
- AI-generated reminder emails
- Automated email notifications

## Services Used

- Gmail
- Google Sheets
- Google Gemini AI
- JavaScript Code Nodes

## Use Cases

- Accounts receivable automation
- Invoice tracking
- Payment reminder systems
- Duplicate record prevention

---

# 2. AI LinkedIn Post Generator

## Overview

This workflow automatically generates and publishes LinkedIn posts using Gemini AI.

## Workflow Architecture

Schedule Trigger → JavaScript Processing → Gemini AI → LinkedIn Post

## Features

- Scheduled content generation
- AI-written LinkedIn posts
- Automated publishing
- Consistent social media activity

## Services Used

- Schedule Trigger
- Google Gemini AI
- LinkedIn API
- JavaScript Code Node

## Use Cases

- Personal branding
- Company page management
- Thought leadership content
- Social media automation

---

# 3. AI News Collector & Telegram Broadcaster

## Overview

This workflow collects news from multiple sources, summarizes articles using AI, merges results, and delivers curated updates to Telegram.

## Workflow Architecture

Schedule Trigger → News APIs / RSS Feeds → Data Processing → AI Summarization → Merge Results → Telegram Notification

## Features

- Multi-source news collection
- RSS feed integration
- AI-powered summarization
- News aggregation
- Telegram delivery
- Automated daily updates

## Services Used

- News API
- RSS Feeds
- Google Gemini AI
- OpenAI
- Telegram Bot
- JavaScript Code Nodes

## Use Cases

- Daily news digest
- Industry monitoring
- Market intelligence
- Content curation

---

# Prerequisites

Before running these workflows, configure the following credentials:

- Gmail Account
- Google Sheets Account
- Google Gemini API Key
- OpenAI API Key (News Workflow)
- LinkedIn Account/API Access
- Telegram Bot Token
- News API Key
- 
---

# Tech Stack

- n8n
- Google Gemini AI
- OpenAI
- Gmail
- Google Sheets
- LinkedIn API
- Telegram Bot API
- News API
- RSS Feeds
- JavaScript

# Author

Built using n8n and Generative AI to automate business workflows, content creation, and information delivery.
