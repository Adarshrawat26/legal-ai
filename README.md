<div align="center">

# ⚖️ Legal AI

![Category](https://img.shields.io/badge/Category-Scalable_Product-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Next.js_16-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

> Your intelligent legal assistant — ask any legal question and get clear, instant AI-powered answers.

</div>

---

## 📋 Overview

Legal AI is a conversational AI chatbot built for legal Q&A. Users type legal questions into a clean chat interface and receive AI-generated responses via a `/api/chat` backend route. The app handles real-time message state, animated loading indicators with rotating states (generating → thinking → processing), and graceful error handling — making complex legal topics approachable for everyday users. Designed to scale into a full legal SaaS product.

## 🚀 Category & Code Quality

| Attribute | Rating |
|-----------|--------|
| 🏢 **Category** | 🚀 Scalable Product |
| ⭐ **Code Quality** | ⭐⭐⭐⭐☆ (4/5) |
| 🔥 **Completion** | ~75% |
| 💼 **Industry Fit** | LegalTech / SaaS |

## ✨ Features

- ✅ Real-time chat interface with user and assistant message threads
- ✅ Animated loading states (generating / thinking / processing) for better UX
- ✅ `/api/chat` API route ready for AI model integration
- ✅ Graceful error handling with user-friendly fallback messages
- ✅ Auto-scroll to latest message on new responses
- ✅ Responsive, accessible UI built with Tailwind CSS 4

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16, React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4 |
| API | Next.js App Router API Routes |
| Linting | ESLint 9 + eslint-config-next |

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- An AI API key (OpenAI, Anthropic, etc.) for the `/api/chat` route

### Installation

```bash
git clone https://github.com/Adarshrawat26/legal-ai
cd legal-ai
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

> **Note:** Wire up your preferred AI provider in `app/api/chat/` to enable live responses.

## 📈 Roadmap — What Can Be Built Next

- [ ] User authentication (Clerk or NextAuth) for personalized conversation history and saved sessions
- [ ] Document upload and analysis — drag-and-drop contracts, leases, or court filings for AI review
- [ ] Legal domain routing — specialize responses by domain (criminal, civil, IP, employment, family law)
- [ ] Subscription model with free tier (limited queries) and pro tier (unlimited + document analysis)
- [ ] Lawyer referral system — connect users to verified attorneys when AI reaches the limits of safe advice
- [ ] Citation engine — reference actual case law and statutes to back AI-generated answers

## 🤝 Contributing

Contributions are welcome! Feel free to open issues and PRs.

---

<div align="center">
Made with ❤️ by <a href="https://github.com/Adarshrawat26">Adarshrawat26</a>
</div>
