# Week 6: Application Design, System Architecture & Next.js Migration

### Learning Objectives

By the end of this session, you will be able to:

* Define clear MVP scope using 5-7 prioritized user stories
* Create wireframes showing layout and component placement
* Design component hierarchy diagrams with state ownership
* Document data flow for core features based on React state management patterns
* Map data flow for core features using React patterns
* Create a Next.js project with App Router
* Distinguish between Server and Client Components
* Implement file-based routing for multiple pages
* Migrate React components from Vite to Next.js
* Use the `'use client'` directive appropriately
* Build API routes for backend functionality

***

### Lecture Overview: Application Design Fundamentals

**Why Design Before Coding?**

Developers at companies like Airbnb, Stripe, and Figma spend 30-50% of their time designing before writing code. This isn't wasted time, it's the difference between building the right thing efficiently and rebuilding the wrong thing three times.

Today you'll learn to think like a system architect, not just a coder. You'll translate your team's vision into concrete, buildable plans that prevent confusion, reduce rework, and enable confident parallel development.

**Design-First Development:**

* *MVP Thinking*: Identify core features that solve the problem vs. nice-to-haves
* *Wireframing*: Sketch UI layout and component structure before styling
* *Component Architecture*: Plan React component trees and data flow patterns
* *Documentation*: Create shared design documents that guide implementation

***

### Section 1: MVP Scoping & User Stories

#### The Why

Every successful product starts with a clear problem and a focused solution. MVP (Minimum Viable Product) thinking prevents scope creep, the silent killer of student projects and startup companies alike. User stories translate features into human needs, ensuring you build what users actually want, not what you think looks cool.

When Airbnb launched, their MVP was simple: post a listing, browse listings, book a stay. No reviews, no messaging, no professional photography. They validated the core idea first, then iterated. You'll do the same.

#### Tasks:

* Define clear problem statement for your team project
* Write 5-7 user stories following industry-standard format

***

#### <kbd>`Step 1: Understanding MVP Scope`</kbd>

**What is an MVP?**

An MVP is the **smallest version** of your product that solves the core problem. It's not about building everything, it's about building the right things first.

**Expense Tracker MVP Example:**

```
PROBLEM: People need a simple way to track spending and understand where their money goes.

MUST HAVE (MVP):
- Add an expense (amount, category, description, date)
- View all expenses in a list
- See total amount spent
- Delete an expense

NICE TO HAVE (Post-MVP):
- Edit existing expenses
- Filter expenses by category
- Date range filtering
- Charts and visualizations
- Budget limits with alerts
- Receipt photo uploads
```

**Why This Matters:**

Notice what's NOT in the MVP: **editing**, **filtering**, **charts**, **budgets**. These are valuable features, but they're not essential to solving the core problem. Professional teams ship MVPs quickly to validate their ideas, then iterate based on user feedback.

***

#### <kbd>`Step 2: Writing User Stories`</kbd>

**User Story Format:**

Professional teams use this template:

```
As a [user type],
I want to [action],
So that [benefit/reason].
```

**Why This Format?**

* **"As a \[user]"** → Focuses on WHO you're building for
* **"I want to \[action]"** → Describes WHAT they need
* **"So that \[benefit]"** → Explains WHY it matters (the value)

**Expense Tracker User Story Examples:**

**1. Add Expense**

```
As a user,
I want to add an expense with amount, category, description, and date,
So that I can track all my spending in one place.
```

**2. View Expenses**

```
As a user,
I want to see all my expenses in a list ordered by date,
So that I can review my recent spending history.
```

**3. See Total**

```
As a user,
I want to see my total spending amount,
So that I know how much money I've spent overall.
```

**4. Delete Expense**

```
As a user,
I want to delete an expense,
So that I can remove mistakes or test entries.
```

**Success Check:**

* [ ] Problem statement clearly defines the issue you're solving
* [ ] MVP features are prioritized and focused (3-5 core features)
* [ ] All user stories follow "As a / I want / So that" format
* [ ] Each story explains user value (the "so that" part)
* [ ] Stories cover Create, Read, and Delete operations at minimum

***

### Section 2: Wireframing Your Application

#### The Why

Wireframes are the blueprint for your UI. They let you explore different layouts in minutes instead of hours of coding. Professional designers sketch 5-10 wireframes before picking one. This rapid iteration saves massive amounts of development time and prevents the "we need to rebuild this" conversations that kill team morale.

Wireframes answer critical questions:&#x20;

* Where does data entry happen?&#x20;
* How do users navigate?&#x20;
* What's most important on the screen?&#x20;

Answer these questions with paper before you answer them with code.

#### Tasks:

* Create low-fidelity wireframes for 2-3 main screens
* Label all components and interactive elements
* Show user flow between screens

***

#### <kbd>`Step 1: What is a Wireframe?`</kbd>

**Definition:**

A wireframe is a **low-fidelity sketch** of your user interface. It shows WHAT goes WHERE, but not colors, fonts, or detailed styling.

