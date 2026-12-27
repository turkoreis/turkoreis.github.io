<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Car Driving</title>
<meta name="claude:search" content="Car Driving, tarayıcıda oynanan bir araba sürüş oyunu. Arkadan kamerayla araba sürülür, direksiyon, gaz ve frenle trafikten kaçılır. Ok tuşları veya dokunmatik düğmelerle oynanır.">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark}
*{box-sizing:border-box;margin:0}
html,body{height:100%}
body{background:#0d1428;color:#fff;font:700 17px system-ui,sans-serif;overflow:hidden;user-select:none;-webkit-user-select:none;touch-action:none}
#g{position:relative;height:100%}
canvas{display:block;filter:contrast(1.15) saturate(1.35)}
#hud{position:absolute;top:10px;left:12px;right:12px;display:flex;justify-content:space-between;text-shadow:0 1px 4px #000;font-variant-numeric:tabular-nums}
#pad{position:absolute;bottom:12px;left:12px;right:12px;display:flex;justify-content:space-between;align-items:flex-end}
button{font:700 24px system-ui,sans-serif;border:0;border-radius:14px;padding:16px 20px;background:#ffc938;color:#17203a;touch-action:none}
#menu{position:absolute;top:40%;left:50%;transform:translate(-50%,-50%);width:min(85%,320px);background:#0d1428ee;border-radius:16px;padding:20px;text-align:center}
#menu p{margin:10px 0 16px;font-weight:400}
#menu:has(h2[hidden]){background:none;top:66%}
canvas[hidden]{display:none}
</style>
</head>
<body>
<div id="g">
<div id="hud"><span id="s">0 m</span><span id="k">0 km/sa</span><span id="r"></span></div>
<div id="pad"><svg id="wheel" viewBox="-50 -50 100 100" width="140" height="140" role="img" aria-label="Direksiyon" style="touch-action:none;cursor:grab"><circle r="48" fill="#0008"/><g fill="none" stroke="#c9d1dc" stroke-linecap="round"><circle r="42" stroke="#15171c" stroke-width="11"/><circle r="47" stroke-width="1"/><path d="M-37 0H-12M12 0H37M0 12V37" stroke-width="7"/></g><circle r="13" fill="#2a2f38"/><path d="M0-48V-37" stroke="#ffc938" stroke-width="5"/></svg><div><button data-k="d">Fren</button> <button data-k="u">Gaz</button></div></div>
<canvas id="crack" style="position:absolute;inset:0;width:100%;height:100%;pointer-events:none" hidden></canvas>
<div id="menu"><h2 id="h">Car Driving</h2><p id="p">Ok tuşları veya WASD ile sür. Telefonda direksiyonu parmağınla çevir, Gaz ve Fren’i basılı tut.</p><button id="go">Başla</button></div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/CopyShader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/LuminosityHighPassShader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/EffectComposer.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/RenderPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/ShaderPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/UnrealBloomPass.js"></script>
<script>
const $=id=>document.getElementById(id),T=THREE;
const ren=new T.WebGLRenderer({antialias:true});
ren.setPixelRatio(Math.min(devicePixelRatio,2));
$('g').prepend(ren.domElement);
ren.toneMapping=T.ACESFilmicToneMapping;ren.toneMappingExposure=1.15;
ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const sc=new T.Scene();const sky=document.createElement('canvas');sky.width=2;sky.height=256;
const sx=sky.getContext('2d'),gr=sx.createLinearGradient(0,0,0,256);
gr.addColorStop(0,'#02030a');gr.addColorStop(.2,'#0b1233');gr.addColorStop(.39,'#1a2450');gr.addColorStop(1,'#1a2450');
sx.fillStyle=gr;sx.fillRect(0,0,2,256);
sc.background=new T.CanvasTexture(sky);sc.fog=new T.Fog(0x141c40,20,150);
const cam=new T.PerspectiveCamera(65,1,.1,300);
sc.add(new T.HemisphereLight(0x5566aa,0x05060c,.4));
const sun=new T.DirectionalLight(0x8fb0ff,.55);sun.position.set(8,12,4);sun.castShadow=true;
sun.shadow.mapSize.set(1024,1024);
Object.assign(sun.shadow.camera,{left:-20,right:20,top:30,bottom:-30});sc.add(sun);
const mats={};
function box(w,h,d,c,x,y,z,p=sc,glow){
 const key=c+(glow?'g':'');
 mats[key]=mats[key]||(glow?new T.MeshBasicMaterial({color:c}):new T.MeshStandardMaterial({color:c,roughness:[0xffc938,0xe8505b,0x4fb3ff,0xb388ff,0xf1f4f8].includes(c)?.25:.85,metalness:[0xffc938,0xe8505b,0x4fb3ff,0xb388ff,0xf1f4f8].includes(c)?.5:0}));
 const m=new T.Mesh(new T.BoxGeometry(w,h,d),mats[key]);m.position.set(x,y,z);m.castShadow=p!==sc;m.receiveShadow=!glow;p.add(m);return m;
}
box(200,.1,500,0x06120f,0,-.2,-200);
box(12,.1,500,0x2b3245,0,-.1,-200);
box(.2,.1,500,0xffc938,-5.8,0,-200,sc,1);box(.2,.1,500,0xffc938,5.8,0,-200,sc,1);
const moving=[];
for(let i=0;i<25;i++)for(const x of[-2,2])moving.push(box(.15,.05,3,0xcfd6e6,x,0,-i*8,sc,1));
for(let i=0;i<20;i++)for(const s of[-1,1]){
 if(i%4)continue; // ağaç yok, yalnızca lambalar
 const g=new T.Group();g.position.set(s*7.4,0,-i*10);sc.add(g);
 box(.16,6,.16,0x3a4050,0,3,0,g);box(1.7,.1,.12,0x3a4050,-s*.8,6,0,g);
 box(.7,.16,.34,0x222630,-s*1.6,5.95,0,g);box(.5,.06,.26,0xfff0cc,-s*1.6,5.84,0,g,1);
 for(const[size,op]of[[1.1,1],[4,.4]]){
  const h=new T.Sprite(new T.SpriteMaterial({map:glow('#ffd9a0',1).map,blending:T.AdditiveBlending,opacity:op,depthWrite:false}));
  h.position.set(-s*1.6,5.8,0);h.scale.set(size,size,1);g.add(h);
 }
 const cone=new T.Mesh(new T.ConeGeometry(2.4,5.8,32,1,true),new T.MeshBasicMaterial({color:0xffc880,transparent:true,opacity:.05,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide}));
 cone.position.set(-s*1.6,2.9,0);g.add(cone);
 const pool=new T.Mesh(new T.PlaneGeometry(7,10),glow('#ffb860',.4));
 pool.rotation.x=-Math.PI/2;pool.position.set(-s*2.4,.03,0);g.add(pool);
 moving.push(g);
}
const glass=new T.MeshPhysicalMaterial({color:0x0a1520,metalness:.6,roughness:.05,clearcoat:1});
const rubber=new T.MeshStandardMaterial({color:0x08090b,roughness:.9});
const chrome=new T.MeshStandardMaterial({color:0xdde3ea,metalness:1,roughness:.18});
function add(g,geo,m,x,y,z){const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;g.add(o);return o}
function side(draw,w,bev){ // yan profili genişlik boyunca kalınlaştır
 const h=new T.Shape();draw(h);
 const geo=new T.ExtrudeGeometry(h,{depth:w,bevelThickness:bev,bevelSize:bev*.6,bevelSegments:5,curveSegments:20});
 geo.translate(0,0,-w/2);geo.rotateY(Math.PI/2);return geo;
}
const bodyGeo=side(h=>{
 h.moveTo(-2.1,.42);h.lineTo(-1.82,.42);h.absarc(-1.32,.42,.5,Math.PI,0,true);
 h.lineTo(.82,.42);h.absarc(1.32,.42,.5,Math.PI,0,true);h.lineTo(2.08,.42);
 h.lineTo(2.2,.66);h.lineTo(1.88,.84);h.quadraticCurveTo(1.4,.98,.85,1.02);
 h.lineTo(-1.7,1.12);h.lineTo(-2.17,1.08);h.lineTo(-2.14,.72);h.lineTo(-2.1,.42);
},1.66,.11);
const glassGeo=side(h=>{h.moveTo(.98,.98);h.quadraticCurveTo(.3,1.55,-.25,1.57);h.quadraticCurveTo(-.9,1.55,-1.85,1.08);h.lineTo(.98,.98)},1.36,.1);
const roofGeo=side(h=>{h.moveTo(.12,1.53);h.quadraticCurveTo(-.3,1.68,-.95,1.48);h.lineTo(.12,1.53)},1.3,.08);
const tyre=new T.CylinderGeometry(.43,.43,.34,32);tyre.rotateZ(Math.PI/2);
const rim=new T.CylinderGeometry(.345,.345,.36,40,1,true);rim.rotateZ(Math.PI/2);
const hub=new T.CylinderGeometry(.08,.08,.39,16);hub.rotateZ(Math.PI/2);
const spoke=new T.BoxGeometry(.37,.66,.035);
const pc=document.createElement('canvas');pc.width=520;pc.height=110;
const px=pc.getContext('2d');px.fillStyle='#f7f8f8';px.fillRect(0,0,520,110);
px.fillStyle='#063a9b';px.fillRect(0,0,56,110);px.fillStyle='#ffd21e';
for(let i=0;i<12;i++){const a=i/12*6.283;px.beginPath();px.arc(28+Math.cos(a)*17,34+Math.sin(a)*17,2.6,0,7);px.fill()}
px.fillStyle='#fff';px.font='bold 34px sans-serif';px.textAlign='center';px.fillText('E',28,96);
px.fillStyle='#0a0a0a';px.font='bold 76px "Arial Narrow",sans-serif';px.fillText('4827 LMK',290,82,430);
px.strokeStyle='#222';px.lineWidth=5;px.strokeRect(2,2,516,106);
const plate=new T.MeshBasicMaterial({map:new T.CanvasTexture(pc)});
function glow(col,op){const c=document.createElement('canvas');c.width=c.height=64;const q=c.getContext('2d'),g=q.createRadialGradient(32,32,0,32,32,32);
 g.addColorStop(0,col);g.addColorStop(1,'#000');q.fillStyle=g;q.fillRect(0,0,64,64);
 return new T.MeshBasicMaterial({map:new T.CanvasTexture(c),transparent:true,opacity:op,blending:T.AdditiveBlending,depthWrite:false})}
const beam=glow('#fff0c0',.3),tail=glow('#ff1020',.55);
// ön cam dibi, tavan önü, tavan arkası, arka cam dibi, yükseklik
const TIP=[null,[.95,.15,-.8,-1.5,1.65],[.95,.25,-1.7,-2.08,1.98],[1,.2,-1.3,-2.05,1.74],[.95,.4,-.35,-.55,1.86],[1.5,.85,.25,.15,2.05]];
const disc=new T.CylinderGeometry(.24,.24,.05,28);disc.rotateZ(Math.PI/2);
const flare=new T.TorusGeometry(.5,.075,10,28,Math.PI);
const caliper=new T.MeshStandardMaterial({color:0xe0101c,roughness:.3,metalness:.4});
function car(c,i){
 const type=i===undefined?0:[1,2,3,4,5,1,2,4][i];
 const g=new T.Group();
 const paint=new T.MeshPhysicalMaterial({color:c,metalness:.75,roughness:.28,clearcoat:1,clearcoatRoughness:.04});
 add(g,bodyGeo,paint,0,0,0);const B=(w,h,d,x,y,z,m=paint)=>add(g,new T.BoxGeometry(w,h,d),m,x,y,z);
 if(!type){add(g,glassGeo,glass,0,0,0);add(g,roofGeo,paint,0,0,0)}
 else{
  const[f,ft,rt,rb,h]=TIP[type];
  add(g,side(p=>{p.moveTo(f,1);p.quadraticCurveTo(f-.3,h-.15,ft,h);p.lineTo(rt,h);p.quadraticCurveTo(rb+.05,h-.15,rb,1.05);p.lineTo(f,1)},1.5,.1),glass,0,0,0);
  B(1.6,.09,ft-rt+.1,0,h+.08,-(ft+rt)/2);
  for(const x of[-.85,.85])B(.05,h-1,.11,x,(h+1)/2,-(ft+rt)/2);
 }
 if(type===2)for(const x of[-.65,.65])B(.07,.08,1.7,x,TIP[2][4]+.18,.72,chrome);
 if(type===4){for(const x of[-.92,.92])B(.12,.36,1.55,x,1.3,1.4);B(1.96,.36,.12,0,1.3,2.18);B(1.7,.04,1.4,0,1.17,1.4,rubber)}
 if(type===5){B(1.96,1.2,2.25,0,1.72,1.08);B(.02,1.05,.02,0,1.7,2.22,rubber);
  for(const x of[-.86,.86])box(.1,.5,.04,0xff1530,x,1.55,2.23,g,1)}
 for(const x of[-.9,.9])for(const z of[-1.32,1.32]){
  const wl=new T.Group();wl.position.set(x,.43,z);g.add(wl);(g.userData.wheels=g.userData.wheels||[]).push(wl);
  add(wl,tyre,rubber,0,0,0);add(wl,rim,chrome,0,0,0);add(wl,hub,chrome,0,0,0);
  for(let i=0;i<5;i++)add(wl,spoke,chrome,0,0,0).rotation.x=i*Math.PI/5;
  add(g,disc,chrome,x*.93,.43,z);add(g,new T.BoxGeometry(.1,.17,.13),caliper,x*1.08,.54,z+.19);
  if(!type){const f=add(g,flare,paint,x*1.08,.43,z);f.rotation.y=Math.PI/2}
 }
 for(const x of[-1.02,1.02])add(g,new T.BoxGeometry(.26,.14,.2),paint,x,1.14,-.75);
 box(1.9,.05,.06,0xff1530,0,.95,2.28,g,1);
 for(const x of[-.82,.82]){box(.28,.1,.07,0xff1530,x,.92,2.28,g,1);if(!type)box(.07,.36,.12,0x0b0e12,x*.8,1.34,2.05,g);box(.07,.16,1.6,0x0b0e12,x*1.2,.45,0,g)}
 if(!type){
  const carbon=new T.MeshPhysicalMaterial({color:0x07080a,metalness:.6,roughness:.35,clearcoat:1});
  B(2.2,.06,.42,0,1.52,2.05,carbon);for(const x of[-1.1,1.1])B(.05,.24,.5,x,1.48,2.05,carbon);
  B(2.15,.07,.45,0,.33,-2.2,carbon);
  for(const x of[-1.02,1.02]){B(.07,.28,.55,x,.72,.55,carbon);for(let n=0;n<3;n++)B(.08,.025,.45,x*1.01,.64+n*.08,.55,chrome)}
  const u=new T.Mesh(new T.PlaneGeometry(3.4,6),glow('#16c8ff',.5));u.rotation.x=-Math.PI/2;u.position.y=.035;g.add(u);
 }
 for(const x of[-.3,0,.3])box(.04,.16,.2,0x2a2f38,x,.42,2.22,g);box(1.9,.18,.2,0x0b0e12,0,.5,2.12,g);
 for(const x of[-.6,.6]){box(.55,.045,.06,0xeaf6ff,x,.73,-2.29,g,1);box(.06,.14,.06,0xeaf6ff,x*1.45,.66,-2.29,g,1);box(.2,.1,.15,0x555b66,x*.8,.45,2.2,g)}
 const seam=new T.LineBasicMaterial({color:0x030305});
 const line=p=>g.add(new T.Line(new T.BufferGeometry().setFromPoints(p.map(q=>new T.Vector3(...q))),seam));
 for(const x of[-1.012,1.012]){
  line([[x,.55,-.78],[x,1.06,-.82],[x,1.08,.95],[x,.55,.85],[x,.55,-.78]]);line([[x,.55,.08],[x,1.07,.08]]);
  for(const z of[-.12,.7])add(g,new T.BoxGeometry(.03,.05,.2),chrome,x,.95,z);
 }
 for(const x of[-.62,.62]){
  line([[x,1.15,-.9],[x,1.1,-1.4],[x,.95,-1.95]]);
  const e=add(g,new T.CylinderGeometry(.09,.09,.16,16,1,true),chrome,x,.42,2.22);e.rotation.x=Math.PI/2;
 }
 line([[-.8,.8,2.262],[.8,.8,2.262]]);
 add(g,new T.PlaneGeometry(.8,.17),plate,0,.67,2.29);
 for(let i=0;i<4;i++)add(g,new T.BoxGeometry(.8,.025,.03),chrome,0,.46+i*.05,-2.3);
 for(const x of[-.6,.6]){const b=add(g,new T.PlaneGeometry(1.5,7),beam,x,.05,-6);b.rotation.x=-Math.PI/2;b.castShadow=false}
 const t=add(g,new T.PlaneGeometry(2.2,3),tail,0,.045,3.6);t.rotation.x=-Math.PI/2;t.castShadow=false;
 sc.add(g);return g;
}
const me=car(0xffc938);
const colors=[0xc9ced6,0x8b1e2d,0x1f5fbf,0x1d5c45,0xf2f2ee,0x23262e,0xd96a1d,0x6b3fa0];
const cars=colors.map(car);
const key={};let on=false,v=0,dist=0,last=0,ended=0,best=0;
try{best=+localStorage.getItem('rekor3d')||0}catch(e){}
const rec=()=>$('r').textContent='Rekor '+best+' m';rec();
function place(c,z){c.position.set((Math.random()*3-1|0)*4,0,z);c.position.x=((Math.random()*3|0)-1)*4}
function reset(){me.position.x=0;v=20;dist=0;cars.forEach((c,i)=>place(c,-40-i*24))}
function step(d){
 v+=(key.u?18:key.d?-35:-3)*d;v=Math.max(12,Math.min(70,v));
 const dir=Math.max(-1,Math.min(1,(key.r?1:0)-(key.l?1:0)+steer));
 me.position.x=Math.max(-4.8,Math.min(4.8,me.position.x+dir*11*d));
 me.rotation.y=-dir*.12;dist+=v*d;
 for(const o of moving){o.position.z+=v*d;if(o.position.z>12)o.position.z-=200}
 for(const c of cars){
  c.position.z+=(v-10)*d;
  if(c.position.z>15)place(c,c.position.z-192);
  if(Math.abs(c.position.z)<3.9&&Math.abs(c.position.x-me.position.x)<1.95)end();
 }
}
var hit=0;
let A,snd;
function audio(){
 if(A){A.resume();return}
 const AC=window.AudioContext||window.webkitAudioContext;if(!AC)return;A=new AC();
 const sr=A.sampleRate,R=Math.random,out=A.createDynamicsCompressor();out.connect(A.destination);
 function buf(sec,fill){const b=A.createBuffer(1,sr*sec,sr);fill(b.getChannelData(0));return b}
 const white=buf(2,d=>{for(let i=0;i<d.length;i++)d[i]=R()*2-1});
 // yağmur: pembe gürültülü sağanak + tavana vuran tok, tonsuz damlalar
 const rainB=buf(8,d=>{let a=0,b=0,c=0;
  for(let i=0;i<d.length;i++){const w=R()*2-1;a=.99765*a+w*.099;b=.963*b+w*.2965;c=.57*c+w*1.0527;d[i]=(a+b+c+w*.185)*.07}
  for(let n=0;n<5200;n++){const at=R()*d.length|0,amp=R()**5*.55,len=sr*(.004+R()*.012),k=.12+R()*.3;let lp=0;
   for(let i=0;i<len;i++){lp+=(R()*2-1-lp)*k;d[(at+i)%d.length]+=lp*amp*Math.exp(-i/len*6)}}});
 // motor: V8 benzeri düzensiz ateşleme vuruşları (taban 40 Hz)
 const engB=buf(1,d=>{const per=sr/40,str=[1,.7,.9,.6,.95,.75,.85,.65];
  for(let n=0;n<40;n++){const at=n*per|0,k=str[n%8];
   for(let i=0;i<per*2;i++){const t=i/sr;d[(at+i)%d.length]+=k*Math.exp(-t*75)*(Math.sin(t*6.283*85)+.5*Math.sin(t*6.283*170)+(R()-.5)*.6)*.4}}});
 function gain(v,to){const g=A.createGain();g.gain.value=v;g.connect(to||out);return g}
 function filt(type,f,to,q){const n=A.createBiquadFilter();n.type=type;n.frequency.value=f;if(q)n.Q.value=q;n.connect(to);return n}
 function play(b,to){const n=A.createBufferSource();n.buffer=b;n.loop=true;n.connect(to);n.start();return n}
 function noise(type,f,v,q){const g=gain(v);play(white,filt(type,f,g,q));return g}
 play(rainB,filt('highpass',180,filt('lowpass',6500,gain(.6))));
 const eg=gain(0),lp=filt('lowpass',600,eg),sh=A.createWaveShaper();
 sh.curve=Float32Array.from({length:257},(_,i)=>Math.tanh((i/128-1)*2.5));sh.connect(lp);
 const eng=play(engB,sh);
 snd={eg,lp,eng,road:noise('bandpass',900,0,.6),brake:noise('bandpass',3100,0,18),noise};
}
function sound(run){
 if(!snd)return;const t=A.currentTime,gas=run&&key.u,br=run&&key.d&&v>13;
 const gear=Math.min(4,(v-12)/12|0),rpm=1+((v-12)-gear*12)/12*1.1+gear*.16+(gas?.12:0);
 snd.eng.playbackRate.setTargetAtTime(run?rpm:.75,t,.09);
 snd.eg.gain.setTargetAtTime(run?(gas?.55:.28):0,t,.12);
 snd.lp.frequency.setTargetAtTime(gas?2200:700,t,.12);
 snd.road.gain.setTargetAtTime(run?v/70*.16+(br?.2:0):0,t,.1);
 snd.brake.gain.setTargetAtTime(br?.5:0,t,.08);
}
function boom(){
 if(!snd)return;
 for(const[type,f,v,len]of[['lowpass',300,.9,.9],['highpass',3500,.4,.5]]){const g=snd.noise(type,f,v);g.gain.setTargetAtTime(0,A.currentTime,len/3)}
}
function crash(){
 boom();
 hit=1;$('hud').hidden=true;try{navigator.vibrate([200,60,300])}catch(e){}
 const c=$('crack'),w=c.width=$('g').clientWidth*2,h=c.height=$('g').clientHeight*2,q=c.getContext('2d'),R=Math.random;
 c.hidden=false;
 const cx=w*(.3+R()*.4),cy=h*(.28+R()*.2),L=Math.hypot(w,h),n=18,rays=[];
 for(let i=0;i<n;i++){
  let a=(i+R()*.7)/n*6.283,x=cx,y=cy,d=0;const pts=[[x,y]];
  while(d<L){const step=25+R()*90;a+=(R()-.5)*.35;x+=Math.cos(a)*step;y+=Math.sin(a)*step;d+=step;pts.push([x,y])}
  rays.push(pts);
 }
 function line(p,wd){for(const[o,col,k]of[[3,'rgba(0,0,0,.6)',1.4],[0,'rgba(235,245,255,.9)',1]]){
  q.strokeStyle=col;q.lineWidth=wd*k;q.beginPath();p.forEach((v,i)=>q[i?'lineTo':'moveTo'](v[0]+o,v[1]+o));q.stroke()}}
 rays.forEach((p,i)=>{
  line(p,2+R()*3);
  const nx=rays[(i+1)%n];
  for(const j of[1,2,4,6])if(p[j]&&nx[j]&&R()<.8){
   line([p[j],nx[j]],1+R()*2);
   if(R()<.35){q.fillStyle=`rgba(210,230,255,${R()*.18})`;q.beginPath();q.moveTo(...p[j]);q.lineTo(...nx[j]);q.lineTo(...p[j-1]);q.fill()}
  }
 });
 for(let i=0;i<260;i++){const a=R()*7,d=R()**2*w*.16;q.fillStyle=`rgba(255,255,255,${R()*.8})`;q.fillRect(cx+Math.cos(a)*d,cy+Math.sin(a)*d,2+R()*5,1+R()*4)}
}
function end(){
 if(!on)return;
 on=false;ended=performance.now();
 if(dist>best){best=dist|0;try{localStorage.setItem('rekor3d',best)}catch(e){}}
 rec();crash();$('h').hidden=$('p').hidden=true;
 $('go').textContent='Tekrar sür';$('menu').hidden=false;
}
function loop(now){
 const d=Math.min((now-last)/1000,.04);last=now;
 if(on){step(d);$('s').textContent=(dist|0)+' m';$('k').textContent=(v*3.6|0)+' km/sa'}
 cam.position.set(me.position.x*.75,3.3,7.4);cam.lookAt(me.position.x*.8,1,-8);
 fx(on?d:0,d);comp?comp.render():ren.render(sc,cam);requestAnimationFrame(loop);
}
function size(){
 const w=$('g').clientWidth,h=$('g').clientHeight;
 ren.setSize(w,h);if(window.comp)comp.setSize(w,h);cam.aspect=w/h;cam.fov=w<h?78:60;cam.updateProjectionMatrix();
}
addEventListener('resize',size);size();
$('go').onclick=()=>{if(performance.now()-ended<500)return;reset();on=true;$('menu').hidden=true;$('crack').hidden=true;$('hud').hidden=false;hit=0;audio();$('go').blur()};
const map={arrowleft:'l',a:'l',arrowright:'r',d:'r',arrowup:'u',w:'u',arrowdown:'d',s:'d'};
for(const[ev,val]of[['keydown',true],['keyup',false]])addEventListener(ev,e=>{const k=map[e.key.toLowerCase()];if(k){key[k]=val;e.preventDefault()}});
var steer=0;
const wh=$('wheel');let from=null,turn=0;
const ang=e=>{const b=wh.getBoundingClientRect();return Math.atan2(e.clientY-b.top-b.height/2,e.clientX-b.left-b.width/2)*180/Math.PI};
const show=()=>{wh.style.transform=`rotate(${turn}deg)`;steer=turn/90};
wh.onpointerdown=e=>{from=ang(e);wh.setPointerCapture(e.pointerId)};
wh.onpointermove=e=>{if(from===null)return;const a=ang(e);turn=Math.max(-120,Math.min(120,turn+(a-from+540)%360-180));from=a;show()};
wh.onpointerup=wh.onpointercancel=()=>{from=null;turn=0;show()};
for(const b of document.querySelectorAll('[data-k]')){
 b.onpointerdown=()=>key[b.dataset.k]=true;
 b.onpointerup=b.onpointercancel=b.onpointerleave=()=>key[b.dataset.k]=false;
 b.oncontextmenu=e=>e.preventDefault();
}
// normal map: pürüzlü asfalt
const nc=document.createElement('canvas');nc.width=nc.height=64;
const nx=nc.getContext('2d');
for(let i=0;i<64;i+=2)for(let j=0;j<64;j+=2){nx.fillStyle=`rgb(${90+Math.random()*76|0},${90+Math.random()*76|0},255)`;nx.fillRect(i,j,2,2)}
const nm=new T.CanvasTexture(nc);nm.wrapS=nm.wrapT=T.RepeatWrapping;nm.repeat.set(4,160);
mats[0x2b3245].normalMap=nm;mats[0x2b3245].roughness=.16;mats[0x2b3245].metalness=.65;
// displacement: engebeli tepeler
const land=[];
for(const s of[-1,1]){
 const g=new T.PlaneGeometry(50,280,25,140);g.rotateX(-Math.PI/2);
 const p=g.attributes.position;
 for(let i=0;i<p.count;i++){
  const out=Math.max(0,p.getX(i)*s+12),z=p.getZ(i)*Math.PI/20;
  p.setY(i,out*.14*(1.3+Math.sin(z+p.getX(i)*.3)+.5*Math.sin(z*3)));
 }
 g.computeVertexNormals();
 const m=new T.Mesh(g,new T.MeshStandardMaterial({color:0x07140f,roughness:1}));
 m.position.set(s*39,-.1,-100);m.receiveShadow=true;sc.add(m);land.push(m);
}
// aerial perspective: uzaklaştıkça soluklaşan dağlar
[[0x0a0e22,-190],[0x10162e,-215],[0x161d3a,-240]].forEach(([c,z],k)=>{
 for(let x=-150;x<=150;x+=38){
  const h=14+k*8+Math.random()*10;
  const m=new T.Mesh(new T.ConeGeometry(30,h,7),new T.MeshBasicMaterial({color:c,fog:false}));
  m.position.set(x+k*13,Math.abs(x)<30?h/6-3:h/2-2,z);sc.add(m);
 }
});
// atmosferik saçılma: güneş ve halesi
const mc=document.createElement('canvas');mc.width=mc.height=256;
const q=mc.getContext('2d');q.beginPath();q.arc(128,128,126,0,7);q.clip();
q.fillStyle='#d9dde6';q.fillRect(0,0,256,256);
function blot(x,y,r,c){const g=q.createRadialGradient(x,y,0,x,y,r);g.addColorStop(0,c);g.addColorStop(.7,c);g.addColorStop(1,'rgba(0,0,0,0)');q.fillStyle=g;q.beginPath();q.arc(x,y,r,0,7);q.fill()}
for(const[x,y,r]of[[90,80,48],[140,70,30],[165,115,36],[75,140,30],[120,120,26],[185,160,20]])blot(x,y,r,'rgba(100,108,128,.45)');
for(let i=0;i<220;i++){const x=Math.random()*256,y=Math.random()*256,r=1+Math.random()**4*13;blot(x+1,y+1,r,'rgba(255,255,255,.25)');blot(x,y,r*.75,'rgba(90,96,112,.3)')}
blot(110,205,6,'#fff');
const sh=q.createRadialGradient(95,95,40,128,128,135);sh.addColorStop(0,'rgba(0,0,0,0)');sh.addColorStop(1,'rgba(10,14,35,.6)');q.fillStyle=sh;q.fillRect(0,0,256,256);
const moon=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(mc),color:0xd5d8e0,fog:false}));
moon.position.set(32,55,-260);moon.scale.set(22,22,1);sc.add(moon);
const halo=new T.Sprite(new T.SpriteMaterial({map:glow('#4a5f99',1).map,blending:T.AdditiveBlending,fog:false,depthWrite:false}));
halo.position.set(32,55,-261);halo.scale.set(85,85,1);sc.add(halo);
// ambient occlusion: araçların altında yumuşak temas gölgesi
const ac=document.createElement('canvas');ac.width=ac.height=64;
const ax=ac.getContext('2d'),ag=ax.createRadialGradient(32,32,8,32,32,32);
ag.addColorStop(0,'rgba(0,0,0,.8)');ag.addColorStop(1,'rgba(0,0,0,0)');ax.fillStyle=ag;ax.fillRect(0,0,64,64);
const am=new T.MeshBasicMaterial({map:new T.CanvasTexture(ac),transparent:true,depthWrite:false});
for(const c of[me,...cars]){const m=new T.Mesh(new T.PlaneGeometry(3.6,5.6),am);m.rotation.x=-Math.PI/2;m.position.y=.04;c.add(m)}
// metalik boya: yansıtacak bir stüdyo/gökyüzü ortamı
const ec=document.createElement('canvas');ec.width=256;ec.height=128;
const ex=ec.getContext('2d'),eg=ex.createLinearGradient(0,0,0,128);
eg.addColorStop(0,'#0a1030');eg.addColorStop(.48,'#46358a');eg.addColorStop(.52,'#20262e');eg.addColorStop(1,'#05080c');
ex.fillStyle=eg;ex.fillRect(0,0,256,128);
ex.fillStyle='#fff';for(const x of[20,90,160,220])ex.fillRect(x,22,22,12);
const et=new T.CanvasTexture(ec);et.mapping=T.EquirectangularReflectionMapping;
const env=new T.PMREMGenerator(ren).fromEquirectangular(et).texture;
sc.environment=env;
// particle system: kar ve egzoz
function points(n,color,size,init){
 const a=new Float32Array(n*3);for(let i=0;i<n;i++)a.set(init(),i*3);
 const g=new T.BufferGeometry();g.setAttribute('position',new T.BufferAttribute(a,3));
 const p=new T.Points(g,new T.PointsMaterial({color,size,transparent:true,opacity:.75,depthWrite:false}));
 p.frustumCulled=false;sc.add(p);return p;
}
const R=Math.random;
const N=1400,rp=new Float32Array(N*6);
function drop(i,y){const x=R()*36-18,z=R()*-55+8;rp.set([x,y,z,x-.03,y-.7,z+.1],i*6)}
for(let i=0;i<N;i++)drop(i,R()*14);
const rg=new T.BufferGeometry();rg.setAttribute('position',new T.BufferAttribute(rp,3));
const rain=new T.LineSegments(rg,new T.LineBasicMaterial({color:0x9fc4ff,transparent:true,opacity:.45}));rain.frustumCulled=false;sc.add(rain);
for(const x of[-2,3]){const l=new T.SpotLight(0xfff0d0,1.6,45,.4,.6);l.position.set(x/5,1,-2);l.target.position.set(x,0,-20);me.add(l,l.target)}
const pipe=()=>[me.position.x+.6,.5,2.1];
const smoke=points(80,0x99a0aa,.28,()=>[.6,.5,2.1+R()*3]);
function fx(run,d){
 const e=smoke.geometry.attributes.position;
 for(let i=0;i<N;i++){const y=rp[i*6+1]-22*d;if(y<.7)drop(i,14);else{rp[i*6+1]=y;rp[i*6+4]=y-.7}}
 rg.attributes.position.needsUpdate=true;wet(d,run);sound(run);if(gp){const U=gp.uniforms;U.t.value+=d;U.s.value=run?(v-20)/50:0;U.k.value=hit;
  if(R()<d*.12)U.z.value=1;U.z.value*=Math.exp(-d*9)}
 if(hit>.02){const j=hit>.55?(hit-.55)*1.6:0;cam.position.x+=(R()-.5)*j;cam.position.y+=(R()-.5)*j;hit=Math.max(.5,hit-d*.6)}
 for(let i=0;i<e.count;i++){
  if(e.getZ(i)>5||R()<.03)e.setXYZ(i,...pipe());
  else e.setXYZ(i,e.getX(i)+(R()-.5)*.08,e.getY(i)+d,e.getZ(i)+6*d);
 }
 e.needsUpdate=true;
 nm.offset.y=(nm.offset.y+v*run*160/500)%1;
 for(const m of land){m.position.z+=v*run;if(m.position.z>-60)m.position.z-=40}
}
// asfaltta halkalar ve sıçramalar, arabada su damlaları
const rings=[],ringGeo=new T.RingGeometry(.8,1,20);ringGeo.rotateX(-Math.PI/2);
for(let i=0;i<110;i++){const m=new T.Mesh(ringGeo,new T.MeshBasicMaterial({color:0xbcd4ff,transparent:true,depthWrite:false,blending:T.AdditiveBlending}));
 m.userData.a=R();m.position.set(R()*11.4-5.7,.02,R()*-40+8);sc.add(m);rings.push(m)}
