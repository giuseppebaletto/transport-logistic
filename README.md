# transport-logistic
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<title>WebForge – Hébergeur de sites avec éditeur de code</title>
<meta name="claude:search" content="Plateforme web qui permet de créer, éditer et héberger plusieurs mini-sites. Elle intègre un éditeur de code pour HTML, CSS et JavaScript avec aperçu en direct, gestion de plusieurs projets et mode plein écran. Ressemble à un CodePen ou JSFiddle simplifié.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f5f4f0;--panel:#fff;--ink:#1f1f1c;--muted:#6b6a64;--line:#dcdad2;--accent:#c4552d;--accent-ink:#fff;--code-bg:#fbfaf7;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17171a;--panel:#212125;--ink:#ecebe6;--muted:#9a9990;--line:#34343a;--accent:#e8714a;--accent-ink:#17171a;--code-bg:#1b1b1f}}
:root[data-theme="dark"]{--bg:#17171a;--panel:#212125;--ink:#ecebe6;--muted:#9a9990;--line:#34343a;--accent:#e8714a;--accent-ink:#17171a;--code-bg:#1b1b1f}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px);height:100%}
body{margin:0;height:100%;background:var(--bg);color:var(--ink);font:15px/1.4 system-ui,-apple-system,"Segoe UI",sans-serif;display:flex;flex-direction:column}
header{display:flex;align-items:center;gap:10px;padding:10px 14px;border-bottom:1px solid var(--line);background:var(--panel);flex-wrap:wrap}
header h1{font-size:17px;margin:0;margin-right:auto;letter-spacing:-.01em}
header h1 span{color:var(--accent)}
button{font:inherit;cursor:pointer;border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:6px 11px;border-radius:7px}
button:hover{border-color:var(--accent)}
button.primary{background:var(--accent);color:var(--accent-ink);border-color:var(--accent);font-weight:600}
button.danger:hover{color:#d33;border-color:#d33}
main{flex:1;min-height:0;display:grid;grid-template-columns:210px minmax(0,1fr) minmax(0,1fr)}
aside{border-right:1px solid var(--line);background:var(--panel);overflow-y:auto;padding:10px;display:flex;flex-direction:column;gap:6px}
aside h2{font-size:12px;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);margin:4px 4px 2px}
.site{display:block;width:100%;text-align:left;padding:8px 10px;border-radius:7px;border:1px solid transparent;background:none;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.site.active{background:var(--bg);border-color:var(--accent);font-weight:600}
.pane{display:flex;flex-direction:column;min-width:0;min-height:0}
.bar{display:flex;align-items:center;gap:6px;padding:8px 10px;border-bottom:1px solid var(--line);background:var(--panel);flex-wrap:wrap}
.tab{border:0;border-bottom:2px solid transparent;border-radius:0;background:none;padding:4px 10px;font-weight:600;color:var(--muted)}
.tab.active{color:var(--accent);border-bottom-color:var(--accent)}
.bar input{flex:1;min-width:100px;font:inherit;background:var(--bg);color:var(--ink);border:1px solid var(--line);border-radius:7px;padding:5px 9px}
textarea{flex:1;width:100%;resize:none;border:0;outline:0;padding:12px;background:var(--code-bg);color:var(--ink);font:13.5px/1.55 ui-monospace,"SF Mono",Menlo,Consolas,monospace;tab-size:2;white-space:pre;overflow:auto}
iframe{flex:1;width:100%;border:0;background:#fff}
.status{font-size:12px;color:var(--muted);margin-left:auto}
.mtoggle{display:none}
body.full main{grid-template-columns:1fr}
body.full aside,body.full #editor{display:none}
@media (max-width:820px){
 main{grid-template-columns:1fr;grid-template-rows:auto minmax(0,1fr)}
 aside{flex-direction:row;overflow-x:auto;overflow-y:hidden;border-right:0;border-bottom:1px solid var(--line);align-items:center}
 aside h2{display:none}.site{width:auto;flex:none;max-width:160px}
 .mtoggle{display:inline-block}
 #preview{display:none}
 body.showprev #editor{display:none}body.showprev #preview{display:flex}
}
</style>
</head>
<body>
<header>
 <h1>Web<span>Forge</span> · hébergeur de sites</h1>
 <button class="mtoggle" id="mt">Aperçu</button>
 <button id="full">Plein écran</button>
 <button id="copy">Copier le HTML complet</button>
 <button id="theme" aria-label="Changer de thème">◐</button>
</header>
<main>
 <aside>
  <h2>Mes sites</h2>
  <div id="list" style="display:contents"></div>
  <button class="primary" id="add">+ Nouveau site</button>
 </aside>
 <section class="pane" id="editor">
  <div class="bar">
   <input id="name" aria-label="Nom du site" placeholder="Nom du site">
   <button class="tab" data-t="html">HTML</button>
   <button class="tab" data-t="css">CSS</button>
   <button class="tab" data-t="js">JS</button>
  </div>
  <textarea id="code" spellcheck="false" autocapitalize="off" autocomplete="off"></textarea>
  <div class="bar"><button id="del" class="danger">Supprimer</button><span class="status" id="status"></span></div>
 </section>
 <section class="pane" id="preview">
  <div class="bar"><strong>Aperçu en direct</strong><span class="status" id="url"></span></div>
  <iframe id="frame" title="Aperçu du site" sandbox="allow-scripts allow-modals allow-forms allow-popups"></iframe>
 </section>
</main>
<script>
(function(){
 var KEY='webforge:v1';
 var $=function(s){return document.querySelector(s)};
 var sites=[],cur=null,tab='html',timer=null;

 var starter=function(n){return{id:'site-'+Date.now().toString(36)+Math.floor(Math.random()*99),name:n,
  html:'<main>\n  <h1>Bienvenue sur '+n+'</h1>\n  <p>Modifie le code à gauche : l’aperçu se met à jour tout seul.</p>\n  <button id="btn">Clique-moi</button>\n  <p id="out"></p>\n</main>',
  css:'body{font-family:system-ui,sans-serif;background:#f0ece4;color:#222;display:grid;place-items:center;min-height:100vh;margin:0}\nmain{text-align:center;padding:2rem}\nbutton{padding:.6rem 1.2rem;border:0;border-radius:8px;background:#c4552d;color:#fff;font-size:1rem;cursor:pointer}',
  js:'var n=0;\ndocument.getElementById("btn").onclick=function(){\n  n++;\n  document.getElementById("out").textContent="Clics : "+n;\n};'}};

 function load(){
  try{var r=localStorage.getItem(KEY);if(r){var d=JSON.parse(r);if(Array.isArray(d)&&d.length)sites=d}}catch(e){}
  if(!sites.length)sites=[starter('Mon premier site')];
 }
 function save(){
  try{localStorage.setItem(KEY,JSON.stringify(sites));$('#status').textContent='Enregistré ✓'}
  catch(e){$('#status').textContent='Stockage indisponible'}
 }
 function find(id){return sites.filter(function(s){return s.id===id})[0]}
 function build(s){
  return '<!DOCTYPE html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>'+
   s.name.replace(/</g,'&lt;')+'</title><style>'+s.css.replace(/<\/style/gi,'<\\/style')+'</style></head><body>'+s.html+
   '<script>'+s.js.replace(/<\/script/gi,'<\\/script')+'<\/script></body></html>';
 }
 function render(){
  $('#list').innerHTML='';
  sites.forEach(function(s){
   var b=document.createElement('button');b.className='site'+(s===cur?' active':'');b.textContent=s.name;
   b.onclick=function(){select(s.id)};$('#list').appendChild(b);
  });
  $('#name').value=cur.name;
  document.querySelectorAll('.tab').forEach(function(t){t.classList.toggle('active',t.dataset.t===tab)});
  $('#code').value=cur[tab];
  $('#url').textContent='#'+cur.id;
  preview();
 }
 function preview(){$('#frame').srcdoc=build(cur)}
 function select(id){
  cur=find(id)||sites[0];
  if(location.hash!=='#'+cur.id)location.hash=cur.id;
  render();
 }
 $('#code').addEventListener('input',function(e){
  cur[tab]=e.target.value;$('#status').textContent='…';
  clearTimeout(timer);timer=setTimeout(function(){save();preview()},400);
 });
 $('#code').addEventListener('keydown',function(e){
  if(e.key==='Tab'){e.preventDefault();var t=e.target,s=t.selectionStart;
   t.value=t.value.slice(0,s)+'  '+t.value.slice(t.selectionEnd);t.selectionStart=t.selectionEnd=s+2;
   t.dispatchEvent(new Event('input'));}
  if((e.ctrlKey||e.metaKey)&&e.key==='s'){e.preventDefault();save();preview()}
 });
 $('#name').addEventListener('input',function(e){
  cur.name=e.target.value||'Sans titre';save();
  var act=document.querySelector('.site.active');if(act)act.textContent=cur.name;
 });
 document.querySelectorAll('.tab').forEach(function(t){
  t.onclick=function(){tab=t.dataset.t;render()};
 });
 $('#add').onclick=function(){
  var s=starter('Site '+(sites.length+1));sites.push(s);save();select(s.id);
 };
 $('#del').onclick=function(){
  if(sites.length<2){$('#status').textContent='Garde au moins un site';return}
  if(!this.dataset.c){this.dataset.c=1;this.textContent='Confirmer ?';var b=this;
   setTimeout(function(){delete b.dataset.c;b.textContent='Supprimer'},2500);return}
  sites=sites.filter(function(s){return s!==cur});save();select(sites[0].id);
  this.textContent='Supprimer';delete this.dataset.c;
 };
 $('#full').onclick=function(){
  var f=document.body.classList.toggle('full');this.textContent=f?'Quitter le plein écran':'Plein écran';
  document.body.classList.remove('showprev');
  if(f)$('#preview').style.display='flex';else $('#preview').style.display='';
 };
 $('#mt').onclick=function(){
  var p=document.body.classList.toggle('showprev');this.textContent=p?'Code':'Aperçu';
 };
 $('#copy').onclick=function(){
  var btn=this,txt=build(cur);
  function ok(){btn.textContent='Copié ✓';setTimeout(function(){btn.textContent='Copier le HTML complet'},1800)}
  try{navigator.clipboard.writeText(txt).then(ok,function(){btn.textContent='Copie impossible'})}
  catch(e){btn.textContent='Copie impossible'}
 };
 $('#theme').onclick=function(){
  var r=document.documentElement,dark=r.dataset.theme?r.dataset.theme==='dark':matchMedia('(prefers-color-scheme:dark)').matches;
  r.dataset.theme=dark?'light':'dark';
 };
 window.addEventListener('hashchange',function(){
  var id=location.hash.slice(1);if(id&&cur&&id!==cur.id&&find(id))select(id);
 });
 load();
 select(location.hash.slice(1));
})();
</script>
</body>
</html>
