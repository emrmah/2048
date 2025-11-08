// File: package.json
{
  "name": "farcaster-2048-miniapp",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "vite": "^5.0.0"
  }
}

// File: public/.well-known/farcaster.json
{
  "id": "2048-miniapp",
  "name": "2048 for Farcaster",
  "url": "https://YOUR_DOMAIN_HERE",
  "icon_url": "https://YOUR_DOMAIN_HERE/icon.png",
  "description": "Classic 2048 game playable inside Farcaster clients as a Mini App.",
  "developer": {
    "name": "Your Name",
    "url": "https://your-site.example"
  },
  "permissions": ["read_user"]
}

// File: src/main.jsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')).render(<App />)

// File: index.html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>2048 — Farcaster Mini App</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>

// File: src/styles.css
:root{
  --bg:#f0e9e1;
  --tile:#eee4da;
  --tile-2:#eee4da;
  --tile-4:#ede0c8;
  --tile-8:#f2b179;
  --tile-16:#f59563;
  --tile-32:#f67c5f;
  --tile-64:#f65e3b;
  --tile-128:#edcf72;
  --tile-256:#edcc61;
  --tile-512:#edc850;
  --text-dark:#776e65;
}
body{font-family:Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; background:var(--bg); margin:0; padding:24px}
.app{max-width:520px;margin:0 auto}
.header{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
.title{font-weight:700;font-size:20px}
.controls button{margin-left:8px;padding:8px 12px;border-radius:8px;border:0;background:#2b6cb0;color:white}
.board{background:#bbada0;padding:12px;border-radius:8px;display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.cell{width:100%;padding-top:100%;position:relative;border-radius:6px;background:rgba(238,228,218,0.35)}
.tile{position:absolute;left:0;top:0;right:0;bottom:0;display:flex;align-items:center;justify-content:center;border-radius:6px;font-weight:700;font-size:24px;color:var(--text-dark)}
.footer{margin-top:12px;text-align:center;color:#555}
.small{font-size:13px;color:#666}

// File: src/App.jsx
import React, { useEffect, useState, useCallback } from 'react'

const SIZE = 4
const START_TILES = 2

function emptyGrid() {
  return Array.from({ length: SIZE }, () => Array(SIZE).fill(0))
}

function randomInt(max) {
  return Math.floor(Math.random() * max)
}

function cloneGrid(grid) {
  return grid.map(row => row.slice())
}

function addRandomTile(grid) {
  const empties = []
  for (let r = 0; r < SIZE; r++) for (let c = 0; c < SIZE; c++) if (grid[r][c] === 0) empties.push([r, c])
  if (empties.length === 0) return grid
  const [r, c] = empties[randomInt(empties.length)]
  grid[r][c] = Math.random() < 0.9 ? 2 : 4
  return grid
}

function transpose(grid) {
  const res = emptyGrid()
  for (let r = 0; r < SIZE; r++) for (let c = 0; c < SIZE; c++) res[r][c] = grid[c][r]
  return res
}

function reverseRows(grid) {
  return grid.map(row => row.slice().reverse())
}

function compress(row) {
  const arr = row.filter(v => v !== 0)
  while (arr.length < SIZE) arr.push(0)
  return arr
}

function mergeRow(row) {
  let score = 0
  const res = [...row]
  for (let i = 0; i < SIZE - 1; i++) {
    if (res[i] !== 0 && res[i] === res[i + 1]) {
      res[i] = res[i] * 2
      score += res[i]
      res[i + 1] = 0
    }
  }
  return { row: res, score }
}

function moveLeft(grid) {
  let moved = false
  let score = 0
  const newGrid = grid.map(row => {
    const compressed = compress(row)
    const merged = mergeRow(compressed)
    const final = compress(merged.row)
    if (final.some((v, i) => v !== row[i])) moved = true
    score += merged.score
    return final
  })
  return { grid: newGrid, moved, score }
}

function moveRight(grid) {
  const reversed = reverseRows(grid)
  const movedRes = moveLeft(reversed)
  const final = reverseRows(movedRes.grid)
  return { grid: final, moved: movedRes.moved, score: movedRes.score }
}

function moveUp(grid) {
  const transposed = transpose(grid)
  const movedRes = moveLeft(transposed)
  const final = transpose(movedRes.grid)
  return { grid: final, moved: movedRes.moved, score: movedRes.score }
}

function moveDown(grid) {
  const transposed = transpose(grid)
  const movedRes = moveRight(transposed)
  const final = transpose(movedRes.grid)
  return { grid: final, moved: movedRes.moved, score: movedRes.score }
}

function isGameOver(grid) {
  // any empty?
  for (let r = 0; r < SIZE; r++) for (let c = 0; c < SIZE; c++) if (grid[r][c] === 0) return false
  // any merges possible horizontally?
  for (let r = 0; r < SIZE; r++) for (let c = 0; c < SIZE - 1; c++) if (grid[r][c] === grid[r][c + 1]) return false
  // vertically
  for (let c = 0; c < SIZE; c++) for (let r = 0; r < SIZE - 1; r++) if (grid[r][c] === grid[r + 1][c]) return false
  return true
}

function useKeyboard(handler) {
  useEffect(() => {
    const onKey = (e) => {
      const key = e.key
      if (['ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(key)) {
        e.preventDefault()
        handler(key)
      }
    }
    window.addEventListener('keydown', onKey)
    return () => window.removeEventListener('keydown', onKey)
  }, [handler])
}

export default function App() {
  const [grid, setGrid] = useState(() => {
    const g = emptyGrid()
    for (let i = 0; i < START_TILES; i++) addRandomTile(g)
    return g
  })
  const [score, setScore] = useState(0)
  const [best, setBest] = useState(() => Number(localStorage.getItem('best2048') || 0))
  const [gameOver, setGameOver] = useState(false)

  const reset = useCallback(() => {
    const g = emptyGrid()
    for (let i = 0; i < START_TILES; i++) addRandomTile(g)
    setGrid(g)
    setScore(0)
    setGameOver(false)
  }, [])

  const makeMove = useCallback((dir) => {
    if (gameOver) return
    let res
    if (dir === 'ArrowLeft') res = moveLeft(grid)
    if (dir === 'ArrowRight') res = moveRight(grid)
    if (dir === 'ArrowUp') res = moveUp(grid)
    if (dir === 'ArrowDown') res = moveDown(grid)

    if (!res) return
    if (!res.moved) return
    const g = cloneGrid(res.grid)
    addRandomTile(g)
    setGrid(g)
    setScore(prev => {
      const ns = prev + res.score
      if (ns > best) {
        setBest(ns)
        localStorage.setItem('best2048', String(ns))
      }
      return ns
    })
    if (isGameOver(g)) setGameOver(true)
  }, [grid, best, gameOver])

  useKeyboard(makeMove)

  // touch / swipe support
  useEffect(() => {
    let startX = 0, startY = 0
    const threshold = 20
    const onTouchStart = (e) => {
      const t = e.touches[0]
      startX = t.clientX; startY = t.clientY
    }
    const onTouchEnd = (e) => {
      const t = e.changedTouches[0]
      const dx = t.clientX - startX
      const dy = t.clientY - startY
      if (Math.abs(dx) < threshold && Math.abs(dy) < threshold) return
      if (Math.abs(dx) > Math.abs(dy)) {
        if (dx > 0) makeMove('ArrowRight'); else makeMove('ArrowLeft')
      } else {
        if (dy > 0) makeMove('ArrowDown'); else makeMove('ArrowUp')
      }
    }
    window.addEventListener('touchstart', onTouchStart)
    window.addEventListener('touchend', onTouchEnd)
    return () => {
      window.removeEventListener('touchstart', onTouchStart)
      window.removeEventListener('touchend', onTouchEnd)
    }
  }, [makeMove])

  return (
    <div className="app">
      <div className="header">
        <div>
          <div className="title">2048 — Farcaster Mini App</div>
          <div className="small">Score: {score} • Best: {best}</div>
        </div>
        <div className="controls">
          <button onClick={reset}>Yeni Oyun</button>
        </div>
      </div>

      <div className="board" role="grid" aria-label="2048 board">
        {Array.from({ length: SIZE }).map((_, r) => (
          Array.from({ length: SIZE }).map((__, c) => {
            const val = grid[r][c]
            const style = { background: val ? `var(--tile-${val})` : 'transparent' }
            return (
              <div className="cell" key={`${r}-${c}`}>
                {val !== 0 && (
                  <div className="tile" style={style}>{val}</div>
                )}
              </div>
            )
          })
        ))}
      </div>

      <div className="footer">
        <div className="small">Klavye ok tuşları veya mobilde kaydırma ile oynayın.</div>
        {gameOver && (<div style={{marginTop:8}}>Oyun bitti — puanın: {score}</div>)}
      </div>
    </div>
  )
}

// File: README.md
# 2048 — Farcaster Mini App
