# Week 7: AWS LocalStack with Next.js

### Learning Objectives

By the end of this session, you will be able to:

* Explain what LocalStack is and why it's valuable for cloud development
* Set up and run LocalStack with Docker Compose for local AWS emulation
* Configure AWS SDK v3 for environment-aware S3 operations
* Create Next.js API routes for file upload with validation
* Implement file upload forms with proper error handling
* Link uploaded files (receipts) to application data (expenses)
* Display and manage uploaded files in the user interface

***

### Lecture Overview: Cloud Storage & LocalStack

#### Why Cloud File Storage?

Modern applications need more than text data. Users expect to upload profile pictures, attach receipts, share documents, and store files. The industry standard is AWS S3 (Simple Storage Service).

**The Problem:** Real AWS costs money for every upload, every API request, and every gigabyte stored. During development, you'd pay for test uploads, accidental files, and bugs that create duplicates.

**The Solution:** LocalStack emulates AWS services on your laptop. Upload thousands of test files completely free, with zero risk.

#### Today's Goal

Add receipt upload functionality to your Expense Tracker. Users can photograph receipts and attach them to expenses for record-keeping or tax purposes.

**What You'll Build:**

* File upload form with validation
* Receipt storage in LocalStack S3
* Receipt URLs linked to expenses
* "View Receipt" links on expense cards

***

### Section 1: LocalStack Setup with Docker

#### **The Why**

Professional developers test AWS features locally before deploying to avoid costs and speed up development. LocalStack lets you run a complete AWS emulation on your laptop with the same APIs, zero cost, instant feedback.

**User Experience Goal:**&#x20;

* Enable students to develop cloud-powered applications without AWS accounts, credit cards, or fear of unexpected bills.

#### `Step 1: Understanding LocalStack`

**What is LocalStack?**\
A Docker container that emulates 80+ AWS services locally. Think of it as "fake AWS" that behaves exactly like the real thing.

**Why Use LocalStack?**

* Free unlimited uploads and storage
* No internet required after setup
* Same code works with real AWS
* Instant feedback (no network latency)
* Safe experimentation (can't create expensive resources)

**Architecture:**

```
Your Next.js App (localhost:3000)
          ↓
LocalStack S3 (localhost:4566)
          ↓
Files stored in localstack-data/ folder
```

***

#### `Step 2: Install Docker Desktop`

**Before starting, install Docker:**

1. Download from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/)
2. Install and start Docker Desktop
3. Wait for Docker icon to show "running"
4. Verify: `docker --version`

***

#### `Step 3: Create Docker Compose Configuration`

We use a **`docker-compose.yml`** file to define and run multi-container setups in a simple, repeatable way. Instead of starting containers manually with long `docker run` commands, Docker Compose lets us declare everything in one file and start it with a single command.

**In your Expense Tracker project root, create `docker-compose.yml`:**

```yaml
version: '3.8'

services:
  localstack:
    image: localstack/localstack:latest
    ports:
      - "4566:4566"
    environment:
      - SERVICES=s3
      - DEBUG=1
    volumes:
      - "./localstack-data:/var/lib/localstack"
      - "/var/run/docker.sock:/var/run/docker.sock"
```

**Add to `.gitignore`:**

```
localstack-data/
```

**The reason**: The `docker-compose.yml` file creates a `localstack-data/` folder in your project to store S3 files. This folder contains temporary development data that shouldn't be committed to Git.

***

#### `Step 4: Start LocalStack`

```bash
# Start LocalStack
docker-compose up -d

# Check it's running (you might get a warning about the attribute version is obsolete.) You can ignore it. 
docker-compose ps

# View logs (look for "Ready")
docker-compose logs localstack

# Verify S3 is available
curl http://localhost:4566/_localstack/health
```

**Look for** `"s3": "available"` **in the outputs**

{% hint style="danger" %}
**First run takes 2-5 minutes to download LocalStack image.**
{% endhint %}

***

#### Step 5: Create S3 Bucket

