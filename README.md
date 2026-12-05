<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Roue de la Chance</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            margin: 0;
            background-color: #f4f4f9;
        }
        .wheel-container {
            position: relative;
            width: 350px;
            height: 350px;
            margin-bottom: 20px;
        }
        .pointer {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 15px solid transparent;
            border-right: 15px solid transparent;
            border-top: 30px solid #222;
            z-index: 10;
        }
        canvas {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
            transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99);
        }
        button {
            padding: 12px 30px;
            font-size: 18px;
            font-weight: bold;
            color: white;
            background-color: #ff5722;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(255, 87, 34, 0.3);
            transition: background-color 0.2s;
        }
        button:hover {
            background-color: #e64a19;
        }
        button:disabled {
            background-color: #ccc;
            cursor: not-allowed;
        }
        #result {
            margin-top: 20px;
            font-size: 24px;
            font-weight: bold;
            color: #333;
            min-height: 32px;
        }
    </style>
</head>
<body>

    <div class="wheel-container">
        <div class="pointer"></div>
        <canvas id="wheel" width="500" height="500"></canvas>
    </div>

    <button id="spinBtn">Tourner la roue</button>
    <div id="result"></div>

    <script>
        const canvas = document.getElementById('wheel');
        const ctx = canvas.getContext('2d');
        const spinBtn = document.getElementById('spinBtn');
        const resultDiv = document.getElementById('result');

        // Liste des choix
        const options = [
            "Pizza",
            "Perdu",
            "Boisson 33 ml",
            "Boisson 1 L",
            "Perdu",
            "Gâteau brownie",
            "Salade"
        ];

        // Couleurs associées aux parts
        const colors = [
            "#FF6B6B", // Pizza
            "#7F8C8D", // Perdu
            "#4ECDC4", // Boisson 33 ml
            "#45B7D1", // Boisson 1 L
            "#7F8C8D", // Perdu
            "#F7B731", // Gâteau brownie
            "#20BF6B"  // Salade
        ];

        const numOptions = options.length;
        const arc = (2 * Math.PI) / numOptions;
        let currentRotation = 0;

        // Dessiner la roue
        function drawWheel() {
            const centerX = canvas.width / 2;
            const centerY = canvas.height / 2;
            const radius = canvas.width / 2;

            for (let i = 0; i < numOptions; i++) {
                // Décalage de -90° (-Math.PI/2) pour que l'index 0 commence en haut
                const angle = i * arc - Math.PI / 2;

                // Part de la roue
                ctx.beginPath();
                ctx.fillStyle = colors[i];
                ctx.moveTo(centerX, centerY);
                ctx.arc(centerX, centerY, radius, angle, angle + arc);
                ctx.lineTo(centerX, centerY);
                ctx.fill();
                ctx.strokeStyle = "#ffffff";
                ctx.lineWidth = 3;
                ctx.stroke();

                // Texte
                ctx.save();
                ctx.translate(centerX, centerY);
                ctx.rotate(angle + arc / 2);
                ctx.textAlign = "right";
                ctx.fillStyle = "#ffffff";
                ctx.font = "bold 24px sans-serif";
                ctx.fillText(options[i], radius - 30, 8);
                ctx.restore();
            }
        }

        // Lancer la rotation
        spinBtn.addEventListener('click', () => {
            spinBtn.disabled = true;
            resultDiv.textContent = "";

            // Rotation aléatoire (entre 5 et 10 tours complets + angle aléatoire)
            const randomSpins = Math.floor(Math.random() * 5) + 5;
            const randomExtraDegrees = Math.floor(Math.random() * 360);
            const totalDegree = randomSpins * 360 + randomExtraDegrees;

            currentRotation += totalDegree;
            canvas.style.transform = `rotate(${currentRotation}deg)`;

            // Calcul du résultat à la fin de l'animation (4 secondes)
            setTimeout(() => {
                const actualDeg = currentRotation % 360;
                const sliceDeg = 360 / numOptions;
                // Le pointeur est en haut (0°), la roue tourne dans le sens horaire
                const winningIndex = Math.floor((360 - actualDeg) / sliceDeg) % numOptions;
                
                const winner = options[winningIndex];
                if (winner === "Perdu") {
                    resultDiv.textContent = "Dommage, c'est perdu ! 😢";
                    resultDiv.style.color = "#7F8C8D";
                } else {
                    resultDiv.textContent = `Bravo ! Tu as gagné : ${winner} 🎉`;
                    resultDiv.style.color = "#20BF6B";
                }
                
                spinBtn.disabled = false;
            }, 4000);
        });

        drawWheel();
    </script>
</body>
</html>
