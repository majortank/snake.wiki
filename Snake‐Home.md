# React Snake Game Development Wiki

## Table of Contents
- [Overview](#overview)
- [Core Components](#core-components)
- [State Management](#state-management)
- [Game Logic Implementation](#game-logic-implementation)
- [Common React Hooks Issues](#common-react-hooks-issues)
- [Code Architecture](#code-architecture)
- [Edge Cases and Testing](#edge-cases-and-testing)
- [Styling and UI](#styling-and-ui)

## Overview
This wiki documents the development process and implementation details for building a Snake game using React. The game features classic Snake gameplay mechanics with modern React best practices and careful consideration of state management and performance optimization.

## Core Components
### Game Board
- 20x20 grid layout using CSS Grid
- Each cell represented as a div
- Visual states: empty, snake segment, food

### Snake
- Represented as an array of {x, y} coordinates
- Head is always at index 0
- Movement updates head position and shifts body segments

### Food
- Single {x, y} coordinate
- Random position generation with collision detection
- Never spawns on snake's current position

## State Management
### Core State Variables
```javascript
const [snake, setSnake] = useState([{ x: 10, y: 10 }]);
const [food, setFood] = useState(generateFood());
const [direction, setDirection] = useState('RIGHT');
const [gameOver, setGameOver] = useState(false);
const [score, setScore] = useState(0);
```

### Direction Management
- Uses useRef to prevent stale closures in intervals
- Prevents immediate reversal of direction
- Keyboard event handling with direction validation

## Game Logic Implementation
### Movement System
- Snake moves in current direction every interval
- Head position calculated based on direction
- Body follows head's previous positions
- Growth mechanics when food is consumed

### Collision Detection
```javascript
// Wall collision
if (newHead.x < 0 || newHead.x >= 20 || newHead.y < 0 || newHead.y >= 20) {
    setGameOver(true);
    return;
}

// Self collision
if (snake.some(segment => segment.x === newHead.x && segment.y === newHead.y)) {
    setGameOver(true);
    return;
}
```

### Food Generation
- Random position within grid bounds
- Validation to prevent spawning on snake
- Regeneration if invalid position detected

## Common React Hooks Issues
### Interval Management
Problem: Stale closures in setInterval
Solution: Use refs to access current state values

### State Updates in Intervals
```javascript
// Incorrect
setSnake([newHead, ...snake]); // Uses stale state

// Correct
setSnake(prevSnake => [newHead, ...prevSnake]); // Uses latest state
```

### useEffect Dependencies
Initial approach with issues:
```javascript
useEffect(() => {
    // Game loop
}, [gameOver, snake, food]); // Too many dependencies
```

Optimized approach:
```javascript
useEffect(() => {
    // Game loop using refs
}, [gameOver]); // Minimal dependencies
```

## Code Architecture
### Component Structure
```javascript
function App() {
    // State declarations
    // Ref declarations
    // Event handlers
    // Game loop effect
    // Render logic
}
```

### Helper Functions
- generateFood: Creates new food position
- resetGame: Resets game state
- moveSnake: Handles snake movement logic

## Edge Cases and Testing
### Critical Test Cases
1. Direction changes
   - Cannot reverse direction immediately
   - Rapid key presses handled correctly

2. Collision scenarios
   - Wall collision detection
   - Self collision detection
   - Food collision and growth

3. State management
   - Multiple state updates in single tick
   - Interval cleanup on game over

## Styling and UI
### CSS Structure
```css
.game-board {
    border: 2px solid #333;
}

.cell {
    width: 25px;
    height: 25px;
    border: 1px solid #eee;
}

.snake {
    background-color: green;
}

.food {
    background-color: red;
}
```

### Responsive Design
- Centered game board
- Flexible sizing for different screen sizes
- Clear game over overlay

### Performance Considerations
- Minimal re-renders through proper state management
- Efficient grid rendering
- Optimized interval handling
