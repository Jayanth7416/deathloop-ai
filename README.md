# DeathLoop AI

**The game that learns how you fail.**

An AI-powered roguelike dungeon crawler where every death teaches the game your weaknesses. The more you die, the smarter it gets.

## Features

- **Adaptive AI** - Game tracks your playstyle and spawns enemies to counter it
- **5 Enemy Types** - Slimes, Ghosts, Brutes, Spitters, and Dashers
- **Procedural Dungeons** - New layout every floor
- **Shareable Deaths** - Generate death cards to share on social media
- **Skin Shop** - Earn coins and unlock cosmetic skins
- **Cross-Platform** - Web, Android, and iOS

## Play Now

**Web:** [deathloop-ai.vercel.app](https://deathloop-ai.vercel.app)

## Development

### Prerequisites
- Node.js 18+
- Android Studio (for Android builds)
- Xcode (for iOS builds, Mac only)

### Setup
```bash
npm install
```

### Run Web (Development)
```bash
npx serve www
```

### Build for Android
```bash
npx cap sync android
npx cap open android
# Build APK in Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s)
```

### Build for iOS
```bash
npx cap sync ios
npx cap open ios
# Build in Xcode
```

## Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

## Project Structure

```
deathloop-ai/
├── www/                    # Web assets (deployed to Vercel)
│   └── index.html         # Complete game (single file)
├── android/               # Android native project
├── ios/                   # iOS native project
├── capacitor.config.json  # Capacitor configuration
├── package.json           # Node dependencies
└── vercel.json           # Vercel deployment config
```

## Monetization

The game includes a coin/skin system ready for monetization:
- Players earn coins by killing enemies and clearing floors
- Skins can be purchased with coins
- Ready for in-app purchases integration (RevenueCat recommended)

## Tech Stack

- **Game Engine:** Vanilla JavaScript + Canvas API
- **Mobile:** Capacitor (iOS/Android)
- **Hosting:** Vercel
- **Sound:** Web Audio API
- **Haptics:** Capacitor Haptics plugin

## License

MIT
