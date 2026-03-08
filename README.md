AI Marketing Video Generator (n8n Workflow)

<img width="1596" height="828" alt="image" src="https://github.com/user-attachments/assets/506d644f-9664-4578-8de9-6d754f9a8808" />

An automated AI-powered marketing content and video generation system built using n8n, Tavily API, OpenRouter AI, Fal AI, Google Drive, and Google Sheets.

This workflow takes a website domain, performs market research, generates marketing content, creates an AI video advertisement, and automatically stores the results.

Project Overview

This automation performs the following steps:

Accepts a website domain

Performs product research using Tavily API

Identifies target customers (ICP)

Generates a value proposition

Creates marketing ad ideas

Generates a video storyboard

Produces an AI-generated marketing video

Uploads the video to Google Drive

Logs all marketing data to Google Sheets

This creates a fully automated AI marketing pipeline.

Workflow Architecture
Website Input
      ↓
Product Research (Tavily)
      ↓
ICP Research (Tavily)
      ↓
Value Proposition Generator (OpenRouter AI)
      ↓
Ad Copy Generator (OpenRouter AI)
      ↓
Video Storyboard Generator (OpenRouter AI)
      ↓
Video Generation (Fal AI LTX Model)
      ↓
Render Status Check
      ↓
Download Video
      ↓
Upload to Google Drive
      ↓
Log Data to Google Sheets
Technologies Used
Tool	Purpose
n8n	Workflow automation
Tavily API	Web research
OpenRouter AI	AI text generation
Fal AI (LTX Video)	AI video generation
Google Drive API	Video storage
Google Sheets API	Logging results
Example Input
crowdly.com
Example Output
Product Research

Crowdly is a customer engagement and advocacy platform that helps brands activate loyal customers to generate insights, content, and word-of-mouth marketing.

Ad Idea

"Turn your happiest customers into your most powerful marketing engine."

Generated Video

AI-generated marketing video showing brand advocacy and customer engagement.

Stored Results

Video saved to Google Drive


Marketing data logged in Google Sheets