**Install AWS SDK:**

```bash
npm install @aws-sdk/client-s3
```

**Create `scripts/create-bucket.js`:**

LocalStack starts without any AWS resources, so we need to create the S3 bucket our application will use. To automate this, add the following script:

```javascript
const { S3Client, CreateBucketCommand } = require('@aws-sdk/client-s3');

const s3Client = new S3Client({
  endpoint: 'http://localhost:4566',
  region: 'us-east-1',
  credentials: {
    accessKeyId: 'test',
    secretAccessKey: 'test',
  },
  forcePathStyle: true,
});

async function createBucket() {
  try {
    await s3Client.send(new CreateBucketCommand({ 
      Bucket: 'expense-receipts' 
    }));
    console.log('Bucket created successfully!');
  } catch (error) {
    if (error.name === 'BucketAlreadyOwnedByYou') {
      console.log('Bucket already exists');
    } else {
      console.error('Error:', error.message);
    }
  }
}

createBucket();
```

This script ensures the **`expense-receipts`** bucket is always created when LocalStack starts, so the Expense Tracker application has a storage location for receipts.

**Run it:**

```bash
node scripts/create-bucket.js
```

***

### Section 2: AWS SDK Configuration

#### The Why

Your Next.js application needs to communicate with S3 (whether LocalStack or real AWS). The AWS SDK is the bridge, a JavaScript library that sends HTTP requests to S3 endpoints. Critical requirement: the same code must work in development (LocalStack) and production (real AWS) without changes.

**User Experience Goal:**&#x20;

* Write configuration once, deploy anywhere.&#x20;
* Developers shouldn't rewrite code when switching environments.

#### `Step 1: Configure S3 Client`

Next, configure the AWS SDK so your application can talk to either LocalStack (development) or AWS (production).

**Create `lib/s3.ts`:**

```typescript
import { S3Client } from '@aws-sdk/client-s3';

const isDevelopment = process.env.NODE_ENV === 'development';

export const s3Client = new S3Client({
  endpoint: isDevelopment ? 'http://localhost:4566' : undefined,
  region: process.env.AWS_REGION || 'us-east-1',
  credentials: isDevelopment
    ? {
        accessKeyId: 'test',
        secretAccessKey: 'test',
      }
    : {
        accessKeyId: process.env.AWS_ACCESS_KEY_ID!,
        secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY!,
      },
  forcePathStyle: isDevelopment,  // CRITICAL for LocalStack
});

export const BUCKET_NAME = process.env.S3_BUCKET_NAME || 'expense-receipts';
```

**Key Configuration:**

**`forcePathStyle: true`** - <mark style="color:red;">THE MOST IMPORTANT SETTING</mark>

LocalStack requires path-style URLs:

* `http://localhost:4566/expense-receipts/file.jpg`
* `http://expense-receipts.localhost:4566/file.jpg`

Without this, you get "NoSuchBucket" errors even though the bucket exists!

***

#### `Step 2: Environment Variables`

We use environment variables to keep configuration flexible between development and production.

**What are environment variables?**

