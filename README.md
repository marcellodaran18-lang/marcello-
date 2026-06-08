<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Love for Desti</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            overflow: hidden;
            font-family: 'Arial', sans-serif;
        }

        .container {
            position: relative;
            text-align: center;
        }

        /* Heart Shape dengan Api */
        .heart-container {
            position: relative;
            width: 200px;
            height: 200px;
            margin: 0 auto 30px;
            animation: heartbeat 1s ease-in-out infinite;
        }

        .heart {
            position: absolute;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, #ff0844 0%, #ffb199 100%);
            transform: rotate(-45deg);
            border-radius: 50px 50px 0 0;
            box-shadow: 
                0 0 50px rgba(255, 8, 68, 0.8),
                0 0 100px rgba(255, 8, 68, 0.5),
                inset 0 0 30px rgba(255, 255, 255, 0.3);
        }

        .heart::before {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, #ff0844 0%, #ffb199 100%);
            border-radius: 50px 50px 0 0;
            top: -50%;
            left: 50%;
            transform: translateX(-50%) rotate(90deg);
            border-radius: 50px 50px 0 0;
        }

        /* Api/Fire Animation */
        .fire {
            position: absolute;
            bottom: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 120px;
            height: 60px;
        }

        .flame {
            position: absolute;
            bottom: 0;
            border-radius: 50% 50% 20% 20%;
            animation: flicker 0.5s ease-in-out infinite alternate;
        }

        .flame.main {
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 80px;
            background: linear-gradient(to top, #ff0844, #ffb199, #ffcc00);
            animation-delay: 0s;
        }

        .flame.left {
            left: 10px;
            width: 40px;
            height: 60px;
            background: linear-gradient(to top, #ff0844, #ff6b35, #ffcc00);
            animation-delay: 0.1s;
        }

        .flame.right {
            right: 10px;
            width: 40px;
            height: 60px;
            background: linear-gradient(to top, #ff0844, #ff6b35, #ffcc00);
            animation-delay: 0.15s;
        }

        .spark {
            position: absolute;
            width: 8px;
            height: 8px;
            background: #ffcc00;
            border-radius: 50%;
            animation: spark 1s ease-in-out infinite;
            opacity: 0;
        }

        /* Nama Destiya */
        .name-container {
            position: relative;
        }

        .name {
            font-size: 48px;
            font-weight: bold;
            text-transform: uppercase;
            background: linear-gradient(45deg, #ff0844, #ffb199, #fffacd, #ff6b35);
            background-size: 300% 300%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: gradientMove 3s ease infinite, textGlow 2s ease-in-out infinite;
            text-shadow: 0 0 30px rgba(255, 8, 68, 0.5);
            filter: drop-shadow(0 0 10px rgba(255, 8, 68, 0.8));
        }

        .message {
            font-size: 18px;
            color: #ffb199;
            margin-top: 10px;
            opacity: 0;
            animation: fadeIn 2s ease-in-out forwards;
            animation-delay: 1s;
        }

        /* Hearts floating */
        .floating-hearts {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            overflow: hidden;
        }

        .float-heart {
            position: absolute;
            font-size: 24px;
            color: #ff0844;
            animation: floatUp 4s ease-in-out infinite;
            opacity: 0;
        }

        /* Animations */
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        @keyframes flicker {
            0% { 
                transform: scaleY(1) translateY(0);
                opacity: 1;
            }
            100% { 
                transform: scaleY(1.2) translateY(-10px);
                opacity: 0.8;
            }
        }

        @keyframes spark {
            0% {
                transform: translateY(0) scale(1);
                opacity: 1;
            }
            100% {
                transform: translateY(-100px) scale(0);
                opacity: 0;
            }
        }

        @keyframes gradientMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        @keyframes textGlow {
            0%, 100% { 
                filter: drop-shadow(0 0 10px rgba(255, 8, 68, 0.8));
            }
            50% { 
                filter: drop-shadow(0 0 20px rgba(255, 8, 68, 1));
            }
        }

        @keyframes floatUp {
            0% {
                transform: translateY(100vh) scale(0);
                opacity: 0;
            }
            20% {
                opacity: 1;
            }
            100% {
                transform: translateY(-20vh) scale(1);
                opacity: 0;
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Pulsing rings */
        .ring {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 250px;
            height: 250px;
            border: 2px solid rgba(255, 8, 68, 0.5);
            border-radius: 50%;
            animation: pulseRing 2s ease-out infinite;
        }

        .ring:nth-child(1) { animation-delay: 0s; }
        .ring:nth-child(2) { animation-delay: 0.5s; }
        .ring:nth-child(3) { animation-delay: 1s; }

        @keyframes pulseRing {
            0% {
                transform: translate(-50%, -50%) scale(0.8);
                opacity: 1;
            }
            100% {
                transform: translate(-50%, -50%) scale(1.5);
                opacity: 0;
            }
        }
    </style>
</head>
<body>
    <div class="floating-hearts" id="floatingHearts"></div>

    <div class="container">
        <!-- Pulsing rings -->
        <div class="ring"></div>
        <div class="ring"></div>
        <div class="ring"></div>

        <!-- Heart with fire -->
        <div class="heart-container">
            <div class="heart"></div>
            <div class="fire">
                <div class="flame left"></div>
                <div class="flame main"></div>
                <div class="flame right"></div>
            </div>
        </div>

        <!-- Nama Destiya -->
        <div class="name-container">
            <div class="name">DESTIYA</div>
            <div class="message">❤️ I Love You ❤️</div>
        </div>
    </div>

    <script>
        // Create floating hearts
        function createFloatingHeart() {
            const container = document.getElementById('floatingHearts');
            const heart = document.createElement('div');
            heart.className = 'float-heart';
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (3 + Math.random() * 2) + 's';
            heart.style.animationDelay = Math.random() * 2 + 's';
            container.appendChild(heart);

            // Remove heart after animation
            setTimeout(() => {
                heart.remove();
            }, 5000);
        }

        // Create floating hearts periodically
        setInterval(createFloatingHeart, 500);

        // Create sparks
        function createSpark() {
            const container = document.querySelector('.fire');
            for (let i = 0; i < 3; i++) {
                const spark = document.createElement('div');
                spark.className = 'spark';
                spark.style.left = (30 + Math.random() * 40) + 'px';
                spark.style.animationDelay = Math.random() * 0.5 + 's';
                spark.style.animation = 'spark 1s ease-out forwards';
                container.appendChild(spark);

                setTimeout(() => spark.remove(), 1000);
            }
        }

        setInterval(createSpark, 300);

        // Add interactive mouse effect
        document.addEventListener('mousemove', (e) => {
            const container = document.querySelector('.container');
            const x = (window.innerWidth / 2 - e.clientX) / 50;
            const y = (window.innerHeight / 2 - e.clientY) / 50;
            container.style.transform = `translate(${x}px, ${y}px)`;
        });

        // Make hearts clickable
        document.querySelector('.heart-container').addEventListener('click', () => {
            // Create burst of hearts
            for (let i = 0; i < 10; i++) {
                setTimeout(createFloatingHeart, i * 100);
            }
        });
    </script>
</body>
</html>
