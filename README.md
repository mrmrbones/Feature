<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>台灣開港通商｜3D歷史探索模板</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#171b20;color:#f5ead8;font-family:system-ui,"Noto Sans TC",sans-serif}
#game{position:fixed;inset:0}canvas{display:block}
#hud{position:fixed;inset:0;pointer-events:none}
.panel{background:rgba(25,27,29,.82);border:1px solid #c4a575;border-radius:12px;padding:14px 16px;box-shadow:0 8px 30px #0005}
#title{position:absolute;top:14px;left:14px;max-width:330px}
#title h1{font-size:20px;margin:0 0 5px;color:#f2d5a1}#title p{font-size:12px;line-height:1.5;margin:0;color:#ddd}
#help{position:absolute;top:14px;right:14px;width:235px;font-size:12px;line-height:1.7}
#dialog{position:absolute;bottom:18px;left:50%;transform:translateX(-50%);width:min(720px,92vw);display:flex;gap:12px;align-items:flex-start}
#dialog strong{color:#f2d5a1;display:block;margin-bottom:5px}
#dialog p{margin:0;line-height:1.55;font-size:14px}
#dialog button{pointer-events:auto;background:#b18a55;color:#20180f;border:0;border-radius:8px;padding:10px 14px;font-weight:700;cursor:pointer;white-space:nowrap}
#status{position:absolute;bottom:14px;right:14px;font-size:11px;color:#ddd}
#mobile{position:absolute;bottom:115px;left:14px;pointer-events:auto;display:none}
#mobile button{width:48px;height:48px;margin:3px;background:#333b;border:1px solid #c4a575;color:white;border-radius:10px}
@media(max-width:700px){#help{display:none}#title{max-width:250px}#title h1{font-size:16px}#dialog{bottom:10px}#dialog p{font-size:12px}#mobile{display:block}}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">
 <div id="title" class="panel"><h1>台灣開港通商｜繁榮的港口</h1><p>歷史情境模擬・以 1860–1895 年港口貿易為背景<br>目前場景：淡水港（歷史風格重建，非精確測繪）</p></div>
 <div id="help" class="panel">操作：<br>W / A / S / D 或方向鍵移動<br>滑鼠拖曳：轉動視角<br>靠近人物或貨物：按「互動」閱讀史料<br>點「下一段」切換導覽內容</div>
 <div id="dialog" class="panel"><div><strong id="speaker">港口導覽員</strong><p id="line">歡迎來到十九世紀的淡水港。沿著碼頭探索商船、茶葉貨棧與洋行，了解開港後的貿易網絡。</p></div><button id="next">下一段 ▸</button><button id="interact" style="margin-left:6px">互動</button></div>
 <div id="mobile"><button data-k="w">▲</button><br><button data-k="a">◀</button><button data-k="s">▼</button><button data-k="d">▶</button></div>
 <div id="sources" class="panel" style="position:absolute;right:14px;bottom:74px;max-width:300px;font-size:11px;line-height:1.5">
   <b id="dateTag" style="color:#f2d5a1">年代：1860年代｜淡水港</b><br>
   <span id="sourceTag">史料參照：清代海關貿易報告、淡水開港與茶葉出口相關歷史研究（待逐項核實）</span>
 </div>
 <div id="status">WASD 移動｜拖曳視角｜靠近 NPC 按空白互動</div>
</div>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script>
const host=document.getElementById('game');
const scene=new THREE.Scene();scene.background=new THREE.Color(0x9bb9c8);scene.fog=new THREE.Fog(0x9bb9c8,35,110);
const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,250);
const renderer=new THREE.WebGLRenderer({antialias:true});renderer.setSize(innerWidth,innerHeight);renderer.setPixelRatio(Math.min(devicePixelRatio,2));renderer.shadowMap.enabled=true;host.appendChild(renderer.domElement);
scene.add(new THREE.HemisphereLight(0xdcecff,0x58452d,2));
const sun=new THREE.DirectionalLight(0xffe0ad,2.5);sun.position.set(-20,35,15);sun.castShadow=true;scene.add(sun);
const mat=(c,r=.8)=>new THREE.MeshStandardMaterial({color:c,roughness:r});
const wood=mat(0x755237),darkWood=mat(0x4a3424),stone=mat(0x8d8578),cream=mat(0xd8c6a5),roof=mat(0x51433b),water=mat(0x477d91,.3),cloth=mat(0xb9a07c);
function box(x,y,z,sx,sy,sz,m){let o=new THREE.Mesh(new THREE.BoxGeometry(sx,sy,sz),m);o.position.set(x,y,z);o.castShadow=true;o.receiveShadow=true;scene.add(o);return o}
function cyl(x,y,z,r1,r2,h,m){let o=new THREE.Mesh(new THREE.CylinderGeometry(r1,r2,h,12),m);o.position.set(x,y,z);o.castShadow=true;scene.add(o);return o}
function roofHouse(x,z,w,d,h){
 box(x,h/2,z,w,h,d,cream);let r=box(x,h+.25,z,w+1,.35,d+1,roof);
 // simple pitched roof ridge
 let ridge=box(x,h+.7,z,w+1,.25,.35,darkWood);ridge.rotation.z=.0;
 box(x-w*.28,h*.62,z-d/2-.06,w*.22,.65,.12,darkWood);
}
 // harbor water, land, boardwalk
box(0,-.35,0,115,.5,95,water);box(-24,.05,0,55,.45,88,mat(0x9b8b70));
box(-5,.3,0,22,.35,76,wood);for(let z=-35;z<37;z+=3)box(-5,.5,z,22,.06,.12,darkWood);
 // historic-looking merchant street and warehouse fronts
for(let i=0;i<6;i++){let x=-43+i*7,z=-17-(i%2)*8;roofHouse(x,z,6,8,5);box(x,2.1,z+4.1,1.2,2.4,.15,darkWood);}
for(let i=0;i<4;i++){roofHouse(-28+i*9,22,8,9,6);box(-28+i*9,6.5,22,8,.3,9,darkWood);}
 // distant hills
for(let i=0;i<7;i++){let m=new THREE.Mesh(new THREE.ConeGeometry(12+i%3*4,22+i%2*10,6),mat(0x60766a));m.position.set(-55+i*18,8,-53);scene.add(m)}
 // sailing ship: hull + deck + masts + sails
let shipParts=[];let shipBase=box(15,.35,-12,16,.6,4,darkWood);shipBase.userData.shipPart=true;shipParts.push(shipBase);
let hull=new THREE.Mesh(new THREE.ConeGeometry(2.8,16,4),darkWood);hull.rotation.z=Math.PI/2;hull.position.set(15,.1,-12);hull.userData.shipPart=true;scene.add(hull);shipParts.push(hull);
for(let x of [11,15,19]){let mast=cyl(x,5,-12,.18,.18,9,wood);mast.userData.shipPart=true;shipParts.push(mast);let sail=box(x,5,-12,3.4,2.8,.12,cream);sail.userData.shipPart=true;shipParts.push(sail);}
let deck=box(15,1,-12,13,.2,3,wood);deck.userData.shipPart=true;shipParts.push(deck);
 // barrels, crates, tea/camphor cargo
for(let i=0;i<12;i++){let x=-1+(i%4)*2.3,z=-28+Math.floor(i/4)*2.8;cyl(x,.95,z,.65,.55,1.6,wood);box(x+1,.65,z+.7,1.2,1.2,1.2,cloth);}
 // human-like stylized 3D NPCs
function person(x,z,shirt,hat=true){
 const g=new THREE.Group();g.position.set(x,0,z);scene.add(g);
 let body=new THREE.Mesh(new THREE.CylinderGeometry(.45,.6,1.55,10),mat(shirt));body.position.y=1.1;g.add(body);
 let head=new THREE.Mesh(new THREE.SphereGeometry(.42,16,12),mat(0xd6a77e));head.position.y=2.15;g.add(head);
 let hair=new THREE.Mesh(new THREE.SphereGeometry(.44,12,8),mat(0x2c241e));hair.scale.y=.5;hair.position.y=2.45;g.add(hair);
 if(hat){let h=new THREE.Mesh(new THREE.CylinderGeometry(.58,.48,.18,12),darkWood);h.position.y=2.65;g.add(h)}
 let arm=new THREE.Mesh(new THREE.CylinderGeometry(.13,.18,1,8),mat(shirt));arm.position.set(.62,1.2,0);arm.rotation.z=-.5;g.add(arm);
 let arm2=arm.clone();arm2.position.x=-.62;arm2.rotation.z=.5;g.add(arm2);
 let leg=new THREE.Mesh(new THREE.CylinderGeometry(.18,.2,.8,8),darkWood);leg.position.set(-.22,.35,0);g.add(leg);let leg2=leg.clone();leg2.position.x=.22;g.add(leg2);
 g.userData={walk:true,arm,arm2,leg,leg2,role:'idle'};return g
}
const player=person(-12,5,0x334b5b,true);player.scale.set(.9,.9,.9);
const npcs=[person(-1,-21,0x7b5540),person(5,-22,0x415a49),person(-19,10,0x8b6a42)];
npcs[0].userData.role='merchant';npcs[1].userData.role='porter';npcs[2].userData.role='street-vendor';
npcs[0].userData.dialog='商人：這批茶貨要先點收、核對品質，再交由洋行安排出口。這是港口商業活動的情境對話。';
npcs[1].userData.dialog='搬運工：貨箱從貨棧搬到碼頭，再裝上船。貨物重量、包裝和潮汐都會影響作業。';
npcs[2].userData.dialog='街市商販：港口帶來外地商品、消息與旅客，街市也成為本地居民日常生活的一部分。';
// interactive markers
const spots=[{x:15,z:-12,name:'外洋商船',text:'商船把貨物運到港口，再由船員、搬運工與商人完成裝卸。淡水的茶葉常經廈門、香港等轉口港，再運往海外。'},{x:0,z:-27,name:'茶葉與貨棧',text:'北台灣重要出口包括烏龍茶、包種茶、樟腦與煤。茶葉由產地集運至淡水，再裝船外銷。'},{x:-36,z:-17,name:'洋行街屋',text:'外商洋行在港口設立辦事處、倉庫與交易網絡，參與茶、樟腦等商品的買賣。街市同時有本地商人、工人與各地來客。'}];
const markers=[];
spots.forEach(s=>{let m=new THREE.Mesh(new THREE.SphereGeometry(.65,12,8),mat(0xe5b45e));m.position.set(s.x,2.4,s.z);scene.add(m);markers.push(m)});
let idx=0;const stories=[
['港口導覽員','歡迎來到十九世紀的淡水港。沿著碼頭探索商船、茶葉貨棧與洋行，了解開港後的貿易網絡。','1860年代｜淡水港','參照：淡水開港史、清代海關貿易報告；本場景為概念重建'],
['海關與開港','1858年《天津條約》後，淡水、安平列入通商港口；1860年淡水正式開港。港口貿易逐漸擴大，海關制度也成為港務的一部分。','1860年起｜淡水、安平','參照：《天津條約》、台灣開港史與海關制度研究'],
['茶葉出口','北台灣茶葉經產地集運至淡水港，再由商船運往海外；出口網絡涉及本地茶商、洋行、船運與轉口港。','19世紀後半｜淡水茶港','參照：台灣茶業史、淡水港貿易史；具體商路依年代而異'],
['商人與洋行','港口街市可見本地商人、外商洋行人員、店員與搬運工。洋行參與商品收購、出口及船運安排，但各行業和人物外觀並非單一固定樣式。','1860–1890年代｜港口街市','參照：淡水洋行與港市社會研究；人物活動為情境演繹'],
['搬運與貨棧','貨物在碼頭、倉庫與船舶間轉運，茶箱、桶裝貨及其他出口商品需要工人搬運、堆放和點收。','19世紀後半｜碼頭、貨棧','參照：港口貿易與清代海關貨物紀錄；動畫流程為示意'],
['史料與重建說明','本 3D 場景是歷史情境模型，不是完整考古復原。年代標籤表示場景參照的歷史範圍；人物造型、動作、建築細節仍需以照片、圖像、文物和檔案逐項校正。','模型說明｜初版','建議查核：國立臺灣歷史博物館、國家文化記憶庫、淡水古蹟博物館、清代海關貿易報告與學術論文']
];
function setStory(i){idx=(i+stories.length)%stories.length;document.getElementById('speaker').textContent=stories[idx][0];document.getElementById('line').textContent=stories[idx][1];document.getElementById('dateTag').textContent='年代：'+stories[idx][2];document.getElementById('sourceTag').textContent=stories[idx][3]}
document.getElementById('next').onclick=()=>setStory(idx+1);document.getElementById('interact').onclick=interact;
let keys={};addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.key===' '){interact()}});
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
document.querySelectorAll('#mobile button').forEach(b=>{b.onpointerdown=()=>keys[b.dataset.k]=true;b.onpointerup=b.onpointerleave=()=>keys[b.dataset.k]=false});
let dragging=false,px=0,py=0,yaw=0,pitch=.12;
renderer.domElement.addEventListener('pointerdown',e=>{dragging=true;px=e.clientX;py=e.clientY;renderer.domElement.setPointerCapture(e.pointerId)});
renderer.domElement.addEventListener('pointerup',()=>dragging=false);
renderer.domElement.addEventListener('pointermove',e=>{if(dragging){yaw-=(e.clientX-px)*.005;pitch=Math.max(-.35,Math.min(.6,pitch+(e.clientY-py)*.003));px=e.clientX;py=e.clientY}});
function interact(){let npcNear=npcs.map((n,i)=>({n,i,d:Math.hypot(player.position.x-n.position.x,player.position.z-n.position.z)})).sort((a,b)=>a.d-b.d)[0];if(npcNear&&npcNear.d<7){document.getElementById('speaker').textContent=['商人 NPC','搬運工 NPC','街市商販 NPC'][npcNear.i];document.getElementById('line').textContent=npcNear.n.userData.dialog;document.getElementById('dateTag').textContent='年代：1860–1890年代｜人物情境';document.getElementById('sourceTag').textContent='參照：港口商業與市街生活研究；對話為歷史情境創作';return}let near=spots.map((s,i)=>({s,i,d:Math.hypot(player.position.x-s.x,player.position.z-s.z)})).sort((a,b)=>a.d-b.d)[0];if(near&&near.d<9){document.getElementById('speaker').textContent=near.s.name;document.getElementById('line').textContent=near.s.text}else setStory(idx+1)}
let clock=new THREE.Clock();
function animate(){requestAnimationFrame(animate);let dt=Math.min(clock.getDelta(),.05);let move= new THREE.Vector3();if(keys.w||keys.arrowup)move.z-=1;if(keys.s||keys.arrowdown)move.z+=1;if(keys.a||keys.arrowleft)move.x-=1;if(keys.d||keys.arrowright)move.x+=1;
if(move.length()>0){move.normalize().applyAxisAngle(new THREE.Vector3(0,1,0),yaw);player.position.addScaledVector(move,dt*7);player.rotation.y=Math.atan2(move.x,move.z);}
const t=clock.elapsedTime;
[player,...npcs].forEach((p,j)=>{let u=p.userData;if(u.arm){if(j===0&&move.length()>0){u.arm.rotation.z=-.5+Math.sin(t*10)*.45;u.arm2.rotation.z=.5-Math.sin(t*10)*.45;u.leg.rotation.x=Math.sin(t*10)*.45;u.leg2.rotation.x=-Math.sin(t*10)*.45;}else if(u.role==='porter'){u.arm.rotation.z=-.9+Math.sin(t*2)*.2;u.arm2.rotation.z=.9+Math.sin(t*2)*.2;p.position.y=Math.abs(Math.sin(t*2))*.04;}else if(u.role==='merchant'){u.arm.rotation.z=-.25+Math.sin(t*1.4)*.25;u.arm2.rotation.z=.35+Math.sin(t*1.4)*.2;}else{u.arm.rotation.z=-.6+Math.sin(t*2.5)*.35;}}});
const shipGroupX=15+Math.sin(t*.16)*3;shipParts.forEach(o=>{o.position.x+=Math.sin(t*.16)*.002;});hull.position.y=.1+Math.sin(t*1.2)*.12;
player.position.x=Math.max(-48,Math.min(30,player.position.x));player.position.z=Math.max(-38,Math.min(38,player.position.z));
camera.position.set(player.position.x+Math.sin(yaw)*8,player.position.y+6,player.position.z+Math.cos(yaw)*8);camera.lookAt(player.position.x,1.5,player.position.z);
markers.forEach((m,i)=>{m.position.y=2.2+Math.sin(clock.elapsedTime*2+i)*.25});
renderer.render(scene,camera)}
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
renderer.domElement.addEventListener('dblclick',interact);
document.getElementById('status').textContent='靠近金色標記後按空白鍵互動｜WASD 移動｜拖曳視角';
animate();
</script>
</body></html>