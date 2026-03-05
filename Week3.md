# Week 3: TypeScript Integration & Professional Patterns

### Learning Objectives

By the end of this session, you will be able to:

* Recognize and improve TypeScript patterns in your existing React expense tracker components
* Transform string types into union types for better type safety and developer experience
* Resolve TypeScript errors systematically using a structured debugging approach
* Collaborate with teammates to establish TypeScript standards and conventions for group projects

### Lecture Overview: TypeScript Foundations

For the past two weeks, you've been writing TypeScript without knowing it! Every interface you created, every type annotation you added, and every error TypeScript caught has been building your foundation as a professional developer.

**The TypeScript Reality:** You've already mastered the basics:

* Interface definitions (`ExpenseCardProps`)
* Type annotations (`amount: number`)
* Optional properties (`onDelete?: () => void`)
* React component typing (`React.FC<Props>`)

**Today's Goal:** Make your existing TypeScript even better with professional patterns, focusing on union types, a powerful feature that prevents bugs and improves your development experience.

***

### Section 1: Understanding Your TypeScript Foundation

#### The Why

You've been writing TypeScript successfully for two weeks. Understanding what you've already accomplished builds confidence and prepares you to enhance your code with professional patterns.

#### <kbd>Task: Recognize TypeScript Features You Already Know</kbd>

#### Step 1: Analyze Your ExpenseCard Component

Look at your current ExpenseCard component and identify the TypeScript features you've been using:

```typescript
// Your ExpenseCard.tsx - let's identify what you already know:

export interface ExpenseCardProps {     // What is this?
  id: number;                          // What type of value is id?
  description: string;                 // What type of value is description?
  amount: number;
  category: string;
  date: string;
}

const ExpenseCard: React.FC<ExpenseCardProps> = ({ // What does React.FC mean?
  id, 
  description, 
  amount, 
  category, 
  date 
}) => {
  // TypeScript automatically knows these are the right types
  const formattedAmount = new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD'
  }).format(amount);

  // Your existing component code...
};
```

**You've Already Mastered:**

1. Interface definitions - Creating contracts between components
2. Type annotations - Telling TypeScript what types to expect
3. React component typing - Using `React.FC<Props>` pattern
4. Type inference - TypeScript automatically figuring out types

#### Step 2: Understand the Benefits

**What TypeScript has been doing for you:**

* Preventing bugs - Catches type mismatches before runtime
* Better development - Autocomplete shows available properties
* Safer refactoring - Changes that break things get caught immediately
* Self-documenting code - Interfaces tell you what components expect

#### <mark style="color:$warning;">TODO: Complete TypeScript Feature Inventory</mark>

Create a comment block at the top of `ExpenseCard.tsx`:

```typescript
/*
TYPESCRIPT FEATURE INVENTORY:
Interfaces Found:
1. ExpenseCardProps - defines component contract
2. [Add your findings]

Type Annotations Found:
1. amount: number - ensures currency values are numeric
2. [Add your findings]

Autocomplete Helped:
1. [Your example]

Error I Fixed:
1. [Your example and how you fixed it]
*/
```

**Success Check:**

* [ ] You can identify interfaces, type annotations, and React component typing in your code
* [ ] You understand that TypeScript has been helping prevent bugs
* [ ] You feel confident about the TypeScript you've already written

***

### Section 2: Union Types for Better Type Safety

#### The Why

Right now your `category: string` allows ANY string - including typos and invalid values. Union types let you specify exactly which strings are allowed, making your code safer and providing better autocomplete.

#### <kbd>Task: Transform String Types to Union Types</kbd>

#### Step 1: Create Your First Union Type

**Problem with current approach:**

```typescript
interface ExpenseCardProps {
  category: string;  // Allows "Food", "Pizza", "Unicorn", or ANY string
}
```

**Solution with union types:**

```typescript
// Step 1: Define exactly which categories are allowed
type ExpenseCategory = 'Food' | 'Transportation' | 'Entertainment' | 'Other';

// Step 2: Update your interface to use the union type
interface ExpenseCardProps {
  id: number;
  description: string;
  amount: number;
  category: ExpenseCategory;  // Only allows valid categories!
  date: string;
}
```

**What this gives you:**

* TypeScript prevents typos in category names
* VS Code shows you exactly which categories are available
* Impossible to pass invalid categories to your component

#### Step 2: Add More Union Types

Create union types for other values in your expense tracker:

```typescript
// Add these union types to your project:
type ExpenseCategory = 'Food' | 'Transportation' | 'Entertainment' | 'Other';
type SortOption = 'date' | 'amount' | 'category';
type FilterOption = 'All' | ExpenseCategory;

// TODO: Update your ExpenseList component to use FilterOption instead of string
// TODO: Add SortOption type for any sorting functionality
```

#### Step 3: Update Your Components

Update `ExpenseCard` interface:

```typescript
export interface ExpenseCardProps {
  id: number;
  description: string;
  amount: number;
  category: ExpenseCategory;  // Use your union type
  date: string;
}
```

Update `ExpenseList` filtering:

```typescript
// In ExpenseList.tsx, change this:
const [filterCategory, setFilterCategory] = useState<string>('All');

// To this:
const [filterCategory, setFilterCategory] = useState<FilterOption>('All');
```

#### <mark style="color:$warning;">TODO: Apply Union Types Throughout Your App</mark>

1. Find every place in your code that uses strings for categories
2. Update ExpenseCard, ExpenseList, ExpenseForm to use union types
3. Test that TypeScript catches invalid category names
4. Verify that autocomplete shows only valid options

**Success Check:**

* [ ] You've created at least one union type
* [ ] Your ExpenseCard uses the union type for category
* [ ] TypeScript shows autocomplete options for your union types
* [ ] No TypeScript errors in your updated components

