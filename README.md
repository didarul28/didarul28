![MD. DIDARUL ISLAM DHRUBO](https://res.cloudinary.com/dmjzfncfi/image/upload/v1796705021/zvyoej0ksrwmmk7dlzo0.png)
# MD. DIDARUL ISLAM DHRUBO 
## 💻 About Me: 
### - 🎓 Computer Science & Technology (CST) <br>- 🏫 Sherpur Polytechnic Institute <br> - 🌐 Web Developer <br> - 📱 Android App Developer
### - HTML, CSS & JavaScript<br>- Complete Android App Development<br>- E-commerce Website Development
## 🌐 Socials:
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/https://www.facebook.com/share/1DH6KD9SNy/) [![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](https://youtube.com/@https://youtube.com/@apps_create?si=8fxwPc-mzEOy5E6t) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:didarul.islam.78645@gmail.com) 
## 💻 Tech Stack:
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) 
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)

## 🌱 Always learning new technologies and building creative projects.
## 💡 Turning ideas into reality through code!

## 📊 GitHub Stats:

## My Project:

<!DOCTYPE html>
<html lang="bn"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<title>Carrom Game</title>
<style>
:root{color-scheme:dark;--bg:#08423f;--tx:#fff3e0;--ac:#ffb300}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none;-webkit-user-select:none}
html,body{height:100%;margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,"Noto Sans Bengali",sans-serif;overflow:hidden;overscroll-behavior:none}
@keyframes pulse{50%{transform:scale(1.04)}}
button{font:inherit;color:#2b1700;background:var(--ac);border:0;border-radius:12px;padding:12px 22px;font-weight:700;font-size:18px;margin:5px;cursor:pointer}
#wrap{position:relative;border-radius:34px;box-shadow:0 16px 34px #000a,0 0 0 1px #0004}
canvas{display:block;touch-action:none}
#toast{position:absolute;left:50%;top:44%;transform:translate(-50%,0);background:#000b;color:#fff;padding:10px 20px;border-radius:30px;font-weight:700;opacity:0;pointer-events:none;white-space:nowrap}
#toast.show{animation:tt 1.8s}
@keyframes tt{0%{opacity:0;transform:translate(-50%,20px)}15%,80%{opacity:1;transform:translate(-50%,0)}100%{opacity:0}}
.ov{position:fixed;inset:0;background:#00000091;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;z-index:9;padding:20px}
.ov h1{font-size:18px;margin:0 0 6px;color:#FFDCDF}
.ov p{max-width:340px;opacity:.9;font-size:14px;line-height:1.5}
.hide{display:none!important}

/* ---------- Game screen ---------- */
#game{position:fixed;inset:0;z-index:1;background:radial-gradient(ellipse 120% 55% at 78% 8%,#16c2a8 0%,rgba(16,170,150,0) 60%),linear-gradient(180deg,#0a9a88 0%,#0a6f69 42%,#08443f 100%)}
#gm{height:100%;max-width:480px;margin:0 auto;display:flex;flex-direction:column;position:relative;padding-top:env(safe-area-inset-top)}
#top{display:flex;justify-content:space-between;padding:10px 10px 0;flex:none;position:relative}
.pc{display:flex;flex-direction:column;align-items:center;gap:2px;color:#fff;font-weight:700;font-size:15px;text-shadow:0 1px 3px #000;width:108px;position:relative}
.tm{font-size:14px;font-weight:800;padding:1px 10px;border-radius:10px;background:#0006;opacity:.55;margin-top:2px}
.pc.on .tm{opacity:1;background:#17A0BD}
.pc.on .tm.low{background:#B41E1E;animation:pulse .5s infinite}
.pc.on .pa{box-shadow:0 0 0 3px #B8FFE8,0 0 16px #8EADC8}
.sr{display:flex;align-items:center;gap:7px;font-size:24px;line-height:28px}
.ci{width:26px;height:26px;border-radius:50%;border:1px solid #0006;display:inline-block}
.ci.k{background:radial-gradient(circle at 35% 35%,#888,#222 60%,#000)}
.ci.w{background:radial-gradient(circle at 35% 35%,#fff,#e8d6b4 70%,#b9a070)}
#mid{flex:1;min-height:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px}
#foot{height:78px;flex:none}
.sbar{position:relative;width:60%;height:34px;border-radius:17px;background:linear-gradient(#0d8c80,#0a665f);border:2px solid #0b4f4a;box-shadow:inset 0 3px 8px #0008,0 3px 8px #0006;touch-action:none;opacity:.6;transition:opacity .2s,box-shadow .2s}
.sbar.act{opacity:1;background:linear-gradient(#ffb04a,#f08a18);border-color:#c76a0a;box-shadow:inset 0 3px 8px #0005,0 0 16px #ffb30088}
.sbar:before{content:'';position:absolute;inset:5px 12px;border-radius:12px;background:#0000002e}
.knob{position:absolute;top:50%;width:38px;height:38px;margin-top:-19px;border-radius:50%;left:calc(50% - 19px);background:radial-gradient(circle,#e8641e 0 3px,transparent 4px),radial-gradient(circle at 35% 35%,#fffdf8,#efe0cc 70%,#cdb48c);border:2px solid #fff9;box-shadow:0 3px 6px #000a;pointer-events:none}
.sbar.act .knob{box-shadow:0 0 12px #ffb300,0 3px 6px #000a}
#pause{position:absolute;right:16px;bottom:calc(14px + env(safe-area-inset-bottom));width:58px;height:58px;border-radius:50%;background:radial-gradient(#37E5E3,#39CDA0);border:4px solid #8AFCFF;box-shadow:0 0 0 5px #0080C673,0 0 22px #3AA6A9;display:flex;align-items:center;justify-content:center;font-size:28px;color:#4a2400;cursor:pointer;z-index:3}
#pause:active{transform:scale(.92)}

/* ---------- Chess-style profile square / coin pool / quick chat ---------- */
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700&display=swap');
.pa{width:60px;height:60px;border-radius:8px;background-color:#0A7B7B;color:#E8F7F7;border:2px solid #83C6C6;display:flex;align-items:center;justify-content:center;font-size:20px;font-weight:700;font-family:'Cinzel',Georgia,serif;text-shadow:none;background-size:cover;background-position:center;background-repeat:no-repeat;box-shadow:0 3px 8px #379595;transition:all .2s}
.pa.has-photo{color:transparent}
.pc span{max-width:108px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.pool-badge{position:absolute;left:50%;top:14px;transform:translateX(-50%);display:flex;align-items:center;gap:8px;font-family:'Cinzel',Georgia,serif;font-weight:700;font-size:26px;color:#fff3e0;line-height:1;text-shadow:0 2px 6px #000a;pointer-events:none}
.pool-coin{font-size:28px;filter:drop-shadow(0 2px 3px rgba(0,0,0,.35))}
.chat-bubble{position:absolute;top:4px;z-index:30;max-width:150px;padding:7px 12px;border-radius:14px;background:#fff;color:#111;font-size:14px;font-weight:700;line-height:1.25;text-shadow:none;box-shadow:0 3px 10px rgba(0,0,0,.3);opacity:0;transform:scale(.7);pointer-events:none;transition:opacity .18s,transform .18s;white-space:normal;text-align:center}
.chat-bubble.left{left:88px}.chat-bubble.right{right:88px}
.chat-bubble.emoji{background:transparent;box-shadow:none;font-size:40px;padding:0}
.chat-bubble.show{opacity:1;transform:scale(1)}
.chat-fab{position:fixed;left:14px;bottom:18px;z-index:900;width:62px;height:62px;border-radius:50%;border:none;background:transparent;display:flex;align-items:center;justify-content:center;cursor:pointer;filter:drop-shadow(0 4px 8px rgba(0,0,0,.35));padding:0;margin:0}
.chat-fab:active{transform:scale(.94)}
.chat-panel{position:fixed;left:12px;bottom:90px;z-index:950;width:min(300px,calc(100vw - 24px));max-height:60vh;background:rgba(8,70,70,.95);border-radius:12px;padding:12px 12px 8px;display:none;flex-direction:column;box-shadow:0 8px 24px rgba(0,0,0,.4)}
.chat-panel.open{display:flex}
.chat-close{position:absolute;top:-12px;right:-10px;width:30px;height:30px;border-radius:50%;border:2px solid #fff;background:#D32F2F;color:#fff;font-size:14px;font-weight:700;cursor:pointer;display:flex;align-items:center;justify-content:center;padding:0;margin:0}
.chat-tabs{display:flex;gap:8px;margin-bottom:8px}
.chat-tab{flex:1;height:44px;border:none;border-radius:8px;background:rgba(255,255,255,.12);display:flex;align-items:center;justify-content:center;cursor:pointer;padding:0;margin:0}
.chat-tab.active{background:rgba(255,255,255,.28)}
.chat-list{overflow-y:auto;-webkit-overflow-scrolling:touch}
.chat-list.emoji{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;padding:4px 0 8px}
.chat-item{display:block;width:100%;text-align:left;background:transparent;border:none;border-bottom:1px solid rgba(255,255,255,.1);border-radius:0;color:#fff;font-size:18px;font-weight:500;padding:12px 8px;margin:0;cursor:pointer}
.chat-item:active{background:rgba(255,255,255,.18)}
.chat-emoji{background:rgba(255,255,255,.1);border:none;border-radius:10px;font-size:34px;line-height:1;padding:8px 0;margin:0;cursor:pointer}
.chat-emoji:active{background:rgba(255,255,255,.28)}

/* ---------- Online mode ---------- */
body.flip #mid{flex-direction:column-reverse}
body.flip canvas{transform:rotate(180deg)}
.ov.net{background:#08423fee;z-index:20}
.ov.net h1{font-size:20px;color:#fff3e0}
.spin{width:38px;height:38px;border-radius:50%;border:4px solid #ffffff33;border-top-color:#ffb300;animation:sp 1s linear infinite;margin-bottom:14px}
@keyframes sp{to{transform:rotate(360deg)}}
#cn{font-size:15px;font-weight:700;margin-top:10px;color:#ffd54f}
</style></head><body>

<div id="game"><div id="gm">
 <div id="top">
  <div class="pc" id="p0"><div class="pa" id="av0">P</div><span>Player 1</span><div class="sr"><b id="s0">0</b><i class="ci k"></i></div><div class="tm" id="t0">⏱ 20</div><div class="chat-bubble left" id="bub0"></div></div>
  <div class="pc" id="p1"><div class="pa" id="av1">P2</div><span>Player 2</span><div class="sr"><i class="ci w"></i><b id="s1">0</b></div><div class="tm" id="t1">⏱ 20</div><div class="chat-bubble right" id="bub1"></div></div>
  <div class="pool-badge hide" id="game-pool"><span class="pool-coin">🪙</span><span id="game-pool-val">0</span></div>
 </div>
 <div id="mid">
  <div class="sbar" id="sb0"><div class="knob" id="k0"></div></div>
  <div id="wrap"><canvas id="c" width="800" height="800"></canvas><div id="toast"></div></div>
  <div class="sbar" id="sb1"><div class="knob" id="k1"></div></div>
 </div>
 <div id="foot"></div>
 <div id="pause">☰</div>
</div>

<div class="ov hide" id="pm"><h1>What do you want to do?</h1>
<button style="background:#008000;color:#fff;" id="resume">Cancel</button>
<button style="background:#0F7BBF;color:#fff;" id="rs1">Reset</button>
<button style="background:#c62828;color:#fff;" id="rsg" class="hide">Resign</button>
<button style="background:#A51C6C;color:#fff;" id="ext" class="hide">Exit
</button>
</div>
<div class="ov hide" id="win"><h1 id="wt">player 1 wins this game!</h1><p id="wd"></p><p id="cn"></p><button id="rs2">Play Again</button></div>
<div class="ov net hide" id="net"><div class="spin"></div><h1 id="nt">Connecting…</h1><p id="nd"></p><button id="nb" class="hide" style="background:#c62828;color:#fff">Back</button></div>
<button class="chat-fab hide" id="chat-btn" aria-label="Message">
 <svg viewBox="0 0 64 60" width="46" height="44" xmlns="http://www.w3.org/2000/svg"><path d="M32 4C16 4 4 14 4 27c0 7 3.5 13 9 17-.5 5-2.5 9-6 12 7 0 13-3 17-6 2.8.7 5.8 1 9 1 16 0 28-10 28-24S48 4 32 4z" fill="#fff" stroke="#111" stroke-width="3.5" stroke-linejoin="round"/><circle cx="20" cy="27" r="3.6" fill="#5b6770"/><circle cx="32" cy="27" r="3.6" fill="#5b6770"/><circle cx="44" cy="27" r="3.6" fill="#5b6770"/></svg>
</button>
<div class="chat-panel" id="chat-panel">
 <button class="chat-close" id="chat-x" aria-label="Close">✕</button>
 <div class="chat-tabs">
  <button class="chat-tab active" id="ctab-text"><svg viewBox="0 0 64 60" width="30" height="28"><path d="M32 4C16 4 4 14 4 27c0 7 3.5 13 9 17-.5 5-2.5 9-6 12 7 0 13-3 17-6 2.8.7 5.8 1 9 1 16 0 28-10 28-24S48 4 32 4z" fill="#fff"/><circle cx="20" cy="27" r="3.6" fill="#333"/><circle cx="32" cy="27" r="3.6" fill="#333"/><circle cx="44" cy="27" r="3.6" fill="#333"/></svg></button>
  <button class="chat-tab" id="ctab-emoji"><span style="font-size:26px;line-height:1">🙂</span></button>
 </div>
 <div class="chat-list" id="chat-list"></div>
</div>
</div>

<script>
'use strict';
/* =====================================================================
   Carrom (offline, single HTML file)
   - Board / coins drawn like the reference video (Carrom Pool style)
   - Fixed-timestep physics (240 Hz) -> same speed on 60/90/120 Hz screens,
     rendered with interpolation so every coin glides smoothly
   - Strike: sling-shot drag, power -> launch speed, smooth exp+constant drag
   ===================================================================== */
let gm='disc';                       // 'disc' = 9 black + 9 white, no queen (as in the video)
const $=id=>document.getElementById(id),C=$('c'),g=C.getContext('2d');

/* ---------- constants (logical board = 800 x 800) ---------- */
const LO=14,HI=786;                  // playing surface edges
const CR=21,SR=29;                   // coin / striker radius
const PK=[[50,50],[750,50],[50,750],[750,750]],PR_DRAW=35,PR_CATCH=33;
const BASE=[136,664];                // base-line y for player 0 (top) / 1 (bottom)
const XMIN=188,XMAX=612;             // striker slide range
const STEP=1/240;                    // physics step (s)
const DRAG_A=1.0,DRAG_B=130;         // v' = -A*v - B   (units/s) -> fast glide, then soft stop
const DK=Math.exp(-DRAG_A*STEP),DB=DRAG_B*STEP,STOPV=9;
const E_COIN=.93,E_WALL=.80,VMAX=2900;
const V_MIN=250,V_MAX=2050,PULL_MAX=185;   // strike: min/max launch speed, max pull distance
const TL=20000;

/* ---------- ONLINE (Firebase) ---------- */
const Q=new URLSearchParams(typeof window.__CP==='string'?window.__CP:location.search);
const EMB=(()=>{try{return window.parent!==window}catch(e){return false}})();
const ON=!!Q.get('gid'),GID=Q.get('gid')||'',SEAT=+(Q.get('seat')||0),ME=Q.get('me')||'You',OPP=Q.get('opp')||'Opponent';
const FEE=+(Q.get('fee')||0),FRIEND=Q.get('friend')==='1',FLIP=ON&&SEAT===0;
const FB_CFG={apiKey:"AIzaSyAC3byFJq489DQoxrTuzLetS0vmS6KCa6c",authDomain:"chess-game-67868.firebaseapp.com",
 databaseURL:"https://chess-game-67868-default-rtdb.asia-southeast1.firebasedatabase.app",projectId:"chess-game-67868",
 storageBucket:"chess-game-67868.firebasestorage.app",messagingSenderId:"704400774664",appId:"1:704400774664:web:aaa7d4ed1d8eae77b323bd"};
let NET=null,GREF=null,lastShotN=0,lastStateSeq=0,finished=false,lastToast='',srvOff=0,gStart=0,oppSeenAt=0,netStarted=false;
if(FLIP)document.body.classList.add('flip');

let tl=TL,tcache=['',''];
let coins=[],st,score,out,cur,qp,mode='aim',paused=false,shotP=[],foul=false,drag=null,power=0,fx=[];
let acc=0,lastNow=performance.now(),settleT=0,S=1;


/* ---------- seeded random (stable wood grain) ---------- */
function rng(seed){return()=>{seed|=0;seed=seed+0x6D2B79F5|0;let t=Math.imul(seed^seed>>>15,1|seed);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}

/* ---------- BOARD (pre-rendered at device resolution) ---------- */
let B=null;
function buildBoard(){
 const cv=document.createElement('canvas');cv.width=cv.height=C.width;
 const b=cv.getContext('2d');b.scale(S,S);const R=rng(7);
 const rr=(x,y,w,h,r)=>{b.beginPath();b.moveTo(x+r,y);b.arcTo(x+w,y,x+w,y+h,r);b.arcTo(x+w,y+h,x,y+h,r);b.arcTo(x,y+h,x,y,r);b.arcTo(x,y,x+w,y,r);b.closePath()};
 const TEAL='#8cc6b2';

 /* outer rim (teal) */
 let gr=b.createLinearGradient(0,0,0,800);gr.addColorStop(0,'#4f9993');gr.addColorStop(1,'#3d837c');
 b.fillStyle=gr;rr(0,0,800,800,36);b.fill();
 b.lineWidth=3;b.strokeStyle='#1d4b46';rr(1.5,1.5,797,797,35);b.stroke();
 /* yellow corner brackets + side strips */
 const yel=(pts,w)=>{
   b.lineCap='butt';b.lineJoin='round';
   b.strokeStyle='#b88a0c';b.lineWidth=w+3;pts();b.stroke();
   b.strokeStyle='#f7d22e';b.lineWidth=w;pts();b.stroke();
   b.strokeStyle='#fff27a';b.lineWidth=w*.28;b.save();b.translate(0,0);pts(true);b.stroke();b.restore()};
 for(const [sx,sy,tx,ty] of [[1,1,0,0],[-1,1,800,0],[1,-1,0,800],[-1,-1,800,800]]){
   b.save();b.translate(tx,ty);b.scale(sx,sy);
   yel((hl)=>{const o=hl?3.2:7;b.beginPath();b.moveTo(o,104);b.lineTo(o,46);b.arcTo(o,o,46,o,38);b.lineTo(104,o)},14);
   b.restore()}
 for(const x of [7,793]){b.lineCap='butt';b.strokeStyle='#b88a0c';b.lineWidth=17;b.beginPath();b.moveTo(x,298);b.lineTo(x,502);b.stroke();
   b.strokeStyle='#f7e035';b.lineWidth=14;b.stroke();b.strokeStyle='#fff7a0';b.lineWidth=4;b.beginPath();b.moveTo(x<400?3.5:796.5,298);b.lineTo(x<400?3.5:796.5,502);b.stroke()}

 /* wood surface */
 b.save();rr(LO,LO,HI-LO,HI-LO,7);b.clip();
 gr=b.createRadialGradient(400,400,40,400,400,600);gr.addColorStop(0,'#f6dbae');gr.addColorStop(.55,'#f0c994');gr.addColorStop(1,'#e8b97c');
 b.fillStyle=gr;b.fillRect(0,0,800,800);
 for(let i=0;i<520;i++){const y=R()*800,a=.012+R()*.04,dark=R()<.55;
   b.strokeStyle=dark?`rgba(150,92,38,${a})`:`rgba(255,244,220,${a*1.4})`;b.lineWidth=.5+R()*1.3;
   b.beginPath();b.moveTo(0,y);b.bezierCurveTo(230,y+R()*8-4,560,y+R()*8-4,800,y+R()*6-3);b.stroke()}
 for(let i=0;i<7;i++){const y=R()*800,h=40+R()*80;const lg=b.createLinearGradient(0,y,0,y+h);lg.addColorStop(0,'rgba(255,240,205,0)');lg.addColorStop(.5,`rgba(255,240,205,${.05+R()*.05})`);lg.addColorStop(1,'rgba(255,240,205,0)');b.fillStyle=lg;b.fillRect(0,y,800,h)}
 /* soft inner shadow under the rim */
 const sh=(x0,y0,x1,y1,rx,ry,rw,rh)=>{const l=b.createLinearGradient(x0,y0,x1,y1);l.addColorStop(0,'rgba(95,55,22,.5)');l.addColorStop(1,'rgba(95,55,22,0)');b.fillStyle=l;b.fillRect(rx,ry,rw,rh)};
 sh(0,LO,0,LO+12,LO,LO,772,12);sh(LO,0,LO+12,0,LO,LO,12,772);sh(0,HI,0,HI-9,LO,HI-9,772,9);sh(HI,0,HI-9,0,HI-9,LO,9,772);
 b.restore();
 b.lineWidth=2.5;b.strokeStyle='#2a5f5a';rr(LO-1,LO-1,HI-LO+2,HI-LO+2,8);b.stroke();

 /* diagonals (corner -> inner dot) */
 for(const [sx,sy,tx,ty] of [[1,1,0,0],[-1,1,800,0],[1,-1,0,800],[-1,-1,800,800]]){
   b.save();b.translate(tx,ty);b.scale(sx,sy);
   b.strokeStyle='#b5dca4';b.lineWidth=2;b.beginPath();b.moveTo(104,104);b.lineTo(251,251);b.stroke();
   for(const p of [104,251]){b.fillStyle='#7cc8b0';b.beginPath();b.arc(p,p,6,0,7);b.fill()}
   b.restore()}

 /* base-line lanes: capsule + green end circles + centre line */
 const lane=(x1,y1,x2,y2)=>{
   b.lineCap='round';
   b.strokeStyle='rgba(60,60,40,.12)';b.lineWidth=60;b.beginPath();b.moveTo(x1,y1+2);b.lineTo(x2,y2+2);b.stroke();
   b.strokeStyle='#92c3b4';b.lineWidth=58;b.beginPath();b.moveTo(x1,y1);b.lineTo(x2,y2);b.stroke();
   b.strokeStyle='#f6dfb6';b.lineWidth=48;b.beginPath();b.moveTo(x1,y1);b.lineTo(x2,y2);b.stroke();
   for(const [x,y] of [[x1,y1],[x2,y2]]){
     b.strokeStyle='#fbf0d6';b.lineWidth=5;b.beginPath();b.arc(x,y,22,0,7);b.stroke();
     const r=b.createRadialGradient(x-5,y-6,2,x,y,19);r.addColorStop(0,'#63c58b');r.addColorStop(1,'#43a46c');
     b.fillStyle=r;b.beginPath();b.arc(x,y,19,0,7);b.fill()}
   const dx=x2-x1,dy=y2-y1,L=Math.hypot(dx,dy),ux=dx/L,uy=dy/L;
   const ax=x1+ux*63,ay=y1+uy*63,bx=x2-ux*63,by=y2-uy*63;
   b.lineCap='butt';b.strokeStyle='#d4b88d';b.lineWidth=2;b.beginPath();b.moveTo(ax,ay);b.lineTo(bx,by);b.stroke();
   for(const [x,y] of [[ax,ay],[bx,by]]){b.fillStyle='#caa874';b.beginPath();b.arc(x,y,5,0,7);b.fill()}};
 lane(188,136,612,136);lane(188,664,612,664);lane(136,188,136,612);lane(664,188,664,612);

 /* centre circle + 8-petal flower */
 b.strokeStyle=TEAL;b.lineWidth=3;b.beginPath();b.arc(400,400,135,0,7);b.stroke();
 b.save();b.translate(400,400);b.lineJoin='round';
 const leaf=(len,w,r0)=>{b.beginPath();b.moveTo(0,-len);b.quadraticCurveTo(-w,-(len+r0)/2,0,-r0);b.quadraticCurveTo(w,-(len+r0)/2,0,-len)};
 for(let i=0;i<8;i++){b.save();b.rotate(i*Math.PI/4);
   b.strokeStyle=TEAL;b.lineWidth=3;leaf(112,40,36);b.stroke();
   b.lineWidth=2;leaf(98,24,48);b.stroke();
   b.beginPath();b.ellipse(0,-72,5,10,0,0,7);b.stroke();
   b.restore()}
 for(let i=0;i<8;i++){b.save();b.rotate(i*Math.PI/4+Math.PI/8);b.strokeStyle='#a6d3c1';b.lineWidth=2;leaf(72,15,38);b.stroke();b.restore()}
 b.strokeStyle=TEAL;b.lineWidth=3;b.beginPath();b.arc(0,0,33,0,7);b.stroke();
 b.lineWidth=2;b.beginPath();b.arc(0,0,24,0,7);b.stroke();
 b.restore();

 /* pockets */
 for(const [x,y] of PK){
   let r=b.createRadialGradient(x-6,y-8,3,x,y,PR_DRAW);r.addColorStop(0,'#2e2e2e');r.addColorStop(.7,'#101010');r.addColorStop(1,'#050505');
   b.fillStyle=r;b.beginPath();b.arc(x,y,PR_DRAW,0,7);b.fill();
   b.strokeStyle='rgba(0,0,0,.35)';b.lineWidth=2;b.stroke()}
 return cv}

/* ---------- COIN SPRITES ---------- */
const SPR={};
function mkSprite(type,r){
 const pad=4,Dl=2*r+2*pad,D=Math.ceil(Dl*S);const cv=document.createElement('canvas');cv.width=cv.height=D;
 const c=cv.getContext('2d');c.translate(D/2,D/2);c.scale(D/Dl,D/Dl);
 const circ=(rad)=>{c.beginPath();c.arc(0,0,rad,0,7)};
 let gr;
 if(type==='b'){
   gr=c.createRadialGradient(-r*.3,-r*.35,1,0,0,r);gr.addColorStop(0,'#6e6e6e');gr.addColorStop(.5,'#2d2d2d');gr.addColorStop(1,'#0b0b0b');
   c.fillStyle=gr;circ(r);c.fill();c.lineWidth=1.5;c.strokeStyle='#5c5c5c';c.stroke();
   c.lineWidth=1.8;c.strokeStyle='rgba(255,255,255,.16)';circ(r*.72);c.stroke();
   c.lineWidth=1.2;c.strokeStyle='rgba(0,0,0,.65)';circ(r*.64);c.stroke();
   gr=c.createRadialGradient(-r*.2,-r*.25,1,0,0,r*.6);gr.addColorStop(0,'rgba(255,255,255,.14)');gr.addColorStop(1,'rgba(255,255,255,0)');c.fillStyle=gr;circ(r*.62);c.fill();
 }else if(type==='w'){
   gr=c.createRadialGradient(-r*.3,-r*.35,1,0,0,r);gr.addColorStop(0,'#f8eee7');gr.addColorStop(.7,'#e8d8cd');gr.addColorStop(1,'#c7b2a4');
   c.fillStyle=gr;circ(r);c.fill();c.lineWidth=1.5;c.strokeStyle='rgba(110,85,70,.55)';c.stroke();
   c.lineWidth=1.8;c.strokeStyle='rgba(120,95,80,.5)';circ(r*.74);c.stroke();
   c.lineWidth=1.2;c.strokeStyle='rgba(255,255,255,.6)';circ(r*.68);c.stroke();
   c.lineWidth=1;c.strokeStyle='rgba(120,95,80,.28)';circ(r*.42);c.stroke();
 }else if(type==='q'){
   gr=c.createRadialGradient(-r*.3,-r*.35,1,0,0,r);gr.addColorStop(0,'#ff9a9a');gr.addColorStop(.65,'#d32f2f');gr.addColorStop(1,'#7a0000');
   c.fillStyle=gr;circ(r);c.fill();c.lineWidth=1.5;c.strokeStyle='#5a0000';c.stroke();
   c.lineWidth=1.4;c.strokeStyle='rgba(255,210,210,.7)';circ(r*.72);c.stroke();
   for(let i=0;i<8;i++){c.save();c.rotate(i*Math.PI/4);c.beginPath();c.ellipse(0,-r*.36,r*.1,r*.2,0,0,7);c.stroke();c.restore()}
 }else{ /* striker */
   gr=c.createRadialGradient(-r*.3,-r*.35,1,0,0,r);gr.addColorStop(0,'#fffefa');gr.addColorStop(.7,'#f3e6d2');gr.addColorStop(1,'#d3bb98');
   c.fillStyle=gr;circ(r);c.fill();c.lineWidth=1.6;c.strokeStyle='#b39a72';c.stroke();
   c.lineWidth=1.4;c.strokeStyle='#e2cfb2';circ(r*.82);c.stroke();
   c.strokeStyle='#e8672a';c.lineWidth=1.7;
   for(let i=0;i<8;i++){c.save();c.rotate(i*Math.PI/4);c.beginPath();c.ellipse(0,-r*.36,r*.12,r*.24,0,0,7);c.stroke();c.restore()}
   c.lineWidth=1.5;circ(r*.13);c.stroke();c.strokeStyle='#eea06c';c.lineWidth=1.2;circ(r*.6);c.stroke();
 }
 return{cv,D:Dl}}
function buildAssets(){B=buildBoard();SPR.b=mkSprite('b',CR);SPR.w=mkSprite('w',CR);SPR.q=mkSprite('q',CR);SPR.s=mkSprite('s',SR)}

/* ---------- setup ---------- */
function mk(x,y,t,r){return{x,y,px:x,py:y,vx:0,vy:0,r:r||CR,m:t=='s'?2.4:1,t,out:false,s:1,rot:Math.random()*6.28}}
function place(b,x,y){b.x=b.px=x;b.y=b.py=y;b.vx=b.vy=0}
function newGame(){coins=[];if(gm!='disc')coins.push(mk(400,400,'q'));
 for(let i=0;i<6;i++){const a=i*Math.PI/3;coins.push(mk(400+Math.cos(a)*(2*CR+1),400+Math.sin(a)*(2*CR+1),i%2?'w':'b'))}
 for(let i=0;i<12;i++){const a=i*Math.PI/6,d=i%2?2*Math.sqrt(3)*CR+2:4*CR+2;coins.push(mk(400+Math.cos(a)*d,400+Math.sin(a)*d,i%2?'b':'w'))}
 score=[0,0];out={w:0,b:0};cur=ON?0:1;qp=null;fx=[];paused=false;acc=0;settleT=0;
 st=mk(400,BASE[cur],'s',SR);setTurn(false);mode='aim';ui()}
function setTurn(sw){if(sw)cur=1-cur;place(st,400,BASE[cur]);st.out=false;st.s=1;mode='aim';power=0;drag=null;tl=TL;settleT=0;ui()}
function ui(){$('s0').textContent=score[0];$('s1').textContent=score[1];$('p0').classList.toggle('on',cur==0);$('p1').classList.toggle('on',cur==1);$('sb0').classList.toggle('act',cur==0&&mode!='over');$('sb1').classList.toggle('act',cur==1&&mode!='over');knobs()}
function toast(t){lastToast=t;const e=$('toast');e.textContent=t;e.classList.remove('show');void e.offsetWidth;e.classList.add('show')}
function freeSpot(r){for(let k=0;k<60;k++){const a=k*2.4,d=k*3.2,x=400+Math.cos(a)*d,y=400+Math.sin(a)*d;
 if(![...coins,st].some(c=>!c.out&&Math.hypot(c.x-x,c.y-y)<c.r+r+1))return[x,y]}return[400,400]}
function putBack(type){const c=coins.find(c=>c.t==type&&c.out);if(!c)return false;const[p,q]=freeSpot(CR);place(c,p,q);c.out=false;c.pk=null;c.s=0;c.grow=true;if(type!='q')out[type]--;return true}

/* ---------- input ---------- */
function pos(e){const r=C.getBoundingClientRect();let x=(e.clientX-r.left)*800/r.width,y=(e.clientY-r.top)*800/r.height;if(FLIP){x=800-x;y=800-y}return[x,y]}
C.addEventListener('pointerdown',e=>{if(mode!='aim'||paused||(ON&&cur!==SEAT))return;C.setPointerCapture(e.pointerId);drag={a:pos(e),b:pos(e)}});
C.addEventListener('pointermove',e=>{if(!drag)return;drag.b=pos(e);const d=Math.hypot(drag.a[0]-drag.b[0],drag.a[1]-drag.b[1]);power=Math.min(d/PULL_MAX,1)});
C.addEventListener('pointercancel',()=>{drag=null;power=0});
C.addEventListener('pointerup',()=>{if(!drag)return;const dx=drag.a[0]-drag.b[0],dy=drag.a[1]-drag.b[1],d=Math.hypot(dx,dy);drag=null;
 if(d<12){power=0;return}
 const p=Math.min(d/PULL_MAX,1),sp=V_MIN+(V_MAX-V_MIN)*Math.pow(p,1.1);   // launch speed (units/s)
 st.vx=dx/d*sp;st.vy=dy/d*sp;shotP=[];foul=false;mode='move';acc=0;settleT=0;power=0;ui();if(ON)pushShot()});
function knobs(){for(let i=0;i<2;i++){let f=(cur==i&&st)?(st.x-XMIN)/(XMAX-XMIN):.5;if(FLIP)f=1-f;$('k'+i).style.left='calc((100% - 38px)*'+f+')'}}
[0,1].forEach(i=>{const bar=$('sb'+i);let d=0;const mv=e=>{if(mode!='aim'||paused||cur!=i||(ON&&cur!==SEAT))return;const r=bar.getBoundingClientRect();let f=Math.max(0,Math.min(1,(e.clientX-r.left-19)/(r.width-38)));if(FLIP)f=1-f;st.x=st.px=XMIN+f*(XMAX-XMIN);knobs()};
bar.addEventListener('pointerdown',e=>{bar.setPointerCapture(e.pointerId);d=1;mv(e)});bar.addEventListener('pointermove',e=>{if(d)mv(e)});bar.addEventListener('pointerup',()=>d=0);bar.addEventListener('pointercancel',()=>d=0)});

/* ---------- physics (fixed step) ---------- */
function bodies(){return[...coins.filter(c=>!c.out),...(st.out?[]:[st])]}
function col(a,b){const dx=b.x-a.x,dy=b.y-a.y,m=a.r+b.r;if(dx>m||dx<-m||dy>m||dy<-m)return;const d2=dx*dx+dy*dy;if(d2>=m*m||d2===0)return;
 const d=Math.sqrt(d2),nx=dx/d,ny=dy/d,ov=m-d,tm=a.m+b.m;
 a.x-=nx*ov*b.m/tm;a.y-=ny*ov*b.m/tm;b.x+=nx*ov*a.m/tm;b.y+=ny*ov*a.m/tm;
 const rv=(b.vx-a.vx)*nx+(b.vy-a.vy)*ny;if(rv>=0)return;
 const j=-(1+E_COIN)*rv/(1/a.m+1/b.m);
 a.vx-=j*nx/a.m;a.vy-=j*ny/a.m;b.vx+=j*nx/b.m;b.vy+=j*ny/b.m;
 if(-rv>60){
  if(-rv>500)for(let i=0;i<3;i++)fx.push({x:(a.x+b.x)/2,y:(a.y+b.y)/2,vx:(Math.random()*4-2)*60,vy:(Math.random()*4-2)*60,l:.2,L:.2,c:'255,255,255'})}}
function pocketed(b,p){b.out=true;b.pk=p;b.vx=b.vy=0;
 for(let i=0;i<10;i++)fx.push({x:p[0],y:p[1],vx:(Math.random()*6-3)*60,vy:(Math.random()*6-3)*60,l:.42,L:.42,c:'255,213,79'});
 if(b===st){foul=true;return}
 shotP.push(b.t);if(gm=='free'){if(b.t!='q')out[b.t]++;score[cur]+=b.t=='q'?3:1;ui();return}if(b.t=='w'||b.t=='b'){out[b.t]++;const own=cur==0?'b':'w';score[b.t==own?cur:1-cur]++;ui()}}
function step(){
 const bs=bodies();
 for(const b of bs){b.px=b.x;b.py=b.y}
 for(const b of bs){if(b.out)continue;
  const sp=Math.hypot(b.vx,b.vy);
  if(sp>0){
   b.x+=b.vx*STEP;b.y+=b.vy*STEP;b.rot+=sp*STEP/b.r*.55;
   let ns=sp*DK-DB;if(ns<STOPV)ns=0;if(ns>VMAX)ns=VMAX;const k=ns/sp;b.vx*=k;b.vy*=k}
  let inP=false;for(const p of PK)if(Math.hypot(b.x-p[0],b.y-p[1])<PR_CATCH){pocketed(b,p);inP=true;break}
  if(inP)continue;
  if(b.x<LO+b.r){b.x=LO+b.r;if(b.vx<0){b.vx=-b.vx*E_WALL}}
  else if(b.x>HI-b.r){b.x=HI-b.r;if(b.vx>0){b.vx=-b.vx*E_WALL}}
  if(b.y<LO+b.r){b.y=LO+b.r;if(b.vy<0){b.vy=-b.vy*E_WALL}}
  else if(b.y>HI-b.r){b.y=HI-b.r;if(b.vy>0){b.vy=-b.vy*E_WALL}}}
 for(let it=0;it<2;it++)for(let i=0;i<bs.length;i++){const a=bs[i];if(a.out)continue;for(let j=i+1;j<bs.length;j++){const c=bs[j];if(!c.out)col(a,c)}}
 for(const b of bs)if(!b.out&&(b.vx||b.vy))return true;
 return false}

/* ---------- rules ---------- */
function resolve(){lastToast='';resolveCore();if(ON)pushState()}
function resolveCore(){if(gm=='free'){if(foul){score[cur]=Math.max(0,score[cur]-1);toast('⚠️ Foul! -1')}ui();if(coins.every(c=>c.out)){end();return}setTurn(foul||!shotP.length);return}const own=cur==0?'b':'w',op=cur==0?'w':'b';
 const o=shotP.filter(t=>t==own).length,p=shotP.filter(t=>t==op).length,q=shotP.includes('q');let keep=false,msg='';
 if(foul){const r=out[own]>0&&putBack(own);if(r)score[cur]--;if(qp!==null){putBack('q');qp=null}msg='⚠️ Foul! Potting a striker is foul.'+(r?' (1 piece return)':'')}
 else{
  if(q){if(o>0){score[cur]+=3;qp=null;keep=true;msg='👑 Queen Caver! +3'}else{qp=cur;keep=true;msg='👑 Pot one more puck to cover the red.'}}
  else if(qp===cur){if(o>0){score[cur]+=3;qp=null;keep=true;msg='👑 Queen Caver+3'}else{putBack('q');qp=null;msg='Cover Flop! The Queen’s Return'}}
  else if(o>0){keep=true;msg=' Great, play Again!'}
  if(p>0&&o>0){keep=true;msg='Play again'}
  else if(p>0){keep=false;if(qp===cur){putBack('q');qp=null}msg='Opponent’s piece, turn over!'}
 }
 ui();
 if(out.w>=9||out.b>=9){end();return}
 if(msg)toast(msg);setTurn(!keep);if(!keep&&!msg)toast('Turn: player '+(cur+1))}
function end(){if(ON){mode='over';ui();setResult(score[0]==score[1]?-1:(score[0]>score[1]?0:1),'score');return}
 mode='over';const a=score[0],b=score[1];$('wt').textContent=a==b?'Draw! 🤝':'Player  '+(a>b?1:2)+' wins this game!';
 $('wd').textContent=`Score: ${a} - ${b}`;$('win').classList.remove('hide');ui()}

/* ---------- aim prediction (first contact) ---------- */
function predict(ux,uy){
 let t=1e9,hitC=null;
 if(ux>0)t=Math.min(t,(HI-SR-st.x)/ux);else if(ux<0)t=Math.min(t,(LO+SR-st.x)/ux);
 if(uy>0)t=Math.min(t,(HI-SR-st.y)/uy);else if(uy<0)t=Math.min(t,(LO+SR-st.y)/uy);
 for(const c of coins){if(c.out)continue;const fx_=c.x-st.x,fy_=c.y-st.y,pr=fx_*ux+fy_*uy;if(pr<=0)continue;
  const d2=fx_*fx_+fy_*fy_-pr*pr,m=SR+c.r;if(d2>=m*m)continue;const tt=pr-Math.sqrt(m*m-d2);if(tt>0&&tt<t){t=tt;hitC=c}}
 return{t:Math.max(t,0),c:hitC}}

/* ---------- draw ---------- */
function drawBody(b,al){if(b.s<=0)return;
 const x=b.px+(b.x-b.px)*al,y=b.py+(b.y-b.py)*al,s=b.s,r=b.r;
 g.save();g.globalAlpha=Math.min(1,s*1.6);
 g.fillStyle='rgba(0,0,0,.28)';g.beginPath();g.ellipse(x+2*s,y+4*s,r*s,r*s*.96,0,0,7);g.fill();
 const sp=SPR[b.t];g.translate(x,y);g.scale(s,s);g.rotate(b.rot);g.drawImage(sp.cv,-sp.D/2,-sp.D/2,sp.D,sp.D);
 g.restore()}
function updT(){for(let i=0;i<2;i++){const a=cur==i&&mode=='aim',t=a?'⏱ '+Math.ceil(tl/1000):'⏱ 20',e=$('t'+i);if(tcache[i]!==t){tcache[i]=t;e.textContent=t}e.classList.toggle('low',a&&tl<=5000)}}
function timeUp(){drag=null;power=0;if(qp===cur){putBack('q');qp=null}setTurn(true);toast('⏱ Time over! player '+(cur+1)+' Turn');if(ON)pushState()}

function drawAim(now){
 /* glow ring around the striker */
 g.save();g.beginPath();g.arc(st.x,st.y,SR+6+Math.sin(now/220)*1.6,0,7);g.strokeStyle='rgba(255,170,30,.95)';g.lineWidth=5;g.shadowColor='#ffb300';g.shadowBlur=14;g.stroke();g.restore();
 if(!drag)return;
 const dx=drag.a[0]-drag.b[0],dy=drag.a[1]-drag.b[1],d=Math.hypot(dx,dy);if(d<4)return;
 const ux=dx/d,uy=dy/d,p=power;
 /* translucent pull circle */
 g.save();g.beginPath();g.arc(st.x,st.y,PULL_MAX,0,7);g.fillStyle='rgba(60,50,40,.13)';g.fill();
 g.setLineDash([2,6]);g.lineWidth=2;g.strokeStyle='rgba(40,30,20,.55)';g.stroke();g.restore();
 /* pull-back dotted trail */
 g.save();const n=7,dm=Math.min(d,PULL_MAX);
 for(let i=1;i<=n;i++){const k=i/n,rd=2+k*2.8;g.fillStyle=`rgba(70,60,55,${.35+.5*k})`;g.beginPath();g.arc(st.x-ux*dm*k,st.y-uy*dm*k,rd,0,7);g.fill()}g.restore();
 /* predicted path (white dots) + ghost striker */
 const pr=predict(ux,uy);
 g.save();g.fillStyle='rgba(255,255,255,.95)';g.shadowColor='rgba(0,0,0,.35)';g.shadowBlur=3;
 for(let t=SR+10;t<pr.t-4;t+=15){g.beginPath();g.arc(st.x+ux*t,st.y+uy*t,2.5,0,7);g.fill()}
 g.restore();
 if(pr.c){const gx=st.x+ux*pr.t,gy=st.y+uy*pr.t;g.save();g.strokeStyle='rgba(255,255,255,.85)';g.lineWidth=2;g.beginPath();g.arc(gx,gy,SR,0,7);g.stroke();
  const cx=pr.c.x-gx,cy=pr.c.y-gy,cl=Math.hypot(cx,cy);g.setLineDash([3,7]);g.lineWidth=3;g.beginPath();g.moveTo(pr.c.x,pr.c.y);g.lineTo(pr.c.x+cx/cl*70,pr.c.y+cy/cl*70);g.stroke();g.restore()}
 /* power arrow (orange -> red) */
 const L=34+p*150,x0=st.x+ux*(SR+8),y0=st.y+uy*(SR+8),x1=x0+ux*L,y1=y0+uy*L;
 g.save();const lg=g.createLinearGradient(x0,y0,x1,y1);lg.addColorStop(0,'#ffcf3a');lg.addColorStop(.55,'#ff8a1d');lg.addColorStop(1,'#e53525');
 g.strokeStyle=lg;g.fillStyle='#e53525';g.lineCap='round';g.lineWidth=9;g.shadowColor='rgba(0,0,0,.4)';g.shadowBlur=5;
 g.beginPath();g.moveTo(x0,y0);g.lineTo(x1-ux*8,y1-uy*8);g.stroke();
 const nx=-uy,ny=ux;g.beginPath();g.moveTo(x1+ux*13,y1+uy*13);g.lineTo(x1-ux*6+nx*14,y1-uy*6+ny*14);g.lineTo(x1-ux*6-nx*14,y1-uy*6-ny*14);g.closePath();g.fill();g.restore()}

function frame(now){requestAnimationFrame(frame);
 let dt=(now-lastNow)/1000;lastNow=now;if(!(dt>0))dt=1/60;if(dt>.05)dt=.05;
 if(mode=='aim'&&!paused){tl-=dt*1000;if(tl<=0){tl=0;if(!ON||cur===SEAT)timeUp()}}updT();
 /* physics: fixed steps, leftover time -> interpolation alpha */
 if(!paused&&mode=='move'){
  acc+=dt;let moving=true,n=0;
  while(acc>=STEP&&n<14){moving=step();acc-=STEP;n++}
  if(n>=14)acc=0;
  if(!moving){settleT+=dt;if(settleT>.35){settleT=0;acc=0;if(ON&&cur!==SEAT){mode='wait'}else resolve()}}else settleT=0}
 const al=(mode=='move'&&!paused)?Math.min(acc/STEP,1):1;
 /* pocket / put-back animations (time based) */
 const k=1-Math.exp(-dt*20);
 for(const c of coins){if(c.out&&c.pk&&c.s>0){c.x+=(c.pk[0]-c.x)*k;c.y+=(c.pk[1]-c.y)*k;c.px=c.x;c.py=c.y;c.s=Math.max(0,c.s-dt*5)}if(c.grow&&c.s<1){c.s=Math.min(1,c.s+dt*4);if(c.s>=1)c.grow=false}}
 if(st.out&&st.pk&&st.s>0){st.x+=(st.pk[0]-st.x)*k;st.y+=(st.pk[1]-st.y)*k;st.px=st.x;st.py=st.y;st.s=Math.max(0,st.s-dt*5)}
 /* render */
 g.setTransform(1,0,0,1,0,0);g.drawImage(B,0,0);g.setTransform(S,0,0,S,0,0);
 for(const c of coins)if(!c.out||c.s>0)drawBody(c,al);
 if(mode=='aim')drawAim(now);
 if(!st.out||st.s>0)drawBody(st,al);
 for(let i=fx.length-1;i>=0;i--){const p=fx[i];p.l-=dt;if(p.l<=0){fx.splice(i,1);continue}p.x+=p.vx*dt;p.y+=p.vy*dt;g.fillStyle=`rgba(${p.c},${(p.l/p.L).toFixed(2)})`;g.beginPath();g.arc(p.x,p.y,3,0,7);g.fill()}
 if(qp!==null){g.fillStyle='#fff';g.font='bold 22px sans-serif';if(FLIP){g.save();g.translate(400,400);g.rotate(Math.PI);g.translate(-400,-400)}g.fillText('👑 Cover needed: Player '+(qp+1),60,38);if(FLIP)g.restore()}}

/* ---------- ui ---------- */
function fit(){
 const w=Math.min(innerWidth,480),s=Math.max(220,Math.floor(Math.min(w-4,innerHeight-300)));
 const dpr=Math.min(window.devicePixelRatio||1,3);
 C.style.width=C.style.height=s+'px';
 const px=Math.round(s*dpr);
 if(C.width!==px||!B){C.width=C.height=px;S=px/800;buildAssets()}}
addEventListener('resize',fit);addEventListener('orientationchange',fit);fit();
const show=(id,v)=>$(id).classList.toggle('hide',!v);
function start(m){if(m)gm=m;newGame();show('pm',0);show('win',0)}
$('rs1').onclick=()=>start();
$('rs2').onclick=()=>{if(ON)toParent('carrom:exit');else start()};
$('pause').onclick=()=>{if(mode=='over')return;if(!ON)paused=true;show('pm',1)};
$('resume').onclick=()=>{paused=false;lastNow=performance.now();show('pm',0)};
document.addEventListener('visibilitychange',()=>{lastNow=performance.now()});
['gesturestart','dblclick'].forEach(ev=>document.addEventListener(ev,e=>e.preventDefault()));
/* ---------- start ---------- */

/* ---------- PROFILE (square, like Chess) + COIN POOL + QUICK CHAT ---------- */
const okSrc=u=>typeof u==='string'&&/^(https?:|data:image\/)/i.test(u);
function paintAv(i,url,name){const el=$('av'+i);
 if(okSrc(url)){el.style.backgroundImage='url("'+url.replace(/"/g,'%22')+'")';el.classList.add('has-photo');el.textContent=''}
 else{el.style.backgroundImage='';el.classList.remove('has-photo');el.textContent=((name||'?')+'')[0].toUpperCase()}}
if(ON){paintAv(SEAT,Q.get('mp'),ME);paintAv(1-SEAT,Q.get('op'),OPP)}
else{paintAv(0,Q.get('mp'),'P');if(!okSrc(Q.get('mp')))$('av0').textContent='P';$('av1').textContent='P2'}
{const pool=FRIEND?0:FEE*2;if(ON||FEE>0){$('game-pool-val').textContent=pool.toLocaleString();show('game-pool',1)}}

const CHAT_PHRASES=['Bye bye','Good game!','Good luck!','Great move!','What a move!','Wow','Well played!','Oops!','Thanks!','Your turn!'];
const CHAT_EMOJIS=['😆','😊','😭','😠','👿','😲','😎','🤔','👍'];
let chatTab_='text',chatLastSend=0,chatSeen=null,chatDead=false;const bubbleTimers={};
function renderChatList(){const list=$('chat-list');list.innerHTML='';list.className='chat-list'+(chatTab_==='emoji'?' emoji':'');
 if(chatTab_==='emoji')CHAT_EMOJIS.forEach(e=>{const b=document.createElement('button');b.className='chat-emoji';b.textContent=e;b.onclick=()=>sendChat('emoji',e);list.appendChild(b)});
 else CHAT_PHRASES.forEach(t=>{const b=document.createElement('button');b.className='chat-item';b.textContent=t;b.onclick=()=>sendChat('text',t);list.appendChild(b)})}
function chatTab(t){chatTab_=t;$('ctab-text').classList.toggle('active',t==='text');$('ctab-emoji').classList.toggle('active',t==='emoji');renderChatList()}
function toggleChat(force){const p=$('chat-panel'),open=typeof force==='boolean'?force:!p.classList.contains('open');
 if(open&&(!ON||!netStarted||chatDead||finished))return;if(open)renderChatList();p.classList.toggle('open',open)}
function showBubble(i,type,val){const el=$('bub'+i);el.textContent=val;el.classList.toggle('emoji',type==='emoji');el.classList.add('show');
 clearTimeout(bubbleTimers[i]);bubbleTimers[i]=setTimeout(()=>el.classList.remove('show'),3200)}
function sendChat(type,val){if(!ON||!NET||!netStarted||chatDead||finished)return;const n=Date.now();if(n-chatLastSend<1200)return;chatLastSend=n;toggleChat(false);
 const k=String(sNow()).padStart(14,'0')+'_'+SEAT+'_'+Math.random().toString(36).slice(2,6);
 NET.set(NET.child(GREF,'chat/'+k),{by:SEAT,t:type,v:String(val).slice(0,40),ts:n}).catch(console.warn)}
function onChat(c){if(chatDead)return;const keys=c?Object.keys(c).sort():[];
 if(chatSeen===null){chatSeen=new Set(keys);return}   // old messages are not replayed
 for(const k of keys){if(chatSeen.has(k))continue;chatSeen.add(k);const m=c[k];if(!m||typeof m.v!=='string')continue;
  showBubble(+m.by===0?0:1,m.t==='emoji'?'emoji':'text',m.v.slice(0,40));}}
function chatWipe(){   /* game finished -> delete all messages from Firebase */
 chatDead=true;toggleChat(false);show('chat-btn',0);[0,1].forEach(i=>$('bub'+i).classList.remove('show'));
 if(ON&&NET&&GREF)NET.set(NET.child(GREF,'chat'),null).catch(()=>{})}
$('chat-btn').onclick=()=>toggleChat();$('chat-x').onclick=()=>toggleChat(false);
$('ctab-text').onclick=()=>chatTab('text');$('ctab-emoji').onclick=()=>chatTab('emoji');
if(window.visualViewport){const vv=visualViewport,fix=()=>{const off=Math.max(0,innerHeight-vv.height-vv.offsetTop);$('chat-btn').style.bottom=(18+off)+'px';$('chat-panel').style.bottom=(90+off)+'px'};
 vv.addEventListener('resize',fix);vv.addEventListener('scroll',fix)}

/* ---------- ONLINE LAYER ---------- */
function toParent(type){try{parent.postMessage({type,gid:GID},'*')}catch(e){}}
const sNow=()=>Date.now()+srvOff;
function netMsg(t,d,back){show('net',1);$('nt').textContent=t;$('nd').textContent=d||'';$('nb').classList.toggle('hide',!back);document.querySelector('#net .spin').style.display=back?'none':''}
$('nb').onclick=()=>toParent('carrom:exit');
async function initNet(){
 let P=null;try{P=window.parent!==window?window.parent.__PW_NET:null}catch(e){}
 if(P&&P.db){NET={...P}}   // embedded in Main_PlayWine.html: share its Firebase + login
 else{
  const B='https://www.gstatic.com/firebasejs/10.12.2/';
  const [A,Au,D]=await Promise.all([import(B+'firebase-app.js'),import(B+'firebase-auth.js'),import(B+'firebase-database.js')]);
  const app=A.initializeApp(FB_CFG),auth=Au.getAuth(app),db=D.getDatabase(app);
  await new Promise(res=>{let d=0;Au.onAuthStateChanged(auth,()=>{if(!d){d=1;res()}});setTimeout(()=>{if(!d){d=1;res()}},5000)});
  NET={db,...D};
 }
 NET.child=(r,k)=>NET.ref(NET.db,'carromGames/'+GID+'/'+k);
 GREF=NET.ref(NET.db,'carromGames/'+GID);
 NET.onValue(NET.ref(NET.db,'.info/serverTimeOffset'),s=>{srvOff=s.val()||0});
}
function pushShot(){if(!NET)return;lastShotN++;
 NET.set(NET.child(GREF,'shot'),{n:lastShotN,by:SEAT,x:Math.round(st.x*10)/10,vx:st.vx,vy:st.vy,ts:Date.now()}).catch(console.warn)}
function packState(){return{seq:0,by:SEAT,cur,qp:qp===null?-1:qp,sc:[score[0],score[1]],o:[out.w,out.b],msg:lastToast||'',
 c:coins.map(c=>[Math.round(c.x*10)/10,Math.round(c.y*10)/10,c.out?1:0])}}
function pushState(){if(!NET)return;const s=packState();s.seq=++lastStateSeq;NET.set(NET.child(GREF,'state'),s).catch(console.warn)}
function applyShot(s){
 if(mode=='over')return;
 st.x=st.px=s.x;st.y=st.py=BASE[cur];st.vx=s.vx;st.vy=s.vy;st.out=false;st.s=1;
 shotP=[];foul=false;mode='move';acc=0;settleT=0;drag=null;power=0;ui()}
function applyState(s){
 if(mode=='over')return;
 coins.forEach((c,i)=>{const d=s.c&&s.c[i];if(!d)return;
  c.vx=c.vy=0;
  if(d[2]){if(!c.out){c.out=true;c.pk=null;c.s=0}}
  else{const was=c.out;c.out=false;c.pk=null;c.x=c.px=d[0];c.y=c.py=d[1];if(was){c.s=0;c.grow=true}else{c.s=1;c.grow=false}}
  if(!d[2]){c.x=c.px=d[0];c.y=c.py=d[1]}});
 score=[s.sc[0],s.sc[1]];out={w:s.o[0],b:s.o[1]};qp=s.qp<0?null:s.qp;cur=s.cur;fx=[];
 setTurn(false);if(s.msg)toast(s.msg)}
async function setResult(winner,reason){
 if(!NET||finished&&false)return;
 try{await NET.runTransaction(NET.child(GREF,'result'),c=>c?undefined:{winner,reason,by:SEAT,at:Date.now()})}catch(e){console.warn(e)}}
function finishUI(r){
 if(finished)return;finished=true;chatWipe();mode='over';drag=null;power=0;ui();show('pm',0);
 const w=r.winner;let t,coin='',why='';
 if(w===-1){t='Draw! 🤝';coin=FRIEND?'No coins involved':'🪙 '+FEE+' coins refunded'}
 else if(w===SEAT){t='🏆 You Win!';coin=FRIEND?'No coins involved':'+'+FEE*2+' coins added to your balance'}
 else{t='You Lose';coin=FRIEND?'No coins involved':'-'+FEE+' coins'}
 if(r.reason==='resign')why=(w===SEAT)?'Opponent resigned':'You resigned';
 else if(r.reason==='left')why=(w===SEAT)?'Opponent left the game':'';
 else why='Score: '+score[0]+' - '+score[1]+'  ('+(SEAT===0?ME:OPP)+' vs '+(SEAT===0?OPP:ME)+')';
 $('wt').textContent=t;$('wd').textContent=why;$('cn').textContent=coin;$('rs2').textContent='Back to Home';show('win',1);
 
 toParent('carrom:finished')}
function onGame(g){
 if(!g){if(!finished&&netStarted){finishUI({winner:SEAT,reason:'left'})}return}
 if(g.result){finishUI(g.result);return}
 if(!netStarted){ // wait until both players have loaded the board
  if(g.ready&&g.ready.s0&&g.ready.s1)startOnline();return}
 const hb=g.hb&&g.hb['s'+(1-SEAT)];if(hb)oppSeenAt=hb;
 onChat(g.chat);
 if(g.state&&g.state.seq>lastStateSeq&&g.state.by!==SEAT){lastStateSeq=g.state.seq;applyState(g.state)}
 if(g.shot&&g.shot.n>lastShotN&&g.shot.by!==SEAT){lastShotN=g.shot.n;applyShot(g.shot)}}
function startOnline(){
 netStarted=true;show('net',0);show('chat-btn',1);gStart=sNow();newGame();
 $('p0').querySelector('span').textContent=(SEAT===0?ME+' (You)':OPP);
 $('p1').querySelector('span').textContent=(SEAT===1?ME+' (You)':OPP);
 const beat=()=>NET.update(NET.child(GREF,'hb'),{['s'+SEAT]:sNow()}).catch(()=>{});beat();setInterval(beat,4000);
 setInterval(()=>{ // opponent disappeared -> I win
  if(finished)return;const last=oppSeenAt||gStart;
  if(sNow()-last>45000)setResult(SEAT,'left')},5000)}
async function bootOnline(){
 $('rsg').classList.remove('hide');$('rs1').classList.add('hide');
 gm='disc';
 // draw an empty board while connecting
 coins=[];score=[0,0];out={w:0,b:0};cur=0;qp=null;st=mk(400,BASE[0],'s',SR);mode='wait';ui();
 netMsg('Connecting…','Please wait');
 try{await initNet()}catch(e){console.warn(e);netMsg('Connection failed','Check your internet and try again',true);return}
 $('rsg').onclick=()=>{if(confirm('Resign this game? You will lose.')){show('pm',0);setResult(1-SEAT,'resign')}};
 NET.onValue(GREF,s=>onGame(s.val()));
 NET.update(NET.child(GREF,'ready'),{['s'+SEAT]:true});
 netMsg('Waiting for opponent…','Your opponent is loading the board');
 setTimeout(()=>{if(!netStarted&&!finished)netMsg('Opponent did not join','Please go back',true)},60000)}

if(ON){bootOnline()}else{start('disc');if(EMB){$('ext').classList.remove('hide');$('ext').onclick=()=>toParent('carrom:exit')}}
requestAnimationFrame(t=>{lastNow=t;frame(t)});
</script></body></html>


---
<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
