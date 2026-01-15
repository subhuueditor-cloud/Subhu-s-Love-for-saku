<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Saku ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Quicksand:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* --- CSS STYLES --- */
        
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Quicksand', sans-serif;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 99%, #fecfef 100%);
            height: 100vh;
            overflow: hidden; /* Keeps the hearts inside */
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: #d63384;
            position: relative;
        }

        /* Floating Hearts Background */
        .heart-bg {
            position: absolute;
            color: #ff4d6d;
            font-size: 20px;
            top: -10vh;
            animation: fall linear forwards;
            z-index: 0;
            opacity: 0.6;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }

        /* Main Container */
        .container {
            z-index: 10;
            background: rgba(255, 255, 255, 0.85);
            padding: 3rem;
            border-radius: 30px;
            box-shadow: 0 10px 30px rgba(255, 105, 180, 0.3);
            border: 4px solid #fff;
            max-width: 90%;
            width: 500px;
            backdrop-filter: blur(5px);
            animation: popIn 1s ease;
        }

        @keyframes popIn {
            0% { transform: scale(0); opacity: 0; }
            80% { transform: scale(1.05); opacity: 1; }
            100% { transform: scale(1); }
        }

        h1 {
            font-family: 'Pacifico', cursive;
            font-size: 3rem;
            margin-bottom: 0.5rem;
            color: #ff0055;
            text-shadow: 2px 2px 0px #fff;
        }

        .subtitle {
            font-size: 1.2rem;
            margin-bottom: 1.5rem;
            color: #c92a6c;
        }

        /* Timer Box */
        .timer-box {
            background: #fff0f5;
            padding: 15px;
            border-radius: 15px;
            margin-bottom: 2rem;
            border: 2px dashed #ff8fa3;
            font-weight: bold;
        }

        /* Buttons */
        .button-group {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .love-btn {
            background: #ff4d6d;
            color: white;
            border: none;
            padding: 15px 25px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            font-family: 'Pacifico', cursive;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 5px 15px rgba(255, 77, 109, 0.4);
            position: relative;
            overflow: hidden;
        }

        .love-btn:hover {
            transform: scale(1.1);
            background: #ff0055;
            box-shadow: 0 8px 20px rgba(255, 0, 85, 0.6);
        }

        /* Modal (The Letters) */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.6);
            z-index: 100;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background: #fff;
            padding: 2.5rem;
            border-radius: 20px;
            width: 90%;
            max-width: 450px;
            text-align: left;
            position: relative;
            border: 5px solid #ffccd5;
            animation: slideDown 0.5s ease;
        }

        @keyframes slideDown {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-header {
            font-family: 'Pacifico', cursive;
            font-size: 2rem;
            color: #ff0055;
            margin-bottom: 1rem;
            text-align: center;
        }

        .modal-text {
            font-size: 1.1rem;
            line-height: 1.6;
            color: #555;
            margin-bottom: 1.5rem;
            white-space: pre-line; /* Preserves line breaks */
        }

        .close-btn {
            display: block;
            width: 100%;
            padding: 10px;
            background: #ccc;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            color: #555;
            transition: background 0.3s;
        }
        
        .close-btn:hover {
            background: #bbb;
        }

    </style>
</head>
<body>

    <div id="hearts-container"></div>

    <div class="container">
        <h1>Hey Saku... ❤️</h1>
        <p class="subtitle">Since Nov 21st, 2024, my world changed.</p>
        
        <div class="timer-box">
            We have been together for:<br>
            <span id="timer">Calculating...</span>
        </div>

        <p style="margin-bottom: 15px;">I wrote three letters for you. Read them in order!</p>

        <div class="button-group">
            <button class="love-btn" onclick="openLetter(1)">💌 The Beginning</button>
            <button class="love-btn" onclick="openLetter(2)">💖 Why I Love You</button>
            <button class="love-btn" onclick="openLetter(3)">💍 Our Future</button>
        </div>
    </div>

    <div id="modal-1" class="modal">
        <div class="modal-content">
            <div class="modal-header">The Start...</div>
            <div class="modal-text">
                My dearest Sakira,
                
                Do you remember November 21st, 2024? Because I do. That was the day everything shifted. 
                
                Before you, days were just days. But since you walked into my life, every day feels like an adventure. Looking back at that date, I didn't realize how lucky I was about to become.
                
                Thank you for choosing me.
            </div>
            <button class="close-btn" onclick="closeLetter(1)">Close</button>
        </div>
    </div>

    <div id="modal-2" class="modal">
        <div class="modal-content">
            <div class="modal-header">To My Saku</div>
            <div class="modal-text">
                I just wanted to tell you how beautiful you are. Not just your face (which is gorgeous), but your heart.
                
                I love the way you laugh. I love how you care. I love every little thing that makes you, you.
                
                Being with you these past months has taught me what love really feels like. You are my safe place and my biggest joy.
            </div>
            <button class="close-btn" onclick="closeLetter(2)">Close</button>
        </div>
    </div>

    <div id="modal-3" class="modal">
        <div class="modal-content">
            <div class="modal-header">Forever & Always</div>
            <div class="modal-text">
                We've been together since 2024, and today I just want to promise you one thing:
                
                I am not going anywhere.
                
                I want to be there for the happy days, the sad days, and the boring days. I want to annoy you with my love for years and years to come.
                
                I love you, Saku. More than words can say.
            </div>
            <button class="close-btn" onclick="closeLetter(3)">Close</button>
        </div>
    </div>

    <script>
        // --- JAVASCRIPT LOGIC ---

        // 1. DATE COUNTER
        const startDate = new Date("November 21, 2024 00:00:00").getTime();

        function updateTimer() {
            const now = new Date().getTime();
            const difference = now - startDate;

            const days = Math.floor(difference / (1000 * 60 * 60 * 24));
            const hours = Math.floor((difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((difference % (1000 * 60)) / 1000);

            document.getElementById("timer").innerHTML = 
                `${days} Days, ${hours} Hours, ${minutes} Minutes, ${seconds} Seconds`;
        }
        setInterval(updateTimer, 1000);

        // 2. MODAL FUNCTIONS (OPEN/CLOSE LETTERS)
        function openLetter(id) {
            document.getElementById(`modal-${id}`).style.display = 'flex';
        }

        function closeLetter(id) {
            document.getElementById(`modal-${id}`).style.display = 'none';
        }

        // Close modal if clicking outside the box
        window.onclick = function(event) {
            if (event.target.classList.contains('modal')) {
                event.target.style.display = "none";
            }
        }

        // 3. RAINING HEARTS EFFECT
        function createHeart() {
            const heart = document.createElement("div");
            heart.classList.add("heart-bg");
            heart.innerHTML = "❤️"; // You can change this to 🌸 or 💖
            
            // Random position
            heart.style.left = Math.random() * 100 + "vw";
            
            // Random animation duration (speed)
            heart.style.animationDuration = Math.random() * 2 + 3 + "s"; // 3 to 5 seconds
            
            // Random size
            heart.style.fontSize = Math.random() * 20 + 10 + "px";

            document.body.appendChild(heart);

            // Remove heart after animation
            setTimeout(() => {
                heart.remove();
            }, 5000);
        }

        // Create a heart every 300 milliseconds
        setInterval(createHeart, 300);

    </script>
</body>
</html>
