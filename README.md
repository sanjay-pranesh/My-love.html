<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Queen | 2026</title>
    <style>
        body, html {
            margin: 0; padding: 0;
            height: 100%; width: 100%;
            font-family: 'Arial', sans-serif;
            background-color: #fff0f3;
            overflow: hidden;
            display: flex; justify-content: center; align-items: center;
        }

        .container {
            width: 85%; max-width: 400px;
            text-align: center;
            z-index: 10;
        }

        .page {
            display: none;
            flex-direction: column;
            align-items: center;
            animation: fadeIn 1s ease-in-out;
        }

        .active { display: flex; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Page 1: The Heart */
        .heart-btn {
            font-size: 100px;
            cursor: pointer;
            background: none; border: none;
            animation: pulse 1.5s infinite;
            outline: none;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* Page 2: The Letter */
        .card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            color: #590d22;
        }

        .btn {
            background: #ff4d6d;
            color: white;
            border: none;
            padding: 15px 35px;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 25px;
        }

        /* Page 3: New Year */
        .ny-text { color: #ff4d6d; font-size: 4rem; margin: 0; }
        
        /* Celebration Animation */
        .falling-heart {
            position: fixed; top: -20px;
            font-size: 20px;
            animation: fall linear forwards;
            user-select: none;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); opacity: 0; }
        }
    </style>
</head>
<body id="mainBody">

    <audio id="bgMusic" loop>
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" type="audio/mpeg">
    </audio>

    <div class="container">
        
        <div id="page1" class="page active">
            <button class="heart-btn" onclick="startSurprise()">💖</button>
            <h1 style="color: #ff4d6d;">Hey pattuma the Beautiful...</h1>
            <p>I have a special wish for you. Tap the heart to open it.</p>
        </div>

        <div id="page2" class="page">
            <div class="card">
                <h2 style="color: #ff4d6d;">My Dear pattuma ,</h2>
                <p>As the sun sets on 2025, I want you to know that you are the best person ❤️in my life 🥰.</p>
                <p>Every memory of you is sweeter in my life 😘. I promise you that I will love you even more in 2026😘🥰.</p>
                <button class="btn" onclick="showPage3()">One Last Thing →</button>
            </div>
        </div>

        <div id="page3" class="page">
            <h1 class="ny-text">2026</h1>
            <h2 style="color: #590d22;">HAPPY NEW YEAR!</h2>
            <p>You are my love forever😘. I love you ❤️</p>
            <p style="font-size: 0.8rem; margin-top: 20px; opacity: 0.6;">(MY SMALL GIFT FOR YOU PATTUMA ❤️)</p>
        </div>

    </div>

    <script>
        const music = document.getElementById('bgMusic');

        function startSurprise() {
            // Chrome allows music to play only after a user click. 
            // Clicking the heart unlocks the music.
            music.play();
            
            document.getElementById('page1').classList.remove('active');
            document.getElementById('page2').classList.add('active');
        }

        function showPage3() {
            document.getElementById('page2').classList.remove('active');
            document.getElementById('page3').classList.add('active');
            
            // Start the heart celebration
            setInterval(createHeart, 300);
        }

        function createHeart() {
            const h = document.createElement('div');
            h.classList.add('falling-heart');
            h.innerHTML = '🥰';
            h.style.left = Math.random() * 100 + 'vw';
            h.style.animationDuration = (Math.random() * 3 + 2) + 's';
            h.style.opacity = Math.random();
            document.body.appendChild(h);
            setTimeout(() => h.remove(), 5000);
        }
    </script>
</body>
</html>
