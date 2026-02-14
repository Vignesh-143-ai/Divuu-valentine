<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Divya 💖</title>

<style>
body {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    background: linear-gradient(135deg, #ffd6e8, #ffe6f2);
    font-family: Arial, sans-serif;
    text-align: center;
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Floating Hearts */
.heart {
    position: fixed;
    bottom: -20px;
    font-size: 20px;
    animation: floatUp linear infinite;
    opacity: 0.7;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh);
        opacity: 0;
    }
}

.container {
    position: relative;
    z-index: 2;
    width: 90%;
}

h1 {
    font-size: 22px;
    color: #ff2e63;
}

img {
    width: 220px;
    border-radius: 20px;
    margin: 20px 0;
    transition: 0.5s;
}

.buttons {
    position: relative;
    height: 200px;
}

button {
    padding: 12px 25px;
    font-size: 16px;
    border: none;
    border-radius: 30px;
    cursor: pointer;
    position: absolute;
    transition: 0.3s;
}

#yesBtn {
    background-color: #ff4d88;
    color: white;
    left: 25%;
}

#noBtn {
    background-color: #888;
    color: white;
    left: 60%;
}

.celebrate {
    animation: pop 0.5s ease;
}

@keyframes pop {
    50% { transform: scale(1.2); }
}

.confetti {
    position: fixed;
    width: 8px;
    height: 8px;
    top: 0;
    animation: fall linear forwards;
}

@keyframes fall {
    to { transform: translateY(100vh) rotate(360deg); }
}
</style>
</head>

<body>

<div class="container">
    <h1 id="question">Divya… will you be my Valentine? 🥺💘</h1>

    <img id="gif" src="https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif">

    <div class="buttons">
        <button id="yesBtn">Yes 💖</button>
        <button id="noBtn">No 🙈</button>
    </div>
</div>

<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const gif = document.getElementById("gif");
const question = document.getElementById("question");

let attempts = 0;

/* Floating Hearts Generator */
function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💖";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 20 + 15) + "px";
    heart.style.animationDuration = (Math.random() * 3 + 4) + "s";
    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 7000);
}

setInterval(createHeart, 400);

/* Make NO button jump (Mobile + Desktop) */
noBtn.addEventListener("touchstart", function(e) {
    e.preventDefault();
    moveButton();
});

noBtn.addEventListener("mouseover", moveButton);

function moveButton() {
    attempts++;

    const maxX = window.innerWidth - noBtn.offsetWidth - 20;
    const maxY = window.innerHeight - noBtn.offsetHeight - 20;

    const randomX = Math.random() * maxX;
    const randomY = Math.random() * maxY;

    noBtn.style.left = randomX + "px";
    noBtn.style.top = randomY + "px";

    const texts = [
        "Are you sure Divya? 🥺",
        "Think again 😭",
        "Pleaseee 💔",
        "No option 😂",
        "Just press Yes 💖"
    ];

    noBtn.innerText = texts[attempts % texts.length];
}

/* YES Button */
yesBtn.addEventListener("click", function() {
    question.innerHTML = "YAYYY!! Divya said YES 😭💖";
    gif.src = "https://media.giphy.com/media/111ebonMs90YLu/giphy.gif";
    gif.classList.add("celebrate");

    yesBtn.style.display = "none";
    noBtn.style.display = "none";

    for (let i = 0; i < 60; i++) {
        const confetti = document.createElement("div");
        confetti.classList.add("confetti");
        confetti.style.left = Math.random() * 100 + "vw";
        confetti.style.backgroundColor =
            `hsl(${Math.random() * 360}, 100%, 50%)`;
        confetti.style.animationDuration =
            (Math.random() * 3 + 2) + "s";
        document.body.appendChild(confetti);
    }
});
</script>

</body>
</html>
