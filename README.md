<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Taş & Tahta · Satranç</title>
<style>
:root{--lt:#f0d9b5;--dk:#b58863;--pw:#fff6e0;--pb:#2b2320;--ac:#e8b04a;--bs:min(94vw,66vh,620px);--s:calc(var(--bs)/8)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none}
html,body{margin:0;min-height:100%;background:radial-gradient(ellipse at 50% 0,#2a2236,#120f18 70%) fixed;color:#efe7d6;font-family:Georgia,"Palatino Linotype",serif}
main{display:flex;flex-direction:column;align-items:center;gap:12px;padding:14px 10px calc(18px + env(safe-area-inset-bottom))}
h1{margin:0;font-weight:400;font-style:italic;font-size:clamp(26px,6vw,38px);color:var(--ac)}
#st{min-height:26px;font-size:18px;color:#cfc6e0}
#bd{width:var(--bs);height:var(--bs);display:grid;grid-template-columns:repeat(8,1fr);border:10px solid color-mix(in srgb,var(--dk) 50%,#000);border-radius:10px;box-sizing:content-box;box-shadow:0 18px 50px #000a,inset 0 0 0 1px #0004;overflow:hidden}
.sq{position:relative;display:flex;align-items:center;justify-content:center;background-color:var(--lt)}
.dk{background-color:var(--dk)}
.lm{background-image:linear-gradient(#ffd24666,#ffd24666)}
.sel{background-image:linear-gradient(#5ac8ff88,#5ac8ff88)}
.chk{background-image:radial-gradient(circle,#ff2a2aee,#ff2a2a00 72%)}
.mv::after,.cap::after{content:"";position:absolute;border-radius:50%;z-index:2;pointer-events:none}
.mv::after{width:28%;height:28%;background:#14141450}
.cap::after{inset:5%;border:calc(var(--s)*.08) solid #14141450}
.pc{position:relative;z-index:1;font-size:calc(var(--s)*.8);line-height:1;cursor:pointer;font-family:"Segoe UI Symbol","Noto Sans Symbols2","Apple Symbols",serif}
.pw{color:var(--pw);text-shadow:1px 0 #000d,-1px 0 #000d,0 1px #000d,0 -1px #000d,0 3px 5px #0007}
.pb{color:var(--pb);text-shadow:1px 0 #fff8,-1px 0 #fff8,0 1px #fff8,0 -1px #fff8,0 3px 5px #0007}
.land{animation:pop .22s ease-out}
@keyframes pop{from{transform:scale(.78)}to{transform:none}}
@media (prefers-reduced-motion:reduce){.land{animation:none}}
.rk,.fl{position:absolute;font:600 calc(var(--s)*.19)/1 sans-serif;font-style:normal;opacity:.8}
.rk{top:3px;left:4px}.fl{bottom:3px;right:4px}
.lt .rk,.lt .fl{color:var(--dk)}.dk .rk,.dk .fl{color:var(--lt)}
.bar{width:var(--bs);display:flex;flex-wrap:wrap;gap:10px 18px;align-items:center;justify-content:center}
.grp{display:flex;align-items:center;gap:7px;font-size:14px;color:#b9b0cc}
button{font:inherit;color:inherit}
.sw{width:30px;height:30px;border-radius:50%;border:2px solid #fff3;cursor:pointer;padding:0}
.sw.on{border-color:var(--ac);box-shadow:0 0 0 2px #120f18,0 0 0 4px var(--ac)}
.b{padding:8px 18px;border-radius:30px;border:1.5px solid var(--ac);background:transparent;color:var(--ac);font-size:16px;cursor:pointer}
.b:hover,.b:focus-visible,.b.on{background:var(--ac);color:#1c1424;outline:none}
.ov{position:fixed;inset:0;z-index:9;display:flex;align-items:center;justify-content:center;background:#0b0810d9;padding:16px;overflow:auto}
.ov.hide{display:none}
.card{width:min(440px,100%);background:#1d1727;border:1px solid #ffffff1f;border-radius:18px;padding:24px 22px;display:flex;flex-direction:column;gap:16px;align-items:center;text-align:center;box-shadow:0 20px 60px #000a}
.card h2{margin:0;font-weight:400;font-style:italic;font-size:32px;color:var(--ac)}
.card p{margin:0;color:#b9b0cc}
.row{display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
.lab{font-size:14px;color:#9e95b4;margin-bottom:6px}
.pr{font-size:50px;background:#2a2236;border:1.5px solid #fff2;border-radius:12px;width:66px;height:66px;cursor:pointer;line-height:1;color:var(--pw);text-shadow:1px 0 #000,-1px 0 #000,0 1px #000,0 -1px #000}
</style>
</head>
<body>
<main>
  <h1>Taş &amp; Tahta</h1>
  <div id="st"></div>
  <div id="bd"></div>
  <div class="bar">
    <button class="b" id="undo">Geri Al</button>
    <button class="b" id="newg">Yeni Oyun</button>
    <div class="grp">Tahta <span class="row" id="th2"></span></div>
    <div class="grp">Taşlar <span class="row" id="pc2"></span></div>
  </div>
</main>

<div class="ov" id="setup"><div class="card">
  <h2>Botla Satranç</h2>
  <p>Rengini, zorluğu ve tahtanın görünümünü seç.</p>
  <div><div class="lab">Oynadığın taraf</div><div class="row" id="sideRow"></div></div>
  <div><div class="lab">Bot seviyesi</div><div class="row" id="lvlRow"></div></div>
  <div><div class="lab">Tahta rengi</div><div class="row" id="th1"></div></div>
  <div><div class="lab">Taş renkleri</div><div class="row" id="pc1"></div></div>
  <button class="b" id="start" style="font-size:20px;padding:11px 40px">Oyuna Başla</button>
</div></div>

<div class="ov hide" id="promo"><div class="card"><p>Piyonu hangi taşa dönüştürelim?</p><div class="row" id="promoRow"></div></div></div>
<div class="ov hide" id="end"><div class="card"><h2 id="et"></h2><p id="ep"></p>
  <div class="row"><button class="b" id="e1">Yeni Oyun</button><button class="b" id="e2">Tahtaya Bak</button></div></div></div>

<script>
/* ===== Temel ===== */
const $=s=>document.querySelector(s);
const GL={K:'♚',Q:'♛',R:'♜',B:'♝',N:'♞',P:'♟'},VAL={P:100,N:320,B:330,R:500,Q:900,K:0};
const KN=[[1,2],[2,1],[-1,2],[-2,1],[1,-2],[2,-1],[-1,-2],[-2,-1]],KG=[[1,0],[-1,0],[0,1],[0,-1],[1,1],[1,-1],[-1,1],[-1,-1]],BD=[[1,1],[1,-1],[-1,1],[-1,-1]],RD=[[1,0],[-1,0],[0,1],[0,-1]];
const ok=(r,f)=>r>=0&&r<8&&f>=0&&f<8;
const init=()=>({b:[...'rnbqkbnr',...Array(8).fill('p'),...Array(32).fill(''),...Array(8).fill('P'),...'RNBQKBNR'],t:'w',c:'KQkq',ep:-1,hm:0});

/* ===== Kural motoru ===== */
function attacked(b,sq,by){
  const r=sq>>3,f=sq&7,w=by==='w',pr=r+(w?1:-1);
  if(pr>=0&&pr<8)for(const d of[-1,1])if(ok(pr,f+d)&&b[pr*8+f+d]===(w?'P':'p'))return true;
  for(const[a,c]of KN)if(ok(r+a,f+c)&&b[(r+a)*8+f+c]===(w?'N':'n'))return true;
  for(const[a,c]of KG)if(ok(r+a,f+c)&&b[(r+a)*8+f+c]===(w?'K':'k'))return true;
  for(const ds of[BD,RD])for(const[a,c]of ds){let nr=r+a,nf=f+c;
    while(ok(nr,nf)){const p=b[nr*8+nf];if(p){const u=p.toUpperCase();if((p<'a')===w&&(u==='Q'||u===(ds===BD?'B':'R')))return true;break}nr+=a;nf+=c}}
  return false;
}
function pseudo(s){
  const m=[],b=s.b,w=s.t==='w',opp=p=>p&&(p<'a')!==w,add=(f,t,x)=>m.push({f,t,...x});
  for(let i=0;i<64;i++){const p=b[i];if(!p||(p<'a')!==w)continue;const u=p.toUpperCase(),r=i>>3,f=i&7;
    if(u==='P'){const dr=w?-1:1,nr=r+dr,pro=nr===(w?0:7);
      const ad=(t,x)=>{if(pro)for(const q of'qrbn')add(i,t,{...x,p:q});else add(i,t,x)};
      if(!b[nr*8+f]){ad(nr*8+f);if(r===(w?6:1)&&!b[(nr+dr)*8+f])add(i,(nr+dr)*8+f,{dbl:1})}
      for(const d of[-1,1]){if(!ok(nr,f+d))continue;const t=nr*8+f+d;if(opp(b[t]))ad(t);else if(t===s.ep)add(i,t,{ep:1})}
    }else if(u==='N'||u==='K'){
      for(const[a,c]of(u==='N'?KN:KG)){if(!ok(r+a,f+c))continue;const t=(r+a)*8+f+c;if(!b[t]||opp(b[t]))add(i,t)}
      if(u==='K'&&i===(w?60:4)){const en=w?'b':'w',row=w?56:0,R=w?'R':'r';
        if(s.c.includes(w?'K':'k')&&!b[row+5]&&!b[row+6]&&b[row+7]===R&&!attacked(b,i,en)&&!attacked(b,row+5,en)&&!attacked(b,row+6,en))add(i,row+6,{cs:1});
        if(s.c.includes(w?'Q':'q')&&!b[row+3]&&!b[row+2]&&!b[row+1]&&b[row]===R&&!attacked(b,i,en)&&!attacked(b,row+3,en)&&!attacked(b,row+2,en))add(i,row+2,{cs:2})}
    }else for(const[a,c]of(u==='B'?BD:u==='R'?RD:KG)){let nr=r+a,nf=f+c;
      while(ok(nr,nf)){const t=nr*8+nf;if(!b[t])add(i,t);else{if(opp(b[t]))add(i,t);break}nr+=a;nf+=c}}
  }
  return m;
}
function make(s,m){
  const b=s.b.slice(),p=b[m.f],w=p<'a',cap=b[m.t];let c=s.c,ep=-1;
  b[m.t]=m.p?(w?m.p.toUpperCase():m.p):p;b[m.f]='';
  if(m.ep)b[m.t+(w?8:-8)]='';
  if(m.cs){const row=m.f&56;if(m.cs===1){b[row+5]=b[row+7];b[row+7]=''}else{b[row+3]=b[row];b[row]=''}}
  if(m.dbl)ep=(m.f+m.t)/2;
  for(const q of[m.f,m.t]){if(q===60)c=c.replace(/[KQ]/g,'');if(q===4)c=c.replace(/[kq]/g,'');if(q===63)c=c.replace('K','');if(q===56)c=c.replace('Q','');if(q===7)c=c.replace('k','');if(q===0)c=c.replace('q','')}
  return{b,t:w?'b':'w',c,ep,hm:(p.toUpperCase()==='P'||cap||m.ep)?0:s.hm+1};
}
const inCheck=s=>attacked(s.b,s.b.indexOf(s.t==='w'?'K':'k'),s.t==='w'?'b':'w');
const legal=s=>pseudo(s).filter(m=>{const n=make(s,m);return !attacked(n.b,n.b.indexOf(s.t==='w'?'K':'k'),s.t==='w'?'b':'w')});

/* ===== Yapay zekâ ===== */
function evalS(s){
  let v=0,np=0,kw=0,kb=0;const b=s.b;
  for(let i=0;i<64;i++){const p=b[i];if(!p)continue;const u=p.toUpperCase(),w=p<'a',r=i>>3,f=i&7,c=3.5-Math.max(Math.abs(f-3.5),Math.abs(r-3.5));
    if(u==='K'){w?kw=i:kb=i;continue}
    let x=VAL[u];if(u!=='P')np+=VAL[u];
    if(u==='N')x+=12*c;else if(u==='B')x+=6*c;else if(u==='Q')x+=2*c;else if(u==='P')x+=(w?6-r:r-1)*7+3*c;else if(u==='R'&&r===(w?1:6))x+=15;
    v+=w?x:-x}
  for(const[i,w]of[[kw,1],[kb,0]]){const r=i>>3,f=i&7,c=3.5-Math.max(Math.abs(f-3.5),Math.abs(r-3.5));
    const x=np<2600?10*c:(r===(w?7:0)?(f<3||f>5?25:0):-25);v+=w?x:-x}
  return v;
}
const order=(s,ms)=>ms.map(m=>[(s.b[m.t]?VAL[s.b[m.t].toUpperCase()]*10-VAL[s.b[m.f].toUpperCase()]:0)+(m.p?800:0),m]).sort((a,b)=>b[0]-a[0]).map(a=>a[1]);
function qs(s,a,b,d){
  const e=evalS(s)*(s.t==='w'?1:-1);if(d===0||e>=b)return e;if(e>a)a=e;
  for(const m of order(s,legal(s).filter(m=>s.b[m.t]||m.ep||m.p))){const sc=-qs(make(s,m),-b,-a,d-1);if(sc>=b)return sc;if(sc>a)a=sc}
  return a;
}
function search(s,d,a,b){
  if(s.hm>=100)return 0;if(d===0)return qs(s,a,b,2);
  const ms=legal(s);if(!ms.length)return inCheck(s)?-30000-d:0;
  for(const m of order(s,ms)){const sc=-search(make(s,m),d-1,-b,-a);if(sc>=b)return sc;if(sc>a)a=sc}
  return a;
}
function best(s,lv){
  const depth=[1,2,3][lv],noise=[90,18,6][lv];let bm=null,bt=-1e9;
  for(const m of order(s,legal(s))){
    const sc=-search(make(s,m),depth-1,-1e9,-(bt-noise*2)),tot=sc+Math.random()*noise;
    if(tot>bt){bt=tot;bm=m}}
  return bm;
}

/* ===== Görünüm ayarları ===== */
const TH=[['Ahşap','#f0d9b5','#b58863'],['Zümrüt','#eeeed2','#769656'],['Okyanus','#dee3e6','#8ca2ad'],['Gece','#a8b0d4','#505a8a'],['Gül','#f6dfe0','#c98b9b']];
const PC=[['Fildişi / Abanoz','#fff6e0','#2b2320'],['Altın / Lacivert','#ffd35a','#1f2f5a'],['Mercan / Turkuaz','#ff9a88','#17707f'],['Gümüş / Bordo','#e4e8ee','#6b1f33']];
let th=0,pc=0,side='w',lvl=1;
function theme(){const r=document.documentElement.style;r.setProperty('--lt',TH[th][1]);r.setProperty('--dk',TH[th][2]);r.setProperty('--pw',PC[pc][1]);r.setProperty('--pb',PC[pc][2]);
  document.querySelectorAll('.sw').forEach(b=>b.classList.toggle('on',+b.dataset.i===(b.dataset.k==='th'?th:pc)))}
function sws(el,k,list,bg){list.forEach((t,i)=>{const b=document.createElement('button');b.className='sw';b.title=t[0];b.setAttribute('aria-label',t[0]);b.dataset.k=k;b.dataset.i=i;b.style.background=bg(t);
  b.onclick=()=>{k==='th'?th=i:pc=i;theme()};$(el).appendChild(b)})}
const bgT=t=>`linear-gradient(135deg,${t[1]} 50%,${t[2]} 50%)`,bgP=t=>`linear-gradient(135deg,${t[1]} 50%,${t[2]} 50%)`;
['#th1','#th2'].forEach(e=>sws(e,'th',TH,bgT));['#pc1','#pc2'].forEach(e=>sws(e,'pc',PC,bgP));
function seg(el,items,get,set){items.forEach(([label,val])=>{const b=document.createElement('button');b.className='b';b.textContent=label;
  b.onclick=()=>{set(val);mark()};b.dataset.v=val;$(el).appendChild(b)});
  function mark(){$(el).querySelectorAll('.b').forEach(b=>b.classList.toggle('on',b.dataset.v==get()))}mark()}
seg('#sideRow',[['♔ Beyaz','w'],['♚ Siyah','b'],['Rastgele','r']],()=>side,v=>side=v);
seg('#lvlRow',[['Kolay',0],['Orta',1],['Usta',2]],()=>lvl,v=>lvl=v);
theme();

/* ===== Oyun ===== */
let S,hist=[],hc='w',sel=null,last=null,busy=false,over=false,gid=0,ac;
function snd(cap){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type='triangle';o.frequency.value=cap?170:260;g.gain.value=.09;g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+.12);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+.12)}catch(e){}}
function status(){$('#st').textContent=over?'Oyun bitti':busy?'Bot düşünüyor…':(inCheck(S)?'Şah! ':'')+'Senin sıran'}
function render(){
  const bd=$('#bd');bd.innerHTML='';const ms=sel!==null?legal(S).filter(m=>m.f===sel):[],chk=inCheck(S)?S.b.indexOf(S.t==='w'?'K':'k'):-1;
  for(let k=0;k<64;k++){const i=hc==='w'?k:63-k,r=i>>3,f=i&7,p=S.b[i],d=document.createElement('div');
    d.className='sq '+((r+f)%2?'dk':'lt')+(i===sel?' sel':'')+(last&&(i===last.f||i===last.t)?' lm':'')+(i===chk?' chk':'');d.dataset.i=i;
    const mv=ms.find(m=>m.t===i);if(mv)d.classList.add(p||mv.ep?'cap':'mv');
    if(p){const s=document.createElement('span');s.className='pc '+(p<'a'?'pw':'pb')+(last&&i===last.t?' land':'');s.textContent=GL[p.toUpperCase()]+'\uFE0E';d.appendChild(s)}
    if(k%8===0){const e=document.createElement('i');e.className='rk';e.textContent=8-r;d.appendChild(e)}
    if(k>=56){const e=document.createElement('i');e.className='fl';e.textContent='abcdefgh'[f];d.appendChild(e)}
    bd.appendChild(d)}
  status();
}
function endCheck(){
  let t=null,p='';
  if(!legal(S).length){over=true;if(inCheck(S)){const win=S.t!==hc;t=win?'Şah Mat — Kazandın!':'Şah Mat';p=win?'Botu köşeye sıkıştırdın.':'Bot bu sefer önde bitirdi.'}else{t='Pat';p='Hamle kalmadı, oyun berabere.'}}
  else{const o=S.b.filter(x=>x&&x.toUpperCase()!=='K');
    if(S.hm>=100||!o.length||(o.length===1&&'NBnb'.includes(o[0]))){over=true;t='Beraberlik';p=S.hm>=100?'50 hamle kuralı.':'Mat için yeterli taş kalmadı.'}}
  if(t){$('#et').textContent=t;$('#ep').textContent=p;$('#end').classList.remove('hide');status();return true}
  return false;
}
function play(m){
  const cap=S.b[m.t]||m.ep;sel=null;hist.push(S);last=m;S=make(S,m);snd(cap);render();
  if(!endCheck()&&S.t!==hc)bot();
}
function bot(){
  busy=true;status();const id=gid;
  setTimeout(()=>{if(id!==gid)return;const m=best(S,lvl);busy=false;if(m)play(m)},60);
}
function newGame(){
  gid++;side==='r'?hc=Math.random()<.5?'w':'b':hc=side;
  S=init();hist=[];last=null;sel=null;over=false;busy=false;
  $('#setup').classList.add('hide');$('#end').classList.add('hide');render();if(hc==='b')bot();
}
$('#bd').onclick=e=>{
  const q=e.target.closest('.sq');if(!q||busy||over||S.t!==hc)return;
  const i=+q.dataset.i,p=S.b[i];
  if(sel!==null){const c=legal(S).filter(m=>m.f===sel&&m.t===i);
    if(c.length){if(c[0].p)askPromo(c);else play(c[0]);return}}
  sel=p&&(p<'a')===(hc==='w')?i:null;render();
};
function askPromo(c){
  const row=$('#promoRow');row.innerHTML='';
  for(const m of c){const b=document.createElement('button');b.className='pr';b.textContent=GL[m.p.toUpperCase()]+'\uFE0E';
    b.onclick=()=>{$('#promo').classList.add('hide');play(m)};row.appendChild(b)}
  $('#promo').classList.remove('hide');
}
$('#undo').onclick=()=>{
  if(busy||!hist.length)return;over=false;$('#end').classList.add('hide');
  do{S=hist.pop()}while(S.t!==hc&&hist.length);
  last=null;sel=null;render();if(S.t!==hc)bot();
};
$('#start').onclick=newGame;$('#e1').onclick=()=>{$('#end').classList.add('hide');$('#setup').classList.remove('hide')};
$('#e2').onclick=()=>$('#end').classList.add('hide');
$('#newg').onclick=()=>{gid++;busy=false;$('#setup').classList.remove('hide')};
S=init();render();
</script>
</body>
</html>
