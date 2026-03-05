# Week 1: Professional Development & AI-Assisted Coding

### Learning Objectives

By the end of this session, you will be able to:

* [ ] Navigate CodeSpaces environment and configure GitHub Copilot for responsible AI-assisted development
* [ ] Write professional README documentation following industry-standard templates and best practices
* [ ] Create architectural decision records (ADRs) that document technical choices with context and consequences
* [ ] Establish team working agreements and demonstrate agile ceremony participation (standup, planning, retrospective)

***

### Lecture Overview: Agile Development & Professional Documentation

Professional developers don't just write code - they think, document, and collaborate using industry-standard practices that distinguish junior developers who get promoted from those who don't. Today you're transforming from someone who can code to someone who develops software professionally.

Throughout the 13 weeks, you'll be building both an individual **Personal Expense Tracker** app (your portfolio piece) and collaborating on a **team project** (demonstrating professional teamwork). Both projects will showcase real full-stack skills to employers using modern professional practices.

**Professional Development Fundamentals:**

* **Agile Methodology**: Sprint planning, daily standups, retrospectives for continuous team evolution
* **Documentation Standards**: README excellence, Architecture Decision Records (ADRs), and meaningful code comments
* **AI-Assisted Development**: Responsible GitHub Copilot usage that amplifies your abilities without replacing understanding
* **Cloud Development**: CodeSpaces environments for team consistency and instant onboarding

***

### Section 1: CodeSpaces Environment Setup

#### The Why

Some developers don't struggle with "works on my machine" problems or spend their first week at a new job configuring environments. Cloud development environments like GitHub CodeSpaces provide instant, consistent setups that mirror production systems used by several companies and major startups. Learning to develop in the cloud prepares you for modern development workflows and eliminates setup friction that kills productivity.

#### Task:&#x20;

* Create GitHub repository for your expense tracker project
* Launch CodeSpaces development environment from your repository
* Enable and configure GitHub Copilot for responsible AI assistance

#### <kbd>*Step 1: Github CodeSpaces Setup*</kbd>&#x20;

**Set up your expense tracker repository on GitHub:**

