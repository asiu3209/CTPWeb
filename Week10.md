# Week 10: Advanced Database Patterns & Query Optimization

## Learning Objectives

By the end of this session, you will be able to:

- Write complex PostgreSQL queries with multiple filters, date ranges, and sorting using Drizzle ORM
- Use SQL aggregation functions (SUM, COUNT, AVG) to calculate expense totals and statistics
- Optimize database queries with proper indexing for user-specific data
- Implement pagination for large result sets to improve performance
- Query expenses with advanced filters (date ranges, amount ranges, multiple categories)
- Generate expense reports grouped by category, time period, or other dimensions
- Build an analytics dashboard with spending insights and visualizations
- Enhance the existing expense tracker UI with filtering and analytics capabilities

---

#### Lecture Overview: Advanced Database Patterns

Week 9 gave us the foundation of authentication, basic CRUD operations, receipt uploads, and data isolation. Today you're leveling up to production-grade database patterns. You're learning how to structure queries that answer complex business questions ("What's my total spending on Food last month?"), and optimize for performance when users have hundreds of expenses.

Professional applications don't just store data, they analyze it, aggregate it, and present insights. Your Expense Tracker is transforming from a simple list of expenses into an analytics platform. By the end of today, you'll be able to answer questions like "What percentage of my budget goes to each category?" or "How does this month compare to last month?" These queries power every business dashboard.

**Advanced Database Fundamentals:**

- **Complex Filtering**: Combine multiple conditions (date ranges, amount ranges, categories) in single queries
- **Database Relationships**: Link expenses to categories through foreign keys, ensuring data consistency
- **Aggregations**: Use SQL functions (SUM, COUNT, AVG, GROUP BY) to calculate totals and statistics
- **Query Optimization**: Index frequently-filtered columns (userId, date) for sub-50ms response times
- **Pagination**: Load data in chunks (20 expenses per page) instead of all at once
- **Data Normalization**: Store categories once, reference them many times (prevents "Food" vs "food" inconsistencies)

**Why This Architecture:**

Relational databases excel at exactly what you're building today; structured data with relationships and complex queries. PostgreSQL with Drizzle ORM gives you type-safe queries that compile-time check your SQL logic. The patterns you're learning (foreign keys, aggregations, indexes) are universal, whether you work with PostgreSQL, MySQL, SQL Server, or Oracle, these concepts transfer directly.

**Real-World Context:**

The queries you write today power the dashboards at Stripe (transaction analytics), Mint (spending by category), and every SaaS business intelligence platform. Employers don't just want developers who can INSERT and SELECT, they want developers who understand JOINs, aggregations, and query optimization. This week proves you have production-level database skills.

---

## Section 1: Review & Architecture Overview

#### The Why

Before diving into advanced queries, let's review what you built in Week 9 and understand the architecture decisions that shape Week 10's features.

#### What You Built in Week 9

**Authentication System:**

- Auth0 integration with JWT tokens
- Sign-up and sign-in flows
- Protected API routes with middleware
- Token-based authentication stored in localStorage

**Database Schema:**

```typescript
expenses table:
- id (UUID)
- userId (VARCHAR) - for data isolation
- amount (DECIMAL)
- category (VARCHAR) - stores "Food", "Transportation", etc.
- description (TEXT)
- date (TIMESTAMP)
- receiptUrl (TEXT) - S3 URL from LocalStack
- createdAt (TIMESTAMP)
- updatedAt (TIMESTAMP)
```

**API Endpoints:**

- POST `/api/auth/signup` - Create account
- POST `/api/auth/signin` - Get JWT token
- POST `/api/upload-receipt` - Upload to S3
- GET `/api/expenses` - List user's expenses
- POST `/api/expenses` - Create expense
- GET `/api/expenses/[id]` - Get single expense
- PUT `/api/expenses/[id]` - Update expense
- DELETE `/api/expenses/[id]` - Delete expense

**Frontend:**

- Dynamic Navbar (authenticated vs unauthenticated)
- Dashboard with expense creation form
- Receipt upload and viewing
- Basic expense list display

---

#### Architecture Decision: String Categories vs Normalized Categories

**Current Approach (String Categories):**

```typescript
expense: {
  category: "Food"; // Stored as text
}
```

**Alternative Approach (Normalized Categories):**

```typescript
categories table:
- id (UUID)
- userId (VARCHAR)
- name (VARCHAR)

expense: {
  categoryId: "uuid-123"  // Foreign key reference
}
```

**Why We're Using Strings:**

**Simpler to understand** - No foreign keys or JOINs needed for basic queries\
**Faster initial development** - No category management UI needed\
**Easier to filter** - `WHERE category = 'Food'` vs `JOIN categories WHERE...`\
**Perfect for bootcamp scope** - Learn aggregations without relational complexity

**Trade-offs:**

- Possible typos ("Food" vs "food" vs "FOOD")
- Can't easily rename categories across all expenses
- No category metadata (colors, icons) stored in database

**Solution:** Use a predefined dropdown in the frontend (which you already have!) to prevent typos.

**Professional Context:**

- Small apps (< 10,000 expenses): String categories are fine
- Large apps (> 100,000 expenses): Normalized categories reduce storage
- Your bootcamp project: Strings are appropriate for the scale

---

#### What You're Adding in Week 10

**Backend Enhancements:**

1. Complex filtering API (date ranges, amount ranges, multiple categories)
2. Analytics API (totals, averages, category breakdowns)
3. Monthly reports API (spending trends over time)
4. Database indexes for performance
5. Pagination for large result sets

**Frontend Enhancements:**

1. Filter panel (date pickers, category checkboxes, amount ranges)
2. Analytics dashboard view (charts and statistics)
3. Pagination controls (Previous/Next buttons)
4. View toggle (Expenses List vs Analytics)
5. Loading and error states

---

## **Section 2: Complex Filtering & Data Range Queries**

#### The Why

Users need to find specific expenses: "Show me all Food expenses over $50 from last month." Right now, they see everything in one long list. Complex filters let users analyze their spending patterns. This is the feature that separates a basic expense list from a useful financial tool. You're learning SQL's WHERE clause with multiple conditions, the query pattern used by every analytics dashboard and reporting system.

#### Task

- Filter expenses by date ranges (this week, last month, custom dates)
- Filter by amount ranges (expenses over $100, between $50-$100)
- Filter by multiple categories simultaneously
- Combine multiple filters in single queries
- Build a flexible filtering API endpoint

---

<kbd>**`Step 1: Add Query Parameter Support to Expenses API`**</kbd>

Update `app/api/expenses/route.ts` to accept filter parameters:

