# KeyHive-style Telegram Reseller Bot (starter)

This is a new starter project based on the visible menu in your screenshot. It is **not** the original bot's source code; a screenshot cannot reveal the private source files or backend.

## Included
- `/start` welcome message and menu
- Shop catalog
- Add Balance information screen (manual instructions only)
- History and Profile screens
- Referral link
- How To, Share, Support, Language screens
- SQLite database
- Admin command to add products

## Run
1. Install Python 3.10 or newer.
2. Copy `.env.example` to `.env`.
3. Create a Telegram bot with BotFather and paste its token into `.env`.
4. Set your Telegram numeric ID as `ADMIN_ID`.
5. Install dependencies: `pip install -r requirements.txt`
6. Start: `python bot.py`

## Add a product
As the configured admin, send:
`/addproduct Premium_Key 99`

## Important
- Never share your bot token, OTP, UPI PIN, or account password.
- This starter does not process payments, store real digital keys, or automatically credit balances.
- Add payment processing only through a legitimate provider's official API and test it securely before launch.
- Keep `.env` private. Do not upload it to a public repository.
