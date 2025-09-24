# Welcome to GitHub Desktop!

This is your README. READMEs are where you can communicate what your project is and how to use it.

Write your name on line 6, save it, and then head back to GitHub Desktop.
fgo1000
```html
<style>
    body {
        background: #000;
        color: #fff;
        font-family: sans-serif;
        margin: 0;
        height: 100vh;
         
        /* Add this line at $SELECTION_PLACEHOLDER$ to fix the syntax error */
         
        flex-direction: column;
        justify-content: center;
        align-items: center;
    }
    .game-title {
        color: #fff;
        font-size: 2.5rem;
        margin-bottom: 2rem;
        text-align: center;
    }
    .game-input {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 1rem;
    }
    input[type="text"] {
        padding: 0.5rem 1rem;
        font-size: 1.2rem;
        border-radius: 4px;
        border: none;
        outline: none;
    }
    button {
        padding: 0.5rem 2rem;
        font-size: 1.2rem;
        border-radius: 4px;
        border: none;
        background: #fff;
        color: #000;
        cursor: pointer;
        font-weight: bold;
    }
</style>

<div class="game-title">Game Start</div>
<div class="game-input">
    <input type="text" placeholder="Enter your name">
    <button>Start</button>
</div>