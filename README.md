# Task 13 – Build a Full Feature with an Agent

## 📌 Project Overview

This project demonstrates how an AI coding agent can be used to plan, develop, test, and review a complete software feature.

A **Student Directory Application** is developed using React, TypeScript, and Tailwind CSS. The application allows users to view student records, search for students, and filter records using multiple criteria.

The development process follows an agentic coding workflow, where AI assists with planning, implementation, testing, and code review. Every AI-generated change is manually reviewed and verified before acceptance.

The main objective is to understand how AI agents can improve software development productivity while maintaining developer control and code quality.

## 🎯 Objectives

- Understand agentic software development.
- Create a development plan before coding.
- Build a complete Student Directory application.
- Implement search functionality.
- Implement multiple filtering options.
- Develop reusable React components.
- Use TypeScript for type safety.
- Test application functionality using Vitest and React Testing Library.
- Review code changes and identify potential issues.
- Document AI-generated changes and developer corrections.

## ✨ Application Features

### 1. Student Directory Table

- Display student records in a professional table.
- Show student name, email, student ID, department, year of study, and status.
- Present student information in an organized format.

### 2. Student Search

Users can search students using:

- Student name.
- Email address.
- Student ID.

Search results update according to the entered keyword.

### 3. Department Filter

Filter students based on their department.

Example departments:

- Computer Science
- Information Technology
- Electronics
- Mechanical Engineering

### 4. Student Status Filter

Filter students according to their current status.

| Status | Description |
|---|---|
| Active | Currently active students |
| Inactive | Currently inactive students |

### 5. Year of Study Filter

Filter students based on their academic year.

- First Year
- Second Year
- Third Year
- Fourth Year

### 6. Combined Filters

Users can apply multiple filters simultaneously.

For example:

- Search for a student by name.
- Select Computer Science department.
- Select Active status.
- Select Third Year.

The application displays only students matching all selected conditions.

### 7. Clear Filters

A Clear Filters button resets all search and filter selections.

### 8. Matching Student Count

Display the total number of students matching the selected search and filter conditions.

### 9. Empty State

Display a useful message when no student records match the selected criteria.

### 10. Responsive Interface

The application is designed to support desktop, tablet, and mobile screens.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | User interface development |
| TypeScript | Type-safe programming |
| Tailwind CSS | Responsive styling |
| Local Sample Data | Student records |
| Vitest | Unit testing |
| React Testing Library | Component testing |
| Vite | Development server and build tool |
| AI Coding Agent | Planning, coding, and review assistance |

## 📂 Project Structure

```text
Task_13_Build_A_Full_Feature_With_An_Agent/
│
├── README.md
├── package.json
├── index.html
├── learning_notes.md
├── ai_usage.md
│
├── src/
│   ├── App.tsx
│   │
│   ├── components/
│   │   ├── StudentTable.tsx
│   │   ├── SearchBar.tsx
│   │   └── FilterPanel.tsx
│   │
│   ├── data/
│   │   └── students.ts
│   │
│   ├── types/
│   │   └── student.ts
│   │
│   └── utils/
│       └── studentFilters.ts
│
├── tests/
│   ├── studentFilters.test.ts
│   └── App.test.tsx
│
└── docs/
    ├── implementation_plan.md
    ├── diff_review.md
    └── review_notes.md
```

## ⚙️ Installation Instructions

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd Task_13_Build_A_Full_Feature_With_An_Agent
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the Student Directory application.

## ▶️ Execution Instructions

After installing the dependencies, execute:

```bash
npm run dev
```

The application will run using the Vite development server.

To create a production build:

```bash
npm run build
```

## 🧪 Testing Instructions

This project uses Vitest and React Testing Library to verify the application's functionality.

Run all tests:

```bash
npm run test
```

### Test Cases

| Test Case | Expected Result |
|---|---|
| Search by student name | Matching students displayed |
| Search by email | Matching students displayed |
| Search by student ID | Matching students displayed |
| Filter by department | Selected department displayed |
| Filter by status | Matching status displayed |
| Filter by study year | Matching year displayed |
| Apply multiple filters | Only matching records displayed |
| No matching records | Empty state displayed |
| Clear filters | All filters reset |
| Student count | Correct matching count displayed |

### Testing Results

Update this section after running the actual test suite.

```text
Test Framework: Vitest

Unit Tests:
studentFilters.test.ts

Component Tests:
App.test.tsx

Result: Update with actual test results.
```

## 🖥️ Screenshots

Add screenshots of the completed application here.

