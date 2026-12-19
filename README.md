<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Gölge Labirent</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none}
html,body{margin:0;height:100%;background:#070612;overflow:hidden;color:#efe6d2;font-family:Georgia,"Palatino Linotype",serif;touch-action:none}
canvas{display:block;width:100vw;height:100vh}
.ov{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;padding:24px;text-align:center;background:radial-gradient(circle at 50% 40%,#1d1745,#070612 70%)}
.ov.hide{display:none}
h1{margin:0;font-size:clamp(38px,9vw,72px);font-weight:400;font-style:italic;color:#ffc766;text-shadow:0 0 28px #ff9d3c88}
p{margin:0;max-width:460px;line-height:1.55;color:#b8b0d6;font-size:17px}
.k{color:#ffc766}
.btn{font:inherit;font-size:21px;padding:13px 36px;border-radius:40px;border:2px solid #ffc766;background:transparent;color:#ffc766;cursor:pointer;transition:background .15s,color .15s}
.btn:hover,.btn:focus-visible{background:#ffc766;color:#1a1238;outline:none}
#dash{position:fixed;right:max(20px,env(safe-area-inset-right));bottom:max(28px,env(safe-area-inset-bottom));width:84px;height:84px;border-radius:50%;border:3px solid #7fe8ff;background:#0e1a3a99;color:#7fe8ff;font:italic 17px Georgia,serif;touch-action:manipulation}
#dash.hide{display:none}
#dash:disabled{opacity:.4}
</style>
</head>
<body>
<canvas id="c"></canvas>
<button id="dash" class="hide" aria-label="Atılma">Atıl</button>

<div class="ov" id="menu">
  <h1>Gölge Labirent</h1>
  <p>Fenerinle karanlık labirentte yolunu bul. Tüm kristalleri topla, portal açılsın ve çık. Hayaletlerden kaç.</p>
  <p><span class="k">WASD</span> / oklar: yürü · <span class="k">Boşluk</span>: atıl (atılırken hayalet sana dokunamaz)<br>Mobil: ekrana dokunup sürükle · Atıl düğmesi</p>
  <button class="btn" id="go">Girişe Adım At</button>
</div>
<div class="ov hide" id="end">
  <h1 id="et">Karanlık Seni Yuttu</h1>
  <p id="es"></p>
  <button class="btn" id="again">Yeniden Dene</button>
</div>

<script>
/* ===== Sabitler ===== */
const T=48,D=[[1,0],[-1,0],[0,1],[0,-1]];
const cv=document.getElementById('c'),x=cv.getContext('2d');
let cw,ch,dpr;
function rs(){dpr=Math.min(devicePixelRatio||1,2);cw=innerWidth;ch=innerHeight;cv.width=cw*dpr;cv.height=ch*dpr}
addEventListener('resize',rs);rs();
const rnd=(a,b)=>a+Math.random()*(b-a),pick=a=>a[Math.floor(Math.random()*a.length)];

/* ===== Ses ===== */
let ac;
function beep(f,d=.12,t='sine',v=.07){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type=t;o.frequency.value=f;g.gain.value=v;g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}

/* ===== Durum ===== */
let g,GW,GH,pl,gems,gh,expl,dist,lastTile='',pt=[],L,lives,score,lvlT,toast={t:0,s:''},open,mode='menu',shake=0,clock=0;
const keys={};let joy=null;

/* ===== Labirent üretimi (derinlik öncelikli + birkaç döngü) ===== */
function gen(w,h){
  GW=2*w+1;GH=2*h+1;g=Array.from({length:GH},()=>Array(GW).fill(1));
  const vis=Array.from({length:h},()=>Array(w).fill(0)),st=[[0,0]];vis[0][0]=1;g[1][1]=0;
  while(st.length){
    const [cx,cy]=st[st.length-1],n=D.map(([a,b])=>[cx+a,cy+b]).filter(([a,b])=>a>=0&&b>=0&&a<w&&b<h&&!vis[b][a]);
    if(!n.length){st.pop();continue}
    const [nx,ny]=pick(n);vis[ny][nx]=1;g[cy+ny+1][cx+nx+1]=0;g[2*ny+1][2*nx+1]=0;st.push([nx,ny]);
  }
  for(let k=0;k<w*h*.14;k++){const a=1+Math.floor(Math.random()*(GW-2)),b=1+Math.floor(Math.random()*(GH-2));
    if(g[b][a]===1&&((a%2===0)!==(b%2===0)))g[b][a]=0}
}
function bfs(sx,sy){
  const d=Array.from({length:GH},()=>Array(GW).fill(-1)),q=[[sx,sy]];d[sy][sx]=0;
  for(let i=0;i<q.length;i++){const [cx,cy]=q[i];for(const [a,b] of D){const nx=cx+a,ny=cy+b;if(g[ny][nx]===0&&d[ny][nx]<0){d[ny][nx]=d[cy][cx]+1;q.push([nx,ny])}}}
  return d;
}

/* ===== Seviye ===== */
function build(){
  const n=Math.min(5+L*2,16);gen(n,n);
  const sd=bfs(1,1),floor=[];let mx=0;
  for(let j=0;j<GH;j++)for(let i=0;i<GW;i++)if(sd[j][i]>0){floor.push([i,j]);mx=Math.max(mx,sd[j][i])}
  pl={x:T*1.5,y:T*1.5,dir:0,inv:0,dash:0,cd:0,face:1};
  gems=[];const gn=Math.min(2+L,8);
  while(gems.length<gn){const [i,j]=pick(floor);if(sd[j][i]>4&&!gems.some(q=>q.i===i&&q.j===j))gems.push({i,j,x:i*T+T/2,y:j*T+T/2,ph:rnd(0,6)})}
  gh=[];const hn=Math.min(1+Math.floor(L/2),6);
  while(gh.length<hn){const [i,j]=pick(floor);if(sd[j][i]>mx*.45)gh.push({x:i*T+T/2,y:j*T+T/2,tx:i,ty:j,px:i,py:j,ch:false,sp:Math.min(60+L*5,115),ph:rnd(0,6)})}
  expl=Array.from({length:GH},()=>Array(GW).fill(0));open=false;lastTile='';lvlT=0;
  toast={t:2.2,s:'Seviye '+L};
}
function start(){L=1;lives=3;score=0;build();mode='play';
  document.getElementById('menu').classList.add('hide');document.getElementById('end').classList.add('hide');
  document.getElementById('dash').classList.remove('hide');}
function gameOver(){mode='over';document.getElementById('dash').classList.add('hide');
  document.getElementById('es').textContent='Seviye '+L+' · Puan '+score;document.getElementById('end').classList.remove('hide')}

/* ===== Girdi ===== */
addEventListener('keydown',e=>{keys[e.code]=1;if(e.code==='Space'){e.preventDefault();doDash()}});
addEventListener('keyup',e=>keys[e.code]=0);
cv.addEventListener('touchstart',e=>{e.preventDefault();const t=e.changedTouches[0];if(!joy)joy={id:t.identifier,ox:t.clientX,oy:t.clientY,dx:0,dy:0}},{passive:false});
cv.addEventListener('touchmove',e=>{e.preventDefault();for(const t of e.changedTouches)if(joy&&joy.id===t.identifier){let dx=t.clientX-joy.ox,dy=t.clientY-joy.oy;const l=Math.hypot(dx,dy);if(l>55){dx=dx/l*55;dy=dy/l*55}joy.dx=dx/55;joy.dy=dy/55}},{passive:false});
const te=e=>{for(const t of e.changedTouches)if(joy&&joy.id===t.identifier)joy=null};
cv.addEventListener('touchend',te);cv.addEventListener('touchcancel',te);
const db=document.getElementById('dash');
db.addEventListener('pointerdown',e=>{e.preventDefault();doDash()});
function doDash(){if(mode==='play'&&pl.cd<=0){pl.dash=.24;pl.cd=1.8;beep(520,.15,'triangle')}}

/* ===== Çarpışma ===== */
function pushOut(e,rx,ry){
  const nx=Math.max(rx,Math.min(e.x,rx+T)),ny=Math.max(ry,Math.min(e.y,ry+T)),dx=e.x-nx,dy=e.y-ny,d=Math.hypot(dx,dy);
  if(d<11&&d>0){e.x+=dx/d*(11-d);e.y+=dy/d*(11-d)}
}
function collide(e){
  for(let k=0;k<2;k++){const x0=Math.floor((e.x-11)/T),x1=Math.floor((e.x+11)/T),y0=Math.floor((e.y-11)/T),y1=Math.floor((e.y+11)/T);
    for(let j=y0;j<=y1;j++)for(let i=x0;i<=x1;i++)if(g[j]&&g[j][i]===1)pushOut(e,i*T,j*T)}
}
function burst(px,py,col,n=14){for(let i=0;i<n;i++){const a=rnd(0,6.28),s=rnd(40,150);pt.push({x:px,y:py,vx:Math.cos(a)*s,vy:Math.sin(a)*s,l:rnd(.4,.9),c:col})}}

/* ===== Güncelleme ===== */
function update(dt){
  clock+=dt;lvlT+=dt;pl.inv-=dt;pl.cd-=dt;pl.dash-=dt;toast.t-=dt;shake=Math.max(0,shake-dt*20);
  let mx=(keys.KeyD||keys.ArrowRight?1:0)-(keys.KeyA||keys.ArrowLeft?1:0),my=(keys.KeyS||keys.ArrowDown?1:0)-(keys.KeyW||keys.ArrowUp?1:0);
  if(joy){mx+=joy.dx;my+=joy.dy}
  const l=Math.hypot(mx,my);if(l>1){mx/=l;my/=l}
  if(l>.1)pl.face=mx>=0?1:-1;
  const sp=pl.dash>0?330:125;
  if(pl.dash>0&&l<.1){mx=pl.face;my=0}
  pl.x+=mx*sp*dt;pl.y+=my*sp*dt;collide(pl);
  const tx=Math.floor(pl.x/T),ty=Math.floor(pl.y/T);
  for(let j=ty-3;j<=ty+3;j++)for(let i=tx-3;i<=tx+3;i++)if(g[j]&&g[j][i]!==undefined&&Math.hypot(i*T+T/2-pl.x,j*T+T/2-pl.y)<3.3*T)expl[j][i]=1;
  if(tx+','+ty!==lastTile){lastTile=tx+','+ty;dist=bfs(tx,ty)}
  for(let i=gems.length-1;i>=0;i--){const q=gems[i];if(Math.hypot(q.x-pl.x,q.y-pl.y)<22){gems.splice(i,1);score+=100;burst(q.x,q.y,'#7fe8ff');beep(880+gems.length*60,.18,'sine');
    if(!gems.length){open=true;toast={t:2.4,s:'Portal açıldı!'};beep(330,.5,'triangle')}}}
  for(const e of gh){
    const cx=e.tx*T+T/2,cy=e.ty*T+T/2,dx=cx-e.x,dy=cy-e.y,d=Math.hypot(dx,dy),s=e.sp*(e.ch?1.3:1)*dt;
    if(d<=s){e.x=cx;e.y=cy;
      const o=D.map(([a,b])=>[e.tx+a,e.ty+b]).filter(([a,b])=>g[b][a]===0),dd=dist[e.ty][e.tx];e.ch=dd>=0&&dd<=8;
      let n;if(e.ch)n=o.reduce((m,c)=>dist[c[1]][c[0]]<dist[m[1]][m[0]]?c:m);
      else{const f=o.filter(c=>!(c[0]===e.px&&c[1]===e.py));n=pick(f.length?f:o)}
      e.px=e.tx;e.py=e.ty;e.tx=n[0];e.ty=n[1]}
    else{e.x+=dx/d*s;e.y+=dy/d*s}
    if(pl.inv<=0&&pl.dash<=0&&Math.hypot(e.x-pl.x,e.y-pl.y)<22){
      lives--;shake=8;burst(pl.x,pl.y,'#ff6a6a',20);beep(120,.4,'sawtooth',.1);
      if(lives<=0){gameOver();return}
      pl.x=T*1.5;pl.y=T*1.5;pl.inv=2.2;lastTile=''}
  }
  if(open&&Math.hypot(pl.x-((GW-2)*T+T/2),pl.y-((GH-2)*T+T/2))<24){
    const b=Math.max(0,600-Math.floor(lvlT*6));score+=500+b;L++;build();beep(660,.4,'triangle');toast.s='Seviye '+L+'  (+'+(500+b)+')'}
  for(let i=pt.length-1;i>=0;i--){const p=pt[i];p.x+=p.vx*dt;p.y+=p.vy*dt;p.l-=dt;if(p.l<=0)pt.splice(i,1)}
}

/* ===== Çizim ===== */
function draw(){
  x.setTransform(dpr,0,0,dpr,0,0);x.fillStyle='#070612';x.fillRect(0,0,cw,ch);
  if(!pl||mode==='menu')return;
  const s=Math.min(cw,ch)/(T*8.5),cx=cw/2,cy=ch/2,light=(150+Math.sin(clock*7)*4+Math.sin(clock*13)*3);
  x.save();x.translate(cx+(Math.random()-.5)*shake,cy+(Math.random()-.5)*shake);x.scale(s,s);x.translate(-pl.x,-pl.y);
  const i0=Math.max(0,Math.floor((pl.x-cx/s)/T)),i1=Math.min(GW-1,Math.ceil((pl.x+cx/s)/T)),j0=Math.max(0,Math.floor((pl.y-cy/s)/T)),j1=Math.min(GH-1,Math.ceil((pl.y+cy/s)/T));
  for(let j=j0;j<=j1;j++)for(let i=i0;i<=i1;i++){
    if(!expl[j][i])continue;const px=i*T,py=j*T;
    if(g[j][i]===1){x.fillStyle='#3b3476';x.fillRect(px,py,T,T);x.fillStyle='#4a4390';x.fillRect(px+3,py+3,T-6,T-12);
      if(g[j+1]&&g[j+1][i]===0){x.fillStyle='#211c48';x.fillRect(px,py+T-9,T,9)}}
    else{x.fillStyle=(i+j)%2?'#171338':'#1a1540';x.fillRect(px,py,T,T)}}
  // portal
  const ex=(GW-2)*T+T/2,ey=(GH-2)*T+T/2;
  if(expl[GH-2][GW-2]){x.save();x.translate(ex,ey);x.rotate(clock*(open?2:.3));
    x.strokeStyle=open?'#c58bff':'#4a4390';x.lineWidth=4;
    for(let r=0;r<3;r++){x.beginPath();x.arc(0,0,8+r*7,r,r+4.2);x.stroke()}
    if(open){const gr=x.createRadialGradient(0,0,0,0,0,40);gr.addColorStop(0,'#c58bff88');gr.addColorStop(1,'#c58bff00');x.fillStyle=gr;x.beginPath();x.arc(0,0,40,0,7);x.fill()}
    x.restore()}
  // kristaller
  for(const q of gems){if(Math.hypot(q.x-pl.x,q.y-pl.y)>light+10)continue;
    const by=Math.sin(clock*3+q.ph)*3;x.save();x.translate(q.x,q.y+by);
    const gr=x.createRadialGradient(0,0,0,0,0,26);gr.addColorStop(0,'#7fe8ff66');gr.addColorStop(1,'#7fe8ff00');x.fillStyle=gr;x.beginPath();x.arc(0,0,26,0,7);x.fill();
    x.fillStyle='#9ff1ff';x.beginPath();x.moveTo(0,-13);x.lineTo(9,0);x.lineTo(0,13);x.lineTo(-9,0);x.closePath();x.fill();
    x.fillStyle='#e8fcff';x.beginPath();x.moveTo(0,-13);x.lineTo(9,0);x.lineTo(0,-1);x.closePath();x.fill();x.restore()}
  // hayaletler
  for(const e of gh){if(Math.hypot(e.x-pl.x,e.y-pl.y)>light+14)continue;
    const by=Math.sin(clock*4+e.ph)*3;x.save();x.translate(e.x,e.y+by);
    x.fillStyle=e.ch?'#ff9a9aee':'#bfeee0dd';x.beginPath();x.arc(0,-2,13,Math.PI,0);x.lineTo(13,13);
    for(let k=0;k<4;k++)x.quadraticCurveTo(13-k*6.5-3.2,8+(k%2?4:-2)+Math.sin(clock*8+k)*2,13-(k+1)*6.5,13);
    x.closePath();x.fill();
    x.fillStyle='#1a1238';x.beginPath();x.arc(-5,-3,2.8,0,7);x.arc(5,-3,2.8,0,7);x.fill();
    if(e.ch){x.fillRect(-4,5,8,2)}x.restore()}
  // oyuncu
  if(!(pl.inv>0&&Math.floor(clock*12)%2)){
    x.save();x.translate(pl.x,pl.y);x.globalAlpha=pl.dash>0?.45:1;
    const gr=x.createRadialGradient(0,0,0,0,0,26);gr.addColorStop(0,'#ffc76688');gr.addColorStop(1,'#ffc76600');x.fillStyle=gr;x.beginPath();x.arc(0,0,26,0,7);x.fill();
    x.fillStyle='#ffc766';x.beginPath();x.arc(0,0,10,0,7);x.fill();x.fillStyle='#fff3c8';x.beginPath();x.arc(-2,-3,5,0,7);x.fill();
    x.fillStyle='#3a2100';x.beginPath();x.arc(pl.face*4,0,2,0,7);x.arc(pl.face*4+(pl.face*-6),0,0,0,7);x.fill();x.restore()}
  for(const p of pt){x.globalAlpha=Math.max(0,p.l*1.5);x.fillStyle=p.c;x.fillRect(p.x-2,p.y-2,4,4)}x.globalAlpha=1;
  if(open){const a=Math.atan2(ey-pl.y,ex-pl.x);x.save();x.translate(pl.x+Math.cos(a)*34,pl.y+Math.sin(a)*34);x.rotate(a);
    x.fillStyle='#c58bffcc';x.beginPath();x.moveTo(7,0);x.lineTo(-5,-5);x.lineTo(-5,5);x.fill();x.restore()}
  x.restore();
  // karanlık
  const R=light*s,dk=x.createRadialGradient(cx,cy,R*.2,cx,cy,R);
  dk.addColorStop(0,'rgba(7,6,18,0)');dk.addColorStop(.6,'rgba(7,6,18,.3)');dk.addColorStop(1,'rgba(7,6,18,.86)');
  x.fillStyle=dk;x.fillRect(0,0,cw,ch);
  x.globalCompositeOperation='lighter';const wm=x.createRadialGradient(cx,cy,0,cx,cy,R);wm.addColorStop(0,'rgba(255,160,60,.16)');wm.addColorStop(1,'rgba(255,160,60,0)');x.fillStyle=wm;x.fillRect(0,0,cw,ch);x.globalCompositeOperation='source-over';
  hud();
}
function hud(){
  x.font='italic 22px Georgia,serif';x.textBaseline='alphabetic';x.textAlign='left';x.fillStyle='#efe6d2';
  const tot=Math.min(2+L,8);x.fillText('Seviye '+L,16,34);
  x.fillStyle='#7fe8ff';x.fillText('◆ '+(tot-gems.length)+' / '+tot,16,62);
  x.textAlign='right';x.fillStyle='#ff6a8a';x.fillText('♥'.repeat(lives)+'♡'.repeat(Math.max(0,3-lives)),cw-16,34);
  x.fillStyle='#ffc766';x.fillText(score,cw-16,62);
  if(toast.t>0){x.globalAlpha=Math.min(1,toast.t);x.textAlign='center';x.font='italic 34px Georgia,serif';x.fillStyle='#ffc766';x.fillText(toast.s,cw/2,ch*.2);x.globalAlpha=1}
  db.disabled=pl.cd>0;db.textContent=pl.cd>0?pl.cd.toFixed(1):'Atıl';
  if(joy){x.strokeStyle='#ffffff55';x.lineWidth=3;x.beginPath();x.arc(joy.ox,joy.oy,55,0,7);x.stroke();x.fillStyle='#ffffff44';x.beginPath();x.arc(joy.ox+joy.dx*55,joy.oy+joy.dy*55,22,0,7);x.fill()}
}

/* ===== Döngü ===== */
let last=performance.now();
function loop(now){
  const dt=Math.min(.033,(now-last)/1000);last=now;
  if(mode==='play')update(dt);
  if(mode!=='menu')draw();
  requestAnimationFrame(loop);
}
document.getElementById('go').onclick=start;
document.getElementById('again').onclick=start;
requestAnimationFrame(loop);
</script>
</body>
</html>