Environment variables are configuration settings stored outside your code. Think of them as settings that can change based on where your app is running (your laptop, a teammate's computer, or production servers) without changing the actual code.

**Why use them?**

1. **Flexibility** - Same code works in different environments
   * Your laptop: Uses LocalStack
   * Production: Uses real AWS
   * Just change the variables, not the code!
2. **Security** - Keep secrets out of code
   * Real AWS credentials never appear in your code
   * Can't accidentally commit passwords to GitHub
3. **Team collaboration** - Each developer has their own settings
   * You: LocalStack bucket named "expense-receipts"
   * Teammate: Might use "my-test-bucket"
   * No conflicts!

**Create `.env.local` in your root directory:**

```bash
NODE_ENV=development
AWS_REGION=us-east-1
S3_BUCKET_NAME=expense-receipts
```

What each varibale does:

* `NODE_ENV=development`  ⇒  Tells your app "we're in development mode, not production"
* `AWS_REGION=us-east-1` ⇒ Specifies which AWS data center to use
* `S3_BUCKET_NAME=expense-receipts` ⇒ The name of your S3 bucket (the container holding files)

After creating this file, restart the development server:

```bash
npm run dev
```

This ensures your application picks up the new environment variables.

***

### Section 3: Receipt Upload API

#### The Why

File uploads must happen on the **server-side** (in API routes), not in the browser. Server-side uploads are secure (credentials never exposed), validated (server enforces rules), and controlled (server decides file naming and location).

**User Experience Goal:**&#x20;

* Users upload files with confidence.
* &#x20;Knowing validations prevent errors (wrong file types, files too large) before wasting time on failed uploads.

#### `Step 1: Create Upload API Route`

This API route handles uploading receipts to S3. It validates the uploaded file, converts it to a buffer, generates a unique filename, and stores it in the configured S3 bucket.

**Create `app/api/upload-receipt/route.ts`:**

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { PutObjectCommand } from '@aws-sdk/client-s3';
import { s3Client, BUCKET_NAME } from '@/lib/s3';

/**
 * POST /api/upload-receipt
 * Handles receipt file uploads to S3
 * 
 * Flow:
 * 1. Extract file from form data
 * 2. Validate file (exists, is image, size < 5MB)
 * 3. Convert file to Buffer (S3 needs binary data)
 * 4. Create unique filename (timestamp + original name)
 * 5. Upload to S3 using PutObjectCommand
 * 6. Return success response with file URL
 */
export async function POST(request: NextRequest) {
  try {
    // 1. Extract file from multipart/form-data request
    const formData = await request.formData();
    const file = formData.get('receipt') as File;
    
    if (!file) {
      return NextResponse.json(
        { error: 'No receipt file provided' },
        { status: 400 }
      );
    }

    // 2. Validate file type (accept images only)
    if (!file.type.startsWith('image/')) {
      return NextResponse.json(
        { error: 'Only image files are allowed' },
        { status: 400 }
      );
    }

    // 3. Validate file size (limit: 5MB)
    const MAX_FILE_SIZE = 5 * 1024 * 1024;
    if (file.size > MAX_FILE_SIZE) {
      return NextResponse.json(
        { error: 'File size must be less than 5MB' },
        { status: 400 }
      );
    }

    // 4. Convert the uploaded File object into a Buffer
    const bytes = await file.arrayBuffer();
    const buffer = Buffer.from(bytes);

    // 5. Create a safe, unique filename
    const timestamp = Date.now();
    const sanitizedFilename = file.name.replace(/[^a-zA-Z0-9.-]/g, '_');
    const filename = `${timestamp}-${sanitizedFilename}`;

    // 6. Define the S3 upload command
    const command = new PutObjectCommand({
      Bucket: BUCKET_NAME,     // Target bucket
      Key: filename,           // Object key (file path in S3)
      Body: buffer,            // File contents
      ContentType: file.type,  // Preserve file type (e.g., image/png)
    });

    // 7. Upload file to S3
    await s3Client.send(command);

    // 8. Build file URL (LocalStack format in development)
    const fileUrl = `http://localhost:4566/${BUCKET_NAME}/${filename}`;

    // 9. Return success response with file details
    return NextResponse.json({
      success: true,
      filename,
      url: fileUrl,
      message: 'Receipt uploaded successfully',
    }, { status: 201 });
    
  } catch (error) {
    // 10. Handle unexpected errors
    console.error('Receipt upload error:', error);
    return NextResponse.json(
      { error: 'Failed to upload receipt' },
      { status: 500 }
    );
  }
}
```

#### Key Points

* **File validation** → Only images up to **5MB** are allowed.
* **Filename sanitization** → Ensures special characters don’t break uploads.
* **Unique filenames** → Prevents overwriting by prefixing with a timestamp.
* **LocalStack compatibility** → Uses path-style URLs for local development.

***

#### `Step 2: Test Upload API`

**Open your Browser DevTools Console and copy and paste the following code to the console:**

```javascript
// Create a simple test image blob (1x1 pixel red PNG)
const base64Image = 'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8DwHwAFBQIAX8jx0gAAAABJRU5ErkJggg==';

// Convert base64 to blob
fetch(`data:image/png;base64,${base64Image}`)
  .then(res => res.blob())
  .then(blob => {
    console.log('Created test image blob');
    
    // Create FormData and append file
    const formData = new FormData();
    formData.append('receipt', blob, 'test-receipt.png');
    
    console.log('Uploading to /api/upload-receipt...');
    
    // Send to API
    return fetch('/api/upload-receipt', {
      method: 'POST',
      body: formData
    });
  })
  .then(res => res.json())
  .then(data => {
    console.log('Upload successful:', data);
    console.log('View receipt at:', data.url);
    console.log('Test passed! Your upload API is working.');
  })
  .catch(err => {
    console.error('Upload failed:', err);
  });
```

**Expected Output:**

```javascript
Created test image blob
Uploading to /api/upload-receipt...
Upload successful: {
  success: true,
  filename: "1697300000000-test-receipt.png",
  url: "http://localhost:4566/expense-receipts/1697300000000-test-receipt.png",
  message: "Receipt uploaded successfully"
}
View receipt at: http://localhost:4566/expense-receipts/1697300000000-test-receipt.png
Test passed! Your upload API is working.
```

**Open the receipt URL directly in your browser:**

<http://localhost:4566/expense-receipts/1760564186183-test-receipt.png>

***

### Section 4: Update TypeScript Interfaces

#### The Why

Before adding receipt uploads to the UI, we need to update our data models. Expenses should now optionally include a receipt URL. TypeScript prevents bugs by catching issues at compile time, providing autocomplete, and documenting data structure.

**User Experience Goal:**&#x20;

* Developers get instant feedback when using expense data incorrectly.&#x20;
* No runtime surprises; TypeScript catches mistakes before users see them.

***

#### `Step 1: Update ExpenseCardProps Interface`

**Edit `components/ExpenseCard/ExpenseCard.tsx`:**

```typescript
'use client'

import React from 'react';

export type ExpenseCategory = 'Food' | 'Transportation' | 'Entertainment' | 'Shopping' | 'Other';

export interface ExpenseCardProps {
  id: number;
  description: string;
  amount: number;
  category: ExpenseCategory;
  date: string;
  receiptUrl?: string;           // NEW: Optional receipt URL
  onDelete?: (id: number) => void;
  highlighted?: boolean;
  showCategory?: boolean;
}

// Rest of component code...
```

***

#### `Step 2: Update Expense Interface in Page`

**Edit `app/expenses/page.tsx`:**

```typescript
'use client'

import { useState } from 'react'
import Link from 'next/link'
import Header from '@/components/Header/Header'
import ExpenseSummary from '@/components/ExpenseSummary/ExpenseSummary'
import ExpenseForm from '@/components/ExpenseForm/ExpenseForm'
import ExpenseList from '@/components/ExpenseList/ExpenseList'
import type { ExpenseCategory } from '@/components/ExpenseCard/ExpenseCard';

interface Expense {
  id: number;
  description: string;
  amount: number;
  category: ExpenseCategory;
  date: string;
  receiptUrl?: string;  // NEW: Optional receipt URL
  // Matches ExpenseCardProps - keeps data consistent
}

export default function ExpensesPage() {

  const [expenses, setExpenses] = useState<Expense[]>([
    {
      id: 1,
      description: "Lunch at downtown cafe",
      amount: 12.50,
      category: "Food",
      date: "2024-01-15"
    },
    // ... other expenses
  ]);

  // Rest of component code...
}
```

***

#### `Step 3: Update ExpenseForm Props Interface`

**Edit `components/ExpenseForm/ExpenseForm.tsx`:**

```typescript
'use client'

import React, { useState } from 'react';
import type { ExpenseCategory } from '@/components/ExpenseCard/ExpenseCard';

interface ExpenseFormProps {
  onSubmit: (expenseData: { // Made into an onSubmit field
    description: string;
    amount: number;
    category: ExpenseCategory;
    date: string;
    receiptUrl?: string;  // NEW: Optional receipt URL
    // When form uploads receipt, this will be the S3 URL
    // When no receipt selected, this will be undefined
  }) => void;
}

// Rest of component code...
```

**With these updates:**

* TypeScript knows `receiptUrl` is valid
* Autocomplete suggests `receiptUrl` when typing
* No errors when passing receipt URLs

***

### Section 5: Add Receipt Upload to ExpenseForm

#### The Why

Users need an intuitive way to attach receipts to expenses. The form must handle file selection, validate files (type/size), upload to S3, and link the receipt URL to the expense, all while providing clear feedback during the upload process.

**User Experience Goal:**

* Clear file selection with instant validation feedback
* Visual confirmation of selected file (name and size)
* Disabled state during upload prevents duplicate submissions
* Success message confirms receipt was attached
* Errors are specific and actionable

#### `Step 1: Add Receipt State and Update Interfaces`&#x20;

**In `components/ExpenseForm/ExpenseForm.tsx`:**

**First, update the `FormErrors` interface to include receipt errors:**

```typescript
interface FormErrors {
  description?: string;
  amount?: string;
  category?: string;
  date?: string;
  receipt?: string;  // NEW: For receipt upload errors
}
```

**Then, add receipt state below your existing state:**

```typescript
const [receipt, setReceipt] = useState<File | null>(null);
const [uploading, setUploading] = useState(false);
```

***

#### `Step 2: Add File Input Handler`

```typescript
/**
 * Handles receipt file selection from file input
 * Validates file type and size before storing in state
 */
const handleReceiptChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
  // Check if user selected a file
  // e.target.files is FileList (array-like) or null
  if (e.target.files && e.target.files[0]) {
    const file = e.target.files[0];
    
    // VALIDATION 1: Check file type
    // file.type is MIME type: 'image/jpeg', 'image/png', etc.
    // .startsWith('image/') accepts any image type
    // Rejects: 'application/pdf', 'text/plain', 'video/mp4', etc.
    if (!file.type.startsWith('image/')) {
      // Set error message for user
      setErrors(prev => ({ 
        ...prev, 
        receipt: 'Please select an image file (JPG, PNG, GIF)' 
      }));
      // Clear selected file
      setReceipt(null);
      return; // Stop here, don't proceed
    }
    
    // VALIDATION 2: Check file size
    // file.size is in bytes
    // 5MB = 5 * 1024 KB = 5 * 1024 * 1024 bytes = 5,242,880 bytes
    const MAX_SIZE = 5 * 1024 * 1024; // 5MB
    if (file.size > MAX_SIZE) {
      setErrors(prev => ({ 
        ...prev, 
        receipt: 'File size must be less than 5MB' 
      }));
      setReceipt(null);
      return;
    }
    
    // File is valid! Store it in state
    setReceipt(file);
    
    // Clear any previous errors
    setErrors(prev => ({ ...prev, receipt: undefined }));
  }
};
```

***

#### `Step 3: Update Form Submission`

**Replace `handleSubmit` to upload receipt first:**

```typescript
/**
 * Handles form submission
 * Two-step process:
 * 1. Upload receipt to S3 (if selected)
 * 2. Submit expense data with receipt URL to parent
 */