```typescript
import { NextRequest, NextResponse } from "next/server";
import { authenticateRequest } from "@/lib/auth-middleware";
import { db } from "@/lib/db";
import { expenses } from "@/lib/db/schema";
import { eq, and, gte, lte, sql, inArray, desc } from "drizzle-orm";

export async function GET(request: NextRequest) {
  try {
    // Step 1: Authenticate
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;

    const { userId } = authResult;

    // Step 2: Get query parameters
    const { searchParams } = new URL(request.url);
    const startDate = searchParams.get("startDate");
    const endDate = searchParams.get("endDate");
    const categories = searchParams.get("categories"); // Comma-separated: "Food,Transportation"
    const minAmount = searchParams.get("minAmount");
    const maxAmount = searchParams.get("maxAmount");
    const page = parseInt(searchParams.get("page") || "1");
    const limit = parseInt(searchParams.get("limit") || "20");

    // Step 3: Build conditions array
    const conditions = [eq(expenses.userId, userId)];

    // Add date range filter
    if (startDate) {
      conditions.push(gte(expenses.date, new Date(startDate)));
    }
    if (endDate) {
      conditions.push(lte(expenses.date, new Date(endDate)));
    }

    // Add category filter
    if (categories) {
      const categoryArray = categories.split(",").map((c) => c.trim());
      conditions.push(inArray(expenses.category, categoryArray));
    }

    // Add amount range filter
    if (minAmount) {
      conditions.push(sql`CAST(${expenses.amount} AS DECIMAL) >= ${minAmount}`);
    }
    if (maxAmount) {
      conditions.push(sql`CAST(${expenses.amount} AS DECIMAL) <= ${maxAmount}`);
    }

    // Step 4: Calculate pagination
    const offset = (page - 1) * limit;

    // Step 5: Query with all filters
    const userExpenses = await db
      .select()
      .from(expenses)
      .where(and(...conditions))
      .orderBy(desc(expenses.date))
      .limit(limit)
      .offset(offset);

    // Step 6: Get total count for pagination
    const countResult = await db
      .select({ count: sql<number>`count(*)::int` })
      .from(expenses)
      .where(and(...conditions));

    const totalCount = countResult[0]?.count || 0;
    const totalPages = Math.ceil(totalCount / limit);

    return NextResponse.json({
      expenses: userExpenses,
      pagination: {
        page,
        limit,
        totalCount,
        totalPages,
        hasNextPage: page < totalPages,
        hasPreviousPage: page > 1,
      },
    });
  } catch (error) {
    console.error("Get expenses error:", error);
    return NextResponse.json(
      { error: "Failed to fetch expenses" },
      { status: 500 },
    );
  }
}

// Keep existing POST function unchanged
export async function POST(request: NextRequest) {
  // ... existing code from Week 9 ...
}
```

**What is the `conditions` array?**

```typescript
const conditions = [
  eq(expenses.userId, userId),           // Always filter by user
  gte(expenses.date, new Date('2024-01-01')),  // AND date >= 2024-01-01
  inArray(expenses.category, ['Food', 'Transportation'])  // AND category IN (...)
];

// Combined with and(...conditions):
WHERE userId = 'auth0|123'
  AND date >= '2024-01-01'
  AND category IN ('Food', 'Transportation')
```

**Why split categories by comma?**&#x20;

Frontend sends: `categories=Food,Transportation,Entertainment`\
We split into: `['Food', 'Transportation', 'Entertainment']`\
SQL uses: `WHERE category IN ('Food', 'Transportation', 'Entertainment')`

**What is pagination?**

```typescript
page = 1, limit = 20:
  offset = 0, returns expenses 1-20

page = 2, limit = 20:
  offset = 20, returns expenses 21-40

page = 3, limit = 20:
  offset = 40, returns expenses 41-60
```

---

<kbd>**`Step 2: Create Date Helper Functions`**</kbd>

Create `lib/date-helpers.ts`:

```typescript
/**
 * Date helper functions for common date range filters
 */

// Get start of today (midnight)
export function getStartOfToday(): Date {
  const date = new Date();
  date.setHours(0, 0, 0, 0);
  return date;
}

// Get end of today (11:59:59 PM)
export function getEndOfToday(): Date {
  const date = new Date();
  date.setHours(23, 59, 59, 999);
  return date;
}

// Get start of current week (Monday)
export function getStartOfWeek(): Date {
  const date = new Date();
  const day = date.getDay();
  const diff = date.getDate() - day + (day === 0 ? -6 : 1); // Adjust for Sunday
  const monday = new Date(date.setDate(diff));
  monday.setHours(0, 0, 0, 0);
  return monday;
}

// Get start of current month
export function getStartOfMonth(): Date {
  const date = new Date();
  return new Date(date.getFullYear(), date.getMonth(), 1, 0, 0, 0, 0);
}

// Get start of current year
export function getStartOfYear(): Date {
  const date = new Date();
  return new Date(date.getFullYear(), 0, 1, 0, 0, 0, 0);
}

// Get date N days ago
export function getDaysAgo(days: number): Date {
  const date = new Date();
  date.setDate(date.getDate() - days);
  date.setHours(0, 0, 0, 0);
  return date;
}

// Get date N months ago
export function getMonthsAgo(months: number): Date {
  const date = new Date();
  date.setMonth(date.getMonth() - months);
  date.setHours(0, 0, 0, 0);
  return date;
}

// Format date for API query params (YYYY-MM-DD)
export function formatDateForAPI(date: Date): string {
  return date.toISOString().split("T")[0];
}

// Common preset date ranges
export const datePresets = {
  today: {
    startDate: formatDateForAPI(getStartOfToday()),
    endDate: formatDateForAPI(getEndOfToday()),
  },
  thisWeek: {
    startDate: formatDateForAPI(getStartOfWeek()),
    endDate: formatDateForAPI(new Date()),
  },
  thisMonth: {
    startDate: formatDateForAPI(getStartOfMonth()),
    endDate: formatDateForAPI(new Date()),
  },
  last30Days: {
    startDate: formatDateForAPI(getDaysAgo(30)),
    endDate: formatDateForAPI(new Date()),
  },
  last90Days: {
    startDate: formatDateForAPI(getDaysAgo(90)),
    endDate: formatDateForAPI(new Date()),
  },
  thisYear: {
    startDate: formatDateForAPI(getStartOfYear()),
    endDate: formatDateForAPI(new Date()),
  },
};
```

**Understanding the Helper Functions:**

**Why `setHours(0, 0, 0, 0)`?**

```typescript
Without it:
new Date() → "2024-11-27T14:35:22.123Z" (includes current time)

With it:
date.setHours(0, 0, 0, 0) → "2024-11-27T00:00:00.000Z" (midnight)
```

This ensures date range queries include entire days, not just from the current moment.

**Why format as YYYY-MM-DD?**

```typescript
formatDateForAPI(new Date('2024-11-27')) → "2024-11-27"
```

This is the standard date format for URL query parameters and HTML date inputs.

---

<kbd>**`Step 3: Test Complex Queries`**</kbd>

**Test 1: Filter by date range (last 30 days):**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses?startDate=2024-10-28&endDate=2024-11-27" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses?startDate=2024-10-28&endDate=2024-11-27" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:**

```json
{
  "expenses": [
    {
      "id": "uuid-1",
      "amount": "25.50",
      "category": "Food",
      "date": "2024-11-15T12:00:00Z",
      ...
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalCount": 5,
    "totalPages": 1,
    "hasNextPage": false,
    "hasPreviousPage": false
  }
}
```

---

**Test 2: Filter by categories:**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses?categories=Food,Transportation" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses?categories=Food,Transportation" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:** Only expenses with category "Food" or "Transportation"

---

**Test 3: Filter by amount range:**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses?minAmount=50&maxAmount=200" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses?minAmount=50&maxAmount=200" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:** Only expenses between $50 and $200

---

**Test 4: Combine multiple filters:**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses?startDate=2024-11-01&endDate=2024-11-30&categories=Food&minAmount=20" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses?startDate=2024-11-01&endDate=2024-11-30&categories=Food&minAmount=20" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:** Food expenses in November over $20

---

**Test 5: Pagination:**

Mac/Linux:

```bash
# Get page 1
curl "http://localhost:3000/api/expenses?page=1&limit=5" \
  -H "Authorization: Bearer $TOKEN"

# Get page 2
curl "http://localhost:3000/api/expenses?page=2&limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
# Get page 1
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses?page=1&limit=5" `
  -Headers @{"Authorization"="Bearer $TOKEN"}

# Get page 2
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses?page=2&limit=5" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:**

```json
{
  "expenses": [
    /* 5 expenses */
  ],
  "pagination": {
    "page": 1,
    "limit": 5,
    "totalCount": 12,
    "totalPages": 3,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

---

<kbd>**`Step 4: Add Pre-built Filter Endpoints (Optional)`**</kbd>

For common filters, you can create dedicated endpoints:

**Create `app/api/expenses/recent/route.ts`:**

```typescript
import { NextRequest, NextResponse } from "next/server";
import { authenticateRequest } from "@/lib/auth-middleware";
import { db } from "@/lib/db";
import { expenses } from "@/lib/db/schema";
import { eq, gte, and, desc } from "drizzle-orm";
import { getDaysAgo, formatDateForAPI } from "@/lib/date-helpers";

export async function GET(request: NextRequest) {
  try {
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;

    const { userId } = authResult;

    // Get expenses from last 7 days
    const sevenDaysAgo = getDaysAgo(7);

    const recentExpenses = await db
      .select()
      .from(expenses)
      .where(and(eq(expenses.userId, userId), gte(expenses.date, sevenDaysAgo)))
      .orderBy(desc(expenses.date))
      .limit(20);

    return NextResponse.json({
      expenses: recentExpenses,
      dateRange: {
        start: formatDateForAPI(sevenDaysAgo),
        end: formatDateForAPI(new Date()),
      },
    });
  } catch (error) {
    console.error("Get recent expenses error:", error);
    return NextResponse.json(
      { error: "Failed to fetch recent expenses" },
      { status: 500 },
    );
  }
}
```

**Test it:**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses/recent" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/recent" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

---

## **Section 3:** Aggregations & Analytics

#### The Why

Right now, users see a list of expenses. But they can't answer questions like "How much did I spend on Food this month?" or "What's my total spending by category?" These questions require aggregations—SQL's way of calculating totals, averages, and counts. This is what turns raw data into insights. Every business dashboard, analytics report, and "Year in Review" feature uses aggregations. You're learning the queries that power Spotify Wrapped, bank spending reports, and fitness app statistics.

Think of it like Excel: When you use SUM() to total a column or COUNT() to count rows, you're doing aggregations. SQL does the same thing, but for database tables instead of spreadsheets.

#### Task

- Calculate total spending (SUM of all amounts)
- Count expenses by category (GROUP BY)
- Get spending breakdown by category (SUM grouped by category)
- Calculate average expense amount
- Find highest and lowest expenses
- Generate monthly spending reports
- Track receipt upload statistics

---

<kbd>**`Step 1: Understanding SQL Aggregation Functions`**</kbd>

**What are aggregation functions?**

Aggregation functions take multiple rows and compute a single result. Like using a calculator on a column of numbers.

**Common aggregation functions:**

```sql
SUM(amount)     -- Add up all amounts
COUNT(*)        -- Count number of rows
AVG(amount)     -- Calculate average
MAX(amount)     -- Find highest value
MIN(amount)     -- Find lowest value
```

**Example without aggregation:**

```sql
SELECT amount FROM expenses WHERE userId = 'auth0|123';

Results:
25.50
50.00
15.75
```

**Example with aggregation:**

```sql
SELECT SUM(amount) FROM expenses WHERE userId = 'auth0|123';

Result:
91.25  -- Single number (sum of all)
```

---

**GROUP BY - Group rows before aggregating:**

```sql
-- Without GROUP BY (total for all categories combined):
SELECT SUM(amount) FROM expenses;
Result: 500.00

-- With GROUP BY (separate total for each category):
SELECT category, SUM(amount)
FROM expenses
GROUP BY category;

Results:
Food           250.00
Transportation 150.00
Entertainment  100.00
```

Think of GROUP BY like organizing your closet by type (shirts, pants, shoes) then counting each group separately.

---

<kbd>**`Step 2: Create Analytics API Endpoint`**</kbd>&#x20;

**Create `app/api/expenses/analytics/route.ts`:**

```typescript
import { NextRequest, NextResponse } from "next/server";
import { authenticateRequest } from "@/lib/auth-middleware";
import { db } from "@/lib/db";
import { expenses } from "@/lib/db/schema";
import { eq, and, gte, lte, sql } from "drizzle-orm";

export async function GET(request: NextRequest) {
  try {
    // Step 1: Authenticate
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;

    const { userId } = authResult;

    // Step 2: Get optional date range filters
    const { searchParams } = new URL(request.url);
    const startDate = searchParams.get("startDate");
    const endDate = searchParams.get("endDate");

    // Build conditions
    const conditions = [eq(expenses.userId, userId)];

    if (startDate) {
      conditions.push(gte(expenses.date, new Date(startDate)));
    }
    if (endDate) {
      conditions.push(lte(expenses.date, new Date(endDate)));
    }

    // Step 3: Get overall statistics
    const overallStats = await db
      .select({
        totalSpent: sql<number>`COALESCE(SUM(CAST(${expenses.amount} AS DECIMAL)), 0)`,
        expenseCount: sql<number>`COUNT(*)::int`,
        avgExpense: sql<number>`COALESCE(AVG(CAST(${expenses.amount} AS DECIMAL)), 0)`,
        maxExpense: sql<number>`COALESCE(MAX(CAST(${expenses.amount} AS DECIMAL)), 0)`,
        minExpense: sql<number>`COALESCE(MIN(CAST(${expenses.amount} AS DECIMAL)), 0)`,
        receiptsCount: sql<number>`COUNT(CASE WHEN ${expenses.receiptUrl} IS NOT NULL THEN 1 END)::int`,
      })
      .from(expenses)
      .where(and(...conditions));

    // Step 4: Get spending by category
    const categoryBreakdown = await db
      .select({
        category: expenses.category,
        total: sql<number>`SUM(CAST(${expenses.amount} AS DECIMAL))`,
        count: sql<number>`COUNT(*)::int`,
        avgAmount: sql<number>`AVG(CAST(${expenses.amount} AS DECIMAL))`,
      })
      .from(expenses)
      .where(and(...conditions))
      .groupBy(expenses.category)
      .orderBy(sql`SUM(CAST(${expenses.amount} AS DECIMAL)) DESC`);

    // Step 5: Calculate percentages
    const totalSpent = Number(overallStats[0]?.totalSpent || 0);

    const categoryBreakdownWithPercentages = categoryBreakdown.map((cat) => ({
      category: cat.category,
      total: Number(cat.total),
      count: cat.count,
      avgAmount: Number(cat.avgAmount).toFixed(2),
      percentage:
        totalSpent > 0
          ? ((Number(cat.total) / totalSpent) * 100).toFixed(2)
          : "0.00",
    }));

    return NextResponse.json({
      overview: {
        totalSpent: Number(overallStats[0]?.totalSpent || 0).toFixed(2),
        expenseCount: overallStats[0]?.expenseCount || 0,
        avgExpense: Number(overallStats[0]?.avgExpense || 0).toFixed(2),
        maxExpense: Number(overallStats[0]?.maxExpense || 0).toFixed(2),
        minExpense: Number(overallStats[0]?.minExpense || 0).toFixed(2),
        receiptsCount: overallStats[0]?.receiptsCount || 0,
        receiptsPercentage:
          overallStats[0]?.expenseCount > 0
            ? (
                ((overallStats[0]?.receiptsCount || 0) /
                  overallStats[0].expenseCount) *
                100
              ).toFixed(2)
            : "0.00",
      },
      categoryBreakdown: categoryBreakdownWithPercentages,
    });
  } catch (error) {
    console.error("Analytics error:", error);
    return NextResponse.json(
      { error: "Failed to fetch analytics" },
      { status: 500 },
    );
  }
}
```

**Understanding the Code:**

**What is `COALESCE`?**

```sql
COALESCE(SUM(amount), 0)
```

If there are no expenses, SUM returns NULL. COALESCE says "if NULL, use 0 instead."

**What is `CAST(amount AS DECIMAL)`?**

```sql
CAST(${expenses.amount} AS DECIMAL)
```

The `amount` column is stored as text (VARCHAR) in PostgreSQL, so we convert it to a number for math operations.

**What does `GROUP BY` do?**

Imagine you have these expenses:

```sql
Food          25.50
Transportation 30.00
Food          40.00
Entertainment  20.00
Food          10.00
```

Without GROUP BY:

```sql
SELECT SUM(amount) FROM expenses;
Result: 125.50  (one total)
```

With GROUP BY:

```sql
SELECT category, SUM(amount)
FROM expenses
GROUP BY category;

