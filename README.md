# MonadFlix 🎬

A Netflix-style discovery platform for the Monad ecosystem, featuring 250+ projects with smart categorization and an immersive browsing experience.

![MonadFlix Banner](https://placehold.co/1200x400/836EF9/FFFFFF/png?text=MonadFlix)

## 🌟 Features

- **Netflix-Inspired UI** - Familiar, intuitive interface with smooth animations
- **250+ Projects** - Comprehensive Monad ecosystem directory
- **Smart Categorization** - Auto-categorized into DeFi, Wallets, NFTs, Gaming, Bridges, Infrastructure, AI, and more
- **Real-time Search** - Search by project name, URL, or keywords
- **My List** - Save favorite projects with localStorage persistence
- **Category Navigation** - Quick filter by category
- **Wallet Integration** - Connect wallet with Monad Testnet support
- **Responsive Design** - Works perfectly on desktop and mobile
- **Animated Intro** - Cool Monad logo intro on first visit

## 🚀 Quick Start

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, or Edge)
- Python 3 (for local server) or any static file server

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Kimzimi/monadflix.git
cd monadflix
```

2. Start a local server:
```bash
# Using Python 3
python3 -m http.server 8000

# Or using Python 2
python -m SimpleHTTPServer 8000

# Or using Node.js
npx serve
```

3. Open your browser and navigate to:
```
http://localhost:8000
```

## 📁 Project Structure

```
monadflix/
├── index.html          # Main application (React via CDN)
├── monad.png          # Logo image
├── README.md          # This file
└── .gitignore         # Git ignore rules
```

## 🎨 Technologies Used

- **React 18** - UI framework (loaded via CDN)
- **Tailwind CSS** - Styling (via CDN)
- **Vanilla JavaScript** - No build tools required
- **LocalStorage** - For My List persistence
- **SessionStorage** - For intro state management

## 🔍 Features Deep Dive

### Auto-Categorization
Projects are automatically categorized based on their name and URL:
- **DeFi & Trading** - DEXs, lending, staking, yield
- **Wallets** - All wallet solutions
- **NFT & Art** - NFT marketplaces and collections
- **Gaming** - Blockchain games
- **Bridges** - Cross-chain solutions
- **Infrastructure** - Oracles, APIs, data services
- **AI & Agents** - AI-powered tools
- **Others** - Everything else

### Search Functionality
Search works across:
- Project names
- URLs
- Descriptions

### My List
- Click the `+` button on any project card to add to your list
- Click the `✓` button to remove
- Persists across browser sessions using localStorage
- Access via "My List" in navigation

### Wallet Connection
- One-click wallet connection
- Auto-detects Monad Testnet
- Prompts to add/switch network if needed
- Shows connection status

## 🎯 Data Source

All project data is sourced from the official [Monad Ecosystem repository](https://github.com/portdeveloper/monad-ecosystem/blob/main/data/projects.json).

## 🛠️ Customization

### Adding New Projects
Edit the `ALL_PROJECTS` array in `index.html` (around line 136):

```javascript
const ALL_PROJECTS = [
  {"name": "Your Project", "url": "https://yourproject.com"},
  // ... more projects
];
```

### Changing Colors
Update the `COLORS` array (around line 502) to customize card background colors.

### Modifying Categories
Edit the `CATEGORIES` array (around line 540) to add/remove categories.

## 🌐 Deployment

### Vercel
```bash
vercel --prod
```

### Netlify
```bash
netlify deploy --prod --dir .
```

### GitHub Pages
1. Go to repository Settings
2. Navigate to Pages
3. Select main branch
4. Save

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Monad team for the amazing ecosystem
- Netflix for UI inspiration
- All projects listed in the directory

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Built for the Monad community** 💜

[Live Demo](#) | [Report Bug](https://github.com/Kimzimi/monadflix/issues) | [Request Feature](https://github.com/Kimzimi/monadflix/issues)
