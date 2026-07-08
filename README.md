🏠 AI Real Estate Marketing Kit – Full System

An AI-powered n8n automation that transforms a single property listing into a complete real estate marketing campaign using Google's Gemini AI.



   




📌 Overview

The AI Real Estate Marketing Kit is an end-to-end workflow built in n8n that automates the marketing process for real estate agents and agencies.

Instead of manually writing property descriptions, creating social media content, designing visuals, sending emails, and updating spreadsheets, an agent simply fills out one property listing form.

The workflow automatically generates a complete AI-powered marketing kit and delivers it to both the real estate agent and the property owner.




🚀 Features

AI-generated marketing content

Professional property descriptions

SEO-optimized listing copy

Instagram captions

Facebook posts

WhatsApp marketing messages

Broker pitch emails

Buyer follow-up email sequence

AI-generated Instagram visuals

AI-generated LinkedIn visuals

HTML marketing kit emails

Owner marketing report

Google Sheets logging

Automated Gmail delivery

Parallel workflow execution using n8n branching





🛠 Tech Stack

n8n

Google Gemini 2.5 Flash

Gemini Image Generation

Google Sheets API

Gmail API

JavaScript (n8n Code Nodes)





⚙ Workflow Architecture


Property Listing Form

        │
        ▼
Parse Property Details

        │
        ├───────────────┐
        │ │
        ▼ ▼
        
Marketing Kit Image Generation
(Gemini AI) (Gemini AI)

        │ │
        ▼ ▼
Google Sheets Instagram Visual

        │ │
        ▼ ▼
HTML Email LinkedIn Visual

        │ │
        ▼ ▼
Send to Agent Package Images

        │ │
        ▼ ▼
Owner Report Send Visuals





📥 Input

The workflow accepts a property listing through an n8n Form Trigger.

Required Information

Property title

Property type

Price

Address

Area

Configuration

Amenities

Builder

Possession status

Furnishing

Target buyers

Owner information

Agent information

Agency information

Reference image (optional)





📤 Outputs

Marketing Kit

Portal Description (99acres)

Short Portal Description

SEO Description

Facebook Post

Instagram Caption

Instagram Story

WhatsApp Broadcast

WhatsApp Quick Share

Broker Pitch

Open House Invitation

Buyer Follow-up Emails

Neighbourhood Guide

SEO Keywords

Buyer Personas

Price Justification





AI Visuals

Automatically creates:

Instagram Marketing Image

LinkedIn Marketing Banner


Generated using Google Gemini Image Generation.




Email Automation

Agent Receives

Complete HTML marketing kit

Instagram visual

LinkedIn visual

AI captions

Ready-to-publish content


Property Owner Receives

Professional marketing report

Campaign summary

Listing status

Expected timeline

Marketing channels activated





📊 Google Sheets Integration

Every submission is automatically stored in Google Sheets.

Stored information includes:

Property details

Marketing copy

SEO content

Buyer personas

Status

Generated timestamp





🤖 AI Capabilities

This workflow uses Google Gemini 2.5 Flash for:

Property marketing copy

SEO optimization

Buyer personas

Email generation

Social media content

Marketing strategy

Image prompt engineering

AI image generation





📈 Benefits

Saves hours of manual work

Produces professional marketing assets instantly

Generates AI-powered visuals

Improves marketing consistency

Centralizes listing management

Automates communication with agents and owners





📂 Repository Structure

AI-Real-Estate-Marketing-Kit/
│
├── README.md
├── workflow.json
├── screenshots/
│ ├── workflow.png
│ ├── form.png
│ └── output.png
└── LICENSE




🔮 Future Improvements

CRM integration

WhatsApp Business API

Facebook Graph API

Instagram auto-posting

LinkedIn auto-posting

PDF marketing brochure generation

AI voice-over property videos

Analytics dashboard

Lead scoring

Multi-language support





🤝 Contributing

Contributions, feature requests, and improvements are welcome.

Feel free to fork this repository and submit a pull request.




📜 License

This project is licensed under the MIT License.




👨‍💻 Author

Dhruv Patil

AI Engineer | Data Scientist | GenAI Developer

GitHub: https://github.com/DhruvLC






⭐ If you found this project useful, consider giving it a star on GitHub!

Workflow file: The project is based on the uploaded n8n workflow JSON. 
