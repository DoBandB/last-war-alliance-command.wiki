Welcome to the last-war-alliance-command wiki!


Home


War Command is a comprehensive tactical companion web application designed for leaders (R4/R5) and active players of Last War: Survival Game. It provides real-time timer management, statistical analysis, and event tracking to optimize alliance performance and server-wide coordination.

Current Version: V88.2 (Hybrid Stable)

🚀 Key Features
1. 🗺️ Interactive Tactical Map
Visual Grid System: A fully interactive map representing the server's layout (Grid A1-T20).

Entity Tracking: Displays strongholds, cities, and capitols with their specific levels and buffs.

Live Operations: Active timers (attacks, defenses) are visualized directly on the map with pulsing indicators.

Detail View: Click on any tile to see coordinates, level, owner, and active statuses.

2. 📋 Operations Management (Timer System)
Real-time Coordination: Track start and end times for crucial server events.

Action Types:

⚔️ Conquer: Offensive operations.

🛡️ Protect: Shield timers and defensive pacts.

🏳️ Abandon: Strategic territory drops.

🔥 Defend: Active combat alerts.

Countdown Logic: Color-coded countdowns (Green > 4h, Red < 4h) for immediate visual prioritization.

3. 📊 Statistics & Leaderboards
Power Tracking: Visual bar charts comparing the top alliances across servers (Top 5 / Top 10 Power).

Data Entry: Manual entry system for R4/R5 users to update server statistics.

History: Track power trends over time to identify growing threats or potential allies.

4. ⚔️ Event Tracking (Duel & Marshall)
VS Duel (Alliance Duel):

Track individual scores for weekly alliance duels.

Trend Analysis: Compare performance against the previous week (⬆️/⬇️ indicators).

"Piggy Bank" Mode: Mark weeks as "Save Weeks" (🐷) to adjust strategy.

Marshall Guard:

Leaderboard for Marshall Guard damage and participation.

Participation Rate: Track how often members participate and their average contribution share.

5. 🤖 AI-Powered Data Import
Screenshot Scanning: Upload screenshots of in-game leaderboards.

Gemini AI Integration: The system uses Google Gemini AI to automatically extract player names and scores from images, converting them into CSV format for easy import.

Smart Matching: Fuzzy logic matches scanned names with the database to prevent duplicates.

6. 🛠️ Administration & Webhooks
Role-Based Access: System supports Guest, User, R1-R5 roles with varying permissions.

Discord Integration: Send notifications to Discord channels via Webhooks for:

New Timers created.

"Bagger" (Excavator) Alarms.

Alliance/R4 Broadcasts.

Database Management: Built-in tools for Backup and Restore.

Installation & Setup
Prerequisites
Web Server: Apache or Nginx.

PHP: Version 7.4 or higher.

Database: MySQL or MariaDB.

AI API: A valid Google Gemini API Key (for the OCR feature).

Deployment Steps
Clone the Repository:

git clone https://github.com/YourUsername/WarCommand.git

Database Setup:

Create a new database.

Import the schema.sql (if provided) or allow the application to initialize the tables on first run.

Configuration:

Configure api.php (or config.php) with your database credentials.

Ensure the web server has write permissions for backup directories.

Client-Side:

No build process required. The application runs on vanilla HTML/JS/CSS.

Open index2.html in your browser.

User Guide
For Guests
View Only: Guests can view the map, active timers, and general statistics.

Login: Click the "Lock" 🔒 icon in the bottom right to log in.

For Alliance Members
Stats: View detailed breakdowns of VS and Marshall Guard performance.

Map: See active alliance operations.

For Leadership (R4/R5)
Create Timer:

Go to the Map view.

Click a tile or use the Admin panel.

Select Server, Target, Action, and Duration.

Click Start.

Import Data:

Go to Import.

Select Event (Duel/Marshall) and Week (KW).

Upload screenshots to the AI Batch Scan area.

Verify the extracted CSV data and click Import.

Manage Users:

Go to Admin.

Add new users or promote existing ones to R4/R5.

Troubleshooting
Timezone Issues (KW Display)
Symptom: The displayed Calendar Week (KW) does not match the selected date.

Cause: Browser timezone shifts converting Monday 00:00 to Sunday 23:00.

Fix: Ensure you are using index2.html (V88.2+), which contains the UTC-Strict date fix.

AI Scan Errors
Symptom: "API Error" or no text returned.

Fix:

Check if your API Key is valid in the Import settings.

Ensure the uploaded image is clear and contains legible text.

Wait a few seconds between batch uploads to avoid rate limits.

Contributing
This project is currently in a Hybrid Stable state.

CSS/Layout: Based on V88 (Dark/Neon Theme).

Core Logic: Based on V53 (Stable Date/Import Logic).

Feel free to submit Pull Requests or open Issues for bug reports.

License: [MIT / Proprietary - choose one]