**Wireframe vs. Mockup vs. Prototype:**

```
Wireframe 
└─ Low fidelity, structure only
└─ Tools: Paper, Excalidraw, whiteboard
└─ Focus: Layout, component placement, user flow
└─ Time: 10-30 minutes per screen

Mockup 
└─ High fidelity with colors, fonts, images
└─ Tools: Figma, Adobe XD
└─ Focus: Visual design, branding

Prototype 
└─ Interactive, clickable design
└─ Tools: Figma, InVision
└─ Focus: User testing, flow validation
```

**Expense Tracker Wireframe Example:**

<img src="https://533888549-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FGPJOOJKjVSLlaBj7Qnd4%2Fuploads%2FKrx4mbehp27lCnKTTM7G%2Ffile.excalidraw.svg?alt=media&#x26;token=a9bc4609-626d-400f-a7e1-245395abfb1d" alt="" class="gitbook-drawing">

**Key Elements:**

* **Boxes** represent components
* **Labels** show what content goes where
* **\[Brackets]** indicate input fields
* **Buttons** are clearly marked
* **No colors or styling** — just structure

***

#### <kbd>`Step 2: Wireframing Principles`</kbd>

**DO:**

* Use simple shapes (rectangles, circles, lines)
* Label every component clearly
* Show component groupings and hierarchy
* Indicate all interactive elements (buttons, inputs, links)
* Sketch multiple screens/views
* Use arrows to show user flow

**DON'T:**

* Worry about colors, fonts, or styling
* Spend time on perfect alignment or spacing
* Add detailed visual design
* Make it pixel-perfect
* Get stuck on one screen for more than 15 minutes

**Tools You Can Use:**

* **Paper + Pencil** (fastest, most flexible)
* **Excalidraw\.com** (free, browser-based, collaborative)
* **Figma** (free account, more features)
* **Whiteboard + Phone camera** (great for teams in person)

**Success Check:**

* [ ] Wireframes show clear layout and component placement
* [ ] All interactive elements are labeled (buttons, inputs, links)
* [ ] Components are grouped logically
* [ ] User flow between screens is documented

***

### Section 3: Component Architecture & Data Flow

#### The Why

React applications are component trees. Understanding this hierarchy is fundamental to building maintainable applications. The question "*where should state live?*" causes more confusion and bugs than any other architectural decision. Master this concept now, and you'll confidently design any React application.

Professional developers sketch component trees **BEFORE** writing `import React`. They plan which components own state, how data flows down via props, and how events bubble up via callbacks. This planning prevents the "*big ball of state*" anti-pattern that makes apps impossible to debug.

#### Tasks:

* Design component hierarchy for your team project
* Map parent-child relationships and prop flow
* Document data flow for 1-2 core features
* Identify which components own state

***

#### <kbd>`Step 1: Understanding Component Hierarchy`</kbd>

**React as a Component Tree:**

Every React application is a tree of components with:

* **Root component** (App) at the top
* **Parent components** that contain children
* **Child components** that receive props
* **Leaf components** at the bottom (no children)

**Expense Tracker Component Tree:**

```
App (root - owns expenses state)
├── Header
├── ExpenseSummary (props: totalAmount, expenseCount)
├── ExpenseForm (props: onSubmit callback)
└── ExpenseList (props: expenses array, onDeleteExpense callback)
    └── ExpenseCard (props: expense object, onDelete callback)
```

**How This Maps to Code:**

Looking at the updated `App.tsx`:

```typescript
function App() {
  // STATE lives in App - single source of truth
    const [expenses, setExpenses] = useState<Expense[]>([
    {
      id: 1,
      description: "Lunch at downtown cafe",
      amount: 12.50,
      category: "Food",
      date: "2024-01-15"
    },
    {
      id: 2,
      description: "Monthly bus pass",
      amount: 95.00,
      category: "Transportation", 
      date: "2024-01-14"
    },
    {
      id: 3,
      description: "Movie tickets",
      amount: 25.00,
      category: "Entertainment", 
      date: "2024-01-13"
    }
  ]);
  
    // EVENT HANDLERS - modify state
  const handleAddExpense = (data: Omit<Expense, 'id'>) => {
    setExpenses(prev => [...prev, { ...data, id: Date.now() }]);
  };
  
  const handleDeleteExpense = (id: number) => {
    setExpenses(prev => prev.filter(exp => exp.id !== id));
  };
  
  // DERIVED state - calculated, not stored
  const totalAmount = expenses.reduce((sum, exp) => sum + exp.amount, 0);
  
  return (
    <div className="min-h-screen bg-gray-50">
      <div className="max-w-4xl mx-auto p-5">
        {/* PASS DATA & FUNCTIONS DOWN as props */}
        <Header 
          title="Expense Tracker" 
          subtitle="Manage your spending with confidence" 
        />
        
        <main className="space-y-6">
          <ExpenseSummary 
            totalAmount={totalAmount}
            expenseCount={expenses.length}
            period="This Month"
          />
          
          <ExpenseForm onSubmit={handleAddExpense} />
          
          <ExpenseList 
            expenses={expenses} 
            onDeleteExpense={handleDeleteExpense} 
          />
        </main>
      </div>
    </div>
  );
}
```

