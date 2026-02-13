# Valentines-Nni
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>NNI ❤️ BEEBO</title>
<style>
    body {
        margin: 0;
        font-family: "Segoe UI", Arial, sans-serif;
        background: radial-gradient(circle, #ff758c, #ff7eb3, #702283);
        background-size: 200% 200%;
        animation: gradientBG 15s ease infinite;
        color: white;
        height: 100vh;
        overflow: hidden;
        display: flex;
        justify-content: center;
        align-items: center;
        text-align: center;
        perspective: 1200px;
    }

    @keyframes gradientBG {
        0% { background-position: 0% 50%; }
        50% { background-position: 100% 50%; }
        100% { background-position: 0% 50%; }
    }

    .card {
        background: rgba(255, 255, 255, 0.1);
        padding: 40px;
        border-radius: 40px;
        width: 90%;
        max-width: 450px;
        box-shadow: 0 25px 50px rgba(0,0,0,0.4);
        backdrop-filter: blur(20px);
        border: 1px solid rgba(255,255,255,0.3);
        position: relative;
        z-index: 10;
        transform-style: preserve-3d;
        transition: transform 0.1s;
    }

    /* 3D Floating Heart */
    .heart-3d-box {
        font-size: 80px;
        display: inline-block;
        margin-bottom: 20px;
        filter: drop-shadow(0 0 20px #fff);
        animation: float3D 4s ease-in-out infinite;
        cursor: pointer;
    }

    @keyframes float3D {
        0%, 100% { transform: translateZ(50px) rotateY(0deg); }
        50% { transform: translateZ(100px) rotateY(20deg) translateY(-20px); }
    }

    .typing {
        margin: 20px 0;
        font-size: 19px;
        min-height: 100px;
        line-height: 1.6;
        font-weight: 500;
        text-shadow: 0 2px 4px rgba(0,0,0,0.2);
    }

    /* Progress Bar for the "Love Charge" */
    #chargeBarContainer {
        width: 100%;
        height: 10px;
        background: rgba(255,255,255,0.2);
        border-radius: 5px;
        margin: 20px 0;
        overflow: hidden;
        display: none;
    }
    #chargeBarFill {
        width: 0%;
        height: 100%;
        background: #fff;
        box-shadow: 0 0 15px #fff;
    }

    button {
        padding: 15px 35px;
        border: none;
        border-radius: 50px;
        background: white;
        color: #ff4f81;
        font-size: 17px;
        font-weight: bold;
        cursor: pointer;
        transition: 0.4s ease;
        box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        margin: 10px;
    }

    button:hover { transform: translateY(-5px) scale(1.05); box-shadow: 0 15px 30px rgba(255,255,255,0.3); }

    .hidden { display: none; }
    
    .countdown {
        background: rgba(0,0,0,0.2);
        padding: 15px;
        border-radius: 20px;
        margin: 20px 0;
        border: 1px dashed rgba(255,255,255,0.3);
    }

    .special-line {
        font-size: 14px;
        font-style: italic;
        margin-top: 15px;
        opacity: 0.8;
        letter-spacing: 1px;
    }

    /* Interactive Sparkles */
    .sparkle {
        position: absolute;
        width: 6px;
        height: 6px;
        background: white;
        border-radius: 50%;
        pointer-events: none;
        z-index: 1000;
    }
</style>
</head>
<body>

<div class="card" id="mainCard">
    <div class="heart-3d-box" onclick="startExperience()">❤️‍🔥</div>
    
    <div id="step1">
        <h1>Hey NNI...</h1>
        <p>I have a secret message for you.</p>
        <button onclick="startExperience()">Unlock My Heart 🔓</button>
    </div>

    <div id="step2" class="hidden">
        <h1>For You, Always ❤️</h1>
        <div class="typing" id="typingText"></div>
        <div class="countdown">
            <span style="font-size: 12px; text-transform: uppercase;">Time until I hold you:</span><br>
            <strong id="timer" style="font-size: 20px;"></strong>
        </div>
        <p class="special-line">"Distance is just a test to see how far love can travel."</p>
        <button onclick="showCharge()">Continue 💌</button>
    </div>

    <div id="step3" class="hidden">
        <h2>Before we proceed...</h2>
        <p>Charge this bar with our love to see the big question.</p>
        <div id="chargeBarContainer" style="display: block;">
            <div id="chargeBarFill"></div>
        </div>
        <button onmousedown="startCharging()" onmouseup="stopCharging()" ontouchstart="startCharging()" ontouchend="stopCharging()">HOLD TO CHARGE ❤️</button>
        <p class="special-line">"Because great things take time and effort..."</p>
    </div>

    <div id="proposal" class="hidden">
        <h2>The Big Question 💍</h2>
        <p>Will you be BEEBO’s Valentine? 🥺💖</p>
        <div style="height: 100px; position: relative;">
            <button id="yesBtn" onclick="showQuiz()">YES! ✨</button>
            <button id="noBtn" onmouseover="dodge()">No 🙈</button>
        </div>
        <p class="special-line">"Every 'Yes' from you makes my world spin."</p>
    </div>

    <div id="quiz" class="hidden">
        <h2>Final Proof 🧐</h2>
        <p>One last thing... Who is the absolute love of BEEBO's life?</p>
        <button onclick="wrong()">A Secret Star ⭐</button>
        <button onclick="finalWin()">My NNI, Forever 👸</button>
        <p class="special-line">"There was never any competition."</p>
    </div>

    <div id="final" class="hidden">
        <h1 style="font-size: 40px;">YAYYY! 🥰</h1>
        <div class="heart-3d-box">💍</div>
        <p style="font-size: 20px;">
            I love you more than words can ever describe.<br>
            You are my home, my peace, and my future.<br><br>
            <strong>NNI + BEEBO = Forever 🥰</strong>
        </p>
        <p class="special-line">"I'll see you on Feb 25th, my beautiful soulmate."</p>
    </div>
