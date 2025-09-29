<!DOCTYPE html>
<html lang="ko">
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>물방울 게임: 스테이지 모험</title>
   <script src="https://cdntailwindcss.com"></script>
   <style>
       body {
           display: flex;
           justify-content: center;
           align-items: center;
           height: 100vh;
           margin: 0;
           background-color: #D1FAE5; /* 연한 민트색 배경 */
           font-family: 'Inter', sans-serif;
           overflow: hidden;
       }
       #game-container {
           position: relative;
           width: 800px; /* 가로 게임을 위해 너비 증가 */
           height: 450px; /* 높이 조절 */
           border: 3px solid #059669;
           border-radius: 1rem;
           box-shadow: 0 10px 25px rgba(0,0,0,0.2);
           overflow: hidden;
           background: linear-gradient(to bottom, #A7F3D0, #6EE7B7);
       }
       canvas {
           display: block;
       }
       .overlay {
           position: absolute;
           top: 0;
           left: 0;
           width: 100%;
           height: 100%;
           background-color: rgba(16, 185, 129, 0.7);
           display: flex;
           flex-direction: column;
           justify-content: center;
           align-items: center;
           text-align: center;
           color: white;
           pointer-events: all;
       }
       .overlay h1 { font-size: 3.5rem; font-weight: bold; text-shadow: 3px 3px 5px rgba(0,0,0,0.3); }
       .overlay h2 { font-size: 2rem; margin-top: 0.5rem; }
       .overlay p { font-size: 1.25rem; margin-top: 1rem; }
       .overlay button {
           margin-top: 1.5rem;
           padding: 0.8rem 2rem;
           font-size: 1.25rem;
           font-weight: bold;
           color: #059669;
           background-color: #FFFFFF;
           border: none;
           border-radius: 50px;
           cursor: pointer;
           transition: all 0.2s ease-in-out;
           box-shadow: 0 5px 10px rgba(0,0,0,0.2);
       }
       .overlay button:hover {
           transform: translateY(-3px);
           box-shadow: 0 8px 15px rgba(0,0,0,0.3);
       }
       #ui-container {
           position: absolute;
           top: 1rem;
           left: 1rem;
           font-size: 1.5rem;
           font-weight: bold;
           color: white;
           text-shadow: 2px 2px 4px rgba(0,0,0,0.6);
       }
       .dialogue-box {
           background-color: rgba(255, 255, 255, 0.95);
           color: #1F2937;
           padding: 1.5rem 2rem;
           border-radius: 1rem;
           width: 90%;
           max-width: 500px;
           box-shadow: 0 4px 10px rgba(0,0,0,0.2);
           margin-bottom: 1rem;
       }
       .dialogue-box p {
           font-size: 1.5rem;
           font-weight: bold;
           margin: 0;
       }
       #skills-wrapper {
           position: absolute;
           bottom: 1rem;
           left: 1rem;
           display: flex;
           gap: 1rem;
       }
       .skill-container {
           display: flex;
           flex-direction: column;
           align-items: center;
           color: white;
           text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
       }
       .skill-icon-wrapper {
           position: relative;
           width: 64px;
           height: 64px;
       }
       .skill-icon-canvas {
           border: 2px solid white;
           border-radius: 0.5rem;
           background-color: rgba(0,0,0,0.3);
       }
       .skill-cooldown-overlay {
           position: absolute;
           bottom: 0;
           left: 0;
           width: 100%;
           height: 0%; /* Initially 0, controlled by JS */
           background-color: rgba(26, 35, 53, 0.75);
           border-radius: 0.5rem;
           pointer-events: none;
       }
       .skill-name {
           font-size: 1rem;
           font-weight: bold;
           margin-top: 0.25rem;
       }
       .hidden { display: none; }
   </style>
