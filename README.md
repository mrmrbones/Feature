<!doctype html><html lang="zh-Hant"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"><title>清末基隆港｜開港通商生活模擬</title><style>
*{box-sizing:border-box}body{margin:0;overflow:hidden;background:#b9c6c8;font-family:system-ui,'Noto Sans TC',sans-serif}#hud{position:fixed;z-index:5;top:10px;left:10px;max-width:min(440px,calc(100vw - 20px));background:#17221ee8;color:#f6ead5;padding:12px 15px;border:1px solid #b99a67;border-radius:9px;box-shadow:0 4px 18px #0005}#hud h1{font-size:17px;margin:0 0 5px}#hud p{font-size:12px;line-height:1.55;margin:3px 0;color:#e2d5bf}#task{font-weight:700;color:#ffd68b}#hint{position:fixed;bottom:10px;left:50%;transform:translateX(-50%);background:#17221ee8;color:#fff;padding:8px 12px;border-radius:8px;font-size:12px;z-index:5;text-align:center;max-width:95vw}#info{position:fixed;right:10px;top:10px;width:min(280px,42vw);background:#f4ead8ee;color:#30251a;padding:12px;border:1px solid #96764b;border-radius:8px;z-index:5;display:none;font-size:13px;line-height:1.5}#info b{font-size:15px}#cross{position:fixed;left:50%;top:50%;width:7px;height:7px;border:1px solid #fff;border-radius:50%;box-shadow:0 0 2px #000;transform:translate(-50%,-50%);z-index:3;pointer-events:none}.mobile{position:fixed;bottom:65px;z-index:6;display:none;gap:6px}.mobile button{background:#27352dd9;color:#fff;border:1px solid #b99a67;border-radius:12px;width:48px;height:48px;font-size:20px}.left{left:12px}.right{right:12px;flex-direction:column}@media(max-width:700px){.mobile{display:flex}#hint{bottom:8px;font-size:11px}#hud{max-width:62vw}#hud p{font-size:11px}#info{top:auto;bottom:120px;right:8px}}
</style></head><body><div id="hud"><h1>基隆港・開港通商生活模擬｜約 1880 年代</h1><p>沿港街區、貨棧、洋行、船舶與山坡聚落。人物改為有五官、清末服飾與關節動畫；點選人物或貨物查看工作說明。</p><p id="task">目前任務：探索港口商業街，辨識貨物與工作流程</p><p>WASD 移動・滑鼠拖曳轉向・E 與人物／門互動・Esc 解除視角</p></div><div id="cross"></div><div id="info"></div><div id="hint">載入 3D 場景中…若畫面未出現，請確認網路可載入 Three.js</div><div class="mobile left"><button id="f">↑</button><button id="l">←</button><button id="b">↓</button><button id="r">→</button></div><div class="mobile right"><button id="look">轉向</button><button id="up">互動 E</button></div>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script><script>
(()=>{const hint=document.getElementById('hint'),info=document.getElementById('info');if(!window.THREE){hint.textContent='3D 引擎載入失敗：請連網重整，或改用支援 WebGL 的瀏覽器。';return}
const scene=new THREE.Scene();scene.background=new THREE.Color(0xb8c8c8);scene.fog=new THREE.Fog(0xb8c8c8,75,190);const camera=new THREE.PerspectiveCamera(72,innerWidth/innerHeight,.1,240);camera.position.set(0,2,14);const renderer=new THREE.WebGLRenderer({antialias:true});renderer.setSize(innerWidth,innerHeight);renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;renderer.toneMapping=THREE.ACESFilmicToneMapping;renderer.toneMappingExposure=1.1;document.body.appendChild(renderer.domElement);
scene.add(new THREE.HemisphereLight(0xdde8ed,0x59432c,2));const sun=new THREE.DirectionalLight(0xffe0b0,3.0);sun.position.set(-30,45,20);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);scene.add(sun);
const mat=(c,r=.85,m=0)=>new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m});const earth=mat('#82745e'),wood=mat('#63442d'),darkwood=mat('#39291d'),plaster=mat('#c8b79a'),brick=mat('#815c43'),tile=mat('#55483c'),cloth=mat('#a28b68'),cream=mat('#e2d3b6'),blue=mat('#3c4b56'),skin=mat('#b77d58'),coal=mat('#252321'),tea=mat('#7b4c2b'),crate=mat('#9b7044'),metal=mat('#6c6b63',.3,.65),water=mat('#4f7780',.22,.15);
const box=(x,y,z,sx,sy,sz,ma,par=scene)=>{let o=new THREE.Mesh(new THREE.BoxGeometry(sx,sy,sz),ma);o.position.set(x,y,z);o.castShadow=true;o.receiveShadow=true;par.add(o);return o};const cyl=(x,y,z,rad,h,ma,par=scene)=>{let o=new THREE.Mesh(new THREE.CylinderGeometry(rad,rad,h,10),ma);o.position.set(x,y,z);o.castShadow=true;par.add(o);return o};
// ground, waterfront and harbor
box(0,-.45,0,150,1,100,earth);box(0,-.05,-42,150,.2,22,water);for(let i=0;i<8;i++){box(-42+i*12,.05,-31,9,.5,5,wood);for(let j=0;j<3;j++)box(-42+i*12,.3,-33+j*1.6,.4,.5,.4,darkwood)}
// mountain backdrop
for(let i=0;i<14;i++){let h=12+Math.random()*23,w=12+Math.random()*20;let m=new THREE.Mesh(new THREE.ConeGeometry(w,h,6),mat(i%2?'#53645c':'#68776b'));m.position.set(-72+i*11,h/2-1,-72-Math.random()*8);m.castShadow=true;scene.add(m)}
// harbor junk ship detailed hull + masts + sail + cargo
function ship(x,z){let g=new THREE.Group();g.position.set(x,0,z);scene.add(g);let hull=box(0,1,0,14,2.2,4.6,wood,g);let bow=new THREE.Mesh(new THREE.ConeGeometry(2.4,4,4),wood);bow.rotation.z=-Math.PI/2;bow.position.set(8,1,0);g.add(bow);box(0,2.2,0,12,.25,4.2,darkwood,g);for(let i=-5;i<=5;i+=2)box(i,2.5,0,1.2,.7,1.2,crate,g);for(let xM of [-2,3]){cyl(xM,7,0,.18,9,darkwood,g);let sail=new THREE.Mesh(new THREE.PlaneGeometry(4,4.8),cream);sail.position.set(xM,6.2,0);sail.rotation.y=.08;sail.castShadow=true;g.add(sail);box(xM,3.6,0,4,.12,.15,wood,g)}box(0,3,2.1,12,.35,.3,wood,g);return g}ship(-12,-39);ship(26,-40);
// detailed shop building with visible hinged door, inner room, counter, shelves, named cargo
function shop(x,z,name,kind){let g=new THREE.Group();g.position.set(x,0,z);scene.add(g);const w=13,d=10,h=6;box(0,1.5,0,w,3,d,plaster,g);box(0,3.3,0,w+.6,.35,d+.6,wood,g); // timber frame
for(let xx of [-6,0,6])for(let zz of [-4.8,4.8])box(xx,3,zz,.35,6,.35,darkwood,g);
// tiled roof with ridge and slopes
box(0,6.4,0,14,.5,11,tile,g);box(0,6.8,0,14,.35,.5,darkwood,g);for(let xx=-6;xx<=6;xx+=1.2)for(let zz=-4.5;zz<=4.5;zz+=1.2){let t=box(xx,6.58,zz,1.25,.16,1.15,tile,g);t.rotation.x=zz*.025}
// storefront opening and actual door panels
box(-2,1.5,5.08,3.8,3.1,.18,darkwood,g);box(-2.9,1.5,5.2,1.35,2.8,.12,wood,g);box(-1.1,1.5,5.2,1.35,2.8,.12,wood,g);for(let yy=.4;yy<2.7;yy+=.65){box(-2.9,yy,5.28,1.2,.12,.05,darkwood,g);box(-1.1,yy,5.28,1.2,.12,.05,darkwood,g)}
// signboard and counter
box(0,5,5.4,8,1.1,.35,darkwood,g);let canvas=document.createElement('canvas');canvas.width=512;canvas.height=128;let ctx=canvas.getContext('2d');ctx.fillStyle='#32251a';ctx.fillRect(0,0,512,128);ctx.fillStyle='#e9d5a7';ctx.font='bold 48px serif';ctx.textAlign='center';ctx.fillText(name,256,82);let tex=new THREE.CanvasTexture(canvas);box(0,5,5.61,7.8,.9,.04,new THREE.MeshStandardMaterial({map:tex}),g);box(0,1.2,3.7,7,1,.9,wood,g);
// interior objects / shelf goods
for(let zz of [-2.7,-.8]){box(-4,2,zz,.35,3,.35,darkwood,g);box(-2,2,zz,.35,3,.35,darkwood,g);for(let yy of [1,2,3])box(-3,yy,zz,2.5,.15,.35,wood,g)}
if(kind==='tea'){for(let i=0;i<9;i++){let xx=-4+(i%3)*.8,zz=-2.7+Math.floor(i/3)*.65;box(xx,1.45+Math.floor(i/3)*.65,zz,.6,.5,.55,crate,g);box(xx,1.72+Math.floor(i/3)*.65,zz,.5,.06,.45,tea,g)}}
if(kind==='import'){for(let i=0;i<6;i++){box(-3.5+(i%3)*1.2,1.4+Math.floor(i/3)*.8,-2.7,.9,.65,.6,crate,g);box(-3.5+(i%3)*1.2,1.75+Math.floor(i/3)*.8,-2.7,.75,.05,.5,cream,g)}for(let i=0;i<4;i++)cyl(2+i*.7,1.4,-2.5,.32,.8,metal,g)}
if(kind==='coal'){for(let i=0;i<8;i++){let b=box(-3+(i%4)*1.1,.7+Math.floor(i/4)*.7,-2.6,.9,.6,.7,crate,g);cyl(-3+(i%4)*1.1,.95+Math.floor(i/4)*.7,-2.6,.25,.22,coal,g)}}
// open door side and interior sign marker
let door=box(5.2,1.4,5.12,1.6,2.8,.16,wood,g);door.userData={type:'door',name:name,description:`${name}：可進入查看貨物、櫃檯與店內工作區。這是互動式商行場景。`};interactive.push(door);g.userData.door=door;return g}
const interactive=[];shop(-28,-9,'茶葉商行','tea');shop(-8,-8,'洋貨洋行','import');shop(14,-8,'煤炭貨棧','coal');shop(34,-8,'船務貨棧','import');
// warehouse stacks labeled goods physically
function pile(x,z,label,ma,n){for(let i=0;i<n;i++){let b=box(x+(i%3)*1.3,.6+Math.floor(i/3)*1.15,z,.95,1.05,.95,ma);b.userData={type:'cargo',name:label,description:`貨物：${label}\n可見包裝：木箱／貨包。\n用途：港口倉儲、點貨後交由搬運工運往船舶或商行。`};interactive.push(b)} }pile(-20,-22,'茶葉木箱',crate,6);pile(0,-22,'進口洋布包',cream,6);pile(20,-22,'煤炭貨箱',coal,6);pile(40,-22,'陶器與雜貨箱',plaster,6);
// NPCs with recognizable clothes, head, hat, carrying baskets/box and job labels
function fabric(hex){
 const c=document.createElement('canvas');c.width=c.height=128;const q=c.getContext('2d');q.fillStyle=hex;q.fillRect(0,0,128,128);q.globalAlpha=.12;q.strokeStyle='#f5e7ce';q.lineWidth=1;for(let i=-128;i<256;i+=5){q.beginPath();q.moveTo(i,0);q.lineTo(i+128,128);q.stroke()}q.globalAlpha=.07;q.strokeStyle='#21170f';for(let i=-128;i<256;i+=7){q.beginPath();q.moveTo(i,0);q.lineTo(i-128,128);q.stroke()}const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.repeat.set(2,2);return new THREE.MeshStandardMaterial({map:t,color:0xffffff,roughness:.96});
}
function person(x,z,job,desc,action,carryMat){
 const g=new THREE.Group();g.position.set(x,0,z);scene.add(g);
 const worker=job.includes('工')||job.includes('搬運'), western=job.includes('洋行')||job.includes('外商')||job.includes('代理'), merchant=job.includes('商人')||job.includes('商販')||job.includes('買辦');
 const skinM=mat('#b98260',.92),skinShade=mat('#8e5d43'),hair=mat('#211a16'),eyeWhite=mat('#eee6d9'),iris=mat('#34241c'),dark=mat('#241d18'),gold=mat('#a9874e',.45,.35);
 const robeM=fabric(worker?'#8c7658':western?'#344252':merchant?'#493b32':'#76634b'),trimM=mat(worker?'#544638':'#b69a69'),pantsM=fabric(worker?'#4a4942':'#39332e'),shoeM=mat('#302820');
 const mesh=(geo,ma,par,pos)=>{const o=new THREE.Mesh(geo,ma);if(pos)o.position.set(...pos);o.castShadow=true;o.receiveShadow=true;par.add(o);return o};
 const ball=(par,ma,pos,scale)=>{let o=mesh(new THREE.SphereGeometry(1,24,18),ma,par,pos);o.scale.set(...scale);return o};
 const limb=(par,ma,rt,rb,len,y)=>{let pivot=new THREE.Group();pivot.position.y=y;par.add(pivot);mesh(new THREE.CylinderGeometry(rt,rb,len,16),ma,pivot,[0,-len/2,0]);ball(pivot,ma,[0,-len,0],[rb,rb,rb]);return pivot};
 // pelvis and torso, with a shaped robe rather than a box torso
 const pelvis=new THREE.Group();pelvis.position.y=1.02;g.add(pelvis);
 const robePts=worker?[[.20,-.83],[.36,-.72],[.39,-.28],[.32,.12],[.37,.55],[.17,.68]]:[[.40,-.88],[.46,-.72],[.43,-.18],[.34,.22],[.39,.58],[.18,.72]];
 const robe=mesh(new THREE.LatheGeometry(robePts.map(v=>new THREE.Vector2(v[0],v[1])),32),robeM,pelvis,[0,0,0]);
 // front opening, collar, placket and buttons
 const placket=mesh(new THREE.BoxGeometry(.075,1.18,.025),trimM,pelvis,[0,-.03,.365]);
 const collar=mesh(new THREE.BoxGeometry(.34,.13,.07),trimM,pelvis,[0,.57,.28]);
 for(let yy of [.35,.12,-.12,-.36])ball(pelvis,gold,[.055,yy,.385],[.025,.025,.018]);
 // waist sash and visible cuffs
 mesh(new THREE.CylinderGeometry(.385,.385,.12,32),trimM,pelvis,[0,-.28,0]);
 // legs: articulated hip-knee-ankle chains
 const legs=[];
 for(const side of [-1,1]){
   const hip=new THREE.Group();hip.position.set(side*.19,-.48,0);pelvis.add(hip);
   mesh(new THREE.CylinderGeometry(.14,.12,.43,18),pantsM,hip,[0,-.21,0]);
   const knee=new THREE.Group();knee.position.y=-.42;hip.add(knee);
   mesh(new THREE.CylinderGeometry(.115,.105,.40,18),pantsM,knee,[0,-.19,0]);
   ball(knee,shoeM,[0,-.40,.08],[.13,.10,.23]);
   legs.push({hip,knee});
 }
 // shoulders, sleeves, forearms, wrists and hands with fingers
 const arms=[];
 for(const side of [-1,1]){
   const shoulder=new THREE.Group();shoulder.position.set(side*.39,.43,.01);pelvis.add(shoulder);
   mesh(new THREE.CylinderGeometry(.145,.12,.48,18),robeM,shoulder,[0,-.23,0]);
   const elbow=new THREE.Group();elbow.position.y=-.46;shoulder.add(elbow);
   mesh(new THREE.CylinderGeometry(.115,.085,.42,18),robeM,elbow,[0,-.19,.015]);
   mesh(new THREE.CylinderGeometry(.092,.092,.10,18),trimM,elbow,[0,-.39,.015]);
   ball(elbow,skinM,[0,-.49,.045],[.085,.105,.07]);
   for(let f=0;f<4;f++)mesh(new THREE.CylinderGeometry(.018,.014,.105,8),skinM,elbow,[(f-1.5)*.033,-.575,.09]);
   arms.push({shoulder,elbow});
 }
 // neck and anatomically proportioned head
 mesh(new THREE.CylinderGeometry(.105,.12,.20,18),skinM,pelvis,[0,.69,0]);
 const headG=new THREE.Group();headG.position.set(0,.91,.015);pelvis.add(headG);
 ball(headG,skinM,[0,0,0],[.225,.285,.205]);
 // jaw/chin and ears
 ball(headG,skinM,[0,-.14,.035],[.15,.12,.16]);for(const side of [-1,1])ball(headG,skinShade,[side*.22,-.005,0],[.045,.075,.045]);
 // nose bridge and tip
 mesh(new THREE.ConeGeometry(.045,.13,12),skinM,headG,[0,-.015,.205]);ball(headG,skinM,[0,-.075,.22],[.055,.035,.045]);
 // eyes, pupils, brows, mouth - clearly readable at normal game distance
 for(const side of [-1,1]){ball(headG,eyeWhite,[side*.083,.055,.177],[.052,.035,.025]);ball(headG,iris,[side*.083,.055,.199],[.020,.025,.012]);ball(headG,dark,[side*.083,.057,.208],[.010,.016,.008]);mesh(new THREE.BoxGeometry(.075,.018,.025),hair,headG,[side*.083,.112,.18]);}
 mesh(new THREE.BoxGeometry(.085,.014,.018),skinShade,headG,[0,-.145,.194]);
 // hair, Qing queue braid for local male characters; foreign traders get period hat/hair
 ball(headG,hair,[0,.205,-.015],[.222,.105,.205]);
 if(!western){const cap=mesh(new THREE.CylinderGeometry(.205,.21,.10,24),darkwood,headG,[0,.245,0]);ball(headG,hair,[0,.29,0],[.13,.06,.13]);const braid=mesh(new THREE.CylinderGeometry(.035,.022,.48,10),hair,headG,[0,-.28,-.17]);braid.rotation.x=-.22;for(let yy=-.43;yy<-.12;yy+=.10)mesh(new THREE.TorusGeometry(.026,.006,6,12),trimM,headG,[0,yy,-.17]);}
 else {mesh(new THREE.CylinderGeometry(.24,.24,.035,24),darkwood,headG,[0,.19,0]);mesh(new THREE.CylinderGeometry(.15,.18,.17,20),darkwood,headG,[0,.28,0]);}
 // optional carried cargo held in front of the torso, not floating beside the body
 let cargo=null;if(carryMat){cargo=new THREE.Group();cargo.position.set(0,-.22,.52);pelvis.add(cargo);mesh(new THREE.BoxGeometry(.38,.34,.34),carryMat,cargo,[0,0,0]);for(let yy of [-.10,.10])mesh(new THREE.BoxGeometry(.40,.025,.36),darkwood,cargo,[0,yy,.01]);mesh(new THREE.BoxGeometry(.42,.025,.025),darkwood,cargo,[0,0,.18]);}
 // tiny job-specific details: shoulder towel for porters; ledger for shop/agency staff
 if(worker){mesh(new THREE.BoxGeometry(.12,.42,.18),cream,pelvis,[.30,.48,.08]).rotation.z=-.25;}
 if(merchant||western){const ledger=mesh(new THREE.BoxGeometry(.22,.28,.035),darkwood,pelvis,[.28,-.02,.35]);mesh(new THREE.BoxGeometry(.18,.23,.012),cream,pelvis,[.28,-.02,.373]);}
 const label=mesh(new THREE.BoxGeometry(1.25,.045,.045),cream,g,[0,2.65,0]);
 g.userData={type:'npc',name:job,description:`職業：${job}\n目前工作：${action}\n工作流程：${desc}\n人物外觀：清末服裝、可辨識五官、關節式四肢與手部。`,walk:true,baseX:x,baseZ:z,phase:Math.random()*6,legs,arms,pelvis,cargo,worker};
 interactive.push(headG,label);return g;
}
const npcs=[];npcs.push(person(-23,-17,'茶葉包裝工','把茶葉分級、裝入茶箱並封包，準備入庫。','裝箱、封口與搬運',tea));npcs.push(person(-15,-18,'貨棧搬運工','將已封裝茶箱由貨棧送往碼頭堆貨區。','搬運茶箱',crate));npcs.push(person(-4,-16,'洋行買辦','協助外商與本地商人溝通，核對貨單、價格與交貨。','翻譯、議價、點貨',cream));npcs.push(person(4,-18,'洋布商販','展示進口布匹、量布並向顧客介紹商品。','量布、售貨',cream));npcs.push(person(17,-16,'煤炭搬運工','將煤炭裝袋或裝箱，再運往船邊裝船。','搬煤、堆貨',coal));npcs.push(person(27,-18,'船務代理','核對船貨清單、安排碼頭貨物與船員交接。','核對貨單、安排裝船',crate));npcs.push(person(39,-17,'陶器雜貨商','整理進口陶器與日用雜貨，展示給街市顧客。','整理貨架、售貨',plaster));
// street stalls and visible item labels via signs
for(let i=0;i<12;i++){let x=-40+i*7;box(x,1,-1,3,1.5,2,wood);box(x,1.9,-1,3,.15,2,cream);cyl(x-.6,2.3,-1,.25,.5,tea);box(x+.6,2.2,-1,.6,.5,.6,crate)}
// Collision system: player/NPCs cannot walk through solid buildings, cargo piles, walls or ship hulls.
// Rectangular blockers use world-space X/Z footprints; door interaction still provides the intended shop entry.
const blockers=[];const block=(x,z,hx,hz)=>blockers.push({x,z,hx,hz});
// Shop footprints (leave exterior approach area open; E interaction enters through designated door)
for(const x of [-28,-8,14,34]) block(x,-8,6.55,4.9);
// Cargo stacks and street stall counters
for(const x of [-20,0,20,40]) block(x,-22,2.3,1.5);
for(let i=0;i<12;i++)block(-40+i*7,-1,1.65,1.15);
// quay and ship hulls
block(-12,-39,7.2,2.5);block(26,-40,7.2,2.5);
function collides(x,z,r=.48){return blockers.some(b=>Math.abs(x-b.x)<b.hx+r&&Math.abs(z-b.z)<b.hz+r)}
// walkable ground boundaries, player height fixed, no flying
let player=new THREE.Vector3(0,1.65,15),yaw=0,pitch=-.08,cameraInside=false;camera.position.copy(player);const keys={};addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.key==='Escape'){document.exitPointerLock?.()}if(e.key.toLowerCase()==='e')interact()});addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);let dragging=false,lastX=0,lastY=0;renderer.domElement.addEventListener('click',()=>{if(!isMobile())renderer.domElement.requestPointerLock?.()});document.addEventListener('mousemove',e=>{if(document.pointerLockElement===renderer.domElement){yaw-=e.movementX*.0022;pitch-=e.movementY*.0018;pitch=Math.max(-.6,Math.min(.5,pitch))}else if(dragging){yaw-=(e.clientX-lastX)*.004;pitch-=(e.clientY-lastY)*.003;pitch=Math.max(-.6,Math.min(.5,pitch));lastX=e.clientX;lastY=e.clientY}});renderer.domElement.addEventListener('touchstart',e=>{if(e.touches.length){dragging=true;lastX=e.touches[0].clientX;lastY=e.touches[0].clientY}},{passive:true});renderer.domElement.addEventListener('touchmove',e=>{if(dragging&&e.touches.length){yaw-=(e.touches[0].clientX-lastX)*.004;pitch-=(e.touches[0].clientY-lastY)*.003;pitch=Math.max(-.6,Math.min(.5,pitch));lastX=e.touches[0].clientX;lastY=e.touches[0].clientY}},{passive:true});renderer.domElement.addEventListener('touchend',()=>dragging=false);
function isMobile(){return innerWidth<700}function move(k){keys[k]=true;setTimeout(()=>keys[k]=false,180)}document.getElementById('f').onclick=()=>move('w');document.getElementById('b').onclick=()=>move('s');document.getElementById('l').onclick=()=>move('a');document.getElementById('r').onclick=()=>move('d');document.getElementById('up').onclick=interact;document.getElementById('look').onclick=()=>{yaw+=.5};
function interact(){let nearest=null,dist=4;for(let o of interactive){let p=new THREE.Vector3();o.getWorldPosition(p);let d=p.distanceTo(camera.position);if(d<dist){dist=d;nearest=o}}if(nearest){let u=nearest.userData;if(u.type==='door'){// teleport gently inside room of nearest shop
let p=new THREE.Vector3();nearest.getWorldPosition(p);player.set(p.x-2,1.65,p.z-3);cameraInside=true;camera.position.copy(player);info.style.display='block';info.innerHTML=`<b>${u.name}｜室內</b><br>你已進入商行內部。可看到櫃檯、木架、包裝貨物與店內陳設。<br><br>按 E 可離開／繼續探索。`;nearest.userData.type='exit';nearest.userData.description='按 E 離開室內回到街道。'}else if(u.type==='exit'){player.set(nearest.position.x,1.65,nearest.position.z+8);cameraInside=false;camera.position.copy(player);nearest.userData.type='door';info.style.display='none'}else{info.style.display='block';info.innerHTML=`<b>${u.name||'貨物'}</b><br>${(u.description||'').replaceAll('\n','<br>')}`;document.getElementById('task').textContent='查看資料：'+(u.name||'港口物件')}}else{info.style.display='none'}}
// raycast click to identify visible NPC/cargo and signs
const ray=new THREE.Raycaster(),mouse=new THREE.Vector2();addEventListener('click',e=>{if(document.pointerLockElement)return;mouse.x=e.clientX/innerWidth*2-1;mouse.y=-(e.clientY/innerHeight)*2+1;ray.setFromCamera(mouse,camera);let hits=ray.intersectObjects(interactive,true);if(hits.length){let o=hits[0].object;while(o&&!o.userData.type)o=o.parent;if(o&&o.userData.type){info.style.display='block';info.innerHTML=`<b>${o.userData.name||'港口物件'}</b><br>${(o.userData.description||'').replaceAll('\n','<br>')}`}}});
let clock=new THREE.Clock();function animate(){requestAnimationFrame(animate);let dt=Math.min(clock.getDelta(),.04);let dir=new THREE.Vector3();if(keys.w||keys.arrowup)dir.z-=1;if(keys.s||keys.arrowdown)dir.z+=1;if(keys.a||keys.arrowleft)dir.x-=1;if(keys.d||keys.arrowright)dir.x+=1;if(dir.length()){dir.normalize().applyAxisAngle(new THREE.Vector3(0,1,0),yaw);let speed=dt*(keys.shift?6:3.2),nx=player.x+dir.x*speed,nz=player.z+dir.z*speed;if(nx>=-58&&nx<=58&&!collides(nx,player.z))player.x=nx;if(nz>=-44&&nz<=28&&!collides(player.x,nz))player.z=