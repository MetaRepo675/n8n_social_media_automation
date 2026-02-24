# AI Social Media Content Automation with n8n

This project is a workflow in n8n that automatically receives content ideas from Google Sheets, generates social media posts using artificial intelligence (OpenAI), sends them via Telegram for human approval, and publishes them on LinkedIn, Twitter, and Telegram after approval.

 ## Features
- **Daily scheduling** (configurable) for automatic execution
- **Random idea selection** from a Google Sheets
- **Content generation** with GPT-4 (or GPT-3.5) based on title, description and target audience
- **Human approval** via Telegram bot (with /approve and /reject commands)
- **Auto-publish** to:
- LinkedIn (professional post)
- Twitter (shortened version)
- Telegram Channel / Group
- **Status recording** in Google Sheets (marking used ideas)
- **Email notification** to content team upon successful publication

## Prerequisites
- n8n installed (local or cloud) - [Guide](https://docs.n8n.io/hosting/installation/)
- Google account (for Google Sheets and Gmail) with API enabled
- OpenAI account with sufficient credentials
- LinkedIn Developer account and app with `w_member_social` access
-  Twitter Developer account and app with write access
- Telegram bot (from @BotFather) and its token
- A Telegram group or channel to post to

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/n8n-social-media-automation.git
cd n8n-social-media-automation
