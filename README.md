<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Çalı Arena</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none}
html,body{margin:0;height:100%;background:#10191f;overflow:hidden;font-family:"Trebuchet MS","Segoe UI",system-ui,sans-serif;color:#f3efe6;touch-action:none}
canvas{display:block;width:100vw;height:100vh}
.ov{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;background:rgba(10,18,23,.93);padding:20px;text-align:center}
.ov.hide,#sb.hide{display:none}
h1{margin:0;font-size:clamp(34px,8vw,64px);letter-spacing:1px;color:#ffb83d;text-shadow:0 4px 0 #7a3d00}
h2{margin:0;font-size:clamp(28px,6vw,48px);color:#ffb83d}
p{margin:0;color:#b9c6c9;max-width:520px;line-height:1.4}
.cards{display:flex;gap:12px;flex-wrap:wrap;justify-content:center}
.card{width:150px;padding:14px 10px;border:3px solid #2c4350;border-radius:14px;background:#182a33;cursor:pointer;font:inherit;color:inherit}
.card:hover,.card:focus-visible{border-color:#ffb83d;outline:none}
.card b{display:block;font-size:19px;margin:8px 0 4px}
.card small{display:block;color:#9fb2b8;line-height:1.5;font-size:12.5px}
.dot{width:44px;height:44px;border-radius:50%;margin:0 auto;border:3px solid #0006}
.btn{font:inherit;font-weight:700;font-size:20px;padding:12px 32px;border:0;border-radius:12px;background:#ffb83d;color:#2b1700;cursor:pointer;box-shadow:0 5px 0 #7a3d00}
.btn:active{transform:translateY(3px);box-shadow:0 2px 0 #7a3d00}
#sb{position:fixed;right:max(18px,env(safe-area-inset-right));bottom:max(150px,calc(env(safe-area-inset-bottom) + 140px));width:76px;height:76px;border-radius:50%;border:4px solid #ffb83d;background:#182a33;color:#ffb83d;font:700 15px inherit;font-family:inherit;touch-action:manipulation}
#sb.ready{background:#ffb83d;color:#2b1700;animation:pu .7s infinite alternate}
@keyframes pu{to{transform:scale(1.1)}}
@media (prefers-reduced-motion:reduce){#sb.ready{animation:none}}
</style>
</head>
<body>
<canvas id="c"></canvas>
<button id="sb" class="hide" aria-label="Süper yetenek">SÜPER</button>

<div class="ov" id="menu">
  <h1>ÇALI ARENA</h1>
  <p>Son hayatta kalan kazanır. Çalıya saklan, kutuları kır, küpleri topla, zehirden kaç.</p>
  <div class="cards" id="cards"></div>
  <p>PC: WASD hareket · Fare nişan/ateş · Boşluk süper<br>Mobil: sol çubuk hareket · sağ çubuk nişan + ateş · SÜPER düğmesi</p>
</div>
<div class="ov hide" id="res">
  <h2 id="rt"></h2>
  <p id="rs"></p>
  <button class="btn" id="again">Tekrar Oyna</button>
</div>

<script>
/* ============ AYARLAR ============ */
const T=80,N=20,W=T*N,C=W/2;           // hücre, harita boyutu, merkez
const TYPES=[
 {name:'Nişancı',col:'#38d6c4',r:21,hp:3200,spd:185,dmg:1000,rng:560,rate:.7,n:1,spr:0,bs:760,info:'Uzun menzil, yavaş ve sert vurur.\nSüper: delici üçlü atış'},
 {name:'Tank',col:'#ff7a59',r:27,hp:6000,spd:150,dmg:480,rng:250,rate:1,n:3,spr:.22,bs:600,info:'Çok can, yakın menzil saçma.\nSüper: halka patlaması'},
 {name:'Fırtına',col:'#b48cff',r:18,hp:2600,spd:250,dmg:420,rng:340,rate:.32,n:1,spr:0,bs:650,info:'Çok hızlı, düşük hasar.\nSüper: hız artışı + can'}
];
const BOTN=['Kıvılcım','Bulut','Çınar','Zırh','Dalga'];
const BOTCOL=['#e8c547','#7fd1ff','#ff8fb1','#9be37a','#f2a65a'];

/* ============ DURUM ============ */
const cv=document.getElementById('c'),x=cv.getContext('2d');
let cw,ch,dpr,G=null,P=null,running=false,last=0;
const keys={},mouse={x:0,y:0,down:false,used:false},js={l:null,r:null};
const rnd=(a,b)=>a+Math.random()*(b-a),cl=(v,a,b)=>Math.max(a,Math.min(b,v));
function resize(){dpr=Math.min(devicePixelRatio||1,2);cw=innerWidth;ch=innerHeight;cv.width=cw*dpr;cv.height=ch*dpr}
addEventListener('resize',resize);resize();

/* ============ HARİTA ============ */
function spawnPts(){return [0,1,2,3,4,5].map(i=>({x:C+Math.cos(i*Math.PI/3)*560,y:C+Math.sin(i*Math.PI/3)*560}))}
function makeMap(sp){
  const g=Array.from({length:N},()=>Array(N).fill(0));
  for(let i=0;i<46;i++){let cx=Math.floor(rnd(2,N-2)),cy=Math.floor(rnd(2,N-2)),h=Math.random()<.5,l=Math.floor(rnd(1,4));
    for(let k=0;k<l;k++){const gx=cx+(h?k:0),gy=cy+(h?0:k);if(gx<N-1&&gy<N-1)g[gy][gx]=1}}
  for(let i=0;i<34;i++){let cx=Math.floor(rnd(1,N-3)),cy=Math.floor(rnd(1,N-3));
    for(let a=0;a<2+Math.floor(rnd(0,2));a++)for(let b=0;b<2;b++)if(g[cy+b][cx+a]==0)g[cy+b][cx+a]=2}
  for(let i=0;i<N;i++){g[0][i]=g[N-1][i]=g[i][0]=g[i][N-1]=1}
  sp.concat([{x:C,y:C}]).forEach(p=>{const px=Math.floor(p.x/T),py=Math.floor(p.y/T);
    for(let a=-2;a<=2;a++)for(let b=-2;b<=2;b++){const gx=px+a,gy=py+b;if(gx>0&&gy>0&&gx<N-1&&gy<N-1)g[gy][gx]=0}});
  return g;
}

/* ============ OYUN BAŞLAT ============ */
function startGame(ti){
  const sp=spawnPts().sort(()=>Math.random()-.5);
  G={grid:makeMap(sp),bs:[],bl:[],cr:[],cu:[],t:0,over:false,zone:1200};
  G.bs.push(mk(ti,sp[0],'Sen','#4fc3f7',true));P=G.bs[0];
  for(let i=0;i<5;i++)G.bs.push(mk(Math.floor(rnd(0,3)),sp[i+1],BOTN[i],BOTCOL[i],false));
  for(let i=0,tries=0;i<30&&tries<400;tries++){
    const gx=Math.floor(rnd(1,N-1)),gy=Math.floor(rnd(1,N-1));
    if(G.grid[gy][gx]===0){G.cr.push({x:gx*T+T/2,y:gy*T+T/2,hp:2000,r:26});i++}}
  menu.classList.add('hide');res.classList.add('hide');sb.classList.remove('hide');
  running=true;last=performance.now();requestAnimationFrame(loop);
}
function mk(ti,p,name,col,human){const t=TYPES[ti];
  return {t:ti,ty:t,x:p.x,y:p.y,r:t.r,hp:t.hp,max:t.hp,ang:0,cd:0,sup:0,cubes:0,boost:0,flash:0,
    name,col,human,dead:false,inBush:false,dir:Math.random()<.5?1:-1,dirT:0,stuckT:0,px:p.x,py:p.y,jit:0,jx:0,jy:0}}

/* ============ ÇARPIŞMA ============ */
function pushOut(e,rx,ry,rw,rh){
  const nx=cl(e.x,rx,rx+rw),ny=cl(e.y,ry,ry+rh),dx=e.x-nx,dy=e.y-ny,d=Math.hypot(dx,dy);
  if(d<e.r&&d>0){e.x+=dx/d*(e.r-d);e.y+=dy/d*(e.r-d)}
}
function resolve(e){
  for(let k=0;k<2;k++){
    const x0=Math.floor((e.x-e.r)/T),x1=Math.floor((e.x+e.r)/T),y0=Math.floor((e.y-e.r)/T),y1=Math.floor((e.y+e.r)/T);
    for(let gy=y0;gy<=y1;gy++)for(let gx=x0;gx<=x1;gx++)
      if(G.grid[gy]&&G.grid[gy][gx]===1)pushOut(e,gx*T,gy*T,T,T);
    for(const c of G.cr){const dx=e.x-c.x,dy=e.y-c.y,d=Math.hypot(dx,dy),m=e.r+c.r;
      if(d<m&&d>0){e.x+=dx/d*(m-d);e.y+=dy/d*(m-d)}}
  }
}
function wallAt(px,py){const g=G.grid[Math.floor(py/T)];return !g||g[Math.floor(px/T)]===1}

/* ============ SALDIRI ============ */
function dmgMul(b){return 1+.1*b.cubes}
function shoot(b,ang,n,spr,dmg,spd,rng,pierce,r){
  for(let i=0;i<n;i++){const a=ang+(n>1?(i-(n-1)/2)*spr:0);
    G.bl.push({x:b.x+Math.cos(a)*b.r,y:b.y+Math.sin(a)*b.r,vx:Math.cos(a)*spd,vy:Math.sin(a)*spd,dmg,o:b,life:rng/spd,pierce,r:r||6,hit:[]})}
}
function fire(b,ang){
  if(b.cd>0)return;const t=b.ty;
  shoot(b,ang,t.n,t.spr,t.dmg*dmgMul(b),t.bs,t.rng,false);b.cd=t.rate;
}
function useSuper(b,ang){
  if(b.sup<100||b.dead)return;b.sup=0;const t=b.ty,d=t.dmg*dmgMul(b);
  if(b.t===0)shoot(b,ang,3,.14,d*1.4,900,700,true,9);
  else if(b.t===1)shoot(b,ang,14,Math.PI*2/14,d*.9,520,380,false,7);
  else{b.boost=3;b.hp=Math.min(b.max,b.hp+800)}
}
function hurt(b,d,src){
  if(b.dead)return;b.hp-=d;b.flash=.1;if(src&&src!==b)src.sup=Math.min(100,src.sup+14);
  if(b.hp<=0)die(b);
}
function die(b){
  b.dead=true;
  for(let i=0;i<b.cubes+1;i++)G.cu.push({x:b.x+rnd(-30,30),y:b.y+rnd(-30,30)});
  const alive=G.bs.filter(e=>!e.dead);
  if(b===P)endGame(false,alive.length+1);
  else if(alive.length===1&&alive[0]===P)endGame(true,1);
}
function endGame(win,place){
  if(G.over)return;G.over=true;
  setTimeout(()=>{running=false;sb.classList.add('hide');
    document.getElementById('rt').textContent=win?'Kazandın!':'Elendin';
    document.getElementById('rs').textContent=win?'Arenada son ayakta kalan sensin.':'Sıralaman: '+place+' / 6';
    res.classList.remove('hide')},900);
}

/* ============ HAREKET ============ */
function move(b,mx,my,dt){
  const l=Math.hypot(mx,my);if(l>1){mx/=l;my/=l}
  const sp=b.ty.spd*(b.boost>0?1.5:1);
  b.x+=mx*sp*dt;b.y+=my*sp*dt;resolve(b);
  b.x=cl(b.x,T+b.r,W-T-b.r);b.y=cl(b.y,T+b.r,W-T-b.r);
}

/* ============ YAPAY ZEKÂ ============ */
function visible(a,e){return !e.inBush||Math.hypot(a.x-e.x,a.y-e.y)<140}
function ai(b,dt){
  let mx=0,my=0,doFire=false,tg=null,td=1e9;
  for(const e of G.bs){if(e===b||e.dead||!visible(b,e))continue;const d=Math.hypot(e.x-b.x,e.y-b.y);if(d<td){td=d;tg=e}}
  const cd=Math.hypot(b.x-C,b.y-C),to=(px,py,s=1)=>{const a=Math.atan2(py-b.y,px-b.x);mx+=Math.cos(a)*s;my+=Math.sin(a)*s};
  b.dirT-=dt;if(b.dirT<=0){b.dir=Math.random()<.5?1:-1;b.dirT=rnd(.8,2)}
  const t=b.ty;
  if(cd>G.zone-90){to(C,C)}
  else if(tg&&td<650){
    const a=Math.atan2(tg.y-b.y,tg.x-b.x);b.ang=a+rnd(-.08,.08);
    if(b.hp<b.max*.3&&td<420){to(b.x-(tg.x-b.x),b.y-(tg.y-b.y))}
    else if(td>t.rng*.75)to(tg.x,tg.y);
    else if(td<t.rng*.4)to(b.x-(tg.x-b.x),b.y-(tg.y-b.y),.8);
    else{mx+=-Math.sin(a)*b.dir;my+=Math.cos(a)*b.dir}
    if(td<t.rng*.95)doFire=true;
    if(b.sup>=100&&td<t.rng)useSuper(b,b.ang);
  }else{
    let best=null,bd=1e9;
    for(const c of G.cu){const d=Math.hypot(c.x-b.x,c.y-b.y);if(d<bd){bd=d;best=c}}
    if(!best||bd>420)for(const c of G.cr){const d=Math.hypot(c.x-b.x,c.y-b.y);if(d<bd){bd=d;best=c}}
    if(best){to(best.x,best.y);const a=Math.atan2(best.y-b.y,best.x-b.x);b.ang=a;if(bd<t.rng*.8&&!best.hp===false)doFire=true}
    else to(C,C,.6);
  }
  // takılma kontrolü
  b.stuckT+=dt;if(b.stuckT>1){if(Math.hypot(b.x-b.px,b.y-b.py)<25){b.jit=.6;const a=rnd(0,6.28);b.jx=Math.cos(a);b.jy=Math.sin(a)}b.px=b.x;b.py=b.y;b.stuckT=0}
  if(b.jit>0){b.jit-=dt;mx=b.jx;my=b.jy}
  move(b,mx,my,dt);
  if(doFire)fire(b,b.ang);
}

/* ============ GİRDİ ============ */
addEventListener('keydown',e=>{keys[e.code]=1;if(e.code==='Space'){e.preventDefault();wantSup=true}});
addEventListener('keyup',e=>keys[e.code]=0);
cv.addEventListener('mousemove',e=>{mouse.x=e.clientX;mouse.y=e.clientY;mouse.used=true});
cv.addEventListener('mousedown',e=>{mouse.down=true;mouse.used=true;mouse.x=e.clientX;mouse.y=e.clientY});
addEventListener('mouseup',()=>mouse.down=false);
let wantSup=false;
const sb=document.getElementById('sb');
sb.addEventListener('pointerdown',e=>{e.preventDefault();wantSup=true});
function tUpd(s,t){let dx=t.clientX-s.ox,dy=t.clientY-s.oy;const l=Math.hypot(dx,dy),m=60;if(l>m){dx=dx/l*m;dy=dy/l*m}s.dx=dx/m;s.dy=dy/m}
cv.addEventListener('touchstart',e=>{e.preventDefault();mouse.used=false;
  for(const t of e.changedTouches){const k=t.clientX<cw/2?'l':'r';
    if(!js[k]){js[k]={id:t.identifier,ox:t.clientX,oy:t.clientY,dx:0,dy:0}}}},{passive:false});
cv.addEventListener('touchmove',e=>{e.preventDefault();
  for(const t of e.changedTouches)for(const k of['l','r'])if(js[k]&&js[k].id===t.identifier)tUpd(js[k],t)},{passive:false});
const tEnd=e=>{for(const t of e.changedTouches)for(const k of['l','r'])if(js[k]&&js[k].id===t.identifier)js[k]=null};
cv.addEventListener('touchend',tEnd);cv.addEventListener('touchcancel',tEnd);

function playerInput(dt){
  let mx=(keys.KeyD||keys.ArrowRight?1:0)-(keys.KeyA||keys.ArrowLeft?1:0),
      my=(keys.KeyS||keys.ArrowDown?1:0)-(keys.KeyW||keys.ArrowUp?1:0),f=false;
  if(js.l){mx+=js.l.dx;my+=js.l.dy}
  if(js.r&&Math.hypot(js.r.dx,js.r.dy)>.2){P.ang=Math.atan2(js.r.dy,js.r.dx);f=true}
  else if(mouse.used){P.ang=Math.atan2((mouse.y-ch/2)/cam.s+cam.y-P.y,(mouse.x-cw/2)/cam.s+cam.x-P.x);f=mouse.down}
  move(P,mx,my,dt);
  if(f)fire(P,P.ang);
  if(wantSup){useSuper(P,P.ang);wantSup=false}
}

/* ============ GÜNCELLE ============ */
const cam={x:C,y:C,s:1};
function update(dt){
  G.t+=dt;G.zone=G.t<12?1200:Math.max(200,1200-(G.t-12)*16);
  for(const b of G.bs){if(b.dead)continue;
    b.cd-=dt;b.boost-=dt;b.flash-=dt;b.inBush=G.grid[Math.floor(b.y/T)][Math.floor(b.x/T)]===2;
    if(b.human)playerInput(dt);else ai(b,dt);
    if(Math.hypot(b.x-C,b.y-C)>G.zone)hurt(b,350*dt);
    for(let i=G.cu.length-1;i>=0;i--){const c=G.cu[i];
      if(Math.hypot(c.x-b.x,c.y-b.y)<b.r+14){G.cu.splice(i,1);b.cubes++;b.max=b.ty.hp*(1+.1*b.cubes);b.hp+=b.ty.hp*.1}}
  }
  for(let i=G.bl.length-1;i>=0;i--){const q=G.bl[i];let dead=false;
    q.x+=q.vx*dt;q.y+=q.vy*dt;q.life-=dt;
    if(q.life<=0||wallAt(q.x,q.y))dead=true;
    if(!dead)for(let j=G.cr.length-1;j>=0;j--){const c=G.cr[j];
      if(Math.hypot(q.x-c.x,q.y-c.y)<c.r+q.r){c.hp-=q.dmg;
        if(c.hp<=0){G.cu.push({x:c.x,y:c.y});G.cr.splice(j,1)}
        if(!q.pierce){dead=true;break}}}
    if(!dead)for(const b of G.bs){if(b.dead||b===q.o||q.hit.includes(b))continue;
      if(Math.hypot(q.x-b.x,q.y-b.y)<b.r+q.r){hurt(b,q.dmg,q.o);if(q.pierce)q.hit.push(b);else{dead=true;break}}}
    if(dead)G.bl.splice(i,1);
  }
  cam.s=Math.sqrt(cw*ch)/640;cam.x+=(P.x-cam.x)*Math.min(1,dt*8);cam.y+=(P.y-cam.y)*Math.min(1,dt*8);
  sb.className=P.sup>=100?'ready':'';sb.textContent=P.sup>=100?'SÜPER':Math.floor(P.sup)+'%';
}

/* ============ ÇİZİM ============ */
function draw(){
  x.setTransform(dpr,0,0,dpr,0,0);x.fillStyle='#10191f';x.fillRect(0,0,cw,ch);
  x.save();x.translate(cw/2,ch/2);x.scale(cam.s,cam.s);x.translate(-cam.x,-cam.y);
  x.fillStyle='#1d2f2b';x.fillRect(0,0,W,W);
  x.strokeStyle='#ffffff0d';x.lineWidth=1;x.beginPath();
  for(let i=0;i<=N;i++){x.moveTo(i*T,0);x.lineTo(i*T,W);x.moveTo(0,i*T);x.lineTo(W,i*T)}x.stroke();
  for(let gy=0;gy<N;gy++)for(let gx=0;gx<N;gx++)if(G.grid[gy][gx]===1){
    x.fillStyle='#5a4a73';x.fillRect(gx*T,gy*T,T,T);x.fillStyle='#74628f';x.fillRect(gx*T+4,gy*T+4,T-8,T-14);}
  for(const c of G.cr){x.fillStyle='#c98a3b';x.fillRect(c.x-c.r,c.y-c.r,c.r*2,c.r*2);
    x.strokeStyle='#6e4510';x.lineWidth=4;x.strokeRect(c.x-c.r,c.y-c.r,c.r*2,c.r*2);
    x.beginPath();x.moveTo(c.x-c.r,c.y-c.r);x.lineTo(c.x+c.r,c.y+c.r);x.moveTo(c.x+c.r,c.y-c.r);x.lineTo(c.x-c.r,c.y+c.r);x.stroke();
    if(c.hp<2000){x.fillStyle='#0008';x.fillRect(c.x-c.r,c.y-c.r-10,c.r*2,5);x.fillStyle='#ffb83d';x.fillRect(c.x-c.r,c.y-c.r-10,c.r*2*c.hp/2000,5)}}
  for(const c of G.cu){x.save();x.translate(c.x,c.y);x.rotate(Math.PI/4);x.fillStyle='#5ee08a';x.fillRect(-9,-9,18,18);x.strokeStyle='#14532d';x.lineWidth=3;x.strokeRect(-9,-9,18,18);x.restore()}
  for(const q of G.bl){x.fillStyle=q.o.col;x.beginPath();x.arc(q.x,q.y,q.r,0,7);x.fill();x.strokeStyle='#fff8';x.lineWidth=2;x.stroke()}
  for(const b of G.bs){if(b.dead)continue;if(!b.human&&b.inBush&&Math.hypot(b.x-P.x,b.y-P.y)>140)continue;
    x.save();x.translate(b.x,b.y);
    x.fillStyle='#0004';x.beginPath();x.ellipse(0,b.r*.7,b.r,b.r*.45,0,0,7);x.fill();
    x.save();x.rotate(b.ang);x.fillStyle='#222';x.fillRect(b.r*.4,-5,b.r*.9,10);x.restore();
    x.fillStyle=b.flash>0?'#fff':b.col;x.beginPath();x.arc(0,0,b.r,0,7);x.fill();
    x.lineWidth=4;x.strokeStyle='#0007';x.stroke();
    x.fillStyle='#fff';x.beginPath();x.arc(Math.cos(b.ang)*b.r*.35-4,Math.sin(b.ang)*b.r*.35-3,3.5,0,7);x.arc(Math.cos(b.ang)*b.r*.35+5,Math.sin(b.ang)*b.r*.35-3,3.5,0,7);x.fill();
    const bw=54,by=-b.r-16;x.fillStyle='#0009';x.fillRect(-bw/2,by,bw,8);
    x.fillStyle=b.human?'#4fe0ff':'#ff5a5a';x.fillRect(-bw/2,by,bw*Math.max(0,b.hp/b.max),8);
    x.fillStyle='#fff';x.font='bold 12px sans-serif';x.textAlign='center';x.fillText(b.name+(b.cubes?' ◆'+b.cubes:''),0,by-4);
    x.restore()}
  for(let gy=0;gy<N;gy++)for(let gx=0;gx<N;gx++)if(G.grid[gy][gx]===2){
    x.fillStyle='rgba(38,140,84,.88)';x.fillRect(gx*T,gy*T,T,T);
    x.fillStyle='rgba(80,200,120,.7)';x.beginPath();x.arc(gx*T+T*.3,gy*T+T*.35,16,0,7);x.arc(gx*T+T*.7,gy*T+T*.6,18,0,7);x.fill()}
  x.fillStyle='rgba(142,63,209,.42)';x.beginPath();x.rect(-300,-300,W+600,W+600);x.arc(C,C,G.zone,0,7,true);x.fill('evenodd');
  x.strokeStyle='#c27bff';x.lineWidth=5;x.beginPath();x.arc(C,C,G.zone,0,7);x.stroke();
  x.restore();
  hud();
}
function hud(){
  const alive=G.bs.filter(b=>!b.dead).length;
  x.fillStyle='#000a';x.fillRect(12,12,120,34);x.fillStyle='#ffb83d';x.font='bold 18px sans-serif';x.textAlign='left';x.fillText('Kalan: '+alive,24,35);
  const w=Math.min(260,cw*.45),hx=14,hy=ch-34;
  x.fillStyle='#000a';x.fillRect(hx,hy,w,18);x.fillStyle='#4fe0ff';x.fillRect(hx,hy,w*Math.max(0,P.hp/P.max),18);
  x.fillStyle='#fff';x.font='bold 12px sans-serif';x.fillText(Math.max(0,Math.ceil(P.hp)),hx+6,hy+13);
  x.fillStyle='#000a';x.fillRect(hx,hy-12,w,8);x.fillStyle='#ffb83d';x.fillRect(hx,hy-12,w*P.sup/100,8);
  // mini harita
  const ms=Math.min(120,cw*.28),mx=cw-ms-12,my=12,k=ms/W;
  x.fillStyle='#000b';x.fillRect(mx,my,ms,ms);
  for(let gy=0;gy<N;gy++)for(let gx=0;gx<N;gx++){const v=G.grid[gy][gx];if(v){x.fillStyle=v===1?'#74628f':'#2a8a54';x.fillRect(mx+gx*T*k,my+gy*T*k,T*k,T*k)}}
  x.strokeStyle='#c27bff';x.lineWidth=2;x.beginPath();x.arc(mx+C*k,my+C*k,G.zone*k,0,7);x.stroke();
  for(const b of G.bs){if(b.dead||(!b.human&&b.inBush))continue;x.fillStyle=b.human?'#4fe0ff':'#ff5a5a';x.beginPath();x.arc(mx+b.x*k,my+b.y*k,b.human?4:3,0,7);x.fill()}
  // sanal çubuklar
  for(const s of[js.l,js.r])if(s){x.strokeStyle='#fff6';x.lineWidth=3;x.beginPath();x.arc(s.ox,s.oy,60,0,7);x.stroke();
    x.fillStyle='#fff6';x.beginPath();x.arc(s.ox+s.dx*60,s.oy+s.dy*60,24,0,7);x.fill()}
}

/* ============ DÖNGÜ ============ */
function loop(now){
  if(!running)return;
  const dt=Math.min(.033,(now-last)/1000);last=now;
  if(!G.over||!P.dead)update(dt);
  draw();requestAnimationFrame(loop);
}

/* ============ MENÜ ============ */
const menu=document.getElementById('menu'),res=document.getElementById('res'),cards=document.getElementById('cards');
TYPES.forEach((t,i)=>{
  const b=document.createElement('button');b.className='card';
  b.innerHTML='<div class="dot" style="background:'+t.col+'"></div><b>'+t.name+'</b><small>Can '+t.hp+' · Hız '+t.spd+'<br>Hasar '+t.dmg+(t.n>1?'×'+t.n:'')+' · Menzil '+t.rng+'<br>'+t.info.replace('\n','<br>')+'</small>';
  b.onclick=()=>startGame(i);cards.appendChild(b)});
document.getElementById('again').onclick=()=>{res.classList.add('hide');menu.classList.remove('hide')};
</script>
</body>
</html>
