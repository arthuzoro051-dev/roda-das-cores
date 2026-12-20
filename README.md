<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#6B0F4A">
<meta name="mobile-web-app-capable" content="yes">
<link rel="manifest" href="manifest.json">
<link rel="icon" type="image/svg+xml" href="icon.svg">
<title>Roda de cores</title>
<meta name="description" content="Roda de cores interativa com cor oposta, paleta para copiar e exemplos de uso em design.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500&family=Space+Grotesk:wght@500;700&display=swap">
<style>
:root{color-scheme:light;--bg:#F7F6F8;--fg:#1D1722;--muted:#6A6272;--line:#DDD8E0;--card:#FFFFFF;--head:'Space Grotesk',system-ui,sans-serif;--body:Inter,system-ui,sans-serif}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#16121A;--fg:#F1EDF3;--muted:#A59DAD;--line:#2E2735;--card:#1F1926;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#16121A;--fg:#F1EDF3;--muted:#A59DAD;--line:#2E2735;--card:#1F1926;color-scheme:dark}
body{margin:0}*{box-sizing:border-box}
body{background:var(--bg);color:var(--fg);font-family:var(--body);font-size:16px;line-height:1.55;padding-block:calc(24px + env(safe-area-inset-top,0px)) calc(56px + env(safe-area-inset-bottom,0px));padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
main{max-width:760px;margin:0 auto;display:flex;flex-direction:column;gap:44px}
h1,h2{font-family:var(--head);text-wrap:balance;margin:0;font-weight:700}
h1{font-size:clamp(30px,7vw,44px);line-height:1.08;letter-spacing:-.02em}
h2{font-size:21px;line-height:1.2}
p{margin:0}
.lead{color:var(--muted);max-width:60ch;margin-top:10px}
.sec{display:flex;flex-direction:column;gap:16px;min-width:0}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));gap:24px;align-items:center}
.grid>*{min-width:0}
#wheel{width:100%;max-width:380px;margin:0 auto;display:block}
.wd{cursor:pointer;transition:opacity .15s}
.wd:focus{outline:none}
.wd:focus-visible{stroke:var(--fg);stroke-width:3}
.cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
.sw{border-radius:6px;padding:10px 12px;min-height:80px;display:flex;flex-direction:column;justify-content:flex-end;gap:2px;min-width:0;overflow-wrap:anywhere}
.sw .k{font-size:12px}
.sw .n{font-size:14px;font-weight:500}
.sw .h{font-size:12px;font-variant-numeric:tabular-nums}
.info{font-family:var(--head);font-size:18px;font-weight:500}
button{font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:6px;padding:8px 14px;min-height:40px;cursor:pointer}
button:hover{border-color:var(--muted)}
button:focus-visible{outline:2px solid var(--fg);outline-offset:2px}
button[aria-pressed="true"]{background:var(--fg);color:var(--bg);border-color:var(--fg)}
.row{display:flex;flex-direction:column;gap:6px}
.row .rl{font-size:14px;font-weight:500}
.chips{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:6px}
.chips button{height:68px;padding:6px 5px;border:0;border-radius:6px;display:flex;align-items:flex-end;font-size:11px;font-variant-numeric:tabular-nums;text-align:left}
.chips button:hover{filter:brightness(.95)}
.chips button:focus-visible{outline:2px solid var(--fg);outline-offset:2px}
.status{font-size:13px;color:var(--muted);min-height:20px}
.seg{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.seg .sl{font-size:14px;color:var(--muted)}
.bar{display:flex;height:44px;border-radius:6px;overflow:hidden;border:1px solid var(--line)}
.bar div{min-width:0}
.bl{display:flex;font-size:12px;color:var(--muted);margin-top:6px}
.bl span{min-width:0}
.mock{border-radius:8px;overflow:hidden;max-width:340px;border:1px solid var(--line)}
.mh{padding:12px 16px;font-family:var(--head);font-weight:700}
.mb{padding:16px;display:flex;flex-direction:column;gap:10px;align-items:flex-start;color:#1D1722}
.mb .t{font-family:var(--head);font-weight:700;font-size:18px;line-height:1.2}
.mb .s{font-size:14px}
.mbtn{display:inline-block;padding:9px 16px;border-radius:6px;font-weight:500;font-size:14px}
dl{margin:0;display:grid;gap:14px}
dt{font-weight:500}
dd{margin:2px 0 0;color:var(--muted);max-width:62ch}
@media (prefers-reduced-motion:reduce){.wd{transition:none}}
</style>
</head>
<body>
<main>
<header>
<h1>Roda de cores</h1>
<p class="lead">Toque numa cor para ver a oposta e as vizinhas dela. Embaixo, a paleta do par escolhido, com códigos para copiar.</p>
</header>

<section class="sec" aria-labelledby="h-roda">
<h2 id="h-roda">Escolha uma cor</h2>
<div class="grid">
<svg id="wheel" viewBox="0 0 380 300" role="img" aria-label="Roda de doze cores"><g id="ws"></g><g id="ln"></g><g id="mk"></g></svg>
<div class="sec">
<p class="info" id="info" aria-live="polite" aria-atomic="true"></p>
<div class="cards" id="sws"></div>
<p style="font-size:12px;color:var(--muted)">Círculo grande: base. Quadrado: oposta. Pontos: vizinhas da oposta.</p>
</div>
</div>
</section>

<section class="sec" aria-labelledby="h-pal">
<h2 id="h-pal">Paleta do par</h2>
<p class="lead" style="margin-top:0" id="pal-sub"></p>
<div class="row"><span class="rl" id="rl-base"></span><div class="chips" id="ch-base"></div></div>
<div class="row"><span class="rl" id="rl-comp"></span><div class="chips" id="ch-comp"></div></div>
<p class="status" id="status" aria-live="polite">Toque num tom para copiar o código.</p>
</section>

<section class="sec" aria-labelledby="h-uso">
<h2 id="h-uso">Como dividir as cores</h2>
<div class="seg"><span class="sl">Cor dominante:</span>
<button id="dom-base" aria-pressed="false"></button>
<button id="dom-comp" aria-pressed="true"></button></div>
<div>
<div class="bar" id="bar" role="img" aria-label="Proporção 60 por cento neutro, 30 por cento dominante, 10 por cento destaque"><div style="flex:60"></div><div style="flex:30"></div><div style="flex:10"></div></div>
<div class="bl"><span style="flex:60">60% neutro</span><span style="flex:30">30% dominante</span><span style="flex:10">10%</span></div>
<p style="font-size:12px;color:var(--muted);margin-top:4px">Os 10% finais são o destaque, na cor oposta.</p>
</div>
<div class="mock" id="mock"><div class="mh" id="mh">Nome da marca</div><div class="mb" id="mb"><p class="t">Título de exemplo</p><p class="s">A cor oposta aparece só onde a ação acontece.</p><span class="mbtn" id="mbtn">Quero experimentar</span></div></div>
</section>

<section class="sec" aria-labelledby="h-ex">
<h2 id="h-ex">Onde aplicar</h2>
<dl>
<dt>App ou site</dt><dd>Fundo claro, cabeçalho na cor dominante e o botão principal na oposta. Como é a única cor oposta na tela, ele se destaca.</dd>
<dt>Identidade visual</dt><dd>Logo na dominante e um sublinhado ou ícone na oposta. Funciona bem para alimentação, cosméticos e eventos.</dd>
<dt>Slides e posts</dt><dd>Fundo na versão escura da dominante, texto branco e uma palavra ou número na cor oposta.</dd>
<dt>Interiores</dt><dd>Parede ou sofá na dominante e almofadas, plantas ou um quadro na oposta.</dd>
<dt>Moda</dt><dd>Peça principal na dominante e um acessório, como bolsa ou tênis, na oposta.</dd>
</dl>
<p style="font-size:14px;color:var(--muted);max-width:62ch">Evite escrever uma cor sobre a outra com a mesma intensidade: o contraste cansa a vista. Use texto escuro ou branco sobre cada uma.</p>
</section>
</main>

<script>
var C=['#FFE600','#FFC000','#FF8A00','#FF4A1C','#E5161F','#B0147A','#7A1FA2','#4B34B0','#1F5FD6','#0E9AA7','#2EA043','#A6CE1F'];
var N=['Amarelo','Amarelo-alaranjado','Laranja','Vermelho-alaranjado','Vermelho','Vermelho-violeta','Violeta','Azul-violeta','Azul','Azul-esverdeado','Verde','Amarelo-esverdeado'];
var base=11,dom='comp',cx=190,cy=150,R=130,r=50,NS='http://www.w3.org/2000/svg';
function $(id){return document.getElementById(id)}
function pt(rad,deg){var a=deg*Math.PI/180;return[cx+rad*Math.cos(a),cy+rad*Math.sin(a)]}
function f(p){return p[0].toFixed(2)+' '+p[1].toFixed(2)}
function m(i){return(i%12+12)%12}
function rgb(h){var v=parseInt(h.slice(1),16);return[v>>16&255,v>>8&255,v&255]}
function hex(a){return'#'+a.map(function(x){var s=Math.round(x).toString(16);return s.length<2?'0'+s:s}).join('').toUpperCase()}
function mix(a,b,t){var x=rgb(a),y=rgb(b);return hex([0,1,2].map(function(i){return x[i]*(1-t)+y[i]*t}))}
function dark(h){var c=rgb(h);return(0.299*c[0]+0.587*c[1]+0.114*c[2])>150}
function ink(h){return dark(h)?'#1D1722':'#FFFFFF'}
function shades(h){return[mix(h,'#FFFFFF',.85),mix(h,'#FFFFFF',.55),h,mix(h,'#000000',.35),mix(h,'#000000',.65)]}
var ws=$('ws'),wd=[];
for(var i=0;i<12;i++){
var a0=-105+30*i,a1=a0+30;
var p=document.createElementNS(NS,'path');
p.setAttribute('d','M'+f(pt(R,a0))+' A'+R+' '+R+' 0 0 1 '+f(pt(R,a1))+' L'+f(pt(r,a1))+' A'+r+' '+r+' 0 0 0 '+f(pt(r,a0))+' Z');
p.setAttribute('fill',C[i]);p.setAttribute('stroke','#ffffff');p.setAttribute('stroke-width','1');
p.setAttribute('class','wd');p.setAttribute('tabindex','0');p.setAttribute('role','button');
p.setAttribute('aria-label',N[i]);
(function(k){
p.addEventListener('click',function(){base=k;render()});
p.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();base=k;render()}});
})(i);
ws.appendChild(p);wd.push(p);
}
function chips(el,h,name){
el.innerHTML='';
var lab=['100','300','500','700','900'];
shades(h).forEach(function(c,j){
var b=document.createElement('button');
b.style.background=c;b.style.color=ink(c);
b.textContent=c;
b.setAttribute('aria-label','Copiar '+name+' '+lab[j]+' '+c);
b.addEventListener('click',function(){copy(c,b)});
el.appendChild(b);
});
}
function copy(t,el){
var st=$('status');
function ok(){st.textContent='Copiado: '+t}
function fb(){
try{var rg=document.createRange();rg.selectNodeContents(el);var s=getSelection();s.removeAllRanges();s.addRange(rg)}catch(e){}
st.textContent='Código selecionado: '+t+'. Copie com o atalho do seu aparelho.';
}
try{navigator.clipboard.writeText(t).then(ok,fb)}catch(e){fb()}
}
function render(){
var comp=m(base+6),s1=m(base+5),s2=m(base+7),sel=[base,comp,s1,s2];
wd.forEach(function(p,i){p.setAttribute('opacity',sel.indexOf(i)>-1?'1':'0.22');p.setAttribute('aria-pressed',i===base?'true':'false')});
var pb=pt(88,-90+30*base),pc=pt(88,-90+30*comp),p1=pt(88,-90+30*s1),p2=pt(88,-90+30*s2);
$('ln').innerHTML='<line x1="'+pb[0].toFixed(2)+'" y1="'+pb[1].toFixed(2)+'" x2="'+pc[0].toFixed(2)+'" y2="'+pc[1].toFixed(2)+'" stroke="#222222" stroke-width="2"/>';
var mk='<circle cx="'+pb[0].toFixed(2)+'" cy="'+pb[1].toFixed(2)+'" r="9" fill="#ffffff" stroke="#222222" stroke-width="2"/>';
mk+='<rect x="'+(pc[0]-8).toFixed(2)+'" y="'+(pc[1]-8).toFixed(2)+'" width="16" height="16" fill="#ffffff" stroke="#222222" stroke-width="2"/>';
mk+='<circle cx="'+p1[0].toFixed(2)+'" cy="'+p1[1].toFixed(2)+'" r="5" fill="#222222" stroke="#ffffff" stroke-width="1.5"/>';
mk+='<circle cx="'+p2[0].toFixed(2)+'" cy="'+p2[1].toFixed(2)+'" r="5" fill="#222222" stroke="#ffffff" stroke-width="1.5"/>';
$('mk').innerHTML=mk;
var sw=$('sws');sw.innerHTML='';
[[base,'Base'],[comp,'Oposta (complementar)'],[s1,'Vizinha da oposta'],[s2,'Vizinha da oposta']].forEach(function(x){
var i=x[0],d=document.createElement('div');d.className='sw';d.style.background=C[i];d.style.color=ink(C[i]);
d.innerHTML='<span class="k"></span><span class="n"></span><span class="h"></span>';
d.children[0].textContent=x[1];d.children[1].textContent=N[i];d.children[2].textContent=C[i];
sw.appendChild(d);
});
$('info').textContent=N[base]+' é oposto de '+N[comp].toLowerCase();
$('pal-sub').textContent='Cinco tons de cada cor, do mais claro ao mais escuro: '+N[base].toLowerCase()+' e '+N[comp].toLowerCase()+'.';
$('rl-base').textContent=N[base];$('rl-comp').textContent=N[comp];
chips($('ch-base'),C[base],N[base]);chips($('ch-comp'),C[comp],N[comp]);
$('dom-base').textContent=N[base];$('dom-comp').textContent=N[comp];
$('dom-base').setAttribute('aria-pressed',dom==='base'?'true':'false');
$('dom-comp').setAttribute('aria-pressed',dom==='comp'?'true':'false');
var D=dom==='comp'?C[comp]:C[base],A=dom==='comp'?C[base]:C[comp];
var bar=$('bar').children;
bar[0].style.background=mix(D,'#FFFFFF',.9);bar[1].style.background=D;bar[2].style.background=A;
var mh=$('mh');mh.style.background=D;mh.style.color=ink(D);
$('mb').style.background=mix(D,'#FFFFFF',.92);
var bt=$('mbtn');bt.style.background=A;bt.style.color=ink(A);
$('status').textContent='Toque num tom para copiar o código.';
}
$('dom-base').addEventListener('click',function(){dom='base';render()});
$('dom-comp').addEventListener('click',function(){dom='comp';render()});
render();
</script>
</body>
</html>
