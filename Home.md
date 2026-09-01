Welcome to the idk- wiki!<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wrestling Game - Celebrity Edition</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #1e1e1e 0%, #2d2d2d 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            color: white;
        }

        #gameContainer {
            width: 1200px;
            height: 600px;
            background: #1a1a1a;
            border: 3px solid #FFD700;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.5);
            position: relative;
            overflow: hidden;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        .ui-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 10;
            pointer-events: none;
        }

        .menu-screen {
            text-align: center;
            background: rgba(30, 30, 30, 0.95);
            padding: 40px;
            border-radius: 10px;
            pointer-events: all;
        }

        .menu-screen h1 {
            font-size: 72px;
            color: #FFD700;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
        }

        .menu-screen h2 {
            font-size: 36px;
            color: #c0c0c0;
            margin-bottom: 40px;
        }

        .menu-button {
            font-size: 24px;
            color: #fff;
            margin: 15px 0;
            cursor: pointer;
            padding: 10px 20px;
            background: rgba(255, 215, 0, 0.1);
            border: 2px solid #FFD700;
            border-radius: 5px;
            transition: all 0.3s;
        }

        .menu-button:hover {
            background: rgba(255, 215, 0, 0.3);
            transform: scale(1.05);
        }

        .instructions {
            font-size: 14px;
            color: #aaa;
            margin-top: 30px;
            max-width: 600px;
        }

        .status-bar {
            position: absolute;
            top: 10px;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 20px;
            z-index: 5;
            font-size: 18px;
            font-weight: bold;
        }

        .health-bar {
            width: 250px;
            height: 30px;
            background: #333;
            border: 2px solid #fff;
            border-radius: 5px;
            overflow: hidden;
        }

        .health-fill {
            height: 100%;
            background: linear-gradient(90deg, #00ff00, #00aa00);
            transition: width 0.2s;
        }

        .health-text {
            position: absolute;
            width: 250px;
            height: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 14px;
        }

        .controls-info {
            position: absolute;
            bottom: 10px;
            left: 10px;
            font-size: 12px;
            background: rgba(0, 0, 0, 0.7);
            padding: 10px;
            border-radius: 5px;
            max-width: 300px;
        }

        @media (max-width: 1300px) {
            #gameContainer {
                width: 90vw;
                height: 45vw;
                max-width: 1200px;
                max-height: 600px;
            }
        }
    </style>