1. Navigate to [GitHub.com](https://github.com) and sign in to your account
2. Click the **"New"** button (green button) to create a new repository
3. **Repository name:** `expense-tracker`
4. **Description:** "Professional expense tracking application built with React, TypeScript, and AWS"
5. **Set to Public** (for course collaboration and portfolio visibility)
6. **Initialize with README** (check this box for easier CodeSpaces setup)
7. **Add .gitignore:** Select "Node" from the dropdown
8. **License:** MIT License (professional open-source standard)
9. Click **"Create repository"**

#### <kbd>*Step 2: Launch CodeSpaces Development Environment*</kbd>

**Open your cloud development environment:**

1. From your newly created `expense-tracker` repository page
2. Click the **"Code"** button (green dropdown)
3. Select the **"Codespaces"** tab
4. Click **"Create codespace on main"** or press `Cmd + .` (Mac) / `Ctrl + .` (Windows)
5. Wait 2-3 minutes for environment initialization
6. Explore the pre-configured VS Code environment in your browser

#### <kbd>*Step 3: Github Copilot Configuration*</kbd>

***Enable Copilot in you CodeSpace:***

```bash
# Copilot should be automatically available in CodeSpaces
# Press Ctrl+I (Cmd+I on Mac) to open Copilot Chat (you may need to do some configuration to allow Copilot to run)
# Press Tab to accept Copilot suggestions in code
```

**Professional Copilot Usage Guidelines:**

**Good Usage:**

* Writing boilerplate code with clear intent
* Generating test cases from functions
* Explaining complex code sections
* Learning new APIs with examples

**Poor Usage:**

* Accepting suggestions without understanding
* Letting AI write critical business logic unchecked
* Copy-pasting without adaptation

**Success Check:**&#x20;

* CodeSpaces environment loads successfully showing VS Code interface with file explorer, terminal access, and your repository files visible.
* Copilot chat opens with Ctrl+I/Cmd+I and suggestions appear as you type

***

### Section 2: Professional Documentation Creation

#### The Why

Good documentation is the difference between a 2-hour and 2-day onboarding experience. When you join a team at Google or a startup, the first thing you do is read the README and understand past technical decisions through [architecture decision records](https://github.com/joelparkerhenderson/architecture-decision-record) (ADRs). Professional developers don't just write code - they communicate decisions, context, and reasoning to future teammates (including future you). Documentation isn't overhead; it's how teams scale and how individual contributors become technical leaders.

#### Task:&#x20;

* Create professional README following industry standards
* Write your first Architecture Decision Record (ADR)
* Establish documentation habits that scale with team growth

#### <kbd>*Step 1: Professional README Creation*</kbd>

**Update the README into a comprehensive README:**

<pre class="language-markup"><code class="lang-markup"># Expense Tracker

## Overview
A full-stack expense tracking application built with React, TypeScript, 
and AWS services. Helps individuals track spending patterns and maintain budgets 
with intelligent categorization and analytics.

## Problem Statement
Young professionals and students struggle to track spending patterns effectively, 
leading to budget overshoots and poor financial decisions. Existing solutions are 
either too complex or lack the features needed for modern spending habits.

## Technical Architecture
- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS for responsive design
- **Backend**: Next.js API routes with AWS Lambda
- **Database**: PostgreSQL with Drizzle ORM
- **Cloud**: AWS (S3, Lambda, Aurora DSQL)
- **Testing**: Vitest with 70% coverage target
- **Deployment**: GitHub Actions CI/CD

## Prerequisites
- Node.js 18.17.0 or higher
- npm 9.6.7 or higher
- Git configured with your credentials
- GitHub account with Copilot access

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/[yourusername]/expense-tracker
   cd expense-tracker
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   ```bash
   cd .env.example .env.local
   # Add your confuguration values
   ```
4. Start development server:
   ```bash
   npm run dev
   ```
<strong>## Contributing
</strong>Please read our Contributing Guidelines and Code of Conduct before submitting PRs.

## Architecture Decision Records
See docs/ADR/ for technical decision documentation.

<strong>## License
</strong>MIT License - see LICENSE for details.
</code></pre>

#### <kbd>*Step 2: Professional README Creation*</kbd>

**Create ADR structure and first decision record:**

```bash
# Create ADR directory structure
mkdir -p docs/ADR
```

**Create `docs/ADR/ADR-001.md` :**

```markup
# ADR-001: Use TypeScript for Type Safety

## Status
Accepted

## Context
I needed to choose between JavaScript and TypeScript for our React application. 

**Requirements:**
- Catch errors early in development
- Improve code maintainability
- Support team collaboration
- Prepare students for industry standards

**Options considered:**
1. **JavaScript**: Familiar, quick to start, flexible
2. **TypeScript**: Type safety, better tooling, industry standard

## Decision
We will use TypeScript for all new code in this project.

**Rationale:**
- Prevents common runtime errors through compile-time checking
- Improves IDE support with autocomplete and refactoring
- Industry standard at 78% of companies according to State of JS 2024
- Better documentation through type definitions

## Consequences

**Positive:**
- Catch errors at compile time instead of runtime
- Better IDE support and autocomplete
- Self-documenting code through type definitions
- Easier refactoring and maintenance
- Industry-relevant skill development

**Negative:**
- Initial learning curve for team members unfamiliar with TypeScript
- Additional build complexity compared to plain JavaScript
- Slightly longer development time for simple features
- Need to learn type definitions for third-party libraries

**Mitigation:**
- Start with basic TypeScript features and gradually adopt advanced patterns
- Provide TypeScript resources and support during team learning
- Use `any` type sparingly for quick prototyping when needed

## Date
[Current Date]

## Participants
[Your Name] - Individual developer
```

**Success Check:**

* README includes all required sections with professional writing
* ADR follows standard format with clear decision justification.

***

### Section 3: Expense Tracker Project Initialization

**The Why**

Building projects the right way from the beginning sets you up for success as your application grows. Professional project structure, TypeScript configuration, and planning documentation prevent technical debt and make collaboration possible. When employers review your portfolio, they're not just looking at features - they're evaluating whether you can work on a team, make thoughtful technical decisions, and maintain code over time. Starting with professional practices from day one builds habits that distinguish senior developers from junior ones.

#### Task:&#x20;

* Initialize professional project structure
* Set up Git repository with meaningful commits
* Create development planning documentation

<kbd>**Step 1: Initialize React Project**</kbd>

**Create project structure:**

```bash
# Create new repository from template or initialize new project
npm create vite@latest expense-tracker -- --template react-ts
cd expense-tracker

# Install additional dependencies
npm install -D @types/node
```

**Project structure:**

*The below structure is NOT a direct copy of what your structure should be like. But, your structure should have at least theses folders/files.*

```
[codespace-name]/
├── docs/
│   ├── ADR/
│   │   └── ADR-001.md      (created above)
│   └── planning/
│       ├── roadmap.md      (create now)
│       └── standups/       (for weekly updates)
expense-tracker/            
├── .gitignore
├── README.md                
└── LICENSE
```

<kbd>**Step 2: Development Roadmap Creation**</kbd>

**Create `docs/planning/roadmap.md`:**

```markup
# Development Roadmap - Expense Tracker

## Phase 1: Foundation (Weeks 1-3)
- [x] Project setup with professional documentation
- [x] TypeScript configuration (ADR-001)
- [ ] Basic React components with TypeScript interfaces
- [ ] Tailwind CSS styling system
- [ ] Git workflow and commit standards

## Phase 2: Core Features (Weeks 4-6)
- [ ] Expense CRUD operations
- [ ] Category management system
- [ ] Form validation and error handling
- [ ] Local storage for data persistence
- [ ] Basic analytics dashboard

## Phase 3: Full-Stack Integration (Weeks 7-9)
- [ ] Next.js API routes setup
- [ ] PostgreSQL database integration
- [ ] User authentication system
- [ ] AWS Lambda functions
- [ ] Data migration from local storage

## Phase 4: Advanced Features (Weeks 10-12)
- [ ] DynamoDB for analytics data
- [ ] Advanced reporting and charts
- [ ] Export functionality
- [ ] Performance optimization
- [ ] AWS deployment

## Phase 5: Production & Polish (Week 13)
- [ ] 70% test coverage
- [ ] CI/CD pipeline
- [ ] Production deployment
- [ ] Final presentation preparation

## Success Criteria
- Professional code quality and documentation
- 70% minimum test coverage
- Deployed to AWS with monitoring
- Comprehensive README and ADRs
```

<kbd>**Step 3: Personal Standup Practice**</kbd>

```markup
# Standup - Week 1

## What I Completed
- [x] Set up GitHub CodeSpaces environment
- [x] Configured GitHub Copilot for responsible AI assistance
- [x] Created comprehensive project documentation (README, ADR-001)
- [x] Learned agile methodology fundamentals
- [x] Initialized professional project structure

## What I'm Working On
- [ ] Planning React component architecture
- [ ] Setting up TypeScript interfaces for expense data
- [ ] Creating initial wireframes for user interface
- [ ] Learning advanced Copilot features responsibly

## Blockers
- [ ] Need clarification on database schema requirements
- [ ] Unsure about optimal component structure patterns
- [ ] Want to understand ADR best practices for future decisions

## Learning Goals This Week
- [ ] Master TypeScript with React development
- [ ] Understand professional documentation standards
- [ ] Improve GitHub Copilot usage patterns
- [ ] Practice agile ceremony participation

## Notes
Today's focus on professional practices immediately changed how I think about 
development. Documentation isn't overhead - it's communication with future teammates 
and future me.

## AI Usage Reflection
**Effective Copilot Usage Today:**
- Generated boilerplate README structure, then customized content
- Helped explain TypeScript syntax in context
- Suggested project structure improvements

**Manual Coding Preferred:**
- Writing ADR content (requires human reasoning about trade-offs)
- Making architectural decisions (needs understanding of requirements)
- Creating project roadmap (requires domain knowledge and planning)
```

**Success Checks:**

* Professional project structure created with comprehensive documentation
* Development roadmap shows 13-week planning
* Personal standup demonstrates agile practice understanding

***

### Section 4: Git Workflow & Professional Commits

**The Why**

Your Git history is your professional story. When teams review code, hire developers, or debug production issues, they read commit messages to understand what happened and why. Meaningful commits with clear messages aren't just good practice,  they're essential communication tools. Professional developers use Git not just for version control, but for documenting their thought process and making their code changes reviewable and understandable by teammates.

**Task:**

* Practice professional commit message patterns
* Implement structured Git workflow for documentation
* Create meaningful commit history that tells your project story

#### <kbd>Step 1: Commit Professional Documentation</kbd>

**Add the documentation (make sure you're in the root):**

```bash
# Check current repository status
git status

# Add your professional documentation files
git add .

# Create meaningful commit for documentation setup
git commit -m "docs: establish comprehensive project documentation

- Add professional README with architecture overview and setup instructions
- Create ADR-001 documenting TypeScript adoption decision with context
- Set up documentation structure with ADR templates and planning directory
- Add development roadmap outlining 13-week development timeline
- Include personal standup template for agile practice development

Provides foundation for professional development practices and team collaboration"

# Push documentation to remote repository
git push origin main
```

**Professional Commit Message Format:**

```
type(scope): brief description

- Detailed bullet points explaining changes
- Focus on why, not just what
- Include relevant context for future developers

Additional context or breaking changes if needed
```

**Success Check:**&#x20;

* Repository contains meaningful commit history with professional commit messages&#x20;
* All documentation is committed and pushed to GitHub
* Commit messages follow conventional commit format with clear explanations of changes and context.

***

### Optional Challenge: Advanced Professional Setup

For students who completed setup quickly:

**Team Leadership:**

* Help 2-3 classmates configure their CodeSpaces and Copilot
* Review and provide feedback on teammate's ADRs
* Share best practices discovered during setup

**Configuration Enhancement:**

* Research and configure additional useful CodeSpaces settings
* Set up automated code formatting and linting
* Configure GitHub repository with issue templates and PR templates

**Documentation Excellence:**

* Create additional ADRs for tool choices (Vite vs Create React App, Tailwind vs styled-components)
* Write contribution guidelines for future team members
* Document your personal development workflow discoveries

***

### Resources for Continued Learning

#### Essential Documentation

* [GitHub Copilot Documentation](https://docs.github.com/copilot) - Responsible AI assistance guidelines
* [ADR Templates](https://adr.github.io/) - Architecture decision record best practices
* [Conventional Commits](https://www.conventionalcommits.org/) - Commit message standards
* [README.so](https://readme.so/) - Professional README template generator

#### Professional Development

* [Agile Methodology Guide](https://business.adobe.com/blog/basics/agile) - Team collaboration frameworks
* [TypeScript with React](https://react-typescript-cheatsheet.netlify.app/) - Type safety patterns
* [CodeSpaces Documentation](https://docs.github.com/codespaces) - Cloud development environments

#### Community & Support

* [GitHub Community](https://github.community/) - Professional development discussions
* [TypeScript Community](https://www.typescriptlang.org/community) - Language-specific support
* [React Documentation](https://react.dev/) - Official React learning resources
