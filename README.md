<html lang="te">
<head>
    <meta charset="UTF-8">
    <title>Ugadi Unique Wishes 2026</title>
    <style>
        :root {
            --mango-yellow: #FFD700;
            --neem-green: #4CAF50;
            --jaggery-brown: #8B4513;
            --curtain-red: #800000;
        }

        body {
            margin: 0;
            background: var(--mango-yellow);
            font-family: 'Segoe UI', Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
            text-align: center;
        }

        #intro {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 25px;
        }

        /* Interactive Bowl */
        .bowl-container {
            background: rgba(255, 255, 255, 0.4);
            backdrop-filter: blur(10px);
            border-radius: 50%;
            border: 6px solid white;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            cursor: pointer;
            transition: transform 0.4s ease;
            width: 280px;
            height: 280px;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        .bowl-container:hover { transform: scale(1.05); }

        .ingredient-icon {
            font-size: 55px;
            position: absolute;
            transition: all 0.7s ease-in-out;
            pointer-events: none;
        }

        /* Fixed Instruction Text - Moved outside the bowl */
        .click-instruction {
            background: white;
            padding: 12px 25px;
            border-radius: 50px;
            color: var(--jaggery-brown);
            font-weight: bold;
            font-size: 1.2rem;
            border: 2px solid var(--jaggery-brown);
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            animation: pulseText 2s infinite;
        }

        @keyframes pulseText {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.05); opacity: 0.9; }
        }

        /* Final Message Box */
        #finalMessage {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 35px;
            border-radius: 25px;
            box-shadow: 0 25px 60px rgba(0,0,0,0.25);
            z-index: 100;
            width: 85%;
            max-width: 500px;
            animation: popIn 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        @keyframes popIn {
            0% { transform: translate(-50%, -50%) scale(0.5); opacity: 0; }
            100% { transform: translate(-50%, -50%) scale(1); opacity: 1; }
        }

        .btn-mix {
            margin-top: 25px;
            padding: 12px 30px;
            background: var(--curtain-red);
            color: white;
            border: none;
            border-radius: 30px;
            font-weight: bold;
            font-size: 1rem;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .floating-flowers {
            position: absolute;
            top: -10%;
            pointer-events: none;
            animation: fall 5s linear infinite;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }
    </style>
</head>
<body>

    <div id="intro">
        <h2 style="color: var(--jaggery-brown); margin: 0;">ఉగాది పచ్చడిని కలపండి...</h2>
        
        <div class="bowl-container" onclick="mixPachadi()">
            <span class="ingredient-icon" style="top:30px; left:60px;">🥭</span> 
            <span class="ingredient-icon" style="top:30px; right:60px;">🌿</span> 
            <span class="ingredient-icon" style="bottom:60px; left:50px;">🍯</span> 
            <span class="ingredient-icon" style="bottom:60px; right:50px;">🌶️</span> 
            <span class="ingredient-icon" style="top:110px; left:110px;">🧂</span> 
        </div>

        <div class="click-instruction">
            షడ్రుచుల సమ్మేళనం కోసం క్లిక్ చేయండి
        </div>
    </div>

    <div id="finalMessage">
        <h2 style="color: var(--jaggery-brown); margin: 0;">శ్రీ పరాభవ నామ సంవత్సర</h2>
        <h1 style="color: #FF4500; font-size: 2rem;">ఉగాది శుభాకాంక్షలు!</h1>
        <div style="font-size: 1.15rem; color: #333; line-height: 1.8;">
            <p>తీపి, వగరు, కారం, ఉప్పు, పులుపు, చేదు...</p>
            <p><strong>మీ జీవితం ఈ షడ్రుచుల వలె సమతుల్యంగా, ఆనందంగా ఉండాలని ఆకాంక్షిస్తూ..</strong></p>
            <hr style="border: 0; border-top: 2px solid #f2f2f2; margin: 20px 0;">
            <p style="color: #4B0082; font-weight: bold;">శ్రీ వేంకటేశ్వర స్వామి ఆశీస్సులు మీకు ఎల్లవేళలా ఉండాలి.</p>
        </div>
        <button class="btn-mix" onclick="location.reload()">మళ్ళీ చూడండి</button>
    </div>

    <script>
        function mixPachadi() {
            const icons = document.querySelectorAll('.ingredient-icon');
            icons.forEach(icon => {
                icon.style.top = '110px';
                icon.style.left = '110px';
                icon.style.opacity = '0';
                icon.style.transform = 'scale(0.2) rotate(180deg)';
            });

            setTimeout(() => {
                document.getElementById('intro').style.display = 'none';
                document.getElementById('finalMessage').style.display = 'block';
                createFlowers();
            }, 750);
        }

        function createFlowers() {
            const petals = ['🌸', '🌼', '🥭', '🍃'];
            for(let i=0; i<30; i++) {
                let flower = document.createElement('div');
                flower.className = 'floating-flowers';
                flower.innerHTML = petals[Math.floor(Math.random() * petals.length)];
                flower.style.left = Math.random() * 100 + 'vw';
                flower.style.fontSize = (Math.random() * 20 + 20) + 'px';
                flower.style.animationDuration = (Math.random() * 3 + 2) + 's';
                document.body.appendChild(flower);
            }
        }
    </script>
</body>
</html>