Results:
Food           75.50   (25.50 + 40.00 + 10.00)
Transportation 30.00
Entertainment  20.00
```

GROUP BY says: "First, organize rows into groups by category. Then, calculate SUM for each group separately."

**Calculating Percentages:**

```typescript
const totalSpent = 125.50;
const foodTotal = 75.50;

percentage = (75.50 / 125.50) * 100 = 60.16%
```

**What is `CASE WHEN`?**

```sql
COUNT(CASE WHEN receipt_url IS NOT NULL THEN 1 END)
```

This counts only rows where `receiptUrl` has a value (not NULL). It's like saying "count how many expenses have receipts."

---

<kbd>**`Step 3: Test Analytics Endpoint`**</kbd>

**Test 1: Get overall analytics**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses/analytics" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/analytics" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:**

```json
{
  "overview": {
    "totalSpent": "275.50",
    "expenseCount": 8,
    "avgExpense": "34.44",
    "maxExpense": "75.00",
    "minExpense": "10.00",
    "receiptsCount": 3,
    "receiptsPercentage": "37.50"
  },
  "categoryBreakdown": [
    {
      "category": "Food",
      "total": 125.5,
      "count": 4,
      "avgAmount": "31.38",
      "percentage": "45.56"
    },
    {
      "category": "Transportation",
      "total": 100.0,
      "count": 3,
      "avgAmount": "33.33",
      "percentage": "36.30"
    },
    {
      "category": "Entertainment",
      "total": 50.0,
      "count": 1,
      "avgAmount": "50.00",
      "percentage": "18.15"
    }
  ]
}
```

---

**Test 2: Get analytics for specific date range**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses/analytics?startDate=2024-11-01&endDate=2024-11-30" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/analytics?startDate=2024-11-01&endDate=2024-11-30" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:** Analytics for November only

---

<kbd>**`Step 4: Create Monthly Spending Report Endpoint`**</kbd>&#x20;

Create `app/api/expenses/monthly-report/route.ts`:

```typescript
import { NextRequest, NextResponse } from "next/server";
import { authenticateRequest } from "@/lib/auth-middleware";
import { db } from "@/lib/db";
import { expenses } from "@/lib/db/schema";
import { eq, and, gte, lte, sql } from "drizzle-orm";

export async function GET(request: NextRequest) {
  try {
    // Step 1: Authenticate
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;

    const { userId } = authResult;

    // Step 2: Get year parameter (default to current year)
    const { searchParams } = new URL(request.url);
    const year = parseInt(
      searchParams.get("year") || new Date().getFullYear().toString(),
    );

    // Step 3: Get spending grouped by month
    const monthlyData = await db
      .select({
        month: sql<number>`EXTRACT(MONTH FROM ${expenses.date})::int`,
        total: sql<number>`SUM(CAST(${expenses.amount} AS DECIMAL))`,
        count: sql<number>`COUNT(*)::int`,
      })
      .from(expenses)
      .where(
        and(
          eq(expenses.userId, userId),
          gte(expenses.date, new Date(`${year}-01-01`)),
          lte(expenses.date, new Date(`${year}-12-31`)),
        ),
      )
      .groupBy(sql`EXTRACT(MONTH FROM ${expenses.date})`);

    // Step 4: Initialize all 12 months with zero
    const monthNames = [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June",
      "July",
      "August",
      "September",
      "October",
      "November",
      "December",
    ];

    const report = monthNames.map((name, index) => {
      const monthNum = index + 1;
      const data = monthlyData.find((m) => m.month === monthNum);

      return {
        month: monthNum,
        monthName: name,
        total: data ? Number(data.total).toFixed(2) : "0.00",
        count: data ? data.count : 0,
      };
    });

    // Step 5: Calculate year totals
    const yearTotal = report.reduce(
      (sum, month) => sum + parseFloat(month.total),
      0,
    );
    const yearCount = report.reduce((sum, month) => sum + month.count, 0);

    return NextResponse.json({
      year,
      months: report,
      yearTotals: {
        total: yearTotal.toFixed(2),
        count: yearCount,
        avgPerMonth: (yearTotal / 12).toFixed(2),
      },
    });
  } catch (error) {
    console.error("Monthly report error:", error);
    return NextResponse.json(
      { error: "Failed to generate monthly report" },
      { status: 500 },
    );
  }
}
```

**Understanding the Code:**

**What is `EXTRACT`?**

```sql
EXTRACT(MONTH FROM date)
```

Pulls out just the month number from a date:

- `2024-11-27` → `11`
- `2024-01-15` → `1`

**Why GROUP BY month?**

```sql
SELECT
  EXTRACT(MONTH FROM date) as month,
  SUM(amount)
FROM expenses
GROUP BY month;

Results:
1   150.00  (January total)
3   200.00  (March total)
5   175.00  (May total)
```

**Why initialize all 12 months?**

If you only spent money in January, March, and May, the database only returns 3 rows. But your chart needs all 12 months. So we create placeholders for every month, then fill in the data where it exists:

```typescript
// Initialize all months to 0
January:   0.00
February:  0.00
March:     0.00
...

// Then fill in with actual data
January:   150.00  (from database)
February:  0.00    (no data)
March:     200.00  (from database)
```

This ensures your frontend chart has consistent data for all 12 months.

---

<kbd>**`Step 5: Test Monthly Report`**</kbd>

**Test 1: Get monthly report for current year**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses/monthly-report" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/monthly-report" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Expected response:**

```json
{
  "year": 2024,
  "months": [
    {
      "month": 1,
      "monthName": "January",
      "total": "150.00",
      "count": 5
    },
    {
      "month": 2,
      "monthName": "February",
      "total": "0.00",
      "count": 0
    },
    {
      "month": 3,
      "monthName": "March",
      "total": "200.00",
      "count": 7
    },
    ...
    {
      "month": 11,
      "monthName": "November",
      "total": "275.50",
      "count": 8
    },
    {
      "month": 12,
      "monthName": "December",
      "total": "0.00",
      "count": 0
    }
  ],
  "yearTotals": {
    "total": "1250.00",
    "count": 42,
    "avgPerMonth": "104.17"
  }
}
```

---

**Test 2: Get report for specific year**

Mac/Linux:

```bash
curl "http://localhost:3000/api/expenses/monthly-report?year=2023" \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/monthly-report?year=2023" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

