[index(1).html](https://github.com/user-attachments/files/36873502/index.1.html)
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#050308"><title>Для тебя 🌹</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#050308;color:#fff;font-family:Arial,sans-serif}body{display:grid;place-items:center;background:radial-gradient(ellipse at 50% 46%,#170817 0%,#09050c 42%,#030205 100%)}canvas{width:min(100vw,100vh);height:min(100vw,100vh);max-width:760px;max-height:760px;display:block;filter:drop-shadow(0 0 24px #e31b7a35)}.caption{position:fixed;bottom:max(28px,env(safe-area-inset-bottom));left:0;right:0;text-align:center;letter-spacing:.22em;text-transform:uppercase;font-size:11px;color:#e9a5c9;opacity:.78;text-shadow:0 0 12px #f04c9b}.hint{position:fixed;top:max(22px,env(safe-area-inset-top));left:0;right:0;text-align:center;font-size:10px;letter-spacing:.16em;color:#ffffff55}
</style>
</head>
<body>
<div class="hint">A LITTLE SOMETHING FOR YOU</div><canvas id="c"></canvas><div class="caption">для тебя · with love</div>
<script>
const canvas=document.getElementById('c'),ctx=canvas.getContext('2d');
let W=800,H=800,particles=[],start=performance.now();
function roseMask(){
 const off=document.createElement('canvas');off.width=off.height=400;const g=off.getContext('2d');
 // Stem and leaves
 g.lineCap='round';g.lineJoin='round';g.strokeStyle='#48a86b';g.lineWidth=13;g.beginPath();g.moveTo(205,190);g.bezierCurveTo(215,250,195,300,205,365);g.stroke();
 g.fillStyle='#268b58';g.beginPath();g.moveTo(205,290);g.bezierCurveTo(130,250,100,285,175,320);g.bezierCurveTo(190,315,200,304,205,290);g.fill();
 g.beginPath();g.moveTo(205,330);g.bezierCurveTo(270,280,315,305,225,350);g.bezierCurveTo(215,345,210,338,205,330);g.fill();
 // outer petals
 const petals=[[-70,10,95,80],[-35,-32,88,100],[15,-35,92,104],[58,8,90,90],[48,55,90,74],[-15,62,100,72],[-65,55,82,75]];
 for(let i=0;i<petals.length;i++){let [x,y,rx,ry]=petals[i];g.save();g.translate(205+x,155+y);g.rotate((i-3)*.17);let gr=g.createRadialGradient(-15,-25,8,0,0,ry);gr.addColorStop(0,'#fff0f8');gr.addColorStop(.28,i%2?'#ff8fc9':'#f64a9c');gr.addColorStop(.72,'#b90e65');gr.addColorStop(1,'#4c0738');g.fillStyle=gr;g.beginPath();g.ellipse(0,0,rx*.68,ry*.72,0,0,Math.PI*2);g.fill();g.strokeStyle='#ffacd8';g.globalAlpha=.5;g.lineWidth=3;g.stroke();g.restore();}
 // curled center
 for(let i=0;i<5;i++){g.save();g.translate(205+(i-2)*12,145+(i%2)*8);g.rotate(i*.55);g.fillStyle=['#ffb1d9','#f45ba8','#d51b79'][i%3];g.beginPath();g.ellipse(0,0,25,42,.35,0,Math.PI*2);g.fill();g.strokeStyle='#ffd2e8';g.lineWidth=2;g.stroke();g.restore();}
 return g.getImageData(0,0,400,400);
}
function init(){let dpr=Math.min(devicePixelRatio||1,2);let size=Math.min(innerWidth,innerHeight,760);canvas.width=size*dpr;canvas.height=size*dpr;W=H=size;ctx.setTransform(dpr,0,0,dpr,0,0);particles=[];const data=roseMask(),step=4;
 for(let y=0;y<400;y+=step)for(let x=0;x<400;x+=step){let idx=(y*400+x)*4,a=data.data[idx+3];if(a>90){let px=(x-200)*size/400,py=(y-200)*size/400;particles.push({x:px,y:py,tx:px,ty:py,ox:(Math.random()-.5)*size*1.25,oy:(Math.random()-.5)*size*1.25,delay:Math.random()*.8,shade:data.data[idx],green:data.data[idx+1]>100&&data.data[idx]<120});}}
}
function draw(now){let t=(now-start)/1000,phase=t%9;ctx.clearRect(0,0,W,H);let cx=W/2,cy=H/2-12,scale=W/400;
 // faint halo
 let halo=ctx.createRadialGradient(cx,cy,10,cx,cy,W*.38);halo.addColorStop(0,'#d51a7020');halo.addColorStop(1,'#d51a7000');ctx.fillStyle=halo;ctx.fillRect(0,0,W,H);
 for(const p of particles){let k;if(phase<1.6)k=Math.min(1,phase/1.6);else if(phase<6.4)k=1;else if(phase<8.2)k=1-(phase-6.4)/1.8;else k=0;
 let ease=k*k*(3-2*k);let jitter=(1-ease)*Math.sin(t*3+p.delay*12)*3;let x=cx+p.ox*(1-ease)+p.tx*scale*ease+jitter,y=cy+p.oy*(1-ease)+p.ty*scale*ease;
 if(phase>6.4){let drift=(phase-6.4)/1.8;x+=Math.sin(p.delay*30+t*2)*drift*16;y+=Math.cos(p.delay*24+t*2)*drift*16;}
 let r=(1.35+(p.shade/255)*.75)*scale;ctx.globalAlpha=.55+ease*.45;ctx.fillStyle=p.green?'#65d68c':(p.shade>220?'#fff0fa':p.shade>150?'#ff80c3':'#d91b78');ctx.shadowBlur= p.shade>180?8:4;ctx.shadowColor=ctx.fillStyle;ctx.fillRect(x-r/2,y-r/2,r,r);}
 ctx.globalAlpha=1;ctx.shadowBlur=0;requestAnimationFrame(draw);
}
addEventListener('resize',init);init();requestAnimationFrame(draw);
</script>
</body></html>
