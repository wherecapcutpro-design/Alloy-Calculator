# Alloy-Calculator
Alloy composition and melting charge calculator with periodic table element picker and master alloy suggestions.

Made By: Haziq Sajjad
Reg No: 12-3-1-015-2024
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Alloy Composition and Melting Charge Calculator</title>
<meta name="claude:search" content="Engineering web calculator for metal melting and casting. Enter base metal, purity and target alloy composition (typed or picked from a periodic table), choose master alloys manually or let the solver recommend them, and get charge weights with a mass balance. Dark navy and cyan dashboard. Similar to a foundry charge calculator or alloy mix calculator.">
<style>
:root{--bg1:#eef2ff;--bg2:#dff3fb;--card:rgba(255,255,255,.78);--tx:#0f172a;--mu:#475569;--ac:#4f46e5;--ac2:#0e7490;--bd:rgba(15,23,42,.14);--ok:#15803d;--bad:#b91c1c;--wn:#b45309;--in:rgba(255,255,255,.9);box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg1:#080d2b;--bg2:#1b1452;--card:rgba(255,255,255,.07);--tx:#e6ecff;--mu:#9fb0d8;--ac:#8b7cff;--ac2:#22d3ee;--bd:rgba(255,255,255,.16);--ok:#4ade80;--bad:#f87171;--wn:#fbbf24;--in:rgba(8,13,43,.6)}}
:root[data-theme="dark"]{--bg1:#080d2b;--bg2:#1b1452;--card:rgba(255,255,255,.07);--tx:#e6ecff;--mu:#9fb0d8;--ac:#8b7cff;--ac2:#22d3ee;--bd:rgba(255,255,255,.16);--ok:#4ade80;--bad:#f87171;--wn:#fbbf24;--in:rgba(8,13,43,.6)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;font:15px/1.5 system-ui,Segoe UI,Roboto,sans-serif;color:var(--tx);background:var(--bg1);background:linear-gradient(135deg,var(--bg1),var(--bg2)) fixed;min-height:100vh}
header{padding:22px 20px 8px;max-width:1100px;margin:auto}
h1{margin:0;font-size:clamp(20px,4vw,30px);background:linear-gradient(90deg,var(--ac),var(--ac2));-webkit-background-clip:text;background-clip:text;color:transparent}
.tag{color:var(--mu);letter-spacing:.12em;font-size:12px;text-transform:uppercase}
nav{display:flex;gap:6px;flex-wrap:wrap;margin-top:12px}
nav button{background:var(--card);color:var(--tx);border:1px solid var(--bd);padding:8px 14px;border-radius:20px;cursor:pointer;transition:.2s}
nav button.on,nav button:hover{background:linear-gradient(90deg,var(--ac),var(--ac2));color:#fff;border-color:transparent}
main{max-width:1100px;margin:auto;padding:8px 20px 40px}
.card{background:var(--card);backdrop-filter:blur(10px);border:1px solid var(--bd);border-radius:16px;padding:16px 18px;margin:14px 0;animation:fd .4s}
@keyframes fd{from{opacity:0;transform:translateY(8px)}to{opacity:1}}
.card h2{margin:0 0 10px;font-size:17px;display:flex;align-items:center;gap:10px}
.n{display:inline-grid;place-items:center;width:26px;height:26px;border-radius:50%;background:linear-gradient(135deg,var(--ac),var(--ac2));color:#fff;font-size:13px}
.g{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px}
label{display:block;font-size:12px;color:var(--mu);margin-bottom:3px}
input,select,textarea{width:100%;padding:8px 10px;border-radius:9px;border:1px solid var(--bd);background:var(--in);color:var(--tx);font:inherit}
input:focus,select:focus{outline:2px solid var(--ac2)}
.tr{display:grid;grid-template-columns:1fr 1fr 1fr 40px;gap:8px;margin:6px 0}
.btn{background:linear-gradient(90deg,var(--ac),var(--ac2));color:#fff;border:0;padding:9px 16px;border-radius:10px;cursor:pointer;font:inherit;transition:.2s}
.btn:hover{filter:brightness(1.12);transform:translateY(-1px)}
.btn.s{background:var(--card);color:var(--tx);border:1px solid var(--bd)}
.x{background:transparent;border:1px solid var(--bd);color:var(--bad);border-radius:9px;cursor:pointer}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:8px 0}
.chk{display:flex;gap:8px;align-items:flex-start;padding:6px 8px;border:1px solid var(--bd);border-radius:9px;margin:5px 0}.chk input{width:auto;margin-top:4px}
.w{overflow-x:auto}table{border-collapse:collapse;width:100%;min-width:480px}
th,td{padding:7px 9px;border-bottom:1px solid var(--bd);text-align:left;white-space:nowrap}th{color:var(--mu);font-size:12px;text-transform:uppercase}
.ok{color:var(--ok)}.bad{color:var(--bad)}.wn{color:var(--wn)}.mu{color:var(--mu)}
.pill{display:inline-block;padding:2px 9px;border-radius:12px;border:1px solid var(--bd);font-size:12px}
.err{border-left:4px solid var(--bad);padding:8px 12px;margin:8px 0;background:var(--in);border-radius:6px}
.warn{border-left:4px solid var(--wn);padding:8px 12px;margin:8px 0;background:var(--in);border-radius:6px}
.view{display:none}.view.on{display:block}
.kpi{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}.kpi div{padding:10px;border:1px solid var(--bd);border-radius:12px}.kpi b{display:block;font-size:20px}
code{background:var(--in);padding:1px 5px;border-radius:5px}
#pt{display:grid;grid-template-columns:repeat(18,minmax(30px,1fr));grid-template-rows:repeat(7,auto) 8px auto auto;gap:3px;min-width:600px;margin:6px 0 12px}
.el{padding:6px 0;font-size:12px;border:1px solid var(--bd);background:var(--in);color:var(--tx);border-radius:6px;cursor:pointer}.el:hover:not(:disabled){border-color:var(--ac2)}.el.on{background:linear-gradient(135deg,var(--ac),var(--ac2));color:#fff;border-color:transparent}.el.bs{outline:2px solid var(--ac2);font-weight:700}.el:disabled{opacity:.28;cursor:not-allowed}
details summary{cursor:pointer;padding:6px 0}
@media(max-width:560px){.tr{grid-template-columns:1fr 1fr 1fr 36px}}
@media print{nav,.noprint,.btn{display:none!important}body{background:#fff;color:#000}.card{background:#fff;border-color:#999;backdrop-filter:none}.view{display:none}.view.on{display:block}}
</style></head><body>
<header><h1>Alloy Composition and Melting Charge Calculator</h1><div class="tag">Precision in Alloy Design. Accuracy in Melting.</div>
<nav class="noprint"><button data-v="calc" class="on">New Calculation</button><button data-v="db">Master Alloy Database</button><button data-v="hist">History</button><button data-v="about">Self-test</button></nav></header>
<main>
<section id="v-calc" class="view on"><div id="vmsg"></div>
<div class="card"><h2><span class="n">1</span>Base metal and purity</h2>
<div class="g"><div><label>Base metal</label><select id="bs"><option value="Al">Aluminium</option><option value="Cu">Copper</option><option value="Mg">Magnesium</option><option value="Fe">Iron</option><option value="Zn">Zinc</option><option value="Ni">Nickel</option><option value="X">Other / Custom</option></select></div>
<div id="cu" style="display:none"><label>Custom name</label><input id="cn" value="Custom"></div><div id="cs" style="display:none"><label>Chemical symbol</label><input id="csy" placeholder="Ti"></div>
<div><label>Purity (wt.%)</label><input id="pu" type="number" step="any" min="0" max="100" value="99.99"></div>
<div style="grid-column:span 2"><label>Known impurities (e.g. Fe 0.005, Si 0.003). Remainder is unspecified impurity.</label><input id="im" placeholder="Fe 0.005, Si 0.003"></div></div></div>

<div class="card"><h2><span class="n">2</span>Target alloy composition (final metal)</h2>
<div style="max-width:300px;margin-bottom:8px"><label>Quick start: standard alloy (nominal, editable)</label><select id="qa"></select></div>
<label>Click elements to add or remove them</label><div class="w"><div id="pt"></div></div>
<div class="tr mu"><span>Element</span><span>Target wt.%</span><span>Recovery % (optional)</span><span></span></div><div id="rows"></div>
<div class="row"><button class="btn s" id="addr">+ Add element</button><div style="width:150px"><label>Tolerance ± wt.%</label><input id="tol" type="number" step="any" value="0.05"></div><span id="bal" class="pill"></span></div></div>

<div class="card"><h2><span class="n">3</span>Master alloys</h2>
<div class="row"><label style="margin:0"><input type="radio" name="sel" value="man" checked style="width:auto"> Manual selection</label><label style="margin:0"><input type="radio" name="sel" value="auto" style="width:auto"> Automatic recommendation (solver)</label></div>
<div id="mlist"></div><div class="mu" id="mnote"></div></div>

<div class="card"><h2><span class="n">4</span>Production weight and melting parameters</h2>
<div class="row"><label style="margin:0"><input type="radio" name="wm" value="A" style="width:auto"> Mode A: fixed total furnace charge</label><label style="margin:0"><input type="radio" name="wm" value="B" checked style="width:auto"> Mode B: required final casting weight</label></div>
<div class="g"><div><label>Weight</label><input id="wt" type="number" step="any" value="1000"></div><div><label>Unit</label><select id="un"><option>g</option><option>kg</option></select></div>
<div><label>Overall melting yield % (dross, spillage)</label><input id="yl" type="number" step="any" value="100"></div><div><label>Weight precision (decimals)</label><input id="pr" type="number" min="0" max="6" value="2"></div>
<div><label>Additional charge allowance %</label><input id="al" type="number" step="any" value="0"></div><div><label>Base metal price per kg (optional)</label><input id="bp" type="number" step="any"></div></div>
<div class="row"><button class="btn" id="go">Calculate</button><button class="btn s" id="rs">Reset</button></div></div>
<div id="out"></div></section>

<section id="v-db" class="view"><div class="card"><h2>Master alloy database</h2>
<div class="g"><div><label>Search</label><input id="dq"></div><div><label>Base metal filter</label><select id="df"><option value="">All</option></select></div></div>
<div class="w" id="dt"></div></div>
<div class="card"><h2 id="dh">Add custom master alloy</h2><div class="g"><div><label>Name</label><input id="dn" placeholder="Al-5Ti-1B"></div><div><label>Base metal symbol</label><input id="db_" placeholder="Al"></div>
<div style="grid-column:span 2"><label>Alloying elements, wt.% (base metal takes the balance)</label><input id="dc" placeholder="Ti 5, B 1"></div><div><label>Supplier / source</label><input id="ds"></div><div><label>Notes</label><input id="dno"></div><div><label>Price per kg (optional)</label><input id="dpr" type="number" step="any"></div></div>
<div class="row"><button class="btn" id="dsave">Save entry</button><button class="btn s" id="dcancel">Clear</button></div><div id="dmsg"></div></div></section>

<section id="v-hist" class="view"><div class="card"><h2>Calculation history</h2><div id="hl"></div></div></section>

<section id="v-about" class="view"><div class="card"><h2>Self-test against hand-calculated benchmarks</h2><button class="btn" id="rt">Run tests</button><div id="tr_"></div></div></section>
</main>
<script>
"use strict";
/* ---------- storage and data ---------- */
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)];
const E=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const ld=(k,d)=>{try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}};
const sv=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const ELS_S='H He Li Be B C N O F Ne Na Mg Al Si P S Cl Ar K Ca Sc Ti V Cr Mn Fe Co Ni Cu Zn Ga Ge As Se Br Kr Rb Sr Y Zr Nb Mo Tc Ru Rh Pd Ag Cd In Sn Sb Te I Xe Cs Ba La Ce Pr Nd Pm Sm Eu Gd Tb Dy Ho Er Tm Yb Lu Hf Ta W Re Os Ir Pt Au Hg Tl Pb Bi Po At Rn Fr Ra Ac Th Pa U Np Pu Am Cm Bk Cf Es Fm Md No Lr Rf Db Sg Bh Hs Mt Ds Rg Cn Nh Fl Mc Lv Ts Og'.split(' '),ELS=new Set(ELS_S),NOPE=new Set('He Ne Ar Kr Xe Rn Tc Pm'.split(' '));ELS_S.forEach((e,i)=>{if(i>82)NOPE.add(e)});
const SPEC={Al:'Cu50 Cu33 Mg10 Si20 Si50 Mn10 Mn20 Fe10 Ni20 Cr10 Ti10 Ti5 Ti5+B1 Ti3+B1 B4 Zr5 Sr10 Be5 V5 Sc2',Cu:'P15 P10 Mn10 Mn30 Fe10 Ni30 Si10 Be4 Mg20 Cr10 Zr10 Al50 Co10',Mg:'Zr30 Mn20 Nd25 Gd25 Y30 Ca20 Sr10',Fe:'Si75 Si45 Mn78 Cr65 Mo65 V50 Ti70 Nb65 W75 B18 P25',Ni:'Mg15'},FID={'Al-50Cu':'r1','Al-10Mg':'r2','Al-20Si':'r3','Cu-15P':'r4'};
const REF=[];Object.entries(SPEC).forEach(([b,l])=>l.split(' ').forEach(a=>{const comp={};let nm=b;a.split('+').forEach(q=>{const m=q.match(/^([A-Z][a-z]?)([\d.]+)$/);comp[m[1]]=+m[2];nm+='-'+m[2]+m[1]});REF.push({id:FID[nm]||'m'+REF.length,name:nm,base:b,comp,src:'ref',note:'Nominal; confirm with supplier'})}));
'Mg Al Si Cu Zn Mn Fe Ni Cr Ti Sn Pb Ag Co Li Ca Sb Bi Zr V Mo Nb W Cd Be Sr Y Nd Gd Ce La B P C'.split(' ').forEach(e=>REF.push({id:'p_'+e,name:'Pure '+e+' (element)',base:'*',pure:1,el:e,comp:{[e]:100},src:'ref',note:'Pure element addition'}));
const mt=(d,b)=>d.base==b||(d.pure&&d.el!=b);
const PRE=[['A356 (Al-7Si-0.35Mg)','Al','Si 7, Mg 0.35'],['2024 (Al-4.4Cu-1.5Mg-0.6Mn)','Al','Cu 4.4, Mg 1.5, Mn 0.6'],['6061 (Al-Mg-Si-Cu-Cr)','Al','Mg 1, Si 0.6, Cu 0.28, Cr 0.2'],['7075 (Al-Zn-Mg-Cu-Cr)','Al','Zn 5.6, Mg 2.5, Cu 1.6, Cr 0.23'],['AZ31B (Mg-3Al-1Zn)','Mg','Al 3, Zn 1, Mn 0.2'],['AZ91D (Mg-9Al-0.7Zn)','Mg','Al 9, Zn 0.7, Mn 0.2'],['Brass 70/30 (Cu-30Zn)','Cu','Zn 30'],['Tin bronze (Cu-10Sn)','Cu','Sn 10'],['ZAMAK 3 (Zn-4Al)','Zn','Al 4, Mg 0.04']];
function pos(z){if(z<3)return[1,z<2?1:18];if(z<5)return[2,z-2];if(z<11)return[2,z+8];if(z<13)return[3,z-10];if(z<19)return[3,z];if(z<37)return[4,z-18];if(z<55)return[5,z-36];if(z<57)return[6,z-54];if(z<72)return[9,z-54];if(z<87)return[6,z-68];if(z<89)return[7,z-86];if(z<104)return[10,z-86];return[7,z-100]}
let USER=ld('acm_db',[]),HIST=ld('acm_hist',[]),LAST=null,EDIT=null;
const ALL=()=>REF.concat(USER);
const NAMES={Al:'Aluminium',Cu:'Copper',Mg:'Magnesium',Fe:'Iron',Zn:'Zinc',Ni:'Nickel'};
const f=(v,d=3)=>Number(v).toFixed(d);
function parseComp(s){const o={};String(s||'').split(/[,;\n]+/).forEach(p=>{p=p.trim();if(!p)return;const m=p.match(/^([A-Z][a-z]?)\s*[:=\s]\s*(\d*\.?\d+)$/);if(!m)throw new Error('Cannot read "'+p+'". Use the form: Cu 5, Mg 1');o[m[1]]=(o[m[1]]||0)+parseFloat(m[2])});return o}

/* ---------- numerical core ---------- */
function solveLS(A,b,P){const k=P.length,M=[];for(let i=0;i<k;i++){const r=[];for(let j=0;j<k;j++){let s=0;for(let q=0;q<A.length;q++)s+=A[q][P[i]]*A[q][P[j]];r.push(s+(i==j?1e-14:0))}let s=0;for(let q=0;q<A.length;q++)s+=A[q][P[i]]*b[q];r.push(s);M.push(r)}
for(let i=0;i<k;i++){let p=i;for(let r=i+1;r<k;r++)if(Math.abs(M[r][i])>Math.abs(M[p][i]))p=r;[M[i],M[p]]=[M[p],M[i]];for(let r=i+1;r<k;r++){const m=M[r][i]/M[i][i];for(let c=i;c<=k;c++)M[r][c]-=m*M[i][c]}}
const z=Array(k).fill(0);for(let i=k-1;i>=0;i--){let s=M[i][k];for(let c=i+1;c<k;c++)s-=M[i][c]*z[c];z[i]=s/M[i][i]}return z}
function nnls(A,b){const n=A[0].length;let x=Array(n).fill(0),P=[];
for(let it=0;it<300;it++){const res=b.map((v,q)=>v-A[q].reduce((s,a,j)=>s+a*x[j],0));let bj=-1,bw=1e-11;for(let j=0;j<n;j++){if(P.includes(j))continue;let w=0;for(let q=0;q<A.length;q++)w+=A[q][j]*res[q];if(w>bw){bw=w;bj=j}}
if(bj<0)break;P.push(bj);
for(let g=0;g<300;g++){const zp=solveLS(A,b,P);if(zp.every(v=>v>1e-12)){x=Array(n).fill(0);P.forEach((j,i)=>x[j]=zp[i]);break}
let al=1;P.forEach((j,i)=>{if(zp[i]<=1e-12){const a=x[j]/(x[j]-zp[i]);if(a<al)al=a}});
const xn=Array(n).fill(0);P.forEach((j,i)=>xn[j]=x[j]+al*(zp[i]-x[j]));P=P.filter(j=>xn[j]>1e-12);x=xn.map((v,j)=>P.includes(j)?v:0);if(!P.length)break}}
return x}
const recOf=(tg,el)=>{const r=tg.find(q=>q.el==el);return r?r.rec:1};
function sigma(m,tg){return Object.entries(m.comp).reduce((s,[k,v])=>s+v*recOf(tg,k),0)+m.u}
function solveSet(mats,tg){const sig=mats.map(m=>sigma(m,tg));
const A=tg.map(t=>mats.map((m,i)=>(m.comp[t.el]||0)*t.rec-t.t*sig[i]));A.push(mats.map(()=>1));const b=tg.map(()=>0).concat([1]);
const x=nnls(A,b);const res=Math.sqrt(A.reduce((s,r,q)=>s+Math.pow(r.reduce((a,c,j)=>a+c*x[j],0)-b[q],2),0));return{x,res,sig}}
function evalW(mats,wts,tg,y){const el={};let un=0;mats.forEach((m,i)=>{Object.entries(m.comp).forEach(([k,v])=>{el[k]=(el[k]||0)+v*recOf(tg,k)*y*wts[i]});un+=m.u*y*wts[i]});
const sum=Object.values(el).reduce((a,b)=>a+b,0)+un;return{el,un,final:sum}}

/* ---------- engine: params -> result ---------- */
function computeCore(p){
const er=[],sym=p.sym;
if(!sym||!ELS.has(sym))er.push('Enter a valid element symbol for the base metal (for example Ti).');
if(!(p.purity>0&&p.purity<=100))er.push('Purity must be above 0 and at most 100 wt.%.');
const impS=Object.values(p.imp).reduce((a,b)=>a+b,0);
if(p.imp[sym]!==undefined)er.push('Impurity list must not include the base metal.');Object.keys(p.imp).forEach(k=>{if(!ELS.has(k))er.push('"'+k+'" in the impurity list is not an element symbol.')});
if(p.purity+impS>100+1e-9)er.push('Purity plus known impurities ('+f(p.purity+impS,4)+'%) exceeds 100%.');
if(!p.targets.length)er.push('Add at least one alloying element to the target.');
const seen={};p.targets.forEach(t=>{if(!ELS.has(t.el))er.push('"'+t.el+'" is not a valid element symbol (for example Cu, Mg).');if(seen[t.el])er.push('Duplicate target element '+t.el);seen[t.el]=1;if(t.el==sym)er.push(t.el+' is the base metal; it is the balance, do not list it.');if(!(t.t>0))er.push('Target for '+t.el+' must be above 0.');if(!(t.rec>0&&t.rec<=100))er.push('Recovery for '+t.el+' must be above 0 and at most 100%.')});
const tsum=p.targets.reduce((a,t)=>a+t.t,0);if(tsum>=100)er.push('Alloying elements total '+f(tsum,3)+' wt.%; they must be below 100 so a balance remains.');
if(!(p.W>0))er.push('Weight must be above 0.');if(!(p.y>0&&p.y<=100))er.push('Melting yield must be above 0 and at most 100%.');
if(er.length)return{errors:er};
const tg=p.targets.map(t=>({el:t.el,t:t.t/100,rec:t.rec/100})),y=p.y/100;
const base={name:p.baseName+' base ('+p.purity+'%)',comp:Object.assign({},Object.fromEntries(Object.entries(p.imp).map(([k,v])=>[k,v/100])),{[sym]:p.purity/100}),u:1-(p.purity+impS)/100,base:1,price:p.bp};
const toMat=d=>{if(d.pure)return{name:d.name,comp:{[d.el]:1},u:0,id:d.id,raw:d,price:d.price};const c=Object.fromEntries(Object.entries(d.comp).map(([k,v])=>[k,v/100]));c[d.base]=1-Object.values(d.comp).reduce((a,b)=>a+b,0)/100;return{name:d.name,comp:c,u:0,id:d.id,raw:d,price:d.price}};
let masters,alts=[],warn=[];
if(p.auto){const cand=ALL().filter(d=>mt(d,sym)).map(toMat).filter(m=>tg.some(t=>m.comp[t.el]>0));let found=[];
const k=cand.length;for(let size=1;size<=Math.min(4,k);size++){const idx=[];(function rec(s,c){if(c.length==size){idx.push(c.slice());return}for(let i=s;i<k;i++){c.push(i);rec(i+1,c);c.pop()}})(0,[]);
idx.forEach(ix=>{const ms=ix.map(i=>cand[i]),r=solveSet([base].concat(ms),tg);if(r.res<1e-7&&r.x.slice(1).every(v=>v>1e-9)&&r.x[0]>=-1e-12){const ext=new Set();ms.forEach(m=>Object.keys(m.comp).forEach(e=>{if(e!=sym&&!seen[e])ext.add(e)}));found.push({ms,x:r.x,n:size,ext:ext.size,mx:Math.max(...r.x.slice(1)),pu:ms.filter(m=>m.raw.pure).length,tm:r.x.slice(1).reduce((q,v)=>q+v,0),cost:(p.bp&&ms.every(m=>m.price))?r.x[0]*p.bp+ms.reduce((s,m,i)=>s+r.x[i+1]*m.price,0):null})}})}
found.sort((a,b)=>a.n-b.n||a.pu-b.pu||(a.cost==null)-(b.cost==null)||a.cost-b.cost||a.ext-b.ext||a.tm-b.tm||a.mx-b.mx);alts=found.slice(0,5);
if(!found.length){const have=new Set();cand.forEach(m=>Object.keys(m.comp).forEach(e=>have.add(e)));Object.keys(base.comp).forEach(e=>have.add(e));const miss=tg.filter(t=>!have.has(t.el)).map(t=>t.el);
return{errors:['No feasible combination exists in the database for base metal '+sym+'.'+(miss.length?' No available material supplies: '+miss.join(', ')+'. Add a master alloy containing '+(miss.length>1?'these elements':'this element')+' in the database.':' The available master alloys cannot hit all targets exactly with non-negative weights (for example a co-element is carried in excess, or a target is too low for the available alloy strengths). Add a lower-strength or single-element master alloy.')]}}
const bestI=Math.min(p.alt||0,found.length-1);masters=found[bestI].ms;p._alt=bestI}
else{masters=p.masters.map(id=>ALL().find(d=>d.id==id)).filter(Boolean).map(toMat);if(!masters.length)return{errors:['Select at least one master alloy, or use automatic recommendation.']}}
const mats=[base].concat(masters),sol=solveSet(mats,tg);
if(sol.res>1e-6||sol.x[0]<-1e-12){const sup=new Set();mats.forEach(m=>Object.keys(m.comp).forEach(e=>sup.add(e)));const miss=tg.filter(t=>!sup.has(t.el)).map(t=>t.el);
return{errors:['Target cannot be reached with the selected materials (residual '+f(sol.res,6)+').'+(miss.length?' No selected material supplies: '+miss.join(', ')+'. Additional master alloy needed.':' A required weight would be negative: an element is already over-supplied by impurities or by another master alloy, or more master alloys are needed to separate the elements.')]}}
const fu=y*sol.x.reduce((s,v,i)=>s+v*sol.sig[i],0),Wg=p.W;
const C=p.mode=='A'?Wg:Wg/fu,wts=sol.x.map(v=>{const q=Math.pow(10,p.prec);return Math.round(v*C*q)/q}),ev=evalW(mats,wts,tg,y),charge=wts.reduce((a,b)=>a+b,0);
const rows=mats.map((m,i)=>({name:m.name,comp:Object.entries(m.comp).filter(([,v])=>v>0).map(([k,v])=>k+' '+f(v*100,3)).join(', ')+(m.u>1e-9?', unspec. '+f(m.u*100,3):''),wt:wts[i],pct:wts[i]/charge*100}));
const cmp=[],names=new Set([sym].concat(p.targets.map(t=>t.el)));Object.keys(ev.el).forEach(k=>names.add(k));
names.forEach(k=>{const t=k==sym?100-tsum:(p.targets.find(q=>q.el==k)||{}).t;const c=(ev.el[k]||0)/ev.final*100;const isT=t!==undefined;cmp.push({el:k,t:isT?t:null,c,d:isT?c-t:null,ok:k==sym||!isT?null:Math.abs(c-t)<=(((p.targets.find(q=>q.el==k)||{}).tol??p.tol)+1e-9)})});
const within=cmp.filter(r=>r.ok!==null).every(r=>r.ok),off=cmp.filter(r=>r.t===null&&r.c>1e-6).map(r=>r.el);
if(off.length)warn.push('Off-target elements are carried into the melt: '+off.join(', ')+'. Review whether they are acceptable.');
if(p.targets.some(t=>t.rec==100&&['Mg','Zn','Li','Ca','Pb','Cd'].includes(t.el)))warn.push('Mg and Zn volatilise in melting. 100% recovery is a theoretical assumption; enter process recovery values if known.');
if(p.prec<1)warn.push('Low weight precision can shift composition; check the difference column.');rows.slice(1).forEach(r=>{if(r.pct>20)warn.push(r.name+' is '+f(r.pct,1)+'% of the charge. Master alloy additions above about 20% are rarely practical; consider a stronger master alloy or a pure element.')});
const inEl={};mats.forEach((m,i)=>Object.entries(m.comp).forEach(([k,v])=>{inEl[k]=(inEl[k]||0)+v*wts[i]}));let sel=0;Object.entries(inEl).forEach(([k,v])=>{sel+=(1-recOf(tg,k))*y*v});const yl=charge*(1-y),loss=charge-ev.final;const contr=cmp.map(r=>({el:r.el,v:mats.map((m,i)=>(m.comp[r.el]||0)*recOf(tg,r.el)*y*wts[i])}));
return{rows,cmp,within,warn,alts,altI:p._alt,sym,C:charge,allow:charge*(1+p.allow/100),final:ev.final,cost:(p.bp&&mats.every(m=>m.price))?mats.reduce((s,m,i)=>s+wts[i]/1000*m.price,0):null,loss,yl,sel,contr,matNames:mats.map(m=>m.name),dev:ev.final-p.W,un:ev.un,unPct:ev.un/ev.final*100,check:Math.abs(loss-(yl+sel)),p,infeasible:false,masterNames:masters.map(m=>m.name)}}

/* ---------- form <-> params ---------- */
const U=()=>$('#un').value=='kg'?1000:1;
function addRow(el='',t='',rc='100'){const d=document.createElement('div');d.className='tr';d.innerHTML='<input class="te" placeholder="Cu" value="'+E(el)+'"><input class="tv" type="text" placeholder="wt.% or min-max" value="'+E(t)+'"><input class="tc" type="number" step="any" min="0" max="100" value="'+E(rc)+'"><button class="x" title="Remove">&times;</button>';d.querySelector('.x').onclick=()=>{d.remove();bal();mlist()};d.querySelectorAll('input').forEach(i=>i.oninput=()=>{bal();if(i.classList.contains('te'))mlist()});$('#rows').appendChild(d);bal();return d}
function bal(){const sy=curSym(),T=$$('.tv').reduce((a,i)=>a+(pT(i.value).t||0),0),pu=parseFloat($('#pu').value),m=[];let im=0;try{im=Object.values(parseComp($('#im').value)).reduce((a,b)=>a+b,0)}catch(e){}
if(!(pu>0&&pu<=100))m.push('Purity must be above 0 and at most 100 wt.%.');else if(pu+im>100+1e-9)m.push('Purity ('+pu+'%) plus known impurities ('+f(im,4)+'%) is '+f(pu+im,4)+'%, which is over 100%. At this purity the known impurities can total at most '+f(100-pu,4)+'%.');
if(T>=100)m.push('Alloying elements add up to '+f(T,3)+' wt.%. They must stay below 100 so the base metal keeps a balance.');
$('#bal').innerHTML='Alloy total '+f(T,3)+' wt.% | Balance ('+E(sy||'?')+'): '+f(100-T,3)+' wt.%';$('#bal').className='pill '+(T>=100?'bad':'');$('#vmsg').innerHTML=m.map(x=>'<div class="err">'+E(x)+'</div>').join('');ptu()}
function ptb(){$('#pt').innerHTML=ELS_S.map((e,i)=>'<button class="el" data-s="'+e+'" style="grid-area:'+pos(i+1).join('/')+'">'+e+'</button>').join('')}
function ptu(){const sy=curSym(),h=$$('.te').map(i=>i.value.trim());$$('.el').forEach(b=>{const e=b.dataset.s;b.classList.toggle('on',h.includes(e));b.classList.toggle('bs',e==sy);b.disabled=NOPE.has(e)||e==sy})}
function selch(){const a=document.querySelector('[name=sel]:checked').value=='auto';$('#mlist').style.display=a?'none':'';$('#mnote').textContent=a?'The solver picks the simplest master alloys (or pure elements) for this base metal and your elements.':'Master alloys that supply your elements are listed first. Only those matching the base metal are shown.'}
function pT(s){s=String(s).trim();const m=s.match(/^(\d*\.?\d+)\s*[-–]\s*(\d*\.?\d+)$/);if(m){const a=+m[1],b=+m[2];return{t:(a+b)/2,tol:Math.abs(b-a)/2}}return{t:s===''?NaN:Number(s),tol:null}}
function curSym(){const v=$('#bs').value;return v=='X'?$('#csy').value.trim():v}
function raw(){return{bs:$('#bs').value,cn:$('#cn').value,csy:$('#csy').value,pu:$('#pu').value,im:$('#im').value,rows:$$('#rows .tr').map(r=>[r.querySelector('.te').value,r.querySelector('.tv').value,r.querySelector('.tc').value]),tol:$('#tol').value,sel:document.querySelector('[name=sel]:checked').value,mc:$$('.mc:checked').map(c=>c.value),wm:document.querySelector('[name=wm]:checked').value,wt:$('#wt').value,un:$('#un').value,yl:$('#yl').value,pr:$('#pr').value,al:$('#al').value,bp:$('#bp').value}}
function setRaw(r){$('#bs').value=r.bs;$('#cn').value=r.cn;$('#csy').value=r.csy;$('#pu').value=r.pu;$('#im').value=r.im;$('#rows').innerHTML='';r.rows.forEach(x=>addRow(...x));$('#tol').value=r.tol;document.querySelector('[name=sel][value='+r.sel+']').checked=true;document.querySelector('[name=wm][value='+r.wm+']').checked=true;$('#wt').value=r.wt;$('#un').value=r.un;$('#yl').value=r.yl;$('#pr').value=r.pr;$('#al').value=r.al;$('#bp').value=r.bp||'';bsch();mlist(r.mc);selch()}
function toParams(r,alt){const sym=r.bs=='X'?r.csy.trim():r.bs;return{sym,baseName:r.bs=='X'?r.cn:NAMES[r.bs],purity:parseFloat(r.pu),imp:parseComp(r.im),targets:r.rows.filter(x=>x[0].trim()||x[1]!=='').map(x=>{const q=pT(x[1]);return{el:x[0].trim(),t:q.t,tol:q.tol,rec:parseFloat(x[2])}}),tol:parseFloat(r.tol)||0,auto:r.sel=='auto',masters:r.mc,mode:r.wm,W:parseFloat(r.wt)*(r.un=='kg'?1000:1),y:parseFloat(r.yl),prec:Math.max(0,Math.min(6,parseInt(r.pr)||0)),allow:parseFloat(r.al)||0,bp:parseFloat(r.bp)||null,alt:alt||0}}
function bsch(){const x=$('#bs').value=='X';$('#cu').style.display=$('#cs').style.display=x?'':'none';bal();mlist()}
function mlist(keep){const sym=curSym(),k=keep||$$('.mc:checked').map(c=>c.value),tl=$$('.te').map(i=>i.value.trim()),a=ALL().filter(d=>mt(d,sym)).sort((x,y)=>!!x.pure-!!y.pure),rel=d=>k.includes(d.id)||Object.keys(d.comp).some(e=>tl.includes(e));
const it=d=>'<label class="chk"><input type="checkbox" class="mc" value="'+d.id+'"'+(k.includes(d.id)?' checked':'')+'><span><b>'+E(d.name)+'</b> <span class="pill">'+(d.pure?'Pure element':d.src=='ref'?'Nominal reference':'User-entered')+'</span><br><span class="mu">'+E(Object.entries(d.comp).map(([e,v])=>e+' '+v).join(', '))+(d.pure?'':', '+d.base+' balance')+(d.supplier?' | '+E(d.supplier):'')+'</span></span></label>',A=a.filter(rel),B=a.filter(d=>!rel(d));
$('#mlist').innerHTML=a.length?(A.length?A.map(it).join(''):'<div class="warn">Add target elements above to see the master alloys that supply them.</div>')+(B.length?'<details'+(A.length?'':' open')+'><summary class="mu">Other master alloys and pure elements for '+E(sym)+' ('+B.length+')</summary>'+B.map(it).join('')+'</details>':''):'<div class="warn">No master alloys in the database for base metal '+E(sym||'?')+'. Add one under Master Alloy Database.</div>'}

/* ---------- results ---------- */
function run(alt){const r=raw();let p;try{p=toParams(r,alt)}catch(e){$('#out').innerHTML='<div class="err">'+E(e.message)+'</div>';return}
if(isNaN(p.purity))return $('#out').innerHTML='<div class="err">Enter a numeric purity.</div>';
if(p.targets.some(t=>!t.el||isNaN(t.t)||isNaN(t.rec)))return $('#out').innerHTML='<div class="err">Every target row needs an element symbol, a wt.% and a recovery value.</div>';
const R=computeCore(p);if(R.errors){LAST=null;$('#out').innerHTML=R.errors.map(e=>'<div class="err"><b>Calculation infeasible or invalid.</b> '+E(e)+'</div>').join('');return}
R.raw=r;LAST=R;const u=r.un,d=U(),W=v=>f(v/d,Math.max(2,p.prec))+' '+u;
let h='<div class="card"><h2>Results dashboard</h2><div class="kpi"><div>Furnace charge<b>'+W(R.C)+'</b></div><div>Estimated final metal<b>'+W(R.final)+'</b></div><div>Melting losses<b>'+W(R.loss)+'</b></div><div>Charge incl. allowance<b>'+W(R.allow)+'</b></div></div>';
h+='<p>Status: '+(R.within?'<b class="ok">Target composition achieved within &plusmn;'+p.tol+' wt.%</b>':'<b class="bad">Outside tolerance</b> (rounding or recovery effects)')+' &nbsp;<span class="pill">'+(p.mode=='A'?'Mode A: fixed charge':'Mode B: final weight, charge = final / effective yield')+'</span></p>';
if(p.auto&&R.alts.length>1)h+='<div class="row noprint"><span class="mu">Ranked solutions:</span>'+R.alts.map((a,i)=>'<button class="btn '+(i==R.altI?'':'s')+'" data-a="'+i+'">#'+(i+1)+': '+E(a.ms.map(m=>m.name).join(' + '))+'</button>').join('')+'</div>';
if(R.cost!=null)h+='<p>Estimated material cost: <b>'+f(R.cost,2)+'</b> (from the prices you entered, per kg)</p>';else if(p.bp)h+='<p class="mu">Cost not shown: every selected material needs a price in the database.</p>';
R.warn.forEach(w=>h+='<div class="warn">'+E(w)+'</div>');
h+='<h3>A. Charge materials</h3><div class="w"><table><tr><th>Material</th><th>Composition wt.%</th><th>Weight</th><th>% of charge</th></tr>'+R.rows.map(x=>'<tr><td>'+E(x.name)+'</td><td>'+E(x.comp)+'</td><td><b>'+W(x.wt)+'</b></td><td>'+f(x.pct,2)+'</td></tr>').join('')+'</table></div>';
h+='<h3>B. Final chemical composition</h3><div class="w"><table><tr><th>Element</th><th>Target wt.%</th><th>Calculated wt.%</th><th>Difference</th><th></th></tr>'+R.cmp.map(x=>'<tr><td>'+x.el+(x.el==R.sym?' (balance)':'')+'</td><td>'+(x.t===null?'-':f(x.t,4))+'</td><td>'+f(x.c,4)+'</td><td>'+(x.d===null?'-':(x.d>=0?'+':'')+f(x.d,4))+'</td><td>'+(x.ok===null?'':x.ok?'<span class="ok">in tol.</span>':'<span class="bad">out</span>')+'</td></tr>').join('')+'<tr><td>Unspecified impurities</td><td>-</td><td>'+f(R.unPct,4)+'</td><td>-</td><td></td></tr></table></div>';
h+='<h3>C. Mass balance</h3><div class="w"><table><tr><td>Total furnace charge</td><td>'+W(R.C)+'</td></tr><tr><td>Estimated final metal</td><td>'+W(R.final)+'</td></tr><tr><td>Estimated melting losses (charge &minus; final)</td><td>'+W(R.loss)+'</td></tr><tr><td>&nbsp;&nbsp;of which overall yield loss</td><td>'+W(R.yl)+'</td></tr><tr><td>&nbsp;&nbsp;of which selective element loss</td><td>'+W(R.sel)+'</td></tr><tr><td>Unspecified impurities in final metal</td><td>'+W(R.un)+'</td></tr>'+(p.mode=='B'?'<tr><td>Required final weight / deviation after rounding</td><td>'+W(p.W)+' / '+(R.dev>=0?'+':'')+f(R.dev,4)+' g</td></tr>':'')+'<tr><td>Independent check: loss &minus; (yield loss + selective loss)</td><td class="'+(R.check<1e-6?'ok':'bad')+'">'+R.check.toExponential(2)+' g '+(R.check<1e-6?'(closed)':'(not closed)')+'</td></tr></table></div>';
h+='<h3>Element contributions by material (g surviving in final metal)</h3><div class="w"><table><tr><th>Element</th>'+R.matNames.map(n=>'<th>'+E(n)+'</th>').join('')+'<th>Total</th></tr>'+R.contr.map(c=>'<tr><td>'+c.el+'</td>'+c.v.map(v=>'<td>'+f(v,3)+'</td>').join('')+'<td><b>'+f(c.v.reduce((a,b)=>a+b,0),3)+'</b></td></tr>').join('')+'</table></div>';
h+='<h3>D. Target vs calculated</h3>'+chart(R)+'<div class="row noprint"><button class="btn" id="sh">Save to history</button><button class="btn s" id="cs_">Show CSV</button><input id="nw" type="number" step="any" style="width:140px" placeholder="new weight"><button class="btn s" id="rc">Recalculate with new weight</button></div><div id="csvb"></div>';
h+='<h3>Assumptions</h3><ul class="mu"><li>Yield '+p.y+'% applied to all materials; extra element recovery applied only where entered ('+p.targets.map(t=>t.el+' '+t.rec+'%').join(', ')+').</li><li>Master alloy balance is the stated base metal; composition values are those shown in the database.</li><li>Weights rounded to '+p.prec+' decimals in g; composition recomputed from the rounded weights.</li></ul></div>';
$('#out').innerHTML=h;$$('[data-a]').forEach(b=>b.onclick=()=>run(+b.dataset.a));$('#sh').onclick=()=>{HIST.unshift({t:new Date().toLocaleString(),raw:r,sum:R.masterNames.join(' + ')+' | charge '+W(R.C)});HIST=HIST.slice(0,50);sv('acm_hist',HIST);hist();$('#sh').textContent='Saved'};
$('#cs_').onclick=()=>{const c='Alloy Composition and Melting Charge Calculator\nBase,'+R.sym+' '+p.purity+'%\nMode,'+p.mode+'\nYield %,'+p.y+'\nCharge (g),'+f(R.C,4)+'\nFinal (g),'+f(R.final,4)+'\n\nMaterial,Weight (g),% of charge\n'+R.rows.map(x=>'"'+x.name+'",'+x.wt+','+f(x.pct,3)).join('\n')+'\n\nElement,Target wt.%,Calculated wt.%,Difference\n'+R.cmp.map(x=>[x.el,x.t===null?'':x.t,f(x.c,4),x.d===null?'':f(x.d,4)].join(',')).join('\n');$('#csvb').innerHTML='<textarea rows="9" readonly>'+E(c)+'</textarea><button class="btn s" id="cc">Copy</button>';$('#cc').onclick=()=>{try{navigator.clipboard.writeText(c);$('#cc').textContent='Copied'}catch(e){$('#csvb textarea').select()}}};
$('#rc').onclick=()=>{const v=parseFloat($('#nw').value);if(v>0){$('#wt').value=v;run()}else $('#nw').focus()}}
function chart(R){const rows=R.cmp,mx=Math.max(...rows.map(r=>Math.max(r.c,r.t||0))),H=rows.length*44+30;let s='<svg viewBox="0 0 640 '+H+'" width="100%" role="img" aria-label="Target versus calculated composition"><g font-size="12" fill="currentColor">';
rows.forEach((r,i)=>{const y=i*44+8,w1=(r.t||0)/mx*440,w2=r.c/mx*440;s+='<text x="0" y="'+(y+18)+'">'+r.el+'</text><rect x="50" y="'+y+'" width="'+w1+'" height="14" rx="3" fill="#8b7cff"/><text x="'+(56+w1)+'" y="'+(y+11)+'">'+(r.t===null?'':f(r.t,3))+'</text><rect x="50" y="'+(y+17)+'" width="'+w2+'" height="14" rx="3" fill="#22d3ee"/><text x="'+(56+w2)+'" y="'+(y+28)+'">'+f(r.c,3)+'</text>'});
return s+'<rect x="50" y="'+(H-14)+'" width="10" height="10" fill="#8b7cff"/><text x="65" y="'+(H-5)+'">Target</text><rect x="130" y="'+(H-14)+'" width="10" height="10" fill="#22d3ee"/><text x="145" y="'+(H-5)+'">Calculated</text></g></svg>'}

/* ---------- database, history, tests, nav ---------- */
function dbv(){const q=$('#dq').value.toLowerCase(),fl=$('#df').value,bases=[...new Set(ALL().filter(d=>!d.pure).map(d=>d.base))];$('#df').innerHTML='<option value="">All</option>'+bases.map(b=>'<option'+(b==fl?' selected':'')+'>'+b+'</option>').join('');
const a=ALL().filter(d=>(!fl||mt(d,fl))&&(d.name+d.base+(d.supplier||'')).toLowerCase().includes(q));
$('#dt').innerHTML='<table><tr><th>Name</th><th>Base</th><th>Composition</th><th>Source</th><th>Notes</th><th></th></tr>'+a.map(d=>'<tr><td>'+E(d.name)+'</td><td>'+(d.pure?'Any':d.base)+'</td><td>'+E(Object.entries(d.comp).map(([e,v])=>e+' '+v).join(', '))+'</td><td>'+(d.src=='ref'?'Nominal reference':'User-entered'+(d.supplier?': '+E(d.supplier):''))+'</td><td>'+E(d.note||d.notes||'')+'</td><td>'+(d.src=='ref'?'':'<button class="btn s" data-e="'+d.id+'">Edit</button> <button class="x" data-d="'+d.id+'">Delete</button>')+'</td></tr>').join('')+'</table>';
$$('[data-d]').forEach(b=>b.onclick=()=>{USER=USER.filter(d=>d.id!=b.dataset.d);sv('acm_db',USER);dbv();mlist()});
$$('[data-e]').forEach(b=>b.onclick=()=>{const d=USER.find(x=>x.id==b.dataset.e);EDIT=d.id;$('#dn').value=d.name;$('#db_').value=d.base;$('#dc').value=Object.entries(d.comp).map(([e,v])=>e+' '+v).join(', ');$('#ds').value=d.supplier||'';$('#dno').value=d.notes||'';$('#dpr').value=d.price||'';$('#dh').textContent='Edit master alloy'})}
function dclear(){EDIT=null;['dn','db_','dc','ds','dno','dpr'].forEach(i=>$('#'+i).value='');$('#dh').textContent='Add custom master alloy'}
function dsave(){const m=$('#dmsg');try{const name=$('#dn').value.trim(),base=$('#db_').value.trim(),comp=parseComp($('#dc').value);if(!name||!ELS.has(base))throw new Error('Enter a name and a valid base metal symbol.');if(!Object.keys(comp).length)throw new Error('Enter at least one alloying element.');const bad=Object.keys(comp).find(e=>!ELS.has(e));if(bad)throw new Error('"'+bad+'" is not an element symbol.');if(comp[base])throw new Error('Do not list the base metal; it takes the balance.');const s=Object.values(comp).reduce((a,b)=>a+b,0);if(s>=100)throw new Error('Alloying elements total '+s+' wt.%; they must be below 100.');
const o={id:EDIT||'u'+Date.now(),name,base,comp,src:'user',supplier:$('#ds').value,notes:$('#dno').value,price:parseFloat($('#dpr').value)||null};if(EDIT)USER=USER.map(d=>d.id==EDIT?o:d);else USER.push(o);sv('acm_db',USER);dclear();dbv();mlist();m.innerHTML='<span class="ok">Saved.</span>'}catch(e){m.innerHTML='<div class="err">'+E(e.message)+'</div>'}}
function hist(){$('#hl').innerHTML=HIST.length?HIST.map((h,i)=>'<div class="chk"><span style="flex:1"><b>'+E(h.t)+'</b><br><span class="mu">'+E(h.sum)+'</span></span><button class="btn s" data-l="'+i+'">Load</button><button class="x" data-x="'+i+'">&times;</button></div>').join(''):'<span class="mu">No saved calculations yet.</span>';
$$('[data-l]').forEach(b=>b.onclick=()=>{setRaw(HIST[b.dataset.l].raw);nav('calc');run()});$$('[data-x]').forEach(b=>b.onclick=()=>{HIST.splice(b.dataset.x,1);sv('acm_hist',HIST);hist()})}
function nav(v){$$('.view').forEach(s=>s.classList.toggle('on',s.id=='v-'+v));$$('nav button').forEach(b=>b.classList.toggle('on',b.dataset.v==v))}
function tests(){const base={sym:'Al',baseName:'Aluminium',purity:100,imp:{},targets:[{el:'Cu',t:5,rec:100},{el:'Mg',t:1,rec:100}],tol:0.05,auto:false,masters:['r1','r2'],mode:'B',W:1000,y:100,prec:4,allow:0,alt:0};
const P=o=>Object.assign({},JSON.parse(JSON.stringify(base)),o),w=(R,n)=>R.rows.find(x=>x.name.startsWith(n)).wt,near=(a,b,t)=>Math.abs(a-b)<=t;
const T=[['Al-5Cu-1Mg manual, 1000 g: 800 / 100 / 100 g',()=>{const R=computeCore(P({}));return near(w(R,'Aluminium'),800,.01)&&near(w(R,'Al-50Cu'),100,.01)&&near(w(R,'Al-10Mg'),100,.01)}],
['Mass balance closes (error < 1e-6 g)',()=>computeCore(P({})).check<1e-6],
['99.99% purity: Al = 93.992 wt.%, unspecified 0.008 wt.%',()=>{const R=computeCore(P({purity:99.99}));return near(R.cmp.find(x=>x.el=='Al').c,93.992,.002)&&near(R.unPct,0.008,.0005)}],
['Mode B with 95% yield: charge = 1052.63 g',()=>near(computeCore(P({y:95})).C,1000/.95,.02)],
['Mode A fixed 2000 g: final = 2000 g, Cu = 200 g in Al-50Cu',()=>{const R=computeCore(P({mode:'A',W:2000}));return near(R.final,2000,.01)&&near(w(R,'Al-50Cu'),200,.02)}],
['Automatic selection finds Al-50Cu + Al-10Mg',()=>{const R=computeCore(P({auto:true}));return !R.errors&&R.masterNames.length==2&&R.masterNames.includes('Al-50Cu')&&R.masterNames.includes('Al-10Mg')}],
['Mg recovery 80%: Mg master above 100 g and Mg still 1.00 wt.%',()=>{const R=computeCore(P({targets:[{el:'Cu',t:5,rec:100},{el:'Mg',t:1,rec:80}]}));return w(R,'Al-10Mg')>100&&near(R.cmp.find(x=>x.el=='Mg').c,1,.001)}],
['Range 4.2-5.0 Cu: solved at 4.6 and accepted within the +-0.4 range',()=>{const R=computeCore(P({targets:[{el:'Cu',t:4.6,tol:.4,rec:100}],masters:['r1'],tol:0}));return !R.errors&&R.within}],['Auto ranking picks the cheaper of two equal-size solutions',()=>{const s0=USER;USER=[{id:'t1',name:'CuA',base:'Al',comp:{Cu:50},price:20},{id:'t2',name:'CuB',base:'Al',comp:{Cu:50},price:10}];try{const R=computeCore(P({auto:true,bp:2,targets:[{el:'Cu',t:5,rec:100}]}));return !R.errors&&R.masterNames[0]=='CuB'}finally{USER=s0}}],['Independent loss check closes with 92% yield and 80% Mg recovery',()=>{const R=computeCore(P({y:92,targets:[{el:'Cu',t:5,rec:100},{el:'Mg',t:1,rec:80}]}));return !R.errors&&R.check<1e-6&&R.loss>0&&near(R.yl+R.sel,R.loss,1e-6)}],['Invalid element symbol is rejected',()=>!!computeCore(P({targets:[{el:'cu',t:5,rec:100}]})).errors],['Infeasible: Zn target with only Al-50Cu selected is rejected',()=>!!computeCore(P({targets:[{el:'Zn',t:5,rec:100}],masters:['r1']})).errors],['Automatic mode uses pure Zn for Al-5Zn: 50 g',()=>{const R=computeCore(P({auto:true,targets:[{el:'Zn',t:5,rec:100}]}));return !R.errors&&near(w(R,'Pure Zn'),50,.01)}],['Purity above 100% and non-element symbols are rejected',()=>!!computeCore(P({purity:100.5})).errors&&!!computeCore(P({targets:[{el:'Xx',t:1,rec:100}]})).errors],['Auto Al-7Si-0.35Mg with 8 candidates stays 2 materials',()=>{const R=computeCore(P({auto:true,targets:[{el:'Si',t:7,rec:100},{el:'Mg',t:.35,rec:100}]}));return !R.errors&&R.masterNames.length==2&&R.check<1e-6}],
['Infeasible: Cu 60 wt.% with Al-50Cu alone is rejected',()=>!!computeCore(P({targets:[{el:'Cu',t:60,rec:100}],masters:['r1']})).errors],
['Invalid: purity + impurities above 100% is rejected',()=>!!computeCore(P({purity:99.9,imp:{Fe:0.5}})).errors],
['Copper system: Cu-15P gives P = 0.30 wt.% in Cu-0.3P',()=>{const R=computeCore(P({sym:'Cu',baseName:'Copper',targets:[{el:'P',t:0.3,rec:100}],masters:['r4']}));return !R.errors&&near(w(R,'Cu-15P'),20,.01)}]];
$('#tr_').innerHTML=T.map(([n,fn])=>{let ok=false;try{ok=!!fn()}catch(e){}return '<div class="'+(ok?'ok':'bad')+'">'+(ok?'PASS':'FAIL')+' &nbsp;'+E(n)+'</div>'}).join('')}

$$('nav button').forEach(b=>b.onclick=()=>nav(b.dataset.v));
$('#bs').onchange=bsch;$('#csy').oninput=()=>{bal();mlist()};$('#addr').onclick=()=>addRow();$('#go').onclick=()=>run();
$('#rs').onclick=()=>{setRaw({bs:'Al',cn:'Custom',csy:'',pu:'99.99',im:'',rows:[['Cu','5','100'],['Mg','1','100']],tol:'0.05',sel:'man',mc:[],wm:'B',wt:'1000',un:'g',yl:'100',pr:'2',al:'0'});$('#out').innerHTML=''};
$('#dsave').onclick=dsave;$('#dcancel').onclick=dclear;$('#dq').oninput=dbv;$('#df').onchange=dbv;$('#rt').onclick=tests;
ptb();$('#qa').innerHTML='<option value="">Choose a standard alloy...</option>'+PRE.map((q,i)=>'<option value="'+i+'">'+q[0]+'</option>').join('');
$('#qa').onchange=()=>{const q=PRE[$('#qa').value];if(!q)return;$('#bs').value=q[1];$('#rows').innerHTML='';Object.entries(parseComp(q[2])).forEach(([e,v])=>addRow(e,String(v),'100'));$('#qa').value='';bsch()};
$('#pt').onclick=e=>{const b=e.target.closest('.el');if(!b||b.disabled)return;const e1=b.dataset.s,R=$$('#rows .tr'),hit=R.find(r=>r.querySelector('.te').value.trim()==e1);if(hit)hit.remove();else{const em=R.find(r=>!r.querySelector('.te').value.trim()&&r.querySelector('.tv').value==='');(em||addRow()).querySelector('.te').value=e1}bal();mlist()};
$$('[name=sel]').forEach(r=>r.onchange=selch);$('#pu').oninput=$('#im').oninput=bal;
$('#rs').click();dbv();hist();
</script></body></html>