***

### Section 3: Optional Props for Enhanced Functionality

#### The Why

Optional props let you add new functionality to components without breaking existing code. Components can work with or without these props, making your code more flexible.

#### <kbd>Task: Add Optional Props to ExpenseCard</kbd>

#### Step 1: Understand Optional Props Syntax

```typescript
interface ExpenseCardProps {
  // Required props (must be provided)
  id: number;
  description: string;
  amount: number;
  category: ExpenseCategory;
  date: string;
  
  // Optional props (can be provided or not)
  onDelete?: (id: number) => void;    // The ? makes it optional
  highlighted?: boolean;              // Component might be highlighted
  showCategory?: boolean;             // Category display might be hidden
}
```

#### Step 2: Use Optional Props in Component

```typescript
const ExpenseCard: React.FC<ExpenseCardProps> = ({ 
  id, 
  description, 
  amount, 
  category, 
  date,
  // Optional props with default values
  highlighted = false,      // Default to false if not provided
  showCategory = true,      // Default to true if not provided
  onDelete                  // Might be undefined
}) => {
  // Your existing formatting code...
  
  // TODO: Add logic to use highlighted prop (maybe add a CSS class?)
  // TODO: Conditionally show category based on showCategory prop
  // TODO: Add delete button that appears only if onDelete is provided

  return (
    <article className={/* TODO: Add highlighted class if needed */}>
      {/* Your existing JSX */}
      
      {/* TODO: Only show category if showCategory is true */}
      {/* TODO: Only show delete button if onDelete exists */}
    </article>
  );
};
```

#### Step 3: Test Optional Props

Using your enhanced component:

```typescript
// This still works (optional props not provided):
<ExpenseCard 
  id={1} 
  description="Lunch" 
  amount={12.50} 
  category="Food" 
  date="2024-01-15" 
/>

// This also works (with optional props):
<ExpenseCard 
  id={1} 
  description="Lunch" 
  amount={12.50} 
  category="Food" 
  date="2024-01-15"
  highlighted={true}
  onDelete={(id) => console.log('Delete', id)}
/>
```

#### <mark style="color:$warning;">TODO: Implement Optional Props Functionality</mark>

1. Add optional props to your ExpenseCard interface
2. Update component signature with default values
3. Implement conditional rendering for optional features
4. Add CSS styling for any visual optional props
5. Test component works with and without optional props

**Success Check:**

* [ ] You've added at least one optional prop to ExpenseCard
* [ ] Your component works with and without the optional props
* [ ] You understand the `?` syntax for optional properties
* [ ] Default values work correctly

***

### Section 4: TypeScript Error Debugging

#### The Why

TypeScript errors aren't obstacles - they're helpful guidance about potential problems. Learning to read and fix them systematically makes you a more confident developer.

#### <kbd>Task: Learn Systematic Error Resolution</kbd>

#### Step 1: Common Error Patterns

**Error 1: Type mismatch**

```typescript
// Error: Type 'string' is not assignable to type 'number'
const expense: ExpenseCardProps = {
  id: "123",  // String instead of number
  // ... other props
};

// Solution: Use the correct type
const expense: ExpenseCardProps = {
  id: 123,  // Number as expected
  // ... other props
};
```

**Error 2: Missing required property**

```typescript
// Error: Property 'category' is missing
const expense: ExpenseCardProps = {
  id: 1,
  description: "Lunch",
  amount: 12.50,
  date: "2024-01-15"
  // Missing category
};

// Solution: Add the missing property
const expense: ExpenseCardProps = {
  id: 1,
  description: "Lunch",
  amount: 12.50,
  date: "2024-01-15",
  category: "Food"  // Added required property
};
```

#### Step 2: Your Debugging Process

When you see a TypeScript error:

1. **Read the full error message** - Don't just look at the red squiggly line
2. **Identify what TypeScript expected vs. what you provided**
3. **Check your interface definitions** - Make sure you understand what's required
4. **Fix the type or the usage** - Either change your code or update your interface
5. **Test that it works** - Make sure the error is gone and functionality works

#### Step 3: Practice Error Resolution

Try to fix these intentional errors:

```typescript
// Error 1: Fix this interface
interface BadExpenseProps {
  id: number;
  amount: string;  // Should this be string or number?
  category: 'Food';  // Should this allow only 'Food'?
}

// Error 2: Fix this usage
const myExpense: ExpenseCardProps = {
  id: 1,
  description: "Coffee",
  amount: 4.50,
  category: "Drinks",  // Is "Drinks" a valid category?
  date: "2024-01-15"
};
```

#### <mark style="color:$warning;">TODO: Practice TypeScript Error Resolution</mark>

1. Create intentional TypeScript errors in your code
2. Practice reading the full error messages
3. Apply the systematic debugging process
4. Document the errors you encountered and how you fixed them

**Success Check:**

* [ ] You can read TypeScript error messages and understand what they mean
* [ ] You know the systematic process for debugging type errors
* [ ] You've successfully fixed at least one TypeScript error
* [ ] You feel more confident when you see TypeScript errors

***

### Resources for Continued Learning

#### Essential TypeScript

* [TypeScript Handbook](https://www.typescriptlang.org/docs/) - Official guide
* [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/) - React patterns
* [TypeScript Playground](https://www.typescriptlang.org/play) - Online practice

#### Quick Reference

```typescript
// Union Types
type Status = 'pending' | 'approved' | 'rejected';

// Optional Props
interface Props {
  required: string;
  optional?: number;
}

// Component Typing
const MyComponent: React.FC<Props> = ({ required, optional = 0 }) => {
  return <div>{required}</div>;
};
```