---

**`Step 6: Understanding Real-World Use Cases`**

**What you can build with these analytics:**

**1. Spending Dashboard:**

```
Total Spending: $450.50
Average Expense: $30.03
Number of Expenses: 15

Top Categories:
Food & Dining: $180.25 (40%)
Transportation: $150.00 (33%)
Shopping: $120.25 (27%)
```

**2. Monthly Chart:**

```
Spending by Month (2025)

Jan ████████████ $450
Feb ████████ $320
Mar ██████████ $380
Apr ████ $150
...
```

**3. Budget Tracking:**

```
Food Budget: $500/month
Spent: $380 (76%)
Remaining: $120 (24%)

⚠️ Transportation: $250/$200 (125% - Over budget!)
```

**4. Insights:**

```
"You spent 45% more on Food this month compared to last month"
"Your average expense is $34.44, down from $42.10 last month"
"You're spending most on weekends"
```

---

#### Quick Background Setup: Add Indexes to Schema (Silent)

**Update `lib/db/schema.ts` to include indexes:**

```typescript
import {
  pgTable,
  uuid,
  varchar,
  decimal,
  text,
  timestamp,
  index,
} from "drizzle-orm/pg-core";

export const expenses = pgTable(
  "expenses",
  {
    id: uuid("id").defaultRandom().primaryKey(),
    userId: varchar("user_id", { length: 255 }).notNull(),
    amount: decimal("amount", { precision: 10, scale: 2 }).notNull(),
    category: varchar("category", { length: 100 }).notNull(),
    description: text("description"),
    date: timestamp("date").notNull(),
    receiptUrl: text("receipt_url"),
    createdAt: timestamp("created_at").defaultNow().notNull(),
    updatedAt: timestamp("updated_at").defaultNow().notNull(),
  },
  (table) => {
    return {
      userIdIdx: index("idx_expenses_user_id").on(table.userId),
      dateIdx: index("idx_expenses_date").on(table.date),
      userDateIdx: index("idx_expenses_user_date").on(
        table.userId,
        table.date.desc(),
      ),
    };
  },
);
```

**Then run:**

```bash
npx drizzle-kit push
```

_This creates the indexes automatically._

---

## **Section 4:** Enhanced Dashboard UI

#### The Why

You've built a powerful backend with authentication, filtering, aggregations, and analytics. But users don't interact with curl commands, they need a beautiful, intuitive UI. This section brings everything together: filter controls, analytics dashboard, pagination buttons, and data visualizations. You're transforming raw data into a polished application that users actually want to use. This is where your full-stack skills shine, connecting React components to API routes, managing state, and creating the user experience that makes your portfolio project stand out.

#### Task

- Add filter panel with date pickers and category checkboxes to existing Dashboard
- Create analytics view toggle (switch between Expenses List and Analytics)
- Display category breakdown with visual percentages
- Add pagination controls (Previous/Next buttons)
- Show loading states and error handling
- Maintain receipt upload functionality
- Create responsive layout that works on mobile

---

**`Step 1: Install Required Dependencies`**

We need a chart library for visualizations:

```bash
npm install recharts
```

**What is Recharts?** A React charting library that makes it easy to create beautiful charts (pie charts, bar charts, line charts) without writing complex D3.js code.

---

**`Step 2: Create Filter Panel Component`**&#x20;

**Create `app/components/FilterPanel/FilterPanel.tsx`:**

```typescript
'use client';

import { useState } from 'react';

interface FilterPanelProps {
  onFilterChange: (filters: {
    startDate: string;
    endDate: string;
    categories: string[];
    minAmount: string;
    maxAmount: string;
  }) => void;
  onReset: () => void;
}

export default function FilterPanel({ onFilterChange, onReset }: FilterPanelProps) {
  const [startDate, setStartDate] = useState('');
  const [endDate, setEndDate] = useState('');
  const [selectedCategories, setSelectedCategories] = useState<string[]>([]);
  const [minAmount, setMinAmount] = useState('');
  const [maxAmount, setMaxAmount] = useState('');

  const categories = ['Food', 'Transportation', 'Entertainment', 'Shopping', 'Healthcare', 'Utilities', 'Other'];

  const handleCategoryToggle = (category: string) => {
    if (selectedCategories.includes(category)) {
      setSelectedCategories(selectedCategories.filter(c => c !== category));
    } else {
      setSelectedCategories([...selectedCategories, category]);
    }
  };

  const handleApplyFilters = () => {
    onFilterChange({
      startDate,
      endDate,
      categories: selectedCategories,
      minAmount,
      maxAmount,
    });
  };

  const handleReset = () => {
    setStartDate('');
    setEndDate('');
    setSelectedCategories([]);
    setMinAmount('');
    setMaxAmount('');
    onReset();
  };

  return (
    <div className="bg-white rounded-lg shadow p-6 mb-6">
      <h3 className="text-lg font-semibold text-gray-900 mb-4">Filters</h3>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-4">
        {/* Date Range */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Start Date
          </label>
          <input
            type="date"
            value={startDate}
            onChange={(e) => setStartDate(e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            End Date
          </label>
          <input
            type="date"
            value={endDate}
            onChange={(e) => setEndDate(e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        {/* Amount Range */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Min Amount
          </label>
          <input
            type="number"
            step="0.01"
            placeholder="0.00"
            value={minAmount}
            onChange={(e) => setMinAmount(e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Max Amount
          </label>
          <input
            type="number"
            step="0.01"
            placeholder="0.00"
            value={maxAmount}
            onChange={(e) => setMaxAmount(e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>
      </div>

      {/* Categories */}
      <div className="mb-4">
        <label className="block text-sm font-medium text-gray-700 mb-2">
          Categories
        </label>
        <div className="flex flex-wrap gap-2">
          {categories.map((category) => (
            <button
              key={category}
              onClick={() => handleCategoryToggle(category)}
              className={`px-3 py-1 rounded-full text-sm font-medium transition ${
                selectedCategories.includes(category)
                  ? 'bg-blue-600 text-white'
                  : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
              }`}
            >
              {category}
            </button>
          ))}
        </div>
      </div>

      {/* Action Buttons */}
      <div className="flex gap-3">
        <button
          onClick={handleApplyFilters}
          className="px-4 py-2 bg-blue-600 text-white font-medium rounded-md hover:bg-blue-700 transition"
        >
          Apply Filters
        </button>
        <button
          onClick={handleReset}
          className="px-4 py-2 bg-gray-200 text-gray-700 font-medium rounded-md hover:bg-gray-300 transition"
        >
          Reset
        </button>
      </div>
    </div>
  );
}
```

---

**`Step 3: Create Analytics Dashboard Component`**

**Create `app/components/Analytics/Analytics.tsx`:**

