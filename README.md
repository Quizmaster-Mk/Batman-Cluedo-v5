<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Batman — Cluedo à Arkham (V1.4)</title>
<style>
:root{
  --bg:#0b0f12;--panel:#141922;--muted:#a8b0b6;--text:#eaf0f2;--accent:#00d1b2;--warn:#ffca3a;--danger:#ff595e;
}
*{box-sizing:border-box}
body{margin:0;font-family:Inter,system-ui,Arial;background:linear-gradient(180deg,#070a0d,#0b0f12);color:var(--text);display:flex;justify-content:center;padding:12px}
.wrap{width:100%;max-width:480px;background:var(--panel);border:1px solid rgba(255,255,255,.05);border-radius:14px;box-shadow:0 10px 30px rgba(0,0,0,.6);overflow:hidden}
header{padding:10px 12px;text-align:center;border-bottom:1px solid rgba(255,255,255,.05)}
h1{margin:.2rem 0;font-size:18px;color:var(--accent)}
.small{color:var(--muted);font-size:12px}
.panel{padding:12px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
button{background:#0e141a;color:var(--text);border:1px solid rgba(255,255,255,.06);padding:10px 12px;border-radius:10px;font-weight:700;cursor:pointer}
button:hover{border-color:var(--accent);color:var(--accent)}
.tabbar{display:flex;gap:6px;flex-wrap:wrap;margin-top:6px}
.tabbar button{flex:1}
.box{background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.05);border-radius:10px;padding:10px}
#log{height:140px;overflow:auto;font-size:13px}
.badge{display:inline-block;padding:2px 8px;border-radius:999px;border:1px solid rgba(255,255,255,.08);font-size:11px;color:var(--muted)}
.kv{display:flex;gap:8px;flex-wrap:wrap}
.kv div{background:#0d1319;border:1px solid rgba(255,255,255,.06);border-radius:8px;padding:6px 8px;font-size:12px}
hr{border:0;border-top:1px solid rgba(255,255,255,.06);margin:8px 0}
.hidden{display:none}
.clue{margin:4px 0;padding:6px 8px;background:#0e141a;border:1px solid rgba(255,255,255,.06);border-radius:8px;font-size:13px}
.suspect{display:flex;align-items:center;gap:8px;margin:6px 0;padding:8px;border:1px solid rgba(255,255,255,.06);border-radius:10px;background:#0f151b}
.suspect .em{font-size:24px;width:32px;text-align:center}
.float{position:fixed;left:50%;transform:translateX(-50%);bottom:24px;background:#0f151b;border:1px solid rgba(255,255,255,.08);padding:8px 12px;border-radius:999px;font-size:12px;opacity:.95}
.warn{color:var(--warn)} .danger{color:var(--danger)}
.badgeScore{border-color:rgba(0,209,178,.25);color:#8cf7e9}
.placeBtn.used{opacity:.6}
.placeBtn.blocked{border-color:var(--danger);color:var(--danger)}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>🦇 Batman — Enquête à Arkham (V1.4)</h1>
    <div class="small">Difficultés + scénarios aléatoires + système de points & fins alternatives.</div>
  </header>

  <!-- START -->
  <section id="start" class="panel">
    <div class="small" style="margin-bottom:8px">
      <b>Prélude :</b> Un surveillant d’Arkham a été retrouvé <b>mort dans un couloir</b> vers 22h00.  
      Aucun témoin direct. Trois suspects : le Joker, le Pingouin et Double-Face.  
      Les indices peuvent être <b>piégés</b> selon le coupable.
    </div>
    <hr>
    <div class="small">Choisis la difficulté :</div>
    <div class="grid" style="margin-top:8px">
      <button onclick="startGame('facile')">😃 Facile (sans pièges)</button>
      <button onclick="startGame('normal')">😐 Normal (pièges 25%)</button>
      <button onclick="startGame('difficile')">😈 Difficile (pièges 40%)</button>
    </div>
  </section>

  <!-- GAME -->
  <section id="game" class="panel hidden">
    <div class="kv">
      <div id="diffBadge" class="badge">Difficulté</div>
      <div id="caseBadge" class="badge">Affaire</div>
      <div id="scoreBadge" class="badge badgeScore">Points: 0</div>
    </div>

    <div class="tabbar">
      <button onclick="showTab('lieux')">📍 Lieux</button>
      <button onclick="showTab('interro')">🗣️ Interrogatoires</button>
      <button onclick="showTab('dossier')">📂 Dossier</button>
      <button onclick="showTab('accuse')">⚖️ Accuser</button>
    </div>

    <!-- Lieux -->
    <div id="tab-lieux" class="box" style="margin-top:8px">
      <div class="small">Choisis un lieu à fouiller (indices répartis aléatoirement ; attention aux pièges) :</div>
      <div class="grid" style="margin-top:8px" id="lieuxBtns"></div>
      <hr>
      <div id="lieuResult" class="small"></div>
    </div>

    <!-- Interrogatoires -->
    <div id="tab-interro" class="box hidden" style="margin-top:8px">
      <div class="small">Interroger un suspect (une fois chacun) :</div>
      <div id="suspectList"></div>
      <hr>
      <div id="interroResult" class="small"></div>
    </div>

    <!-- Dossier -->
    <div id="tab-dossier" class="box hidden" style="margin-top:8px">
      <div class="small">Journal & indices :</div>
      <div id="log" class="small"></div>
      <hr>
      <div id="clues"></div>
    </div>

    <!-- Accuse -->
    <div id="tab-accuse" class="box hidden" style="margin-top:8px">
      <div class="small">Qui accuser ?</div>
      <div class="grid" style="margin-top:8px">
        <button onclick="accuse('joker')">🤡 Joker</button>
        <button onclick="accuse('penguin')">🐧 Pingouin</button>
        <button onclick="accuse('twoface')">🎭 Double-Face</button>
      </div>
      <div id="accuseHint" class="small" style="margin-top:8px;color:var(--muted)">
        Rassemble assez de preuves avant d’accuser. Les fausses pistes existent et certains lieux sont piégés.
      </div>
    </div>

    <div id="toast" class="float hidden">Indice ajouté au dossier</div>
  </section>

  <!-- END -->
  <section id="end" class="panel hidden" style="text-align:center">
    <h3 id="endTitle"></h3>
    <div id="endText" class="small" style="margin-top:6px"></div>
    <div style="margin-top:10px"><button onclick="location.reload()">🔄 Rejouer</button></div>
  </section>
</div>

<script>
/* ================= Base data ================= */
const SUSPECTS = {
  joker:   { id:'joker',   name:'Joker',       emoji:'🤡', style:"rires, gaz et cartes" },
  penguin: { id:'penguin', name:'Pingouin',    emoji:'🐧', style:"gadgets d’ombrelle, plumes" },
  twoface: { id:'twoface', name:'Double-Face', emoji:'🎭', style:"obsession pour la pièce, armes à feu" }
};
const PLACES = [
  { id:'cams',  name:'Salle des caméras 📹' },
  { id:'cellJ', name:'Cellule du Joker 🤡' },
  { id:'officeP', name:'Bureau du Pingouin 🐧' },
  { id:'lab',   name:'Atelier technique 🧪' }
];

// Pools d'indices potentiels (les "vrais" sont marqués par tag=culpritKey)
const CLUE_POOL = {
  camera: [
    {text:'Caméras (22h03) : silhouette sombre ; on distingue un éclat bref sur métal.', tag:'camera'},
    {text:'Caméras (21h58–22h05) : couloir désert, puis ombre vive qui passe en vitesse.', tag:'camera'}
  ],
  joker: [
    {text:'Carte Joker froissée près d’une grille.', tag:'joker'},
    {text:'Légère odeur de gaz résiduel.', tag:'joker'}
  ],
  penguin: [
    {text:'Plume blanche coincée dans une serrure.', tag:'penguin'},
    {text:'Parapluie humide abandonné près du couloir.', tag:'penguin'}
  ],
  twoface: [
    {text:'Résidu de poudre sur un établi.', tag:'twoface'},
    {text:'Pièce écornée retrouvée au sol.', tag:'twoface'}
  ],
  noise: [
    {text:'Image parasitée : reflet étrange, non concluant.', tag:'misc'},
    {text:'Tache d’eau naissante, origine indéterminée.', tag:'misc'},
    {text:'Vieille douille (ancien dossier).', tag:'misc'},
    {text:'Plume poussiéreuse trop ancienne.', tag:'misc'}
  ]
};

/* ================= State ================= */
let difficulty='normal', culpritKey=null;
let clues=[], visited=new Set(), interrogated=new Set(), blockedPlaces=new Set();
let score = 0;
const $ = id => document.getElementById(id);

/* ================= UI helpers ================= */
function showTab(key){ ['lieux','interro','dossier','accuse'].forEach(k=>$('tab-'+k).classList.toggle('hidden', k!==key)); }
function log(msg, cls=''){ const d=$('log'); const el=document.createElement('div'); el.className='clue'; if(cls) el.classList.add(cls); el.innerHTML=msg; d.appendChild(el); d.scrollTop=d.scrollHeight; }
function updateClues(){ const c=$('clues'); c.innerHTML=''; if(!clues.length){ c.innerHTML='<div class="small">Aucun indice.</div>'; return;} clues.forEach(cl=>{ const d=document.createElement('div'); d.className='clue'; d.textContent=cl.text; c.appendChild(d); }); }
function addClue(text, tag){ clues.push({text,tag}); updateClues(); toast('Indice ajouté au dossier'); }
function toast(txt){ const t=$('toast'); t.textContent=txt; t.classList.remove('hidden'); setTimeout(()=>t.classList.add('hidden'),900); }
function stripTags(s){ return s.replace(/<[^>]*>/g,''); }
function setScore(delta, why=''){ score += delta; $('scoreBadge').textContent = 'Points: '+score; if(why) log((delta>=0?'✅ +'+delta:'❌ '+delta)+' — '+why, delta>=0?'':'warn'); }

/* ================= Difficulté / pièges ================= */
function trapChance(){
  if(difficulty==='facile') return 0;
  if(difficulty==='normal') return 0.25;
  return 0.40;
}
function maybeTriggerTrap(){
  const c = trapChance();
  if(c<=0) return false;
  return (Math.random() < c);
}

/* ================= Scenario builder (aléatoire) ================= */
function sample(arr){ return arr[Math.floor(Math.random()*arr.length)]; }
function shuffle(a){ for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; } return a; }

function buildPlaceClues(pid){
  // On compose dynamiquement une liste d'indices possibles pour CE lieu, selon difficulté.
  // cameras : toujours 1 vrai indice + bruits selon diff
  const C = culpritKey;
  let planned = [];
  if(pid==='cams'){
    planned.push(sample(CLUE_POOL.camera)); // vrai "caméra"
    if(difficulty==='normal'){ planned.push(sample(CLUE_POOL.noise)); }
    if(difficulty==='difficile'){ planned.push(sample(CLUE_POOL.noise)); planned.push(sample(CLUE_POOL.noise)); }
    return planned;
  }
  // autres lieux : mélange aléatoire : s'il s'agit du "thème" du coupable, plus de chances d'avoir de vrais indices
  const isJ = (pid==='cellJ'), isP=(pid==='officeP'), isT=(pid==='lab');
  const TRUE_MAP = { joker:isJ, penguin:isP, twoface:isT };
  const isTheme = TRUE_MAP[C];

  // Nombre d'indices à donner de base
  let n = 1;
  if(difficulty==='normal') n = 2;
  if(difficulty==='difficile') n = 3;

  // Proportion de vrais indices si lieu thématique
  let trueProb = isTheme ? (difficulty==='facile'? 1 : difficulty==='normal'? 0.7 : 0.6) : (difficulty==='facile'? 0.5 : difficulty==='normal'? 0.35 : 0.25);

  for(let i=0;i<n;i++){
    if(Math.random() < trueProb){
      // push un indice vrai lié au coupable
      planned.push(sample(CLUE_POOL[C]));
    } else {
      planned.push(sample(CLUE_POOL.noise));
    }
  }
  return planned;
}

/* ================= Start ================= */
function startGame(diff){
  difficulty = diff;
  culpritKey = ['joker','penguin','twoface'][Math.floor(Math.random()*3)];
  clues=[]; visited=new Set(); interrogated=new Set(); blockedPlaces=new Set(); score=0;

  $('start').classList.add('hidden');
  $('game').classList.remove('hidden');
  $('diffBadge').textContent = 'Difficulté : '+diff.toUpperCase();
  $('caseBadge').textContent = 'Affaire #A-22 — 22h00';
  $('scoreBadge').textContent = 'Points: 0';

  // lieux
  const container = $('lieuxBtns'); container.innerHTML='';
  PLACES.forEach(p=>{
    const b=document.createElement('button');
    b.textContent=p.name;
    b.className='placeBtn';
    b.onclick=()=>visit(p.id, b);
    container.appendChild(b);
  });

  // suspects
  const sl=$('suspectList'); sl.innerHTML='';
  Object.values(SUSPECTS).forEach(s=>{
    const row=document.createElement('div'); row.className='suspect';
    row.innerHTML=`<div class="em">${s.emoji}</div>
      <div><b>${s.name}</b><div class="small">${s.style}</div></div>
      <div style="margin-left:auto"><button onclick="interrogate('${s.id}', this)">Interroger</button></div>`;
    sl.appendChild(row);
  });

  $('log').innerHTML='';
  log('🚨 Corps du surveillant découvert à 22h00. Aucun témoin direct.');
  log('🎯 Objectif : rassembler assez de preuves pour accuser le coupable. Les indices sont répartis aléatoirement à chaque partie.');
  updateClues();
  showTab('lieux');
}

/* ================= Visiter lieux (avec scoring & pièges) ================= */
function visit(pid, btnEl){
  const resultEl=$('lieuResult');
  try{
    if(blockedPlaces.has(pid)){ resultEl.innerHTML='⚠️ Ce lieu est trop endommagé pour être fouillé à nouveau.'; return; }
    if(visited.has(pid)){ resultEl.innerHTML='ℹ️ Rien de nouveau ici — lieu déjà fouillé.'; return; }

    // planifier les indices de CE lieu (scénario aléatoire)
    let plannedClues = buildPlaceClues(pid);

    // vérifier piège (selon coupable)
    let trapTriggered = false;
    if(maybeTriggerTrap()){
      trapTriggered = true;
      const C=culpritKey;
      if(C==='penguin'){
        // explosion — bloque le lieu ; en difficile détruit tout
        blockedPlaces.add(pid);
        if(difficulty==='difficile'){
          resultEl.innerHTML='💥 Explosion violente — lieu irrécupérable ; indices détruits.';
          log('💥 Explosion (Pingouin) : lieu bloqué, indices perdus.', 'danger');
          setScore(-2,'Piège explosif du Pingouin');
          visited.add(pid);
          if(btnEl){ btnEl.classList.add('blocked','used'); }
          return;
        } else {
          // normal: détruit l'indice principal, le reste peut subsister
          if(plannedClues.length>0){
            const destroyed = plannedClues.shift();
            log('💥 Explosion ! Preuve principale détruite : "'+destroyed.text+'"', 'warn');
          }
          setScore(-1,'Piège explosif du Pingouin');
        }
      } else if(C==='joker'){
        // gaz — normal: efface l'indice principal ; difficile: purge des preuves Joker dans le dossier
        if(difficulty==='difficile'){
          const before=clues.length;
          removeCluesByTag('joker');
          const removed = before - clues.length;
          log('💨 Gaz toxique : efface des traces Joker dans le dossier ('+removed+' supprimée·s).','danger');
          setScore(-2,'Piège gaz du Joker');
          // rien à afficher ici côté lieu (peut encore avoir des indices bruits)
        } else {
          if(plannedClues.length>0){
            const erased=plannedClues.shift();
            log('💨 Nuage de gaz ! L’indice principal est effacé : "'+erased.text+'"', 'warn');
            setScore(-1,'Piège gaz du Joker');
          }
        }
      } else if(C==='twoface'){
        // tir piégé — normal: retire 1 indice aléatoire; difficile: retire 2
        const n = (difficulty==='difficile'? 2 : 1);
        const before=clues.length;
        removeRandomClues(n);
        const removed = Math.min(n, before);
        log('🔫 Tir piégé : '+removed+' indice(s) détruit(s) dans le dossier.', difficulty==='difficile'?'danger':'warn');
        setScore(-1 * n, 'Piège de Double-Face');
      }
    }

    // ajouter les indices (si il en reste)
    let usefulAdded = 0, anyAdded = 0;
    if(plannedClues.length){
      // Ajuster quantité d'indices visibles selon difficulté
      let maxShown = (difficulty==='facile'? 1 : difficulty==='normal'? Math.min(2, plannedClues.length) : Math.min(3, plannedClues.length));
      const picked = plannedClues.slice(0, maxShown);
      let html = [];
      picked.forEach(pc=>{
        addClue(pc.text, pc.tag);
        log('🔎 '+pc.text);
        html.push('🔎 '+pc.text);
        anyAdded++;
        if(pc.tag===culpritKey || pc.tag==='camera') usefulAdded++;
      });
      resultEl.innerHTML = html.join('<br>');
    } else {
      resultEl.innerHTML = trapTriggered ? '⚠️ Rien de récupérable après le piège.' : '🔎 Rien de notable.';
    }

    // scoring de la visite (après indices)
    if(usefulAdded>0) setScore(+2, 'Indice pertinent trouvé');
    else if(anyAdded>0) setScore(-1, 'Fausse piste');

    // marquer visité + états bouton
    visited.add(pid);
    if(btnEl){ btnEl.classList.add('used'); if(blockedPlaces.has(pid)) btnEl.classList.add('blocked'); }

  }catch(e){
    console.error(e);
    resultEl.innerHTML='❗ Erreur interne lors de la fouille (voir console).';
  }
}

/* === suppression d'indices (utilisé par pièges Joker/Two-Face) === */
function removeCluesByTag(tag){
  const before = clues.length;
  clues = clues.filter(c => c.tag !== tag);
  if(clues.length < before) updateClues();
}
function removeRandomClues(n){
  for(let i=0;i<n;i++){
    if(clues.length===0) break;
    const idx = Math.floor(Math.random()*clues.length);
    clues.splice(idx,1);
  }
  updateClues();
}

/* ================= Interrogatoires (avec score) ================= */
function interrogate(id, btn){
  if(interrogated.has(id)){ $('interroResult').textContent='Ils n’ont rien à ajouter pour l’instant.'; return; }
  interrogated.add(id);
  if(btn){ btn.disabled=true; btn.textContent='Interrogé'; }

  const guilty = (id===culpritKey);
  let speech='';
  if(id==='joker'){
    speech = guilty
      ? (difficulty==='facile' ? '🤡 « Ahahaha… j’étais dans le coin, un peu de fumée ne fait de mal à personne. »'
                               : '🤡 « 22h ? Qui peut être sûr… tout est si… drôle. »')
      : (difficulty==='difficile' ? '🤡 « En cellule. Mes cartes restent immuables. »'
                                  : '🤡 « En cellule à 22h, demande au gardien. »');
  }
  if(id==='penguin'){
    speech = guilty
      ? (difficulty==='facile' ? '🐧 « Le sol était glissant… j’ai simplement récupéré un parapluie. »'
                               : '🐧 « Un gadget a claqué, rien de personnel. »')
      : (difficulty==='difficile' ? '🐧 « J’étais à mon bureau, regardez les enregistrements. »'
                                  : '🐧 « Dans mon bureau, évidemment. »');
  }
  if(id==='twoface'){
    speech = guilty
      ? (difficulty==='facile' ? '🎭 « Ma pièce a choisi… »'
                               : '🎭 « Le hasard a parlé. »')
      : (difficulty==='difficile' ? '🎭 « En cellule. Ma pièce n’a pas bougé. »'
                                  : '🎭 « Dormais. Rien à déclarer. »');
  }

  $('interroResult').innerHTML = speech;
  log('🗣️ Interrogatoire — '+SUSPECTS[id].name+' : « '+stripTags(speech)+' »');

  // score : interroger le coupable = +2, sinon 0
  if(guilty) setScore(+2,'Interrogatoire du coupable');
}

/* ================= Accusation & fins multiples ================= */
function accuse(id){
  const correct = (id===culpritKey);
  const name = SUSPECTS[id].name, culName = SUSPECTS[culpritKey].name;

  // bonus si correct
  if(correct) setScore(+5,'Accusation correcte');

  $('game').classList.add('hidden'); $('end').classList.remove('hidden');

  // Résumé
  const summary = buildSummary();

  if(!correct){
    $('endTitle').textContent = '❌ Mauvaise accusation';
    $('endText').innerHTML = `Le véritable coupable était <b>${culName}</b>.<br><br>${summary}<br><br>
      <b>Score final :</b> ${score} — <span class="danger">Échec de l’enquête.</span>`;
    return;
  }

  // Fins selon score
  let finTitle='🏆 Coupable identifié : '+name+' !', finText='';
  if(score>=15){
    finText = '🔍 <b>Batman Détective Suprême</b> — tu as établi un dossier impeccable, sans zones d’ombre.';
  }else if(score>=8){
    finText = '✅ Enquête réussie — dossier solide, quelques incertitudes mineures subsistent.';
  }else{
    finText = '⚠️ Enquête minimale — affaire résolue mais fragile, Gordon complètera.';
  }

  $('endTitle').textContent = finTitle;
  $('endText').innerHTML = `${finText}<br><br>${summary}<br><br><b>Score final :</b> ${score}`;
}

function buildSummary(){
  const camera = clues.find(c=>c.tag==='camera');
  const j = clues.some(c=>c.tag==='joker');
  const p = clues.some(c=>c.tag==='penguin');
  const t = clues.some(c=>c.tag==='twoface');
  let lines=[];
  if(camera) lines.push('• Caméras : '+camera.text);
  if(j) lines.push('• Traces Joker : carte/gaz.');
  if(p) lines.push('• Traces Pingouin : plume/ombrelle.');
  if(t) lines.push('• Traces Double-Face : pièce/poudre.');
  if(!lines.length) lines.push('• Peu d’indices collectés.');
  return lines.join('<br>');
}
</script>
</body>
</html>
