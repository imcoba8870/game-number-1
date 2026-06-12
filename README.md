# game-number-1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chuchu PvP Game</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #87CEEB;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 10px;
        }

        #gameContainer {
            position: relative;
            width: 1000px;
            height: 600px;
            background: linear-gradient(to bottom, #87CEEB 0%, #E0F6FF 100%);
            border: 3px solid #333;
            overflow: hidden;
            box-shadow: 0 0 20px rgba(0,0,0,0.3);
        }

        /* Map elements */
        .platform {
            position: absolute;
            background-color: #8B4513;
            border: 2px solid #654321;
            box-shadow: inset 0 2px 0 rgba(255,255,255,0.3), 0 4px 8px rgba(0,0,0,0.2);
        }

        .platform.dirt {
            background: repeating-linear-gradient(
                90deg,
                #8B4513,
                #8B4513 10px,
                #A0522D 10px,
                #A0522D 20px
            );
        }

        .pipe {
            position: absolute;
            background-color: #228B22;
            border: 2px solid #1a6b1a;
            border-radius: 50%;
        }

        .ladder {
            position: absolute;
            width: 30px;
            background-color: #CD853F;
            background-image: 
                linear-gradient(90deg, transparent 40%, #8B4513 40%, #8B4513 60%, transparent 60%),
                repeating-linear-gradient(0deg, #8B4513 0px, #8B4513 3px, transparent 3px, transparent 20px);
        }

        /* Player styles */
        .player {
            position: absolute;
            width: 40px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .chuchu {
            width: 100%;
            height: 100%;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Chuchu body - jelly-like appearance */
        .chuchu-body {
            position: absolute;
            width: 35px;
            height: 45px;
            border-radius: 50% 50% 45% 45%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: inset -2px -2px 5px rgba(0,0,0,0.2), 0 4px 8px rgba(0,0,0,0.3);
        }

        /* Chuchu eyes */
        .eye {
            position: absolute;
            width: 8px;
            height: 10px;
            background-color: white;
            border-radius: 50%;
            top: 12px;
            z-index: 2;
        }

        .eye::after {
            content: '';
            position: absolute;
            width: 4px;
            height: 6px;
            background-color: black;
            border-radius: 50%;
            top: 2px;
            left: 2px;
        }

        .eye.left {
            left: 8px;
        }

        .eye.right {
            right: 8px;
        }

        /* Weapon holder */
        .weapon-holder {
            position: absolute;
            right: -15px;
            top: 15px;
            width: 30px;
            height: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
        }

        /* Fist hand animation */
        .fist-hand {
            position: absolute;
            width: 12px;
            height: 16px;
            background-color: inherit;
            border-radius: 60% 40% 50% 50%;
            z-index: 3;
        }

        @keyframes fistSwing {
            0% {
                transform: rotate(0deg) translateX(0);
                opacity: 1;
            }
            50% {
                transform: rotate(90deg) translateX(20px);
                opacity: 1;
            }
            100% {
                transform: rotate(0deg) translateX(0);
                opacity: 1;
            }
        }

        .fist-attacking {
            animation: fistSwing 0.3s ease-in-out;
        }

        /* Weapon indicator */
        .weapon-indicator {
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 12px;
            color: #333;
            font-weight: bold;
            text-shadow: 1px 1px 2px rgba(255,255,255,0.8);
            min-width: 60px;
            text-align: center;
        }

        /* Projectiles */
        .projectile {
            position: absolute;
            border-radius: 50%;
        }

        .bullet {
            width: 6px;
            height: 6px;
            background-color: #FFD700;
            box-shadow: 0 0 4px #FFA500;
        }

        .arrow {
            width: 4px;
            height: 15px;
            background-color: #8B4513;
            clip-path: polygon(0 0, 100% 30%, 100% 70%, 0 100%);
        }

        .grenade {
            width: 12px;
            height: 12px;
            background-color: #2F4F4F;
            border-radius: 50%;
            border: 1px solid #000;
            box-shadow: inset -1px -1px 2px rgba(255,255,255,0.3);
        }

        .jelly {
            width: 16px;
            height: 16px;
            border-radius: 50%;
            background: radial-gradient(circle at 35% 35%, rgba(255,255,255,0.6), rgba(150,100,200,0.8));
            border: 2px solid #8B5BA8;
            position: relative;
            overflow: hidden;
        }

        .jelly::before {
            content: '';
            position: absolute;
            width: 4px;
            height: 4px;
            background-color: rgba(0,0,0,0.7);
            border-radius: 50%;
            top: 4px;
            left: 3px;
        }

        .jelly::after {
            content: '';
            position: absolute;
            width: 4px;
            height: 4px;
            background-color: rgba(0,0,0,0.7);
            border-radius: 50%;
            top: 4px;
            right: 3px;
        }

        .explosion {
            position: absolute;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: radial-gradient(circle, #FFD700, #FFA500, #FF6347);
            box-shadow: 0 0 30px #FF4500;
            pointer-events: none;
        }

        /* UI */
        #ui {
            position: absolute;
            top: 10px;
            left: 10px;
            color: #333;
            font-weight: bold;
            background: rgba(255,255,255,0.9);
            padding: 10px;
            border-radius: 5px;
            z-index: 100;
        }

        .player-info {
            margin: 5px 0;
            font-size: 14px;
        }

        .health-bar {
            width: 100px;
            height: 10px;
            background-color: #ddd;
            border: 1px solid #333;
            border-radius: 3px;
            display: inline-block;
            margin-left: 5px;
            overflow: hidden;
        }

        .health-fill {
            height: 100%;
            background-color: #4CAF50;
            width: 100%;
            transition: width 0.1s;
        }

        .weapon-list {
            position: absolute;
            bottom: 10px;
            left: 10px;
            background: rgba(255,255,255,0.95);
            padding: 10px;
            border-radius: 5px;
            font-size: 12px;
            z-index: 100;
        }

        .weapon-item {
            margin: 3px 0;
            color: #333;
        }

        .weapon-item.active {
            color: #FF0000;
            font-weight: bold;
        }

        .instructions {
            position: absolute;
            bottom: 10px;
            right: 10px;
            background: rgba(255,255,255,0.95);
            padding: 10px;
            border-radius: 5px;
            font-size: 11px;
            max-width: 200px;
            z-index: 100;
        }

        .damage-text {
            position: absolute;
            color: #FF0000;
            font-weight: bold;
            font-size: 14px;
            pointer-events: none;
            text-shadow: 1px 1px 2px rgba(255,255,255,0.8);
        }
    </style>
</head>
<body>
    <div id="gameContainer"></div>

    <script>
        // Game constants
        const GAME_WIDTH = 1000;
        const GAME_HEIGHT = 600;
        const GRAVITY = 0.6;
        const FRICTION = 0.85;
        const MAX_HEALTH = 100;
        const RESPAWN_TIME = 2000;

        // Weapon types
        const WEAPONS = {
            FISTS: 'fists',
            SWORD: 'sword',
            GUN: 'gun',
            BOW: 'bow',
            GRENADE: 'grenade',
            JELLY: 'jelly'
        };

        // Game state
        class Game {
            constructor() {
                this.container = document.getElementById('gameContainer');
                this.players = [];
                this.projectiles = [];
                this.explosions = [];
                this.platforms = [];
                this.ladders = [];
                this.keys = {};
                this.frameCount = 0;

                this.setupMap();
                this.setupPlayers();
                this.setupEventListeners();
                this.createUI();
                this.gameLoop();
            }

            setupMap() {
                // Ground
                this.addPlatform(0, 550, 1000, 50);

                // Platform 1
                this.addPlatform(50, 450, 250, 30);

                // Platform 2
                this.addPlatform(700, 450, 250, 30);

                // Platform 3 (middle)
                this.addPlatform(350, 350, 300, 30);

                // Small platforms
                this.addPlatform(100, 300, 120, 25);
                this.addPlatform(780, 300, 120, 25);

                // High platform
                this.addPlatform(400, 200, 200, 25);

                // Ladder 1
                this.addLadder(150, 380, 100);

                // Ladder 2
                this.addLadder(850, 380, 100);

                // Ladder 3
                this.addLadder(500, 300, 100);
            }

            addPlatform(x, y, width, height) {
                const platform = document.createElement('div');
                platform.className = 'platform dirt';
                platform.style.left = x + 'px';
                platform.style.top = y + 'px';
                platform.style.width = width + 'px';
                platform.style.height = height + 'px';
                this.container.appendChild(platform);

                this.platforms.push({
                    x, y, width, height
                });
            }

            addLadder(x, y, height) {
                const ladder = document.createElement('div');
                ladder.className = 'ladder';
                ladder.style.left = x + 'px';
                ladder.style.top = y + 'px';
                ladder.style.height = height + 'px';
                this.container.appendChild(ladder);

                this.ladders.push({
                    x, y, width: 30, height
                });
            }

            setupPlayers() {
                // Player 1 (Red Chuchu)
                this.players.push(new Player(1, 100, 500, '#FF6B6B'));

                // Player 2 (Blue Chuchu)
                this.players.push(new Player(2, 800, 500, '#4A90E2'));
            }

            setupEventListeners() {
                window.addEventListener('keydown', (e) => {
                    this.keys[e.key.toLowerCase()] = true;
                });

                window.addEventListener('keyup', (e) => {
                    this.keys[e.key.toLowerCase()] = false;
                });
            }

            createUI() {
                const ui = document.createElement('div');
                ui.id = 'ui';

                const weaponList = document.createElement('div');
                weaponList.className = 'weapon-list';
                weaponList.innerHTML = `
                    <div style="margin-bottom: 5px; font-weight: bold;">Weapons:</div>
                    <div class="weapon-item" id="weapon-1">1: Fists (melee)</div>
                    <div class="weapon-item" id="weapon-2">2: Sword (melee)</div>
                    <div class="weapon-item" id="weapon-3">3: Gun (projectile)</div>
                    <div class="weapon-item" id="weapon-4">4: Bow (projectile)</div>
                    <div class="weapon-item" id="weapon-5">5: Grenade (throw)</div>
                    <div class="weapon-item" id="weapon-6">6: Jelly (throw)</div>
                `;

                const instructions = document.createElement('div');
                instructions.className = 'instructions';
                instructions.innerHTML = `
                    <b>Player 1:</b> WASD + Space<br>
                    Q/E/R/T/Y/U = Weapons<br>
                    Z/Enter = Attack<br>
                    <br>
                    <b>Player 2:</b> Arrow Keys + Shift<br>
                    1/2/3/4/5/6 = Weapons<br>
                    Z/Enter = Attack
                `;

                this.container.appendChild(ui);
                this.container.appendChild(weaponList);
                this.container.appendChild(instructions);
            }

            update() {
                this.frameCount++;

                // Update players
                for (let player of this.players) {
                    player.update(this);
                }

                // Check collisions
                this.checkCollisions();

                // Update projectiles
                for (let i = this.projectiles.length - 1; i >= 0; i--) {
                    this.projectiles[i].update(this);
                    if (this.projectiles[i].markedForDeletion) {
                        this.projectiles.splice(i, 1);
                    }
                }

                // Update explosions
                for (let i = this.explosions.length - 1; i >= 0; i--) {
                    this.explosions[i].age++;
                    if (this.explosions[i].age > 15) {
                        this.explosions[i].element.remove();
                        this.explosions.splice(i, 1);
                    }
                }

                this.updateUI();
            }

            checkCollisions() {
                // Player to projectile collisions
                for (let projectile of this.projectiles) {
                    for (let player of this.players) {
                        if (player.alive && projectile.owner !== player.id) {
                            if (this.isColliding(player, projectile)) {
                                player.takeDamage(projectile.damage, projectile.x, projectile.y);
                                projectile.markedForDeletion = true;
                            }
                        }
                    }
                }

                // Explosion collisions
                for (let explosion of this.explosions) {
                    for (let player of this.players) {
                        if (player.alive && explosion.owner !== player.id) {
                            if (this.isCollidingCircle(player, explosion)) {
                                player.takeDamage(explosion.damage, explosion.x, explosion.y);
                            }
                        }
                    }
                }
            }

            isColliding(obj1, obj2) {
                return obj1.x < obj2.x + 10 &&
                       obj1.x + obj1.width > obj2.x &&
                       obj1.y < obj2.y + 10 &&
                       obj1.y + obj1.height > obj2.y;
            }

            isCollidingCircle(player, circle) {
                const playerCenterX = player.x + player.width / 2;
                const playerCenterY = player.y + player.height / 2;
                const distance = Math.sqrt(
                    Math.pow(playerCenterX - circle.x, 2) +
                    Math.pow(playerCenterY - circle.y, 2)
                );
                return distance < 30 + 25;
            }

            updateUI() {
                const ui = document.getElementById('ui');
                if (!ui) return;

                let uiHTML = '';
                for (let player of this.players) {
                    const healthPercent = (player.health / MAX_HEALTH) * 100;
                    uiHTML += `
                        <div class="player-info">
                            <span>Player ${player.id}:</span>
                            <div class="health-bar">
                                <div class="health-fill" style="width: ${healthPercent}%; background-color: ${healthPercent > 50 ? '#4CAF50' : healthPercent > 25 ? '#FFD700' : '#FF6347'};"></div>
                            </div>
                            <span>${Math.max(0, Math.floor(player.health))}</span>
                        </div>
                    `;
                }
                ui.innerHTML = uiHTML;

                // Update weapon indicators
                for (let i = 1; i <= 6; i++) {
                    const elem = document.getElementById(`weapon-${i}`);
                    if (elem) {
                        const weapons = [WEAPONS.FISTS, WEAPONS.SWORD, WEAPONS.GUN, WEAPONS.BOW, WEAPONS.GRENADE, WEAPONS.JELLY];
                        if (this.players[0] && this.players[0].currentWeapon === weapons[i - 1]) {
                            elem.classList.add('active');
                        } else {
                            elem.classList.remove('active');
                        }
                    }
                }
            }

            gameLoop() {
                this.update();
                requestAnimationFrame(() => this.gameLoop());
            }

            createExplosion(x, y, owner, damage = 30) {
                const explosionDiv = document.createElement('div');
                explosionDiv.className = 'explosion';
                explosionDiv.style.left = (x - 30) + 'px';
                explosionDiv.style.top = (y - 30) + 'px';
                this.container.appendChild(explosionDiv);

                this.explosions.push({
                    x, y, owner, damage, age: 0, element: explosionDiv
                });

                setTimeout(() => {
                    if (explosionDiv.parentNode) {
                        explosionDiv.remove();
                    }
                }, 300);
            }
        }

        class Player {
            constructor(id, x, y, color) {
                this.id = id;
                this.x = x;
                this.y = y;
                this.width = 40;
                this.height = 50;
                this.vx = 0;
                this.vy = 0;
                this.color = color;
                this.health = MAX_HEALTH;
                this.alive = true;
                this.onGround = false;
                this.onLadder = false;
                this.currentWeapon = WEAPONS.FISTS;
                this.lastAttackTime = 0;
                this.lastProjectileTime = 0;
                this.lastThrowTime = 0;
                this.element = this.createElement();
                this.respawnTime = 0;
                this.facing = 1; // 1 for right, -1 for left

                // Control mapping
                if (id === 1) {
                    this.controls = {
                        left: 'a',
                        right: 'd',
                        up: 'w',
                        down: 's',
                        jump: ' ',
                        weapons: ['q', 'e', 'r', 't', 'y', 'u']
                    };
                } else {
                    this.controls = {
                        left: 'arrowleft',
                        right: 'arrowright',
                        up: 'arrowup',
                        down: 'arrowdown',
                        jump: 'shift',
                        weapons: ['1', '2', '3', '4', '5', '6']
                    };
                }
            }

            createElement() {
                const player = document.createElement('div');
                player.className = 'player';
                player.style.left = this.x + 'px';
                player.style.top = this.y + 'px';

                const chuchu = document.createElement('div');
                chuchu.className = 'chuchu';

                const body = document.createElement('div');
                body.className = 'chuchu-body';
                body.style.backgroundColor = this.color;

                const eyeLeft = document.createElement('div');
                eyeLeft.className = 'eye left';

                const eyeRight = document.createElement('div');
                eyeRight.className = 'eye right';

                body.appendChild(eyeLeft);
                body.appendChild(eyeRight);

                // Weapon holder
                const weaponHolder = document.createElement('div');
                weaponHolder.className = 'weapon-holder';
                weaponHolder.id = `weapon-holder-${this.id}`;
                weaponHolder.textContent = '✊';
                body.appendChild(weaponHolder);

                // Fist hand (for melee attacks)
                const fistHand = document.createElement('div');
                fistHand.className = 'fist-hand';
                fistHand.id = `fist-hand-${this.id}`;
                fistHand.style.backgroundColor = this.color;
                body.appendChild(fistHand);

                const weaponIndicator = document.createElement('div');
                weaponIndicator.className = 'weapon-indicator';
                weaponIndicator.textContent = '✊';

                chuchu.appendChild(body);
                chuchu.appendChild(weaponIndicator);
                player.appendChild(chuchu);

                document.getElementById('gameContainer').appendChild(player);
                return player;
            }

            update(game) {
                if (!this.alive) {
                    this.respawnTime--;
                    if (this.respawnTime <= 0) {
                        this.respawn();
                    }
                    return;
                }

                // Handle input
                this.handleInput(game);

                // Apply gravity
                if (!this.onLadder) {
                    this.vy += GRAVITY;
                }

                // Apply friction
                this.vx *= FRICTION;

                // Movement
                this.x += this.vx;
                this.y += this.vy;

                // Update facing direction
                if (this.vx > 0) this.facing = 1;
                else if (this.vx < 0) this.facing = -1;

                // Collision with platforms
                this.onGround = false;
                for (let platform of game.platforms) {
                    if (this.checkPlatformCollision(platform)) {
                        this.onGround = true;
                        this.vy = 0;
                        this.y = platform.y - this.height;
                    }
                }

                // Collision with ladders
                this.onLadder = false;
                for (let ladder of game.ladders) {
                    if (this.checkLadderCollision(ladder)) {
                        this.onLadder = true;
                    }
                }

                // Boundary checks
                if (this.x < 0) this.x = 0;
                if (this.x + this.width > GAME_WIDTH) this.x = GAME_WIDTH - this.width;
                if (this.y > GAME_HEIGHT) {
                    this.takeDamage(MAX_HEALTH, this.x, this.y);
                }

                // Update element
                this.element.style.left = this.x + 'px';
                this.element.style.top = this.y + 'px';

                // Update weapon holder based on facing
                const weaponHolder = this.element.querySelector('.weapon-holder');
                if (weaponHolder) {
                    weaponHolder.style.transform = this.facing < 0 ? 'scaleX(-1)' : 'scaleX(1)';
                }

                // Attack cooldown
                if (this.lastAttackTime > 0) this.lastAttackTime--;
                if (this.lastProjectileTime > 0) this.lastProjectileTime--;
                if (this.lastThrowTime > 0) this.lastThrowTime--;
            }

            handleInput(game) {
                const keys = game.keys;

                // Weapon selection
                for (let i = 0; i < this.controls.weapons.length; i++) {
                    if (keys[this.controls.weapons[i]]) {
                        const weaponList = [WEAPONS.FISTS, WEAPONS.SWORD, WEAPONS.GUN, WEAPONS.BOW, WEAPONS.GRENADE, WEAPONS.JELLY];
                        this.currentWeapon = weaponList[i];
                        this.updateWeaponDisplay();
                    }
                }

                // Movement
                if (keys[this.controls.left]) {
                    this.vx = -5;
                }
                if (keys[this.controls.right]) {
                    this.vx = 5;
                }

                // Ladder movement
                if (this.onLadder) {
                    if (keys[this.controls.up]) {
                        this.vy = -4;
                    } else if (keys[this.controls.down]) {
                        this.vy = 4;
                    } else {
                        this.vy = 0;
                    }
                } else {
                    // Jump
                    if (keys[this.controls.jump] && this.onGround) {
                        this.vy = -12;
                        this.onGround = false;
                    }
                }

                // Attack/Use weapon
                if (keys['z'] || keys['enter']) {
                    this.attack(game);
                }
            }

            attack(game) {
                if (this.currentWeapon === WEAPONS.FISTS || this.currentWeapon === WEAPONS.SWORD) {
                    if (this.lastAttackTime <= 0) {
                        this.performMeleeAttack(game);
                        this.lastAttackTime = 20;
                    }
                } else if (this.currentWeapon === WEAPONS.GUN || this.currentWeapon === WEAPONS.BOW) {
                    if (this.lastProjectileTime <= 0) {
                        this.fireProjectile(game);
                        this.lastProjectileTime = 15;
                    }
                } else if (this.currentWeapon === WEAPONS.GRENADE || this.currentWeapon === WEAPONS.JELLY) {
                    if (this.lastThrowTime <= 0) {
                        this.throwWeapon(game);
                        this.lastThrowTime = 30;
                    }
                }
            }

            performMeleeAttack(game) {
                // Animate fist swing
                const fistHand = this.element.querySelector('.fist-hand');
                if (fistHand) {
                    fistHand.classList.remove('fist-attacking');
                    // Trigger reflow to restart animation
                    void fistHand.offsetWidth;
                    fistHand.classList.add('fist-attacking');
                }

                const damage = this.currentWeapon === WEAPONS.SWORD ? 25 : 15;
                const range = this.currentWeapon === WEAPONS.SWORD ? 60 : 40;

                // Check for nearby players
                for (let other of game.players) {
                    if (other.id !== this.id && other.alive) {
                        const distance = Math.sqrt(
                            Math.pow(other.x - this.x, 2) +
                            Math.pow(other.y - this.y, 2)
                        );
                        if (distance < range) {
                            other.takeDamage(damage, other.x, other.y);
                        }
                    }
                }
            }

            fireProjectile(game) {
                const projectileX = this.x + this.width / 2;
                const projectileY = this.y + this.height / 2;
                const speed = this.currentWeapon === WEAPONS.GUN ? 8 : 6;
                const damage = this.currentWeapon === WEAPONS.GUN ? 20 : 15;
                const type = this.currentWeapon === WEAPONS.GUN ? 'bullet' : 'arrow';

                const projectile = new Projectile(
                    projectileX,
                    projectileY,
                    speed * this.facing,
                    0,
                    damage,
                    this.id,
                    type
                );
                game.projectiles.push(projectile);
            }

            throwWeapon(game) {
                const projectileX = this.x + this.width / 2;
                const projectileY = this.y + this.height / 2;
                const damage = this.currentWeapon === WEAPONS.GRENADE ? 35 : 25;
                const type = this.currentWeapon === WEAPONS.GRENADE ? 'grenade' : 'jelly';

                const projectile = new Projectile(
                    projectileX,
                    projectileY,
                    4 * this.facing,
                    -8,
                    damage,
                    this.id,
                    type,
                    1500
                );
                game.projectiles.push(projectile);
            }

            checkPlatformCollision(platform) {
                return this.x < platform.x + platform.width &&
                       this.x + this.width > platform.x &&
                       this.y + this.height <= platform.y + 10 &&
                       this.y + this.height + this.vy >= platform.y;
            }

            checkLadderCollision(ladder) {
                return this.x < ladder.x + ladder.width &&
                       this.x + this.width > ladder.x &&
                       this.y < ladder.y + ladder.height &&
                       this.y + this.height > ladder.y;
            }

            takeDamage(damage, hitX, hitY) {
                this.health -= damage;
                this.createDamageText(damage, hitX, hitY);

                if (this.health <= 0) {
                    this.die();
                }
            }

            createDamageText(damage, x, y) {
                const damageText = document.createElement('div');
                damageText.className = 'damage-text';
                damageText.textContent = '-' + Math.floor(damage);
                damageText.style.left = x + 'px';
                damageText.style.top = y + 'px';
                document.getElementById('gameContainer').appendChild(damageText);

                let posY = y;
                const interval = setInterval(() => {
                    posY -= 2;
                    damageText.style.top = posY + 'px';
                    damageText.style.opacity = Math.max(0, 1 - (y - posY) / 40);
                }, 30);

                setTimeout(() => {
                    clearInterval(interval);
                    damageText.remove();
                }, 1000);
            }

            die() {
                this.alive = false;
                this.respawnTime = RESPAWN_TIME / 16;
                this.element.style.opacity = '0.3';
            }

            respawn() {
                this.alive = true;
                this.health = MAX_HEALTH;
                this.element.style.opacity = '1';
                if (this.id === 1) {
                    this.x = 100;
                } else {
                    this.x = 800;
                }
                this.y = 500;
                this.vx = 0;
                this.vy = 0;
            }

            updateWeaponDisplay() {
                const weaponEmojis = {
                    'fists': '✊',
                    'sword': '⚔️',
                    'gun': '🔫',
                    'bow': '🏹',
                    'grenade': '💣',
                    'jelly': '🟣'
                };

                const weaponHolder = this.element.querySelector('.weapon-holder');
                const indicator = this.element.querySelector('.weapon-indicator');
                const emoji = weaponEmojis[this.currentWeapon] || '✊';
                
                if (weaponHolder) {
                    weaponHolder.textContent = emoji;
                }
                if (indicator) {
                    indicator.textContent = emoji;
                }
            }
        }

        class Projectile {
            constructor(x, y, vx, vy, damage, owner, type, fuse = 0) {
                this.x = x;
                this.y = y;
                this.vx = vx;
                this.vy = vy;
                this.damage = damage;
                this.owner = owner;
                this.type = type;
                this.fuse = fuse;
                this.maxFuse = fuse;
                this.markedForDeletion = false;
                this.bounceCount = 0;
                this.maxBounces = 5;
                this.element = this.createElement();
            }

            createElement() {
                const projectile = document.createElement('div');
                projectile.className = 'projectile ' + this.type;
                projectile.style.left = this.x + 'px';
                projectile.style.top = this.y + 'px';

                if (this.type === 'jelly') {
                    projectile.style.backgroundColor = '#B98EBF';
                }

                document.getElementById('gameContainer').appendChild(projectile);
                return projectile;
            }

            update(game) {
                // Apply gravity for thrown weapons
                if (this.type === 'grenade' || this.type === 'jelly') {
                    this.vy += GRAVITY;
                    this.vx *= 0.98; // Air friction
                }

                this.x += this.vx;
                this.y += this.vy;

                // Fuse timer
                if (this.fuse > 0) {
                    this.fuse--;
                    if (this.fuse === 0) {
                        game.createExplosion(this.x, this.y, this.owner, this.damage);
                        this.markedForDeletion = true;
                    }
                }

                // Platform collisions
                for (let platform of game.platforms) {
                    if (this.checkPlatformCollision(platform)) {
                        if (this.type === 'grenade' || this.type === 'jelly') {
                            // Bounce physics
                            this.vy = -this.vy * 0.7; // Energy loss on bounce
                            this.vx *= 0.8;
                            this.y = platform.y - 10;
                            this.bounceCount++;

                            // Stop bouncing after max bounces for grenades/jelly
                            if (this.bounceCount > this.maxBounces && this.fuse === 0) {
                                this.markedForDeletion = true;
                            }
                        } else {
                            // Bullets and arrows don't bounce
                            this.markedForDeletion = true;
                            return;
                        }
                    }
                }

                // Boundary checks
                if (this.x < -20 || this.x > GAME_WIDTH + 20 || this.y > GAME_HEIGHT + 20) {
                    this.markedForDeletion = true;
                }

                this.element.style.left = this.x + 'px';
                this.element.style.top = this.y + 'px';
            }

            checkPlatformCollision(platform) {
                return this.x + 10 > platform.x &&
                       this.x < platform.x + platform.width &&
                       this.y + 10 > platform.y &&
                       this.y < platform.y + platform.height &&
                       this.vy > 0;
            }
        }

        // Start the game
        const game = new Game();
    </script>
</body>
</html>
