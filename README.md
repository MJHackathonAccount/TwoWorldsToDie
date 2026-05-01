# Two Places to Die

A dual-world survival game where you manage two parallel dimensions simultaneously.

## 🎮 How to Play

1. **Movement**: Use WASD or Arrow keys to move your character
2. **World Swapping**: Press SHIFT or Q to instantly swap between Nightmare Realm and Chibi Realm
3. **Survival**: Dodge enemies that pathfind toward you
4. **Strategy**: Position enemies in both worlds at the same coordinates to eliminate both simultaneously
5. **Scoring**: Gain points for eliminations and survival time

## 🌍 Game Mechanics

- **Dual Worlds**: Two parallel dimensions with identical platform layouts
- **Frozen Time**: Inactive world freezes completely - enemies stop moving when you're not in their world
- **Pathfinding**: Enemies in the active world move directly toward the player
- **Cross-Dimensional Elimination**: Enemies at matching coordinates in both worlds destroy each other
- **Increasing Difficulty**: Spawn rate increases over time as your score grows

## 🎨 World Themes

- **Nightmare Realm**: Dark purple atmosphere with horror creatures (red enemies)
  - Shows "YOU RETURNED" when entered
- **Chibi Realm**: Light blue atmosphere with cute creatures (pink enemies)  
  - Shows "WELCOME FRIEND :)" when entered

## 🎯 Controls

- **WASD / Arrow Keys**: Move player
- **SHIFT / Q**: Swap between worlds
- **R**: Restart game

## ⚙️ Technical Features

- Single HTML file - no server or installation required
- HTML5 Canvas rendering with 60fps game loop
- Real-time enemy pathfinding using vector mathematics
- Cross-world coordinate matching system
- Platform collision detection
- 2-frame enemy animations with wobble effects
- Ghost rendering of inactive world enemies

## 🚀 Running the Game

### Option 1: Direct File
Simply open `index.html` in any modern web browser.

### Option 2: Local Server (Recommended)
```bash
python -m http.server 8000
# Then visit http://localhost:8000/index.html
```

## 🔧 Asset Integration Guide

The game currently uses placeholder rectangles. To integrate your provided sprite assets:

1. **Extract Sprites**: Use AI tools to crop individual sprites:
   - **remove.bg** - Automatic background removal
   - **Photopea.com** - Free browser-based editing with AI selection
   - **Canva's Background Remover** - Good for bulk processing

2. **Asset Structure**: Create these files in the `/assets` folder:
   - `warrior.png` - Player sprite (from graveyard image)
   - `horror_1.png, horror_2.png, etc.` - Horror creatures (from middle sheet)
   - `chibi_1.png, chibi_2.png, etc.` - Cute creatures (from right sheet)

3. **Integration**: Replace the rectangle drawing code with image rendering:
   ```javascript
   // Instead of ctx.fillRect(), use:
   ctx.drawImage(spriteImage, x, y, width, height);
   ```

4. **Animation**: Create 2-frame animations by alternating between sprite variations

## 🎯 Gameplay Strategy

- **Herding**: Use your movement to lure enemies from both worlds to matching positions
- **Timing**: Switch worlds strategically to freeze enemy movement when needed
- **Positioning**: Use platforms to control enemy pathfinding and create bottlenecks
- **Survival**: Balance aggressive herding with safe positioning as difficulty increases

## 📊 Game Balance

- **Enemy Speed**: 0.8-1.2 units per frame (slower than player)
- **Spawn Rate**: Starts at 2000ms, decreases by 100ms every 500 points
- **Collision Threshold**: 30 pixels for cross-world elimination
- **Score System**: +1 per frame survived, +100 per elimination

## 🐛 Known Issues & Future Enhancements

- **Assets**: Currently using placeholder shapes - ready for sprite integration
- **Audio**: No sound effects yet - could add world swap, elimination, and ambient sounds
- **Particles**: Basic explosion effect - could enhance with particle systems
- **Platform Variety**: Could add different layouts per world for additional strategy

## 🎵 Recommended Enhancements

1. **Sound Design**: 
   - Dark, ominous sounds for Nightmare Realm
   - Light, cheerful sounds for Chibi Realm
   - Satisfying elimination sound effects

2. **Visual Polish**:
   - Particle explosions for eliminations
   - Screen shake effects
   - Smooth world transition animations

3. **Gameplay Features**:
   - Power-ups that affect both worlds
   - Special elimination combos
   - Leaderboard system

Built as a complete single-file HTML5 Canvas game ready for immediate play and easy asset integration!