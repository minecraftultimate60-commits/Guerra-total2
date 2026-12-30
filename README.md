# Guerra-total2

<!DOCTYPE html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<title>Guerra Total 2: A Queda da Humanidade</title>
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#121a14;color:#f0ead8;font:15px system-ui,sans-serif;touch-action:none;user-select:none}
canvas{display:block}
.h{position:fixed;text-shadow:0 1px 3px #000;pointer-events:none}
#st{left:10px;top:calc(8px + env(safe-area-inset-top,0px));width:170px}
.b{height:8px;background:#0008;margin:2px 0 5px}.b i{display:block;height:100%}
#ms{right:10px;top:calc(52px + env(safe-area-inset-top,0px));text-align:right;max-width:46%}
#cr{left:50%;top:50%;transform:translate(-50%,-50%);font-size:26px}
#tip{left:0;right:0;top:64%;text-align:center}
#fl{inset:0;background:#c22;opacity:0}
#rd{left:10px;top:calc(150px + env(safe-area-inset-top,0px));border-radius:50%;background:#0d130fbb;border:1px solid #b9a66a}
button,select,input{font:inherit;background:#26321fdd;color:#f0ead8;border:1px solid #b9a66a;border-radius:4px;padding:10px 14px}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:center;gap:10px;padding:env(safe-area-inset-top,16px) 8vw;background:linear-gradient(90deg,#0d130ff2,#0d130f55);overflow:auto}
h1{font:900 clamp(34px,8vw,72px)/.95 Impact,"Arial Narrow",sans-serif;margin:0;color:#e2c46c}
#menu button{width:240px;text-align:left}p{max-width:52ch;margin:4px 0}
.t{z-index:10;pointer-events:auto;position:fixed;width:62px;height:62px;border-radius:50%;padding:0;font:600 11px system-ui;display:none;flex-direction:column;align-items:center;justify-content:center;touch-action:none;border:2px solid #fff7;background:#0c140c88;margin:0 env(safe-area-inset-right,0px) env(safe-area-inset-bottom,0px) env(safe-area-inset-left,0px)}
.t b{font-size:20px;line-height:1.1}.t.on{background:#e2c46ccc;color:#111}
#joy{left:24px;bottom:24px;width:130px;height:130px}#joy i{width:56px;height:56px;border-radius:50%;background:#e2c46ccc;pointer-events:none}
body.rot{position:fixed;top:0;transform-origin:0 0;transform:rotate(90deg)}
#pz{position:fixed;right:10px;top:calc(6px + env(safe-area-inset-top,0px))}
[hidden]{display:none!important}
.cine .h:not(#sub):not(.bar),.cine .t,.cine #pz{display:none!important}.bar{position:fixed;left:0;right:0;height:11%;background:#000;display:none}.cine .bar{display:block}#skip{display:none;position:fixed;right:12px;bottom:12%;z-index:2}.cine #skip{display:block}#menu .sel{background:#e2c46c;color:#111}
#opt{position:fixed;inset:0;z-index:5;overflow:auto;background:#10170f;padding:16px;touch-action:pan-y}fieldset{border:1px solid #b9a66a;margin:12px 0;max-width:640px}legend{color:#e2c46c;font-weight:700}label{display:flex;justify-content:space-between;align-items:center;gap:10px;margin:8px 0}#tv{position:fixed;inset:11% 0;pointer-events:none;border:4px solid #b22}#tv b{background:#b22;padding:4px 8px}#tv i{position:absolute;left:8px;bottom:30px;font:64px serif;background:#123;border-radius:8px}#tv canvas{position:absolute;right:8px;top:8px;width:40%;max-width:260px}#tv span{position:absolute;bottom:0;left:0;right:0;background:#b22;padding:4px}#fim{position:fixed;inset:0;z-index:4;background:#000;display:flex;align-items:center;justify-content:center;font:900 9vw Impact,sans-serif;color:#e33}#sub{z-index:3}
canvas,.t{touch-action:none;-webkit-touch-callout:none;-webkit-user-select:none} .t{z-index:20; -webkit-tap-highlight-color:transparent} #skip{z-index:30;touch-action:manipulation}
</style></head><body>
<div id="fl" class="h"></div>
<div id="st" class="h"></div><canvas id="rd" class="h" width="110" height="110"></canvas><div id="ms" class="h"></div><div id="cr" class="h">+</div><div id="tip" class="h"></div>
<button id="pz">Pausa</button>
<button class="t" id="joy" aria-label="Mover"><i></i></button>
<button class="t" data-k="fire" style="right:22px;bottom:42px;width:92px;height:92px;background:#a82a1eaa"><b>◎</b>Atirar</button>
<button class="t" data-k="Space" style="right:128px;bottom:20px"><b>⤒</b>Pular</button>
<button class="t" data-k="ShiftLeft" style="left:34px;bottom:168px"><b>»</b>Correr</button>
<button class="t" data-k="KeyG" style="right:126px;bottom:92px"><b>●</b>Granada</button>
<button class="t" data-k="KeyR" style="right:38px;bottom:144px"><b>↻</b>Recarga</button>
<button class="t" data-k="KeyE" style="right:110px;bottom:165px"><b>✋</b>Usar</button>
<button class="t" data-k="KeyF" style="right:24px;bottom:215px"><b>⛟</b>Veículo</button>
<button class="t" data-k="KeyL" style="left:110px;bottom:168px"><b>✦</b>Lanterna</button>
<button class="t" data-k="aim" style="right:22px;bottom:286px"><b>⌖</b>Mira</button>
<div id="sub" class="h" style="left:8%;right:8%;top:14%;text-align:center"></div>
<div class="bar h" style="top:0"></div><div class="bar h" style="bottom:0"></div><button id="skip">Pular cena ⏭</button>
<div id="opt" hidden><h2>Configurações</h2><button class="vt">← Menu principal</button><fieldset><legend>Dificuldade</legend><label>Nível<select id="dif"><option value="0">Fácil</option><option value="1">Médio</option><option value="2">Difícil</option></select></label></fieldset><fieldset><legend>Câmera</legend><label>Perspectiva (tecla V)<select id="cm"><option value="0">Primeira pessoa</option><option value="1">Terceira pessoa</option><option value="2">Segunda pessoa (visão do inimigo)</option></select></label><label>Sensibilidade da câmera<input id="sen" type="range" min="1" max="8" value="3"></label><label>Sensibilidade da mira<input id="sm" type="range" min="1" max="8" value="2"></label><label>Inverter vertical<input id="inv" type="checkbox"></label></fieldset><fieldset><legend>Gráficos</legend><label>Modo<select id="q"><option value="0">Leve</option><option value="1">Alto</option></select></label><label>Cenário<select id="nat"><option value="0">Normal</option><option value="1">Natal com neve</option></select></label></fieldset><fieldset><legend>Áudio</legend><label>Geral<input id="vol" type="range" min="0" max="10" value="8"></label><label>Música<input id="vm" type="range" min="0" max="10" value="4"></label><label>Efeitos<input id="vol_e" type="range" min="0" max="10" value="8"></label><label>Diálogos<input id="vd" type="range" min="0" max="10" value="10"></label></fieldset><fieldset><legend>Acessibilidade</legend><label>Legendas<input id="leg" type="checkbox"></label><label>Tamanho das legendas<input id="tl" type="range" min="12" max="30" value="17"></label><label>Opacidade da interface<input id="op" type="range" min="3" max="10" value="10"></label></fieldset><fieldset><legend>Controles</legend><label>Tamanho dos botões<input id="tb" type="range" min="7" max="13" value="10"></label><label>Canhoto (inverte os lados)<input id="can" type="checkbox"></label><button id="hz">Jogar na horizontal</button><p>WASD move, mouse mira, clique atira, Espaço pula, Shift corre, E interage, F veículo, R recarrega, G granada, L lanterna, V câmera.</p></fieldset><button class="vt">← Menu principal</button></div><div id="tv" hidden><b>● AO VIVO · JORNAL MUNDIAL</b><i>👩‍💼</i><canvas id="mp" width="160" height="90"></canvas><span></span></div><div id="fim" hidden>GUERRA TOTAL III</div>
<div id="menu">
<h1 id="ttl">Guerra Total 2:<br>A Queda da Humanidade</h1>
<p id="msg">Operação 1: Linha de Frente. Lidere o esquadrão da Aliança Azul e tome a colina da Legião Rubra.</p>
<button id="play">Jogar</button><button id="re" hidden>Reiniciar campanha</button>
<button id="bc">Configurações</button><button id="bk">Créditos</button>
<p id="cred" hidden>Jogo de ficção criado com Claude, renderizado com Three.js. Facções e equipamentos são inventados.</p>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
if(!window.THREE){document.body.innerHTML="<p style=padding:24px>Não foi possível carregar o motor 3D. Conecte-se à internet e recarregue a página.</p>";throw new Error("Three.js não carregou")}
const $=s=>document.getElementById(s),T=THREE,R=(a,b)=>a+Math.random()*(b-a),V=(x,y,z)=>new T.Vector3(x,y,z);
const touch=('ontouchstart' in window)||navigator.maxTouchPoints>0||matchMedia('(pointer:coarse)').matches||/Android|iPhone|iPad|iPod/i.test(navigator.userAgent);
const ren=new T.WebGLRenderer({antialias:true,powerPreference:'high-performance'});document.body.prepend(ren.domElement);
const sc=new T.Scene(),cam=new T.PerspectiveCamera(68,1,.3,900);
sc.background=new T.Color();sc.fog=new T.Fog(0,60,420);
const hemi=new T.HemisphereLight(0xbfd8ff,0x4a3f2a,.7),sun=new T.DirectionalLight(0xfff0d0,1),boom=new T.PointLight(0xff8a30,0,70);
sc.add(hemi,sun,sun.target,boom);
const torch=new T.SpotLight(0xfff2d0,0,70,.5,.5,1);sc.add(torch,torch.target);
Object.assign(sun.shadow.camera,{left:-55,right:55,top:55,bottom:-55,far:300});sun.shadow.mapSize.set(1024,1024);
let rot=false;
const IDS='dif cm sen sm inv q nat vol vm vol_e vd leg tl op tb can'.split(' '),val=i=>+$(i).value;
$('hz').onclick=async()=>{if(rot){rot=false;document.exitFullscreen&&document.fullscreenElement&&document.exitFullscreen()}else{try{await document.documentElement.requestFullscreen();await screen.orientation.lock('landscape')}catch(e){rot=innerHeight>innerWidth}}quality()};
function quality(){const h=$('q').value==1;ren.shadowMap.enabled=h;sun.castShadow=h;const r=rot&&innerHeight>innerWidth,W=r?innerHeight:innerWidth,Hh=r?innerWidth:innerHeight,s=document.body.style;document.body.classList.toggle('rot',r);s.width=W+'px';s.height=Hh+'px';if(grama){grama.visible=h&&!natal;rain.geometry.setDrawRange(0,h?1200:350)}cam.far=h?900:450;s.left=r?innerWidth+'px':'0';ren.setPixelRatio(Math.min(devicePixelRatio,h?2.5:2));ren.setSize(W,Hh);cam.aspect=W/Hh;cam.updateProjectionMatrix();sc.traverse(o=>{if(o.material)o.material.needsUpdate=true})}
$('q').value=touch?0:1;$('leg').checked=true;addEventListener('resize',quality);

let chao,folhas,grama,enfeites,natal=false,cine=null,ultima=0;
// terreno
function tex(draw,n){const c=document.createElement('canvas');c.width=c.height=128;draw(c.getContext('2d'));const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(n,n);t.anisotropy=8;return t}
const win=tex(x=>{x.fillStyle='#ddd';x.fillRect(0,0,128,128);for(let i=0;i<16;i++){x.fillStyle=Math.random()<.15?'#e8b85a':'#222a33';x.fillRect(i%4*32+7,(i/4|0)*32+6,18,21)}},2);
const flat=[[20,-120,45],[0,0,45],[0,180,75],[-180,-40,55],[170,-70,45],[60,-220,60]];
function H(x,z){let h=Math.sin(x*.035)*Math.cos(z*.028)*5+Math.sin((x+z)*.011)*4+Math.pow(Math.max(0,Math.hypot(x,z)-280)/22,2)*(3+Math.sin(x*.07)+Math.cos(z*.06));for(const[a,b,r]of flat)h*=Math.min(1,Math.max(0,(Math.hypot(x-a,z-b)-r)/40));return h}
const mats={},M=c=>mats[c]||(mats[c]=new T.MeshStandardMaterial({color:c,roughness:.85,flatShading:true}));
{const g=new T.PlaneGeometry(900,900,150,150);g.rotateX(-Math.PI/2);const p=g.attributes.position,col=[];
for(let i=0;i<p.count;i++){const x=p.getX(i),z=p.getZ(i),y=H(x,z);p.setY(i,y);const c=new T.Color(y>45?0xe8edf0:y>18?0x6d675c:0x4d6336).multiplyScalar(R(.85,1.1));col.push(c.r,c.g,c.b)}
g.setAttribute('color',new T.Float32BufferAttribute(col,3));g.computeVertexNormals();const m=new T.Mesh(g,new T.MeshStandardMaterial({map:tex(x=>{for(let i=0;i<4096;i++){const v=R(190,255)|0;x.fillStyle=`rgb(${v},${v},${v})`;x.fillRect(i%64*2,(i/64|0)*2,2,2)}},160),vertexColors:true,roughness:1}));m.receiveShadow=true;sc.add(m);chao=m}
function box(w,h,d,c,x,y,z,par=sc){const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.set(x,y,z);m.castShadow=m.receiveShadow=true;par.add(m);return m}
const walls=[],trees=[];
function solid(w,h,d,c,x,z){const m=box(w,h,d,c,x,H(x,z)+h/2,z);walls.push(new T.Box3(V(x-w/2,-5,z-d/2),V(x+w/2,H(x,z)+h,z+d/2)));return m}
// cidade destruída
for(let i=-2;i<=2;i++)for(let j=-2;j<=2;j++){if(!i||!j)continue;const x=i*26,z=180+j*26,h=R(5,22);solid(13,h,13,0,x,z).material=new T.MeshStandardMaterial({color:[0x9a948a,0xb09278,0x7d8288][(i+j+6)%3],map:win,roughness:.8});for(let k=0;k<5;k++)box(R(1,4),R(.5,3),R(1,4),0x55504a,x+R(-9,9),R(0,1),z+R(-9,9)).rotation.set(R(0,1),R(0,3),R(0,1));box(3,R(2,5),3,0x3c3a37,x+R(-5,5),h+1,z+R(-5,5));box(14,.6,14,0x3c3a37,x,h,z)}
// bases
for(const[x,z,c]of[[-180,-40,0x6b3a32],[170,-70,0x34506b],[0,0,0x34506b]]){for(const[a,b]of[[-22,-18],[22,-18],[-22,18]])solid(12,5,9,c,x+a,z+b);solid(4,14,4,0x555a50,x+28,z+24);box(7,3,7,c,x+28,15,z+24);for(let i=-30;i<=30;i+=6)if(Math.abs(i)>8)box(5,1.3,1.5,0x9a8a62,x+i,.6,z+34)}
// florestas
{const n=1400,tr=new T.InstancedMesh(new T.CylinderGeometry(.3,.5,3,5),M(0x4a3625),n),lf=new T.InstancedMesh(new T.ConeGeometry(2.4,7,6),M(0x24462a),n),o=new T.Object3D();
for(let i=0;i<n;){const x=R(-320,320),z=R(-320,320);if(flat.some(f=>Math.hypot(x-f[0],z-f[1])<f[2]+8))continue;const s=R(.7,1.5);o.scale.setScalar(s);o.position.set(x,H(x,z)+1.5*s,z);o.updateMatrix();tr.setMatrixAt(i,o.matrix);o.position.y+=4*s;o.updateMatrix();lf.setMatrixAt(i++,o.matrix);trees.push([x,z,.5*s])}
lf.castShadow=true;sc.add(tr,lf);folhas=lf}
{const n=6000,g=new T.InstancedMesh(new T.ConeGeometry(.18,.7,3),M(0x6d8a42),n),o=new T.Object3D();for(let i=0;i<n;i++){const x=R(-220,220),z=R(-220,220);o.position.set(x,H(x,z)+.25,z);o.scale.setScalar(R(.6,1.5));o.updateMatrix();g.setMatrixAt(i,o.matrix)}sc.add(g);grama=g}

// cenários
const corOrig=chao.geometry.attributes.color.array.slice(),folhaOrig=folhas.material;
function enfeitar(){const n=folhas.count,g=new T.Group(),o=new T.Object3D(),m=new T.Matrix4(),p=V(),q=new T.Quaternion(),e=V();
const topo=new T.InstancedMesh(new T.ConeGeometry(1.7,4.9,6),M(0x1f5a3a),n),est=new T.InstancedMesh(new T.OctahedronGeometry(.6),new T.MeshBasicMaterial({color:0xffd83a}),n),bola=new T.InstancedMesh(new T.OctahedronGeometry(.28),new T.MeshBasicMaterial(),n*5),cor=new T.Color();
for(let i=0;i<n;i++){folhas.getMatrixAt(i,m);m.decompose(p,q,e);const k=e.x,pos=(mesh,j,x,y,z)=>{o.position.set(p.x+x*k,p.y+y*k,p.z+z*k);o.scale.setScalar(k);o.updateMatrix();mesh.setMatrixAt(j,o.matrix)};pos(topo,i,0,2.2,0);pos(est,i,0,4.9,0);
for(let b=0;b<5;b++){const a=b*2.5+i,h=-2.6+b*.9,rr=2.4*(3.5-h)/7+.1;pos(bola,i*5+b,Math.cos(a)*rr,h,Math.sin(a)*rr);bola.setColorAt(i*5+b,cor.set([0xff2a2a,0xffc400,0x2a8cff][(b+i)%3]))}}
g.add(topo,est,bola);sc.add(g);return g}
function cenario(n){natal=n;const c=chao.geometry.attributes.color;if(n)for(let i=0;i<c.count;i++){const v=R(1.5,1.65);c.setXYZ(i,v,v,v*1.06)}else c.array.set(corOrig);c.needsUpdate=true;
if(n&&!enfeites)enfeites=enfeitar();if(enfeites)enfeites.visible=n;folhas.material=n?M(0x1f5a3a):folhaOrig;grama.visible=!n&&$('q').value==1;rain.material.color.set(n?0xffffff:0xaac4dd);rain.material.size=n?.4:.22;}
function aplicar(){$('sub').style.fontSize=val('tl')+'px';$('sub').style.display=$('leg').checked?'':'none';['st','ms','rd','tip'].forEach(i=>$(i).style.opacity=val('op')/10);
document.querySelectorAll('.t').forEach(b=>{b.style.zoom=val('tb')/10;b.dataset.l??=b.style.left;b.dataset.r??=b.style.right;if(b.id=='joy'){b.dataset.l='24px';b.dataset.r=''}const c=$('can').checked;b.style.left=c?b.dataset.r||'auto':b.dataset.l||'auto';b.style.right=c?b.dataset.l||'auto':b.dataset.r||'auto'});
if(natal!=(val('nat')==1))cenario(val('nat')==1);quality();try{localStorage.gt2cfg=JSON.stringify(IDS.map(i=>$(i).type=='checkbox'?$(i).checked:$(i).value))}catch(e){}}

// personagens e veículos
function soldier(c){const g=new T.Group(),a=g.arms=new T.Group(),skin=0xc89b78;box(.82,1,.45,c,0,1.5,0,g);box(.9,.62,.56,0x3b432d,0,1.66,0,g);box(.62,.7,.3,0x4a4a32,0,1.6,-.42,g);box(.86,.14,.52,0x1c1c18,0,1.08,0,g);box(.44,.46,.44,skin,0,2.27,0,g);box(.56,.24,.58,0x33402c,0,2.55,0,g);box(.36,.08,.04,0x151515,0,2.32,.23,g);
const limb=(p,q,w,col)=>{const u=V(...p),v=V(...q),m=box(w,w,u.distanceTo(v),col,0,0,0,a);m.position.copy(u).lerp(v,.5);m.lookAt(v)};
limb([-.54,0,0],[-.62,-.45,.2],.28,c);limb([-.62,-.45,.2],[-.3,-.3,.65],.22,c);limb([.54,0,0],[.45,-.42,.55],.28,c);limb([.45,-.42,.55],[-.15,-.22,1.2],.22,c);box(.18,.18,.18,skin,-.28,-.3,.66,a);box(.18,.18,.18,skin,-.17,-.24,1.2,a);
box(.18,.26,.9,0x2b3036,-.24,-.14,.85,a);box(.09,.09,.75,0x555d66,-.24,-.1,1.65,a);box(.15,.28,.45,0x7a5a34,-.24,-.18,.22,a);box(.13,.42,.2,0x15171a,-.24,-.44,.95,a);box(.1,.12,.4,0x111111,-.24,.07,.8,a);a.position.y=1.9;g.add(a);
g.legs=[-.23,.23].map(x=>{const p=new T.Group();p.position.set(x,1,0);box(.34,.85,.36,0x2d3128,0,-.42,0,p);box(.36,.22,.5,0x17140f,0,-.9,.06,p);g.add(p);return p});sc.add(g);return g}
function vehicle(type,x,z,c){const g=new T.Group(),tank=type!='Jipe'&&type!='Caminhão',L=type=='Jipe'?4:6;box(3,1.1,L,c,0,1.2,0,g);
if(tank){for(const s of[-1.7,1.7])box(.8,1,L+.6,0x1d1f1c,s,.7,0,g);const t=g.turret=new T.Group();t.position.y=2.3;box(2.2,1,2.6,c,0,0,0,t);box(.35,.35,4,0x222222,0,0,3,t);g.add(t)}
else{box(2.8,1.3,1.8,c,0,2.3,type=='Jipe'?0:1.8,g);if(type=='Caminhão')box(3,2,3.4,0x66704a,0,2.7,-1.2,g);for(const a of[-1.6,1.6])for(const b of[-L/3,L/3]){const w=new T.Mesh(new T.CylinderGeometry(.75,.75,.6,10),M(0x151515));w.rotation.z=Math.PI/2;w.position.set(a,.75,b);g.add(w)}}
g.position.set(x,H(x,z),z);sc.add(g);return{g,type,tank,v:0,hp:{Jipe:150,'Caminhão':250,Tanque:500}[type]}}

let units=[],cars=[],fx=[],P,S,run=false,yaw=0,pitch=.15,K={},time=95,msg='',msgT=0;
const beam=new T.Mesh(new T.CylinderGeometry(1,1,120,8,1,true),new T.MeshBasicMaterial({color:0xffd34d,transparent:true,opacity:.3,depthWrite:false}));sc.add(beam);
function unit(team,x,z,boss){const g=boss?vehicle('Tanque',x,z,0x7a201a).g:soldier(team?0x8c2f25:0x2f5f8c);if(boss)g.scale.setScalar(2);g.position.set(x,H(x,z),z);const u={g,team,boss,hp:boss?800:team?60:140,cd:R(0,2),home:g.position.clone(),alert:false};units.push(u);return u}
const squad=(n,team,x,z,r=30)=>{for(let i=0;i<n;i++)unit(team,x+R(-r,r),z+R(-r,r))};
// dublagem: para usar áudio real, coloque em AUDIO, ex.: AUDIO.c1='data:audio/mp3;base64,...'
const AUDIO={},VOZ={Apresentador:[1.15,1.05],Comandante:[.7,.95],Protagonista:[1,1.05],Soldado:[1.3,1.15]};
let fila=[],falaT=0,clip,guns=[];
function fala(id,q,t){fila.push({id,q,t})}
function calar(){fila=[];falaT=0;clip&&clip.pause();window.speechSynthesis&&speechSynthesis.cancel();$('sub').textContent=''}
let tk=0;function dialogo(dt){if((falaT-=dt)>0)return;const f=fila.shift();if(!f){$('sub').textContent='';return}const k=++tk,v=val('vol')*val('vd')/100,fim=()=>{if(k==tk)falaT=.4};falaT=1.5+f.t.length*.075;$('sub').textContent=f.q+': '+f.t;
if(AUDIO[f.id]){clip=new Audio(AUDIO[f.id]);clip.volume=v;falaT=60;clip.onended=fim;clip.play().catch(fim)}else if(window.speechSynthesis&&v){const u=new SpeechSynthesisUtterance(f.t);u.lang='pt-BR';[u.pitch,u.rate]=VOZ[f.q];u.volume=v;falaT=3+f.t.length*.11;u.onend=fim;speechSynthesis.speak(u)}}
let nota=0;setInterval(()=>{const v=AC&&run?val('vol')*val('vm')/100:0;if(!v)return;const o=AC.createOscillator(),g=AC.createGain(),t=AC.currentTime;o.type='triangle';o.frequency.value=[55,65,73,49][nota++/4&3]*(nota%4?1:2);g.gain.setValueAtTime(v*.25,t);g.gain.exponentialRampToValueAtTime(.001,t+.6);o.connect(g);g.connect(AC.destination);o.start();o.stop(t+.6)},600);
function say(t){msg=t;msgT=4}
const inimigos=(n,x,z,r)=>{for(let i=0;i<n;i++)unit(1,x+R(-r,r),z+R(-r,r)).goal=true};
const perto=(x,z,d)=>Math.hypot(P.g.position.x-x,P.g.position.z-z)<d,limpo=()=>!units.some(u=>u.goal);
// etapas: nome, x, z, preparo, condição
const E=[
['Reúna-se no ponto de partida',0,-35,()=>{fala('c1','Comandante','Atenção, esquadrão. A Legião Rubra domina a colina ao sul. Reúnam-se no ponto de partida.');fala('p1','Protagonista','Entendido. Fiquem comigo.')},()=>perto(0,-35,9)],
['Rompa a linha inimiga',20,-110,()=>{inimigos(10,20,-110,22);fala('s1','Soldado','Contato à frente! Eles estão entrincheirados!')},limpo],
['Socorra o esquadrão Bravo (E)',-35,-160,()=>{for(let i=0;i<3;i++)unit(0,-35+R(-5,5),-160+R(-5,5));inimigos(8,-55,-175,15);fala('s2','Soldado','Aqui é Bravo! Estamos cercados, precisamos de ajuda!')},()=>S.ok],
['Sabote os 2 canhões (E em cada)',60,-205,()=>{for(const[x,z]of[[40,-200],[85,-232]]){const g=new T.Group();box(2.4,1.4,3,0x4a3a30,0,.8,0,g);box(.6,.6,5,0x222222,0,1.8,2,g).rotation.x=-.3;g.position.set(x,H(x,z),z);sc.add(g);guns.push(g);inimigos(5,x,z,12)}fala('c2','Comandante','Os canhões deles estão massacrando nossa infantaria. Coloquem cargas nos dois.')},()=>!guns.length],
['Conquiste e defenda a colina',60,-220,()=>{S.t=90;S.w=0;fala('c3','Comandante','Segurem a posição por noventa segundos. O reforço está a caminho.');fala('p2','Protagonista','Lanternas prontas. Ninguém passa.')},dt=>{if(!perto(60,-220,35))return false;S.t-=dt;if((S.w-=dt)<0&&S.t>15){S.w=25;const a=R(0,6.3);for(let i=0;i<6;i++){const u=unit(1,60+Math.sin(a)*65+R(-6,6),-220+Math.cos(a)*65+R(-6,6));u.rush=V(60,0,-220);u.alert=true}}return S.t<=0}]];
const alvo=(x,z,civ)=>{const g=civ?soldier(0xc9a23a):new T.Group();if(civ)g.arms.visible=false;else{box(1.6,1.4,1.2,0x55504a,0,.7,0,g);box(.15,3,.15,0x222222,0,2.6,0,g);sc.add(g)}g.civ=civ;g.position.set(x,H(x,z),z);guns.push(g)};
const torre=(x,z,i)=>{const g=new T.Group();box(.5,14,.5,0x8a8f95,0,7,0,g);for(let k=3;k<14;k+=3)box(3-k*.15,.2,.2,0x8a8f95,0,k,0,g);box(2,2,2,[0xd33,0xdd3,0x3ad][i],0,14.5,0,g);box(2.4,1.5,2,0x55504a,0,.75,0,g);g.position.set(x,H(x,z),z);g.civ=false;g.nome=['Antena Norte (vermelha)','Antena Oeste (amarela)','Antena Sul (azul)'][i];sc.add(g);guns.push(g);inimigos(3,x,z,14)};
const ir=(n,x,z,q,t,id)=>[n,x,z,()=>fala(id,q,t),()=>perto(x,z,10)];
const limpar=(n,x,z,qt,t,id)=>[n,x,z,()=>{inimigos(qt,x,z,22);fala(id,'Soldado',t)},limpo];
const usar=(n,x,z,lista,civ,t,id)=>[n,x,z,()=>{lista.forEach(([a,b])=>{alvo(a,b,civ);inimigos(3,a,b,14)});fala(id,'Comandante',t)},()=>!guns.length];
const defender=(n,x,z,seg,t,id)=>[n,x,z,()=>{S.t=seg;S.w=0;fala(id,'Comandante',t)},dt=>{if(!perto(x,z,40))return false;S.t-=dt;if((S.w-=dt)<0&&S.t>15){S.w=25;const a=R(0,6.3);for(let i=0;i<6;i++){const u=unit(1,x+Math.sin(a)*60+R(-6,6),z+Math.cos(a)*60+R(-6,6));u.rush=V(x,0,z);u.alert=true}}return S.t<=0}];
E.push(
ir('Op.2 Território Hostil: avance a oeste',-80,-60,'Comandante','Boa conquista. Agora precisamos cruzar o território inimigo até o quartel deles.','d1'),
limpar('Op.2: elimine as patrulhas',-125,-25,12,'Patrulha à vista! Abram fogo!','d2'),
['Op.2: antenas norte, oeste e sul do quartel (E)',-180,-40,()=>{[[-155,-5],[-205,-55],[-160,-75]].forEach(([a,b],i)=>torre(a,b,i));fala('d3','Comandante','Três antenas cercam o quartel: a vermelha ao norte, a amarela a oeste e a azul ao sul. Destruam todas.')},()=>!guns.length],
defender('Op.2: segure o quartel',-180,-40,70,'Estamos copiando os planos deles. Aguentem firmes.','d4'),
ir('Op.3 Cidade em Chamas: vá à cidade',0,128,'Comandante','A cidade está sendo atacada. Há civis presos nas ruas.','e1'),
limpar('Op.3: limpe as ruas',0,180,16,'Eles estão entre os prédios!','e2'),
usar('Op.3: resgate os 3 civis (E)',0,180,[[-39,193],[39,167],[13,219]],true,'Encontrem os três civis e tirem eles daí.','e3'),
defender('Op.3: proteja o centro',0,180,90,'O comboio de evacuação está saindo. Protejam o centro.','e4'),
ir('Op.4 Sob Pressão: volte à base',0,0,'Comandante','Alerta! A Legião vai atacar a nossa base. Voltem agora!','f1'),
defender('Op.4: defenda a base',0,0,150,'Aguentem dois minutos e meio. Não deixem ninguém entrar.','f2'),
['Op.4: destrua o blindado pesado',170,-70,()=>{unit(1,170,-70,true).goal=true;inimigos(8,170,-70,30);fala('f3','Comandante','Um blindado pesado está vindo do leste. Usem o nosso tanque.')},limpo],
['Operação final: derrube o Titã',0,0,()=>{const g=tita(0,-90),u={g,team:1,boss:true,titan:true,goal:true,hp:16000,max:16000,atk:5,aberto:0,fase:1,n2:0,cd:0,home:g.position.clone()};units.push(u);S.sup=30;for(let i=0;i<10;i++){const a=unit(0,R(-30,30),R(-30,0));a.hp=400;a.follow=i<5;a.alert=true;if(i%2){sc.remove(a.g);a.g=soldier(0x8c2f25);a.g.position.copy(a.home)}}P.res+=180;P.g.position.set(0,H(0,-10),-10);aviso()},limpo]);
function tita(x,z){const g=new T.Group(),e=(w,h,d,c,a,b,f,p=g)=>box(w,h,d,c,a,b,f,p);e(16,9,20,0x33363b,0,22,0);e(12,4,14,0x55202a,0,28,-2);e(9,6,7,0x25272b,0,21,13);const olho=e(6,1.4,.5,0xff2200,0,22,16.8);olho.material=new T.MeshBasicMaterial({color:0xff2200});
for(const s of[-1,1]){e(2.5,2.5,12,0x15171a,s*7,30,4);e(1,8,1,0x777777,s*3,34,-7)}
g.pernas=[];for(const s of[-1,1])for(const k of[-8,0,8]){const l=new T.Group();l.position.set(s*8,21,k);e(12,2.2,2.2,0x44484e,s*6,0,0,l);e(2,22,2,0x2a2d31,s*12,-10,0,l);e(3.5,2,4,0x111111,s*12,-20,0,l);g.add(l);g.pernas.push(l)}sc.add(g);g.position.set(x,H(x,z),z);return g}
function titan(u,dt){const q=u.g.position,p=P.g.position,d=q.distanceTo(p),furia=u.hp<u.max*.4?1.7:u.hp<u.max*.7?1.3:1;u.aberto-=dt;u.g.rotation.y=Math.atan2(p.x-q.x,p.z-q.z);
if(d>28){q.x+=(p.x-q.x)/d*3.5*furia*dt;q.z+=(p.z-q.z)/d*3.5*furia*dt}q.y=H(q.x,q.z)+Math.abs(Math.sin(time*3))*.8;u.g.pernas.forEach((l,i)=>l.rotation.x=Math.sin(time*3*furia+i*2)*.25);
if(furia>u.fase){u.fase=furia;fala('t'+furia,'Comandante',furia>1.5?'O núcleo está instável! Ele enlouqueceu, não parem!':'A blindagem está cedendo! Continuem atirando!')}
if((u.atk-=dt)<0){u.atk=5/furia;u.aberto=2.5;const tipo=u.n2++%3,alvo=p.clone(),boom2=(v,t,dm)=>setTimeout(()=>run&&!u.dead&&explode(v,dm,1),t);
if(tipo==0){say('Salva de canhões! Saia do lugar!');for(let i=0;i<5;i++)boom2(alvo.clone().add(V(R(-9,9),0,R(-9,9))),900+i*220,60)}
else if(tipo==1){say('Pisão! Pule ou recue!');setTimeout(()=>{if(!run||u.dead)return;shake=1;burst(q,40,0x8a7a55,30,1);snd(150,1,1.5);if(P.g.position.distanceTo(q)<32&&P.g.position.y<H(P.g.position.x,P.g.position.z)+1)damage(35)},1100)}
else{say('Raio! Corra para o lado!');const de=up(q,22),dir=alvo.clone().sub(q);for(let i=1;i<=6;i++){const v=q.clone().addScaledVector(dir,i/5);tracer(de,v,0xff2200);boom2(v,700+i*100,35)}}}
if((S.sup-=dt)<0){S.sup=30;P.res+=90;P.nade=3;fala('sup','Soldado','Munição e granadas chegando! O olho dele abre quando ataca.')}}
const aviso=()=>fala('t0','Comandante','Azul e Rubra, juntos! Fogo no Titã! Mirem no olho quando ele atacar!');function etapa(i){S.m=i;S.ok=false;S.t=0;for(let n=units.filter(u=>u.follow).length;n<4;n++)unit(0,P.g.position.x+R(-6,6),P.g.position.z+R(4,8)).follow=true;try{localStorage.gt2=JSON.stringify([i,S.xp,S.lv])}catch(e){}E[i][3]();beam.position.set(E[i][1],60,E[i][2]);say('Checkpoint. '+E[i][0])}
function reset(){calar();units.forEach(u=>sc.remove(u.g));cars.forEach(c=>sc.remove(c.g));fx.forEach(f=>sc.remove(f.m));nades.forEach(n=>sc.remove(n.m));guns.forEach(g=>sc.remove(g));S&&S.crates.forEach(c=>sc.remove(c.m));units=[];cars=[];fx=[];nades=[];guns=[];S&&S.wreck&&sc.remove(S.wreck);
if(P)sc.remove(P.g);P={g:soldier(0x3d7a55),hp:100,en:100,ammo:30,res:180,nade:3,cd:0,rl:0,vy:0,car:null};S={xp:0,lv:1,over:false};let m=0;try{const d=JSON.parse(localStorage.gt2);if(E[d[0]]){m=d[0];S.xp=d[1];S.lv=d[2]}}catch(e){}
const[x,z]=m?[E[m-1][1],E[m-1][2]]:[0,0];P.g.position.set(x,H(x,z),z);yaw=Math.PI;time=95;
cars.push(vehicle('Jipe',x+12,z+8,0x56683f),vehicle('Tanque',-14,-6,0x3f5236),vehicle('Jipe',60,-195,0x56683f));
S.crates=[[8,-8],[5,-90],[-20,-150],[62,-212]].map(([x,z])=>({m:box(1.6,1.2,1.6,0xb08a35,x,H(x,z)+.6,z),x,z}));
etapa(m)}

function burst(p,n,c,s,size){for(let i=0;i<n;i++){const m=new T.Mesh(new T.BoxGeometry(size,size,size),new T.MeshBasicMaterial({color:c,transparent:true}));m.position.copy(p);sc.add(m);fx.push({m,v:V(R(-s,s),R(0,s*1.3),R(-s,s)),t:R(.4,1.1)})}}
function tracer(a,b,c){const m=new T.Line(new T.BufferGeometry().setFromPoints([a,b]),new T.LineBasicMaterial({color:c,transparent:true}));sc.add(m);fx.push({m,t:.07})}
let shake=0,nades=[],AC,nb,rainG;
const vol=()=>val('vol')*val('vol_e')/100;
function noise(f,v){const s=AC.createBufferSource(),l=AC.createBiquadFilter(),g=AC.createGain();s.buffer=nb;s.loop=true;l.frequency.value=f;g.gain.value=v;s.connect(l);l.connect(g);g.connect(AC.destination);s.start();return[s,g]}
function audio(){try{if(AC)return AC.resume();AC=new(window.AudioContext||window.webkitAudioContext)();nb=AC.createBuffer(1,AC.sampleRate,AC.sampleRate);const d=nb.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=R(-1,1);rainG=noise(2500,0)[1]}catch(e){}}
function snd(f,v,d){v*=vol();if(!AC||v<=0)return;const[s,g]=noise(f,v),t=AC.currentTime;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);s.stop(t+d)}
function mark(){const c=$('cr');c.textContent='×';c.style.color='#ff5a40';setTimeout(()=>{c.textContent='+';c.style.color=''},150)}
const QUEIXA=['Ei! Sou do seu time!','Tá maluco? Para de atirar em mim!','Cessar fogo! Fogo amigo!','Mira no inimigo, não em mim!','Se fizer isso de novo, vai sozinho!'];
function reclama(u){if(u.dead)return;u.n=(u.n||0)+1;if(u.n>=3)u.bravo=25;if(time-ultima<2)return;ultima=time;const i=u.n>=3?4:Math.random()*4|0;fila.unshift({id:'q'+i,q:'Soldado',t:QUEIXA[i]});falaT=0}
function explode(p,dmg,team,minha){if(minha){const d=p.distanceTo(P.g.position);if(d<9)damage(100*(1-d/10));units.filter(u=>!u.team&&u.g.position.distanceTo(p)<9).forEach(u=>{reclama(u);hurt(u,60)})}burst(p,30,0xff8b25,14,.8);burst(p,14,0x333333,7,1.6);boom.position.copy(p).y+=3;boom.intensity=6;shake=Math.max(0,1-p.distanceTo(P.g.position)/80);snd(250,.15+shake,1.4);
units.filter(u=>u.team!=team).forEach(u=>{if(u.g.position.distanceTo(p)<(u.titan?18:9))hurt(u,dmg)});if(team&&P.g.position.distanceTo(p)<8)damage(dmg*.3)}
function hurt(u,d){if(u.team)d*=[1.5,1,.65][val('dif')];if(u.titan&&!(u.aberto>0))d*=.5;u.hp-=d;u.alert=true;if(u.hp>0||u.dead)return;u.dead=true;const p=u.g.position;
if(u.titan){explode(p,0,0);u.g.rotation.z=.25;u.g.position.y-=6;S.wreck=u.g}else if(u.boss){explode(p,0,0);u.g.turret.rotation.z=.5}else u.g.rotation.x=-Math.PI/2;
u.titan||setTimeout(()=>sc.remove(u.g),4000);units=units.filter(a=>a!=u);
if(u.team){S.xp+=u.boss?500:25;const l=1+Math.floor(S.xp/150);if(l>S.lv){S.lv=l;P.res+=60;P.hp=100;say('Nível '+l+': '+['rifle Falcão (mais dano)','carregador de 45 tiros','colete Titã (menos dano)','munição de alto impacto'][Math.min(l-2,3)])}}}
function damage(d){if(S.over||cine)return;d*=[.5,1,1.6][val('dif')];if(P.car){P.car.hp-=d*(P.car.tank?.4:1);if(P.car.hp<=0){const c=P.car;leave();cars=cars.filter(a=>a!=c);sc.remove(c.g);explode(c.g.position,0,1)}return}
P.hp-=d*(S.lv>3?.6:1);$('fl').style.opacity=.4;if(P.hp<=0)end('Você caiu em combate')}
function end(t){S.over=true;run=false;calar();$('ttl').textContent=t;$('msg').textContent='Pontuação: '+S.xp+' XP. Nível '+S.lv+(t[0]=='V'?'. Campanha concluída!':'');const won=t[0]=='V';if(won)try{localStorage.removeItem('gt2')}catch(e){}$('play').hidden=won;$('play').textContent='Voltar ao checkpoint';$('re').hidden=false;show()}
const clear=(a,b)=>{const d=b.clone().sub(a),l=d.length(),r=new T.Ray(a,d.normalize()),q=V();return!walls.some(w=>r.intersectBox(w,q)&&q.distanceTo(a)<l)};
const up=(p,y)=>V(p.x,p.y+y,p.z);
const AO=V(),AD=V();function shoot(){const tank=P.car&&P.car.tank;if(P.car&&!tank)return;if(P.cd>0||P.rl>0)return;
if(!tank){if(!P.ammo)return reload();P.ammo--}P.cd=tank?1.4:.12;snd(tank?350:1800,tank?.9:.3,tank?.7:.1);
const o=AO.clone(),d=AD.clone();let best=300,hit=null;
for(const u of units){const c=up(u.g.position,u.titan?22:u.boss?3:1.5),t=c.clone().sub(o).dot(d);if(t>(P.car?12:4)&&t<best&&o.clone().addScaledVector(d,t).distanceTo(c)<(u.titan?11:u.boss?5:1.1)&&clear(o,c)){best=t;hit=u}}
if(!hit){const q=V(),r=new T.Ray(o,d);for(const w of walls)if(r.intersectBox(w,q))best=Math.min(best,q.distanceTo(o));for(let t=8;t<best;t+=3){const p=o.clone().addScaledVector(d,t);if(p.y<H(p.x,p.z)){best=t;break}}}
const e=o.clone().addScaledVector(d,best),a=up(P.g.position,tank?2.6:1.75);if(!tank)a.add(V(Math.sin(yaw)*2-Math.cos(yaw)*.25,0,Math.cos(yaw)*2+Math.sin(yaw)*.25));tracer(a,e,0xffe08a);burst(a.clone().addScaledVector(d,1.5),2,0xfff0a0,2,.12);if(hit&&hit.team)mark();if(hit&&!hit.team)reclama(hit);
units.forEach(u=>{if(u.g.position.distanceTo(P.g.position)<60)u.alert=true});
if(tank){explode(e,200,0);if(hit&&hit.boss)hurt(hit,0)}else{burst(e,4,0xffc060,5,.15);if(hit)hurt(hit,S.lv>4?38:S.lv>1?28:20)}}
function reload(){const max=S.lv>2?45:30;if(P.rl<=0&&P.res&&P.ammo<max)P.rl=1.4}
function leave(){const c=P.car;P.car=null;P.g.visible=true;P.g.position.x+=Math.cos(c.g.rotation.y)*4;P.g.position.z-=Math.sin(c.g.rotation.y)*4}
function press(k){if(!run||cine)return;if(k=='KeyV'){$('cm').value=(val('cm')+1)%3;aplicar()}if(k=='KeyL'){torch.on=!torch.on;snd(3000,.2,.05)}if(k=='KeyR')reload();if(k=='KeyG'&&!P.car&&P.nade){P.nade--;const m=box(.35,.35,.35,0x222a18,0,0,0);m.position.copy(up(P.g.position,2));nades.push({m,t:1.6,v:V(Math.sin(yaw)*22,9-pitch*14,Math.cos(yaw)*22)})}
if(k=='KeyF'){if(P.car)leave();else{const c=cars.find(c=>c.g.position.distanceTo(P.g.position)<7);if(c){P.car=c;P.g.visible=false;yaw=c.g.rotation.y}}}
if(k=='KeyE'){const p=P.g.position,c=S.crates.find(c=>Math.hypot(c.x-p.x,c.z-p.z)<4);
if(c){P.hp=100;P.res+=90;P.nade=3;sc.remove(c.m);S.crates=S.crates.filter(a=>a!=c);say('Suprimentos coletados')}
else if(S.m==2&&perto(-35,-160,14)){if(limpo()){S.ok=true;units.filter(u=>!u.team).forEach(u=>u.follow=true);fala('s3','Soldado','Valeu! Bravo está com vocês.')}else say('Elimine os inimigos ao redor primeiro')}
const g=guns.find(g=>g.position.distanceTo(p)<6);if(g){if(!g.civ)explode(g.position.clone(),0,0);sc.remove(g);guns=guns.filter(a=>a!=g);say(g.civ?'Civil resgatado':(g.nome||'Alvo')+': destruído')}}}
function collide(p,r){for(const w of walls){const a=w.min,b=w.max;if(p.x>a.x-r&&p.x<b.x+r&&p.z>a.z-r&&p.z<b.z+r&&p.y<b.y){const d=[p.x-a.x+r,b.x+r-p.x,p.z-a.z+r,b.z+r-p.z],i=d.indexOf(Math.min(...d));if(i<2)p.x+=i?d[1]:-d[0];else p.z+=i==3?d[3]:-d[2]}}
for(const t of trees){const x=p.x-t[0],z=p.z-t[1],n=t[2]+r,d=x*x+z*z;if(d<n*n&&d>.0001){const k=n/Math.sqrt(d);p.x=t[0]+x*k;p.z=t[1]+z*k}}
p.x=Math.max(-330,Math.min(330,p.x));p.z=Math.max(-330,Math.min(330,p.z))}
const walk=(g,m,t)=>g.legs&&g.legs.forEach((l,i)=>l.rotation.x=m?Math.sin(t*10+i*Math.PI)*.7:0);

// clima
const rg=new T.BufferGeometry(),rp=new Float32Array(3600);for(let i=0;i<1200;i++)rp.set([R(-40,40),R(0,40),R(-40,40)],i*3);rg.setAttribute('position',new T.BufferAttribute(rp,3));
const rain=new T.Points(rg,new T.PointsMaterial({color:0xaac4dd,size:.22,transparent:true,opacity:.7}));rain.frustumCulled=false;sc.add(rain);
let flash=0,weather=0;const orb=new T.Mesh(new T.SphereGeometry(10,16,12),new T.MeshBasicMaterial({color:0xfff1bd,fog:false}));sc.add(orb);
function sky(dt){time+=dt;const a=time/240*Math.PI*2,day=!cine&&S&&(S.m==10||S.m==11)?0:Math.max(0,Math.min(1,Math.sin(a)*2+.4));weather=Math.floor(time/50)%4;
const c=new T.Color(0x0a1020).lerp(new T.Color([0x8fbbe0,0xaab3b4,0x6f7c88,0x3d4550][weather]),day);if(weather==3&&Math.random()<dt*.25)flash=1;flash=Math.max(0,flash-dt*4);c.lerp(new T.Color(0xffffff),flash*.6);
sc.background.copy(c);sc.fog.color.copy(c);sc.fog.near=weather==1?8:50;sc.fog.far=[450,110,230,190][weather];
const p=P.g.position;sun.position.set(p.x+Math.cos(a)*100,30+day*80,p.z+50);sun.target.position.copy(p);orb.position.set(p.x+Math.cos(a)*350,Math.sin(a)*220,p.z+175);orb.visible=weather<2;sun.intensity=day*(weather>1?.4:1.1)+.1+flash;hemi.intensity=.3+day*.45+flash;
rain.visible=natal||weather>1;if(rainG)rainG.gain.value=run&&!natal&&rain.visible?.08*vol():0;rain.position.set(p.x,p.y,p.z);if(rain.visible){for(let i=1;i<3600;i+=3){rp[i]-=dt*(natal?6:weather==3?55:35);if(rp[i]<0)rp[i]=40}rg.attributes.position.needsUpdate=true}}

function update(dt){const c=P.car,body=c?c.g:P.g,p=body.position;
let f=(K.KeyW?1:0)-(K.KeyS?1:0)-joy.y,s=(K.KeyD?1:0)-(K.KeyA?1:0)+joy.x;
const fw=V(Math.sin(yaw),0,Math.cos(yaw)),rt=V(-Math.cos(yaw),0,Math.sin(yaw));
if(c){c.v+=(f*(c.tank?14:c.type=='Jipe'?32:22)-c.v)*dt*1.5;body.rotation.y-=s*dt*1.6*Math.min(1,Math.abs(c.v)/6+(c.tank?.6:0))*(c.v<0?-1:1);p.x+=Math.sin(body.rotation.y)*c.v*dt;p.z+=Math.cos(body.rotation.y)*c.v*dt;collide(p,2.5);p.y=H(p.x,p.z);
if(c.tank)c.g.turret.rotation.y=yaw-body.rotation.y;P.g.position.copy(p);if(Math.abs(c.v)>8)units.filter(u=>u.team&&!u.boss&&u.g.position.distanceTo(p)<3).forEach(u=>hurt(u,999))}
else{const move=Math.hypot(f,s)>.1,sprint=(K.ShiftLeft||K.ShiftRight)&&P.en>1&&move;P.en=Math.max(0,Math.min(100,P.en+(sprint?-20:12)*dt));
if(move){const v=fw.multiplyScalar(f).addScaledVector(rt,s).normalize();p.addScaledVector(v,(sprint?15:8)*dt)}collide(p,.6);
const g=H(p.x,p.z);if(K.Space&&p.y<=g+.05)P.vy=9;P.vy-=24*dt;p.y+=P.vy*dt;if(p.y<g){p.y=g;P.vy=0}P.g.rotation.y=yaw;P.g.arms.rotation.x=pitch;walk(P.g,move,time*(sprint?1.5:1))}
P.cd-=dt;if(P.rl>0&&(P.rl-=dt)<=0){const n=Math.min(P.res,(S.lv>2?45:30)-P.ammo);P.ammo+=n;P.res-=n}
const mira=K.aim&&!c,fov=mira?42:68;if(cam.fov!=fov){cam.fov=fov;cam.updateProjectionMatrix()}const dist=c?15:mira?3:5,h=c?5:2.8,look=V(Math.sin(yaw)*Math.cos(pitch),-Math.sin(pitch),Math.cos(yaw)*Math.cos(pitch));
cam.position.set(p.x,p.y+h,p.z).addScaledVector(look,-dist).addScaledVector(V(-Math.cos(yaw),0,Math.sin(yaw)),c?0:1.4);cam.position.y=Math.max(cam.position.y,H(cam.position.x,cam.position.z)+.8);
cam.lookAt(cam.position.clone().add(look));AO.copy(cam.position);AD.copy(look);const m=val('cm');P.g.visible=!c&&m!=0;
if(m==0){cam.position.set(p.x,p.y+(c?4:2.4),p.z).addScaledVector(look,c?1:.5);cam.lookAt(cam.position.clone().add(look));AO.copy(cam.position)}
if(m==2){const e=units.filter(u=>u.team&&!u.titan).sort((a,b)=>a.g.position.distanceTo(p)-b.g.position.distanceTo(p))[0];const q=e&&e.g.position.distanceTo(p)<45?up(e.g.position,3):up(p,5).addScaledVector(V(Math.sin(yaw+.5),0,Math.cos(yaw+.5)),12);cam.position.copy(q);cam.lookAt(p.x,p.y+2,p.z)}cam.position.x+=R(-shake,shake);cam.position.y+=R(-shake,shake);shake=Math.max(0,shake-dt*2);
torch.intensity=torch.on?2.5:0;torch.position.set(p.x,p.y+2,p.z).addScaledVector(look,1);torch.target.position.copy(torch.position).addScaledVector(look,10);dialogo(dt);
if(K.fire)shoot();
// IA
for(const u of units){if(u.titan){titan(u,dt);continue}const g=u.g,q=g.position;let t=null,d=u.alert?110:55;
for(const o of units)if(o.team!=u.team){const k=q.distanceTo(o.g.position);if(k<d){d=k;t=o.g.position}}
const me=u.team&&q.distanceTo(P.g.position)<d;if(me){t=P.g.position;d=q.distanceTo(t)}
let dest=null;if(t){u.alert=true;g.rotation.y=Math.atan2(t.x-q.x,t.z-q.z);if(u.boss)g.turret.rotation.y=0;if(d>(u.boss?35:25))dest=t;
u.cd-=dt;if(u.cd<0&&d<90){u.cd=u.boss?3:R(.8,1.8);const a=up(q,u.boss?5:1.6),b=up(t,1.3);
if(clear(a,b)){tracer(a,b,u.team?0xff6040:0x60b0ff);snd(1100,.18*Math.max(0,1-q.distanceTo(P.g.position)/90),.08);if(u.boss){const e=b.clone();e.x+=R(-6,6);e.z+=R(-6,6);e.y-=1.3;setTimeout(()=>run&&explode(e,70,1),350)}else if(Math.random()<.55){if(me)damage(6);else{const o=units.find(o=>o.g.position==t);o&&hurt(o,7)}}}}}
else if(u.rush)dest=u.rush;else if(u.team){if(!u.to||q.distanceTo(u.to)<2)u.to=up(u.home,0).add(V(R(-12,12),0,R(-12,12)));dest=u.to}
u.bravo-=dt;if(u.follow&&!(u.bravo>0)&&q.distanceTo(P.g.position)>(t?28:8))dest=P.g.position;if(dest){const k=V(dest.x-q.x,0,dest.z-q.z).normalize();q.addScaledVector(k,(u.boss?5:u.follow?9:t?4.5:2)*dt);if(!t)g.rotation.y=Math.atan2(k.x,k.z)}collide(q,u.boss?5:.6);q.y=(cine&&cine.tipo==2&&q.z<-200)?0:H(q.x,q.z);walk(g,!!dest,time)}
// missões
if(!S.over&&E[S.m][4](dt)){S.xp+=120;if(S.m<E.length-1){P.hp=100;P.res+=60;etapa(S.m+1);if(S.m==9)filmar(NOTICIAS,E[9][3]);if(S.m==E.length-1)filmar(CHEGADA,aviso,1)}else if(!cine)filmar(REVELA,()=>end('Vitória: o Titã caiu'),2)}
const foes=units.filter(u=>u.team&&u.goal);
fxu(dt);
for(const n of nades){const q=n.m.position;n.v.y-=24*dt;q.addScaledVector(n.v,dt);collide(q,.3);const g=H(q.x,q.z)+.2;if(q.y<g){q.y=g;n.v.multiplyScalar(.6);n.v.y*=-.7}if((n.t-=dt)<=0){explode(q.clone(),150,0,true);sc.remove(n.m)}}nades=nades.filter(n=>n.t>0);
const X=$('rd').getContext('2d'),sn=Math.sin(yaw),cs=Math.cos(yaw),dot=(w,col,s,edge)=>{const x=w.x-p.x,z=w.z-p.z;let a=(z*sn-x*cs)*.45,b=-(x*sn+z*cs)*.45;const l=Math.hypot(a,b);if(l>50){if(!edge)return;a*=50/l;b*=50/l}X.fillStyle=col;X.fillRect(55+a-s/2,55+b-s/2,s,s)};X.clearRect(0,0,110,110);cars.forEach(a=>dot(a.g.position,'#8c8',5));units.forEach(u=>dot(u.g.position,u.team?'#f54':'#6bf',u.boss?10:4));dot(beam.position,'#fd4',8,true);X.fillStyle='#fff';X.fillRect(53,52,4,7);boom.intensity*=Math.exp(-6*dt);$('fl').style.opacity*=.9;
// painel
const ti=units.find(u=>u.titan);if(ti)say('TITÃ '+Math.ceil(ti.hp/ti.max*100)+'%'+(ti.aberto>0?' · NÚCLEO ABERTO':''));const bar=(n,v,c)=>`${n} ${Math.ceil(v)}<div class="b"><i style="width:${Math.min(100,v)}%;background:${c}"></i></div>`;
$('st').innerHTML=bar('Vida',P.hp,'#d0533f')+bar('Energia',P.en,'#d9b441')+(c?c.type+' '+Math.ceil(c.hp):P.rl>0?'Recarregando…':`<b style="font-size:18px">${S.lv>1?'Falcão':'AR-7'} ${P.ammo}/${P.res}</b><br>${P.nade} granadas`)+`<br>Nível ${S.lv}, ${S.xp} XP`;
const[n,mx,mz]=E[S.m],ang=Math.atan2(mx-p.x,mz-p.z)-yaw,dir=['em frente','à esquerda','atrás','à direita'][(Math.round(ang/(Math.PI/2))%4+4)%4];
$('ms').innerHTML=`<b>${n}</b><br>${Math.round(Math.hypot(mx-p.x,mz-p.z))} m ${dir}<br>${S.t>0?'Defesa: '+Math.ceil(S.t)+' s':foes.length+' inimigos'}, ${['céu limpo','neblina','chuva','tempestade'][weather]}`;
msgT-=dt;const near=!c&&cars.find(a=>a.g.position.distanceTo(p)<7);$('tip').textContent=msgT>0?msg:near?'F: entrar no '+near.type:S.crates.some(a=>Math.hypot(a.x-p.x,a.z-p.z)<4)?'E: pegar suprimentos':''}

// cutscene de abertura
function fxu(dt){for(const e of fx){e.t-=dt;if(e.v){e.v.y-=14*dt;e.m.position.addScaledVector(e.v,dt)}e.m.material.opacity=Math.min(1,e.t*2);if(e.t<=0){sc.remove(e.m);e.m.geometry.dispose();e.m.material.dispose()}}fx=fx.filter(e=>e.t>0)}
const CENAS=[// duração, câmera de, para, olhar, fala
[10,[-90,55,100],[-30,35,120],[0,5,180],'O planeta está em guerra. Cidades inteiras viraram ruínas.'],
[10,[25,7,95],[-15,6,105],[0,3,125],'Milhões de famílias fogem, sem saber se um dia voltarão para casa.'],
[10,[-210,25,20],[-150,15,10],[-180,3,-40],'De um lado, a Legião Rubra, que avança sem piedade.'],
[10,[95,20,-175],[40,12,-190],[60,3,-220],'Do outro, a Aliança Azul, a última linha de resistência.'],
[9,[7,4,-10],[2,3,-5],[0,2,0],'E é aqui que um soldado vai mudar o rumo desta guerra. A sua luta começa agora.']];
const NOTICIAS=[
[8,[60,30,80],[20,25,110],[0,5,180],'Boa noite. A guerra entre a Aliança Azul e a Legião Rubra já ultrapassa todas as fronteiras.','Apresentador',1],
[8,[-220,35,30],[-160,25,20],[-180,3,-40],'No oeste, novos territórios declararam guerra. Governos enfrentam crises e renúncias.','Apresentador',1],
[8,[30,12,150],[-20,10,160],[0,3,185],'Milhares de pessoas estão sendo evacuadas das grandes cidades.','Apresentador',1],
[8,[220,50,-20],[180,30,-30],[170,3,-70],'O mapa não deixa dúvidas: o conflito se espalha pelo planeta inteiro.','Apresentador',1]];
const CHEGADA=[
[7,[40,10,10],[25,9,0],[0,3,-30],'Avancem! A Legião não vai passar daqui!','Comandante',1],
[7,[10,6,-20],[5,5,-25],[0,20,-90],'O que é aquilo? Não é nosso. E também não é deles!','Soldado'],
[8,[-60,20,0],[-40,18,-20],[0,18,-90],'Aqui é o comando Rubro. Essa máquina está atacando todos nós.','Comandante'],
[8,[15,8,15],[8,7,5],[0,4,-30],'Então cessar fogo. Hoje lutamos juntos. Tanques e soldados, em formação!','Comandante']];
const REVELA=[
[7,[10,8,25],[5,6,14],[0,3,0],'Acabou. Ele caiu.','Protagonista'],
[8,[0,6,12],[0,14,-6],[0,6,-40],'Espera. Tem uma instalação escondida aqui embaixo.','Protagonista'],
[9,[0,25,-290],[0,20,-320],[0,18,-380],'Não era o único. São dezenas deles.','Protagonista'],
[4,[0,23,-352],[0,23,-362],[0,22,-380],'','Protagonista']];
function filmar(lista=CENAS,done=()=>E[0][3](),tipo=0){calar();K={};const atores=[],ator=(c,x,z,vx,vz,civ)=>{const g=soldier(c);if(civ)g.arms.visible=false;g.position.set(x,H(x,z),z);g.rotation.y=Math.atan2(vx,vz||.01);atores.push({g,vx:civ?vx:0,vz:civ?vz:0,civ,c})};
for(const[x,z]of[[0,180],[-180,-40],[60,-220]])for(let i=0;i<7;i++){ator(0x2f5f8c,x-14+R(-4,4),z+R(-14,14),1,0);ator(0x8c2f25,x+14+R(-4,4),z+R(-14,14),-1,0)}
for(let i=0;i<10;i++)ator([0xc9a23a,0x7a5a8c,0x777777][i%3],R(-12,12),R(115,135),0,-2.5,true);
if(!tipo)for(const[x,z]of[[-10,165],[-170,-30],[70,-205]])atores.push({g:vehicle('Tanque',x,z,0x3f5236).g,vx:2,vz:0});
if(tipo==1)atores.push({g:tita(0,-90),vx:0,vz:2});
if(tipo==2){const g=soldier(0x3d7a55);g.position.set(3,0,14);atores.push({g,vx:0,vz:-1,civ:true});for(let i=0;i<12;i++){const t=tita((i%4-1.5)*45,-380-(i/4|0)*45);t.children[3].material=new T.MeshBasicMaterial({color:0x111111});atores.push({g:t,vx:0,vz:0,olho:i==1})}}
units.forEach(u=>u.titan&&(u.g.visible=false));if(tipo==2&&S.wreck)S.wreck.position.set(0,H(0,0)-6,0);cine={lista,done,n:0,t:0,dito:-1,w:0,atores,tipo};$('tv').hidden=lista!=NOTICIAS;document.body.classList.add('cine')}
function fim(){const d=cine.done;cine.atores.forEach(a=>sc.remove(a.g));cine=null;units.forEach(u=>u.g.visible=true);document.body.classList.remove('cine');$('tv').hidden=$('fim').hidden=true;calar();d()}
function filme(dt){const c=cine.lista[cine.n];cine.t+=dt;if(cine.dito!=cine.n){cine.dito=cine.n;calar();c[4]&&fala((cine.lista==NOTICIAS?'j':cine.tipo==1?'g':cine.tipo?'r':'n')+cine.n,c[5]||'Comandante',c[4]);
if(cine.lista==NOTICIAS){$('tv').querySelector('span').textContent=['ÚLTIMAS: guerra mundial','OESTE: governos em crise','EVACUAÇÃO em massa','EXPANSÃO dos conflitos'][cine.n];const x=$('mp').getContext('2d');x.fillStyle='#135';x.fillRect(0,0,160,90);x.fillStyle='#575';for(const[a,b,w,d]of[[10,15,45,30],[35,48,22,35],[75,12,30,55],[100,15,50,30],[125,60,22,18]])x.fillRect(a,b,w,d);x.fillStyle='#f33a';for(let i=0;i<(cine.n+1)*6;i++){x.beginPath();x.arc(15+i*47%135,18+i*29%55,4,0,7);x.fill()}}}dialogo(dt);
const k=Math.min(1,cine.t/c[0]);cam.position.set(...c[1]).lerp(V(...c[2]),k);cam.position.y+=H(c[3][0],c[3][2]);cam.lookAt(c[3][0],c[3][1]+H(c[3][0],c[3][2]),c[3][2]);
for(const a of cine.atores){const q=a.g.position;q.x+=a.vx*dt;q.z+=a.vz*dt;q.y=H(q.x,q.z);walk(a.g,a.civ,time)}
if((cine.w-=dt)<0){cine.w=.25;const l=c[3],x=l[0]+R(-14,14),z=l[2]+R(-14,14),p=V(x,H(x,z)+1.6,z);if(!cine.tipo&&cine.n<4||c[6]){tracer(p,V(l[0]+R(-14,14),p.y,l[2]+R(-14,14)),x<l[0]?0x60b0ff:0xff6040);if(Math.random()<.2){burst(p,20,0xff8b25,12,.8);burst(p,10,0x333333,5,2);boom.position.copy(p);boom.intensity=6;snd(250,.4,1.2)}else snd(1100,.12,.08)}}
boom.intensity*=Math.exp(-6*dt);fxu(dt);$('fl').style.opacity=0;if(cine.tipo==2&&cine.n==3&&cine.t>3)$('fim').hidden=false;if(k>=1&&!fila.length&&falaT<=(cine.tipo==2&&cine.n==3?-3:0)){cine.t=0;if(++cine.n>=cine.lista.length)fim()}}
$('skip').onclick=()=>cine&&fim();addEventListener('keydown',e=>cine&&run&&e.code=='Enter'&&fim());

// controles
const joy={x:0,y:0};
function show(){$('menu').hidden=false;if(document.pointerLockElement)document.exitPointerLock()}
function start(){audio();if(cine)cine.dito=-1;else if(!S.viu){S.viu=true;if(S.m==0)filmar();else if(S.m==9)filmar(NOTICIAS,E[9][3]);else if(S.m==E.length-1)filmar(CHEGADA,aviso,1)}$('menu').hidden=true;run=true;soltar();if(touch){document.querySelectorAll('.t').forEach(b=>{b.style.display='flex';b.style.pointerEvents='auto';b.classList.remove('on')});document.exitPointerLock?.()}else lock()}
function lock(){try{const r=ren.domElement.requestPointerLock();r&&r.catch(()=>{})}catch(e){}}
function pause(){if(!run)return;run=false;soltar();calar();$('play').textContent='Continuar';$('re').hidden=false;show()}
$('play').onclick=()=>{if(S.over){reset();$('ttl').textContent='Guerra Total 2: A Queda da Humanidade'}start()};$('pz').onclick=pause;
$('re').onclick=()=>{try{localStorage.removeItem('gt2')}catch(e){}S&&(S.over=false);reset();$('ttl').innerHTML='Guerra Total 2:<br>A Queda da Humanidade';$('play').hidden=false;start()};
$('bc').onclick=()=>{$('opt').hidden=false;$('menu').hidden=true};document.querySelectorAll('.vt').forEach(b=>b.onclick=()=>{$('opt').hidden=true;$('menu').hidden=false});$('opt').onchange=$('opt').oninput=aplicar;$('bk').onclick=()=>$('cred').hidden=!$('cred').hidden;
document.addEventListener('pointerlockchange',()=>{if(!document.pointerLockElement)pause()});
addEventListener('keydown',e=>{if(!run)return;if(e.code=='Space')e.preventDefault();if(e.code=='Escape')return pause();K[e.code]=true;if(!e.repeat)press(e.code)});
addEventListener('keyup',e=>K[e.code]=false);addEventListener('blur',()=>K={});
function aim(dx,dy){const s=val(K.aim?'sm':'sen')*.001;if($('inv').checked)dy=-dy;yaw-=dx*s;pitch=Math.max(-.6,Math.min(.9,pitch+dy*s))}
const cv=ren.domElement,looks=new Map(),J=$('joy'),knob=J.firstChild,btns=[...document.querySelectorAll('[data-k]')],tog=k=>k=='ShiftLeft'||k=='aim';
const rodado=()=>document.body.classList.contains('rot'),turn=(x,y)=>rodado()?[y,-x]:[x,y];
let joyId=null;
const stick=(x,y)=>{const l=Math.max(1,Math.hypot(x,y));joy.x=x/l;joy.y=y/l;knob.style.transform=`translate(${joy.x*38}px,${joy.y*38}px)`};
const cap=(el,id)=>{try{el.setPointerCapture(id)}catch(e){}},olhar=e=>{looks.set(e.pointerId,[e.clientX,e.clientY])};
function soltar(){looks.clear();joyId=null;stick(0,0);K={};btns.forEach(b=>{b.pid=null;b.classList.remove('on')})}
const mover=e=>{const r=J.getBoundingClientRect(),[x,y]=turn(e.clientX-r.left-r.width/2,e.clientY-r.top-r.height/2);stick(x/45,y/45)};
J.onpointerdown=e=>{e.preventDefault();if(joyId!==null)return;joyId=e.pointerId;cap(J,joyId);mover(e)};
cv.onpointerdown=e=>{if(touch&&cine){e.preventDefault();fim();return}if(e.pointerType=='mouse'){if(e.button==2)K.aim=true;if(e.button==0){K.fire=true;if(!document.pointerLockElement)lock()}return}
e.preventDefault();const x=rodado()?e.clientY:e.clientX,w=rodado()?innerHeight:innerWidth;if($('can').checked?x<w*.6:x>w*.4){cap(cv,e.pointerId);olhar(e)}};
addEventListener('pointermove',e=>{if(!run)return;if(e.pointerType=='mouse'){if(document.pointerLockElement||e.buttons)aim(...turn(e.movementX,e.movementY));return}
if(e.pointerId===joyId)return mover(e);const l=looks.get(e.pointerId);if(l){const[x,y]=turn(e.clientX-l[0],e.clientY-l[1]);aim(x*2,y*2);olhar(e)}});
const fim_toque=e=>{const id=e.pointerId;looks.delete(id);if(id===joyId){joyId=null;stick(0,0)}btns.forEach(b=>{if(b.pid===id){b.pid=null;if(!tog(b.dataset.k)){K[b.dataset.k]=false;b.classList.remove('on')}}});if(e.pointerType=='mouse'&&e.type!='lostpointercapture'){if(e.button==2)K.aim=false;else K.fire=false}};
['pointerup','pointercancel','lostpointercapture'].forEach(t=>addEventListener(t,fim_toque,true));
btns.forEach(b=>{const k=b.dataset.k;b.onpointerdown=e=>{e.preventDefault();e.stopPropagation();b.pid=e.pointerId;cap(b,e.pointerId);K[k]=tog(k)?!K[k]:true;b.classList.toggle('on',K[k]);if(k=='fire')olhar(e);press(k)}});
cv.oncontextmenu=J.oncontextmenu=e=>e.preventDefault();btns.forEach(b=>b.oncontextmenu=cv.oncontextmenu);


try{JSON.parse(localStorage.gt2cfg).forEach((v,i)=>{const e=$(IDS[i]);e.type=='checkbox'?e.checked=v:e.value=v})}catch(e){}reset();aplicar();if(S.m){$('play').textContent='Continuar';$('re').hidden=false}let last=0;
ren.setAnimationLoop(t=>{const dt=Math.min(.05,(t-last)/1000);last=t;if(run&&cine)filme(dt);else if(run)update(dt);else{const a=t*6e-5;cam.position.set(Math.sin(a)*90,35,180+Math.cos(a)*90);cam.lookAt(0,5,180)}sky(run?dt:0);ren.render(sc,cam)});
</script></body></html>
