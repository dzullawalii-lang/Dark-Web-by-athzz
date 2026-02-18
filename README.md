# Dark-Web-by-athzz
Dark Web V1 By Athzz
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fantastik ML Web</title>

<style>
/* BACKGROUND ANIMASI */
body {
    margin: 0;
    height: 100vh;
    font-family: 'Segoe UI', sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    color: white;
    text-align: center;
    background: linear-gradient(-45deg, #0f2027, #203a43, #2c5364, #1c92d2);
    background-size: 400% 400%;
    animation: gerakBG 10s ease infinite;
}

@keyframes gerakBG {
    0% {background-position: 0% 50%;}
    50% {background-position: 100% 50%;}
    100% {background-position: 0% 50%;}
}

/* BOX UTAMA */
.box {
    padding: 40px;
    border-radius: 20px;
    background: rgba(255,255,255,0.05);
    backdrop-filter: blur(15px);
    box-shadow: 0 0 40px rgba(0,255,255,0.5);
    animation: naikTurun 3s ease-in-out infinite;
}

@keyframes naikTurun {
    0%,100% {transform: translateY(0);}
    50% {transform: translateY(-10px);}
}

/* TOMBOL */
button {
    margin-top: 20px;
    padding: 15px 35px;
    font-size: 18px;
    border-radius: 12px;
    border: none;
    cursor: pointer;
    color: white;
    background: linear-gradient(45deg,#ff416c,#ff4b2b);
    box-shadow: 0 0 20px rgba(255,70,70,0.8);
    transition: 0.3s;
}

button:hover {
    transform: scale(1.1);
    box-shadow: 0 0 50px rgba(255,70,70,1);
}

/* TEXT MUNCUL */
#hasil {
    margin-top: 25px;
    font-size: 22px;
    opacity: 0;
    transition: 0.5s;
}

.show {
    opacity: 1;
    animation: glow 1s ease-in-out infinite alternate;
}

@keyframes glow {
    from {text-shadow: 0 0 10px cyan;}
    to {text-shadow: 0 0 25px cyan, 0 0 40px cyan;}
}
</style>
</head>

<body>

<div class="box">
    <h1>🔥 WEBSITE MODE FANTASTIK 🔥</h1>
    <p>Pencet tombolnya 👇</p>

    <button onclick="munculText()">PENCET SINI</button>

    <div id="hasil">
        Yam ayam maen ml yam<br>
        Dan kok lu songong bid jawab di wa
    </div>
</div>

<script>
function munculText() {
    document.getElementById("hasil").classList.add("show");
}
</script>

</body>
</html>