</div>

<script>
    // 1. Mouse Parallax for 3D effect
    const card = document.getElementById('mainCard');
    document.addEventListener('mousemove', (e) => {
        let xAxis = (window.innerWidth / 2 - e.pageX) / 25;
        let yAxis = (window.innerHeight / 2 - e.pageY) / 25;
        card.style.transform = `rotateY(${xAxis}deg) rotateX(${yAxis}deg)`;
        
        // Sparkle trail
        const s = document.createElement('div');
        s.className = 'sparkle';
        s.style.left = e.pageX + 'px';
        s.style.top = e.pageY + 'px';
        document.body.appendChild(s);
        setTimeout(() => s.remove(), 600);
    });

    // 2. Journey Logic
    function startExperience() {
        document.getElementById('step1').classList.add('hidden');
        document.getElementById('step2').classList.remove('hidden');
        typeText();
    }

    const message = "Happy Valentine’s Day My Love 💕 You are my happiness, my heart, and my entire world. Every single day I thank the stars for bringing us together. I promise to cherish you today, on Feb 25th, and every day for the rest of our lives.";
    let charI = 0;
    function typeText() {
        if (charI < message.length) {
            document.getElementById("typingText").innerHTML += message.charAt(charI);
            charI++;
            setTimeout(typeText, 45);
        }
    }

    function showCharge() {
        document.getElementById('step2').classList.add('hidden');
        document.getElementById('step3').classList.remove('hidden');
    }

    let chargeInterval;
    let chargePercent = 0;
    function startCharging() {
        chargeInterval = setInterval(() => {
            if (chargePercent < 100) {
                chargePercent += 2;
                document.getElementById('chargeBarFill').style.width = chargePercent + "%";
            } else {
                clearInterval(chargeInterval);
                setTimeout(() => {
                    document.getElementById('step3').classList.add('hidden');
                    document.getElementById('proposal').classList.remove('hidden');
                }, 500);
            }
        }, 50);
    }
    function stopCharging() { clearInterval(chargeInterval); }

    function dodge() {
        const btn = document.getElementById("noBtn");
        btn.style.position = 'absolute';
        btn.style.left = Math.random() * 80 + "%";
        btn.style.top = Math.random() * 80 + "%";
    }

    function showQuiz() {
        document.getElementById('proposal').classList.add('hidden');
        document.getElementById('quiz').classList.remove('hidden');
    }

    function wrong() { alert("Try again, NNI! You know the answer in your heart! 💖"); }

    function finalWin() {
        document.getElementById('quiz').classList.add('hidden');
        document.getElementById('final').classList.remove('hidden');
        spawnHearts();
    }

    // 3. Countdown
    const target = new Date("Feb 25, 2026 00:00:00").getTime();
    setInterval(() => {
        const now = new Date().getTime();
        const diff = target - now;
        const d = Math.floor(diff / (86400000));
        const h = Math.floor((diff % 86400000) / 3600000);
        const m = Math.floor((diff % 3600000) / 60000);
        const s = Math.floor((diff % 60000) / 1000);
        document.getElementById("timer").innerHTML = `${d}d ${h}h ${m}m ${s}s`;
    }, 1000);

    function spawnHearts() {
        for(let i=0; i<30; i++) {
            const h = document.createElement('div');
            h.innerHTML = "❤️";
            h.style.position = "fixed";
            h.style.left = Math.random() * 100 + "vw";
            h.style.top = "110vh";
            h.style.fontSize = Math.random() * 30 + 20 + "px";
            h.style.transition = `transform ${Math.random() * 2 + 3}s linear`;
            document.body.appendChild(h);
            setTimeout(() => {
                h.style.transform = `translateY(-120vh) rotate(${Math.random() * 360}deg)`;
            }, 100);
        }
    }
</script>
</body>
</html>
