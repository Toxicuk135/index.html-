# index.html-
[20:34, 2/13/2026] T0x1c: <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Izza ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    height: 100vh;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    text-align: center;
    color: white;
}

h1 {
    font-size: 2.5rem;
    margin-bottom: 10px;
}

p {
    margin-bottom: 20px;
}

button {
    padding: 12px 25px;
    font-size: 16px;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    background: white;
    color: #ff4b6e;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.1);
}

#letter {
    display: none;
    max-width: 600px;
    margin-top: 20px;
    font-size: 18px;
    line-height: 1.6;
}

/* Hearts */
.heart {
    position: absolute;
    bottom: 0;
    font-size: 20px;
    animation: rise 5s linear forwards;
}

@keyframes rise {
    0% {transform: translateY(0); opacity: 1;}
    100% {transform: translateY(-100vh); opacity: 0;}
}

footer {
    position: absolute;
    bottom: 10px;
    font-size: 14px;
}
</style>
</head>

<body>

<h1>Happy Valentine's Day Izza ❤️</h1>
<p>A small surprise made with love just for you 💕</p>

<button onclick="showLetter()">Open My Heart 💖</button>

<div id="letter">
    <p>
    Dear Izza ❤️<br><br>
    From the moment I met you, my world became brighter.<br>
    Your smile feels like sunshine after rain.<br>
    Every heartbeat whispers your name.<br><br>

    You are my happiness, my peace, my favorite person.<br><br>

    Happy Valentine's Day 💕<br><br>
    Forever Yours,<br>
    Rehan ❤️
    </p>
</div>

<footer>Made with ❤️ by Rehan</footer>

<script>
function showLetter() {
    document.getElementById("letter").style.display = "block";
}

function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 20 + 15) + "px";
    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 5000);
}

setInterval(createHeart, 500);
</script>

</body>
</html>
[23:10, 2/13/2026] T0x1c: https://github.com/Toxicuk135/valentine-for-izza/blob/79bf42060c084f4754ac6b8cbda588fad301265d/README.md
[23:16, 2/13/2026] T0x1c: https://github.com/Toxicuk135/valentine-for-izza/blob/79bf42060c084f4754ac6b8cbda588fad301265d/README.mdhttps://github.com/Toxicuk135/valentine-for-izza/blob/79bf42060c084f4754ac6b8cbda588fad301265d/README.mdhttps://github.com/Toxicuk135/valentine-for-izza/blob/79bf42060c084f4754ac6b8cbda588fad301265d/README.mdhttps://github.com/Toxicuk135/valentine-for-izza/blob/79bf42060c084f4754ac6b8cbda588fad301265d/README.mdhttps://github.com/Toxicuk135/valentine-for-izza/blob/79bf42060c084f4754ac6b8cbda588fad301265d/README.md
[23:17, 2/13/2026] T0x1c: <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Izza ❤️</title>
<style>
body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    text-align: center;
    color: white;
    overflow: hidden;
}

h1 {
    font-size: 2.5rem;
    margin-bottom: 10px;
}

p {
    margin-bottom: 20px;
}

button {
    padding: 12px 25px;
    font-size: 16px;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    background: white;
    color: #ff4b6e;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.1);
}

#letter {
    display: none;
    max-width: 600px;
    margin-top: 20px;
    font-size: 18px;
    line-height: 1.6;
}

.heart {
    position: absolute;
    bottom: 0;
    font-size: 20px;
    animation: rise 5s linear forwards;
}

@keyframes rise {
    0% {transform: translateY(0); opacity: 1;}
    100% {transform: translateY(-100vh); opacity: 0;}
}

footer {
    position: absolute;
    bottom: 10px;
    font-size: 14px;
}
</style>
</head>
<body>

<h1>Happy Valentine's Day Izza ❤️</h1>
<p>A special surprise made just for you 💕</p>

<button onclick="showLetter()">Open My Heart 💖</button>

<div id="letter">
<p>
Dear Izza ❤️<br><br>
From the moment I met you, my world became brighter.<br>
Your smile is like sunshine after rain.<br>
Every heartbeat whispers your name.<br><br>
You are my happiness, my peace, my favorite person.<br><br>
Happy Valentine's Day 💕<br><br>
Forever Yours,<br>
Rehan ❤️
</p>
</div>

<footer>Made with ❤️ by Rehan</footer>

<script>
function showLetter(){
    document.getElementById("letter").style.display="block";
}

function createHeart(){
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 20 + 15) + "px";
    document.body.appendChild(heart);
    setTimeout(() => { heart.remove(); }, 5000);
}

setInterval(createHeart, 500);
</script>

</body>
</html>
