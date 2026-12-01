<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MineGuide IA – Pregúntale lo que quieras sobre Minecraft</title>
<meta name="description" content="Asistente de IA especializado en Minecraft: crafteos, armas, modos de juego, servers y estrategias.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Silkscreen:wght@400;700&family=Nunito+Sans:wght@400;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#1a201d;--panel:#252e29;--panel2:#2f3b34;--line:#46564c;--text:#eef2ec;--muted:#aebdb3;--grass:#6fbf4a;--gd:#3f7a27;--gold:#f2c14e;--dia:#5ee0d2;--bad:#ff8a80}
*{box-sizing:border-box}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--text);font:400 1.05rem/1.65 "Nunito Sans",system-ui,sans-serif;display:flex;flex-direction:column}
.px{font-family:"Silkscreen",monospace;font-weight:700;letter-spacing:.02em}
:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
header{display:flex;align-items:center;justify-content:space-between;gap:1rem;padding:.7rem 1rem;background:var(--panel);border-bottom:4px solid #000}
.logo{font-size:1.15rem;color:var(--grass)}
.logo span{color:var(--gold)}
.new{font:inherit;font-weight:800;font-size:.9rem;padding:.45rem .8rem;background:var(--panel2);color:var(--text);border:2px solid var(--line);cursor:pointer}
.new:hover{border-color:var(--grass)}
#chat{flex:1;overflow-y:auto;scroll-behavior:smooth}
.col{max-width:760px;margin:0 auto;padding:1.25rem 1rem}
.welcome{text-align:center;padding-top:6vh}
.welcome .ico{display:inline-grid;place-items:center;width:64px;height:64px;font-size:2rem;background:var(--gd);border:4px solid #000;box-shadow:inset 0 0 0 3px var(--grass);margin-bottom:1rem}
.welcome h1{font-size:clamp(1.4rem,4.5vw,2.1rem);margin:0 0 .5rem;line-height:1.25}
.welcome p{color:var(--muted);margin:0 auto 1.5rem;max-width:46ch}
.chips{display:grid;grid-template-columns:repeat(2,1fr);gap:.7rem;text-align:left}
.chip{font:inherit;color:var(--text);background:var(--panel);border:3px solid #000;box-shadow:inset 0 0 0 2px var(--line);padding:.8rem .9rem;cursor:pointer;line-height:1.35}
.chip:hover{box-shadow:inset 0 0 0 2px var(--gold)}
.chip small{display:block;color:var(--gold);font-weight:800;margin-bottom:.2rem;font-size:.8rem}
.msg{display:flex;gap:.75rem;margin:0 0 1.1rem}
.msg.user{justify-content:flex-end}
.av{flex:none;width:34px;height:34px;display:grid;place-items:center;background:var(--gd);border:3px solid #000;font-size:1rem}
.bubble{max-width:calc(100% - 50px);padding:.7rem .95rem;border:3px solid #000;word-wrap:break-word;overflow-wrap:anywhere}
.user .bubble{background:var(--gd);box-shadow:inset 0 0 0 2px var(--grass);white-space:pre-wrap}
.bot .bubble{background:var(--panel);box-shadow:inset 0 0 0 2px var(--line)}
.bubble p{margin:0 0 .6rem}.bubble p:last-child,.bubble ul:last-child{margin-bottom:0}
.bubble ul{margin:0 0 .6rem;padding-left:1.3rem}
.bubble code{font-family:"Courier New",monospace;background:#111815;padding:.05rem .35rem;color:var(--dia)}
.err .bubble{box-shadow:inset 0 0 0 2px var(--bad);color:var(--bad)}
.dots span{display:inline-block;width:.5rem;height:.5rem;margin-right:.25rem;background:var(--grass);animation:b 1s infinite}
.dots span:nth-child(2){animation-delay:.15s}.dots span:nth-child(3){animation-delay:.3s}
@keyframes b{0%,80%,100%{opacity:.25}40%{opacity:1}}
footer{background:var(--panel);border-top:4px solid #000;padding:.8rem 1rem .6rem}
.composer{max-width:760px;margin:0 auto;display:flex;gap:.6rem;align-items:flex-end}
textarea{flex:1;resize:none;max-height:150px;padding:.7rem .85rem;font:inherit;background:#111815;color:var(--text);border:2px solid var(--line);line-height:1.4}
.send{font:inherit;font-weight:800;padding:.7rem 1.1rem;background:var(--gd);color:#fff;border:3px solid #000;cursor:pointer}
.send:hover:not(:disabled){background:var(--grass)}
.send:disabled{opacity:.55;cursor:wait}
.note{max-width:760px;margin:.5rem auto 0;text-align:center;color:var(--muted);font-size:.8rem}
@media(max-width:560px){.chips{grid-template-columns:1fr}.welcome{padding-top:2vh}}
@media(prefers-reduced-motion:reduce){#chat{scroll-behavior:auto}.dots span{animation:none}}
</style>
</head>
<body>
<header>
  <div class="logo px">Mine<span>Guide</span> IA</div>
  <button class="new" id="nuevo" type="button">+ Nueva conversación</button>
</header>

<main id="chat" aria-live="polite" aria-label="Conversación">
  <div class="col" id="msgs">
    <div class="welcome" id="welcome">
      <div class="ico" aria-hidden="true">⛏️</div>
      <h1 class="px">¿Qué quieres saber de Minecraft?</h1>
      <p>Pregúntame sobre crafteos, armas, encantamientos, mobs, modos de juego o estrategias. Te respondo en segundos.</p>
      <div class="chips">
        <button class="chip" type="button"><small>CRAFTEOS</small>¿Cómo hago una granja de hierro?</button>
        <button class="chip" type="button"><small>ARMAMENTO</small>¿Cuál es el mejor encantamiento para una espada?</button>
        <button class="chip" type="button"><small>JUEGO</small>¿Qué diferencias hay entre Java y Bedrock?</button>
        <button class="chip" type="button"><small>ESTRATEGIA</small>¿Cómo derroto al Ender Dragon por primera vez?</button>
      </div>
    </div>
  </div>
</main>

<footer>
  <form class="composer" id="form">
    <textarea id="entrada" rows="1" maxlength="1500" placeholder="Escribe tu pregunta sobre Minecraft…" aria-label="Tu pregunta"></textarea>
    <button class="send" id="enviar" type="submit">Enviar</button>
  </form>
  <p class="note">MineGuide IA puede equivocarse. Verifica los datos importantes. No afiliado a Mojang ni Microsoft.</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL = 'https://qdghcadhhnycnnlldcqj.supabase.co';
const SUPABASE_KEY = 'TU_CLAVE_PUBLICA';   // <-- pega aquí tu publishable key (sb_publishable_...)
const db = supabase.createClient(SUPABASE_URL, SUPABASE_KEY);

const chat = document.getElementById('chat'), msgs = document.getElementById('msgs'), welcome = document.getElementById('welcome');
const form = document.getElementById('form'), entrada = document.getElementById('entrada'), enviar = document.getElementById('enviar');
let historial = [], ocupado = false;

// Markdown básico y seguro: primero se escapa el HTML, luego se da formato
function inline(s){ return s.replace(/\*\*(.+?)\*\*/g,'<strong>$1</strong>').replace(/`(.+?)`/g,'<code>$1</code>'); }
function md(t){
  const esc = t.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  let out = '', lista = false;
  for (const l of esc.split('\n')) {
    const li = l.match(/^\s*(?:[-*•]|\d+[.)])\s+(.*)/), h = l.match(/^#{1,4}\s+(.*)/);
    if (li) { if (!lista) { out += '<ul>'; lista = true; } out += '<li>' + inline(li[1]) + '</li>'; continue; }
    if (lista) { out += '</ul>'; lista = false; }
    if (h) out += '<p><strong>' + inline(h[1]) + '</strong></p>';
    else if (l.trim()) out += '<p>' + inline(l) + '</p>';
  }
  return out + (lista ? '</ul>' : '');
}

function burbuja(rol, texto, extra = '') {
  const m = document.createElement('div'); m.className = 'msg ' + (rol === 'user' ? 'user' : 'bot ') + extra;
  if (rol !== 'user') { const a = document.createElement('div'); a.className = 'av'; a.textContent = '⛏️'; a.setAttribute('aria-hidden','true'); m.appendChild(a); }
  const b = document.createElement('div'); b.className = 'bubble';
  if (rol === 'user' || extra) b.textContent = texto; else b.innerHTML = md(texto);
  m.appendChild(b); msgs.appendChild(m); chat.scrollTop = chat.scrollHeight;
  return m;
}
function escribiendo() {
  const m = burbuja('bot', ''); m.querySelector('.bubble').innerHTML = '<span class="dots" aria-label="Escribiendo"><span></span><span></span><span></span></span>';
  return m;
}

async function preguntar(texto) {
  texto = texto.trim();
  if (!texto || ocupado) return;
  ocupado = true; enviar.disabled = true;
  welcome.style.display = 'none';
  historial.push({ role: 'user', content: texto });
  burbuja('user', texto);
  const espera = escribiendo();
  try {
    const { data, error } = await db.functions.invoke('minecraft-chat', { body: { messages: historial } });
    if (error || !data || !data.reply) throw new Error('sin respuesta');
    espera.remove();
    historial.push({ role: 'assistant', content: data.reply });
    burbuja('assistant', data.reply);
  } catch (e) {
    espera.remove();
    historial.pop();
    burbuja('assistant', 'No pude conectarme con la IA. Revisa tu conexión e inténtalo de nuevo.', 'err');
  }
  ocupado = false; enviar.disabled = false; entrada.focus();
}

form.addEventListener('submit', e => { e.preventDefault(); const t = entrada.value; entrada.value = ''; entrada.style.height = 'auto'; preguntar(t); });
entrada.addEventListener('keydown', e => { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); form.requestSubmit(); } });
entrada.addEventListener('input', () => { entrada.style.height = 'auto'; entrada.style.height = entrada.scrollHeight + 'px'; });
document.querySelectorAll('.chip').forEach(c => c.addEventListener('click', () => preguntar(c.lastChild.textContent)));
document.getElementById('nuevo').addEventListener('click', () => {
  if (ocupado) return;
  historial = []; msgs.querySelectorAll('.msg').forEach(m => m.remove()); welcome.style.display = ''; entrada.focus();
});
</script>
</body>
</html>
