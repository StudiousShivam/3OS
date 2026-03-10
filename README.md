# Card Game Companion 🃏

A digital scorekeeper and round manager for multiplayer card games with dynamic team discovery, bidding, and real-time scoring.

## Features

✨ **3-15 Player Support** - Scales from small gatherings to large parties  
🎯 **Smart Bidding System** - Automatic minimum bid calculation based on deck count  
👥 **Dynamic Teams** - Players form teams through called cards, revealed during play  
🎮 **Drag-and-Drop UI** - Intuitive player assignment to called cards  
📊 **Real-Time Scoring** - Tracks points across multiple rounds  
🏆 **Leaderboard** - Final rankings and player statistics  
📱 **Share Results** - WhatsApp sharing with screenshot export  
📈 **Game Summary** - Round-by-round point breakdown with totals  
🎨 **Beautiful Design** - Poker table themed interface with smooth animations  

## How to Play

### The Basics
1. **Bidding** - One player bids on how many points their team will score
2. **Team Formation** - Bidder calls specific cards; whoever holds them becomes teammates
3. **Gameplay** - Play cards normally; teams are revealed as called cards appear
4. **Scoring** - Points awarded based on bid outcome and actual points captured

### Point Values
- Ace, King, Queen, Jack: **10 points** each
- 5: **5 points**
- 3 of Spades: **30 points**
- All other cards: **0 points**

## Getting Started

1. Open `CardCompanion.html` in a web browser
2. Select number of decks (1-3) and players (3-15)
3. Enter player names
4. Deal cards equally among players
5. Play rounds and let the app handle scoring

## Game Flow

```
Setup → Player Names → Round Setup → Bidding → Team Selection 
→ Play Board (Drag Players) → Finish Round → Results 
→ Next Round or Leaderboard
```

## Technical Details

- **Pure JavaScript** - No frameworks or dependencies
- **Client-Side Only** - All data stored in browser
- **Responsive Design** - Works on desktop and mobile
- **Clean Architecture** - Separation between GameEngine, GameState, and UI

### Key Components
- **GameEngine** - All game logic and calculations
- **GameState** - Central data store for all game information
- **Views** - Pure UI rendering functions

## Installation

No installation needed! Simply:
1. Download `CardCompanion.html`
2. Open in any modern web browser
3. Start playing

## Browser Support

Works on all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Features Explained

### Dynamic Team Creation
Teams are unknown at the start. The bidder calls cards (e.g., "Ace of Spades", "9 of Hearts"), and whoever holds those cards becomes their teammate. This creates tension and strategy!

### Smart Calling System
- **3 players**: 1v2 (0 called cards)
- **4-5 players**: 2v2/2v3 (1 called card)
- **6-7 players**: 3v3/3v4 (2 called cards)
- **8-15 players**: Automatically calculated

### Share & Summary
- **WhatsApp Sharing** - Take a screenshot of the final leaderboard and share
- **Game Summary** - View all round scores, deltas, and final totals in a detailed table

## Tips

💡 **Strategy** - Bid carefully; bidding too high can lose you points  
💡 **Teams** - Call cards strategically to build strong teams  
💡 **Play** - Physical card play is crucial; the app only manages scoring  
💡 **Multiple Decks** - For larger groups, add more decks for more points and cards  

## License

Open source - Feel free to use, modify, and share!

## Contributing

Found a bug or have a feature idea? Feel free to contribute!

---

**Made for card game enthusiasts who want to focus on playing, not scorekeeping.** 🎉
