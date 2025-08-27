# Mini-Piano
<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8"/><meta name="viewport" content="width=device-width,initial-scale=1"/><title>Mini Piano</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
body{margin:0;font-family:system-ui;background:#111;color:#eee}
.wrap{max-width:960px;margin:10px auto;padding:14px;background:#1b1b1b;border-radius:12px}
.piano{height:260px;position:relative;touch-action:none}
.white-keys{display:flex;height:100%}
.white{flex:1;border:1px solid #333;background:#f8f8f8;position:relative}
.white .label{position:absolute;bottom:8px;width:100%;text-align:center;color:#000;font-size:12px}
.black-keys{position:absolute;top:0;left:0;right:0;height:60%;pointer-events:none}
.blk{position:absolute;width:6.6%;height:100%;background:#111;border:1px solid #444;pointer-events:auto}
.white.active{background:#ddd}
.blk.active{background:#333}
.toolbar{display:flex;gap:8px;align-items:center;margin-bottom:10px}
.btn{padding:8px 10px;border-radius:8px;border:0;background:#2a2a2a;color:#fff}
</style>
</head>
<body>
<div class="wrap">
  <h1>Mini Piano 🎹</h1>
  <div class="toolbar">
    <button id="octDown" class="btn">− Oct</button>
    <div>Octave: <b id="octVal">4</b></div>
    <button id="octUp" class="btn">+ Oct</button>
    <button id="wave" class="btn">Wave: <b id="waveVal">sine</b></button>
    <button id="sustain" class="btn">Sustain: <b id="susVal">Off</b></button>
  </div>
  <div id="piano" class="piano" aria-label="Piano"></div>
</div>

<script>
const WHITE_ORDER = ['C','D','E','F','G','A','B'];
const BLACK_OFFSETS = { 'C':0.66, 'D':1.66, 'F':3.66, 'G':4.66, 'A':5.66 };
const SEMI = {'C':0,'C#':1,'D':2,'D#':3,'E':4,'F':5,'F#':6,'G':7,'G#':8,'A':9,'A#':10,'B':11};
let baseOct = 4, minOct=3, maxOct=5;
let pressed = new Map(), sustain=false, waveIndex=0, waveForms=['sine','triangle','square','sawtooth'];
let ctx;

function buildPiano(){
  const piano = document.getElementById('piano'); piano.innerHTML='';
  const whiteWrap=document.createElement('div'); whiteWrap.className='white-keys';
  const octaves=[baseOct, baseOct+1];
  octaves.forEach(oct=> WHITE_ORDER.forEach(n=>{
    const key=document.createElement('div'); key.className='white'; key.dataset.note=n+oct; key.innerHTML=`<div class="label">${n}${oct}</div>`;
    whiteWrap.appendChild(key);
  }));
  piano.appendChild(whiteWrap);
  const blackLayer=document.createElement('div'); blackLayer.className='black-keys';
  const perKey = 100/(WHITE_ORDER.length*octaves.length);
  let rel=0;
  octaves.forEach(oct=>{ WHITE_ORDER.forEach(w=>{ if(BLACK_OFFSETS[w]!==undefined){ const blk=document.createElement('div'); blk.className='blk'; blk.dataset.note=(w+'#')+oct; blk.style.left=`calc(${(rel+0.66)*perKey}% - 3.3%)`; blackLayer.appendChild(blk);} rel++; })});
  piano.appendChild(blackLayer);

  const all = piano.querySelectorAll('.white, .blk');
  all.forEach(k=>{
    k.addEventListener('pointerdown', onKeyDown);
    k.addEventListener('pointerup', onKeyUp);
    k.addEventListener('pointerleave', onKeyUp);
    k.addEventListener('pointerenter', e=>{ if(e.buttons===1) onKeyDown(e);});
  });
}
buildPiano();

function midiToFreq(m){ return 440 * Math.pow(2, (m-69)/12); }
function noteToMidi(note){ const m=note.match(/^([A-G])(#?)(\d)$/); if(!m) return 60; const [ , L, sharp, o ]=m; const name=L+(sharp? '#': ''); const octave=parseInt(o,10); const semitone=SEMI[name]; return 12*(octave+1)+semitone; }
function startNote(noteId){ if(!ctx) ctx=new (window.AudioContext||window.webkitAudioContext)(); if(pressed.has(noteId)) return; const osc=ctx.createOscillator(), gain=ctx.createGain(); osc.type=waveForms[waveIndex]; osc.frequency.value=midiToFreq(noteToMidi(noteId)); gain.gain.value=0.0001; osc.connect(gain).connect(ctx.destination); osc.start(); const now=ctx.currentTime; gain.gain.exponentialRampToValueAtTime(0.4, now+0.02); pressed.set(noteId,{osc,gain}); }
function stopNote(noteId){ const obj=pressed.get(noteId); if(!obj) return; const {osc,gain}=obj; const now=ctx.currentTime; gain.gain.exponentialRampToValueAtTime(0.0001, now+0.12); osc.stop(now+0.14); pressed.delete(noteId); }
function onKeyDown(e){ e.preventDefault(); const el=e.currentTarget; const note=el.dataset.note; el.classList.add('active'); startNote(note); }
function onKeyUp(e){ const el=e.currentTarget; if(!el) return; const note=el.dataset.note; el.classList.remove('active'); if(!sustain) stopNote(note); }
document.getElementById('octDown').onclick=()=>{ if(baseOct>minOct){ baseOct--; document.getElementById('octVal').textContent=baseOct; buildPiano(); } };
document.getElementById('octUp').onclick=()=>{ if(baseOct<maxOct){ baseOct++; document.getElementById('octVal').textContent=baseOct; buildPiano(); } };
document.getElementById('wave').onclick=()=>{ waveIndex=(waveIndex+1)%waveForms.length; document.getElementById('waveVal').textContent=waveForms[waveIndex]; };
document.getElementById('sustain').onclick=()=>{ sustain=!sustain; document.getElementById('susVal').textContent=sustain? 'On':'Off'; };
if(window.Telegram?.WebApp){ try{ Telegram.WebApp.ready(); Telegram.WebApp.expand(); Telegram.WebApp.MainButton.setText('Close'); Telegram.WebApp.MainButton.onClick(()=>Telegram.WebApp.close()); Telegram.WebApp.MainButton.show(); }catch(e){} }
</script>
</body>
</html>