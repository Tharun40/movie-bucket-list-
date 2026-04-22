# 🎬 Movie Bucket List

![React](https://img.shields.io/badge/React-19.2.0-blue?style=flat-square&logo=react)
![Vite](https://img.shields.io/badge/Vite-7.2.4-purple?style=flat-square&logo=vite)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A modern web application for tracking your personal movie collection and managing your movie bucket list.

**🌐 Live Demo:** [https://movie-bucket-list-sand.vercel.app](https://movie-bucket-list-sand.vercel.app)

---

## ✨ Features

- 🔐 User authentication and personalized profiles
- 🎥 Add, remove, and organize movies in your bucket list
- 🔍 Search for movies using OMDb and TMDB APIs
- ⭐ Rate and review movies
- 📱 Fully responsive design (mobile, tablet, desktop)
- 🎨 Beautiful UI with smooth animations (Framer Motion)
- 🚀 Lightning-fast performance with Vite

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **React 19.2.0** | Frontend framework |
| **Vite 7.2.4** | Build tool & dev server |
| **React Router DOM 7.13.0** | Client-side routing |
| **Framer Motion 12.29.2** | Smooth animations |
| **Lucide React 0.563.0** | Icon library |
| **JavaScript (67.3%)** | Primary language |
| **CSS (31.8%)** | Styling |

---

## 📦 Installation

### Prerequisites

- Node.js v16 or higher
- npm or yarn
- Git

### Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Tharun40/movie-bucket-list-.git
   cd movie-bucket-list-
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   ```bash
   cp .env.example .env.local
   ```
   
   Edit `.env.local` and add your API keys:
   ```
   VITE_OMDB_API_KEY=your_omdb_api_key
   VITE_TMDB_API_KEY=your_tmdb_api_key
   ```

   **Get API Keys:**
   - **OMDb API:** https://www.omdbapi.com/apikey.aspx (Free tier available)
   - **TMDB API:** https://www.themoviedb.org/settings/api (Free registration required)

4. **Start development server:**
   ```bash
   npm run dev
   ```
   
   Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🚀 Deployment

### Deploy to Vercel (Recommended)

1. Push your code to GitHub
2. Visit [Vercel](https://vercel.com) and sign in with GitHub
3. Click "New Project" and import your repository
4. Add environment variables in Vercel:
   - `VITE_OMDB_API_KEY`
   - `VITE_TMDB_API_KEY`
5. Click "Deploy"

### Deploy to Netlify

1. Visit [Netlify](https://netlify.com)
2. Click "Add new site" → "Import an existing project"
3. Connect your GitHub repository
4. Build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
5. Add environment variables and deploy

For detailed instructions, see [DEPLOY.md](./DEPLOY.md)

---

## 📋 Available Scripts

```bash
# Development
npm run dev          # Start development server

# Production
npm run build        # Build for production
npm run preview      # Preview production build

# Code Quality
npm run lint         # Run ESLint
```

---

## 📁 Project Structure

```
movie-bucket-list-/
├── src/
│   ├── main.jsx              # Application entry point
│   ├── App.jsx               # Root component
│   ├── components/           # Reusable components
│   ├── pages/                # Page components
│   ├── hooks/                # Custom React hooks
│   └── styles/               # CSS files
├── public/                   # Static assets
├── index.html                # HTML template
├── package.json              # Dependencies & scripts
├── vite.config.js            # Vite configuration
├── eslint.config.js          # ESLint rules
├── .env.example              # Environment variables template
├── DEPLOY.md                 # Deployment guide
└── README.md                 # This file
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository**
   ```bash
   Click the "Fork" button on GitHub
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Make your changes**
   - Write clean, readable code
   - Follow the existing code style
   - Test your changes locally
   - Run ESLint: `npm run lint`

4. **Commit with clear messages**
   ```bash
   git commit -m "feat: Add amazing feature"
   ```

5. **Push to your branch**
   ```bash
   git push origin feature/amazing-feature
   ```

6. **Open a Pull Request**
   - Describe your changes clearly
   - Reference related issues (#123)
   - Wait for review and feedback

### Commit Message Convention

- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation
- `style:` for formatting
- `refactor:` for code restructuring
- `test:` for tests

---

## 📄 License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2026 Tharun40

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

See [LICENSE](./LICENSE) for the full text.

---

## 🐛 Issues & Support

- **Found a bug?** Open an [issue](https://github.com/Tharun40/movie-bucket-list-/issues)
- **Have a suggestion?** [Discussions](https://github.com/Tharun40/movie-bucket-list-/discussions)
- **Need help?** Check existing issues or start a discussion

---

## 👨‍💻 Author

**Tharun40**
- GitHub: [@Tharun40](https://github.com/Tharun40)
- Email: tharunss40@gmail.com

---

## 🙏 Acknowledgments

- [React](https://react.dev) - UI library
- [Vite](https://vitejs.dev) - Build tool
- [Framer Motion](https://www.framer.com/motion) - Animation library
- [OMDb API](https://www.omdbapi.com) - Movie data
- [TMDB API](https://www.themoviedb.org) - Movie database

---

## 📈 Project Stats

- **Language Composition:**
  - JavaScript: 67.3%
  - CSS: 31.8%
  - HTML: 0.9%
- **Repository Created:** February 2, 2026
- **Live Demo:** [https://movie-bucket-list-sand.vercel.app](https://movie-bucket-list-sand.vercel.app)

---

**Made with ❤️ by Tharun40**
