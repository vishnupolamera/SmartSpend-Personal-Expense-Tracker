

# SmartSpend – Personal Expense Tracker

SmartSpend is a web-based Personal Expense Tracker that helps users manage their income, expenses, and monthly budgets. It uses **HTML, CSS, JavaScript, and Supabase** for authentication and cloud database storage.

## Features

- User registration and login using Supabase Authentication
- Add, edit, and delete transactions
- Track income and expenses
- View total balance
- Set and manage monthly budgets
- Filter transactions
- View expense charts
- Export transaction data as CSV
- Secure, user-specific cloud data storage
- Responsive user interface

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Supabase Authentication
- Supabase PostgreSQL Database
- Chart.js

## Project Structure

```text
SmartSpend/
│
├── index.html
├── style.css
├── script.js
├── config.js
├── supabase_schema.sql
└── README.md
```

## Supabase Setup

### Step 1: Create a Supabase Project

1. Visit https://supabase.com/
2. Sign in or create an account.
3. Click **New Project**.
4. Enter your project name and database password.
5. Wait for the project to be created.

### Step 2: Create Database Tables

1. Open your Supabase project.
2. Go to **SQL Editor**.
3. Open the `supabase_schema.sql` file from this project.
4. Copy its complete SQL code.
5. Paste it into the SQL Editor.
6. Click **Run**.

This creates the required database tables and Row Level Security (RLS) policies.

### Step 3: Connect Supabase to the Project

1. Open your Supabase project.
2. Go to **Project Settings → API** (or API Keys).
3. Copy your Project URL.
4. Copy your anon/public key.
5. Open `config.js` in your project.
6. Replace the placeholder values:

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

Save the file.

**Security:** Never put your Supabase `service_role` key in frontend JavaScript. Use only the anon/public key with the supplied RLS policies.

## How to Run the Project

1. Extract the project ZIP file.
2. Open the project folder.
3. Configure Supabase using the steps above.
4. Open `index.html` in your browser.
5. Register a new account.
6. Log in and start managing your expenses.

For the best development experience, you can use the **Live Server** extension in Visual Studio Code.

## Database Tables

### transactions

Stores user transaction details, including:

- Transaction ID
- User ID
- Description
- Amount
- Category
- Transaction type
- Transaction date

### budgets

Stores monthly budget information for each user.

## Security

- Supabase Authentication manages user accounts.
- Row Level Security protects user data.
- Users can access only their own records through the configured policies.
- The frontend uses the Supabase anon/public key.

## Future Improvements

- Download monthly expense reports as PDF
- Add recurring transactions
- Add expense reminders
- Add more detailed financial analytics
- Improve mobile responsiveness

## Author

**SmartSpend – Personal Expense Tracker**

Academic Web Technology Project.

