# assignment
⏱ Stopwatch Web App

A simple and stylish stopwatch built using HTML, CSS, and JavaScript.
The stopwatch displays time in the format:
MM → Minutes

SS → Seconds

MS → Milliseconds
Features

Start, Stop, and Reset functionality

Time displayed in Minutes : Seconds : Milliseconds

Centered rectangular design with digital-like styling

Responsive and clean UI

CODE:

index.html
 ```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Stopwatch</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="stopwatch">
    <div id="display">00 : 00 : 000</div>
    <div class="buttons">
      <button id="start">Start</button>
      <button id="pause">Pause</button>
      <button id="reset">Reset</button>
    </div>
  </div>
  <script src="script.js"></script>
</body>
</html>
```
style.css
```
/* Background */
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #1c1b2b; /* dark rich background */
  font-family: 'Poppins', sans-serif;
}

/* Stopwatch container */
.stopwatch {
  background: rgba(255, 215, 0, 0.05); /* subtle gold tint */
  padding: 40px;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.6);
}

/* Display */
#display {
  font-size: 2.5rem;
  font-family: 'Courier New', monospace;
  color: #d4af37; /* gold */
  text-shadow: 0 0 8px rgba(212, 175, 55, 0.8);
  margin-bottom: 25px;
  letter-spacing: 2px;
  display: inline-block;
  min-width: 280px; /* keeps alignment steady */
}

/* Buttons */
.buttons {
  display: flex;
  justify-content: center;
  gap: 15px;
}

.buttons button {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  font-weight: bold;
  background: #d4af37; /* gold */
  color: #1c1b2b; /* dark text */
  transition: 0.3s;
}

.buttons button:hover {
  background: #f1c40f;
  box-shadow: 0 0 12px rgba(212, 175, 55, 0.9);
}
```
script.js
```
let startTime, updatedTime, difference, tInterval;
let running = false;

const display = document.getElementById("display");
const startBtn = document.getElementById("start");
const pauseBtn = document.getElementById("pause");
const resetBtn = document.getElementById("reset");

function startTimer() {
  if (!running) {
    startTime = new Date().getTime() - (difference || 0);
    tInterval = setInterval(updateDisplay, 10);
    running = true;
  }
}

function pauseTimer() {
  clearInterval(tInterval);
  running = false;
}

function resetTimer() {
  clearInterval(tInterval);
  running = false;
  difference = 0;
  display.innerHTML = "00 : 00 : 000";
}

function updateDisplay() {
  updatedTime = new Date().getTime();
  difference = updatedTime - startTime;

  let minutes = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));
  let seconds = Math.floor((difference % (1000 * 60)) / 1000);
  let milliseconds = Math.floor((difference % 1000));

  minutes = minutes < 10 ? "0" + minutes : minutes;
  seconds = seconds < 10 ? "0" + seconds : seconds;
  milliseconds = milliseconds < 100 ? 
                 (milliseconds < 10 ? "00" + milliseconds : "0" + milliseconds) 
                 : milliseconds;

  display.innerHTML = `${minutes} : ${seconds} : ${milliseconds}`;
}

startBtn.addEventListener("click", startTimer);
pauseBtn.addEventListener("click", pauseTimer);
resetBtn.addEventListener("click", resetTimer);
```
