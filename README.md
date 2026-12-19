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
 <div id="title" class="panel"><h1>台灣開港通商｜繁榮的港口</h1><p>歷史情境模擬・以 1860–1895 年基隆港貿易為背景<br>目前場景：清末基隆港（雞籠，歷史情境重建）</p></div>
 <div id="help" class="panel">操作：<br>W / A / S / D 或方向鍵移動<br>滑鼠拖曳：轉動視角<br>靠近人物或貨物：按「互動」閱讀史料<br>點「下一段」切換導覽內容</div>
 <div id="dialog" class="panel"><div><strong id="speaker">港口導覽員</strong><p id="line">歡迎來到清末基隆港（雞籠）。探索山海環繞的港灣、港邊市街、貨棧與船舶，了解開港通商時的生活。</p></div><button id="next">下一段 ▸</button><button id="interact" style="margin-left:6px">互動</button></div>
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
const scene=new THREE.Scene();scene.background=new THREE.Color(0x9bb9c8);scene.fog=new THREE.Fog(0x9bb9c8,65,190);
const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,500);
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
box(0,-.35,0,230,.5,210,water);box(-48,.05,0,92,.45,175,mat(0x9b8b70));
box(-15,.3,0,24,.35,150,wood);for(let z=-72;z<76;z+=3)box(-15,.5,z,24,.06,.12,darkWood);
 // historic-looking merchant street and warehouse fronts
for(let row=0;row<5;row++){for(let i=0;i<9;i++){let x=-83+i*9.2,z=-62+row*15;roofHouse(x,z,7,10,5+((i+row)%3));box(x,2.1,z+5.1,1.2,2.4,.15,darkWood);}}
// larger warehouse and customs/merchant buildings near the shore
for(let i=0;i<7;i++){let x=-72+i*17,z=38+(i%2)*13;roofHouse(x,z,13,15,7);box(x,3,z+7.6,2.3,3.3,.18,darkWood);}
// hillside dwellings climbing the steep Keelung terrain
for(let row=0;row<5;row++){for(let i=0;i<8;i++){let x=27+i*12,z=-70+row*27;let h=4+row*2;roofHouse(x,z,7,8,h);}}
// layered steep coastal hills enclosing the narrow bay
for(let i=0;i<16;i++){let m=new THREE.Mesh(new THREE.ConeGeometry(20+(i%4)*8,38+(i%3)*18,7),mat(i%2?0x60766a:0x71816d));m.position.set(-95+i*13,15,-105+(i%4)*22);scene.add(m);}
for(let i=0;i<12;i++){let m=new THREE.Mesh(new THREE.ConeGeometry(18+(i%3)*7,35+(i%2)*20,7),mat(0x60766a));m.position.set(55+i*12,14,70-(i%4)*25);scene.add(m)}
 // sailing ship: hull + deck + masts + sails
let shipParts=[];let shipBase=box(15,.35,-12,22,.6,5,darkWood);shipBase.userData.shipPart=true;shipParts.push(shipBase);
let hull=new THREE.Mesh(new THREE.ConeGeometry(2.8,16,4),darkWood);hull.rotation.z=Math.PI/2;hull.position.set(15,.1,-12);hull.userData.shipPart=true;scene.add(hull);shipParts.push(hull);
for(let x of [9,15,21]){let mast=cyl(x,5,-12,.18,.18,9,wood);mast.userData.shipPart=true;shipParts.push(mast);let sail=box(x,5,-12,3.4,2.8,.12,cream);sail.userData.shipPart=true;shipParts.push(sail);}
let deck=box(15,1,-12,13,.2,3,wood);deck.userData.shipPart=true;shipParts.push(deck);
 // barrels, crates, tea/camphor cargo
for(let i=0;i<36;i++){let x=-7+(i%6)*2.5,z=-48+Math.floor(i/6)*3.2;cyl(x,.95,z,.65,.55,1.6,wood);box(x+1,.65,z+.7,1.2,1.2,1.2,cloth);}
 // human-like stylized 3D NPCs
