# FinPlan – Source Code Snippets

**Project:** FinPlan – Personal Finance Management System  
**Type:** Software Engineering PBL  
**Team:** Akhil, Mahesh, Siva Krishna, Thanoj

> **Important note:** These are illustrative educational code snippets prepared to demonstrate the main logic described in the project report. They are not verified copies of the deployed application's original source code. Confirm implementation details with the project team before presenting them as production code.

---

## 1. Dashboard Calculations

**File:** `dashboardCalculations.js`

This example calculates total income, total expenses, monthly savings, and savings rate from a list of transactions.

```javascript
function calculateDashboard(transactions) {
    let totalIncome = 0;
    let totalExpenses = 0;

    transactions.forEach((transaction) => {
        if (transaction.type === "income") {
            totalIncome += Number(transaction.amount);
        } else if (transaction.type === "expense") {
            totalExpenses += Number(transaction.amount);
        }
    });

    const monthlySavings = totalIncome - totalExpenses;

    const savingsRate = totalIncome === 0
        ? 0
        : (monthlySavings / totalIncome) * 100;

    return {
        totalIncome,
        totalExpenses,
        monthlySavings,
        savingsRate: Number(savingsRate.toFixed(2))
    };
}

// Example usage
const transactions = [
    { type: "income", amount: 60000 },
    { type: "expense", amount: 20000 },
    { type: "expense", amount: 26000 }
];

console.log(calculateDashboard(transactions));
```

**Expected output:**

```text
{
  totalIncome: 60000,
  totalExpenses: 46000,
  monthlySavings: 14000,
  savingsRate: 23.33
}
```

---

## 2. Transaction Validation

**File:** `transactionValidation.js`

This example checks whether transaction details are valid before they are saved.

```javascript
function validateTransaction(transaction) {
    const errors = [];

    if (!transaction.type ||
        !["income", "expense", "transfer"].includes(transaction.type)) {
        errors.push("Please select a valid transaction type.");
    }

    if (transaction.amount === undefined ||
        Number.isNaN(Number(transaction.amount)) ||
        Number(transaction.amount) <= 0) {
        errors.push("Amount must be greater than zero.");
    }

    if (!transaction.category ||
        transaction.category.trim() === "") {
        errors.push("Category is required.");
    }

    if (!transaction.date ||
        Number.isNaN(Date.parse(transaction.date))) {
        errors.push("Please enter a valid date.");
    }

    return {
        isValid: errors.length === 0,
        errors
    };
}

// Example usage
const sampleTransaction = {
    type: "expense",
    amount: 500,
    category: "Food",
    date: "2026-12-15"
};

console.log(validateTransaction(sampleTransaction));
```

**Expected output for the sample:** `isValid` is `true` and `errors` is an empty array.

---

## 3. Budget Utilization

**File:** `budgetUtilization.js`

This example calculates how much of a category budget has been used.

```javascript
function calculateBudgetUtilization(spentAmount, budgetLimit) {
    if (budgetLimit <= 0) {
        return {
            percentage: 0,
            remainingAmount: budgetLimit,
            message: "Budget limit must be greater than zero."
        };
    }

    const percentage = (spentAmount / budgetLimit) * 100;
    const remainingAmount = budgetLimit - spentAmount;

    let message = "Budget is within the limit.";

    if (percentage >= 100) {
        message = "Budget limit reached or exceeded.";
    } else if (percentage >= 80) {
        message = "Warning: 80% or more of the budget is used.";
    }

    return {
        percentage: Number(percentage.toFixed(2)),
        remainingAmount,
        message
    };
}

// Example usage
console.log(calculateBudgetUtilization(4000, 5000));
```

**Expected output:**

```text
{
  percentage: 80,
  remainingAmount: 1000,
  message: "Warning: 80% or more of the budget is used."
}
```

---

## 4. Savings Goal Progress

**File:** `savingsGoal.js`

This example calculates progress toward a savings goal.

```javascript
function calculateGoalProgress(savedAmount, targetAmount) {
    if (targetAmount <= 0) {
        return {
            progress: 0,
            remainingAmount: targetAmount,
            message: "Target amount must be greater than zero."
        };
    }

    const progress = (savedAmount / targetAmount) * 100;
    const remainingAmount = Math.max(targetAmount - savedAmount, 0);

    return {
        progress: Number(Math.min(progress, 100).toFixed(2)),
        remainingAmount,
        message: savedAmount >= targetAmount
            ? "Savings goal achieved!"
            : "Keep saving to reach your goal."
    };
}

// Example usage
console.log(calculateGoalProgress(7500, 10000));
```

**Expected output:**

```text
{
  progress: 75,
  remainingAmount: 2500,
  message: "Keep saving to reach your goal."
}
```

---

## 5. Example Express REST API Route

**File:** `expressRouteExample.js`

This is a basic example of an Express route for receiving a transaction. It demonstrates request validation and response handling. It does not connect to a database.

```javascript
const express = require("express");

const app = express();
app.use(express.json());

app.post("/api/transactions", (req, res) => {
    const { type, amount, category, date } = req.body;

    if (!type || !["income", "expense", "transfer"].includes(type)) {
        return res.status(400).json({
            message: "Invalid transaction type."
        });
    }

    if (amount === undefined ||
        Number.isNaN(Number(amount)) ||
        Number(amount) <= 0) {
        return res.status(400).json({
            message: "Amount must be greater than zero."
        });
    }

    if (!category || category.trim() === "") {
        return res.status(400).json({
            message: "Category is required."
        });
    }

    if (!date || Number.isNaN(Date.parse(date))) {
        return res.status(400).json({
            message: "A valid date is required."
        });
    }

    // Demonstration only: no database save is performed.
    return res.status(501).json({
        message: "Validation successful. Database integration is not included in this example."
    });
});

const PORT = 3000;

app.listen(PORT, () => {
    console.log(`FinPlan example API running on port ${PORT}`);
});
```

**Note:** HTTP status `501` is used here to make clear that database integration is not implemented in this demonstration snippet.

---

## Summary

| No. | Code snippet | Purpose |
|---|---|---|
| 1 | `dashboardCalculations.js` | Calculates income, expenses, savings, and savings rate |
| 2 | `transactionValidation.js` | Validates transaction details |
| 3 | `budgetUtilization.js` | Calculates budget usage and remaining amount |
| 4 | `savingsGoal.js` | Calculates savings goal progress |
| 5 | `expressRouteExample.js` | Demonstrates an Express REST API route |

**Technology references:** JavaScript and Node.js/Express examples. These snippets are provided for academic demonstration and should be checked against the actual project implementation.
