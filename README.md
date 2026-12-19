<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Oyun Salonu</title>
<style>
:root{--lt:#f0d9b5;--dk:#b58863;--pw:#fff6e0;--pb:#2b2320;--ac:#e8b04a;--bs:min(94vw,62vh,600px);--s:calc(var(--bs)/8)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none}
html,body{margin:0;min-height:100%;background:radial-gradient(ellipse at 50% 0,#2a2236,#120f18 70%) fixed;color:#efe7d6;font-family:Georgia,"Palatino Linotype",serif}
button{font:inherit;color:inherit}
header{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:12px 14px;max-width:800px;margin:0 auto}
header h1{margin:0;font-weight:400;font-style:italic;font-size:clamp(22px,5vw,32px);color:var(--ac);text-align:center;flex:1}
#back{min-width:84px;visibility:visible}#back[hidden]{display:block;visibility:hidden}
#pal{display:flex;gap:6px;min-width:84px;justify-content:flex-end}
.sw{width:24px;height:24px;border-radius:50%;border:2px solid #fff3;padding:0;cursor:pointer}
.sw.on{border-color:var(--ac);box-shadow:0 0 0 2px #120f18,0 0 0 4px var(--ac)}
main{display:flex;justify-content:center;padding:6px 10px calc(24px + env(safe-area-inset-bottom))}
.hub{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;width:min(780px,100%)}
.tile{display:flex;flex-direction:column;gap:4px;align-items:center;text-align:center;padding:20px 10px;border-radius:16px;border:1px solid #ffffff1f;background:#1d1727;cursor:pointer;transition:border-color .15s,transform .15s}
.tile:hover,.tile:focus-visible{border-color:var(--ac);outline:none;transform:translateY(-2px)}
.tile span{font-size:42px}.tile b{font-size:19px;font-weight:600}.tile small{color:#a69cbc;font-size:13px;line-height:1.35}
.gm{display:flex;flex-direction:column;align-items:center;gap:14px;width:100%}
.bar,.row{display:flex;flex-wrap:wrap;gap:8px 12px;align-items:center;justify-content:center}
.b{padding:8px 18px;border-radius:30px;border:1.5px solid var(--ac);background:transparent;color:var(--ac);font-size:16px;cursor:pointer}
.b:hover,.b:focus-visible,.b.on{background:var(--ac);color:#1c1424;outline:none}
.st{min-height:26px;font-size:19px;color:#d2c9e4;text-align:center}
.big{font-size:44px;font-weight:600;color:var(--ac)}
.board{width:var(--bs);height:var(--bs);display:grid;grid-template-columns:repeat(8,1fr);border:10px solid color-mix(in srgb,var(--dk) 50%,#000);border-radius:10px;box-sizing:content-box;box-shadow:0 18px 50px #000a;overflow:hidden}
.sq{position:relative;display:flex;align-items:center;justify-content:center;background-color:var(--lt)}
.sq.dk{background-color:var(--dk)}
.lm{background-image:linear-gradient(#ffd24666,#ffd24666)}
.sel{background-image:linear-gradient(#5ac8ff88,#5ac8ff88)}
.chk{background-image:radial-gradient(circle,#ff2a2aee,#ff2a2a00 72%)}
.mv::after,.cap::after{content:"";position:absolute;border-radius:50%;z-index:2;pointer-events:none}
.mv::after{width:28%;height:28%;background:#14141450}
.cap::after{inset:5%;border:calc(var(--s)*.08) solid #14141450}
.pc{position:relative;z-index:1;font-size:calc(var(--s)*.8);line-height:1;cursor:pointer;font-family:"Segoe UI Symbol","Noto Sans Symbols2","Apple Symbols",serif}
.pw{color:var(--pw);text-shadow:1px 0 #000d,-1px 0 #000d,0 1px #000d,0 -1px #000d,0 3px 5px #0007}
.pb{color:var(--pb);text-shadow:1px 0 #fff8,-1px 0 #fff8,0 1px #fff8,0 -1px #fff8,0 3px 5px #0007}
.dm .sq{background-color:var(--dk);box-shadow:inset 0 0 0 1px #0002}
.dc{width:78%;height:78%;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:calc(var(--s)*.4);box-shadow:inset 0 -4px 0 #0004,0 3px 6px #0008;cursor:pointer;position:relative;z-index:1}
.dc.w{background:var(--pw);color:#000a}.dc.b{background:var(--pb);color:#fffa}
.die{width:74px;height:74px;border-radius:14px;background:#f7f1e3;display:grid;grid-template:repeat(3,1fr)/repeat(3,1fr);padding:11px;box-shadow:0 5px 0 #b9ad92,0 10px 18px #0008}
.die i{border-radius:50%}.die i.on{background:#1c1424;box-shadow:inset 0 2px 2px #0008}
.dice{display:flex;gap:16px;flex-wrap:wrap;justify-content:center;min-height:96px;padding:8px}
.xo{display:grid;grid-template-columns:repeat(3,92px);gap:8px}
.xo button{height:92px;font-size:52px;border-radius:14px;border:1.5px solid #ffffff22;background:#1d1727;cursor:pointer}
.xo button:disabled{cursor:default}
.hand{font-size:62px;width:96px;height:96px;border-radius:50%;border:2px solid var(--ac);background:#1d1727;cursor:pointer;line-height:1}
.hand:active{transform:scale(.92)}
.coin{width:130px;height:130px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fff0a8,#e0a52b 60%,#8d5f0a);display:flex;align-items:center;justify-content:center;font-size:34px;font-weight:700;color:#5a3a00;box-shadow:0 10px 24px #000a}
.coin.go{animation:spin .8s ease-in-out}
@keyframes spin{to{transform:rotateY(1080deg) translateY(-30px)}}
@media (prefers-reduced-motion:reduce){.coin.go{animation:none}}
input{font:inherit;font-size:22px;width:120px;padding:8px 12px;border-radius:12px;border:1.5px solid var(--ac);background:#1d1727;color:inherit;text-align:center;user-select:text}
</style>
</head>
<body>
<header><button class="b" id="back" hidden>‹ Oyunlar</button><h1 id="ttl">Oyun Salonu</h1><div id="pal"></div></header>
<main id="g"></main>

<script>
const $=s=>document.querySelector(s);
const el=(t,c,h,p)=>{const e=document.createElement(t);if(c)e.className=c;if(h!=null)e.innerHTML=h;if(p)p.appendChild(e);return e};
const pick=a=>a[Math.floor(Math.random()*a.length)];
let tok=0,ac;
function beep(f=260,d=.12){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type='triangle';o.frequency.value=f;g.gain.value=.08;g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
function seg(p,items,cur,cb){const w=el('div','row',null,p);const bs=items.map(([l,v])=>{const b=el('button','b',l,w);b._v=v;b.onclick=()=>{cur=v;mk();cb(v)};return b});const mk=()=>bs.forEach(b=>b.classList.toggle('on',b._v===cur));mk()}

/* ===== Renk paleti ===== */
const PAL=[['Ahşap','#f0d9b5','#b58863','#fff6e0','#2b2320','#e8b04a'],['Zümrüt','#eeeed2','#769656','#fffbe8','#1f2a1f','#8fd18a'],['Okyanus','#dee3e6','#6f93a8','#ffffff','#14283a','#7fd3ff'],['Gül','#f6dfe0','#c98b9b','#fff2f2','#3a1a2a','#ff8fb3']];
PAL.forEach((p,i)=>{const b=el('button','sw',null,$('#pal'));b.title=p[0];b.setAttribute('aria-label',p[0]);b.style.background=`linear-gradient(135deg,${p[1]} 50%,${p[2]} 50%)`;
  b.onclick=()=>{['lt','dk','pw','pb','ac'].forEach((k,j)=>document.documentElement.style.setProperty('--'+k,p[j+1]));document.querySelectorAll('.sw').forEach((x,n)=>x.classList.toggle('on',n===i))};if(!i)b.classList.add('on')});

/* ===== Satranç motoru ===== */
const CE=(()=>{
  const VAL={P:100,N:320,B:330,R:500,Q:900,K:0},KN=[[1,2],[2,1],[-1,2],[-2,1],[1,-2],[2,-1],[-1,-2],[-2,-1]],KG=[[1,0],[-1,0],[0,1],[0,-1],[1,1],[1,-1],[-1,1],[-1,-1]],BD=[[1,1],[1,-1],[-1,1],[-1,-1]],RD=[[1,0],[-1,0],[0,1],[0,-1]],ok=(r,f)=>r>=0&&r<8&&f>=0&&f<8;
  const init=()=>({b:[...'rnbqkbnr',...Array(8).fill('p'),...Array(32).fill(''),...Array(8).fill('P'),...'RNBQKBNR'],t:'w',c:'KQkq',ep:-1,hm:0});
  function att(b,sq,by){const r=sq>>3,f=sq&7,w=by==='w',pr=r+(w?1:-1);
    if(pr>=0&&pr<8)for(const d of[-1,1])if(ok(pr,f+d)&&b[pr*8+f+d]===(w?'P':'p'))return true;
    for(const[a,c]of KN)if(ok(r+a,f+c)&&b[(r+a)*8+f+c]===(w?'N':'n'))return true;
    for(const[a,c]of KG)if(ok(r+a,f+c)&&b[(r+a)*8+f+c]===(w?'K':'k'))return true;
    for(const ds of[BD,RD])for(const[a,c]of ds){let nr=r+a,nf=f+c;while(ok(nr,nf)){const p=b[nr*8+nf];if(p){const u=p.toUpperCase();if((p<'a')===w&&(u==='Q'||u===(ds===BD?'B':'R')))return true;break}nr+=a;nf+=c}}
    return false}
  function pseudo(s){const m=[],b=s.b,w=s.t==='w',opp=p=>p&&(p<'a')!==w,add=(f,t,x)=>m.push({f,t,...x});
    for(let i=0;i<64;i++){const p=b[i];if(!p||(p<'a')!==w)continue;const u=p.toUpperCase(),r=i>>3,f=i&7;
      if(u==='P'){const dr=w?-1:1,nr=r+dr,pro=nr===(w?0:7),ad=(t,x)=>{if(pro)for(const q of'qrbn')add(i,t,{...x,p:q});else add(i,t,x)};
        if(!b[nr*8+f]){ad(nr*8+f);if(r===(w?6:1)&&!b[(nr+dr)*8+f])add(i,(nr+dr)*8+f,{dbl:1})}
        for(const d of[-1,1]){if(!ok(nr,f+d))continue;const t=nr*8+f+d;if(opp(b[t]))ad(t);else if(t===s.ep)add(i,t,{ep:1})}
      }else if(u==='N'||u==='K'){
        for(const[a,c]of(u==='N'?KN:KG)){if(!ok(r+a,f+c))continue;const t=(r+a)*8+f+c;if(!b[t]||opp(b[t]))add(i,t)}
        if(u==='K'&&i===(w?60:4)){const en=w?'b':'w',row=w?56:0,R=w?'R':'r';
          if(s.c.includes(w?'K':'k')&&!b[row+5]&&!b[row+6]&&b[row+7]===R&&!att(b,i,en)&&!att(b,row+5,en)&&!att(b,row+6,en))add(i,row+6,{cs:1});
          if(s.c.includes(w?'Q':'q')&&!b[row+3]&&!b[row+2]&&!b[row+1]&&b[row]===R&&!att(b,i,en)&&!att(b,row+3,en)&&!att(b,row+2,en))add(i,row+2,{cs:2})}
      }else for(const[a,c]of(u==='B'?BD:u==='R'?RD:KG)){let nr=r+a,nf=f+c;while(ok(nr,nf)){const t=nr*8+nf;if(!b[t])add(i,t);else{if(opp(b[t]))add(i,t);break}nr+=a;nf+=c}}}
    return m}
  function make(s,m){const b=s.b.slice(),p=b[m.f],w=p<'a',cap=b[m.t];let c=s.c,ep=-1;
    b[m.t]=m.p?(w?m.p.toUpperCase():m.p):p;b[m.f]='';if(m.ep)b[m.t+(w?8:-8)]='';
    if(m.cs){const row=m.f&56;if(m.cs===1){b[row+5]=b[row+7];b[row+7]=''}else{b[row+3]=b[row];b[row]=''}}
    if(m.dbl)ep=(m.f+m.t)/2;
    for(const q of[m.f,m.t]){if(q===60)c=c.replace(/[KQ]/g,'');if(q===4)c=c.replace(/[kq]/g,'');if(q===63)c=c.replace('K','');if(q===56)c=c.replace('Q','');if(q===7)c=c.replace('k','');if(q===0)c=c.replace('q','')}
    return{b,t:w?'b':'w',c,ep,hm:(p.toUpperCase()==='P'||cap||m.ep)?0:s.hm+1}}
  const inCheck=s=>att(s.b,s.b.indexOf(s.t==='w'?'K':'k'),s.t==='w'?'b':'w');
  const legal=s=>pseudo(s).filter(m=>{const n=make(s,m);return !att(n.b,n.b.indexOf(s.t==='w'?'K':'k'),s.t==='w'?'b':'w')});
  function ev(s){let v=0,np=0,kw=0,kb=0;const b=s.b;
    for(let i=0;i<64;i++){const p=b[i];if(!p)continue;const u=p.toUpperCase(),w=p<'a',r=i>>3,f=i&7,c=3.5-Math.max(Math.abs(f-3.5),Math.abs(r-3.5));
      if(u==='K'){w?kw=i:kb=i;continue}
      let x=VAL[u];if(u!=='P')np+=VAL[u];
      if(u==='N')x+=12*c;else if(u==='B')x+=6*c;else if(u==='Q')x+=2*c;else if(u==='P')x+=(w?6-r:r-1)*7+3*c;else if(u==='R'&&r===(w?1:6))x+=15;
      v+=w?x:-x}
    for(const[i,w]of[[kw,1],[kb,0]]){const r=i>>3,f=i&7,c=3.5-Math.max(Math.abs(f-3.5),Math.abs(r-3.5)),x=np<2600?10*c:(r===(w?7:0)?(f<3||f>5?25:0):-25);v+=w?x:-x}
    return v}
  const ord=(s,ms)=>ms.map(m=>[(s.b[m.t]?VAL[s.b[m.t].toUpperCase()]*10-VAL[s.b[m.f].toUpperCase()]:0)+(m.p?800:0),m]).sort((a,b)=>b[0]-a[0]).map(a=>a[1]);
  function qs(s,a,b,d){const e=ev(s)*(s.t==='w'?1:-1);if(d===0||e>=b)return e;if(e>a)a=e;
    for(const m of ord(s,legal(s).filter(m=>s.b[m.t]||m.ep||m.p))){const sc=-qs(make(s,m),-b,-a,d-1);if(sc>=b)return sc;if(sc>a)a=sc}return a}
  function se(s,d,a,b){if(s.hm>=100)return 0;if(d===0)return qs(s,a,b,2);const ms=legal(s);if(!ms.length)return inCheck(s)?-30000-d:0;
    for(const m of ord(s,ms)){const sc=-se(make(s,m),d-1,-b,-a);if(sc>=b)return sc;if(sc>a)a=sc}return a}
  function best(s,lv){const depth=[1,2,3][lv],noise=[90,18,6][lv];let bm=null,bt=-1e9;
    for(const m of ord(s,legal(s))){const sc=-se(make(s,m),depth-1,-1e9,-(bt-noise*2)),tot=sc+Math.random()*noise;if(tot>bt){bt=tot;bm=m}}return bm}
  return{init,legal,make,inCheck,best};
})();

/* ===== Satranç arayüzü ===== */
const GL={K:'♚',Q:'♛',R:'♜',B:'♝',N:'♞',P:'♟'};
function chess(p){
  let S=CE.init(),hist=[],hc='w',lv=1,sel=null,last=null,busy=false,over=false,res='',gid=0;const my=tok;
  const bar=el('div','bar',null,p),st=el('div','st',null,p),bd=el('div','board',null,p);
  seg(bar,[['Beyaz','w'],['Siyah','b']],'w',v=>{hc=v;ng()});seg(bar,[['Kolay',0],['Orta',1],['Usta',2]],1,v=>lv=v);
  const un=el('button','b','Geri Al',bar),nw=el('button','b','Yeni',bar);
  const ec=()=>{if(!CE.legal(S).length){over=true;res=CE.inCheck(S)?(S.t!==hc?'Şah Mat — Kazandın!':'Şah Mat — Bot kazandı'):'Pat — berabere';return 1}
    const o=S.b.filter(x=>x&&x!=='K'&&x!=='k');if(S.hm>=100||!o.length||(o.length===1&&'NBnb'.includes(o[0]))){over=true;res='Berabere';return 1}};
  function rd(){bd.innerHTML='';const ms=sel!==null?CE.legal(S).filter(m=>m.f===sel):[],ck=CE.inCheck(S)?S.b.indexOf(S.t==='w'?'K':'k'):-1;
    for(let k=0;k<64;k++){const i=hc==='w'?k:63-k,r=i>>3,f=i&7,q=S.b[i],d=el('div','sq '+((r+f)%2?'dk':'lt')+(i===sel?' sel':'')+(last&&(i===last.f||i===last.t)?' lm':'')+(i===ck?' chk':''),null,bd);d._i=i;
      const mv=ms.find(m=>m.t===i);if(mv)d.classList.add(q||mv.ep?'cap':'mv');
      if(q)el('span','pc '+(q<'a'?'pw':'pb'),GL[q.toUpperCase()]+'\uFE0E',d)}
    st.textContent=over?res:busy?'Bot düşünüyor…':(CE.inCheck(S)?'Şah! ':'')+'Senin sıran'}
  function play(m){const cap=S.b[m.t]||m.ep;sel=null;hist.push(S);last=m;S=CE.make(S,m);beep(cap?170:260);ec();rd();if(!over&&S.t!==hc)bot()}
  function bot(){busy=true;rd();const id=gid;setTimeout(()=>{if(id!==gid||my!==tok)return;const m=CE.best(S,lv);busy=false;if(m)play(m)},60)}
  function ng(){gid++;S=CE.init();hist=[];last=null;sel=null;over=false;busy=false;rd();if(hc==='b')bot()}
  bd.onclick=e=>{const q=e.target.closest('.sq');if(!q||busy||over||S.t!==hc)return;const i=q._i,c=S.b[i];
    if(sel!==null){const m=CE.legal(S).filter(m=>m.f===sel&&m.t===i);if(m.length){play(m[0]);return}}
    sel=c&&(c<'a')===(hc==='w')?i:null;rd()};
  un.onclick=()=>{if(busy||!hist.length)return;over=false;do{S=hist.pop()}while(S.t!==hc&&hist.length);last=null;sel=null;rd();if(S.t!==hc)bot()};
  nw.onclick=ng;ng();
}

/* ===== Dama (Türk daması) motoru ===== */
const DM=(()=>{
  const ok=(r,f)=>r>=0&&r<8&&f>=0&&f<8,en=(p,c)=>p&&p.toLowerCase()!==c;
  const init=()=>{const b=Array(64).fill('');for(let f=0;f<8;f++){b[8+f]=b[16+f]='b';b[40+f]=b[48+f]='w'}return b};
  function cap(b,i,c,path,cp,out){
    const p=b[i],k=p<'a',r=i>>3,f=i&7,ds=k?[[1,0],[-1,0],[0,1],[0,-1]]:(c==='w'?[[-1,0],[0,1],[0,-1]]:[[1,0],[0,1],[0,-1]]);let any=0;
    for(const[a,d]of ds){let nr=r+a,nf=f+d;if(k)while(ok(nr,nf)&&!b[nr*8+nf]){nr+=a;nf+=d}
      if(!ok(nr,nf)||!en(b[nr*8+nf],c))continue;const x=nr*8+nf,ls=[];let lr=nr+a,lf=nf+d;
      while(ok(lr,lf)&&!b[lr*8+lf]){ls.push(lr*8+lf);if(!k)break;lr+=a;lf+=d}
      for(const l of ls){any=1;const sv=b[x];b[x]='';b[i]='';b[l]=p;cap(b,l,c,path.concat(l),cp.concat(x),out);b[l]='';b[i]=p;b[x]=sv}}
    if(!any&&cp.length)out.push({path,cp})}
  function moves(b,c){const out=[],bb=b.slice();
    for(let i=0;i<64;i++)if(bb[i]&&bb[i].toLowerCase()===c)cap(bb,i,c,[i],[],out);
    if(out.length){const m=Math.max(...out.map(x=>x.cp.length));return out.filter(x=>x.cp.length===m)}
    for(let i=0;i<64;i++){const p=b[i];if(!p||p.toLowerCase()!==c)continue;const k=p<'a',r=i>>3,f=i&7;
      for(const[a,d]of(k?[[1,0],[-1,0],[0,1],[0,-1]]:(c==='w'?[[-1,0],[0,1],[0,-1]]:[[1,0],[0,1],[0,-1]]))){let nr=r+a,nf=f+d;
        while(ok(nr,nf)&&!b[nr*8+nf]){out.push({path:[i,nr*8+nf],cp:[]});if(!k)break;nr+=a;nf+=d}}}
    return out}
  function apply(b,m){const n=b.slice(),s=m.path[0],e=m.path[m.path.length-1],p=n[s];m.cp.forEach(x=>n[x]='');n[s]='';n[e]=p==='w'&&e<8?'W':p==='b'&&e>=56?'B':p;return n}
  function ev(b){let v=0;for(let i=0;i<64;i++){const p=b[i];if(!p)continue;const w=p.toLowerCase()==='w',x=p<'a'?320:100+(w?6-(i>>3):(i>>3)-1)*4;v+=w?x:-x}return v}
  function ab(b,c,d,a,be){const ms=moves(b,c);if(!ms.length)return -9999-d;if(d===0)return ev(b)*(c==='w'?1:-1);
    for(const m of ms){const sc=-ab(apply(b,m),c==='w'?'b':'w',d-1,-be,-a);if(sc>=be)return sc;if(sc>a)a=sc}return a}
  function best(b,lv){const d=[1,2,4][lv],noise=[60,15,4][lv];let bm=null,bt=-1e9;
    for(const m of moves(b,'b')){const t=-ab(apply(b,m),'w',d-1,-1e9,1e9)+Math.random()*noise;if(t>bt){bt=t;bm=m}}return bm}
  return{init,moves,apply,best};
})();

function dama(p){
  let B=DM.init(),sel=null,busy=false,over=false,res='',lv=1,gid=0;const my=tok;
  const bar=el('div','bar',null,p),st=el('div','st',null,p),bd=el('div','board dm',null,p);
  seg(bar,[['Kolay',0],['Orta',1],['Usta',2]],1,v=>lv=v);const nw=el('button','b','Yeni',bar);
  const cnt=()=>[B.filter(x=>x.toLowerCase()==='w').length,B.filter(x=>x.toLowerCase()==='b').length];
  function rd(){bd.innerHTML='';const ms=DM.moves(B,'w'),dest=sel!==null?ms.filter(m=>m.path[0]===sel).map(m=>m.path[m.path.length-1]):[];
    for(let i=0;i<64;i++){const d=el('div','sq'+(i===sel?' sel':'')+(dest.includes(i)?' mv':''),null,bd);d._i=i;const q=B[i];
      if(q)el('div','dc '+q.toLowerCase(),q<'a'?'♛':'',d)}
    const[w,b]=cnt();st.textContent=over?res:busy?'Bot düşünüyor…':`Senin sıran · Sen ${w} — Bot ${b}`+(ms.length&&ms[0].cp.length?' · Taş yemek zorunlu':'')}
  function fin(){const hm=DM.moves(B,'w').length,bm=DM.moves(B,'b').length;
    if(!bm){over=true;res='Kazandın!'}else if(!hm){over=true;res='Bot kazandı'}}
  function bot(){busy=true;rd();const id=gid;setTimeout(()=>{if(id!==gid||my!==tok)return;const m=DM.best(B,lv);busy=false;if(m){B=DM.apply(B,m);beep(m.cp.length?170:260)}fin();rd()},60)}
  bd.onclick=e=>{const q=e.target.closest('.sq');if(!q||busy||over)return;const i=q._i,ms=DM.moves(B,'w');
    if(sel!==null){const m=ms.find(m=>m.path[0]===sel&&m.path[m.path.length-1]===i);if(m){B=DM.apply(B,m);sel=null;beep(m.cp.length?170:260);fin();rd();if(!over)bot();return}}
    sel=ms.some(m=>m.path[0]===i)?i:null;rd()};
  nw.onclick=()=>{gid++;B=DM.init();sel=null;busy=false;over=false;rd()};rd();
}

/* ===== Zar ===== */
const PIP=[[],[4],[0,8],[0,4,8],[0,2,6,8],[0,2,4,6,8],[0,2,3,5,6,8]];
const face=n=>`<div class="die">${[...Array(9)].map((_,i)=>`<i${PIP[n].includes(i)?' class="on"':''}></i>`).join('')}</div>`;
function zar(p){
  let n=2;const my=tok,bar=el('div','bar',null,p),dc=el('div','dice',null,p),tot=el('div','big','',p),hs=el('div','st','',p),go=el('button','b','Zar At',p);go.style.fontSize='22px';
  seg(bar,[1,2,3,4,5,6].map(x=>[x+' zar',x]),2,v=>{n=v;show([...Array(n)].map(()=>1))});
  const show=a=>{dc.innerHTML=a.map(face).join('');tot.textContent=a.length>1?a.reduce((x,y)=>x+y):''};
  go.onclick=()=>{go.disabled=true;let k=0;const t=setInterval(()=>{if(my!==tok){clearInterval(t);return}
    const a=[...Array(n)].map(()=>1+Math.floor(Math.random()*6));show(a);beep(200+k*30,.05);
    if(++k>9){clearInterval(t);go.disabled=false;hs.textContent=a.length>1?'Çift geldi!'.slice(0,a.every(x=>x===a[0])?20:0):''}},70)};
  show([1,1]);
}

/* ===== XOX ===== */
function xox(p){
  let b=Array(9).fill(''),lv=1,over=false,sc=[0,0,0];const bar=el('div','bar',null,p),st=el('div','st','Senin sıran (X)',p),bd=el('div','xo',null,p),tl=el('div','st','',p);
  seg(bar,[['Kolay',0],['Usta',1]],1,v=>lv=v);const nw=el('button','b','Yeni',bar);
  const L=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
  const win=b=>{for(const[a,c,d]of L)if(b[a]&&b[a]===b[c]&&b[a]===b[d])return b[a];return b.includes('')?null:'-'};
  const mm=(b,t)=>{const w=win(b);if(w)return w==='O'?1:w==='X'?-1:0;let r=t==='O'?-2:2;
    for(let i=0;i<9;i++)if(!b[i]){b[i]=t;const s=mm(b,t==='O'?'X':'O');b[i]='';r=t==='O'?Math.max(r,s):Math.min(r,s)}return r};
  function rd(){bd.innerHTML='';b.forEach((v,i)=>{const c=el('button','',v,bd);c.disabled=over||!!v;c.style.color=v==='X'?'var(--ac)':'#9ad0ff';c.onclick=()=>mv(i)});tl.textContent=`Sen ${sc[0]} · Berabere ${sc[1]} · Bot ${sc[2]}`}
  function chk(){const w=win(b);if(!w)return 0;over=true;if(w==='X'){sc[0]++;st.textContent='Kazandın!'}else if(w==='O'){sc[2]++;st.textContent='Bot kazandı'}else{sc[1]++;st.textContent='Berabere'}return 1}
  function mv(i){b[i]='X';beep(300,.08);if(!chk()){const fr=b.map((v,k)=>v?-1:k).filter(k=>k>=0);let m;
      if(!lv)m=pick(fr);else{let bs=-3,c=[];for(const k of fr){b[k]='O';const s=mm(b,'X');b[k]='';if(s>bs){bs=s;c=[k]}else if(s===bs)c.push(k)}m=pick(c)}
      b[m]='O';beep(220,.08);chk()}rd()}
  nw.onclick=()=>{b=Array(9).fill('');over=false;st.textContent='Senin sıran (X)';rd()};rd();
}

/* ===== Taş Kağıt Makas ===== */
function tkm(p){
  const H=['✊','✋','✌️'],N=['Taş','Kağıt','Makas'];let sc=[0,0,0];
  const o=el('div','big','⚔️',p),st=el('div','st','Seçimini yap',p),row=el('div','row',null,p),tl=el('div','st','',p);
  const up=()=>tl.textContent=`Sen ${sc[0]} · Berabere ${sc[1]} · Bot ${sc[2]}`;
  H.forEach((h,i)=>{const b=el('button','hand',h,row);b.setAttribute('aria-label',N[i]);b.onclick=()=>{const c=Math.floor(Math.random()*3),r=(i-c+3)%3;
    o.textContent=H[i]+' vs '+H[c];beep(r===1?330:r===2?150:240);
    st.textContent=r===0?'Berabere':r===1?'Kazandın!':'Bot kazandı';sc[r===0?1:r===1?0:2]++;up()}});up();
}

/* ===== Yazı Tura ===== */
function yt(p){
  let sc=[0,0];const c=el('div','coin','🪙',p),st=el('div','st','Atmak için dokun',p),go=el('button','b','Parayı Fırlat',p),tl=el('div','st','Yazı 0 · Tura 0',p);go.style.fontSize='20px';
  go.onclick=()=>{go.disabled=true;c.classList.remove('go');void c.offsetWidth;c.classList.add('go');beep(500,.2);
    setTimeout(()=>{const r=Math.random()<.5?0:1;c.textContent=r?'TURA':'YAZI';st.textContent=r?'Tura geldi':'Yazı geldi';sc[r]++;tl.textContent=`Yazı ${sc[0]} · Tura ${sc[1]}`;go.disabled=false},800)};
  c.onclick=()=>go.click();
}

/* ===== Sayı Tahmini ===== */
function tahmin(p){
  let n,k;const st=el('div','st','',p),inp=el('input','',null,p),go=el('button','b','Tahmin Et',p),nw=el('button','b','Yeni Sayı',p);inp.type='number';inp.inputMode='numeric';
  const ng=()=>{n=1+Math.floor(Math.random()*100);k=0;inp.value='';st.textContent='1 ile 100 arasında bir sayı tuttum.';inp.disabled=go.disabled=false};
  go.onclick=()=>{const v=+inp.value;if(!v)return;k++;beep(260,.08);
    if(v===n){st.textContent=`Buldun! ${k} tahminde.`;inp.disabled=go.disabled=true;beep(660,.3)}else st.textContent=(v<n?'Daha büyük ↑':'Daha küçük ↓')+` (${k}. tahmin)`;inp.value='';inp.focus()};
  inp.onkeydown=e=>{if(e.key==='Enter')go.click()};nw.onclick=ng;ng();
}

/* ===== Salon ===== */
const GAMES=[
  {ic:'♞',name:'Satranç',desc:'Botla oyna, 3 seviye',run:chess},
  {ic:'⛀',name:'Dama',desc:'Türk daması, taş yemek zorunlu',run:dama},
  {ic:'🎲',name:'Zar Atma',desc:'1 ile 6 arası zar',run:zar},
  {ic:'❌',name:'XOX',desc:'Yenilmez botla dene',run:xox},
  {ic:'✂️',name:'Taş Kağıt Makas',desc:'Skor tutar',run:tkm},
  {ic:'🪙',name:'Yazı Tura',desc:'Parayı fırlat',run:yt},
  {ic:'🔢',name:'Sayı Tahmini',desc:'1-100 arası sayıyı bul',run:tahmin}
];
function hub(){tok++;$('#back').hidden=true;$('#ttl').textContent='Oyun Salonu';const g=$('#g');g.innerHTML='';const w=el('div','hub',null,g);
  GAMES.forEach(x=>{const c=el('button','tile',`<span>${x.ic}</span><b>${x.name}</b><small>${x.desc}</small>`,w);c.onclick=()=>{tok++;$('#back').hidden=false;$('#ttl').textContent=x.name;g.innerHTML='';x.run(el('div','gm',null,g))}})}
$('#back').onclick=hub;hub();
</script>
</body>
</html>
