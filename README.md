# Library Management System
**Powered by VighnoTech**

A Next.js 14 library management system built to match the VighnoTech design exactly.

---

## 🚀 Setup Instructions

### Prerequisites
- Node.js 18+ installed
- npm or yarn

### 1. Install Dependencies

```bash
cd library-management
npm install
```

### 2. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 3. Build for Production

```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
library-management/
├── app/
│   ├── globals.css          # All global styles
│   ├── layout.tsx           # Root layout
│   ├── page.tsx             # Redirects to /login
│   ├── login/
│   │   └── page.tsx         # Login page (Screenshots 1 & 2)
│   ├── dashboard/
│   │   ├── layout.tsx       # Dashboard layout with sidebar
│   │   ├── page.tsx         # Dashboard / Issue Books (Screenshot 3)
│   │   └── requests/
│   │       └── page.tsx     # Requests tab (Screenshot 4)
│   ├── books/
│   │   ├── layout.tsx
│   │   └── page.tsx         # Books List - All Books + Periodicals (Screenshots 6 & 7)
│   ├── students/
│   │   ├── layout.tsx
│   │   ├── page.tsx         # Student Profile view (Screenshot 9)
│   │   └── [id]/
│   │       └── page.tsx     # Student Edit profile (Screenshot 10)
│   ├── fees-penalties/
│   │   ├── layout.tsx
│   │   └── page.tsx         # Fees & Penalties (Screenshot 8)
│   ├── visit-log/
│   │   ├── layout.tsx
│   │   └── page.tsx         # Visit Log
│   └── reports/
│       ├── layout.tsx
│       └── page.tsx         # Reports with charts (Screenshot 5)
├── components/
│   └── layout/
│       ├── Sidebar.tsx      # Left dark sidebar
│       └── TopBar.tsx       # Top navigation bar
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

## 🎨 Pages Overview

| Route | Page | Screenshot |
|-------|------|-----------|
| `/login` | Login page | 1, 2 |
| `/dashboard` | Dashboard + Issue Books | 3 |
| `/dashboard/requests` | Book Requests | 4 |
| `/reports` | Reports with charts | 5 |
| `/books` | Books List (All + Periodicals) | 6, 7 |
| `/fees-penalties` | Fees & Penalties | 8 |
| `/students` | Student Profile | 9 |
| `/students/[id]` | Edit Student Profile | 10 |
| `/visit-log` | Visit Log | - |

---

## 🛠 Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS + Custom CSS
- **Charts**: Recharts
- **Icons**: Inline SVGs (matches original design)