**Key Observations:**

1. App owns the state (`expenses` array)
2. App calculates derived values (`totalAmount`)
3. App defines event handlers (`handleAddExpense`, `handleDeleteExpense`)
4. Children receive props (data flows down)
5. Children call callbacks (events bubble up)

***

#### `Step 2: The Fundamental Pattern - Props Down, Events Up`

**Unidirectional Data Flow:**

<img src="https://533888549-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FGPJOOJKjVSLlaBj7Qnd4%2Fuploads%2Fc2nwIncv18SHJEDdOlvq%2Ffile.excalidraw.svg?alt=media&#x26;token=fe772000-d575-4966-b845-8f1fbbd1fb8b" alt="" class="gitbook-drawing">

**Why This Matters:**

* **Props flow DOWN:** Parent components pass data to children
* **Events flow UP:** Children call callback functions to notify parents
* **State lives HIGH:** In the parent that needs to share data between children
* **Single source of truth:** Each piece of data has one owner

**Common Question: Where Should State Live?**

**Rule of Thumb:** State should live in the lowest common ancestor of all components that need it.

**Example:**

* If only `ExpenseForm` needs form data → state in `ExpenseForm`
* If both `ExpenseList` and `ExpenseSummary` need expenses → state in `App`
* If siblings need to share data → lift state to common parent

***

#### <kbd>`Step 3: Mapping Data Flow`</kbd>

**Example: Adding an Expense**

Let's trace what happens when a user adds an expense:

```
STEP 1: USER ACTION
└─ User fills form: amount=$25, category="Food", description="Lunch"
└─ User clicks "Add Expense" button

STEP 2: ExpenseForm Component
└─ Captures form data from controlled inputs (useState locally)
└─ Validates data (all fields filled, amount is number)
└─ Calls onSubmit(formData) ← prop from App

STEP 3: App Component (handleAddExpense)
└─ Receives form data: { amount: 25, category: "Food", description: "Lunch", date: "2025-01-15" }
└─ Creates new expense with ID: { id: Date.now(), ...formData }
└─ Updates state: setExpenses(prev => [...prev, newExpense])

STEP 4: React Re-Renders
└─ App re-renders with new expenses array
└─ Recalculates totalAmount automatically
└─ Passes updated data DOWN to children

STEP 5: ExpenseList Component
└─ Receives updated expenses array as prop
└─ Maps over array
└─ Creates ExpenseCard for each expense including new one

STEP 6: ExpenseSummary Component
└─ Receives updated totalAmount and expenseCount
└─ Displays new values

RESULT: New expense appears in list, total updates
```

**Success Check:**

* [ ] Component tree shows 3-4 levels (not too flat/deep)
* [ ] State ownership is clearly documented
* [ ] Props flow is mapped (what data goes where)
* [ ] &#x20;Event handlers are identified (how children modify parent state)
* [ ] Derived state is calculated, not stored

***

### Section 4: Next.js Introduction & Migration

#### The Why

You've been building React applications with Vite. Now it's time to level up to Next.js, the production-ready framework used by Netflix, TikTok, Twitch, and thousands of companies worldwide.

Next.js isn't a different language, it's React with superpowers. Everything you know about components, props, state, and hooks still applies. Next.js adds:

* Automatic routing based on your file structure (no React Router configuration)
* Built-in API routes for backend functionality (no separate Express server)
* Server-side rendering for faster page loads and better SEO
* Automatic optimizations that would take weeks to configure manually

Professional developers choose Next.js because it solves production problems: performance, SEO, deployment complexity, and full-stack architecture. Today, you'll migrate your Expense Tracker from Vite to Next.js, experiencing the exact workflow teams use when modernizing their applications.

**Tasks:**

* Create a Next.js project with App Router
* Understand Server vs Client Components
* Implement file-based routing
* Migrate React components from Vite to Next.js
* Build API routes for backend functionality

***

#### <kbd>`Step 1: Understanding Next.js vs Vite`</kbd>

**What is Next.js?**

Next.js is a React framework for building production applications. It's built on top of React, adding structure, conventions, and powerful features while keeping all the React knowledge you already have.

**Key Insight:** Vite taught you React. Next.js teaches you production full-stack development.

**Project Structure Comparison:**

```
expense-tracker/
├── src/
│   ├── components/
│   │   ├── ExpenseCard/
│   │   │   ├── ExpenseCard.tsx
│   │   ├── ExpenseForm/
│   │   ├── ExpenseList/
│   │   └── App.tsx
│   ├── main.tsx         ← Entry point
│   └── index.html
├── package.json
└── vite.config.ts
```