### Student Directory Dashboard

![Student Directory Dashboard](screenshots/student-directory.png)

### Search and Filter Functionality

![Search and Filter](screenshots/search-filter.png)

### Empty Search Results

![Empty State](screenshots/empty-state.png)

*Note: Add the screenshots folder and actual application screenshots before publishing. The image paths above are placeholders.*

## 🤖 Agentic Development Workflow

This project follows a structured AI-assisted development workflow.

### Step 1 – Planning

Before implementation, an AI coding agent helps prepare a development plan.

The plan includes:

- Project requirements.
- Component structure.
- Data structure.
- Implementation steps.
- Test strategy.
- Possible edge cases.

File: `docs/implementation_plan.md`

### Step 2 – Implementation

The AI coding agent assists in building the Student Directory application.

Implementation includes:

- React components.
- TypeScript interfaces.
- Student sample data.
- Search functionality.
- Individual filters.
- Combined filters.
- Responsive UI.

### Step 3 – Diff Review

Every modified file is reviewed before accepting the changes.

The review checks:

- Correctness of implementation.
- Unnecessary code changes.
- TypeScript errors.
- Incorrect filtering logic.
- Code duplication.
- Potential bugs.

File: `docs/diff_review.md`

### Step 4 – Testing

The application is tested using Vitest and React Testing Library.

Testing covers:

- Search functionality.
- Individual filters.
- Combined filtering.
- Empty results.
- Clear filters.
- Student count.

### Step 5 – Review Documentation

The development process is documented, including AI suggestions, accepted changes, rejected suggestions, discovered bugs, and manual corrections.

File: `docs/review_notes.md`

## 🔍 Code Review and Quality Checks

The following points are verified during development:

- [ ] Development plan created before coding.
- [ ] TypeScript types properly defined.
- [ ] React components are reusable.
- [ ] Search works for name, email, and student ID.
- [ ] Department filtering works.
- [ ] Student status filtering works.
- [ ] Year filtering works.
- [ ] Multiple filters work together.
- [ ] Clear filters resets selections.
- [ ] Student count is accurate.
- [ ] Empty state is displayed correctly.
- [ ] Responsive layout is verified.
- [ ] All test cases are executed.
- [ ] Every code change is reviewed.
- [ ] AI-generated suggestions are verified.

## 👨‍💻 Developer Responsibility

AI coding agents can generate code and complete development tasks quickly. However, developers remain responsible for the quality and correctness of the application.

Developers must:

1. Understand the generated code.
2. Review every modified file.
3. Verify the implementation against requirements.
4. Identify unnecessary or incorrect changes.
5. Run tests before accepting changes.
6. Check for bugs and edge cases.
7. Ensure the application is responsive.
8. Reject suggestions that do not meet project requirements.
9. Document important corrections and decisions.

**An AI coding agent can assist with development, but it cannot replace developer judgment and responsibility.**

## 📚 What I Learned

Through this project, I learned:

- How AI coding agents assist in software development.
- How to prepare a development plan before coding.
- How to develop React applications using TypeScript.
- How to create reusable React components.
- How to implement search and multiple filters.
- How to work with local sample data.
- How to build responsive interfaces using Tailwind CSS.
- How to test applications using Vitest.
- How to review code changes and identify bugs.
- Why every AI-generated change must be verified.
- How to document the complete agentic development workflow.

## 🤖 AI Usage Disclosure

AI coding tools were used to assist with:

- Preparing the implementation plan.
- Generating React and TypeScript code.
- Creating reusable UI components.
- Implementing search and filtering functionality.
- Generating test cases.
- Identifying potential bugs.
- Preparing project documentation.

AI-generated suggestions were reviewed and evaluated before acceptance. Manual corrections were made wherever necessary to ensure the implementation matched the requirements.

The developer remains responsible for verifying the final application, reviewing code changes, and ensuring that all tests pass.

## 🏁 Conclusion

This project demonstrates how an AI coding agent can help build a complete application feature through planning, implementation, testing, and code review.

The Student Directory application provides search, filtering, combined filtering, student counts, and responsive functionality.

The project highlights an important principle of modern software development:

**AI can write code, but developers must understand, review, test, and take responsibility for the code they deliver.**

---

**Project:** Task 13 – Build a Full Feature with an Agent

**Domain:** AI-Assisted Software Development

**Frontend:** React + TypeScript

**Styling:** Tailwind CSS

**Testing:** Vitest + React Testing Library

**Data Source:** Local Sample Data
