<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vivaan's Piano Tutoring</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
    font-family: 'Poppins', sans-serif;
    background: #fff;
    color: #333;
    line-height: 1.6;
}

/* HEADER */
header {
    height: 100vh;
    background: linear-gradient(rgba(0,0,0,.55), rgba(0,0,0,.55)),
    url('https://images.unsplash.com/photo-1511376777868-611b54f68947');
    background-size: cover;
    background-position: center;
    color: white;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 20px;
}

header h1 { font-size: 3rem; }
header p { margin: 15px 0; }

/* NAV */
nav {
    background: #4B0082;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
}

nav a {
    color: white;
    padding: 15px 20px;
    text-decoration: none;
}

nav a:hover { background: #6A0DAD; }

/* SECTIONS */
section {
    padding: 60px 20px;
    max-width: 1000px;
    margin: auto;
    text-align: center;
}

.cards {
    display: flex;
    gap: 20px;
    justify-content: center;
    flex-wrap: wrap;
}

.card {
    background: #f4f4f4;
    padding: 25px;
    border-radius: 15px;
    width: 280px;
}

/* BUTTONS */
button {
    background: #4B0082;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover { background: #6A0DAD; }

/* INPUT */
input {
    padding: 10px;
    width: 100%;
    margin: 10px 0;
}

/* TIMER */
#timer {
    font-size: 2rem;
    margin: 20px 0;
}

/* FOOTER */
footer {
    background: #4B0082;
    color: white;
    padding: 20px;
}
</style>
</head>

<body>

<header>
    <h1>Vivaan's Piano Tutoring</h1>
    <p>Helping students build confidence through music</p>
</header>

<nav>
    <a href="#practice">Practice</a>
    <a href="#tracker">Tracker</a>
    <a href="#contact">Contact</a>
</nav>

<!-- PRACTICE TIMER -->
<section id="practice">
    <h2>Practice Timer</h2>
    <p>Use this timer while practicing piano.</p>

    <div id="timer">00:00</div>

    <button onclick="startTimer()">Start</button>
    <button onclick="stopTimer()">Stop</button>
    <button onclick="resetTimer()">Reset</button>
</section>

<!-- PRACTICE TRACKER -->
<section id="tracker">
    <h2>Practice Tracker (Parent View)</h2>
    <p>This shows total practice time recorded.</p>

    <div class="cards">
        <div class="card">
            <h3>Total Minutes Practiced</h3>
            <p id="totalMinutes">0</p>
        </div>

        <div class="card">
            <h3>Practice Sessions</h3>
            <p id="sessions">0</p>
        </div>
    </div>

    <p style="margin-top:15px;font-size:0.9rem;">
        Practice data is stored only on this device.
    </p>
</section>

<!-- CONTACT -->
<section id="contact">
    <h2>Contact</h2>
    <p><strong>Parent or guardian communication required.</strong></p>
    <p>Email inquiries handled with parent permission.</p>
    <a href="piano app.html">click here to sign up</a>
</section>

<footer>
    <p>&copy; 2025 Vivaan's Piano Tutoring</p>
</footer>

<script>
let seconds = 0;
let timerInterval = null;

function updateTimer() {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    document.getElementById('timer').textContent =
        String(mins).padStart(2, '0') + ':' + String(secs).padStart(2, '0');
}

function startTimer() {
    if (timerInterval) return;
    timerInterval = setInterval(() => {
        seconds++;
        updateTimer();
    }, 1000);
}

function stopTimer() {
    if (!timerInterval) return;

    clearInterval(timerInterval);
    timerInterval = null;

    // Save practice data
    const total = Number(localStorage.getItem('totalMinutes') || 0);
    const sessions = Number(localStorage.getItem('sessions') || 0);

    const minutesPracticed = Math.floor(seconds / 60);
    if (minutesPracticed > 0) {
        localStorage.setItem('totalMinutes', total + minutesPracticed);
        localStorage.setItem('sessions', sessions + 1);
    }

    loadTracker();
}

function resetTimer() {
    seconds = 0;
    updateTimer();
}

function loadTracker() {
    document.getElementById('totalMinutes').textContent =
        localStorage.getItem('totalMinutes') || 0;
    document.getElementById('sessions').textContent =
        localStorage.getItem('sessions') || 0;
}

updateTimer();
loadTracker();
</script>

</body>
</html>