me.updateMatrixWorld(true);
const ray=new T.Raycaster(),down=new T.Vector3(0,-1,0),solid=me.children.filter(o=>o.isMesh&&!o.material.transparent),hits=[];
for(let i=0;i<900&&hits.length<420;i++){
 ray.set(new T.Vector3(R()*2-1+me.position.x,5,R()*4.5-2.25),down);
 const h=ray.intersectObjects(solid)[0];if(h)hits.push(me.worldToLocal(h.point.clone()));
}
const beads=new T.InstancedMesh(new T.SphereGeometry(1,8,6),new T.MeshPhysicalMaterial({color:0xcfe4ff,metalness:.2,roughness:0,transparent:true,opacity:.65,clearcoat:1,envMap:env,envMapIntensity:2.5}),hits.length);
const dm=new T.Object3D(),size0=hits.map(()=>.008+R()**3*.028);
function bead(i){const p=hits[i],k=size0[i];dm.position.copy(p);dm.scale.set(k,k*.55,k*1.25);dm.updateMatrix();beads.setMatrixAt(i,dm.matrix)}
hits.forEach((p,i)=>bead(i));me.add(beads);
const M=260,sp=new Float32Array(M*3),vel=[];
const spl=new T.Points(new T.BufferGeometry().setAttribute('position',new T.BufferAttribute(sp,3)),new T.PointsMaterial({color:0xd5e6ff,size:.045,transparent:true,opacity:.85,depthWrite:false}));
spl.frustumCulled=false;sc.add(spl);
function born(i){
 const car=i<M*.55&&hits.length,p=car?hits[R()*hits.length|0]:null;
 sp.set(car?[p.x+me.position.x,p.y,p.z]:[R()*11-5.5,.05,R()*-30+8],i*3);
 vel[i]=[(R()-.5)*1.2,.6+R()*1.4,(R()-.5)*1.2+(car?1:0),R()*.25];
}
for(let i=0;i<M;i++)born(i);
function wet(d,run){
 for(const c of[me,...cars])for(const w of c.userData.wheels)w.rotation.x-=v*run/.43;
 for(const m of rings){const u=m.userData;u.a+=d*2.4;
  if(u.a>1){u.a=0;m.position.set(R()*11.4-5.7,.02,R()*-40+8)}
  m.position.z+=v*run;m.scale.setScalar(.03+u.a*.3);m.material.opacity=(1-u.a)*.5}
 for(let i=0;i<M;i++){const q=vel[i];q[3]-=d;q[1]-=9*d;
  sp[i*3]+=q[0]*d;sp[i*3+1]+=q[1]*d;sp[i*3+2]+=q[2]*d;if(q[3]<0)born(i)}
 spl.geometry.attributes.position.needsUpdate=true;
 // bazı damlalar hızla geriye akar
 for(let i=0;i<hits.length;i+=6){const p=hits[i];ray.set(new T.Vector3(p.x+me.position.x,5,p.z+(run?v*d*.03:d*.08)),down);
  if(i%36===(Math.random()*36|0)){const h=ray.intersectObjects(solid)[0];
   if(h&&h.point.z<2.1)p.copy(me.worldToLocal(h.point));else p.z=-1.8+R();bead(i)}}
 beads.instanceMatrix.needsUpdate=true;
}
// bloom ve color grading
var comp,gp;
if(T.EffectComposer&&T.UnrealBloomPass){
 comp=new T.EffectComposer(ren);
 comp.addPass(new T.RenderPass(sc,cam));
 comp.addPass(new T.UnrealBloomPass(new T.Vector2(512,512),.9,.55,.7));
 comp.addPass(gp=new T.ShaderPass({uniforms:{tDiffuse:{value:null},t:{value:0},s:{value:0},k:{value:0},z:{value:0}},
  vertexShader:'varying vec2 u;void main(){u=uv;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
  fragmentShader:`uniform sampler2D tDiffuse;uniform float t,s,k,z;varying vec2 u;
  float h(vec2 p){return fract(sin(dot(p,vec2(12.9,78.2)))*43758.5);}
  vec2 drops(vec2 g,float sp,float th){
   vec2 q=u*g;q.y+=t*sp*(.5+h(vec2(floor(q.x),3.)));
   vec2 id=floor(q),f=fract(q)-.5;f.x+=(h(id)-.5)*.5;
   float m=step(th,h(id+7.))*smoothstep(.2,.05,length(f*vec2(1.,.8)));
   float tr=step(th,h(id+7.))*smoothstep(.05,.0,abs(f.x))*step(0.,f.y)*(1.-2.*f.y);
   return f*(m+tr*.4);
  }
  void main(){
   vec2 d=drops(vec2(9.,13.),.3,.82)+drops(vec2(22.,30.),.08,.9);
   vec2 w=u-d*.09,c2=w-vec2(.5,.56);
   vec3 c=vec3(0.);
   for(int i=0;i<10;i++){
    float a=float(i)/10.*(s*.09+k*.12)*smoothstep(.1,.6,length(c2));
    vec2 p=w-c2*a,o=c2*(.006+k*.04);
    c+=vec3(texture2D(tDiffuse,p+o).r,texture2D(tDiffuse,p).g,texture2D(tDiffuse,p-o).b);
   }
   c/=10.;
   float l=dot(c,vec3(.3,.6,.1));
   c*=mix(vec3(.75,.93,1.35),vec3(1.18,1.,.9),smoothstep(.1,.8,l));
   c=mix(c,c*c*(3.-2.*c),.3);
   c+=length(d)*.25+z*vec3(.35,.42,.6)*(.4+u.y);
   c=mix(c,vec3(l*.9,l*.25,l*.25),k*.8);
   c+=(h(u*900.+fract(t))-.5)*.035;
   c*=1.-.9*dot(u-.5,u-.5);
   gl_FragColor=vec4(c,1.);}`}));
 size();
}
reset();requestAnimationFrame(loop);
</script>
</body>
</html>
