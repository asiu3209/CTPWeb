# Week 8: Authentication & User Management

## Learning Objectives

By the end of this session, you will be able to:

* Explain the difference between authentication ("Who are you?") and authorization ("What can you do?")
* Describe how token-based authentication works from sign up to protected API access
* Identify the three types of tokens (Access, ID, Refresh) and their purposes
* Understand AWS Cognito architecture (User Pools, App Clients, tokens)
* Determine when to use DynamoDB vs PostgreSQL for different data types
* Articulate why server-side authentication is critical for security
* Sign up for GitHub Student Developer Pack

***

## Lecture Overview: Authentication & User Management

#### The Problem: No User Accounts

Currently, your Expense Tracker has no authentication, no user account. Anyone can upload receipts, view expenses, and access all data. There's no concept of "your data" vs "my data". In other words, everything is shared and insecure. This is a critical security flaw that must be fixed before deploying any real application.

#### The Solution: Token-Based Authentication

Token-based authentication using AWS Cognito. Users will create accounts, sign in with email and password, and receive tokens that prove their identity. Your server will validate these tokens to ensure users can only access their own data.

#### Key Concepts

**Authentication vs Authorization:**

Think about signing into Netflix. First, you prove who you are with your email and password (authentication). Then Netflix decides what content you can watch based on your subscription plan (authorization).

* **Authentication:** "Who are you?" (Sign in with email/password)
* **Authorization:** "What can you access?" (Control permissions and data access)

**How Token Authentication Works:**

Instead of asking for your password every time you click something, apps use **tokens,** special codes that prove your identity. Here's the flow:

1. **Sign Up:** User creates account → Cognito stores it securely with hashed password
2. **Sign In:** User enters password → Cognito validates → Returns tokens
3. **Make Request:** Browser includes token → Server asks Cognito "Is this valid?" → Cognito confirms identity
4. **Access Data:** Server knows userId from token → Shows only that user's data

**Security Principle:** The client sends a token (not a userId). The server validates the token with Cognito and extracts the userId. This prevents users from faking their identity because tokens are cryptographically signed and cannot be forged.

**Why AWS Cognito?**

Building authentication yourself requires:

* Password hashing (bcrypt, scrypt)
* Secure token generation and validation
* Password reset functionality
* Email verification
* Protection against brute force attacks
* Staying current with security best practices

**Time required:** 20-40 hours of development with high security risk

AWS Cognito handles all of this automatically:

* Battle-tested by millions of users
* Automatic security updates
* Meets compliance standards (HIPAA, SOC2)
* Used by companies like Airbnb, Lyft, and PBS

**Time required:** 2 hours of setup

**Three Types of Tokens:**

When you sign in successfully, Cognito provides three tokens:

1. **Access Token** (Expires in 1 hour)
   * Proves you're authenticated
   * Include this in every API request
   * Like a concert wristband—shows you have access
2. **ID Token** (Expires in 1 hour)
   * Contains your user information (email, unique ID)
   * Like a driver's license—identifies who you are
3. **Refresh Token** (Expires in 30 days)
   * Used to get new Access and ID tokens
   * Avoids re-entering password every hour
   * Like a library card—renew your loan without re-registering

Your browser stores these tokens in **localStorage** and includes the Access Token with every authenticated request.

**Why DynamoDB for Preferences?**

User preferences (theme, currency, default category) have a simple access pattern: "Get all settings for user X." DynamoDB is perfect because:

* Extremely fast response times (1-5ms)
* Simple key-value storage
* No complex queries needed

Later, you'll use PostgreSQL for expenses because they require:

* Complex filtering (date ranges, categories, amounts)
* Sorting and pagination
* Aggregations (total spending per month)
* Relationships between data

**Architecture Principle:** Use the right database for each type of data. DynamoDB for simple, fast lookups. PostgreSQL for complex queries and relationships.

***

## Section 1: GitHub Student Developer Pack

#### What is GitHub Student Developer Pack?

The GitHub Student Developer Pack is a collection of free tools and services for students, including AWS credits that you'll need for Week 9's hands-on authentication implementation.

**What you get:**

* $100+ in AWS credits (no credit card required)
* Access to 100+ developer tools and services
* Free while you're a student

**Why you need it for this course:**

* Week 9 requires AWS Cognito for authentication
* Week 10+ will use additional AWS services (RDS, deployment)
* Eliminates need for credit card verification
* Provides more than enough credits for the entire course

#### **How to Apply:**

<kbd>**Step 1: Go to GitHub Student Developer Pack**</kbd>

* URL: <https://education.github.com/pack>
* Click "Get Student Benefits"

<kbd>**Step 2: Sign in with your GitHub account**</kbd>

* If you don't have a GitHub account, create one first
* Use the same GitHub account you use for course projects

<kbd>**Step 3: Verify your student status**</kbd>

You have two options:

**Option A: Use your school email address**

* Enter your .edu email address
* GitHub will send a verification email
* Click the link to confirm

**Option B: Upload student ID**

* If you don't have a .edu email, upload a photo of your student ID
* Make sure the photo is clear and shows:
  * Your name
  * School name
  * Current date or expiration date
* GitHub will manually review (takes longer)

<kbd>**Step 4: Submit your application**</kbd>

* Fill out any additional information requested
* Submit the form

<kbd>**Step 5: Wait for approval**</kbd>

* **Timeline:** 1-3 business days (sometimes instant with .edu email)
* **Check:** Look for approval email from GitHub (check spam folder!)
* **Verification:** Log into GitHub and look for "Student" badge on your profile