const handleSubmit = async (e: React.FormEvent<HTMLFormElement>): Promise<void> => {
  // Prevent default form submission (page reload)
  e.preventDefault();

  // STEP 1: Validate expense form fields (unchanged from before)
  const validationErrors: FormErrors = {};
  
  if (!formData.description.trim()) {
    validationErrors.description = 'Description is required';
  }
  
  const amount = parseFloat(formData.amount);
  if (isNaN(amount) || amount <= 0) {
    validationErrors.amount = 'Amount must be a positive number';
  }
  
  if (!formData.date) {
    validationErrors.date = 'Date is required';
  }

  // If any validation errors, show them and stop
  if (Object.keys(validationErrors).length > 0) {
    setErrors(validationErrors);
    return;
  }

  // Validation passed - clear errors and start upload
  setErrors({});
  setUploading(true); // Disable button, show "Uploading..." text

  try {
    // Variable to store receipt URL (if uploaded)
    let receiptUrl: string | undefined;

    // STEP 2: Upload receipt if user selected one (NEW!)
    if (receipt) {
      // Create FormData to send file to API
      // FormData is the browser's way to send files in HTTP requests
      const receiptFormData = new FormData();
      
      // Append file with field name 'receipt'
      // This name must match what the API expects: formData.get('receipt')
      receiptFormData.append('receipt', receipt);

      // Send POST request to upload API
      const uploadResponse = await fetch('/api/upload-receipt', {
        method: 'POST',
        body: receiptFormData,  // Browser sets correct Content-Type automatically
      });

      // Check if upload was successful
      if (!uploadResponse.ok) {
        // Upload failed - get error message from API response
        const errorData = await uploadResponse.json();
        throw new Error(errorData.error || 'Failed to upload receipt');
      }

      // Upload succeeded - extract receipt URL from response
      const uploadData = await uploadResponse.json();
      // uploadData structure: { success: true, filename: "...", url: "http://..." }
      receiptUrl = uploadData.url;
      
      // At this point, receipt is in S3 and we have its URL!
    }

    // STEP 3: Submit expense data to parent component (MODIFIED!)
    // Now includes optional receiptUrl
    onSubmit({
      description: formData.description.trim(),
      amount: parseFloat(formData.amount),
      category: formData.category,
      date: formData.date,
      receiptUrl,  // NEW: Will be S3 URL or undefined (if no receipt)
    });

    // STEP 4: Reset form on success (MODIFIED!)
    // Clear all form fields
    setFormData({
      description: '',
      amount: '',
      category: 'Food',
      date: new Date().toISOString().split('T')[0]
    });
    
    // NEW: Clear receipt state
    setReceipt(null);
    
    // NEW: Reset file input element (otherwise shows "file selected")
    const fileInput = document.getElementById('receipt-input') as HTMLInputElement;
    if (fileInput) {
      fileInput.value = ''; // Clear the file input
    }

  } catch (error) {
    // NEW: Handle receipt upload errors
    console.error('Submission error:', error);
    
    // Show error to user
    setErrors({ 
      receipt: error instanceof Error 
        ? error.message  // Use specific error message if available
        : 'Failed to upload receipt' 
    });
  } finally {
    // NEW: Always reset uploading flag (whether success or error)
    // Ensures button re-enables so user can try again
    setUploading(false);
  }
};
```

***

#### `Step 4: Add File Input to JSX`

**Add after date field, before submit button:**

```typescript
{/* Receipt upload field */}
<div className="mb-6">
  <label htmlFor="receipt-input" className="block text-sm font-medium text-gray-700 mb-1.5">
    Receipt (Optional)
  </label>
  <input
    type="file"
    id="receipt-input"
    accept="image/*"
    onChange={handleReceiptChange}
    disabled={uploading}
    className="block w-full text-sm text-gray-900 border border-gray-300 rounded-lg cursor-pointer bg-gray-50"
  />
  {receipt && (
    <p className="mt-2 text-sm text-gray-600">
      Selected: <span className="font-medium">{receipt.name}</span>
      {' '}({(receipt.size / 1024).toFixed(2)} KB)
    </p>
  )}
  {errors.receipt && (
    <span className="text-red-500 text-xs mt-1 block">{errors.receipt}</span>
  )}
  <p className="mt-1 text-xs text-gray-500">PNG, JPG, GIF up to 5MB</p>
