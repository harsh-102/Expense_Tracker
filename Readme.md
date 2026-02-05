## Personal 

System Architecture

React UI → Axios → Express API → MongoDB


frontend/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── ExpenseForm.jsx
│   │   ├── TransactionList.jsx
│   │   └── Charts.jsx
│   │
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   └── Dashboard.jsx
│   │
│   ├── context/
│   │   └── AuthContext.js
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── App.js
│   └── index.js
│
└── package.json


backend/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   └── transactionController.js
│
├── models/
│   ├── User.js
│   └── Transaction.js
│
├── routes/
│   ├── authRoutes.js
│   └── transactionRoutes.js
│
├── middleware/
│   └── authMiddleware.js
│
├── .env
├── server.js
└── package.json


Transaction Schema

{
  userId,
  type: "income" | "expense",
  amount,
  category,
  description,
  date
}


## Business 

business-expense-tracker/
│
├── client/ (React)
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/ (API calls)
│   │   ├── context/
│   │   └── App.js
│
├── server/ (Node + Express)
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
└── README.md

Role-Based Access Control (RBAC)

Super Admin (optional, SaaS-style)
- Manage all businesses
- Access all data
- Deactivate companies
- Platform analytics

Admin (Business Owner / Finance Head)
Manager
Employee