```typescript
'use client';

import { useEffect, useState } from 'react';
import { authenticatedFetch } from '@/lib/auth';
import { PieChart, Pie, Cell, ResponsiveContainer, Legend, Tooltip } from 'recharts';

interface AnalyticsData {
  overview: {
    totalSpent: string;
    expenseCount: number;
    avgExpense: string;
    maxExpense: string;
    minExpense: string;
    receiptsCount: number;
    receiptsPercentage: string;
  };
  categoryBreakdown: Array<{
    category: string;
    total: number;
    count: number;
    avgAmount: string;
    percentage: string;
  }>;
}

interface AnalyticsProps {
  filters?: {
    startDate?: string;
    endDate?: string;
  };
}

const COLORS = ['#3B82F6', '#10B981', '#F59E0B', '#EF4444', '#8B5CF6', '#EC4899', '#6B7280'];

export default function Analytics({ filters }: AnalyticsProps) {
  const [data, setData] = useState<AnalyticsData | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    fetchAnalytics();
  }, [filters]);

  const fetchAnalytics = async () => {
    try {
      setLoading(true);

      // Build query params
      const params = new URLSearchParams();
      if (filters?.startDate) params.append('startDate', filters.startDate);
      if (filters?.endDate) params.append('endDate', filters.endDate);

      const response = await authenticatedFetch(
        `/api/expenses/analytics?${params.toString()}`
      );

      if (!response.ok) {
        throw new Error('Failed to fetch analytics');
      }

      const analyticsData = await response.json();
      setData(analyticsData);
    } catch (err: any) {
      setError(err.message || 'Failed to load analytics');
    } finally {
      setLoading(false);
    }
  };

  if (loading) {
    return (
      <div className="flex items-center justify-center py-12">
        <div className="text-gray-600">Loading analytics...</div>
      </div>
    );
  }

  if (error) {
    return (
      <div className="bg-red-50 border border-red-200 rounded-lg p-4">
        <p className="text-red-800">{error}</p>
      </div>
    );
  }

  if (!data) return null;

  // Prepare chart data
  const chartData = data.categoryBreakdown.map((cat) => ({
    name: cat.category,
    value: cat.total,
  }));

  return (
    <div className="space-y-6">
      {/* Overview Stats */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div className="bg-white rounded-lg shadow p-6">
          <p className="text-sm text-gray-600 mb-1">Total Spent</p>
          <p className="text-2xl font-bold text-gray-900">${data.overview.totalSpent}</p>
        </div>

        <div className="bg-white rounded-lg shadow p-6">
          <p className="text-sm text-gray-600 mb-1">Total Expenses</p>
          <p className="text-2xl font-bold text-gray-900">{data.overview.expenseCount}</p>
        </div>

        <div className="bg-white rounded-lg shadow p-6">
          <p className="text-sm text-gray-600 mb-1">Average Expense</p>
          <p className="text-2xl font-bold text-gray-900">${data.overview.avgExpense}</p>
        </div>

        <div className="bg-white rounded-lg shadow p-6">
          <p className="text-sm text-gray-600 mb-1">With Receipts</p>
          <p className="text-2xl font-bold text-gray-900">
            {data.overview.receiptsCount} ({data.overview.receiptsPercentage}%)
          </p>
        </div>
      </div>

      {/* Category Breakdown */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Pie Chart */}
        <div className="bg-white rounded-lg shadow p-6">
          <h3 className="text-lg font-semibold text-gray-900 mb-4">Spending by Category</h3>
          {chartData.length > 0 ? (
            <ResponsiveContainer width="100%" height={300}>
              <PieChart>
                <Pie
                  data={chartData}
                  cx="50%"
                  cy="50%"
                  labelLine={false}
                  label={(entry) => `${entry.name}: ${entry.value.toFixed(2)}`}
                  outerRadius={80}
                  fill="#8884d8"
                  dataKey="value"
                >
                  {chartData.map((entry, index) => (
                    <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
                  ))}
                </Pie>
                <Tooltip />
                <Legend />
              </PieChart>
            </ResponsiveContainer>
          ) : (
            <p className="text-gray-600 text-center py-12">No data to display</p>
          )}
        </div>

        {/* Category Table */}
        <div className="bg-white rounded-lg shadow p-6">
          <h3 className="text-lg font-semibold text-gray-900 mb-4">Category Details</h3>
          <div className="space-y-3">
            {data.categoryBreakdown.map((cat, index) => (
              <div key={cat.category} className="flex items-center justify-between border-b pb-3">
                <div className="flex items-center gap-3">
                  <div
                    className="w-4 h-4 rounded-full"
                    style={{ backgroundColor: COLORS[index % COLORS.length] }}
                  />
                  <div>
                    <p className="font-medium text-gray-900">{cat.category}</p>
                    <p className="text-sm text-gray-600">{cat.count} expenses</p>
                  </div>
                </div>
                <div className="text-right">
                  <p className="font-semibold text-gray-900">${cat.total.toFixed(2)}</p>
                  <p className="text-sm text-gray-600">{cat.percentage}%</p>
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}
```

**Understanding Recharts:**

**What is ResponsiveContainer?**

```typescript
<ResponsiveContainer width="100%" height={300}>
```

Makes the chart resize automatically to fit its container. Works on mobile and desktop.

**What is the data format?**

```typescript
const chartData = [
  { name: "Food", value: 125.5 },
  { name: "Transportation", value: 100.0 },
  { name: "Entertainment", value: 50.0 },
];
```

Recharts needs this format: array of objects with `name` and `value`.

**What are Cells?**

```typescript
{chartData.map((entry, index) => (
  <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
))}
```

Each slice of the pie chart gets a different color from the COLORS array.&#x20;

---

**`Step 4: Update Dashboard Page to Integrate Everything`**

Replace your entire `app/dashboard/page.tsx` with this enhanced version:

