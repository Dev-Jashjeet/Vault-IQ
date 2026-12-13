# Vault IQ


**Vault IQ** is a personal finance dashboard for managing income, expenses, balances, transactions, and spending patterns from a clean browser interface.

Built with HTML, CSS, TypeScript, and Chart.js, the project is designed as a lightweight, client-side finance application with AI-powered financial suggestions.

---

## Features

- User registration and sign-in
- Monthly income, balance, expense, and savings overview
- Income and expense transaction management
- Transaction categories and date tracking
- Recent transaction and full transaction views
- Profile photo upload
- Monthly expense visualization with Chart.js
- AI-generated financial suggestions using the Gemini API
- Persistent browser storage through `localStorage`
- Responsive, modern dashboard interface

## Dashboard Overview

The dashboard provides a summary of the user's financial position and recent activity:

- **Total Balance**
- **Monthly Income**
- **Monthly Expenses**
- **Monthly Salary**
- **Recent Transactions**
- **Monthly Spending Chart**
- **AI Suggestions**

Users can add or remove transactions, update their profile photo, switch between dashboard and transaction views, and sign out.

## Tech Stack

- **HTML5**
- **CSS3**
- **TypeScript**
- **JavaScript**
- **Chart.js**
- **Google Gemini API**
- **Browser Local Storage**
- **Browser Session Storage**

## Project Structure

```text
Vault-IQ/
├── assets/                 # Images and logo
├── js/                     # Compiled JavaScript files
├── ts/                     # TypeScript source files
│   ├── charts.ts
│   ├── dashboard.ts
│   ├── geminiApi.ts
│   ├── login.ts
│   ├── modules.ts
│   ├── signup.ts
│   └── transactions.ts
├── dashboard.css
├── dashboard.html
├── index.html
├── login.css
├── signup.css
├── signup.html
├── package.json
└── tsconfig.json
```

## Getting Started

### Prerequisites

- A modern web browser
- Node.js and npm
- A Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/Dev-Jashjeet/Personal-Finance-Manager.git
cd Personal-Finance-Manager
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Compile the TypeScript Files

```bash
npx tsc
```

Compiled JavaScript is generated in the `js/` directory.

### 4. Start a Local Server

From the project directory, run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html` in your browser.

## Gemini API Configuration

The AI suggestion integration is located in `ts/geminiApi.ts`.

Create a Gemini API key from Google AI Studio and replace the existing API key with your own:

```typescript
"X-goog-api-key": "YOUR_GEMINI_API_KEY"
```

> **Security notice:** Never commit API keys or sensitive credentials to a public repository. This is a browser-only project, so API calls expose the key to users. For a production application, move the Gemini integration to a server-side service and keep credentials in environment variables.

## Data Storage

Vault IQ currently stores application data in the browser:

- `localStorage` stores registered users, transactions, profile images, and AI suggestions.
- `sessionStorage` stores the active logged-in user's email.

Clearing browser storage will remove all saved application data.

## Notes

- Authentication is implemented for demonstration purposes and is not suitable for production security.
- Passwords and financial data are stored locally in the browser.
- No external database or backend is currently used.
- Profile images are converted to Base64 and saved in `localStorage`.

## Future Improvements

- Connect to a secure backend and database
- Add password hashing and server-side authentication
- Add data export and import
- Create recurring transaction support
- Add budgets and category-based spending limits
- Support multiple currencies
- Improve AI recommendations
- Add automated tests

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the TypeScript compiler.
5. Submit a pull request.

## License

MIT license is currently specified for this project.
