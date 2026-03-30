<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bangkit Elite</title>

<style>
body {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(-45deg, #000000, #8B0000, #ff0000, #000000);
    background-size: 400% 400%;
    animation: bgMove 8s infinite;
    color: white;
}

/* Background gerak */
@keyframes bgMove {
    0% {background-position: 0% 50%;}
    50% {background-position: 100% 50%;}
    100% {background-position: 0% 50%;}
}

.container {
    text-align: center;
    z-index: 2;
}

h1 {
    font-size: 40px;
    text-shadow: 0 0 15px red, 0 0 30px red;
    animation: fadeIn 2s ease;
}

.hearts {
    font-size: 30px;
    margin: 10px 0;
    animation: pulse 1s infinite;
}

/* Logo */
.logo {
    width: 100px;
    margin: 10px;
    animation: spin 8s linear infinite;
}

@keyframes spin {
    100% { transform: rotate(360deg); }
}

/* Animasi muncul */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(-30px); }
    to { opacity: 1; transform: translateY(0); }
}

/* Heart jatuh */
.heart-fall {
    position: absolute;
    top: -10px;
    color: red;
    font-size: 20px;
    animation: fall linear infinite;
}

@keyframes fall {
    to {
        transform: translateY(100vh);
    }
}

/* Pulse */
@keyframes pulse {
    0% {transform: scale(1);}
    50% {transform: scale(1.3);}
    100% {transform: scale(1);}
}
</style>
</head>

<body>

<div class="container">
    <h1>🔥 bangkit ganteng elite cs 🔥</h1>
    <div class="hearts">❤️ ❤️ ❤️</div>

    <div>
        <img src="https://upload.wikimedia.org/wikipedia/en/7/7a/Manchester_United_FC_crest.svg" class="logo">
        <img src="https://upload.wikimedia.org/wikipedia/en/7/7a/Manchester_United_FC_crest.svg" class="logo">
        <img src="https://upload.wikimedia.org/wikipedia/en/7/7a/Manchester_United_FC_crest.svg" class="logo">
    </div>

    <div class="hearts">❤️ ❤️ ❤️</div>
</div>

<script>
/* Bikin hati jatuh random */
for (let i = 0; i < 20; i++) {
    let heart = document.createElement("div");
    heart.innerHTML = "❤️";
    heart.classList.add("heart-fall");
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (3 + Math.random() * 5) + "s";
    document.body.appendChild(heart);
}
</script>

</body>
</html>
