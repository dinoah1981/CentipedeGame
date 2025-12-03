# 🐛 The Centipede Game

An interactive, classroom-friendly simulation of the classic **Centipede Game** from game theory and behavioral economics.

## 🎮 Play Now

**[Play the Game](https://YOUR-USERNAME.github.io/centipede-game/)** ← Update with your GitHub username!

## 📖 About the Centipede Game

The Centipede Game is a famous thought experiment in game theory that demonstrates the tension between **individual rationality** and **mutual cooperation**.

### How It Works

1. **Two players take turns** deciding whether to **PASS** or **TAKE**
2. **PASS**: The pot doubles, but your opponent gets the next choice
3. **TAKE**: The game ends. The taker gets 75% of the pot, the other player gets 25%
4. **Final round**: If both players pass through all 6 rounds, the pot is split evenly

### The Dilemma

- The **rational strategy** (according to backward induction) is to TAKE immediately on round 1
- But if both players cooperate and keep passing, they can **both earn more**!
- This creates a fascinating tension between trust and self-interest

## 🏫 Using in the Classroom

This game is perfect for teaching:
- **Game theory basics**
- **Backward induction**
- **Trust and cooperation**
- **Nash equilibrium vs Pareto optimality**

### Suggested Activities

1. **Pair students up** and have them play several rounds
2. **Discuss results**: Did anyone cooperate all the way? Who took early?
3. **Analyze strategies**: What's the "rational" move? What actually happened?
4. **Compare outcomes**: Which pairs earned the most total coins?

## 🚀 Deploying to GitHub Pages

### Option 1: Quick Deploy (Recommended)

1. **Fork this repository** or create a new one
2. Upload `index.html` to your repository
3. Go to **Settings** → **Pages**
4. Under "Source", select **Deploy from a branch**
5. Choose **main** branch and **/ (root)** folder
6. Click **Save**
7. Your game will be live at `https://YOUR-USERNAME.github.io/REPO-NAME/`

### Option 2: Manual Upload

1. Create a new repository on GitHub
2. Click **"Add file"** → **"Upload files"**
3. Drag and drop `index.html`
4. Commit the changes
5. Enable GitHub Pages (see step 3-6 above)

## 📱 Features

- ✅ **No installation required** - runs in any browser
- ✅ **Mobile-friendly** - works on tablets and phones
- ✅ **Visual feedback** - animated centipede tracks progress
- ✅ **Clear payoffs** - students see what happens with each choice
- ✅ **Reset button** - quickly start new games

## 🎨 Customization

Want to modify the game? Here are some easy tweaks in `index.html`:

```javascript
// Change these values near the top of the <script> section:
const TOTAL_ROUNDS = 6;    // Number of rounds (try 4, 8, or 10!)
const INITIAL_POT = 4;     // Starting pot size
```

## 📚 Educational Resources

- [Wikipedia: Centipede Game](https://en.wikipedia.org/wiki/Centipede_game)
- [Game Theory 101 - The Centipede Game](https://gametheory101.com/courses/game-theory-101/)

## 📄 License

MIT License - Feel free to use, modify, and share in your classroom!

---

Made with ❤️ for economics education