function person(x,z,shirt,hat=true){
 const g=new THREE.Group();g.position.set(x,0,z);scene.add(g);
 const skin=mat(0xb98562),fabric=mat(shirt),pants=mat(0x3e3932),hairmat=mat(0x29231f);
 // human-proportioned body: neck, head, torso, sleeves, hands and articulated legs
 let torso=new THREE.Mesh(new THREE.CapsuleGeometry(.38,.82,5,10),fabric);torso.position.y=1.25;g.add(torso);
 let neck=new THREE.Mesh(new THREE.CylinderGeometry(.13,.16,.22,10),skin);neck.position.y=1.92;g.add(neck);
 let head=new THREE.Mesh(new THREE.SphereGeometry(.31,20,16),skin);head.scale.set(.88,1.12,.92);head.position.y=2.25;g.add(head);
 let nose=new THREE.Mesh(new THREE.ConeGeometry(.08,.16,8),skin);nose.rotation.x=Math.PI/2;nose.position.set(0,2.22,.29);g.add(nose);
 let hair=new THREE.Mesh(new THREE.SphereGeometry(.32,14,10),hairmat);hair.scale.y=.5;hair.position.y=2.47;g.add(hair);
 if(hat){let h=new THREE.Mesh(new THREE.CylinderGeometry(.43,.36,.15,14),darkWood);h.position.y=2.62;g.add(h);}
 const limbs=[];
 for(let side of [-1,1]){let arm=new THREE.Group();arm.position.set(side*.42,1.68,0);g.add(arm);let sleeve=new THREE.Mesh(new THREE.CapsuleGeometry(.13,.48,4,8),fabric);sleeve.rotation.z=side*.16;sleeve.position.y=-.32;arm.add(sleeve);let hand=new THREE.Mesh(new THREE.SphereGeometry(.12,10,8),skin);hand.position.set(side*.06,-.68,.02);arm.add(hand);limbs.push(arm);
 let leg=new THREE.Group();leg.position.set(side*.19,.65,0);g.add(leg);let trouser=new THREE.Mesh(new THREE.CapsuleGeometry(.16,.48,4,8),pants);trouser.position.y=-.28;leg.add(trouser);let shoe=new THREE.Mesh(new THREE.BoxGeometry(.22,.12,.38),darkWood);shoe.position.set(0,-.57,.1);leg.add(shoe);limbs.push(leg);}
 g.userData={walk:true,limbs,role:'idle',route:null,routeIndex:0,speed:1.1,phase:Math.random()*6.28};return g
}
const player=person(-12,5,0x334b5b,true);player.scale.set(.9,.9,.9);
const npcs=[person(-1,-21,0x7b5540),person(5,-22,0x415a49),person(-19,10,0x8b6a42),person(-40,18,0x6b4937),person(-22,42,0x59634a),person(12,25,0x765b47),person(-55,-12,0x5b4c69),person(28,-15,0x9a7650),person(-8,58,0x485c6b),person(-62,25,0x7a5a43)];
npcs[0].userData.role='merchant';npcs[1].userData.role='porter';npcs[2].userData.role='street-vendor';
// autonomous pedestrian loops across the wharf, market street and warehouse yard
const routes=[[-2,-21],[8,-18],[10,-32],[0,-35]],[[5,-22],[-7,-20],[-9,-34],[4,-38]],[[-19,10],[-32,12],[-36,25],[-23,29]],[[-40,18],[-55,18],[-60,5],[-42,2]],[[-22,42],[-35,42],[-38,30],[-20,28]],[[12,25],[2,24],[-5,38],[10,42]], [[-55,-12],[-43,-15],[-36,-2],[-53,3]],[[28,-15],[18,-8],[8,-12],[20,-25]],[[-8,58],[-20,55],[-25,45],[-10,42]],[[-62,25],[-70,10],[-58,-2],[-45,6]]];
npcs.forEach((n,i)=>{n.userData.route=routes[i];n.userData.routeIndex=Math.floor(Math.random()*routes[i].length);n.userData.speed=.65+Math.random()*.6;});
npcs[0].userData.dialog='商人：這批茶貨要先點收、核對品質，再交由洋行安排出口。這是港口商業活動的情境對話。';
npcs[1].userData.dialog='搬運工：貨箱從貨棧搬到碼頭，再裝上船。貨物重量、包裝和潮汐都會影響作業。';
npcs[2].userData.dialog='街市商販：港口帶來外地商品、消息與旅客，街市也成為本地居民日常生活的一部分。';
// interactive markers
const spots=[{x:15,z:-12,name:'商船與泊船處',text:'商船把貨物運到港口，再由船員、搬運工與商人完成裝卸。淡水的茶葉常經廈門、香港等轉口港，再運往海外。'},{x:0,z:-27,name:'茶葉與貨棧',text:'北台灣重要出口包括烏龍茶、包種茶、樟腦與煤。茶葉由產地集運至淡水，再裝船外銷。'},{x:-36,z:-17,name:'洋行街屋',text:'外商洋行在港口設立辦事處、倉庫與交易網絡，參與茶、樟腦等商品的買賣。街市同時有本地商人、工人與各地來客。'}];
const markers=[];
spots.forEach(s=>{let m=new THREE.Mesh(new THREE.SphereGeometry(.65,12,8),mat(0xe5b45e));m.position.set(s.x,2.4,s.z);scene.add(m);markers.push(m)});
let idx=0;const stories=[
['港口導覽員','歡迎來到清末基隆港（雞籠）。探索山海環繞的港灣、港邊市街、貨棧與船舶，了解開港通商時的生活。','1860年代｜淡水港','參照：淡水開港史、清代海關貿易報告；本場景為概念重建'],
['海關與開港','1858年《天津條約》後，淡水、安平列入通商港口；1860年淡水正式開港。港口貿易逐漸擴大，海關制度也成為港務的一部分。','1860年起｜淡水、安平','參照：《天津條約》、臺灣開港史與海關制度研究'],
['茶葉出口','北台灣茶葉經產地集運至淡水港，再由商船運往海外；出口網絡涉及本地茶商、洋行、船運與轉口港。','19世紀後半｜淡水茶港','參照：臺灣茶業史、淡水港貿易史；具體商路依年代而異'],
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
// NPCs navigate between individual waypoint loops autonomously; limb swing follows walking speed
npcs.forEach((p,i)=>{let u=p.userData;if(!u.route)return;let target=u.route[u.routeIndex];let dx=target[0]-p.position.x,dz=target[1]-p.position.z,dist=Math.hypot(dx,dz);if(dist<1.4){u.routeIndex=(u.routeIndex+1)%u.route.length;target=u.route[u.routeIndex];dx=target[0]-p.position.x;dz=target[1]-p.position.z;dist=Math.hypot(dx,dz);}if(dist>.05){let step=Math.min(dist,u.speed*dt);p.position.x+=dx/dist*step;p.position.z+=dz/dist*step;p.rotation.y=Math.atan2(dx,dz);u.limbs[2].rotation.x=Math.sin(t*7*u.speed+u.phase)*.65;u.limbs[3].rotation.x=-Math.sin(t*7*u.speed+u.phase)*.65;u.limbs[0].rotation.x=-Math.sin(t*7*u.speed+u.phase)*.35;u.limbs[1].rotation.x=Math.sin(t*7*u.speed+u.phase)*.35;}if(i===1||i===4){u.limbs[0].rotation.z=-.5+Math.sin(t*1.8)*.22;u.limbs[1].rotation.z=.5+Math.sin(t*1.8)*.22;}});
if(move.length()>0){player.userData.limbs[2].rotation.x=Math.sin(t*10)*.65;player.userData.limbs[3].rotation.x=-Math.sin(t*10)*.65;player.userData.limbs[0].rotation.x=-Math.sin(t*10)*.35;player.userData.limbs[1].rotation.x=Math.sin(t*10)*.35;}else player.userData.limbs.forEach(l=>l.rotation.x*=.85);
const shipGroupX=15+Math.sin(t*.16)*3;shipParts.forEach(o=>{o.position.x+=Math.sin(t*.16)*.002;});hull.position.y=.1+Math.sin(t*1.2)*.12;
player.position.x=Math.max(-95,Math.min(95,player.position.x));player.position.z=Math.max(-88,Math.min(88,player.position.z));
camera.position.set(player.position.x+Math.sin(yaw)*8,player.position.y+6,player.position.z+Math.cos(yaw)*8);camera.lookAt(player.position.x,1.5,player.position.z);
markers.forEach((m,i)=>{m.position.y=2.2+Math.sin(clock.elapsedTime*2+i)*.25});
renderer.render(scene,camera)}
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
renderer.domElement.addEventListener('dblclick',interact);
document.getElementById('status').textContent='NPC會沿街區路線自主走動｜靠近金色標記按空白互動｜WASD移動｜拖曳視角';
animate();
</script>
</body></html>