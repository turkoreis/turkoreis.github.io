<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Nova Hattı</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none}
html,body{margin:0;height:100%;background:#05071a;overflow:hidden;color:#e9f1ff;font-family:"Trebuchet MS","Segoe UI",system-ui,sans-serif;touch-action:none}
canvas{display:block;width:100vw;height:100vh;touch-action:none}
.ov{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;padding:24px;text-align:center;background:radial-gradient(circle at 50% 30%,#1a1250ee,#05071af5 75%)}
.ov.hide{display:none}
h1{margin:0;font-size:clamp(42px,12vw,84px);font-style:italic;font-weight:800;letter-spacing:.06em;color:#7cf3ff;text-shadow:0 0 30px #29c7ff99,0 3px 0 #0a3a66}
p{margin:0;max-width:440px;line-height:1.55;font-size:17px;color:#a9b9dc}
.b{font:inherit;font-weight:700;font-size:21px;padding:13px 40px;border-radius:12px;border:2px solid #7cf3ff;background:#0d1b3d;color:#7cf3ff;cursor:pointer;letter-spacing:.04em}
.b:hover,.b:focus-visible{background:#7cf3ff;color:#06112a;outline:none}
.sc{font-size:54px;font-weight:800;color:#ffd166}
#bomb{position:fixed;right:max(16px,env(safe-area-inset-right));bottom:max(22px,env(safe-area-inset-bottom));width:74px;height:74px;border-radius:50%;border:3px solid #ffb347;background:#2a1a0acc;color:#ffb347;font-size:15px;font-weight:700;touch-action:manipulation}
#bomb.hide{display:none}
</style>
</head>
<body>
<canvas id="c"></canvas>
<button id="bomb" class="hide" aria-label="Bomba">BOMBA</button>

<div class="ov" id="menu">
  <h1>NOVA HATTI</h1>
  <p>Düşman filosu Nova Hattı'nı geçmeye çalışıyor. Gemin sadece sağa sola hareket eder ve otomatik ateş eder. Dalgaları yok et ve sonunda komuta gemisini düşür.</p>
  <p>Dokunmatik: parmağını sağa sola sürükle · Bomba düğmesi<br>PC: A/D ya da ←/→ tuşları · Boşluk: bomba</p>
  <button class="b" id="go">GÖREVE BAŞLA</button>
  <p id="bst"></p>
</div>
<div class="ov hide" id="end">
  <h1 id="et" style="font-size:clamp(34px,9vw,64px)"></h1>
  <div class="sc" id="es"></div>
  <p id="ep"></p>
  <button class="b" id="again">TEKRAR DENE</button>
</div>

<script>
const cv=document.getElementById('c'),x=cv.getContext('2d'),W=480,H=800;
let cw,ch,dpr,s,ox,oy;
function rs(){dpr=Math.min(devicePixelRatio||1,2);cw=innerWidth;ch=innerHeight;cv.width=cw*dpr;cv.height=ch*dpr;s=Math.min(cw/W,ch/H);ox=(cw-W*s)/2;oy=(ch-H*s)/2}
addEventListener('resize',rs);rs();
const rnd=(a,b)=>a+Math.random()*(b-a),cl=(v,a,b)=>Math.max(a,Math.min(b,v)),dst=(a,b,c,d)=>Math.hypot(a-c,b-d);
let ac;function beep(f=300,d=.1,t='square',v=.05){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type=t;o.frequency.value=f;g.gain.value=v;g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}

/* ===== Durum ===== */
const TY={sc:{hp:1,r:14,sp:120,pts:50},zg:{hp:2,r:15,sp:90,pts:100},tk:{hp:9,r:22,sp:50,pts:300},km:{hp:1,r:13,sp:170,pts:80}};
let st='menu',P,pb,eb,en,pu,pt,t,boss,score,shake,flash,warn,spT,best=0,clock=0,tgt=null,ptr=null,wantBomb=false,bossDone=false,endT=0;
const keys={};
try{best=+localStorage.getItem('nova-best')||0}catch(e){}
const bgS=Array.from({length:90},()=>({x:Math.random(),y:Math.random(),z:Math.random()*2+.5}));
function reset(){P={x:240,y:700,hp:3,inv:0,lvl:1,bomb:2,cd:0,bank:0};pb=[];eb=[];en=[];pu=[];pt=[];t=0;boss=null;score=0;shake=0;flash=0;warn=0;spT=1;bossDone=false;endT=0;tgt=null;st='play';
  for(const id of['menu','end'])document.getElementById(id).classList.add('hide');document.getElementById('bomb').classList.remove('hide')}

/* ===== Yardımcılar ===== */
function boom(px,py,n=14,c='#ffb347',sp=220){for(let i=0;i<n;i++){const a=rnd(0,6.28),v=rnd(30,sp);pt.push({x:px,y:py,vx:Math.cos(a)*v,vy:Math.sin(a)*v,l:rnd(.3,.8),m:.8,c,z:rnd(2,5)})}}
function ebul(px,py,a,sp,r=5){eb.push({x:px,y:py,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp,r})}
const aimA=(px,py)=>Math.atan2(P.y-py,P.x-px);
function mk(k,px,py){const d=TY[k];return{k,x:px,y:py,bx:px,hp:d.hp,r:d.r,t:rnd(0,6),f:0,sh:rnd(.8,2),vx:0,vy:0}}
function line(k,n){const x0=rnd(90,390);for(let i=0;i<n;i++)en.push(mk(k,cl(x0+(i-n/2)*52,30,450),-30-i*46))}
function hurt(){
  if(P.inv>0||st!=='play')return;P.hp--;P.inv=1.8;P.lvl=Math.max(1,P.lvl-1);shake=14;flash=.25;boom(P.x,P.y,20,'#7cf3ff');beep(90,.35,'sawtooth',.09);
  if(P.hp<=0){boom(P.x,P.y,50,'#ff7a59',300);st='dead';endT=1.1}
}
function kill(e){boom(e.x,e.y,e.k==='tk'?28:14,e.k==='km'?'#ff6b6b':'#ffb347');beep(140,.15,'sawtooth',.05);score+=TY[e.k].pts;e.dead=true;
  if(Math.random()<(e.k==='tk'?1:.1)){const r=Math.random();pu.push({x:e.x,y:e.y,k:r<.5?'P':r<.78?'H':'B'})}}

/* ===== Dalga planı ===== */
function spawner(dt){
  if(boss||warn>0||bossDone)return;
  if(t>=60){if(!en.length){warn=2.6;beep(200,.5,'sawtooth',.08)}return}
  spT-=dt;if(spT>0)return;const r=Math.random(),ph=t<20?0:t<40?1:2;
  if(ph===0){line('sc',4);spT=1.7}
  else if(ph===1){r<.4?line('zg',3):r<.75?line('sc',5):en.push(mk('tk',rnd(90,390),-30));spT=1.5}
  else{r<.35?line('km',3):r<.6?line('zg',4):r<.8?en.push(mk('tk',rnd(90,390),-30)):line('sc',5);spT=1.15}
}
function spawnBoss(){boss={x:240,y:-110,hp:260,max:260,t:0,f:0,c1:1.5,c2:0,ang:0,ent:true}}

/* ===== Güncelle ===== */
function update(dt){
  clock+=dt;shake=Math.max(0,shake-dt*30);flash=Math.max(0,flash-dt);
  if(st==='dead'){endT-=dt;if(endT<=0)finish(false);moveBits(dt);return}
  if(st==='won'){endT-=dt;if(Math.random()<.4)boom(boss.x+rnd(-70,70),boss.y+rnd(-30,30),12,'#ffd166',260);if(endT<=0)finish(true);moveBits(dt);return}
  t+=dt;P.inv-=dt;
  // hareket
  const kx=(keys.KeyD||keys.ArrowRight?1:0)-(keys.KeyA||keys.ArrowLeft?1:0),px0=P.x;
  if(kx){tgt=null;P.x+=kx*360*dt}else if(tgt)P.x+=(tgt.x-P.x)*Math.min(1,dt*14);
  P.x=cl(P.x,34,W-34);P.y=700;P.bank+=(cl((P.x-px0)/Math.max(dt,.001)/400,-1,1)-P.bank)*Math.min(1,dt*10);
  // ateş
  P.cd-=dt;if(P.cd<=0){P.cd=.15;const L=P.lvl,add=(dx,vx)=>pb.push({x:P.x+dx,y:P.y-30,vx,vy:-680});
    if(L===1)add(0,0);else if(L===2){add(-9,0);add(9,0)}else if(L===3){add(0,0);add(-12,-70);add(12,70)}else{add(0,0);add(-8,-90);add(8,90);add(-14,-190);add(14,190)}}
  if(wantBomb){wantBomb=false;if(P.bomb>0){P.bomb--;eb=[];flash=.5;shake=12;beep(70,.6,'sawtooth',.1);for(const e of en){e.hp-=12;if(e.hp<=0)kill(e)}if(boss){boss.hp-=18;boss.f=.1}boom(P.x,P.y,40,'#ffd166',420)}}
  spawner(dt);
  if(warn>0){warn-=dt;if(warn<=0)spawnBoss()}
  // oyuncu mermileri
  for(const b of pb){b.x+=b.vx*dt;b.y+=b.vy*dt}
  pb=pb.filter(b=>b.y>-20&&b.x>-20&&b.x<W+20);
  // düşmanlar
  for(const e of en){e.t+=dt;e.f-=dt;e.sh-=dt;const d=TY[e.k];
    if(e.k==='sc'){e.y+=d.sp*dt;e.x=e.bx+Math.sin(e.t*2)*60}
    else if(e.k==='zg'){e.y+=d.sp*dt;e.x=e.bx+Math.sin(e.t*3)*90;if(e.sh<=0&&t>20&&e.y>0){e.sh=2.4;ebul(e.x,e.y+10,1.57,200)}}
    else if(e.k==='tk'){if(e.y<150)e.y+=d.sp*dt;else e.x=e.bx+Math.sin(e.t*.8)*120;if(e.sh<=0&&e.y>0){e.sh=1.9;const a=aimA(e.x,e.y);for(const o of[-.25,0,.25])ebul(e.x,e.y+14,a+o,210)}}
    else{const a=aimA(e.x,e.y);e.vx+=Math.cos(a)*420*dt;e.vy+=Math.sin(a)*420*dt;const v=Math.hypot(e.vx,e.vy);if(v>230){e.vx*=230/v;e.vy*=230/v}e.x+=e.vx*dt;e.y+=(e.vy+60)*dt}
    if(e.y>H+40||e.x<-60||e.x>W+60)e.dead=true;
    for(const b of pb)if(!b.d&&!e.dead&&dst(b.x,b.y,e.x,e.y)<e.r+5){b.d=1;e.hp--;e.f=.07;if(e.hp<=0)kill(e)}
    if(!e.dead&&dst(P.x,P.y,e.x,e.y)<e.r+8){hurt();if(e.k!=='tk')kill(e)}}
  en=en.filter(e=>!e.dead);
  // boss
  if(boss){boss.t+=dt;boss.f-=dt;
    if(boss.ent){boss.y+=70*dt;if(boss.y>=130)boss.ent=false}else{boss.x=240+Math.sin(boss.t*.8)*150}
    if(!boss.ent){const ph=boss.hp/boss.max>.6?1:boss.hp/boss.max>.3?2:3;boss.c1-=dt;boss.c2-=dt;
      if(boss.c1<=0){boss.c1=[0,1.5,1.9,1.4][ph];const n=ph===1?7:9,a=aimA(boss.x,boss.y+30);
        for(let i=0;i<n;i++)ebul(boss.x,boss.y+30,1.57+(i-(n-1)/2)*.22,170);if(ph>1)for(const o of[-.12,.12])ebul(boss.x,boss.y+30,a+o,260,6)}
      if(ph>1&&boss.c2<=0){boss.c2=ph===2?.13:.08;boss.ang+=.33;for(let i=0;i<(ph===2?2:3);i++)ebul(boss.x,boss.y+10,boss.ang+i*(6.283/(ph===2?2:3)),150)}}
    for(const b of pb)if(!b.d&&Math.abs(b.x-boss.x)<80&&Math.abs(b.y-boss.y)<40){b.d=1;boss.hp--;boss.f=.05;score+=5;pt.push({x:b.x,y:b.y,vx:rnd(-60,60),vy:rnd(20,100),l:.3,m:.3,c:'#fff',z:3})}
    if(Math.abs(P.x-boss.x)<70&&Math.abs(P.y-boss.y)<34)hurt();
    if(boss.hp<=0&&st==='play'){st='won';endT=3;score+=5000;eb=[];boom(boss.x,boss.y,80,'#ffd166',400);shake=20;beep(60,1,'sawtooth',.12);bossDone=true}}
  pb=pb.filter(b=>!b.d);
  // düşman mermileri
  for(const b of eb){b.x+=b.vx*dt;b.y+=b.vy*dt;if(dst(b.x,b.y,P.x,P.y)<b.r+5){b.d=1;hurt()}}
  eb=eb.filter(b=>!b.d&&b.x>-20&&b.x<W+20&&b.y>-20&&b.y<H+20);
  // güçlendirmeler
  for(const u of pu){u.y+=70*dt;if(dst(u.x,u.y,P.x,P.y)<26){u.d=1;beep(800,.15,'sine',.08);
    if(u.k==='P'){if(P.lvl<4)P.lvl++;else score+=500}else if(u.k==='H'){if(P.hp<5)P.hp++;else score+=300}else P.bomb=Math.min(5,P.bomb+1)}}
  pu=pu.filter(u=>!u.d&&u.y<H+20);
  moveBits(dt);
}
function moveBits(dt){for(const p of pt){p.x+=p.vx*dt;p.y+=p.vy*dt;p.l-=dt}pt=pt.filter(p=>p.l>0)}
function finish(win){
  st='over';document.getElementById('bomb').classList.add('hide');
  if(score>best){best=score;try{localStorage.setItem('nova-best',best)}catch(e){}}
  document.getElementById('et').textContent=win?'ZAFER!':'ÜSSÜN YOK EDİLDİ';
  document.getElementById('et').style.color=win?'#ffd166':'#ff7a7a';
  document.getElementById('es').textContent=score;
  document.getElementById('ep').textContent=(win?'Komuta gemisi düştü, Nova Hattı güvende. ':'Hat bu sefer düştü. ')+'En iyi skor: '+best;
  document.getElementById('end').classList.remove('hide');
}

/* ===== Girdi ===== */
const lp=e=>({x:(e.clientX-ox)/s,y:(e.clientY-oy)/s});
cv.addEventListener('pointerdown',e=>{if(st!=='play')return;cv.setPointerCapture(e.pointerId);const q=lp(e);ptr={dx:P.x-q.x,dy:P.y-q.y};tgt={x:P.x,y:P.y}});
cv.addEventListener('pointermove',e=>{if(!ptr||st!=='play')return;const q=lp(e);tgt={x:q.x+ptr.dx,y:q.y+ptr.dy}});
cv.addEventListener('pointerup',()=>ptr=null);cv.addEventListener('pointercancel',()=>ptr=null);
addEventListener('keydown',e=>{keys[e.code]=1;if(e.code==='Space'){e.preventDefault();wantBomb=true}});
addEventListener('keyup',e=>keys[e.code]=0);
document.getElementById('bomb').addEventListener('pointerdown',e=>{e.preventDefault();wantBomb=true});
document.getElementById('go').onclick=reset;document.getElementById('again').onclick=reset;
document.getElementById('bst').textContent=best?'En iyi skor: '+best:'';

/* ===== Çizim ===== */
const pth=d=>new Path2D(d);
const J={
 pW:pth('M0,-4 L-30,18 L-30,24 L-7,15 L7,15 L30,24 L30,18 Z'),
 pT:pth('M-6,16 L-15,27 L-15,30 L-5,27 L5,27 L15,30 L15,27 L6,16 Z'),
 pF:pth('M0,-32 C4,-24 6,-10 6,4 L5.5,26 L-5.5,26 L-6,4 C-6,-10 -4,-24 0,-32 Z'),
 sW:pth('M0,-2 L-16,10 L-16,13 L-4,9 L4,9 L16,13 L16,10 Z'),
 sF:pth('M0,-16 C2,-10 3,-2 3,8 L2,14 L-2,14 L-3,8 C-3,-2 -2,-10 0,-16 Z'),
 zW:pth('M-4,10 L-26,-2 L-26,3 L-5,14 L5,14 L26,3 L26,-2 L4,10 Z'),
 zF:pth('M0,-18 C3,-10 4,0 4,10 L3,18 L-3,18 L-4,10 C-4,0 -3,-10 0,-18 Z'),
 zN:pth('M-10,12 L-7,12 L-7,24 L-10,21 Z M7,12 L10,12 L10,21 L7,24 Z'),
 tW:pth('M-36,-2 L-12,-12 L12,-12 L36,-2 L36,8 L12,4 L-12,4 L-36,8 Z'),
 tF:pth('M0,-24 C7,-18 9,-6 9,8 L8,26 L-8,26 L-9,8 C-9,-6 -7,-18 0,-24 Z'),
 kB:pth('M0,-14 L3,-8 L3,8 L-3,8 L-3,-8 Z'),
 kN:pth('M-3,4 L-9,13 L-3,10 Z M3,4 L9,13 L3,10 Z'),
 bW:pth('M-80,6 L-40,-22 L-14,-26 L14,-26 L40,-22 L80,6 L80,16 L46,8 L14,12 L-14,12 L-46,8 L-80,16 Z'),
 bH:pth('M0,-38 C14,-30 20,-14 20,6 L18,36 L8,42 L-8,42 L-18,36 L-20,6 C-20,-14 -14,-30 0,-38 Z')
};
function body(wp,fp,c1,c2,fl,hw){const g=x.createLinearGradient(-hw,0,hw,0);g.addColorStop(0,c2);g.addColorStop(.5,c1);g.addColorStop(1,c2);
  x.fillStyle=fl?'#fff':g;x.strokeStyle='#000a';x.lineWidth=1;if(wp){x.fill(wp);x.stroke(wp)}if(fp){x.fill(fp);x.stroke(fp)}}
function flame(px,py,len,w,c){const g=x.createLinearGradient(0,py,0,py+len);g.addColorStop(0,c);g.addColorStop(1,'rgba(255,77,26,0)');x.fillStyle=g;x.beginPath();x.moveTo(px-w,py);x.lineTo(px,py+len);x.lineTo(px+w,py);x.fill()}
function glass(cx,cy,rx,ry,c1,c2){const g=x.createLinearGradient(0,cy-ry,0,cy+ry);g.addColorStop(0,c1);g.addColorStop(1,c2);x.fillStyle=g;x.beginPath();x.ellipse(cx,cy,rx,ry,0,0,7);x.fill()}
function drawPlayer(){
  x.save();x.translate(P.x,P.y);x.rotate(P.bank*.14);x.scale(1-Math.abs(P.bank)*.08,1);
  flame(-3,26,14+Math.random()*10,2.8,'#ffe3a0');flame(3,26,14+Math.random()*10,2.8,'#ffe3a0');
  body(J.pT,null,'#8da3c4','#4a6180',0,15);body(J.pW,null,'#a9bedc','#56708f',0,30);body(null,J.pF,'#e6eefb','#7f93b3',0,6);
  x.fillStyle='#29c7ff';x.fillRect(-31,17,3,8);x.fillRect(28,17,3,8);
  x.strokeStyle='#29c7ff99';x.lineWidth=1.5;x.beginPath();x.moveTo(-24,19);x.lineTo(-7,12);x.moveTo(24,19);x.lineTo(7,12);x.stroke();
  x.strokeStyle='#0a1a3a66';x.lineWidth=1;x.beginPath();x.moveTo(-5,8);x.lineTo(5,8);x.moveTo(-5.5,18);x.lineTo(5.5,18);x.moveTo(-14,14);x.lineTo(-7,10);x.moveTo(14,14);x.lineTo(7,10);x.stroke();
  x.fillStyle='#18202f';x.fillRect(-8.5,-1,3,9);x.fillRect(5.5,-1,3,9);
  glass(0,-10,3.3,8,'#eafcff','#1b4a8a');
  x.fillStyle='#e8edf6';x.fillRect(-22,16,2,10);x.fillRect(20,16,2,10);x.fillStyle='#ff5a5a';x.fillRect(-22,15,2,2);x.fillRect(20,15,2,2);
  x.fillStyle='#232a38';x.beginPath();x.arc(-3,26.5,2.8,0,7);x.arc(3,26.5,2.8,0,7);x.fill();
  x.fillStyle='#ffe3a0';x.beginPath();x.arc(-3,27,1.5,0,7);x.arc(3,27,1.5,0,7);x.fill();
  x.restore()}
function drawEnemy(e){
  const f=e.f>0;x.save();x.translate(e.x,e.y);
  if(e.k==='km'){x.rotate(Math.atan2(e.vy+60,e.vx)+1.5708);flame(0,8,10+Math.random()*10,2.6,'#ffb347');body(J.kB,J.kN,'#d6dce8','#7c8596',f,9);
    if(!f){x.fillStyle='#ff4d4d';x.beginPath();x.moveTo(0,-14);x.lineTo(3,-8);x.lineTo(-3,-8);x.fill()}}
  else{x.rotate(Math.PI);
    if(e.k==='sc'){flame(0,14,6+Math.random()*6,2,'#9fe8ff');body(J.sW,J.sF,'#7a8497','#343b4c',f,16);
      x.fillStyle=f?'#fff':'#38e1c6';x.fillRect(-16,10,3,3);x.fillRect(13,10,3,3);glass(0,-5,1.7,4,'#ffb08a','#8a2a1a')}
    else if(e.k==='zg'){flame(-3,18,8+Math.random()*8,2,'#ff9fe8');flame(3,18,8+Math.random()*8,2,'#ff9fe8');
      body(J.zW,J.zF,'#7d8498','#343a4d',f,26);x.fillStyle=f?'#fff':'#ff5ad1';x.fill(J.zN);x.fillRect(-26,-2,3,5);x.fillRect(23,-2,3,5);
      x.strokeStyle='#0008';x.lineWidth=1;x.stroke(J.zN);glass(0,-8,2,5,'#ffb08a','#8a2a1a')}
    else{for(const ex of[-23,-13.5,13.5,23])flame(ex,12,6+Math.random()*8,2.6,'#ffcf7a');
      body(J.tW,J.tF,'#7e8599','#323849',f,36);x.fillStyle=f?'#fff':'#2a3040';for(const[ex,w,h]of[[-26,6,16],[20,6,16],[-16,5,14],[11,5,14]])x.fillRect(ex,-6,w,h);
      x.fillStyle=f?'#fff':'#ffb347';x.fillRect(-36,6,4,3);x.fillRect(32,6,4,3);glass(0,-14,3,5,'#ffd9a0','#8a4a1a');
      x.fillStyle=f?'#fff':'#ff8a3c';x.beginPath();x.arc(0,2,4.5,0,7);x.fill()}}
  x.restore()}
function drawBoss(){
  const r=boss.hp/boss.max,ph=r>.6?0:r>.3?1:2,cc=['#59e6ff','#ffb347','#ff4d4d'][ph],f=boss.f>0;
  x.save();x.translate(boss.x,boss.y);x.rotate(Math.PI);
  for(const ex of[-60,-34,34,60])flame(ex,22,16+Math.random()*14,4.5,'#ffb86b');
  body(J.bW,null,'#667391','#2b3348',f,80);
  x.fillStyle=f?'#fff':'#1d2335';for(const ex of[-60,-34,34,60])x.fillRect(ex-5,0,10,22);
  body(null,J.bH,'#7684a3','#2f374c',f,20);
  x.fillStyle=f?'#fff':'#161b2b';for(const cx of[-46,46]){x.fillRect(cx-3,-36,6,16);}
  if(!f){x.fillStyle=cc;for(const cx of[-46,46])x.fillRect(cx-3,-38,6,3);
    x.strokeStyle=cc+'aa';x.lineWidth=2;x.beginPath();x.moveTo(-76,12);x.lineTo(-42,-6);x.moveTo(76,12);x.lineTo(42,-6);x.stroke();
    x.strokeStyle='#0a0f1e99';x.lineWidth=1.5;x.beginPath();x.moveTo(-19,2);x.lineTo(19,2);x.moveTo(-17,22);x.lineTo(17,22);x.moveTo(0,-34);x.lineTo(0,-16);x.moveTo(-30,-10);x.lineTo(-30,10);x.moveTo(30,-10);x.lineTo(30,10);x.stroke();
    glass(0,-22,5,9,'#bfe9ff','#143a6a');
    x.shadowColor=cc;x.shadowBlur=24;x.fillStyle=cc;x.beginPath();x.arc(0,8,10+Math.sin(clock*6)*2,0,7);x.fill();x.shadowBlur=0;
    x.fillStyle='#fff';x.globalAlpha=.7;x.beginPath();x.arc(0,8,4,0,7);x.fill();x.globalAlpha=1}
  x.restore()}
function draw(){
  x.setTransform(dpr,0,0,dpr,0,0);
  const g=x.createLinearGradient(0,0,0,ch);g.addColorStop(0,'#05071a');g.addColorStop(.6,'#0e0a2e');g.addColorStop(1,'#1d0f3d');x.fillStyle=g;x.fillRect(0,0,cw,ch);
  for(const b of bgS){const yy=((b.y*ch+clock*b.z*40)%ch);x.globalAlpha=.25+b.z*.25;x.fillStyle='#cfe0ff';x.fillRect(b.x*cw,yy,b.z,b.z*(1+b.z))}x.globalAlpha=1;
  const nb=x.createRadialGradient(cw*.75,(clock*8%(ch*1.6))-ch*.2,0,cw*.75,(clock*8%(ch*1.6))-ch*.2,ch*.3);nb.addColorStop(0,'#6b2fd055');nb.addColorStop(1,'#6b2fd000');x.fillStyle=nb;x.fillRect(0,0,cw,ch);
  x.save();x.translate(ox+(Math.random()-.5)*shake,oy+(Math.random()-.5)*shake);x.scale(s,s);
  // güçlendirmeler
  for(const u of pu){const c={P:'#7cf3ff',H:'#7dff9a',B:'#ffb347'}[u.k];x.save();x.translate(u.x,u.y);x.shadowColor=c;x.shadowBlur=14;x.fillStyle='#0b1430';x.strokeStyle=c;x.lineWidth=3;x.beginPath();x.arc(0,0,14,0,7);x.fill();x.stroke();
    x.shadowBlur=0;x.fillStyle=c;x.font='bold 16px sans-serif';x.textAlign='center';x.fillText(u.k==='H'?'+':u.k,0,6);x.restore()}
  // uçaklar
  for(const e of en)drawEnemy(e);
  if(boss)drawBoss();
  if((st==='play'||st==='won')&&!(P.inv>0&&Math.floor(clock*16)%2))drawPlayer();
  // mermiler
  x.shadowColor='#7cf3ff';x.shadowBlur=10;x.fillStyle='#bff8ff';for(const b of pb)x.fillRect(b.x-2,b.y-9,4,14);
  x.shadowColor='#ff4da6';x.fillStyle='#ff9acb';for(const b of eb){x.beginPath();x.arc(b.x,b.y,b.r,0,7);x.fill()}x.shadowBlur=0;
  for(const p of pt){x.globalAlpha=Math.max(0,p.l/p.m);x.fillStyle=p.c;x.fillRect(p.x-p.z/2,p.y-p.z/2,p.z,p.z)}x.globalAlpha=1;
  x.restore();
  if(flash>0){x.globalAlpha=flash*1.4;x.fillStyle='#fff';x.fillRect(0,0,cw,ch);x.globalAlpha=1}
  hud();
}
function hud(){
  x.textBaseline='alphabetic';x.font='bold 22px "Trebuchet MS",sans-serif';x.textAlign='left';x.fillStyle='#ffd166';x.fillText(String(score).padStart(6,'0'),14,32);
  x.fillStyle='#ff5a7a';x.font='22px sans-serif';x.fillText('♥'.repeat(P.hp)+'♡'.repeat(Math.max(0,3-P.hp)),14,58);
  x.textAlign='right';x.font='bold 15px "Trebuchet MS",sans-serif';x.fillStyle='#7cf3ff';x.fillText('SİLAH '+P.lvl+'/4',cw-14,26);x.fillStyle='#ffb347';x.fillText('BOMBA ×'+P.bomb,cw-14,48);
  const bw=Math.min(cw-28,420),bx=(cw-bw)/2;
  if(boss){x.fillStyle='#ffffff22';x.fillRect(bx,ch-26,bw,10);x.fillStyle='#ff4d6d';x.fillRect(bx,ch-26,bw*Math.max(0,boss.hp/boss.max),10);x.fillStyle='#fff';x.textAlign='center';x.font='bold 13px sans-serif';x.fillText('KOMUTA GEMİSİ',cw/2,ch-32)}
  else if(!bossDone){x.fillStyle='#ffffff1a';x.fillRect(bx,6,bw,4);x.fillStyle='#7cf3ff';x.fillRect(bx,6,bw*Math.min(1,t/60),4)}
  if(warn>0&&Math.floor(clock*5)%2){x.textAlign='center';x.font='800 34px "Trebuchet MS",sans-serif';x.fillStyle='#ff4d4d';x.fillText('⚠ UYARI ⚠',cw/2,ch*.35);x.font='bold 18px sans-serif';x.fillStyle='#ffd0d0';x.fillText('Komuta gemisi yaklaşıyor',cw/2,ch*.35+30)}
}

/* ===== Döngü ===== */
let last=performance.now();
function loop(now){
  const dt=Math.min(.033,(now-last)/1000);last=now;
  if(st!=='menu'&&st!=='over')update(dt);else clock+=dt;
  if(P)draw();else{x.setTransform(dpr,0,0,dpr,0,0);x.fillStyle='#05071a';x.fillRect(0,0,cw,ch)}
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>
