
<html lang="de">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Neon Soundboard</title>
<style>
:root{--bg:#0b0d14;--panel:#131722;--panel2:#191f2d;--line:#283044;--text:#eef2ff;--muted:#9aa5bd;--accent:#8b5cf6;--cyan:#22d3ee;--pink:#f472b6}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 10% 0%,#21153c 0,transparent 35%),radial-gradient(ellipse at 90% 10%,#102d3a 0,transparent 30%),var(--bg);color:var(--text);font:15px/1.45 system-ui,-apple-system,Segoe UI,sans-serif}
header{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:20px clamp(16px,4vw,48px);border-bottom:1px solid #252b3a;background:#0b0d14cc;position:sticky;top:0;z-index:5;backdrop-filter:blur(14px)}
.brand{display:flex;align-items:center;gap:12px;font-weight:850;font-size:1.15rem;letter-spacing:.04em}.logo{width:42px;height:42px;border-radius:13px;background:linear-gradient(135deg,var(--accent),var(--cyan));display:grid;place-items:center;font-size:23px;box-shadow:0 0 25px #8b5cf644}
.actions{display:flex;gap:9px;flex-wrap:wrap}.btn{border:1px solid var(--line);background:var(--panel2);color:var(--text);padding:10px 14px;border-radius:12px;cursor:pointer;font-weight:700;transition:.15s}.btn:hover{border-color:var(--accent);transform:translateY(-1px)}.btn.primary{background:linear-gradient(120deg,#7c3aed,#2563eb);border:0}.btn.small{padding:7px 10px;font-size:.82rem}
main{max-width:1450px;margin:auto;padding:26px clamp(14px,3vw,36px) 50px}.hero{display:flex;align-items:flex-end;justify-content:space-between;gap:18px;margin-bottom:24px}.eyebrow{color:var(--cyan);font-size:.75rem;font-weight:800;letter-spacing:.18em;text-transform:uppercase}.hero h1{font-size:clamp(1.7rem,4vw,2.7rem);margin:7px 0 5px;line-height:1.1}.hero p{margin:0;color:var(--muted);max-width:650px}.layout{display:grid;grid-template-columns:minmax(0,1.65fr) minmax(290px,.85fr);gap:20px}.panel{background:linear-gradient(180deg,#151a27f2,#111520f2);border:1px solid var(--line);border-radius:20px;padding:18px;box-shadow:0 12px 40px #0002}.panelhead{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:15px}.panelhead h2{margin:0;font-size:1.05rem}.sub{color:var(--muted);font-size:.82rem}
.search{width:100%;padding:12px 14px;border:1px solid var(--line);background:#0d111b;color:var(--text);border-radius:12px;outline:none;margin-bottom:13px}.search:focus{border-color:var(--accent);box-shadow:0 0 0 3px #8b5cf622}.pads{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:11px}.pad{min-height:105px;position:relative;text-align:left;border:1px solid #30374b;border-radius:15px;padding:13px;background:linear-gradient(145deg,#20283a,#151a26);color:var(--text);cursor:pointer;overflow:hidden;transition:.16s}.pad:hover{transform:translateY(-2px);border-color:#8b5cf6;box-shadow:0 7px 25px #8b5cf622}.pad:active{transform:scale(.98)}.pad .emoji{font-size:1.4rem;display:block;margin-bottom:8px}.pad .name{font-weight:750;display:block;overflow-wrap:anywhere}.pad .hint{color:var(--muted);font-size:.73rem;display:block;margin-top:5px}.pad.empty{border-style:dashed;background:#10141e;color:#758099}.pad.empty .name{color:#aab4ca}.pad .key{position:absolute;top:9px;right:9px;font-size:.68rem;color:#98a3bc;border:1px solid #414a60;border-radius:6px;padding:2px 5px}
.library{margin-top:16px;border-top:1px solid var(--line);padding-top:15px}.librarylist{display:flex;flex-direction:column;gap:8px;max-height:300px;overflow:auto}.soundrow{display:flex;align-items:center;gap:10px;padding:10px;background:#0e121c;border:1px solid #242c3e;border-radius:11px}.soundrow .soundname{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.soundrow small{color:var(--muted)}.soundrow select{max-width:110px}
input,select{font:inherit;color:var(--text);background:#101522;border:1px solid var(--line);border-radius:9px;padding:8px}
.controls{display:grid;gap:17px}.control{padding:14px;border-radius:14px;background:#0e121c;border:1px solid #252c3c}.control label{display:flex;justify-content:space-between;gap:8px;font-weight:700;margin-bottom:10px}.control output{color:var(--cyan);font-variant-numeric:tabular-nums}.control input[type=range]{width:100%;accent-color:var(--accent)}.control .desc{font-size:.78rem;color:var(--muted);margin-top:6px}
.upload{display:block;text-align:center;padding:17px;border:1px dashed #48516b;border-radius:14px;background:#111624;cursor:pointer}.upload:hover{border-color:var(--cyan)}.upload input{display:none}.nowplaying{margin-top:15px;padding:12px;border-radius:12px;background:#161c2b;display:flex;align-items:center;gap:10px}.pulse{width:10px;height:10px;background:var(--cyan);border-radius:50%;box-shadow:0 0 12px var(--cyan)}#now{font-size:.85rem;color:var(--muted);overflow-wrap:anywhere}
.note{font-size:.78rem;color:var(--muted);margin-top:15px;line-height:1.5}.footer{text-align:center;color:#65708a;font-size:.78rem;padding:25px 10px}
@media(max-width:850px){.layout{grid-template-columns:1fr}.hero{align-items:flex-start;flex-direction:column}.pads{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:440px){header{align-items:flex-start;flex-direction:column}.pads{grid-template-columns:1fr 1fr}.pad{min-height:95px}}
</style>
</head>
<body>
<header>
 <div class="brand"><div class="logo">♫</div><div>NEON <span style="color:var(--cyan)">SOUNDBOARD</span></div></div>
 <div class="actions"><a class="btn" id="ytBtn" href="https://www.youtube.com/@TheTradingTable.t" target="_blank" rel="noopener" style="text-decoration:none">▶ YouTube</a><button class="btn" id="stopBtn">■ Stop</button><button class="btn primary" id="addBtn">＋ Sounds importieren</button></div>
</header>
<main>
 <section class="hero"><div><div class="eyebrow">Streamer sound station</div><h1>Dein Sound. Dein Moment.</h1><p>Sounds importieren, auf Pads legen und direkt abfeuern. Lautstärke und Playback-Speed jederzeit anpassen.</p></div><div class="sub" id="count">0 Sounds in deiner Library</div></section>
 <div class="layout">
  <section class="panel">
   <div class="panelhead"><h2>🎛 Soundboard</h2><span class="sub">Klick auf ein Pad zum Abspielen</span></div>
   <div class="pads" id="pads"></div>
   <div class="library">
    <div class="panelhead"><h2>📚 Sound Library</h2><span class="sub">Sounds auswählen & zuweisen</span></div>
    <input class="search" id="search" placeholder="🔎 Sound suchen …">
    <div class="librarylist" id="library"></div>
   </div>
  </section>
  <aside class="panel">
   <div class="panelhead"><h2>⚙ Audio-Einstellungen</h2></div>
   <div class="controls">
    <div class="control"><label for="volume">🔊 Lautstärke <output id="volOut">80%</output></label><input id="volume" type="range" min="0" max="100" value="80"><div class="desc">Globale Lautstärke für die Wiedergabe.</div></div>
    <div class="control"><label for="speed">⏩ Geschwindigkeit <output id="speedOut">1.00×</output></label><input id="speed" type="range" min="0.5" max="2" value="1" step="0.05"><div class="desc">Von 0,5× bis 2× Wiedergabegeschwindigkeit.</div></div>
    <label class="upload">📁 <strong>Audiodateien hinzufügen</strong><br><span class="sub">MP3, WAV, OGG, M4A …</span><input id="fileInput" type="file" accept="audio/*" multiple></label>
    <button class="btn" id="clearBtn">🗑 Library leeren</button>
   </div>
   <div class="control" style="margin-top:17px">
    <label>⌨️ Keybinds <output id="bindStatus">bereit</output></label>
    <div class="desc" style="margin-bottom:10px">Weise Sounds Tastenkombinationen zu (z. B. Shift + Ctrl + F12). Klicke „Kombination aufnehmen“, drücke deine Tasten gleichzeitig und speichere.</div>
    <div id="bindList" style="display:grid;gap:8px"></div>
    <button class="btn small" id="captureBtn" style="margin-top:10px">＋ Kombination aufnehmen</button>
    <div class="desc" style="margin-top:8px">Hinweis: Browser können bestimmte System-/Funktionstasten (z. B. F12) abfangen. Keybinds funktionieren, solange diese Seite aktiv ist; Tastenkombinationen mit Browser- oder Betriebssystem-Shortcuts sind möglicherweise nicht verfügbar.</div>
   </div>
   <div class="nowplaying"><span class="pulse"></span><div><div style="font-weight:750;font-size:.8rem">JETZT</div><div id="now">Noch kein Sound abgespielt</div></div></div>
   <p class="note">Hinweis: Diese HTML-App enthält keine komplette MyInstants-Soundbibliothek. Du kannst Sounds von dort nur dann einfügen, wenn du sie rechtmäßig verwenden darfst. Importierte Dateien bleiben in diesem Browser auf diesem Gerät gespeichert.</p>
  </aside>
 </div>
 <div class="footer">NEON SOUNDBOARD · Lokale HTML-App</div>
</main>
<script>
const padCount=12;
let sounds=[], padAssignments=Array(padCount).fill(null), audio=null, currentUrl=null;
const $=id=>document.getElementById(id);
function persist(){try{localStorage.setItem('neon-pad-assignments',JSON.stringify(padAssignments));localStorage.setItem('neon-sound-meta',JSON.stringify(sounds.map(s=>({id:s.id,name:s.name}))))}catch(e){}}
function renderPads(){
 const root=$('pads');root.innerHTML='';
 for(let i=0;i<padCount;i++){
  const id=padAssignments[i], s=sounds.find(x=>x.id===id);
  const b=document.createElement('button');b.className='pad'+(s?'':' empty');
  b.innerHTML=`<span class="key">${i+1}</span><span class="emoji">${s?'🔊':'＋'}</span><span class="name">${escapeHtml(s?s.name:'Pad '+(i+1)+' · leer')}</span><span class="hint">${s?'Klicken zum Abspielen':'Library-Sound zuweisen'}</span>`;
  b.onclick=()=>s?playSound(s):assignPrompt(i);b.oncontextmenu=e=>{e.preventDefault();assignPrompt(i)};
  root.appendChild(b);
 }
}
function renderLibrary(){
 const root=$('library'), q=$('search').value.trim().toLowerCase();root.innerHTML='';
 const filtered=sounds.filter(s=>s.name.toLowerCase().includes(q));
 $('count').textContent=`${sounds.length} Sounds in deiner Library`;
 if(!filtered.length){root.innerHTML='<div class="sub" style="padding:12px">Noch keine passenden Sounds. Importiere Audiodateien oben.</div>';return}
 filtered.forEach(s=>{
  const row=document.createElement('div');row.className='soundrow';
  const name=document.createElement('div');name.className='soundname';name.textContent='🔉 '+s.name;
  const play=document.createElement('button');play.className='btn small';play.textContent='▶';play.title='Abspielen';play.onclick=()=>playSound(s);
  const sel=document.createElement('select');sel.innerHTML='<option value="">Pad zuweisen…</option>'+padAssignments.map((a,i)=>`<option value="${i}">Pad ${i+1}${a===s.id?' ✓':''}</option>`).join('');
  sel.onchange=()=>{if(sel.value!==''){padAssignments[Number(sel.value)]=s.id;persist();renderPads();renderLibrary();}};
  const del=document.createElement('button');del.className='btn small';del.textContent='✕';del.title='Sound entfernen';del.onclick=()=>{sounds=sounds.filter(x=>x.id!==s.id);padAssignments=padAssignments.map(x=>x===s.id?null:x);persist();renderPads();renderLibrary()};
  row.append(name,play,sel,del);root.appendChild(row);
 });
}
function escapeHtml(str){return str.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function assignPrompt(i){
 if(!sounds.length){$('fileInput').click();return}
 const choices=sounds.map((s,n)=>`${n+1}. ${s.name}`).join('\n');
 const input=prompt(`Sound für Pad ${i+1} auswählen. Nummer eingeben:\n${choices}`);
 const n=Number(input)-1;if(Number.isInteger(n)&&n>=0&&n<sounds.length){padAssignments[i]=sounds[n].id;persist();renderPads();renderLibrary()}
}
function playSound(s){
 if(!s)return;
 if(audio){audio.pause();audio.currentTime=0}
 audio=new Audio(s.url);audio.volume=Number($('volume').value)/100;audio.playbackRate=Number($('speed').value);
 $('now').textContent=s.name;audio.play().catch(()=>{$('now').textContent='Audio konnte nicht gestartet werden'});
}
$('fileInput').addEventListener('change',e=>{
 [...e.target.files].forEach(file=>{const url=URL.createObjectURL(file);sounds.push({id:crypto.randomUUID?crypto.randomUUID():String(Date.now()+Math.random()),name:file.name.replace(/\.[^.]+$/,''),url,file});});
 renderLibrary();renderPads();e.target.value='';
});
$('addBtn').onclick=()=>$('fileInput').click();
$('search').oninput=renderLibrary;
$('volume').oninput=()=>{$('volOut').textContent=$('volume').value+'%';if(audio)audio.volume=Number($('volume').value)/100};
$('speed').oninput=()=>{$('speedOut').textContent=Number($('speed').value).toFixed(2)+'×';if(audio)audio.playbackRate=Number($('speed').value)};
$('stopBtn').onclick=()=>{if(audio){audio.pause();audio.currentTime=0}$('now').textContent='Wiedergabe gestoppt'};
$('clearBtn').onclick=()=>{if(confirm('Alle importierten Sounds aus dieser Sitzung entfernen?')){sounds=[];padAssignments.fill(null);persist();renderPads();renderLibrary();$('now').textContent='Library geleert'}};
$('ytBtn').onclick=()=>{let url=localStorage.getItem('neon-youtube-url')||'';url=prompt('Link zu deinem YouTube-Kanal eingeben:',url);if(url){localStorage.setItem('neon-youtube-url',url);if(/^https?:\/\//i.test(url))window.open(url,'_blank','noopener');else alert('Bitte einen vollständigen Link mit https:// eingeben.')}};
let keybinds=[];
try{keybinds=JSON.parse(localStorage.getItem('neon-keybinds')||'[]')}catch(e){}
let captureMode=false, capturedCombo=null;
function comboFromEvent(e){
 const parts=[];
 if(e.ctrlKey)parts.push('Ctrl');if(e.altKey)parts.push('Alt');if(e.shiftKey)parts.push('Shift');if(e.metaKey)parts.push('Meta');
 const key=e.key;
 if(!['Control','Alt','Shift','Meta'].includes(key))parts.push(key.length===1?key.toUpperCase():key);
 return parts.join(' + ');
}
function renderBinds(){
 const root=$('bindList');root.innerHTML='';
 if(!keybinds.length){root.innerHTML='<div class="sub">Noch keine Keybinds eingerichtet.</div>';return}
 keybinds.forEach((b,i)=>{
  const row=document.createElement('div');row.className='soundrow';
  const nm=document.createElement('div');nm.className='soundname';nm.textContent=b.combo+' → '+(sounds.find(s=>s.id===b.soundId)?.name||'Sound nicht verfügbar');
  const edit=document.createElement('button');edit.className='btn small';edit.textContent='Ändern';edit.onclick=()=>{captureMode=true;capturedCombo=null;window.editBindIndex=i;$('bindStatus').textContent='Taste drücken…';$('captureBtn').textContent='Aufnahme läuft…';};
  const del=document.createElement('button');del.className='btn small';del.textContent='✕';del.onclick=()=>{keybinds.splice(i,1);localStorage.setItem('neon-keybinds',JSON.stringify(keybinds));renderBinds()};
  row.append(nm,edit,del);root.appendChild(row);
 });
}
$('captureBtn').onclick=()=>{
 if(!sounds.length){alert('Bitte zuerst Sounds importieren.');return}
 const options=sounds.map((s,i)=>`${i+1}. ${s.name}`).join('\\n');
 const pick=prompt('Welcher Sound soll dieser Keybind abspielen? Nummer eingeben:\\n'+options);
 const index=Number(pick)-1;if(!Number.isInteger(index)||index<0||index>=sounds.length)return;
 window.pendingSoundId=sounds[index].id;window.editBindIndex=-1;
 captureMode=true;capturedCombo=null;$('bindStatus').textContent='Taste drücken…';$('captureBtn').textContent='Aufnahme läuft…';
};
document.addEventListener('keydown',e=>{
 if(captureMode){
  e.preventDefault();e.stopPropagation();
  if(['Control','Alt','Shift','Meta'].includes(e.key))return;
  capturedCombo=comboFromEvent(e);
  const soundId=window.pendingSoundId||(keybinds[window.editBindIndex]?.soundId);
  const idx=window.editBindIndex;
  if(!soundId){captureMode=false;return}
  const item={combo:capturedCombo,soundId};
  if(idx>=0)keybinds[idx]=item;else keybinds.push(item);
  localStorage.setItem('neon-keybinds',JSON.stringify(keybinds));
  captureMode=false;window.pendingSoundId=null;window.editBindIndex=-1;
  $('bindStatus').textContent='gespeichert';$('captureBtn').textContent='＋ Kombination aufnehmen';renderBinds();return;
 }
 if(e.target.matches('input,select,textarea'))return;
 const combo=comboFromEvent(e);
 const match=keybinds.find(b=>b.combo.toLowerCase()===combo.toLowerCase());
 if(match){e.preventDefault();const s=sounds.find(x=>x.id===match.soundId);if(s)playSound(s);return}
 if(e.ctrlKey||e.altKey||e.metaKey||e.shiftKey)return;
 const n=Number(e.key);if(n>=1&&n<=9){const s=sounds.find(x=>x.id===padAssignments[n-1]);if(s)playSound(s)}
 if(e.key==='0'){const s=sounds.find(x=>x.id===padAssignments[9]);if(s)playSound(s)}
});
document.addEventListener('keyup',e=>{if(captureMode && ['Control','Alt','Shift','Meta'].includes(e.key))$('bindStatus').textContent='Modifier halten, weitere Taste drücken…'});
renderPads();renderLibrary();renderBinds();
</script>
</body></html>
