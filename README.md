# Google Sheets Feedback Sentiment Analyzer

## What This Does
Downloads a feedback Excel file from Google Drive, analyzes sentiment using GPT-4o-mini, counts positive and negative responses, and sends the results to a webhook.

## How It Works
1. Runs daily at 7 AM
2. Downloads Excel file from Google Drive
3. AI analyzes sentiment (Positive/Neutral/Negative)
4. Counts positives and negatives
5. Sends `{"positives": X, "negatives": Y}` to a webhook

## Required Credentials
- Google Drive OAuth2
- OpenAI API key

## Setup
1. Import `My workflow 4.json` into n8n
2. Connect your Google Drive and OpenAI credentials
3. Update the webhook URL in the HTTP Request node
4. Activate the workflow

## License
MIT