</head>
<body>
    <div id="gameContainer">
        <canvas id="gameCanvas" width="1200" height="600"></canvas>
        <div class="status-bar" id="statusBar" style="display: none;">
            <div>
                <div style="color: #0f0;">Player</div>
                <div class="health-bar">
                    <div class="health-fill" id="player-health" style="width: 100%;"></div>
                </div>
            </div>
            <div style="text-align: center;">
                <div id="timer" style="font-size: 24px;">5:00</div>
            </div>
            <div style="text-align: right;">
                <div style="color: #f00;">Opponent</div>
                <div class="health-bar">
                    <div class="health-fill" id="opponent-health" style="width: 100%;"></div>
                </div>
            </div>
        </div>
        <div class="controls-info" id="controlsInfo" style="display: none;">
            <strong>Controls:</strong><br>
            ← → or A/D = Move<br>
            SPACE/W = Jump<br>
            ESC = Menu
        </div>
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // Game States
        const STATES = {
            MENU: 'menu',
            TUTORIAL: 'tutorial',
            SELECT_PLAYER: 'select_player',
            SELECT_OPPONENT: 'select_opponent',
            MATCH: 'match',
            RESULT: 'result'
        };

        // Celebrity Database
        const CELEBRITIES = {
            the_rock: {
                name: 'The Rock',
                real_name: 'Dwayne Johnson',
                health: 130,
                strength: 18,
                speed: 9,
                defense: 10,
                color: '#8B4513'
            },
            stonecold: {
                name: 'Stone Cold',
                real_name: 'Steve Austin',
                health: 115,
                strength: 17,
                speed: 8,
                defense: 7,
                color: '#C86432'
            },
            undertaker: {
                name: 'The Undertaker',
                real_name: 'Mark Calaway',
                health: 140,
                strength: 16,
                speed: 6,
                defense: 11,
                color: '#000000'
            },
            hogan: {
                name: 'Hulk Hogan',
                real_name: 'Terry Bollea',
                health: 125,
                strength: 16,
                speed: 5,
                defense: 9,
                color: '#FFD700'
            },
            messi: {
                name: 'Messi',
                real_name: 'Lionel Messi',
                health: 95,
                strength: 11,
                speed: 16,
                defense: 7,
                color: '#0032C8'
            },
            ronaldo: {
                name: 'Ronaldo',
                real_name: 'Cristiano Ronaldo',
                health: 125,
                strength: 15,
                speed: 13,
                defense: 8,
                color: '#FF0000'
            },
            mike_tyson: {
                name: 'Iron Mike',
                real_name: 'Mike Tyson',
                health: 120,
                strength: 20,
                speed: 10,
                defense: 8,
                color: '#000000'
            },
            maradona: {
                name: 'Maradona',
                real_name: 'Diego Maradona',
                health: 100,
                strength: 12,
                speed: 14,
                defense: 6,
                color: '#0000C8'
            },
            pele: {
                name: 'Pele',
                real_name: 'Pele',
                health: 110,
                strength: 13,
                speed: 12,
                defense: 8,
                color: '#FFD700'
            },
            strongman: {
                name: 'The Mountain',
                real_name: 'Hafthór Björnsson',
                health: 150,
                strength: 22,
                speed: 4,
                defense: 12,
                color: '#646496'
            }
        };

        // Game Object
        const game = {
            state: STATES.MENU,
            selectedPlayer: null,
            selectedOpponent: null,
            player: null,
            opponent: null,
            timeElapsed: 0,
            timeLimit: 300,
            winner: null,
            keys: {}
        };

        // Wrestler Class
        class Wrestler {
            constructor(data, x, isPlayer) {
                this.name = data.name;
                this.x = x;
                this.y = canvas.height - 150;
                this.width = 40;
                this.height = 80;
                this.velocityY = 0;
                this.velocityX = 0;
                this.health = data.health;
                this.maxHealth = data.health;
                this.strength = data.strength;
                this.speed = data.speed;
                this.defense = data.defense;
                this.color = data.color;
                this.isPlayer = isPlayer;
                this.isGrounded = true;
                this.friction = 0.8;
                this.acceleration = 0.5;
            }

            moveLeft() {
                if (this.x > 20) this.velocityX = -this.speed;
            }

            moveRight() {
                if (this.x < canvas.width - 60) this.velocityX = this.speed;
            }

            stop() {
                this.velocityX *= this.friction;
            }

            jump() {
                if (this.isGrounded) {
                    this.velocityY = -15;
                    this.isGrounded = false;
                }
            }

            attack(opponent) {
                const distance = Math.abs(this.x - opponent.x);
                if (distance < 80) {
                    const damage = Math.random() * this.strength + (this.strength / 2);
                    return damage;
                }
                return 0;
            }

            takeDamage(damage) {
                this.health = Math.max(0, this.health - damage);
            }

            update() {
                // Gravity
                this.velocityY += 0.8;
                this.y += this.velocityY;

                // Ground collision
                const matY = canvas.height - 100;
                if (this.y + this.height >= matY) {
                    this.y = matY - this.height;
                    this.velocityY = 0;
                    this.isGrounded = true;
                } else {
                    this.isGrounded = false;
                }

                // Horizontal movement
                this.x += this.velocityX;
                this.velocityX *= this.friction;

                // Boundary
                this.x = Math.max(20, Math.min(canvas.width - 60, this.x));
            }

            draw() {
                ctx.fillStyle = this.color;
                ctx.fillRect(this.x, this.y, this.width, this.height);

                // Health bar above wrestler
                const barWidth = 40;
                const barHeight = 8;
                ctx.fillStyle = '#333';
                ctx.fillRect(this.x - 10, this.y - 20, barWidth, barHeight);

                const healthPercent = this.health / this.maxHealth;
                ctx.fillStyle = healthPercent > 0.5 ? '#00ff00' : healthPercent > 0.25 ? '#ffff00' : '#ff0000';
                ctx.fillRect(this.x - 10, this.y - 20, barWidth * healthPercent, barHeight);

                ctx.strokeStyle = '#fff';
                ctx.lineWidth = 1;
                ctx.strokeRect(this.x - 10, this.y - 20, barWidth, barHeight);

                // Name
                ctx.fillStyle = '#fff';
                ctx.font = '12px Arial';
                ctx.textAlign = 'center';
                ctx.fillText(this.name, this.x + this.width / 2, this.y - 30);
            }
        }

        // Draw Functions
        function drawMenu() {
            ctx.fillStyle = 'rgba(30, 30, 30, 0.95)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = '#FFD700';
            ctx.font = 'bold 72px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('WRESTLING GAME', canvas.width / 2, 100);

            ctx.fillStyle = '#c0c0c0';
            ctx.font = '36px Arial';
            ctx.fillText('Celebrity Edition', canvas.width / 2, 160);

            ctx.fillStyle = '#fff';
            ctx.font = '24px Arial';
            ctx.fillText('Press SPACE to Start', canvas.width / 2, 280);
            ctx.fillText('Press T for Tutorial', canvas.width / 2, 330);
            ctx.fillText('Press Q to Quit', canvas.width / 2, 380);

            ctx.fillStyle = '#9999ff';
            ctx.font = '14px Arial';
            ctx.fillText('Fight as: The Rock, Undertaker, Messi, Ronaldo, Mike Tyson + more!', canvas.width / 2, 500);
        }

        function drawSelectScreen(title, celebrities) {
            ctx.fillStyle = 'rgba(30, 30, 30, 0.95)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = '#FFD700';
            ctx.font = 'bold 48px Arial';
            ctx.textAlign = 'center';
            ctx.fillText(title, canvas.width / 2, 60);

            ctx.fillStyle = '#fff';
            ctx.font = '18px Arial';
            ctx.textAlign = 'left';

            let y = 120;
            celebrities.forEach((key, index) => {
                const celeb = CELEBRITIES[key];
                ctx.fillStyle = celeb.color;
                ctx.fillText(`${index + 1}. ${celeb.name} (STR:${celeb.strength} SPD:${celeb.speed})`, 60, y);
                y += 40;
            });

            ctx.fillStyle = '#9999ff';
            ctx.font = '16px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('Press 1-9 to select or R for random', canvas.width / 2, canvas.height - 80);
        }

        function drawArena() {
            // Background
            ctx.fillStyle = '#323232';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Mat
            const matY = canvas.height - 100;
            ctx.fillStyle = '#964632';
            ctx.fillRect(0, matY, canvas.width, 100);

            // Ropes
            ctx.strokeStyle = '#c8c8c8';
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(20, matY - 20);
            ctx.lineTo(canvas.width - 20, matY - 20);
            ctx.stroke();

            ctx.beginPath();
            ctx.moveTo(20, matY + 20);
            ctx.lineTo(canvas.width - 20, matY + 20);
            ctx.stroke();
        }

        function drawMatch() {
            drawArena();
            game.player.draw();
            game.opponent.draw();

            // Update health bars
            const playerPercent = (game.player.health / game.player.maxHealth) * 100;
            const opponentPercent = (game.opponent.health / game.opponent.maxHealth) * 100;
            document.getElementById('player-health').style.width = playerPercent + '%';
            document.getElementById('opponent-health').style.width = opponentPercent + '%';

            // Update timer
            const minutes = Math.floor(game.timeElapsed / 60);
            const seconds = Math.floor(game.timeElapsed % 60);
            document.getElementById('timer').textContent = `${minutes}:${seconds.toString().padStart(2, '0')}`;
        }

        function drawResult() {
            ctx.fillStyle = 'rgba(30, 30, 30, 0.95)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = '#FFD700';
            ctx.font = 'bold 72px Arial';
            ctx.textAlign = 'center';

            if (game.winner) {
                ctx.fillText(`${game.winner.name} WINS!`, canvas.width / 2, 150);
                ctx.fillStyle = '#00ff00';
                ctx.font = '24px Arial';
                ctx.fillText(`Health: ${Math.floor(game.winner.health)}/${game.winner.maxHealth}`, canvas.width / 2, 250);
            } else {
                ctx.fillText("IT'S A DRAW!", canvas.width / 2, 150);
            }

            ctx.fillStyle = '#fff';
            ctx.font = '24px Arial';
            ctx.fillText('Press SPACE to play again', canvas.width / 2, 380);
            ctx.fillText('Press M for menu', canvas.width / 2, 430);
        }

        // Game Loop
        function update() {
            if (game.state === STATES.MATCH) {
                game.timeElapsed += 1/60;

                // Update wrestlers
                game.player.update();
                game.opponent.update();

                // Player attacks
                if (Math.random() > 0.95) {
                    const damage = game.player.attack(game.opponent);
                    if (damage > 0) {
                        game.opponent.takeDamage(damage);
                    }
                }

                // AI attacks
                const distance = Math.abs(game.opponent.x - game.player.x);
                if (distance > 200) {
                    if (game.opponent.x < game.player.x) {
                        game.opponent.moveRight();
                    } else {
                        game.opponent.moveLeft();
                    }
                } else {
                    game.opponent.stop();
                    if (Math.random() > 0.93) {
                        const damage = game.opponent.attack(game.player);
                        if (damage > 0) {
                            game.player.takeDamage(damage);
                        }
                    }
                    if (Math.random() > 0.98 && game.opponent.isGrounded) {
                        game.opponent.jump();
                    }
                }

                // Check win conditions
                if (game.player.health <= 0) {
                    game.winner = game.opponent;
                    game.state = STATES.RESULT;
                } else if (game.opponent.health <= 0) {
                    game.winner = game.player;
                    game.state = STATES.RESULT;
                } else if (game.timeElapsed >= game.timeLimit) {
                    if (game.player.health > game.opponent.health) {
                        game.winner = game.player;
                    } else if (game.opponent.health > game.player.health) {
                        game.winner = game.opponent;
                    }
                    game.state = STATES.RESULT;
                }
            }
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            if (game.state === STATES.MENU) {
                drawMenu();
            } else if (game.state === STATES.SELECT_PLAYER) {
                const keys = Object.keys(CELEBRITIES);
                drawSelectScreen('SELECT YOUR WRESTLER', keys);
            } else if (game.state === STATES.SELECT_OPPONENT) {
                const keys = Object.keys(CELEBRITIES);
                drawSelectScreen('SELECT YOUR OPPONENT', keys);
            } else if (game.state === STATES.MATCH) {
                drawMatch();
            } else if (game.state === STATES.RESULT) {
                drawResult();
            }
        }

        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }

        // Input Handling
        document.addEventListener('keydown', (e) => {
            game.keys[e.key.toLowerCase()] = true;

            if (game.state === STATES.MENU) {
                if (e.key === ' ') {
                    game.state = STATES.SELECT_PLAYER;
                }
                if (e.key.toLowerCase() === 't') {
                    // Tutorial placeholder
                    game.state = STATES.SELECT_PLAYER;
                }
                if (e.key.toLowerCase() === 'q') {
                    alert('Thanks for playing!');
                }
            }

            if (game.state === STATES.SELECT_PLAYER || game.state === STATES.SELECT_OPPONENT) {
                const keys = Object.keys(CELEBRITIES);
                const num = parseInt(e.key);
                if (!isNaN(num) && num > 0 && num <= keys.length) {
                    if (game.state === STATES.SELECT_PLAYER) {
                        game.selectedPlayer = keys[num - 1];
                        game.state = STATES.SELECT_OPPONENT;
                    } else {
                        game.selectedOpponent = keys[num - 1];
                        startMatch();
                    }
                }
                if (e.key.toLowerCase() === 'r') {
                    const random = keys[Math.floor(Math.random() * keys.length)];
                    if (game.state === STATES.SELECT_PLAYER) {
                        game.selectedPlayer = random;
                        game.state = STATES.SELECT_OPPONENT;
                    } else {
                        game.selectedOpponent = random;
                        startMatch();
                    }
                }
            }

            if (game.state === STATES.MATCH) {
                if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') {
                    game.player.moveLeft();
                }
                if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') {
                    game.player.moveRight();
                }
                if (e.key === ' ' || e.key.toLowerCase() === 'w') {
                    game.player.jump();
                    e.preventDefault();
                }
                if (e.key === 'Escape') {
                    game.state = STATES.MENU;
                }
            }

            if (game.state === STATES.RESULT) {
                if (e.key === ' ') {
                    game.state = STATES.SELECT_OPPONENT;
                    game.timeElapsed = 0;
                }
                if (e.key.toLowerCase() === 'm') {
                    game.state = STATES.MENU;
                    game.selectedPlayer = null;
                    game.selectedOpponent = null;
                }
            }
        });

        document.addEventListener('keyup', (e) => {
            game.keys[e.key.toLowerCase()] = false;
            if (e.key === 'ArrowLeft' || e.key === 'ArrowRight' || e.key.toLowerCase() === 'a' || e.key.toLowerCase() === 'd') {
                game.player.stop();
            }
        });

        function startMatch() {
            const playerData = CELEBRITIES[game.selectedPlayer];
            const opponentData = CELEBRITIES[game.selectedOpponent];

            game.player = new Wrestler(playerData, 150, true);
            game.opponent = new Wrestler(opponentData, canvas.width - 200, false);
            game.timeElapsed = 0;
            game.winner = null;
            game.state = STATES.MATCH;

            document.getElementById('statusBar').style.display = 'flex';
            document.getElementById('controlsInfo').style.display = 'block';
        }

        // Start game loop
        gameLoop();
    </script>
</body>
</html>

