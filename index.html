<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Yörünge</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none}
html,body{margin:0;height:100%;background:#070a1a;overflow:hidden;color:#f1ead8;font-family:Georgia,"Palatino Linotype",serif;touch-action:none}
canvas{display:block;width:100vw;height:100vh;touch-action:none}
.ov{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;padding:24px;text-align:center;background:radial-gradient(circle at 50% 35%,#1b1440ee,#070a1af2 72%)}
.ov.hide{display:none}
h1{margin:0;font-weight:400;font-style:italic;font-size:clamp(46px,13vw,92px);letter-spacing:.04em;color:#ffcf6e;text-shadow:0 0 36px #ff9a3c77}
p{margin:0;max-width:430px;line-height:1.55;font-size:18px;color:#b8b3d6}
.b{font:inherit;font-size:22px;padding:13px 40px;border-radius:40px;border:2px solid #ffcf6e;background:transparent;color:#ffcf6e;cursor:pointer;transition:background .15s,color .15s}
.b:hover,.b:focus-visible{background:#ffcf6e;color:#1a1238;outline:none}
#rr{position:fixed;left:50%;transform:translateX(-50%);bottom:max(14px,env(safe-area-inset-bottom));font-size:15px;padding:7px 18px;border-color:#ffffff40;color:#b8b3d6;background:#0b0f26aa}
#rr.hide{display:none}
.sc{font-size:56px;color:#ffcf6e}
</style>
</head>
<body>
<canvas id="c"></canvas>
<button class="b" id="rr" class="hide">↻ Yeni harita (−100)</button>

<div class="ov" id="menu">
  <h1>Yörünge</h1>
  <p>Ekranı geriye doğru çek ve bırak. Gezegenlerin çekimi yolunu büker. Yıldızları topla, kapıdan geç. Bir gezegene çarparsan atış yanar.</p>
  <button class="b" id="go">Fırlatmaya Başla</button>
  <p id="bst"></p>
</div>
<div class="ov hide" id="over">
  <h1 style="font-size:clamp(34px,9vw,60px)">Yakıt Bitti</h1>
  <div class="sc" id="fs"></div>
  <p id="fl"></p>
  <button class="b" id="again">Yeniden Dene</button>
</div>

<script>
const cv=document.getElementById('c'),x=cv.getContext('2d');
const W=720,H=960,h=1/90,HUES=[12,265,168,42,330,205];
let cw,ch,dpr,s,ox,oy;
function rs(){dpr=Math.min(devicePixelRatio||1,2);cw=innerWidth;ch=innerHeight;cv.width=cw*dpr;cv.height=ch*dpr;s=Math.min(cw/W,ch/H);ox=(cw-W*s)/2;oy=(ch-H*s)/2}
addEventListener('resize',rs);rs();
const rnd=(a,b)=>a+Math.random()*(b-a),dst=(a,b,c,d)=>Math.hypot(a-c,b-d);
let ac;function beep(f=300,d=.12,t='sine'){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type=t;o.frequency.value=f;g.gain.value=.07;g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}

/* ===== Durum ===== */
const START={x:110,y:850};
let lv=1,score=0,shots=5,state='menu',pls=[],stars=[],gate={x:360,y:110},P={},trail=[],parts=[],toast={s:'',t:0},aim=null,wt=0,clock=0,best=0,bg=[];
try{best=+localStorage.getItem('yorunge-best')||0}catch(e){}
for(let i=0;i<110;i++)bg.push([Math.random(),Math.random(),Math.random()*1.4+.3,Math.random()*6]);

/* ===== Seviye üretimi ===== */
function gen(){
  gate={x:rnd(170,550),y:110};pls=[];stars=[];
  const n=Math.min(2+Math.ceil(lv/1.5),7);
  for(let tr=0;pls.length<n&&tr<600;tr++){
    const r=rnd(24,46),px=rnd(90,630),py=rnd(260,720);
    if(pls.some(p=>dst(px,py,p.x,p.y)<r+p.r+110)||dst(px,py,START.x,START.y)<170||dst(px,py,gate.x,gate.y)<150)continue;
    pls.push({x:px,y:py,r,m:r*r*4000,h:HUES[pls.length%HUES.length]})}
  const sn=lv>3?4:3;
  for(let tr=0;stars.length<sn&&tr<800;tr++){
    const px=rnd(60,660),py=rnd(200,790);
    if(pls.some(p=>dst(px,py,p.x,p.y)<p.r+42)||dst(px,py,START.x,START.y)<110||dst(px,py,gate.x,gate.y)<90||stars.some(q=>dst(px,py,q.x,q.y)<110))continue;
    stars.push({x:px,y:py,got:false,ph:rnd(0,6)})}
  shots=5;trail=[];parts=[];resetProbe();state='aim';toast={s:'Seviye '+lv,t:2};
}
function resetProbe(){P={x:START.x,y:START.y,vx:0,vy:0,t:0};trail=[]}

/* ===== Fizik ===== */
function acc(px,py){let ax=0,ay=0;for(const p of pls){const dx=p.x-px,dy=p.y-py,d2=dx*dx+dy*dy+400,d=Math.sqrt(d2),a=p.m/d2;ax+=a*dx/d;ay+=a*dy/d}return[ax,ay]}
function hit(px,py){return pls.some(p=>dst(px,py,p.x,p.y)<p.r+3)}
function preview(vx,vy){
  let px=P.x,py=P.y,out=[];
  for(let i=0;i<160;i++){const[ax,ay]=acc(px,py);vx+=ax*h;vy+=ay*h;px+=vx*h;py+=vy*h;if(i%5===4)out.push([px,py]);if(hit(px,py))break}
  return out}
function burst(px,py,c,n=16){for(let i=0;i<n;i++){const a=rnd(0,6.28),v=rnd(40,200);parts.push({x:px,y:py,vx:Math.cos(a)*v,vy:Math.sin(a)*v,l:rnd(.4,.9),c})}}
function fail(msg){
  burst(P.x,P.y,'#ff8a6a',22);beep(110,.35,'sawtooth');shots--;toast={s:msg,t:1.4};
  if(shots<=0){state='over';if(score>best){best=score;try{localStorage.setItem('yorunge-best',best)}catch(e){}}
    document.getElementById('fs').textContent=score+' puan';document.getElementById('fl').textContent='Seviye '+lv+' · En iyi '+best;
    setTimeout(()=>document.getElementById('over').classList.remove('hide'),700);document.getElementById('rr').classList.add('hide')}
  else{resetProbe();state='aim'}
}
function step(){
  const[ax,ay]=acc(P.x,P.y);P.vx+=ax*h;P.vy+=ay*h;P.x+=P.vx*h;P.y+=P.vy*h;P.t+=h;
  if(Math.round(P.t/h)%2===0){trail.push([P.x,P.y]);if(trail.length>70)trail.shift()}
  for(const q of stars)if(!q.got&&dst(P.x,P.y,q.x,q.y)<22){q.got=true;score+=100;burst(q.x,q.y,'#ffe08a');beep(700+stars.filter(z=>z.got).length*120,.2)}
  if(hit(P.x,P.y)){fail('Çarptın!');return}
  if(dst(P.x,P.y,gate.x,gate.y)<30){
    const all=stars.every(q=>q.got),gain=300+shots*150+(all?300:0);score+=gain;state='win';wt=1.8;burst(gate.x,gate.y,'#7ff3e0',30);beep(520,.5,'triangle');
    toast={s:'Kapıdan geçtin  +'+gain,t:1.8};return}
  if(P.x<-60||P.x>W+60||P.y<-60||P.y>H+60||P.t>14)fail('Uzayda kayboldun');
}

/* ===== Girdi ===== */
cv.addEventListener('pointerdown',e=>{if(state!=='aim')return;cv.setPointerCapture(e.pointerId);aim={sx:e.clientX,sy:e.clientY,cx:e.clientX,cy:e.clientY}});
cv.addEventListener('pointermove',e=>{if(aim){aim.cx=e.clientX;aim.cy=e.clientY}});
function pull(){let dx=(aim.cx-aim.sx)/s,dy=(aim.cy-aim.sy)/s;const l=Math.hypot(dx,dy);if(l>170){dx=dx/l*170;dy=dy/l*170}return[dx,dy,Math.min(l,170)]}
cv.addEventListener('pointerup',()=>{if(!aim)return;const[dx,dy,l]=pull();aim=null;
  if(l>14&&state==='aim'){P.vx=-dx*4.2;P.vy=-dy*4.2;state='fly';beep(240+l,.15,'triangle')}});
cv.addEventListener('pointercancel',()=>aim=null);
document.getElementById('go').onclick=begin;document.getElementById('again').onclick=begin;
document.getElementById('rr').onclick=()=>{if(state==='aim'){score=Math.max(0,score-100);gen()}};
function begin(){lv=1;score=0;document.getElementById('menu').classList.add('hide');document.getElementById('over').classList.add('hide');document.getElementById('rr').classList.remove('hide');gen()}
document.getElementById('bst').textContent=best?'En iyi: '+best:'';

/* ===== Çizim ===== */
function draw(){
  x.setTransform(dpr,0,0,dpr,0,0);
  const g=x.createLinearGradient(0,0,0,ch);g.addColorStop(0,'#0a0d26');g.addColorStop(1,'#1c0f33');x.fillStyle=g;x.fillRect(0,0,cw,ch);
  for(const b of bg){x.globalAlpha=.35+.35*Math.sin(clock*1.5+b[3]);x.fillStyle='#dfe6ff';x.fillRect(b[0]*cw,b[1]*ch,b[2],b[2])}x.globalAlpha=1;
  x.save();x.translate(ox,oy);x.scale(s,s);
  for(const p of pls){x.strokeStyle=`hsl(${p.h} 80% 65% / .22)`;x.lineWidth=2;x.setLineDash([5,9]);x.beginPath();x.arc(p.x,p.y,p.r*3.4,0,7);x.stroke();x.setLineDash([]);
    const gr=x.createRadialGradient(p.x-p.r*.35,p.y-p.r*.4,p.r*.1,p.x,p.y,p.r);gr.addColorStop(0,`hsl(${p.h} 85% 80%)`);gr.addColorStop(.55,`hsl(${p.h} 70% 55%)`);gr.addColorStop(1,`hsl(${p.h} 60% 24%)`);
    x.shadowColor=`hsl(${p.h} 90% 60% / .55)`;x.shadowBlur=26;x.fillStyle=gr;x.beginPath();x.arc(p.x,p.y,p.r,0,7);x.fill();x.shadowBlur=0}
  // kapı
  x.save();x.translate(gate.x,gate.y);x.rotate(clock*.8);x.strokeStyle='#7ff3e0';x.lineWidth=4;
  for(let i=0;i<3;i++){x.globalAlpha=1-i*.25;x.beginPath();x.arc(0,0,14+i*9,i*2,i*2+4.4);x.stroke()}
  x.globalAlpha=1;x.restore();
  // yıldızlar
  for(const q of stars){if(q.got)continue;const k=1+.12*Math.sin(clock*4+q.ph);x.save();x.translate(q.x,q.y);x.scale(k,k);x.shadowColor='#ffd86e';x.shadowBlur=16;x.fillStyle='#ffe08a';
    x.beginPath();for(let i=0;i<8;i++){const a=i*Math.PI/4,r=i%2?5:14;x.lineTo(Math.cos(a)*r,Math.sin(a)*r)}x.closePath();x.fill();x.restore()}
  // iz
  trail.forEach((t,i)=>{x.globalAlpha=i/trail.length*.7;x.fillStyle='#bfe4ff';x.beginPath();x.arc(t[0],t[1],1+i/trail.length*3,0,7);x.fill()});x.globalAlpha=1;
  // nişan
  if(aim&&state==='aim'){const[dx,dy,l]=pull();const pv=preview(-dx*4.2,-dy*4.2);
    pv.forEach((q,i)=>{x.globalAlpha=1-i/pv.length*.8;x.fillStyle='#fff';x.beginPath();x.arc(q[0],q[1],3,0,7);x.fill()});x.globalAlpha=1;
    x.strokeStyle='#ffcf6e';x.lineWidth=3;x.beginPath();x.moveTo(P.x,P.y);x.lineTo(P.x+dx,P.y+dy);x.stroke();
    x.fillStyle='#ffcf6e';x.beginPath();x.arc(P.x+dx,P.y+dy,6,0,7);x.fill()}
  // sonda
  if(state!=='over'){x.shadowColor='#fff';x.shadowBlur=18;x.fillStyle='#fff';x.beginPath();x.arc(P.x,P.y,7,0,7);x.fill();x.shadowBlur=0;
    x.fillStyle='#ffcf6e';x.beginPath();x.arc(P.x,P.y,3.5,0,7);x.fill()}
  for(const p of parts){x.globalAlpha=Math.max(0,p.l*1.6);x.fillStyle=p.c;x.fillRect(p.x-2,p.y-2,4,4)}x.globalAlpha=1;
  x.restore();hud();
}
function hud(){
  x.font='italic 22px Georgia,serif';x.textAlign='left';x.fillStyle='#f1ead8';x.fillText('Seviye '+lv,16,32);
  x.fillStyle='#ffcf6e';x.fillText(score,16,60);
  x.textAlign='right';for(let i=0;i<5;i++){x.fillStyle=i<shots?'#fff':'#ffffff30';x.beginPath();x.arc(cw-20-i*20,26,6,0,7);x.fill()}
  x.fillStyle='#ffe08a';x.fillText('★ '+stars.filter(q=>q.got).length+'/'+stars.length,cw-16,60);
  if(toast.t>0){x.globalAlpha=Math.min(1,toast.t);x.textAlign='center';x.font='italic 32px Georgia,serif';x.fillStyle='#ffcf6e';x.fillText(toast.s,cw/2,ch*.2);x.globalAlpha=1}
  if(state==='aim'&&!aim&&lv===1&&shots===5){x.globalAlpha=.7+.3*Math.sin(clock*3);x.textAlign='center';x.font='italic 20px Georgia,serif';x.fillStyle='#b8b3d6';x.fillText('Geri çek, bırak',cw/2,ch-60);x.globalAlpha=1}
}

/* ===== Döngü ===== */
let last=performance.now(),acu=0;
function loop(now){
  const dt=Math.min(.05,(now-last)/1000);last=now;clock+=dt;toast.t-=dt;
  if(state==='fly'){acu+=dt;while(acu>=h&&state==='fly'){step();acu-=h}}
  else acu=0;
  if(state==='win'){wt-=dt;if(wt<=0){lv++;gen()}}
  for(let i=parts.length-1;i>=0;i--){const p=parts[i];p.x+=p.vx*dt;p.y+=p.vy*dt;p.l-=dt;if(p.l<=0)parts.splice(i,1)}
  draw();requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>