```typescript
'use client';

import { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';
import { isAuthenticated, getUserInfo, authenticatedFetch } from '@/lib/auth';
import FilterPanel from '@/components/FilterPanel/FilterPanel';
import Analytics from '@/components/Analytics/Analytics';

interface Expense {
  id: string;
  userId: string;
  amount: string;
  category: string;
  description: string | null;
  date: string;
  receiptUrl: string | null;
  createdAt: string;
  updatedAt: string;
}

interface FilterState {
  startDate: string;
  endDate: string;
  categories: string[];
  minAmount: string;
  maxAmount: string;
}

interface PaginationState {
  page: number;
  limit: number;
  totalCount: number;
  totalPages: number;
  hasNextPage: boolean;
  hasPreviousPage: boolean;
}

export default function DashboardPage() {
  const router = useRouter();
  const [user, setUser] = useState<{ id: string; email: string; name: string } | null>(null);
  const [expenses, setExpenses] = useState<Expense[]>([]);
  const [loading, setLoading] = useState(true);
  const [showForm, setShowForm] = useState(false);
  const [currentView, setCurrentView] = useState<'expenses' | 'analytics'>('expenses');

  // Form state
  const [formData, setFormData] = useState({
    amount: '',
    category: 'Food',
    description: '',
    date: new Date().toISOString().split('T')[0],
  });
  const [receipt, setReceipt] = useState<File | null>(null);
  const [formError, setFormError] = useState('');
  const [uploading, setUploading] = useState(false);

  // Filter state
  const [filters, setFilters] = useState<FilterState>({
    startDate: '',
    endDate: '',
    categories: [],
    minAmount: '',
    maxAmount: '',
  });
  const [activeFilters, setActiveFilters] = useState<FilterState>({
    startDate: '',
    endDate: '',
    categories: [],
    minAmount: '',
    maxAmount: '',
  });

  // Pagination state
  const [pagination, setPagination] = useState<PaginationState>({
    page: 1,
    limit: 20,
    totalCount: 0,
    totalPages: 0,
    hasNextPage: false,
    hasPreviousPage: false,
  });

  useEffect(() => {
    if (!isAuthenticated()) {
      router.push('/signin');
      return;
    }

    const userInfo = getUserInfo();
    setUser(userInfo);
    fetchExpenses();
  }, [router, activeFilters, pagination.page]);

  const fetchExpenses = async () => {
    try {
      setLoading(true);

      // Build query params
      const params = new URLSearchParams();
      params.append('page', pagination.page.toString());
      params.append('limit', pagination.limit.toString());

      if (activeFilters.startDate) params.append('startDate', activeFilters.startDate);
      if (activeFilters.endDate) params.append('endDate', activeFilters.endDate);
      if (activeFilters.categories.length > 0) {
        params.append('categories', activeFilters.categories.join(','));
      }
      if (activeFilters.minAmount) params.append('minAmount', activeFilters.minAmount);
      if (activeFilters.maxAmount) params.append('maxAmount', activeFilters.maxAmount);

      const response = await authenticatedFetch(`/api/expenses?${params.toString()}`);

      if (!response.ok) {
        throw new Error('Failed to fetch expenses');
      }

      const data = await response.json();
      setExpenses(data.expenses);
      setPagination(data.pagination);
    } catch (error) {
      console.error('Error fetching expenses:', error);
    } finally {
      setLoading(false);
    }
  };

  const handleReceiptChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];

    if (!file) {
      setReceipt(null);
      return;
    }

    const validTypes = ['image/png', 'image/jpeg', 'image/jpg', 'image/gif'];
    if (!validTypes.includes(file.type)) {
      setFormError('Please upload a valid image file (PNG, JPG, GIF)');
      return;
    }

    if (file.size > 5 * 1024 * 1024) {
      setFormError('File size must be less than 5MB');
      return;
    }

    setFormError('');
    setReceipt(file);
  };

  const uploadReceipt = async (file: File): Promise<string> => {
    const uploadFormData = new FormData();
    uploadFormData.append('receipt', file);

    const response = await authenticatedFetch('/api/upload-receipt', {
      method: 'POST',
      body: uploadFormData,
    });

    if (!response.ok) {
      const data = await response.json();
      throw new Error(data.error || 'Failed to upload receipt');
    }

    const data = await response.json();
    return data.url;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setFormError('');
    setUploading(true);

    try {
      let receiptUrl = null;
      if (receipt) {
        receiptUrl = await uploadReceipt(receipt);
      }

      const response = await authenticatedFetch('/api/expenses', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          amount: parseFloat(formData.amount),
          category: formData.category,
          description: formData.description,
          date: new Date(formData.date).toISOString(),
          receiptUrl: receiptUrl,
        }),
      });

      if (!response.ok) {
        const data = await response.json();
        setFormError(data.error || 'Failed to create expense');
        setUploading(false);
        return;
      }

      // Success! Reset form and refresh
      setFormData({
        amount: '',
        category: 'Food',
        description: '',
        date: new Date().toISOString().split('T')[0],
      });
      setReceipt(null);
      setShowForm(false);
      setUploading(false);

      // Reset to page 1 and refresh
      setPagination({ ...pagination, page: 1 });
      fetchExpenses();
    } catch (error: any) {
      setFormError(error.message || 'An unexpected error occurred');
      setUploading(false);
    }
  };

  const handleDelete = async (expenseId: string) => {
    if (!confirm('Are you sure you want to delete this expense?')) {
      return;
    }

    try {
      const response = await authenticatedFetch(`/api/expenses/${expenseId}`, {
        method: 'DELETE',
      });

      if (!response.ok) {
        throw new Error('Failed to delete expense');
      }

      fetchExpenses();
    } catch (error) {
      console.error('Error deleting expense:', error);
      alert('Failed to delete expense');
    }
  };

  const handleFilterChange = (newFilters: FilterState) => {
    setActiveFilters(newFilters);
    setPagination({ ...pagination, page: 1 }); // Reset to page 1 when filters change
  };

  const handleResetFilters = () => {
    setActiveFilters({
      startDate: '',
      endDate: '',
      categories: [],
      minAmount: '',
      maxAmount: '',
    });
    setPagination({ ...pagination, page: 1 });
  };

  const handlePreviousPage = () => {
    if (pagination.hasPreviousPage) {
      setPagination({ ...pagination, page: pagination.page - 1 });
    }
  };

  const handleNextPage = () => {
    if (pagination.hasNextPage) {
      setPagination({ ...pagination, page: pagination.page + 1 });
    }
  };

  if (loading && expenses.length === 0) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-gray-600">Loading...</div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <main className="max-w-7xl mx-auto px-4 py-8">
        {/* Header */}
        <div className="mb-6">
          <h2 className="text-2xl font-bold text-gray-900">Dashboard</h2>
          {user && (
            <p className="text-gray-600 mt-1">Welcome back, {user.name}!</p>
          )}
        </div>

        {/* View Toggle */}
        <div className="mb-6 flex gap-2">
          <button
            onClick={() => setCurrentView('expenses')}
            className={`px-4 py-2 font-medium rounded-md transition ${
              currentView === 'expenses'
                ? 'bg-blue-600 text-white'
                : 'bg-white text-gray-700 hover:bg-gray-100'
            }`}
          >
            Expenses
          </button>
          <button
            onClick={() => setCurrentView('analytics')}
            className={`px-4 py-2 font-medium rounded-md transition ${
              currentView === 'analytics'
                ? 'bg-blue-600 text-white'
                : 'bg-white text-gray-700 hover:bg-gray-100'
            }`}
          >
            Analytics
          </button>
        </div>

        {/* Conditional Rendering Based on View */}
        {currentView === 'expenses' ? (
          <>
            {/* Add Expense Button */}
            <div className="mb-6">
              <button
                onClick={() => setShowForm(!showForm)}
                className="px-4 py-2 bg-blue-600 text-white font-medium rounded-md hover:bg-blue-700 transition"
              >
                {showForm ? 'Cancel' : '+ Add Expense'}
              </button>
            </div>

            {/* Add Expense Form */}
            {showForm && (
              <div className="bg-white rounded-lg shadow p-6 mb-6">
                <h3 className="text-lg font-semibold text-gray-900 mb-4">New Expense</h3>

                {formError && (
                  <div className="mb-4 p-3 bg-red-50 border border-red-200 rounded-md">
                    <p className="text-sm text-red-800">{formError}</p>
                  </div>
                )}

                <form onSubmit={handleSubmit} className="space-y-4">
                  <div>
                    <label htmlFor="amount" className="block text-sm font-medium text-gray-700 mb-1">
                      Amount *
                    </label>
                    <input
                      type="number"
                      id="amount"
                      step="0.01"
                      min="0"
                      required
                      className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                      placeholder="0.00"
                      value={formData.amount}
                      onChange={(e) => setFormData({ ...formData, amount: e.target.value })}
                    />
                  </div>

                  <div>
                    <label htmlFor="category" className="block text-sm font-medium text-gray-700 mb-1">
                      Category *
                    </label>
                    <select
                      id="category"
                      required
                      className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                      value={formData.category}
                      onChange={(e) => setFormData({ ...formData, category: e.target.value })}
                    >
                      <option value="Food">Food</option>
                      <option value="Transportation">Transportation</option>
                      <option value="Entertainment">Entertainment</option>
                      <option value="Shopping">Shopping</option>
                      <option value="Healthcare">Healthcare</option>
                      <option value="Utilities">Utilities</option>
                      <option value="Other">Other</option>
                    </select>
                  </div>

                  <div>
                    <label htmlFor="description" className="block text-sm font-medium text-gray-700 mb-1">
                      Description
                    </label>
                    <input
                      type="text"
                      id="description"
                      className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                      placeholder="e.g., Lunch with team"
                      value={formData.description}
                      onChange={(e) => setFormData({ ...formData, description: e.target.value })}
                    />
                  </div>

                  <div>
                    <label htmlFor="date" className="block text-sm font-medium text-gray-700 mb-1">
                      Date *
                    </label>
                    <input
                      type="date"
                      id="date"
                      required
                      className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                      value={formData.date}
                      onChange={(e) => setFormData({ ...formData, date: e.target.value })}
                    />
                  </div>

                  <div>
                    <label htmlFor="receipt-input" className="block text-sm font-medium text-gray-700 mb-1.5">
                      Receipt (Optional)
                    </label>
                    <input
                      type="file"
                      id="receipt-input"
                      accept="image/*"
                      onChange={handleReceiptChange}
                      disabled={uploading}
                      className="block w-full text-sm text-gray-900 border border-gray-300 rounded-lg cursor-pointer bg-gray-50 focus:outline-none"
                    />
                    {receipt && (
                      <p className="mt-2 text-sm text-gray-600">
                        Selected: <span className="font-medium">{receipt.name}</span>
                        {' '}({(receipt.size / 1024).toFixed(2)} KB)
                      </p>
                    )}
                    <p className="mt-1 text-xs text-gray-500">PNG, JPG, GIF up to 5MB</p>
                  </div>

                  <div className="flex space-x-3">
                    <button
                      type="submit"
                      disabled={uploading}
                      className={`px-4 py-2 font-medium rounded-md transition ${
                        uploading
                          ? 'bg-gray-300 cursor-not-allowed text-gray-600'
                          : 'bg-green-600 text-white hover:bg-green-700'
                      }`}
                    >
                      {uploading ? 'Uploading Receipt...' : 'Add Expense'}
                    </button>
                    <button
                      type="button"
                      onClick={() => {
                        setShowForm(false);
                        setReceipt(null);
                        setFormError('');
                      }}
                      disabled={uploading}
                      className="px-4 py-2 bg-gray-200 text-gray-700 font-medium rounded-md hover:bg-gray-300 transition disabled:opacity-50"
                    >
                      Cancel
                    </button>
                  </div>
                </form>
              </div>
            )}

            {/* Filter Panel */}
            <FilterPanel
              onFilterChange={handleFilterChange}
              onReset={handleResetFilters}
            />

            {/* Expenses List Header */}
            <div className="mb-4 flex justify-between items-center">
              <div>
                <h3 className="text-xl font-semibold text-gray-900">Your Expenses</h3>
                <p className="text-sm text-gray-600 mt-1">
                  Showing {expenses.length} of {pagination.totalCount} expense{pagination.totalCount !== 1 ? 's' : ''}
                </p>
              </div>
            </div>

            {/* Expenses List */}
            {expenses.length === 0 ? (
              <div className="bg-white rounded-lg shadow p-8 text-center">
                <p className="text-gray-600">
                  {activeFilters.startDate || activeFilters.endDate || activeFilters.categories.length > 0
                    ? 'No expenses match your filters.'
                    : 'No expenses yet. Start tracking your spending!'}
                </p>
              </div>
            ) : (
              <div className="bg-white rounded-lg shadow overflow-hidden mb-6">
                {expenses.map((expense) => (
                  <div
                    key={expense.id}
                    className="p-4 border-b last:border-b-0 hover:bg-gray-50 transition"
                  >
                    <div className="flex justify-between items-start">
                      <div className="flex-1">
                        <p className="font-semibold text-gray-900">{expense.category}</p>
                        {expense.description && (
                          <p className="text-sm text-gray-600">{expense.description}</p>
                        )}
                        <p className="text-xs text-gray-400 mt-1">
                          {new Date(expense.date).toLocaleDateString()}
                        </p>
                      </div>
                      <div className="flex items-center space-x-4">
                        <p className="text-lg font-bold text-green-600">
                          ${parseFloat(expense.amount).toFixed(2)}
                        </p>
                        <button
                          onClick={() => handleDelete(expense.id)}
                          className="px-3 py-1 bg-red-100 text-red-700 text-sm font-medium rounded hover:bg-red-200 transition"
                        >
                          Delete
                        </button>
                      </div>
                    </div>

                    {expense.receiptUrl && (
                      <div className="mt-3 border-t border-gray-100 pt-3">
                        <div className="flex items-center gap-3">
                         <a
                            href={expense.receiptUrl}
                            target="_blank"
                            rel="noopener noreferrer"
                            className="flex items-center gap-2 text-sm text-blue-600 hover:text-blue-800 hover:underline"
                          >
                            <svg
                              className="w-4 h-4"
                              fill="none"
                              stroke="currentColor"
                              viewBox="0 0 24 24"
                            >
                              <path
                                strokeLinecap="round"
                                strokeLinejoin="round"
                                strokeWidth={2}
                                d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"
                              />
                              <path
                                strokeLinecap="round"
                                strokeLinejoin="round"
                                strokeWidth={2}
                                d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"
                              />
                            </svg>
                            <span>View Receipt</span>
                          </a>
                          <span className="text-xs text-gray-500">• Attached</span>
                        </div>
                      </div>
                    )}
                  </div>
                ))}
              </div>
            )}

            {/* Pagination Controls */}
            {pagination.totalPages > 1 && (
              <div className="flex items-center justify-between bg-white rounded-lg shadow p-4">
                <button
                  onClick={handlePreviousPage}
                  disabled={!pagination.hasPreviousPage}
                  className={`px-4 py-2 font-medium rounded-md transition ${
                    pagination.hasPreviousPage
                      ? 'bg-blue-600 text-white hover:bg-blue-700'
                      : 'bg-gray-200 text-gray-400 cursor-not-allowed'
                  }`}
                >
                  ← Previous
                </button>

                <span className="text-sm text-gray-600">
                  Page {pagination.page} of {pagination.totalPages}
                </span>

                <button
                  onClick={handleNextPage}
                  disabled={!pagination.hasNextPage}
                  className={`px-4 py-2 font-medium rounded-md transition ${
                    pagination.hasNextPage
                      ? 'bg-blue-600 text-white hover:bg-blue-700'
                      : 'bg-gray-200 text-gray-400 cursor-not-allowed'
                  }`}
                >
                  Next →
                </button>
              </div>
            )}
          </>
        ) : (
          /* Analytics View */
          <Analytics
            filters={{
              startDate: activeFilters.startDate,
              endDate: activeFilters.endDate,
            }}
          />
        )}
      </main>
    </div>
  );
}
```

---

Congratulations! You've Built a Production-Ready Application

Over the past 10 weeks, you've transformed from learning basic React components to a complete, secure, full-stack application. Your Expense Tracker isn't just a class project, it's a demonstration of professional software engineering skills that employers actively seek.

#### What You've Accomplished

**Technical Mastery:**

- Built a secure authentication system using industry-standard JWT tokens and Auth0
- Designed and implemented a normalized relational database with proper foreign keys and data integrity
- Written complex SQL queries with filtering, aggregations, and optimizations that handle real-world scale
- Created a responsive, accessible user interface that works seamlessly across devices
- Implemented RESTful APIs with proper error handling, validation, and security patterns
