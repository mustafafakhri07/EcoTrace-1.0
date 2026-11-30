🌱 EcoTrace — Smart Waste Management & Digital Traceability

Making waste management smarter, more transparent, and sustainable.

EcoTrace is an AI-assisted waste management platform designed to improve waste tracking, collection transparency, and recycling awareness. It aims to connect waste generators, collection systems, and recycling stakeholders through digital traceability and intelligent insights.

Developed by Team Unpaid Interns for WIE Hack Earth 2.0.

---

🚀 Key Features

- Smart Dashboard: View waste management information and collection insights.
- AI Assistance: Gemini-powered assistance for waste-related queries, where configured.
- Digital Traceability: QR-based identification and tracking concept for waste records.
- Waste Monitoring: Track collection information and waste-related data.
- Audit Logs: Improve transparency through recorded activities.
- Sustainability Focus: Encourage responsible waste segregation and recycling.

«Project status: EcoTrace is a hackathon prototype. Feature availability and integrations may depend on the current implementation and configuration.»

---

🛠️ Technology Stack

Component| Technology
Frontend| React, TypeScript
Build Tool| Vite
Backend| Node.js, Express
Database| SQLite
AI Model| Google Gemini
Version Control| Git & GitHub

---

📦 Download & Extract the Project

The project may be provided as a ZIP archive.

Windows

1. Download the EcoTrace ZIP file.
2. Open your Downloads folder.
3. Right-click the ZIP file.
4. Select Extract All.
5. Choose a destination folder.
6. Click Extract.
7. Open the extracted project folder in VS Code.

Alternatively, use PowerShell:

Expand-Archive -LiteralPath ".\EcoTrace.zip" -DestinationPath ".\EcoTrace"

Replace the ZIP path if your file is stored elsewhere.

macOS / Linux

Extract the archive using your file manager, or run:

unzip EcoTrace.zip -d EcoTrace

Important: Check the Folder Structure

After extraction, make sure you open the actual project root, not an unnecessary outer folder.

The correct folder should contain files such as:

EcoTrace/
├── package.json
├── README.md
├── src/
├── public/
├── server/
└── ...

The exact structure may differ depending on the supplied project version. Look for the main "package.json" and project configuration files.

If extraction creates something like:

EcoTrace/
└── EcoTrace-main/
    ├── package.json
    ├── src/
    └── ...

Open "EcoTrace-main" as the project root in VS Code.

Do not delete the original ZIP until you have confirmed that extraction is complete and the project runs successfully.

---

⚙️ Installation & Setup

Prerequisites

Install the following:

- "Node.js" (https://nodejs.org/) — preferably Node.js 20 or the version required by the project.
- "Visual Studio Code" (https://code.visualstudio.com/)
- npm (included with Node.js)

Check your installation:

node -v
npm -v

1. Open the Project

Open the extracted project folder in VS Code.

Open the integrated terminal:

Terminal → New Terminal

2. Install Dependencies

If the root folder contains "package.json", run:

npm install

If the frontend and backend have separate "package.json" files, install dependencies in each relevant directory.

3. Configure Environment Variables

If the project uses Google Gemini, create or configure the environment file expected by the backend.

Example:

GEMINI_API_KEY=your_gemini_api_key

Get an API key from:

"Google AI Studio" (https://aistudio.google.com/)

Use the exact environment variable name expected by the source code. Keep API keys private.

Never upload your real ".env" file or API keys to GitHub.

4. Run the Application

Check the "scripts" section of "package.json" to identify the available commands.

For a typical Vite frontend:

npm run dev

For an Express backend, use the backend's documented start or development script.

If frontend and backend are separate, run them in separate terminals.

Vite commonly displays a local address such as:

http://localhost:5173

Open the address shown in your terminal.

---

🧪 Testing & Verification

Before considering the project ready:

- Confirm dependencies install successfully.
- Start the frontend and backend.
- Check that the dashboard loads.
- Test the available waste tracking and QR-related workflows.
- Verify Gemini functionality if the API key is configured.
- Check database connectivity and data persistence.
- Run the test command if one is defined in "package.json".

npm test

The command may vary depending on the project configuration.

---

🔐 Security Notes

- Never commit API keys, passwords, or private environment files.
- Keep ".env" in ".gitignore".
- Do not expose backend API credentials in frontend code.
- Validate user inputs and backend requests.
- Use environment variables for sensitive configuration.

---

🔮 Future Scope

- Real-time waste collection monitoring.
- Improved AI-based waste classification.
- Expanded QR-based tracking.
- Analytics and sustainability reports.
- Integration with recycling centres and municipal systems.
- Mobile application support.

---

👥 Team Unpaid Interns

Member| Role
Mustafa Abdabhaiwala| Team Leader
Mohit Singh Jadon| Team Member
Kashish Pathak| Team Member
Mradul Sharma| Team Member

---

🏆 Hackathon

WIE Hack Earth 2.0 — Galgotias University

EcoTrace was developed as a sustainability-focused hackathon prototype.

---

📄 License

A license has not yet been specified. Please contact the project contributors before reusing or redistributing the project.

---

EcoTrace — Track Waste. Build Transparency. Create a Greener Future. 🌍
