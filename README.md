# 🍭 Cotton Land — Deploy to Vercel

## Project Structure
```
cotton-land/
├── public/
│   ├── index.html
│   ├── assets/
│   │   ├── purple.png
│   │   ├── pink.png
│   │   ├── golden.png
│   │   └── mint.png
│   └── videos/
│       ├── hero.mp4
│       └── rotating.mp4
└── vercel.json
```

## Deploy Steps

### 1. Push to GitHub
```bash
cd cotton-land
git init
git add .
git commit -m "🍭 Cotton Land launch"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cotton-land.git
git push -u origin main
```

### 2. Deploy on Vercel
1. Go to https://vercel.com/new
2. Import the `cotton-land` GitHub repo
3. Click **Deploy** — no settings needed
4. Live in ~60 seconds ✅
