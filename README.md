# Phising
A phishing email analyser in Google Colab that combines rule-based checks with a plain-English Gemini AI explanation.
# Phishing Email Analyser

A Google Colab notebook that checks an email (`.eml` file) for signs of phishing and explains the result in simple English.

## How it works

1. You upload an `.eml` file.
2. Rule-based checks look for warning signs.
3. Google Gemini reads the rule findings and the email, then says whether it looks suspicious, why, and what to do.

If the Gemini model is busy (error 503), the notebook waits and retries, up to 5 attempts.

## Requirements

- A Google account to use Google Colab
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/)

## Setup and use

1. Open the notebook in Google Colab.
2. Open the **Secrets** panel (key icon), add a secret named `GEMINI_API_KEY`, and turn on notebook access.
3. Click **Runtime → Run all**.
4. When asked, choose your `.eml` file.

## Privacy

The email's sender, subject, rule findings and the first 4,000 characters of the body are sent to Google Gemini. Do not upload private or confidential emails.

## Limitations

This is a learning project. It can miss phishing emails or flag safe ones, so don't rely on it alone. Never click links or open attachments in a suspicious email.
## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file.
