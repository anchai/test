<!doctype html>
<html lang="th"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Bottle Layer Analyzer</title>
<style>
:root{color-scheme:light;--bg:#eef2f4;--card:#fff;--ink:#132a3a;--mute:#5b6f7d;--line:#cbd6dd;--acc:#0b6e8a;--ok:#17794a;--ng:#c02d2d}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#0f1a22;--card:#172732;--ink:#e6eef2;--mute:#9db0bc;--line:#2e4453;--acc:#3aa9c6;--ok:#4cc98a;--ng:#ff7b72}}
*{box-sizing:border-box}[hidden]{display:none!important}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 Sarabun,"Leelawadee UI",sans-serif}
header,main{max-width:760px;margin:auto;padding:10px}h1{font-size:20px;margin:0}h2{font-size:16px;margin:0 0 8px}
nav{display:flex;gap:4px;overflow-x:auto;margin-top:8px}
button,input,select,textarea,.btn{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:6px;padding:8px;max-width:100%}
button,.btn{cursor:pointer;white-space:nowrap}.on,.pri{background:var(--acc);border-color:var(--acc);color:#fff}
section{background:var(--card);border-radius:10px;padding:12px;margin-bottom:10px}
.g{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:8px}label{font-size:13px;color:var(--mute);display:block}label>input,label>select,label>textarea{display:block;width:100%}
.row{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0;align-items:center}
canvas{width:100%;display:block;background:#222;border-radius:6px;touch-action:none}
.wall{display:flex;height:34px;border:1px solid var(--ink);margin:8px 0}.wall div{color:#fff;text-align:center;overflow:hidden;font-size:13px;line-height:32px}
.scroll{overflow-x:auto}table{border-collapse:collapse;width:100%;font-size:13px}td,th{border-bottom:1px solid var(--line);padding:5px;text-align:left;white-space:nowrap}
.PASS{color:var(--ok);font-weight:700}.FAIL{color:var(--ng);font-weight:700}.warn{color:var(--ng);font-size:13px}.note{color:var(--mute);font-size:13px}
.big{font-size:26px;font-weight:700}
.po{display:none}@media print{.po{display:block}table{font-size:11px}img{max-height:105mm;object-fit:contain}nav,.noprint,header{display:none}body{background:#fff;color:#000}}
</style></head><body>
<header><h1>Bottle Layer Analyzer</h1><div class="note">Preliminary Inspection ไม่ใช้แทนผล Lab หรือการปล่อยสินค้า</div><nav id="nav"></nav></header>
<main>
<div id="p0"></div>
<div id="p1" hidden>
<section><h2>ข้อมูลการผลิต</h2><div class="g" id="form"></div></section>
<section><h2>ภาพหน้าตัด</h2>
<div class="row"><label class="btn pri">ถ่ายภาพ<input type="file" accept="image/*" capture="environment" hidden onchange="load(this)"></label><label class="btn">เลือกจาก Gallery<input type="file" accept="image/*" hidden onchange="load(this)"></label></div>
<canvas id="cv" width="900" height="700"></canvas>
<div class="row"><button onclick="zoom(1.5)">ซูม +</button><button onclick="zoom(1/1.5)">ซูม −</button><button onclick="fit()">พอดีจอ</button><button class="pri" onclick="detect()">หาเส้นโค้งอัตโนมัติ</button><button onclick="rotate()">หมุน 90°</button><button onclick="drawMode()">วาดเส้นเอง</button><button onclick="nextLine()">เส้นถัดไป</button><button onclick="detect()">รีเซตเส้น (ภาพเดิม)</button><button onclick="restart()">ตรวจใหม่ (ล้างภาพ)</button></div>
<div class="g"><label>ความสว่าง<input type="range" id="br" min="50" max="200" value="100" oninput="flt()"></label><label>Contrast<input type="range" id="ct" min="50" max="250" value="100" oninput="flt()"></label></div>
<div class="row"><label>Calibration: ระยะอ้างอิงจริง (mm)<input id="mm" type="number" step="any" min="0"></label><button onclick="calStart()">วางเส้นอ้างอิง</button><button onclick="calSet()">ยืนยันสเกล</button></div>
<div class="note">หันผนังด้านที่วัดไว้ด้านบน · แตะบนเส้นขอบนอกเพื่อเพิ่ม/ลบจุดวัด · ลากจุดบนเส้นเพื่อแก้ให้ตรงรอยต่อ</div><div id="q" class="warn"></div></section>
<section><h2>ผลการตรวจ</h2><div id="res"></div><div class="row"><label><input type="checkbox" id="ck"> ตรวจตำแหน่งเส้นบนภาพแล้ว</label><button class="pri" onclick="save()">บันทึกผล</button></div></section>
</div>
<div id="p2" hidden></div><div id="p3" hidden></div>
</main>
<script>
const ask=async t=>confirm(t),say=t=>alert(t);
const $=id=>document.getElementById(id),esc=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const NAMES={2:['Outer','Inner'],3:['Outer','Middle','Inner']},COL=['#0b6e8a','#b7791f','#7a4fa3'];
const F=[['machine','Machine No.'],['product','Product / Model'],['color','Color'],['material','Resin / Material'],['n','ชนิด Layer'],['pos','ตำแหน่งวัด'],['made','วันเวลาผลิต','datetime-local'],['operator','Operator'],['lot','Lot / Batch'],['rpm','Screw RPM','number'],['speed','Extrusion Speed','number'],['temp','Temperature Zone'],['parison','Parison Program']];
let cfg={machine:[],product:[],color:[],material:[],spec:{'*|2':[[20,15,25],[80,75,85]]}};
try{cfg=JSON.parse(localStorage.bla_cfg)||cfg}catch(e){}
const saveCfg=()=>{try{localStorage.bla_cfg=JSON.stringify(cfg)}catch(e){alert('บันทึกการตั้งค่าไม่ได้')}};
let db,recs=[];
const tx=(mode,fn)=>new Promise((ok,no)=>{const t=db.transaction('r',mode),q=fn(t.objectStore('r'));t.oncomplete=()=>ok(q&&q.result);t.onerror=t.onabort=()=>no(t.error)});
async function reload(){recs=(await tx('readonly',s=>s.getAll())).sort((a,b)=>b.id-a.id)}

/* curved-boundary geometry (no DOM) */
function spline(c){const o=[];for(let i=0;i<c.length-1;i++){const a=c[i-1]||c[i],b=c[i],d=c[i+1],e=c[i+2]||d;for(let j=0;j<20;j++){const t=j/20,f=k=>.5*(2*b[k]+(d[k]-a[k])*t+(2*a[k]-5*b[k]+4*d[k]-e[k])*t*t+(3*b[k]-a[k]-3*d[k]+e[k])*t*t*t);o.push({x:f('x'),y:f('y')})}}o.push(c[c.length-1]);return o}
function across(C,u){const S=C.map(spline),o=S[0],i=Math.round(u*(o.length-1)),p=o[i],a=o[Math.max(0,i-4)],b=o[Math.min(o.length-1,i+4)],l=Math.hypot(b.x-a.x,b.y-a.y)||1;let nx=-(b.y-a.y)/l,ny=(b.x-a.x)/l;
const z=S[S.length-1][Math.floor(S[S.length-1].length/2)];if(nx*(z.x-p.x)+ny*(z.y-p.y)<0){nx=-nx;ny=-ny}
const hit=[p];let prev=0;for(const s of S.slice(1)){let best=null;for(let k=1;k<s.length;k++){const q=s[k-1],r=s[k],ex=r.x-q.x,ey=r.y-q.y,den=nx*ey-ny*ex;if(!den)continue;const t=((q.x-p.x)*ey-(q.y-p.y)*ex)/den,v=((q.x-p.x)*ny-(q.y-p.y)*nx)/den;if(v>=0&&v<=1&&t>0&&(best===null||t<best))best=t}
if(best===null||best<=prev)return null;prev=best;hit.push({x:p.x+nx*best,y:p.y+ny*best})}return hit}
/* trace wall: outer edge per column, then the n strongest colour edges along each inward normal */
function trace(pix,n){const W=pix.width,H=pix.height,d=pix.data,px=(x,y)=>{const o=(Math.max(0,Math.min(H-1,Math.round(y)))*W+Math.max(0,Math.min(W-1,Math.round(x))))*4;return[d[o],d[o+1],d[o+2]]},df=(a,b)=>Math.hypot(a[0]-b[0],a[1]-b[1],a[2]-b[2]),med=a=>[...a].sort((p,q)=>p-q)[a.length>>1];
let O=[];for(let i=0;i<41;i++){const x=W*(.05+.9*i/40),bg=px(x,4);let y=8;while(y<H*.85&&!(df(px(x,y),bg)>40&&df(px(x,y+4),bg)>40))y+=2;if(y<H*.85)O.push({x,y})}
O=O.filter((p,i)=>Math.abs(p.y-med(O.slice(Math.max(0,i-3),i+4).map(q=>q.y)))<H*.03);if(O.length<12)return null;
const h=Math.max(3,Math.round(H/400)),rows=[];
O.forEach((p,i)=>{const a=O[Math.max(0,i-3)],b=O[Math.min(O.length-1,i+3)],l=Math.hypot(b.x-a.x,b.y-a.y),nx=-(b.y-a.y)/l,ny=(b.x-a.x)/l,prof=[];
for(let t=0;t<H*.45;t++){const s=[0,0,0];for(let w=-3;w<=3;w++){const c=px(p.x+nx*t-ny*w,p.y+ny*t+nx*w);for(let k=0;k<3;k++)s[k]+=c[k]/7}prof.push(s)}
const g=prof.map((_,t)=>{if(t<h+4||t>=prof.length-h)return 0;const m=[0,0,0];for(let j=1;j<=h;j++)for(let k=0;k<3;k++)m[k]+=(prof[t+j][k]-prof[t-j][k])/h;return Math.hypot(...m)});
const pk=[];g.forEach((v,t)=>{if(v>10&&v>=g[t-1]&&v>g[t+1])pk.push([v,t])});pk.sort((u,v)=>v[0]-u[0]);const pick=[];for(const [,t] of pk){if(pick.every(q=>Math.abs(q-t)>Math.max(12,3*h)))pick.push(t);if(pick.length==n)break}
if(pick.length==n)rows.push({p,nx,ny,t:pick.sort((u,v)=>u-v)})});
if(rows.length<12)return null;
const sm=rows.map((r,i)=>r.t.map((_,k)=>med(rows.slice(Math.max(0,i-4),i+5).map(q=>q.t[k]))));
const idx=[...Array(9)].map((_,i)=>Math.round(i*(rows.length-1)/8));
return[idx.map(i=>({...rows[i].p})),...[...Array(n)].map((_,k)=>idx.map(i=>({x:rows[i].p.x+rows[i].nx*sm[i][k],y:rows[i].p.y+rows[i].ny*sm[i][k]})))]}

/* form */
function buildForm(){const old=vals();$('form').innerHTML=F.map(([k,t,y])=>{
let c;if(k=='n')c='<select id="f_n"><option value="2">2 Layer</option><option value="3">3 Layer</option></select>';
else if(k=='pos')c='<select id="f_pos">'+['Front','Back','12 นาฬิกา','3 นาฬิกา','6 นาฬิกา','9 นาฬิกา'].map(x=>`<option>${x}</option>`).join('')+'</select>';
else c=`<input id="f_${k}" type="${y||'text'}" ${cfg[k]?`list="d_${k}"`:''}>`+(cfg[k]?`<datalist id="d_${k}">${cfg[k].map(x=>`<option value="${esc(x)}">`).join('')}</datalist>`:'');
return `<label>${t}${c}</label>`}).join('');
for(const k in old)if(old[k])$('f_'+k).value=old[k];
$('f_n').onchange=()=>{resetCuts();draw()};$('f_product').oninput=calc}
function vals(){const o={};F.forEach(([k])=>{const e=$('f_'+k);if(e)o[k]=e.value.trim()});return o}

/* image */
const cv=$('cv'),cx=cv.getContext('2d'),LC=['#00e5ff','#ffe600','#7dff6a','#ff4fd8'];
let img,pix,view={s:1,x:0,y:0},C=null,marks=[],pen=null,cal=null,ref=null,drag=null,last,downAt;
const dist=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y),scr=p=>({x:p.x*view.s+view.x,y:p.y*view.s+view.y});
function resetCuts(){C=pen=null;marks=[];$('ck').checked=false}
function setImg(c){img=c;pix=c.getContext('2d').getImageData(0,0,c.width,c.height);cal=ref=null;resetCuts();fit();detect()}
function load(el){const file=el.files[0];if(!file)return;const u=URL.createObjectURL(file),i=new Image();
i.onload=()=>{const k=Math.min(1,2400/Math.max(i.width,i.height)),c=document.createElement('canvas');c.width=i.width*k;c.height=i.height*k;c.getContext('2d').drawImage(i,0,0,c.width,c.height);URL.revokeObjectURL(u);setImg(c)};
i.onerror=()=>alert('เปิดภาพไม่ได้ กรุณาใช้ไฟล์ JPG หรือ PNG');i.src=u;el.value=''}
function restart(){if(img&&!confirm('ล้างภาพและเส้นวัดปัจจุบัน? ประวัติที่บันทึกแล้วยังอยู่'))return;img=pix=cal=ref=drag=null;resetCuts();$('mm').value='';$('q').textContent='';draw()}
function rotate(){if(!img)return;const c=document.createElement('canvas');c.width=img.height;c.height=img.width;const g=c.getContext('2d');g.translate(c.width,0);g.rotate(Math.PI/2);g.drawImage(img,0,0);setImg(c)}
function fit(){if(!img)return;const k=Math.min(900/img.width,700/img.height);view={s:k,x:(900-img.width*k)/2,y:(700-img.height*k)/2};draw()}
function zoom(k){view={s:view.s*k,x:450-(450-view.x)*k,y:350-(350-view.y)*k};draw()}
function flt(){cv.style.filter=`brightness(${$('br').value}%) contrast(${$('ct').value}%)`}
/* 10 points spread over the span where a normal crosses every boundary */
function spread(){const ok=[...Array(201)].map((_,i)=>i/200).filter(u=>across(C,u));return ok.length<10?[]:[...Array(10)].map((_,i)=>ok[Math.round(i*(ok.length-1)/9)])}
function enhance(x){const d=new Uint8ClampedArray(x.data),h=Array(256).fill(0);let n=0;for(let i=0;i<d.length;i+=64){h[(d[i]+d[i+1]+d[i+2])/3|0]++;n++}
const pc=q=>{let t=0,v=0;while(v<255&&(t+=h[v])<n*q)v++;return v},lo=pc(.01),k=255/Math.max(40,pc(.99)-lo);for(let i=0;i<d.length;i+=4)for(let c=0;c<3;c++)d[i+c]=(d[i+c]-lo)*k;return{width:x.width,height:x.height,data:d}}
function detect(){if(!img)return;pen=null;const n=+$('f_n').value;C=trace(pix,n);const boost=!C;if(boost)C=trace(enhance(pix),n);marks=C?spread():[];$('ck').checked=false;
$('q').textContent=C?(boost?'ปรับคอนทราสต์อัตโนมัติก่อนจับเส้น · ':'')+'ตรวจทุกเส้นให้ตรงกับรอยต่อจริงก่อนบันทึก':'ตรวจเส้นโค้งอัตโนมัติไม่ได้ ให้ถ่ายใหม่ (ผนังด้านที่วัดอยู่บน พื้นหลังเรียบ) หรือกด “วาดเส้นเอง”';draw()}
const penName=()=>['ขอบนอก',...($('f_n').value=='3'?['รอยต่อ Outer/Middle','รอยต่อ Middle/Inner']:['รอยต่อ Outer/Inner']),'ขอบใน'][pen.length-1];
function drawMode(){if(!img)return;C=null;marks=[];pen=[[]];$('q').textContent=`แตะตาม${penName()} อย่างน้อย 3 จุด จากซ้ายไปขวา แล้วกด “เส้นถัดไป”`;draw()}
function nextLine(){if(!pen)return;if(pen[pen.length-1].length<3)return alert('ต้องมีอย่างน้อย 3 จุด');
if(pen.length==+$('f_n').value+1){C=pen;pen=null;marks=spread();$('q').textContent='วาดครบแล้ว'}else{pen.push([]);$('q').textContent=`แตะตาม${penName()} อย่างน้อย 3 จุด`}draw()}
function line(pts,c){cx.strokeStyle=c;cx.lineWidth=2;cx.beginPath();pts.map(scr).forEach((p,i)=>i?cx.lineTo(p.x,p.y):cx.moveTo(p.x,p.y));cx.stroke()}
function dot(p,c,r=6){p=scr(p);cx.strokeStyle=c;cx.lineWidth=2;cx.beginPath();cx.arc(p.x,p.y,r,0,7);cx.stroke()}
function draw(){cx.clearRect(0,0,900,700);if(!img){cx.fillStyle='#ccc';cx.font='28px sans-serif';cx.fillText('ถ่ายหรือเลือกภาพหน้าตัดเพื่อเริ่มวัด',220,350);return calc()}
cx.drawImage(img,view.x,view.y,img.width*view.s,img.height*view.s);
(C||pen||[]).forEach((c,k)=>{if(c.length>1)line(spline(c),LC[k]);c.forEach(p=>dot(p,LC[k]))});
if(C)marks.forEach((u,i)=>{const h=across(C,u);if(!h)return;line(h,'#fff');h.forEach(p=>dot(p,'#fff',3));const a=scr(h[0]);cx.fillStyle='#000';cx.font='bold 22px sans-serif';cx.fillText('P'+(i+1),a.x-12,a.y-12)});
if(ref){line(ref,'#f55');ref.forEach(p=>dot(p,'#f55',11))}
if(drag&&drag!='pan'){const lx=scr(drag).x<450?660:20,z=view.s*4;cx.save();cx.beginPath();cx.rect(lx,20,220,220);cx.clip();cx.fillStyle='#000';cx.fill();cx.drawImage(img,lx+110-drag.x*z,130-drag.y*z,img.width*z,img.height*z);cx.strokeStyle='#f00';cx.strokeRect(lx+109,110,2,40);cx.strokeRect(lx+90,129,40,2);cx.restore()}
calc()}
const at=e=>{const r=cv.getBoundingClientRect();return{x:(e.clientX-r.left)*900/r.width,y:(e.clientY-r.top)*700/r.height}},toImg=m=>({x:(m.x-view.x)/view.s,y:(m.y-view.y)/view.s});
cv.onpointerdown=e=>{if(!img)return;cv.setPointerCapture(e.pointerId);const m=at(e);last=downAt=m;
const h=[...(C||[]).flat(),...(ref||[])].sort((a,b)=>dist(scr(a),m)-dist(scr(b),m))[0];drag=h&&dist(scr(h),m)<30?h:'pan'};
cv.onpointermove=e=>{if(!drag)return;const m=at(e),dx=m.x-last.x,dy=m.y-last.y;last=m;
if(drag=='pan'){view.x+=dx;view.y+=dy}else{drag.x+=dx/view.s;drag.y+=dy/view.s;$('ck').checked=false;if(ref&&ref.includes(drag))cal=null}draw()};
cv.onpointerup=e=>{const tap=drag=='pan'&&dist(at(e),downAt)<8;drag=null;if(tap){const q=toImg(at(e));
if(pen)pen[pen.length-1].push(q);else if(C){const S=spline(C[0]);let i=0;S.forEach((p,j)=>{if(dist(p,q)<dist(S[i],q))i=j});if(dist(scr(S[i]),at(e))<45){const u=i/(S.length-1),k=marks.findIndex(v=>Math.abs(v-u)<.03);k<0?marks.push(u):marks.splice(k,1);marks.sort((a,b)=>a-b);$('ck').checked=false}}}draw()};
cv.onpointercancel=()=>{drag=null;draw()};
function calStart(){if(!img)return;const c=toImg({x:450,y:550}),w=150/view.s;ref=[{x:c.x-w,y:c.y},{x:c.x+w,y:c.y}];cal=null;draw()}
function calSet(){const mm=+$('mm').value;if(!ref||!(mm>0))return alert('วางเส้นอ้างอิงและกรอกระยะจริงก่อน');cal={mmPerPx:mm/dist(...ref),mm};draw()}

/* result */
const specFor=(p,n)=>cfg.spec[p+'|'+n]||cfg.spec['*|'+n];
function judge(n,sp,ratios,mms){const layers=NAMES[n].map((name,i)=>{const r=ratios[i],q=sp&&sp[i];return{name,ratio:r,mm:mms&&mms[i],spec:q,res:q?(r>=q[1]&&r<=q[2]?'PASS':'FAIL'):'NO SPEC'}});return{layers,result:!sp?'NO SPEC':layers.every(l=>l.res=='PASS')?'PASS':'FAIL'}}
function measure(){if(!img||!C||!marks.length)return null;const n=C.length-1,sp=specFor($('f_product').value.trim(),n),pts=[];
for(const u of marks){const h=across(C,u);if(!h)return null;const w=h.slice(1).map((p,i)=>dist(p,h[i])),W=dist(h[0],h[n]);pts.push({u,total:cal?W*cal.mmPerPx:null,...judge(n,sp,w.map(v=>v/W*100),cal&&w.map(v=>v*cal.mmPerPx))})}
const avg=a=>a.reduce((t,v)=>t+v,0)/a.length,m=judge(n,sp,NAMES[n].map((_,i)=>avg(pts.map(p=>p.layers[i].ratio))),cal&&NAMES[n].map((_,i)=>avg(pts.map(p=>p.layers[i].mm))));
return{n,pts,layers:m.layers,total:cal?avg(pts.map(p=>p.total)):null,result:m.result,out:pts.filter(p=>p.result=='FAIL').length}}
const bar=L=>'<div class="wall">'+L.map((l,i)=>`<div style="width:${l.ratio}%;background:${COL[i]}">${l.ratio.toFixed(1)}%</div>`).join('')+'</div>';
const summary=m=>!m.pts?'':`<p><b>ตัดสินจากค่าเฉลี่ย ${m.pts.length} จุด</b><br>${m.layers.map((l,i)=>{const v=m.pts.map(p=>p.layers[i].ratio);return`${l.name}: เฉลี่ย ${l.ratio.toFixed(1)}% (ต่ำสุด ${Math.min(...v).toFixed(1)} / สูงสุด ${Math.max(...v).toFixed(1)})`}).join('<br>')}</p>`+(m.out?`<p class="warn">มี ${m.out} จุดที่อยู่นอก Spec</p>`:'');
const table=m=>summary(m)+bar(m.layers)+'<div class="scroll"><table><tr><th>จุด'+m.layers.map(l=>`<th>${l.name} %<th>mm`).join('')+'<th>ผล</tr>'+(m.pts||[]).map((p,i)=>'<tr><td>P'+(i+1)+p.layers.map(l=>`<td class="${l.res}">${l.ratio.toFixed(1)}<td>${l.mm?l.mm.toFixed(3):'–'}`).join('')+`<td class="${p.result}">${p.result}`).join('')+'</table></div><div class="note">แถบสี = ค่าเฉลี่ย · Spec: '+m.layers.map(l=>l.name+' '+(l.spec?l.spec[1]+'–'+l.spec[2]+'%':'ยังไม่กำหนด')).join(', ')+'</div>';
function calc(){const m=measure();$('res').innerHTML=m?`<div class="big ${m.result}">${m.result}</div><div class="note">Spec: ${cfg.spec[$('f_product').value.trim()+'|'+m.n]?esc($('f_product').value.trim()):'ค่ากลาง'}</div>`+alerts(m)+guide(m)+table(m):'<div class="note">ยังไม่มีผล: ต้องมีเส้นขอบครบและจุดวัดอย่างน้อย 1 จุด (แตะบนขอบนอก)</div>'}
async function save(){const m=measure(),v=vals();if(!m)return alert('ยังวัดไม่ได้ ตรวจเส้นขอบและจุดวัด');if(m.pts.length<10)return alert('ต้องมีจุดวัดอย่างน้อย 10 จุด');if(!v.machine||!v.product||!v.color)return alert('กรอก Machine, Product และ Color');if(!$('ck').checked)return alert('ตรวจตำแหน่งเส้นแล้วติ๊กยืนยันก่อน');
const c=document.createElement('canvas');c.width=img.width;c.height=img.height;const g=c.getContext('2d');g.drawImage(img,0,0);const original=c.toDataURL('image/jpeg',.92),k=img.width/900;
const path=(pts,col)=>{g.strokeStyle=col;g.lineWidth=2*k;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.stroke()};
C.forEach((x,i)=>path(spline(x),LC[i]));marks.forEach((u,i)=>{const h=across(C,u);path(h,'#fff');g.fillStyle='#000';g.font=`bold ${22*k}px sans-serif`;g.fillText('P'+(i+1),h[0].x-12*k,h[0].y-10*k)});
const r={...v,...m,id:Date.now(),cal,curves:C,marks,original,marked:c.toDataURL('image/jpeg',.85),lab:''};
try{await tx('readwrite',s=>s.put(r))}catch(e){return alert('บันทึกไม่สำเร็จ: พื้นที่อาจเต็ม')}
for(const key of['machine','product','color','material'])if(v[key]&&!cfg[key].includes(v[key]))cfg[key].push(v[key]);saveCfg();await reload();buildForm();$('ck').checked=false;detail(r.id);tab(2)}

/* history + advisor */
function alerts(m,r){const w=cfg.warn??20,a=m.layers.filter(l=>l.spec&&l.res=='PASS'&&Math.min(l.ratio-l.spec[1],l.spec[2]-l.ratio)<=(l.spec[2]-l.spec[1])*w/100).map(l=>`${l.name} ${l.ratio.toFixed(1)}% ใกล้ขอบ Spec`);
if(r){const t=recs.filter(x=>x.id<=r.id&&['machine','product','color','n'].every(k=>x[k]==r[k])&&x.pos==r.pos).slice(0,3),sp=r.layers[0].spec;
if(sp&&t.length==3){const [c,b,o]=t.map(x=>x.layers[0].ratio);if((c-b)*(b-o)>0&&Math.abs(c-sp[0])>Math.abs(o-sp[0]))a.push('Outer เคลื่อนออกจาก Target ต่อเนื่อง 3 ครั้ง')}}
return a.length?`<p class="warn"><b>⚠ Pre-alert:</b> ${a.join(' · ')}</p>`:''}
let flt2='';
function history(){$('p2').innerHTML=`<section class="noprint"><h2>ประวัติ</h2><input id="s" placeholder="ค้นหา วันที่ / Machine / Product / Color / Operator" style="width:100%"><div class="row"><button onclick="csv()">Export Excel (CSV)</button><button onclick="backup()">Backup</button><label class="btn">Restore<input type="file" accept=".json" hidden onchange="restore(this)"></label></div><div id="trend"></div><div class="scroll" id="list"></div></section><div id="det"></div>`;
$('s').value=flt2;$('s').oninput=e=>{flt2=e.target.value;list()};list()}
const when=r=>new Date(r.id).toLocaleString('th-TH');
const found=()=>recs.filter(r=>[when(r),r.machine,r.product,r.color,r.operator,r.lot].join(' ').toLowerCase().includes(flt2.toLowerCase()));
function list(){const a=found(),t=a.slice(0,30).reverse();
const sp=t.length&&t[t.length-1].layers[0].spec,Y=v=>100-v*2,path=(pts,c,d='')=>`<polyline fill="none" stroke="${c}" stroke-width="1.5" stroke-dasharray="${d}" points="${pts}"/>`;
$('trend').innerHTML=t.length>1?`<div class="note">แนวโน้ม Outer % (${t.length} รายการ สเกล 0–50%) เส้นประ = LSL/USL ของรายการล่าสุด ควรกรองให้เหลือ Product เดียว</div><svg viewBox="0 0 300 100" width="100%">${sp?path(`0,${Y(sp[1])} 300,${Y(sp[1])}`,'var(--ng)','4')+path(`0,${Y(sp[2])} 300,${Y(sp[2])}`,'var(--ng)','4'):''}${path(t.map((r,i)=>i*300/(t.length-1)+','+Y(r.layers[0].ratio)).join(' '),'var(--acc)')}</svg>`:'';
$('list').innerHTML=a.length?'<table><tr><th>เวลา<th>Machine<th>Product<th>Color<th>ตำแหน่ง<th>ผล</tr>'+a.map(r=>`<tr onclick="detail(${r.id})" style="cursor:pointer"><td>${when(r)}<td>${esc(r.machine)}<td>${esc(r.product)}<td>${esc(r.color)}<td>${r.pos}<td class="${r.result}">${r.result}`).join('')+'</table>':'<p class="note">ยังไม่มีรายการ</p>'}
/* next actions for the technician */
function guide(m){let t,a;const bad=m.layers.filter(l=>l.res=='FAIL'),pts=m.pts||[];
const uneven=pts.length>1&&m.layers.some((l,i)=>{const v=pts.map(p=>p.layers[i].ratio);return l.spec&&Math.max(...v)-Math.min(...v)>(l.spec[2]-l.spec[1])/2});
const center='ค่าแต่ละจุดต่างกันมาก: ตรวจ Die/Pin centering อุณหภูมิหัว Die รอบวง และการไหลของ Parison';
if(m.result=='NO SPEC'){t='ยังตัดสินไม่ได้';a=['ขอ Spec จาก QA แล้วบันทึกใน Master Data ก่อนปรับเครื่อง']}
else if(bad.length){t='แยกกันงาน (Hold) และแจ้งหัวหน้ากะ / QA';a=['ตรวจเส้นวัดบนภาพ แล้วตัดชิ้นใหม่วัดซ้ำเพื่อยืนยัน','ตรวจวัตถุดิบ/MB ถูกตัว ป้อนลง Hopper สม่ำเสมอ ไม่ขาดหรือติดค้าง','เทียบ RPM อุณหภูมิ และความเร็ว กับใบ Setting',
...bad.map(l=>{const low=l.ratio<l.spec[1];return`${l.name} ${low?'บาง':'หนา'}กว่า Spec: เมื่อได้รับอนุมัติ พิจารณา${low?'เพิ่ม':'ลด'}รอบสกรูของชั้น ${l.name} ทีละน้อย แล้วเช็กน้ำหนักและความหนารวม`}),...(uneven?[center]:[]),'ปรับทีละ 1 ค่า จดค่าก่อน-หลัง รอเครื่องนิ่ง แล้วตัดตรวจซ้ำจนผ่าน']}
else if(m.out||uneven||alerts(m)){t='ผ่าน แต่ต้องเฝ้าระวัง';a=['ยังไม่ต้องปรับแรง ตัดชิ้นถัดไปวัดซ้ำและตรวจตำแหน่งอื่น',...(m.out?['มีบางจุดนอก Spec: แจ้ง QA ก่อนปล่อยงาน']:[]),...(uneven?[center]:[]),'ถ้าค่ายังเข้าใกล้ขอบ Spec ให้แจ้งหัวหน้ากะ']}
else{t='ผลเบื้องต้นอยู่ใน Spec';a=['คงค่าเครื่องเดิม','บันทึกผล แล้วตรวจรอบถัดไปตามแผนควบคุมคุณภาพ']}
return`<div class="noprint"><h2>ช่างทำอะไรต่อ: ${t}</h2><ol>${a.map(x=>`<li>${x}</li>`).join('')}</ol></div>`}
function advise(r){if(r.result!='FAIL')return'';const ok=recs.filter(x=>x.result=='PASS'&&['machine','product','color','material','n'].every(k=>x[k]==r[k]));
let h='<h2>เทียบกับประวัติ PASS</h2>';
if(ok.length<3)h+=`<p class="warn">Insufficient Data: มีประวัติ PASS ที่ตรงกัน ${ok.length} รายการ (ต้องมีอย่างน้อย 3) จึงไม่เสนอค่าปรับ</p>`;
else h+=`<p>เทียบกับ PASS ${ok.length} รายการ · ความเชื่อมั่น ${ok.length<10?'ต่ำ':'ปานกลาง'}</p><div class="scroll"><table><tr><th>Parameter<th>ปัจจุบัน<th>ช่วงที่เคย PASS</tr>`+['rpm','speed','temp','parison'].map(k=>{const v=ok.map(x=>x[k]).filter(Boolean);const num=k=='rpm'||k=='speed';return`<tr><td>${k}<td>${esc(r[k]||'–')}<td>${!v.length?'–':num?Math.min(...v)+' – '+Math.max(...v):esc([...new Set(v)].join(', '))}`}).join('')+'</table></div>';
return h+'<p class="note">เป็นความสัมพันธ์จากข้อมูลเดิม ไม่ใช่สาเหตุที่พิสูจน์แล้ว การปรับเครื่องต้องทดลองและได้รับอนุมัติจาก Process / QA</p>'}
function detail(id){history();const r=recs.find(x=>x.id==id);$('det').innerHTML=`<section><div class="po"><b>IMCO Pack Corporation Limited</b><br>Layer Ratio Inspection Report (Preliminary) · No. BLA-${r.id}</div><h2>รายงานผลตรวจ <span class="${r.result}">${r.result}</span></h2><div class="note">${when(r)}</div><div class="scroll"><table>${F.filter(([k])=>k!='n').map(([k,t])=>`<tr><th>${t}<td>${esc(r[k]||'–')}`).join('')}</table></div><img src="${r.marked}" style="width:100%">${alerts(r,r)}${guide(r)}${table(r)}
<label>ค่าจากวิธี Lab (%) เรียงจากชั้นนอก คั่นด้วย , <input id="lab" value="${esc(r.lab)}"></label>${labDiff(r)}${advise(r)}
<div class="po"><p>Inspected by: ____________ &nbsp; Reviewed by (QA): ____________ &nbsp; Date: ________</p><p>Preliminary inspection from photo measurement. Not a laboratory result and not a product release document.</p></div><div class="row noprint"><button class="pri" onclick="setLab(${id})">บันทึกค่า Lab</button><button onclick="print()">พิมพ์ / PDF</button><button onclick="del(${id})">ลบ</button></div></section>`;$('det').scrollIntoView()}
function labDiff(r){if(!r.lab)return'';return'<p>ผลต่าง App − Lab: '+r.lab.split(',').slice(0,r.n).map((v,i)=>`${r.layers[i].name} ${(r.layers[i].ratio-v).toFixed(1)}%`).join(', ')+'</p>'}
async function setLab(id){const r=recs.find(x=>x.id==id),v=$('lab').value.split(',').map(Number);if($('lab').value&&(v.length!=r.n||v.some(isNaN)))return alert(`กรอก ${r.n} ค่า`);r.lab=$('lab').value;await tx('readwrite',s=>s.put(r));detail(id)}
async function del(id){if(!confirm('ลบรายการนี้?'))return;await tx('readwrite',s=>s.delete(id));await reload();history()}
function down(name,data,type){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([data],{type}));a.download=name;a.click()}
function csv(){const rows=[[...F.map(f=>f[1]),'เวลาตรวจ','Layer','mm','%','Target','LSL','USL','ผล Layer','ผลจุด','Lab %','จุดวัด','ผลเฉลี่ย']];
found().forEach(r=>(r.pts||[r]).forEach((q,j)=>q.layers.forEach((l,i)=>rows.push([...F.map(f=>r[f[0]]),when(r),l.name,l.mm?l.mm.toFixed(3):'',l.ratio.toFixed(2),...(l.spec||['','','']),l.res,q.result,r.lab.split(',')[i]||'','P'+(j+1),r.result]))));
down('layer_results.csv','\ufeff'+rows.map(x=>x.map(v=>{v=String(v??'');if(/^[=+@]/.test(v))v="'"+v;return'"'+v.replace(/"/g,'""')+'"'}).join(',')).join('\r\n'),'text/csv')}
const backup=()=>down('layer_backup.json',JSON.stringify({cfg,recs}),'application/json');
async function restore(el){try{const d=JSON.parse(await el.files[0].text());if(!confirm(`นำเข้า ${d.recs.length} รายการ (รายการซ้ำและ Master Data จะถูกแทนที่)?`))return;await tx('readwrite',s=>{d.recs.forEach(r=>s.put(r))});cfg=d.cfg;saveCfg();await reload();buildForm();history()}catch(e){alert('ไฟล์ Backup ไม่ถูกต้อง')}}

/* dashboard + master */
function dash(){const c=k=>recs.filter(r=>r.result==k).length,l=recs[0];$('p0').innerHTML=`<section><div class="g"><div>ตรวจทั้งหมด<div class="big">${recs.length}</div></div><div>PASS<div class="big PASS">${c('PASS')}</div></div><div>FAIL<div class="big FAIL">${c('FAIL')}</div></div></div></section>${l?`<section><h2>ผลล่าสุด <span class="${l.result}">${l.result}</span></h2>${esc(l.machine)} / ${esc(l.product)} / ${esc(l.color)} (${l.pos})${alerts(l,l)}${bar(l.layers)}</section>`:''}<button class="pri" style="width:100%" onclick="tab(1)">เริ่มตรวจ</button>`}
function master(){$('p3').innerHTML=`<section><h2>รายการเลือก (บรรทัดละ 1 ค่า)</h2><div class="g">${['machine','product','color','material'].map(k=>`<label>${k}<textarea id="m_${k}" rows="5">${esc(cfg[k].join('\n'))}</textarea></label>`).join('')}</div><button class="pri" onclick="saveLists()">บันทึกรายการ</button></section>
<section><h2>Specification (%)</h2><p class="note">ค่า 2 Layer เริ่มต้นเป็นตัวอย่างจากเอกสารแนวคิด ต้องยืนยันกับ QA ส่วน 3 Layer ต้องกรอกเอง</p><div class="row"><select id="sk" onchange="pickSpec()"><option value="">เลือก Spec ที่มีอยู่…</option>${Object.keys(cfg.spec).map(k=>`<option value="${esc(k)}">${esc(k.replace('|',' · '))} Layer</option>`).join('')}</select><button onclick="delSpec()">ลบ Spec นี้</button><label>เตือนเมื่อเหลือระยะถึงขอบ (% ของช่วง Spec)<input type="number" min="0" max="50" value="${cfg.warn??20}" onchange="cfg.warn=+this.value;saveCfg()"></label></div><div class="g"><label>Product (* = ค่ากลาง)<input id="sp" value="*"></label><label>ชนิด<select id="sn"><option value="2">2 Layer</option><option value="3">3 Layer</option></select></label></div><div id="sf"></div><button class="pri" onclick="saveSpec()">บันทึก Spec</button><p class="note">ที่กำหนดแล้ว: ${Object.keys(cfg.spec).map(k=>esc(k.replace('|',' · ')+' Layer')).join(', ')}</p></section>`;
const f=()=>{const n=$('sn').value,s=cfg.spec[$('sp').value.trim()+'|'+n]||[];$('sf').innerHTML=NAMES[n].map((x,i)=>`<div class="row"><b style="width:60px">${x}</b>`+['Target','LSL','USL'].map((t,j)=>`<input type="number" step="any" id="s${i}${j}" placeholder="${t}" value="${s[i]?s[i][j]:''}" style="width:80px">`).join('')+'</div>').join('')};$('sn').onchange=$('sp').onchange=f;f()}
function saveLists(){['machine','product','color','material'].forEach(k=>cfg[k]=$('m_'+k).value.split('\n').map(s=>s.trim()).filter(Boolean));saveCfg();buildForm();alert('บันทึกแล้ว')}
function pickSpec(){const [p,n]=$('sk').value.split('|');if(!n)return;$('sp').value=p;$('sn').value=n;$('sn').onchange()}
async function delSpec(){const k=$('sk').value;if(!k)return;if(k.startsWith('*|'))return say('ลบค่ากลางไม่ได้');if(!await ask('ลบ Spec '+k.replace('|',' · ')+' Layer?'))return;delete cfg.spec[k];saveCfg();buildForm();master()}
function saveSpec(){const n=+$('sn').value,p=$('sp').value.trim(),s=NAMES[n].map((x,i)=>[0,1,2].map(j=>$('s'+i+j).value));
if(!p||s.some(r=>r.some(v=>v==='')||+r[1]>+r[0]||+r[0]>+r[2]))return alert('กรอกให้ครบ และต้องเป็น LSL ≤ Target ≤ USL');cfg.spec[p+'|'+n]=s.map(r=>r.map(Number));if(p!='*'&&!cfg.product.includes(p))cfg.product.push(p);saveCfg();buildForm();master();calc()}
function tab(i){[0,1,2,3].forEach(j=>$('p'+j).hidden=i!=j);[...$('nav').children].forEach((b,j)=>b.className=i==j?'on':'');if(i==0)dash();if(i==1)draw();if(i==2&&!$('det')?.innerHTML)history();if(i==3)master()}
$('nav').innerHTML=['Dashboard','ตรวจวัด','ประวัติ','Master Data'].map((t,i)=>`<button onclick="tab(${i})">${t}</button>`).join('');
buildForm();tab(0);
const open=indexedDB.open('bla',1);open.onupgradeneeded=()=>open.result.createObjectStore('r',{keyPath:'id'});
open.onsuccess=async()=>{db=open.result;await reload();dash()};open.onerror=()=>alert('เบราว์เซอร์นี้บันทึกข้อมูลไม่ได้');
</script></body></html>