</head>
<body>
   <div id="game-container">
       <canvas id="gameCanvas" width="800" height="450"></canvas>
       <div id="ui-container" class="hidden">
           <div id="stage-display">스테이지: 1</div>
       </div>
       <div id="skills-wrapper" class="hidden">
           <div id="skill-e-container" class="skill-container">
               <div class="skill-icon-wrapper">
                   <canvas id="skill-e-icon-canvas" class="skill-icon-canvas" width="60" height="60"></canvas>
                   <div id="skill-e-cooldown-overlay" class="skill-cooldown-overlay"></div>
               </div>
               <div class="skill-name">대쉬 (E)</div>
           </div>
           <div id="skill-q-container" class="skill-container">
               <div class="skill-icon-wrapper">
                   <canvas id="skill-q-icon-canvas" class="skill-icon-canvas" width="60" height="60"></canvas>
                   <div id="skill-q-cooldown-overlay" class="skill-cooldown-overlay"></div>
               </div>
               <div class="skill-name">슈퍼 점프 (Q)</div>
           </div>
           <div id="skill-passive-container" class="skill-container hidden">
               <div class="skill-icon-wrapper">
                   <canvas id="skill-passive-icon-canvas" class="skill-icon-canvas" width="60" height="60"></canvas>
                   <div id="skill-passive-cooldown-overlay" class="skill-cooldown-overlay"></div>
               </div>
               <div class="skill-name">죽은자의 소생 (P)</div>
           </div>
       </div>
       <div id="intro-screen" class="overlay">
           <div class="dialogue-box">
               <p>앗! 이런! 오봉저수지에 물이 없잖아!!</p>
           </div>
           <button id="next-button">다음</button>
       </div>
       <div id="start-screen" class="overlay hidden">
           <h1>물방울 게임</h1>
           <h2>스테이지 모험</h2>
           <button id="start-button">시작하기</button>
       </div>
       <div id="death-screen" class="overlay hidden">
           <div class="dialogue-box">
               <p>으악! 다시 처음부터...</p>
           </div>
           <button id="retry-button">다시 시작</button>
       </div>
        <div id="stage-clear-screen" class="overlay hidden">
           <h1>스테이지 클리어!</h1>
           <button id="next-stage-button">다음 스테이지</button>
       </div>
       <div id="stage2-intro-screen" class="overlay hidden">
           <div class="dialogue-box">
               <p>물을 가지고 와야해!!!</p>
           </div>
           <button id="continue-button-s2">계속하기</button>
       </div>
       <div id="stage3-intro-screen" class="overlay hidden">
           <div class="dialogue-box">
               <p>길이 너무 험난해... 할 수 있을까?</p>
           </div>
           <button id="continue-button-s3">계속하기</button>
       </div>
   </div>


   <script>
       const canvas = document.getElementById('gameCanvas');
       const ctx = canvas.getContext('2d');


       // UI Elements
       const uiContainer = document.getElementById('ui-container');
       const stageDisplay = document.getElementById('stage-display');
       const skillsWrapper = document.getElementById('skills-wrapper');
       const skillECooldownOverlay = document.getElementById('skill-e-cooldown-overlay');
       const skillEIconCanvas = document.getElementById('skill-e-icon-canvas');
       const skillEIconCtx = skillEIconCanvas.getContext('2d');
       const skillQCooldownOverlay = document.getElementById('skill-q-cooldown-overlay');
       const skillQIconCanvas = document.getElementById('skill-q-icon-canvas');
       const skillQIconCtx = skillQIconCanvas.getContext('2d');
       const skillPassiveContainer = document.getElementById('skill-passive-container');
       const skillPassiveCooldownOverlay = document.getElementById('skill-passive-cooldown-overlay');
       const skillPassiveIconCanvas = document.getElementById('skill-passive-icon-canvas');
       const skillPassiveIconCtx = skillPassiveIconCanvas.getContext('2d');


       const introScreen = document.getElementById('intro-screen');
       const startScreen = document.getElementById('start-screen');
       const deathScreen = document.getElementById('death-screen');
       const stageClearScreen = document.getElementById('stage-clear-screen');
       const stage2IntroScreen = document.getElementById('stage2-intro-screen');
       const stage3IntroScreen = document.getElementById('stage3-intro-screen');
       const nextButton = document.getElementById('next-button');
       const startButton = document.getElementById('start-button');
       const retryButton = document.getElementById('retry-button');
       const nextStageButton = document.getElementById('next-stage-button');
       const continueButtonS2 = document.getElementById('continue-button-s2');
       const continueButtonS3 = document.getElementById('continue-button-s3');


       // Game State
       let player, keys, gravity, camera, gameObjects;
       let worldWidth = 3000;
       let currentStage = 1;
       let gameState = 'intro'; // 'intro', 'menu', 'playing', 'dead', 'cleared'
       let deathCount = 0;


       // Skills State
       let eSkillReady = true, eSkillCooldown = 5000, eSkillCooldownTimer = 0;
       let isDashing = false, dashDuration = 200, dashTimer = 0, dashSpeed = 12;
       let qSkillReady = true, qSkillCooldown = 5000, qSkillCooldownTimer = 0;
       let resurrectionSkillUnlocked = false, resurrectionSkillReady = true;
       let resurrectionSkillCooldown = 10000, resurrectionSkillCooldownTimer = 0;


       // Game Constants
       const PLAYER_SPEED = 4, JUMP_FORCE = 11, SUPER_JUMP_FORCE = 18, GRAVITY = 0.5;
      
       function Player(x, y) {
           this.x = x; this.y = y; this.width = 30; this.height = 30;
           this.dx = 0; this.dy = 0; this.onGround = false; this.facingDirection = 1;
       }


       function init() {
           keys = { right: false, left: false }; camera = { x: 0 };
           loadStage(currentStage); gameState = 'playing';
       }
      
       function loadStage(stage) {
           stageDisplay.textContent = `스테이지: ${stage}`;
           player = new Player(100, canvas.height - 100);
           gameObjects = { platforms: [], movingPlatforms: [], obstacles: [], goal: null };
           generateLevel(stage);
           eSkillCooldownTimer = 0; eSkillReady = true; isDashing = false;
           qSkillCooldownTimer = 0; qSkillReady = true;
           // Don't reset resurrection cooldown on stage load, only on true death.
       }


       function generateLevel(stage) {
           const { platforms, movingPlatforms, obstacles } = gameObjects;
           worldWidth = 2000 + stage * 1000;
           platforms.push({ x: 0, y: canvas.height - 40, width: 300, height: 40 });
           let currentX = 300;
           while (currentX < worldWidth - 300) {
               const gap = 80 + Math.random() * 100;
               currentX += gap;
               const platformWidth = 100 + Math.random() * 150;
               const platformY = canvas.height - 40 - (Math.random() * 250 * (stage / (stage + 1)));
               const type = Math.random();
               if (type < 0.6) {
                    platforms.push({ x: currentX, y: platformY, width: platformWidth, height: 20 });
               } else if (type < 0.85) {
                   movingPlatforms.push({ x: currentX, y: platformY, width: 120, height: 20, start: currentX, end: currentX + 150 + Math.random() * 100, speed: 1 + Math.random() * (stage / 1.5), direction: 1 });
               } else {
                   platforms.push({ x: currentX, y: platformY, width: platformWidth, height: 20 });
                   if(Math.random() > 0.3) {
                      obstacles.push({ x: currentX + platformWidth / 2 - 10, y: platformY - 20, width: 20, height: 20 });
                   }
               }
               currentX += platformWidth;
           }
           gameObjects.goal = { x: worldWidth - 150, y: canvas.height - 140, width: 50, height: 100 };
       }


       function activateDash() {
           if (!eSkillReady) return;
           eSkillReady = false; isDashing = true; eSkillCooldownTimer = eSkillCooldown; dashTimer = dashDuration;
       }


       function activateSuperJump() {
           if (!qSkillReady) return;
           qSkillReady = false; qSkillCooldownTimer = qSkillCooldown; player.dy = -SUPER_JUMP_FORCE; player.onGround = false;
       }
      
       function handleResurrection() {
           resurrectionSkillReady = false;
           resurrectionSkillCooldownTimer = resurrectionSkillCooldown;
          
           let safePlatforms = [...gameObjects.platforms, ...gameObjects.movingPlatforms]
               .filter(p => p.x + p.width > camera.x && p.x < camera.x + canvas.width && p.y > player.y - 150);
          
           let respawnPlatform = null;
           if (safePlatforms.length > 0) {
                safePlatforms.sort((a, b) => Math.abs(a.x - player.x) - Math.abs(b.x - player.x));
                respawnPlatform = safePlatforms[0];
           } else {
               respawnPlatform = {x: player.x - 50, y: player.y + 50, width: 100}; // Failsafe
           }


           player.x = respawnPlatform.x + respawnPlatform.width / 2 - player.width / 2;
           player.y = respawnPlatform.y - player.height;
           player.dy = 0; player.dx = 0;
           isDashing = false;
       }
      
       function handlePlayerDeath() {
           deathCount++;
           if (deathCount >= 3 && !resurrectionSkillUnlocked) {
               resurrectionSkillUnlocked = true;
               skillPassiveContainer.classList.remove('hidden');
           }
           if (resurrectionSkillUnlocked && resurrectionSkillReady) {
               handleResurrection();
           } else {
               gameState = 'dead';
               deathScreen.classList.remove('hidden');
           }
       }


       // --- Event Listeners ---
       nextButton.addEventListener('click', () => { introScreen.classList.add('hidden'); startScreen.classList.remove('hidden'); gameState = 'menu'; });
       startButton.addEventListener('click', () => {
           startScreen.classList.add('hidden'); uiContainer.classList.remove('hidden'); skillsWrapper.classList.remove('hidden');
           currentStage = 1; deathCount = 0; resurrectionSkillUnlocked = false; skillPassiveContainer.classList.add('hidden');
           init();
       });
       retryButton.addEventListener('click', () => {
           deathScreen.classList.add('hidden'); currentStage = 1; // Go back to the very beginning
           // deathCount and skill unlock status are NOT reset, they persist.
           loadStage(currentStage); gameState = 'playing';
       });
       nextStageButton.addEventListener('click', () => {
           stageClearScreen.classList.add('hidden');
           if (currentStage + 1 === 2) { stage2IntroScreen.classList.remove('hidden'); gameState = 'cleared'; }
           else if (currentStage + 1 === 3) { stage3IntroScreen.classList.remove('hidden'); gameState = 'cleared'; }
           else { currentStage++; loadStage(currentStage); gameState = 'playing'; }
       });
       function continueToNextStage(introScreenElement) {
           introScreenElement.classList.add('hidden'); currentStage++; loadStage(currentStage); gameState = 'playing';
       }
       continueButtonS2.addEventListener('click', () => continueToNextStage(stage2IntroScreen));
       continueButtonS3.addEventListener('click', () => continueToNextStage(stage3IntroScreen));


       document.addEventListener('keydown', (e) => {
           if (e.key === 'ArrowRight' || e.key === 'd') keys.right = true;
           if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = true;
           if (gameState !== 'playing') return;
           if (e.key === 'e') activateDash();
           if (e.key === 'q') activateSuperJump();
       });
       document.addEventListener('keyup', (e) => {
           if (e.key === 'ArrowRight' || e.key === 'd') keys.right = false;
           if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = false;
       });


       // --- DRAW FUNCTIONS ---
       function drawIntro() { /* ... unchanged ... */ }
       function drawSkillIcons() {
           // E Skill (Dash)
           skillEIconCtx.clearRect(0, 0, 60, 60); skillEIconCtx.fillStyle = 'white';
           skillEIconCtx.beginPath(); skillEIconCtx.moveTo(15, 20); skillEIconCtx.lineTo(35, 20); skillEIconCtx.lineTo(35, 10);
           skillEIconCtx.lineTo(50, 30); skillEIconCtx.lineTo(35, 50); skillEIconCtx.lineTo(35, 40); skillEIconCtx.lineTo(15, 40);
           skillEIconCtx.closePath(); skillEIconCtx.fill();


           // Q Skill (Super Jump)
           skillQIconCtx.clearRect(0, 0, 60, 60); skillQIconCtx.fillStyle = 'white';
           skillQIconCtx.beginPath(); skillQIconCtx.moveTo(30, 10); skillQIconCtx.lineTo(45, 25); skillQIconCtx.lineTo(35, 25);
           skillQIconCtx.lineTo(35, 50); skillQIconCtx.lineTo(25, 50); skillQIconCtx.lineTo(25, 25); skillQIconCtx.lineTo(15, 25);
           skillQIconCtx.closePath(); skillQIconCtx.fill();
          
           // Passive Skill (Resurrection)
           skillPassiveIconCtx.clearRect(0, 0, 60, 60); skillPassiveIconCtx.fillStyle = 'white'; skillPassiveIconCtx.lineWidth = 5;
           skillPassiveIconCtx.strokeStyle = 'white';
           skillPassiveIconCtx.beginPath(); skillPassiveIconCtx.moveTo(30, 15); skillPassiveIconCtx.lineTo(30, 45);
           skillPassiveIconCtx.moveTo(15, 30); skillPassiveIconCtx.lineTo(45, 30);
           skillPassiveIconCtx.stroke();
       }
       function draw() { /* ... unchanged ... */ }
      
       // --- UPDATE FUNCTIONS ---
       function update() {
           const timeDelta = 16.67; // Approx ms per frame
          
           // Cooldowns
           if (eSkillCooldownTimer > 0) { eSkillCooldownTimer -= timeDelta; } else if (!eSkillReady) { eSkillReady = true; }
           if (qSkillCooldownTimer > 0) { qSkillCooldownTimer -= timeDelta; } else if (!qSkillReady) { qSkillReady = true; }
           if (resurrectionSkillCooldownTimer > 0) { resurrectionSkillCooldownTimer -= timeDelta; } else if (!resurrectionSkillReady) { resurrectionSkillReady = true; }
          
           skillECooldownOverlay.style.height = `${Math.max(0, eSkillCooldownTimer / eSkillCooldown) * 100}%`;
           skillQCooldownOverlay.style.height = `${Math.max(0, qSkillCooldownTimer / qSkillCooldown) * 100}%`;
           if(resurrectionSkillUnlocked) {
                skillPassiveCooldownOverlay.style.height = `${Math.max(0, resurrectionSkillCooldownTimer / resurrectionSkillCooldown) * 100}%`;
           }


           // Movement Logic
           if (isDashing) {
               dashTimer -= timeDelta; player.dx = dashSpeed * player.facingDirection; player.dy = 0;
               if (dashTimer <= 0) isDashing = false;
           } else {
               player.dx = 0;
               if (keys.left) { player.dx = -PLAYER_SPEED; player.facingDirection = -1; }
               if (keys.right) { player.dx = PLAYER_SPEED; player.facingDirection = 1; }
               player.dy += GRAVITY;
           }
           player.x += player.dx; player.y += player.dy; player.onGround = false;


           gameObjects.movingPlatforms.forEach(p => {
               p.x += p.speed * p.direction; if(p.x <= p.start || p.x + p.width >= p.end) p.direction *= -1;
           });


           // Collision detection
           [...gameObjects.platforms, ...gameObjects.movingPlatforms].forEach(p => {
               if (player.x < p.x + p.width && player.x + player.width > p.x && player.y < p.y + p.height && player.y + player.height > p.y) {
                   if (!isDashing && player.dy > 0 && (player.y + player.height - player.dy) <= p.y) {
                       player.y = p.y - player.height; player.dy = 0; player.onGround = true;
                       if (gameObjects.movingPlatforms.includes(p)) player.x += p.speed * p.direction;
                   } else if (!isDashing && player.dy < 0 && (player.y - player.dy) >= p.y + p.height) {
                        player.y = p.y + p.height; player.dy = 0;
                   } else if (player.dx > 0) player.x = p.x - player.width; else if (player.dx < 0) player.x = p.x + p.width;
               }
           });


           if (player.onGround && !isDashing) { player.dy = -JUMP_FORCE; }
          
           // Death, Goal, and Fall detection
           let playerIsDead = false;
           gameObjects.obstacles.forEach(o => {
                if (player.x < o.x + o.width && player.x + player.width > o.x && player.y < o.y + o.height && player.y + player.height > o.y) { playerIsDead = true; }
           });
           if (player.y > canvas.height) { playerIsDead = true; }
          
           if(playerIsDead) { handlePlayerDeath(); return; }


           const { goal } = gameObjects;
           if (goal && player.x < goal.x + goal.width && player.x + player.width > goal.x && player.y < goal.y + goal.height && player.y + player.height > goal.y) {
               stageClearScreen.classList.remove('hidden'); gameState = 'cleared';
           }


           // Camera follow
           camera.x = player.x - canvas.width / 3;
           if (camera.x < 0) camera.x = 0;
           if (camera.x > worldWidth - canvas.width) camera.x = worldWidth - canvas.width;
       }


       // --- GAME LOOP & INITIALIZATION ---
       function gameLoop() {
           if(gameState === 'playing') { update(); }
           draw(); requestAnimationFrame(gameLoop);
       }
       function drawIntro() {
            ctx.fillStyle = '#A16A4B'; ctx.fillRect(0, 0, canvas.width, canvas.height); ctx.strokeStyle = '#5F402D'; ctx.lineWidth = 2;
           for (let i = 0; i < 15; i++) {
               ctx.beginPath(); let x1 = Math.random() * canvas.width; let y1 = canvas.height * 0.7 + Math.random() * (canvas.height * 0.3);
               let x2 = x1 + (Math.random() - 0.5) * 150; let y2 = y1 + (Math.random() - 0.5) * 50;
               ctx.moveTo(x1, y1); ctx.lineTo(x2, y2); ctx.stroke();
           }
           const introPlayer = { x: canvas.width / 2 - 15, y: canvas.height / 2 + 50, width: 30, height: 30 };
           ctx.beginPath(); ctx.arc(introPlayer.x + introPlayer.width/2, introPlayer.y + introPlayer.height/2, introPlayer.width/2, 0, Math.PI * 2);
           const gradient = ctx.createRadialGradient(introPlayer.x, introPlayer.y, 2, introPlayer.x+15, introPlayer.y+15, 30);
           gradient.addColorStop(0, '#A5F3FC'); gradient.addColorStop(1, '#0EA5E9'); ctx.fillStyle = gradient; ctx.fill();
       }
       function draw() {
           if (gameState === 'intro' || gameState === 'menu') { drawIntro(); return; }
           ctx.clearRect(0, 0, canvas.width, canvas.height); ctx.save(); ctx.translate(-camera.x, 0);
           gameObjects.platforms.forEach(p => { ctx.fillStyle = '#065F46'; ctx.fillRect(p.x, p.y, p.width, p.height); });
           gameObjects.movingPlatforms.forEach(p => { ctx.fillStyle = '#D97706'; ctx.fillRect(p.x, p.y, p.width, p.height); });
           gameObjects.obstacles.forEach(o => {
                ctx.fillStyle = '#EF4444'; ctx.beginPath(); ctx.moveTo(o.x, o.y + o.height); ctx.lineTo(o.x + o.width / 2, o.y); ctx.lineTo(o.x + o.width, o.y + o.height);
                ctx.closePath(); ctx.fill();
           });
           const { goal } = gameObjects;
           if(goal) {
               ctx.fillStyle = "#1D4ED8"; ctx.fillRect(goal.x, goal.y, 10, goal.height); ctx.fillStyle = "#22C55E"; ctx.beginPath();
               ctx.moveTo(goal.x + 10, goal.y); ctx.lineTo(goal.x + goal.width, goal.y + goal.height/4); ctx.lineTo(goal.x + 10, goal.y + goal.height/2);
               ctx.closePath(); ctx.fill();
           }
           ctx.beginPath(); ctx.arc(player.x + player.width/2, player.y + player.height/2, player.width/2, 0, Math.PI * 2);
           const gradient = ctx.createRadialGradient(player.x, player.y, 2, player.x+15, player.y+15, 30);
           gradient.addColorStop(0, '#A5F3FC'); gradient.addColorStop(1, '#0EA5E9'); ctx.fillStyle = gradient; ctx.fill(); ctx.restore();
       }
      
       drawSkillIcons();
       gameLoop();
   </script>
</body>
</html>





