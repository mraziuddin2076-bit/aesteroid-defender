# Asteroid Defender 🚀

A free, browser-based space shooter game with a professional landing page. Play directly in your browser with no downloads, no ads, and no sign-ups required!

## 📁 Files Included

- **index.html** - Beautiful landing page with features, gameplay guide, and links to the game
- **game.html** - The actual playable Asteroid Defender game
- **spaceshooter.html** - Standalone game file (optional, for GitHub releases)
- **README.md** - This file

## 🎮 Game Features

✅ **Fast-Paced Gameplay** - Defend your ship from incoming asteroids  
✅ **Progressive Difficulty** - Each level gets harder with more asteroids  
✅ **Power-Ups** - Collect bonuses for rapid fire and extra lives  
✅ **Beautiful Graphics** - Glowing effects and particle explosions  
✅ **Mobile Friendly** - Works on desktop, tablet, and mobile  
✅ **100% Free** - No ads, no microtransactions, no sign-ups  
✅ **Fully Self-Contained** - Single HTML files, no external dependencies  

## 🕹️ How to Play

1. **Move Your Ship** - Use arrow keys or mouse to control the spaceship
2. **Shoot Asteroids** - Press SPACE or click to shoot
3. **Break Them Up** - Large asteroids split into smaller ones
4. **Collect Power-Ups** - Grab bonuses for advantages
5. **Survive Waves** - Each wave gets progressively harder
6. **Chase High Scores** - Beat your previous records!

### Controls
- **Move Left/Right**: Arrow Keys or Mouse
- **Shoot**: Spacebar or Click
- **Mobile**: Touch controls supported

## 🚀 Quick Start (Local)

1. **Download all files** to a folder
2. **Open index.html** in your web browser
3. **Click "Play Now"** to start playing!

That's it! No server needed, no installation required.

## 📤 Deploy to GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [github.com/new](https://github.com/new)
2. Create a **public** repository
3. Name it anything you like (e.g., `asteroid-defender`)
4. Click "Create repository"

### Step 2: Upload Your Files
**Option A: Using GitHub's Web Interface (Easiest)**
1. Click "Add file" → "Upload files"
2. Drag and drop your three HTML files (index.html, game.html, spaceshooter.html)
3. Commit the changes

**Option B: Using Git (Command Line)**
```bash
git clone https://github.com/YOUR_USERNAME/asteroid-defender.git
cd asteroid-defender
cp /path/to/your/files/*.html ./
git add .
git commit -m "Add Asteroid Defender game"
git push origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repository settings
2. Scroll down to "GitHub Pages" section
3. Set Source to: **main branch**
4. Your site will be available at: `https://YOUR_USERNAME.github.io/asteroid-defender/`

### Step 4: Play!
- Visit `https://YOUR_USERNAME.github.io/asteroid-defender/`
- Share the link with friends!

## 📝 Customization

### Change Game Title
Open `index.html` and replace:
```html
<title>Asteroid Defender - Free Space Shooter Game</title>
```

### Change Colors
The site uses a purple/cyan theme. To change colors, search and replace:
- `#667eea` - Primary purple
- `#00d4ff` - Cyan accent
- `#ff006e` - Pink accent

### Add Your Name/Copyright
In `index.html`, find the footer and update:
```html
<p>Asteroid Defender © 2024 | Your Name Here</p>
```

### Add a GitHub Link
In `index.html`, update the footer link:
```html
<a href="https://github.com/YOUR_USERNAME/asteroid-defender" target="_blank">GitHub</a>
```

## 🎯 Browser Support

Works on all modern browsers:
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📊 File Structure

```
asteroid-defender/
├── index.html          # Landing page
├── game.html           # Game page
├── spaceshooter.html   # Standalone game (optional)
└── README.md           # This file
```

## 🔧 Technical Details

**Built With:**
- HTML5 Canvas for graphics
- Vanilla JavaScript (no frameworks)
- CSS3 for responsive design
- Web Audio API for sound effects

**No External Dependencies:**
- No npm packages
- No frameworks required
- No CDN dependencies
- Works offline (except for GitHub Pages)

## 🐛 Troubleshooting

**Game not loading?**
- Make sure all HTML files are in the same directory
- Clear your browser cache (Ctrl+Shift+Delete)
- Try a different browser

**Controls not working?**
- Click on the game canvas first to focus it
- Try arrow keys or mouse movement
- On mobile, make sure you're using landscape mode for best experience

**Sound not working?**
- Check browser audio permissions
- Some browsers require user interaction first (click/play the game)
- Sound works in Chrome, Firefox, and Safari

## 📱 Mobile Optimization

The site is fully responsive and mobile-friendly:
- Touch controls for the game
- Responsive navigation
- Optimized for landscape mode on mobile
- Works on tablets and phones

## 🎓 Learning Resources

Want to modify the game code?
- **HTML5 Canvas**: [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- **JavaScript Game Dev**: [MDN Game Development](https://developer.mozilla.org/en-US/docs/Games)
- **Web Audio API**: [MDN Audio Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

## 💡 Ideas for Enhancement

If you want to modify the game:
1. **Add high score storage** - Use localStorage to save top scores
2. **Multiplayer** - Use WebSockets for online play
3. **More power-ups** - Shield, slow motion, bomb
4. **Sound effects** - Add more variety to audio
5. **Themes** - Light/dark mode toggle
6. **Different game modes** - Endless, timed, boss battles
7. **Animations** - Intro sequences, transitions
8. **Mobile app** - Wrap with Cordova/React Native

## 📄 License

This project is free to use, modify, and distribute. No attribution required!

## 🤝 Contributing

Feel free to:
- Fork the project
- Modify the code
- Create your own version
- Share improvements

## 💬 Support

Having issues? 
- Check this README first
- Review the code comments
- Test in different browsers
- Try clearing cache and refreshing

## 🚀 Deploy Alternatives

Besides GitHub Pages, you can also deploy to:
- **Netlify** - Drop and drop deployment
- **Vercel** - Optimized for web projects
- **Firebase Hosting** - Google's platform
- **Surge.sh** - Simple CLI deployment
- **Your own server** - Full control

All you need is to upload the HTML files!

## 📈 Analytics

Want to track visitors? Add to `index.html` `<head>`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR_ID');
</script>
```

---

**Enjoy your game! Happy playing! 🎮**

For updates and more projects, visit your GitHub profile or check the project's GitHub repository.