#### What if My Application is Rejected?

If your GitHub Student Developer Pack application is not approved:

1. **Reapply with better documentation**
   * Try uploading a different student ID photo
   * Use a school email if available
   * Include current semester enrollment verification
2. **Contact GitHub Education Support**
   * Email: <education@github.com>
   * Explain you're a student and need access for coursework

#### Important Notes

* **Check email regularly:** Approval notification comes via email
* **Keep your student status current:** GitHub may periodically re-verify
* **Don't share your credentials:** Each student needs their own account

***

## Section 2: AWS Account Setup with GitHub Pack

#### Prerequisites

Before starting this section, ensure you have:

* [ ] GitHub Student Developer Pack **approved** (see Section 2)
* [ ] Confirmation email from GitHub Education
* [ ] Access to the email address you'll use for AWS

**⚠️ Important:** Do NOT create your AWS account until your GitHub Student Developer Pack is approved. Wait for the approval email to ensure you get the AWS credits automatically.

***

#### Why You Need an AWS Account

CTP's Authentication implementation requires:

* **AWS Cognito** - User management and authentication service
* **AWS DynamoDB** - NoSQL database for user preferences

Both services are available through AWS, and your GitHub Student Pack provides credits to use them for free.

***

<kbd>**Step 1: Access AWS Educate Through GitHub Pack**</kbd>

Once your GitHub Student Developer Pack is approved:

**1. Go to your GitHub Student Pack dashboard:**

* URL: <https://education.github.com/pack>
* Sign in with your GitHub account

**2. Find AWS Educate:**

* Scroll through the list of partner offers
* Look for "AWS Educate" or "Amazon Web Services"
* Click "Get access to AWS Educate"

**3. You'll be redirected to AWS Educate:**

* This connects your GitHub Pack benefits to AWS
* Follow the prompts to set up your AWS Educate account

***

<kbd>**Step 2: Create Your AWS Account**</kbd>

**1. Go to AWS Signup:**

* URL: <https://aws.amazon.com/>
* Click "Create an AWS Account" (top right)

**2. Enter your account information:**

* Email address (use a personal email you check regularly)
* Password (strong password - save it securely!)
* AWS account name (can be your name or "Student-YourName")

**3. Contact information:**

* Select "Personal" account type
* Enter your full name
* Enter your phone number
* Enter your address

**4. Payment information:**

* **With GitHub Student Pack:** You may still need to enter a credit card for verification
* AWS will NOT charge you if you stay within free tier limits
* Your GitHub Pack credits will be applied automatically
* We will set up billing alerts to ensure you're never charged

**5. Identity verification:**

* AWS will send a verification code via SMS or voice call
* Enter the code to verify your phone number

**6. Select support plan:**

* Choose "Basic Support - Free"
* You don't need paid support for this course

**7. Complete signup:**

* Review and accept AWS Customer Agreement
* Click "Complete Sign Up"

***

<kbd>**Step 3: Access AWS Console**</kbd>

**1. Sign in to AWS Management Console:**

* URL: <https://console.aws.amazon.com/>
* Enter the email and password you just created
* Click "Sign In"

**2. Verify you're in the correct region:**

* Top right corner shows your current region
* Select **US East (N. Virginia)** - us-east-1
* This must match your LocalStack configuration in Week 9

**3. Explore the console:**

* Search bar at top: Use this to find services quickly
* Services menu: Shows all AWS services
* You'll primarily use Cognito and DynamoDB

***

<kbd>**Step 4: Set Up Billing Alerts (Important!)**</kbd>

Even with GitHub Pack credits, it's important to monitor your AWS usage.

**1. Go to Billing Dashboard:**

* Click your account name (top right)
* Select "Billing Dashboard"

**2. Enable billing alerts:**

* Left sidebar: Click "Billing Preferences"
* Check "Receive Billing Alerts"
* Enter your email address
* Save preferences

**3. Create a billing alarm:**

* Go to CloudWatch service (search for it)
* Left sidebar: Click "Alarms" → "Billing"
* Click "Create Alarm"
* Set threshold: $1.00 USD
* This alerts you if charges exceed $1

**Why this matters:**

* GitHub Pack credits cover your usage
* But alerts protect you from accidental overspending
* You'll know immediately if something's misconfigured

***

<kbd>**Step 5: Verify GitHub Pack Credits**</kbd>

**1. Check AWS Credits:**

* Go to Billing Dashboard
* Left sidebar: Click "Credits"
* You should see AWS Educate credits listed
* Amount: Typically $100+

**2. If you don't see credits:**

* Wait 24 hours (credits can take time to apply)
* Verify your GitHub Pack is approved
* Contact AWS Educate support: <awseducate-support@amazon.com>
* Include your GitHub username and AWS account email

***

#### Understanding AWS Free Tier

Even beyond GitHub Pack credits, AWS offers a generous Free Tier:

**AWS Cognito Free Tier (Permanent):**

* 50,000 Monthly Active Users (MAU) - FREE forever
* Able to create \~5-10 test accounts
* **Expected cost: $0.00**

**AWS DynamoDB Free Tier (Permanent):**

* 25 GB storage - FREE forever
* 25 read capacity units - FREE forever
* 25 write capacity units - FREE forever
* For this course: You'll store <1 MB of preferences
* **Expected cost: $0.00**

**What this means:**

* Your usage is FAR below free tier limits
* Combined with GitHub Pack credits, you won't be charged
* Billing alerts ensure you stay informed

***