</div>

{/* Update submit button. THIS REPLACES THE OLD SUBMIT BUTTON */}
<button 
  type="submit" 
  disabled={uploading}
  className={`w-full py-3 px-4 rounded-md font-medium ${
    uploading
      ? 'bg-gray-300 cursor-not-allowed'
      : 'bg-blue-500 hover:bg-blue-600 text-white'
  }`}
>
  {uploading ? 'Uploading Receipt...' : 'Add Expense'}
</button>
```

***

### Section 6: Display Receipts in ExpenseCard

#### The Why

Users need to see which expenses have receipts and easily access them. A clear visual indicator and one-click access to view receipts improves record-keeping and makes the expense tracker more useful.

**User Experience Goal:**

* Instant visual recognition of which expenses have receipts
* One-click access to view receipt (opens in new tab)
* Non-disruptive workflow (doesn't navigate away from expense list)
* Works seamlessly for expenses with and without receipts

#### `Step 1: Update ExpenseCard Component`

**In `components/ExpenseCard/ExpenseCard.tsx`, add `receiptUrl`** **as a prop**&#x20;

```typescript
const ExpenseCard: React.FC<ExpenseCardProps> = ({
  id,
  description,
  amount,
  category,
  date,
  receiptUrl, // <= NEW prop we are passing through
  highlighted = false,
  showCategory = true,
  onDelete
}) => {
```

**and add receipt display after amount:**

```typescript
{/* Receipt display section */}
{receiptUrl && (
  <div className="mt-3 border-t border-gray-100 pt-3">
    <div className="flex items-center gap-3">
      <a 
        href={receiptUrl} 
        target="_blank" 
        rel="noopener noreferrer"
        className="flex items-center gap-2 text-sm text-blue-600 hover:text-blue-800 hover:underline"
        onClick={(e) => e.stopPropagation()}
      >
        <span>View Receipt</span>
      </a>
      <span className="text-xs text-gray-500">• Attached</span>
    </div>
  </div>
)}
```

#### `Step 2: Test Receipt Display`

1. Navigate to `http://localhost:3000/expenses`
2. Add expense with receipt
3. Verify "View Receipt" link appears
4. Click link and it'll  opens receipt in new tab
5. Add expense without receipt&#x20;

***

### Section 7: Git Workflow (Committing Your Work)

#### The Why

Version control with Git lets you track changes, collaborate with teammates, and deploy code safely. Committing your work regularly creates checkpoints you can return to if something breaks, and pushing to GitHub backs up your code and enables deployment.

***

#### `Step 1: Check Your Current Status`

Before committing, see what files have changed:

```bash
git status
```

Expected Output (or similiar):

```bash
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   ../.gitignore
        modified:   app/expenses/page.tsx
        modified:   components/ExpenseCard/ExpenseCard.tsx
        modified:   components/ExpenseForm/ExpenseForm.tsx
        modified:   package-lock.json
        modified:   package.json

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app/api/
        docker-compose.yml
        lib/
        scripts/
```

***

#### `Step 2: Stage Files for Commit`

**Add all changed files:**

```bash
git add .
```

**Or add specific files:**

```bash
git add app/api/upload-receipt/route.ts
git add lib/s3.ts
git add components/ExpenseForm/ExpenseForm.tsx
```

**Verify staged files:**

```bash
git status
```

Files should now show in green under "Changes to be committed"

***

#### `Step 3: Commit Your Changes`

**Commit with a descriptive message:**

```bash
git commit -m "Add receipt upload feature with LocalStack S3"
```

**Better commit message with details:**

```bash
git commit -m "Add receipt upload feature

- Set up LocalStack with Docker Compose
- Configure AWS SDK for S3 operations
- Create upload-receipt API route with validation
- Add file input to ExpenseForm with client-side validation
- Update TypeScript interfaces to include receiptUrl
- Display receipt links in ExpenseCard
- Update .gitignore to exclude localstack-data and .env.local"
```

***

#### `Step 4: Push to GitHub`

**Push to your remote repository:**

```bash
git push origin main
```