**Next.js Project (What You'll Build):**

```
expense-tracker-next/
├── app/                          ← This folder IS your router!
│   ├── page.tsx                  ← Home page (/)
│   ├── layout.tsx                ← Shared layout (wraps all pages)
│   ├── globals.css               ← Global styles
│   ├── expenses/
│   │   ├── page.tsx              ← /expenses route (automatic!)
│   │   └── [id]/
│   │       └── page.tsx          ← /expenses/123 (dynamic route)
│   └── api/
│       └── expenses/
│           ├── route.ts          ← GET, POST /api/expenses
│           └── [id]/
│               └── route.ts      ← GET, PUT, DELETE /api/expenses/123
├── components/                   ← Your migrated components
│   ├── ExpenseCard/
│   │   └── ExpenseCard.tsx
│   ├── ExpenseForm/
│   │   └── ExpenseForm.tsx
│   └── ExpenseList/
│       └── ExpenseList.tsx
├── public/                       ← Static assets
├── next.config.ts
├── tailwind.config.ts            ← Already configured!
└── tsconfig.json
```

**Critical Differences:**

1. **`app/` folder IS your router** - No React Router setup
2. **File-based routing** - Create file → automatic URL
3. **API routes** - Backend in same project
4. **Zero configuration** - Tailwind, TypeScript, ESLint ready

***

#### <kbd>`Step 2: Server Components vs Client Components`</kbd>

**The Biggest Mental Shift:**

In Vite, all components run in the browser. In Next.js, components are **Server Components by default.** Meaning that they render on the server, send HTML to the browser, and include no JavaScript unless needed.

For interactivity (state, effects, event handlers), you explicitly opt into **Client Components** by adding `'use client'` at the top of your file.

**Decision Tree:**

```
Does your component need...

├─ useState or useReducer? → ADD 'use client'
├─ useEffect? → ADD 'use client'
├─ Event handlers (onClick, onChange, onSubmit)? → ADD 'use client'
├─ Browser APIs (window, document, localStorage)? → ADD 'use client'
│
├─ Just display data from props? → Server Component (default)
└─ Fetch data without interaction? → Server Component (default)
```

Code Examples:

```typescript
// Code 1: Server Component (default) - CAN'T use hooks or event handlers
export default function ExpenseCard({ expense }) {
  const [highlighted, setHighlighted] = useState(false) // ERROR: useState not allowed!
  
  return (
    <div onClick={() => setHighlighted(!highlighted)}> {/* ERROR: onClick not allowed! */}
      {expense.description} - ${expense.amount}
    </div>
  )
}

// Code 2: Client Component - CAN use hooks and event handlers
'use client'  // Add this as FIRST line!

import { useState } from 'react'

export default function ExpenseCard({ expense }) {
  const [highlighted, setHighlighted] = useState(false) // Works!
  
  return (
    <div onClick={() => setHighlighted(!highlighted)}> {/* Works! */}
      {expense.description} - ${expense.amount}
    </div>
  )
}
```

**For the Expense Tracker, Which Components Need `'use client'`?**

```
NEEDS 'use client':
├─ ExpenseForm (uses useState for form data, onChange handlers)
├─ ExpenseCard (has onClick for delete button)
├─ ExpenseList (use useState for filtering)
└─ Any page using useState/useEffect

DOESN'T NEED 'use client':
├─ Header (just displays navigation links)
├─ ExpenseSummary (just displays calculated totals)
└─ Layout (just wraps pages)
```

**Rule of Thumb:** Start with Server Components (default). Only add `'use client'` when you get an error about hooks or need interactivity.

**Why This Matters:**

* **Server Components** = Smaller bundle size, faster page loads, better SEO
* **Client Components** = Interactive features, browser APIs, real-time updates
* **Mix both** = Fast initial load + rich interactivity where needed

***

#### <kbd>`Step 3: Creating Your Next.js Project`</kbd>

**Installation Steps:**

**1. Create Next.js Project:**

```bash
# In your project folder (expense-tracker), create Next.js app (this takes 1-2 minutes)
npx create-next-app@latest expense-tracker-next
```

**2. Answer Installation Prompts:**

```
Would you like to use TypeScript? … Yes
Would you like to use ESLint? … Yes
Would you like to use Tailwind CSS? … Yes
Would you like to use `src/` directory? … No
Would you like to use App Router? (recommended) … Yes  ← IMPORTANT!
Would you like to use TurboPack? (recommended) … Yes
Would you like to customize the default import alias (@/*)? … No
```

**3. Start Development Server:**

```bash
cd expense-tracker-next
npm run dev
```

**What Just Happened?**

* Next.js installed with **App Router** (modern approach, recommended)
* TypeScript configured automatically (no tsconfig.json edits needed)
* Tailwind CSS set up (no manual configuration!)
* Added Turbopack - makes build and refreshes faster
* ESLint ready for code quality
* Development server running with Fast Refresh (instant updates)

***

#### <kbd>`Step 4: Understanding File-Based Routing`</kbd>

**The Core Concept:**

In Next.js, your file structure creates your routes automatically. No React Router, no configuration, no route definitions.

**The Rule:**

```
Any page.tsx file inside the app/ folder becomes a route.
The folder name becomes the URL path.
```

**Routing Examples:**

<figure><img src="https://533888549-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FGPJOOJKjVSLlaBj7Qnd4%2Fuploads%2FVE2332eJrvXHQAvCS2kB%2FScreenshot%202025-10-08%20at%207.11.07%E2%80%AFPM.png?alt=media&#x26;token=e3320fcb-45c6-44c9-9553-c23464508dcc" alt=""><figcaption></figcaption></figure>

**Dynamic Routes:**

* `[id]` in square brackets = dynamic parameter
* Matches any value: `/expenses/1`, `/expenses/999`, `/expenses/abc`
* Access via `params.id` in component

**Key Files:**

**`page.tsx`** - Creates a route

```tsx
// app/expenses/page.tsx creates /expenses URL
export default function ExpensesPage() {
  return <div>Expenses List</div>
}
```

**`layout.tsx`** - Wraps pages (navigation, headers, footers)

```tsx
// app/layout.tsx wraps ALL pages
export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <nav>...</nav>  {/* Shows on every page */}
        {children}       {/* Page content goes here */}
      </body>
    </html>
  )
}
```

**`route.ts`** - API endpoint

```tsx
// app/api/expenses/route.ts creates /api/expenses endpoint
export async function GET() {
  return Response.json({ data: [] })
}
```

***

#### `Step 5: Creating Your First Pages`

**Task 1: Home Page**

Edit `app/page.tsx`:

```typescript
// app/page.tsx
import Link from 'next/link'

export default function Home() {
  return (
    <main className="min-h-screen p-8 bg-gray-50">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-4xl font-bold text-gray-900 mb-8">
          Expense Tracker
        </h1>
        
        <div className="bg-white rounded-lg p-6 shadow-md">
          <h2 className="text-2xl font-semibold mb-4">Welcome!</h2>
          <p className="text-gray-600 mb-4">
            Track your expenses with ease. Get started by viewing your expenses.
          </p>
          
          <Link 
            href="/expenses"
            className="inline-block bg-blue-500 text-white px-6 py-3 rounded-md hover:bg-blue-600 transition"
          >
            View Expenses
          </Link>
        </div>
      </div>
    </main>
  )
}
```

**Key Changes from Vite:**

* Import `Link` from `'next/link'` (not `'react-router-dom'`)
* Use `href` prop (not `to`)
* No `<BrowserRouter>` wrapper needed

**Test:** Save file, browser auto-refreshes, see your home page!

***

**Task 2: Expenses List Page**

Create folder and file within `expense-tracker-next`:

```bash
mkdir app/expenses
touch app/expenses/page.tsx
```

```typescript
// app/expenses/page.tsx
import Link from 'next/link'

export default function ExpensesPage() {
  return (
    <div className="min-h-screen p-8 bg-gray-50">
      <div className="max-w-4xl mx-auto">
        <div className="flex justify-between items-center mb-8">
          <h1 className="text-3xl font-bold text-gray-900">Your Expenses</h1>
          <Link 
            href="/expenses/new"
            className="bg-blue-500 text-white px-4 py-2 rounded-md hover:bg-blue-600"
          >
            Add Expense
          </Link>
        </div>
        
        <div className="bg-white rounded-lg p-6 shadow-md">
          <p className="text-gray-600">
            Your expenses will appear here. We'll connect this to data next.
          </p>
        </div>
        
        <Link href="/" className="inline-block mt-4 text-blue-500 hover:underline">
          ← Back to Home
        </Link>
      </div>
    </div>
  )
}
```

**Test:** Visit \[url][/expenses](http://localhost:3000/expenses) - see your page! No route configuration needed!

***

**Task 3: Shared Layout (Navigation)**

Edit `app/layout.tsx`:

```typescript
// app/layout.tsx
import type { Metadata } from 'next'
import Link from 'next/link'
import './globals.css'

export const metadata: Metadata = {
  title: 'Expense Tracker',
  description: 'Track your expenses with Next.js',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <nav className="bg-gradient-to-r from-blue-500 to-purple-600 text-white shadow-lg">
          <div className="max-w-4xl mx-auto px-8 py-4 flex items-center justify-between">
            <Link href="/" className="text-2xl font-bold hover:opacity-80 transition">
              Expense Tracker
            </Link>
            <div className="flex gap-4">
              <Link href="/" className="hover:underline">Home</Link>
              <Link href="/expenses" className="hover:underline">Expenses</Link>
            </div>
          </div>
        </nav>
        
        {children}
      </body>
    </html>
  )
}
```

**What is `layout.tsx`?**

* Wraps ALL pages in your application
* Perfect for navigation, headers, footers
* Persists across page changes (doesn't re-render)
* Can be nested (layouts within layouts)

**Test:** Navigation appears on every page automatically.

**Success Check:**

* [ ] Next.js project runs
* [ ] Home page displays with styled content
* [ ] Can navigate to `/expenses` page
* [ ] Navigation header appears on all pages
* [ ] No console errors in browser DevTools

***

#### `Step 6: Migrating Components from Vite to Next.js`

**Migration Checklist (Apply to Each Component):**

```
1. CREATE COMPONENT FOLDER
   └─ mkdir -p components/ComponentName

2. COPY COMPONENT FILE
   └─ Copy .tsx file from Vite project

3. ADD 'use client' IF NEEDED
   └─ Does it use useState, useEffect, or event handlers?
   └─ YES → Add 'use client' as first line
   └─ NO → Leave as Server Component

4. UPDATE IMPORTS (if any)
   └─ Link: from 'next/link'
   └─ useRouter: from 'next/navigation'

5. UPDATE NAVIGATION CODE (if any)
   └─ <Link to="..."> → <Link href="...">
   └─ navigate('/path') → router.push('/path')

6. TEST
   └─ Import in page file
   └─ Check browser for errors
   └─ Verify functionality works
```

**Example: Migrating ExpenseCard Component**

**Step 6.1: Create Component Folder**

```bash
mkdir -p components/ExpenseCard
```

**Step 6.2: Migrate the Component**

Create `components/ExpenseCard/ExpenseCard.tsx`:

```typescript
// components/ExpenseCard/ExpenseCard.tsx
'use client'  // NEW! Add this FIRST (component has onClick)

import React from 'react';
export type ExpenseCategory = 'Food' | 'Transportation' | 'Entertainment' | 'Other';
export type SortOption = 'date' | 'amount' | 'category';
export type FilterOption = 'All' | ExpenseCategory;

// TypeScript interface - SAME as Vite
export interface ExpenseCardProps {
  id: number;
  description: string;
  amount: number;
  category: ExpenseCategory;         
  date: string;
  onDelete?: (id: number) => void;    
  highlighted?: boolean;              
  showCategory?: boolean;            
}

// Component logic - IDENTICAL to Vite version!
const ExpenseCard: React.FC<ExpenseCardProps> = ({
  id,
  description,
  amount,
  category,
  date,
  highlighted = false,
  showCategory = true,
  onDelete
}) => {
  const formattedAmount = new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD'
  }).format(amount)
  
  const formattedDate = new Date(date).toLocaleDateString("en-US", {
    month: "short",
    day: "numeric",
    year: "numeric",
    timeZone: "UTC"  // Force UTC to prevent date shifting across timezones
  });
  
   const handleDelete = (e: React.MouseEvent) => {
    e.stopPropagation();
    if (onDelete) {
      onDelete(id);
    }
  };
  
  // JSX - IDENTICAL to Vite! Tailwind works the same.
  return (
    <article className={`
      bg-white rounded-lg p-4 mb-3 shadow-md
      hover:shadow-lg transition-all duration-200
      border-l-4 relative cursor-pointer
      ${highlighted ? 'border-l-orange-500 bg-orange-50' : 'border-l-blue-500'}
    `}>
      {/* Header: Category and Date */}
      <div className="flex justify-between items-center mb-2">
        {showCategory && (
          <span className="inline-block bg-blue-500 text-white px-2 py-1 rounded text-xs font-semibold uppercase">
            {category}
          </span>
        )}
        <time className="text-sm text-gray-500" dateTime={date}>
          {formattedDate}
        </time>
      </div>
      
      {/* Content: Description and Amount */}
      <div className="space-y-4">
        <h3 className="mb-2 text-base font-medium text-gray-900">{description}</h3>
        <p className="m-0 text-lg font-bold text-green-600">{formattedAmount}</p>
      </div>
        
        {onDelete && (
          <div className="flex justify-end pt-2 border-t border-gray-100">
            <button
              className="
                text-red-500 hover:text-white
                hover:bg-red-500
                border border-red-500
                rounded px-3 py-1
                text-sm font-medium
                transition-colors duration-200
                focus:outline-none focus:ring-2 focus:ring-red-400
              "
              onClick={handleDelete}
              aria-label="Delete expense"
            >
              Delete
            </button>
          </div>
        )}
    </article>
  )
}

export default ExpenseCard
```

**What Changed from Vite:**

1. Added `'use client'` at the very top (component has onClick)
2. Everything else is IDENTICAL
   * Same TypeScript interfaces
   * Same component logic
   * Same JSX
   * Same Tailwind classes

**Key Insight:** Migration is mostly copy-paste + `'use client'` when needed!

***

**Step 6.3: Use the Migrated Component**

Update `app/expenses/page.tsx`:

```typescript
// app/expenses/page.tsx
'use client'  // Need 'use client' because page uses useState

import { useState } from 'react'
import Link from 'next/link'
import ExpenseCard from '@/components/ExpenseCard/ExpenseCard'
import type { ExpenseCategory } from '@/components/ExpenseCard/ExpenseCard';

interface Expense {
  id: number;
  description: string;
  amount: number;
  category: ExpenseCategory;
  date: string;
}

export default function ExpensesPage() {
    // State management - SAME as Vite!
    const [expenses, setExpenses] = useState<Expense[]>([
        {
        id: 1,
        description: "Lunch at downtown cafe",
        amount: 12.50,
        category: "Food",
        date: "2024-01-15"
        },
        {
        id: 2,
        description: "Monthly bus pass",
        amount: 95.00,
        category: "Transportation", 
        date: "2024-01-14"
        },
        {
        id: 3,
        description: "Movie tickets",
        amount: 25.00,
        category: "Entertainment", 
        date: "2024-01-13"
        }
    ]);

    const handleAddExpense = (expenseData: Omit<Expense, 'id'>): void => {
        const newExpense: Expense = {
        ...expenseData,
        id: Date.now()
        };
        setExpenses(prev => [...prev, newExpense]);
    };

    const handleDeleteExpense = (id: number): void => {
        setExpenses(prev => prev.filter(expense => expense.id !== id));
    };

    const totalAmount = expenses.reduce((sum, expense) => sum + expense.amount, 0);

  return (
    <div className="min-h-screen p-8 bg-gray-50">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-3xl font-bold text-gray-900 mb-4">Your Expenses</h1>

          {/* Summary Card */}
          <div className="bg-white rounded-lg p-4 shadow-sm mb-6">
            <p className="text-gray-700">
              Total: <span className="text-2xl font-bold text-green-600">
                ${totalAmount.toFixed(2)}
              </span>
              <span className="text-sm text-gray-500 ml-2">
                ({expenses.length} expenses)
              </span>
            </p>
          </div>
                
          {/* Expense Cards */}
          <div className="space-y-3">
            {expenses.length === 0 ? (
              <p className="text-center text-gray-500 py-8">
                No expenses yet. Add some expenses to get started!
              </p>
            ) : (
              expenses.map(expense => (
                <ExpenseCard
                  key={expense.id}
                  {...expense}
                  onDelete={handleDeleteExpense}
                  highlighted={expense.amount > 50}
                />
              ))
            )}
          </div>
        
        <Link href="/" className="inline-block mt-4 text-blue-500 hover:underline">
          ← Back to Home
        </Link>
      </div>
    </div>
  )
}
```

**Import Path Notes:**

* `@/components/...` uses TypeScript path alias (configured automatically)
* Alternative: `import ExpenseCard from '../../components/ExpenseCard/ExpenseCard'`

**Test Your Migration:**

1. Visit \[url][/expenses](http://localhost:3000/expenses)
2. See three expense cards displayed
3. Click delete (×) button
4. Watch expense disappear and total update

**Success Check:**

* [ ] ExpenseCard component created in `components/` folder
* [ ] `'use client'` directive added at top
* [ ] Component imports successfully in expenses page
* [ ] Expense cards display correctly
* [ ] Delete functionality works
* [ ] Total amount updates when deleting
* [ ] No console errors

***

#### `Step 7: Building API Routes (Backend Functionality)`

**Why API Routes?**

Next.js lets you create backend API endpoints **in the same project** as your frontend. No separate Express server, no CORS configuration, no deployment headaches.

**Benefits:**

* Full-stack in one codebase
* No CORS issues (same origin)
* Easy deployment (frontend + backend together)
* TypeScript end-to-end
* Same development workflow

***

**How to Create API Routes:**

**File Location:** `app/api/[feature]/route.ts`

**The Pattern:**

* `app/api/expenses/route.ts` → `/api/expenses` endpoint
* Export HTTP method functions: `GET`, `POST`, `PUT`, `DELETE`
* Use `NextResponse.json()` to return data

***

**Example: Expenses API**

Create `app/api/expenses/route.ts`:

```bash
mkdir -p app/api/expenses
```

```typescript
// app/api/expenses/route.ts
import { NextResponse } from 'next/server'

// In-memory storage (temporary - database comes later)
let expenses = [
  {
    id: 1,
    description: "Lunch at downtown cafe",
    amount: 12.50,
    category: "Food",
    date: "2024-01-15"
  },
  {
    id: 2,
    description: "Monthly bus pass",
    amount: 95.00,
    category: "Transportation",
    date: "2024-01-14"
  }
]

let nextId = 3

// GET /api/expenses - List all expenses
export async function GET() {
  return NextResponse.json(expenses)
}

// POST /api/expenses - Create new expense
export async function POST(request: Request) {
  try {
    const body = await request.json()
    
    // Validate required fields
    if (!body.description || !body.amount || !body.category || !body.date) {
      return NextResponse.json(
        { error: 'Missing required fields' },
        { status: 400 }
      )
    }
    
    // Create new expense
    const newExpense = {
      id: nextId++,
      description: body.description,
      amount: parseFloat(body.amount),
      category: body.category,
      date: body.date
    }
    
    expenses.push(newExpense)
    
    return NextResponse.json(newExpense, { status: 201 })
  } catch (error) {
    return NextResponse.json(
      { error: 'Invalid request body' },
      { status: 400 }
    )
  }
}
```

**How It Works:**

* File `app/api/expenses/route.ts` → `/api/expenses` endpoint
* Export `GET` function → handles `GET /api/expenses`
* Export `POST` function → handles `POST /api/expenses`
* Use `NextResponse.json()` to return JSON
* Access request body with `await request.json()`

***

**Testing API Routes:**

**Method 1: Browser (for GET requests)**

Visit: \[url][/api/expenses](http://localhost:3000/api/expenses)

You should see JSON response:

```json
[
  {"id":1,"description":"Lunch...","amount":12.50...},
  {"id":2,"description":"Monthly...","amount":95.00...}
]
```

**Method 2: Browser DevTools Console**

```javascript
// Test GET
fetch('/api/expenses')
  .then(r => r.json())
  .then(console.log)

// Test POST
fetch('/api/expenses', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    description: 'Coffee',
    amount: 5.50,
    category: 'Food',
    date: '2024-01-16'
  })
})
  .then(r => r.json())
  .then(console.log)
```

**Success Check:**

* [ ] API route file created at `app/api/expenses/route.ts`
* [ ] GET endpoint returns array of expenses
* [ ] POST endpoint creates new expense
* [ ] Browser shows JSON response at `/api/expenses`
* [ ] No server errors in terminal

***

### Section 5: Managing Your Vite and Next.js Projects

#### The Why

As you complete your migration, you'll have two versions of your Expense Tracker. Both have value: the Vite version shows your React fundamentals, and the Next.js version demonstrates production-ready development. Properly managing both creates strong portfolio assets and demonstrates professional development practices.

#### Recommended Approach: Keep Both Projects

Don't delete your Vite version. Archive it properly and maintain both as separate projects.

***

#### `Step 1: Archive Your Vite Version with Git Tag`

**Why Git Tags?**

Git tags create permanent markers in your project history, allowing you to reference specific versions later. Tagging your Vite version before migration preserves a snapshot of your work at this milestone.

**Tag your completed Vite project:**

```bash
# Navigate to Vite project and commit final changes
git add .
git commit -m "final Vite version before Next.js migration"

# Create tag marking this milestone
git tag vite-final-version
git push origin main
git push origin vite-final-version
```

**Update Vite README:**

Add this notice at the top of your `README.md`:

```markdown
# Expense Tracker (Vite Version)

** Migration Note:** This project was migrated to Next.js in Week 6.
See the Next.js version: [expense-tracker-next](https://github.com/your-username/expense-tracker-next)

React expense tracking application built with Vite, TypeScript, and Tailwind CSS (Weeks 2-5).

**Tech Stack:** Vite, React, TypeScript, Tailwind CSS

**Migration Journey:**
- Weeks 2-5: Built with Vite + React (this version)
- Week 6: Migrated to Next.js for production features
- Week 7: Deployed with CI/CD pipeline

[Rest of your original README...]
```

***

#### `Step 2: Set Up Next.js Project`

**Keep projects separate:**

```bash
~/projects/
├── expense-tracker/           # Vite version (archived)
└── expense-tracker-next/      # Next.js version (active)
```

**Create Next.js README:**

```markdown
# Expense Tracker (Next.js Version)

** Production Version:** Next.js migration of the original Vite Expense Tracker.
Original Vite version: [expense-tracker](https://github.com/your-username/expense-tracker)

Full-stack expense tracking application built with Next.js 14, featuring server-side rendering and API routes.

**Tech Stack:** Next.js 14, React, TypeScript, Tailwind CSS, API Routes

**New Features:**
- File-based routing
- Server Components for performance
- API routes for backend functionality
- Server-side rendering
- Automatic optimizations

**Migration Highlights:**
- Migrated from Vite to Next.js (Week 6)
- Added `'use client'` to interactive components
- Converted to file-based routing
- Built API endpoints for CRUD operations
- Improved performance with SSR

[Include installation and setup instructions...]
```

***

#### `Step 3: Create GitHub Repositories`

**Set up two separate repositories:**

**Repository 1: `expense-tracker` (Vite)**

* Description: "Expense tracker built with Vite, React, TypeScript (Weeks 2-5)"
* Public repository
* Push with `vite-final-version` tag

**Repository 2: `expense-tracker-next` (Next.js)**

* Description: "Full-stack expense tracker with Next.js and API routes (Week 6+)"
* Public repository
* Will be deployed in Week 7

```bash
# Push Vite version
cd ~/projects/expense-tracker
git remote add origin https://github.com/your-username/expense-tracker.git
git push -u origin main
git push origin vite-final-version

# Push Next.js version
cd ~/projects/expense-tracker-next
git remote add origin https://github.com/your-username/expense-tracker-next.git
git push -u origin main
```

***

#### What NOT to Do

* Don't delete the Vite version - You lose your learning history and a portfolio piece
* Don't overwrite files without committing - Always commit before major changes
* Don't skip README updates - Documentation is crucial for portfolio presentation
* Don't mix both in one repo without structure - Keep them separate for clarity
