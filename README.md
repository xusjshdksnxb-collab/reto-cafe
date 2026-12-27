<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no,viewport-fit=cover"/>
<meta name="mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="default"/>
<meta name="apple-mobile-web-app-title" content="Reto Café"/>
<meta name="theme-color" content="#F5EFE6"/>
<title>Reto Café ☕</title>
<style>
:root{--bg:#F5EFE6;--card:#fff;--coffee:#5C4033;--latte:#C8A27C;--caramel:#D98A4E;--sage:#6B8E6E;--sage-l:#E8F1E8;--danger:#C95B5B;--danger-l:#FBEAEA;--text:#3A2A22;--muted:#8C766A;--border:#E5D9C8}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif}
body{margin:0;padding:0 0 140px;background:var(--bg);color:var(--text);min-height:100vh}
.app{max-width:480px;margin:0 auto;padding:16px}
header{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.brand{display:flex;align-items:center;gap:8px}
.brand h1{font-size:1.25rem;margin:0;color:var(--coffee)}
.h-act{display:flex;gap:6px;align-items:center}
.sync-dot{width:8px;height:8px;border-radius:50%;background:#bbb;display:inline-block}
.sync-dot.ok{background:#4CAF50}
.sync-dot.err{background:#C95B5B}
.chip{background:var(--card);border:1px solid var(--border);color:var(--coffee);padding:6px 10px;border-radius:20px;font-size:.78rem;font-weight:600;cursor:pointer}
.chip.adm{background:var(--coffee);color:#fff;border-color:var(--coffee)}
.card{background:var(--card);border-radius:20px;padding:18px;margin-bottom:14px;box-shadow:0 4px 14px rgba(92,64,51,.06);border:1px solid var(--border)}
.ctitle{font-size:.95rem;font-weight:700;color:var(--coffee);margin:0 0 12px;display:flex;justify-content:space-between;align-items:center}
.msg{border-left:5px solid var(--sage);background:var(--sage-l)}
.msg.recordatorio{border-left-color:var(--caramel);background:#FDF3EA}
.msg.regano{border-left-color:var(--danger);background:var(--danger-l)}
.msg.premio{border-left-color:#D4AF37;background:#FFF9E6}
.msg-m{font-size:.75rem;font-weight:700;text-transform:uppercase;color:var(--muted);margin-bottom:4px}
.msg-t{font-size:.98rem;margin:0;line-height:1.4}
.cup-w{display:flex;flex-direction:column;align-items:center;margin:10px 0 14px}
.cup-box{position:relative;width:130px;height:130px;display:flex;align-items:center;justify-content:center}
.cup-mood{position:absolute;font-size:1.8rem;top:52%;left:46%;transform:translate(-50%,-50%);pointer-events:none;white-space:nowrap}
.badge{margin-top:8px;padding:5px 14px;border-radius:20px;font-size:.82rem;font-weight:700}
.b-ok{background:var(--sage-l);color:var(--sage)}
.b-warn{background:#FDF3EA;color:var(--caramel)}
.b-over{background:var(--danger-l);color:var(--danger)}
.ctrl{display:flex;align-items:center;justify-content:center;gap:24px;margin:12px 0}
.b-cir{width:56px;height:56px;border-radius:50%;border:none;font-size:1.8rem;font-weight:700;cursor:pointer;display:flex;align-items:center;justify-content:center}
.b-cir:active:not(:disabled){transform:scale(.92)}
.b-cir:disabled{opacity:.35;cursor:not-allowed}
.b-min{background:#EFE6DA;color:var(--coffee)}
.b-plu{background:var(--coffee);color:#fff}
.cnt-d{text-align:center;min-width:90px}
.cnt-n{font-size:2.6rem;font-weight:800;line-height:1;color:var(--coffee)}
.cnt-l{font-size:.8rem;color:var(--muted);margin-top:4px;font-weight:600}
.btn{width:100%;padding:13px;border-radius:14px;border:none;background:var(--sage);color:#fff;font-size:.98rem;font-weight:700;cursor:pointer;margin-top:8px}
.btn-d{background:var(--danger)}
.btn-g{background:linear-gradient(135deg,#D4AF37,#F1C40F);color:#3A2A22}
.btn-o{background:transparent;border:1px solid var(--border);color:var(--coffee);padding:6px 12px;border-radius:10px;font-weight:600;font-size:.8rem;cursor:pointer}
.proof-box{background:#F4F8FB;border:1.5px dashed #7FA8C9;border-radius:14px;padding:12px;margin:10px 0;text-align:center}
.proof-box p{margin:0 0 8px;font-size:.82rem;color:#355C7D;font-weight:600}
.proof-ok{background:#E8F5E9;border-color:#6B8E6E}
.proof-ok p{color:#3B6E4C}
.proof-img{max-width:100%;max-height:180px;border-radius:10px;margin-top:8px;border:1px solid var(--border)}
.proof-btn{display:inline-block;background:#355C7D;color:#fff;padding:8px 14px;border-radius:10px;font-size:.82rem;font-weight:700;cursor:pointer}
.wknd-note{background:#FFF8F0;border:1px solid #F0D2B8;border-radius:12px;padding:8px 10px;font-size:.78rem;color:#9C5E2D;text-align:center;margin:8px 0;font-weight:600}

.sleep-box{background:#F6F4FA;border:1px solid #DDD6EC;border-left:5px solid #6E5B9A;border-radius:16px;padding:14px;margin-top:12px}
.sleep-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}
.sleep-btn-wrap{display:flex;flex-direction:column;gap:6px;text-align:center}
.sleep-btn{padding:11px 8px;border-radius:12px;border:none;font-size:.85rem;font-weight:700;cursor:pointer;color:#fff;display:flex;align-items:center;justify-content:center;gap:4px}
.sleep-btn.go{background:#52427A}
.sleep-btn.wake{background:#D98A4E}
.sleep-btn:disabled{opacity:.55;cursor:not-allowed}
.sleep-time-lbl{font-size:.84rem;font-weight:700;color:#52427A;background:#fff;border:1px solid #D5CDE6;border-radius:8px;padding:5px}
.sleep-status{margin-top:10px;padding:8px 10px;border-radius:10px;font-size:.82rem;font-weight:700;text-align:center}
.sl-none{background:#ECE8F5;color:#6E5B9A}
.sl-ok{background:var(--sage-l);color:var(--sage)}
.sl-bad{background:var(--danger-l);color:var(--danger)}
.sl-adm-row{margin-top:8px;text-align:right}

.stamps{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin:12px 0}
.slot{aspect-ratio:1;border-radius:50%;border:2px dashed var(--latte);display:flex;align-items:center;justify-content:center;font-size:.95rem;background:#FAF6F0;color:var(--muted);font-weight:700;line-height:1;text-align:center}
.slot.on{border-style:solid;border-color:var(--sage);background:var(--sage-l);font-size:.72rem;animation:pop .3s ease}
.slot.lost{border-style:solid;border-color:var(--danger);background:var(--danger-l);color:var(--danger);font-size:1.15rem}
.rew{background:#FAF6F0;border-radius:12px;padding:10px 12px;font-size:.88rem;display:flex;justify-content:space-between;align-items:center;margin-top:8px}

.card-fact{background:linear-gradient(135deg,#F0F7F4 0%,#E3F0EA 100%);border:1px solid #C5DDD2;border-left:5px solid #4A8B71;position:relative;overflow:hidden}
.card-fact::after{content:"🧠";position:absolute;right:-6px;bottom:-12px;font-size:4.2rem;opacity:.12;pointer-events:none}
.card-mot{background:linear-gradient(135deg,#FFF8F0 0%,#FCEBDC 100%);border:1px solid #F0D2B8;border-left:5px solid #D98A4E;position:relative;overflow:hidden}
.card-mot::after{content:"✨";position:absolute;right:-4px;bottom:-10px;font-size:4rem;opacity:.16;pointer-events:none}
.pill-fact{background:#4A8B71;color:#fff;font-size:.73rem;font-weight:700;padding:4px 10px;border-radius:20px;display:inline-flex;align-items:center;gap:4px}
.pill-mot{background:#D98A4E;color:#fff;font-size:.73rem;font-weight:700;padding:4px 10px;border-radius:20px;display:inline-flex;align-items:center;gap:4px}
.deco-text{font-size:.93rem;line-height:1.5;margin:4px 0 0;color:var(--text);position:relative;z-index:1;font-weight:500}
.deco-quote{font-style:italic;color:#4E3629}
.btn-mini-fact{background:#fff;border:1px solid #B5D2C5;color:#3B735C;padding:5px 10px;border-radius:12px;font-size:.75rem;font-weight:700;cursor:pointer}
.btn-mini-mot{background:#fff;border:1px solid #E9C3A3;color:#B86B31;padding:5px 10px;border-radius:12px;font-size:.75rem;font-weight:700;cursor:pointer}
.cal-h{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
.cal-g{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;text-align:center}
.dow{font-size:.72rem;font-weight:700;color:var(--muted);padding-bottom:4px}
.day{aspect-ratio:1;border-radius:10px;background:#FAF6F0;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:.82rem;font-weight:600;cursor:pointer;border:1px solid transparent}
.day.emp{background:transparent;cursor:default}
.day.ok{background:var(--sage-l);color:var(--sage);border-color:var(--sage)}
.day.over{background:var(--danger-l);color:var(--danger);border-color:var(--danger)}
.day.tod{border:2px solid var(--coffee)}
.day span{font-size:.58rem;font-weight:700;line-height:1.1}
.stats-g{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px}
.st-box{background:#FAF6F0;border-radius:14px;padding:12px;text-align:center}
.st-v{font-size:1.5rem;font-weight:800;color:var(--coffee)}
.st-l{font-size:.75rem;color:var(--muted);margin-top:2px}
.chart{display:flex;align-items:flex-end;justify-content:space-between;height:130px;padding-top:20px;gap:8px}
.b-col{flex:1;display:flex;flex-direction:column;align-items:center;height:100%;justify-content:flex-end}
.b-fill{width:100%;max-width:28px;border-radius:6px 6px 0 0;background:var(--sage);min-height:4px}
.b-fill.over{background:var(--danger)}
.b-lbl,.b-num{font-size:.7rem}
.b-lbl{color:var(--muted);margin-top:4px}
.b-num{font-weight:700;margin-bottom:2px}
.fg{margin-bottom:12px}
.fg label{display:block;font-size:.82rem;font-weight:700;margin-bottom:5px;color:var(--coffee)}
.fc{width:100%;padding:10px 12px;border-radius:12px;border:1px solid var(--border);font-size:.92rem;background:#FAF6F0;color:var(--text)}
.nav{position:fixed;bottom:48px;left:0;right:0;background:#fff;border-top:1px solid var(--border);display:flex;justify-content:space-around;padding:8px 0 calc(8px + env(safe-area-inset-bottom));z-index:100}
.nb{background:none;border:none;display:flex;flex-direction:column;align-items:center;gap:3px;color:var(--muted);font-size:.72rem;font-weight:600;cursor:pointer}
.nb .ico{font-size:1.3rem}
.nb.act{color:var(--coffee)}
.tab{display:none}.tab.act{display:block}
.mod{position:fixed;inset:0;background:rgba(58,42,34,.55);display:none;align-items:center;justify-content:center;padding:20px;z-index:200}
.mod.open{display:flex}
.mod-b{background:#fff;border-radius:22px;padding:22px;width:100%;max-width:380px;text-align:center;max-height:90vh;overflow-y:auto}
#cf{position:fixed;inset:0;pointer-events:none;z-index:300}
@keyframes shake{0%,100%{transform:translateX(0)}25%{transform:translateX(-8px)}75%{transform:translateX(8px)}}
.shake{animation:shake .4s ease}
@keyframes pop{0%{transform:scale(.6)}70%{transform:scale(1.15)}100%{transform:scale(1)}}
.wolves-win{font-size:2.8rem;display:inline-flex;align-items:center;gap:2px;animation:pop .5s ease}
.big-x{font-size:3.5rem;font-weight:900;color:var(--danger);line-height:1;animation:shake .4s ease}
</style>
</head>
<body>
<canvas id="cf"></canvas>
<div class="app">
  <header>
    <div class="brand"><span style="font-size:1.5rem">☕</span><h1>Reto Café</h1><span id="syncDot" class="sync-dot" title="Estado de sincronización"></span></div>
    <div class="h-act">
      <button type="button" class="chip" id="bInst">📲 Acceso</button>
      <button type="button" class="chip" id="bRole">👤 Él</button>
    </div>
  </header>

  <section id="t-home" class="tab act">
    <div id="mCard" class="card msg">
      <div class="msg-m" id="mMeta">💚 Mensaje motivacional</div>
      <p class="msg-t" id="mText">¡Hoy es un gran día para cuidarte y ganar tu sello!</p>
    </div>

    <div class="card" id="cCard">
      <div class="ctitle">
        <span>Consumo de hoy</span>
        <span id="dLbl" style="font-size:.78rem;color:var(--muted)"></span>
      </div>
      <div class="cup-w">
        <div class="cup-box">
          <svg viewBox="0 0 120 120" width="120" height="120">
            <defs><clipPath id="cc"><path d="M22,30 L92,30 L85,95 C84,104 77,108 68,108 L46,108 C37,108 30,104 29,95 Z"/></clipPath></defs>
            <path d="M88,42 C106,42 106,78 85,78" fill="none" stroke="#C8A27C" stroke-width="8" stroke-linecap="round"/>
            <path d="M22,30 L92,30 L85,95 C84,104 77,108 68,108 L46,108 C37,108 30,104 29,95 Z" fill="#EFE6DA" stroke="#5C4033" stroke-width="4"/>
            <rect id="liq" x="15" y="108" width="90" height="90" fill="#6B8E6E" clip-path="url(#cc)" style="transition:y .35s,fill .35s"/>
            <ellipse cx="57" cy="30" rx="35" ry="6" fill="#E5D9C8" stroke="#5C4033" stroke-width="4"/>
          </svg>
          <div class="cup-mood" id="mood">😊</div>
        </div>
        <div class="badge b-ok" id="bdg">Dentro del límite</div>
      </div>

      <div class="ctrl">
        <button type="button" class="b-cir b-min" id="bMin" title="Solo Admin puede restar">−</button>
        <div class="cnt-d">
          <div class="cnt-n" id="cnt">0</div>
          <div class="cnt-l" id="limL">Límite: 2</div>
        </div>
        <button type="button" class="b-cir b-plu" id="bPlu">+</button>
      </div>

      <div id="wkndNote" class="wknd-note" style="display:none">
        🛌 Fin de semana: máximo 2 cafés para descansar mejor.
      </div>

      <div id="proofBox" class="proof-box" style="display:none">
        <p id="proofText">🏋️ ¿3er café de entrenamiento? Sube foto de prueba (si no, tu límite hoy es 2).</p>
        <label class="proof-btn" for="photoInput" id="proofLbl">📷 Subir foto de prueba</label>
        <input type="file" id="photoInput" accept="image/*" capture="environment" style="display:none"/>
        <div id="proofPreviewWrap" style="display:none">
          <img id="proofImg" class="proof-img" alt="Prueba de entrenamiento"/>
          <div style="margin-top:6px"><button type="button" class="btn-o" id="bClearPhoto" style="font-size:.72rem;padding:4px 8px">Quitar foto</button></div>
        </div>
      </div>

      <div class="sleep-box">
        <div style="font-size:.86rem;font-weight:700;color:#52427A">🌙 Registro de sueño (mínimo 4h 30m)</div>
        <div class="sleep-grid">
          <div class="sleep-btn-wrap">
            <button type="button" class="sleep-btn go" id="bSleepNow">🌙 Me voy a dormir</button>
            <div class="sleep-time-lbl" id="lblSleepStart">— : —</div>
          </div>
          <div class="sleep-btn-wrap">
            <button type="button" class="sleep-btn wake" id="bWakeNow">☀️ Ya desperté</button>
            <div class="sleep-time-lbl" id="lblSleepEnd">— : —</div>
          </div>
        </div>
        <div id="sleepStatus" class="sleep-status sl-none">Toca el botón al irte a dormir y al despertar.</div>
        <div class="sl-adm-row" id="slAdmRow" style="display:none">
          <button type="button" class="btn-o" id="bResetSleep" style="font-size:.72rem;padding:4px 8px">↺ Resetear horas (Admin)</button>
        </div>
      </div>

      <button type="button" class="btn" id="bClose" style="margin-top:12px">✅ Cerrar día y evaluar</button>
    </div>

    <div class="card">
      <div class="ctitle"><span>Tarjeta de Sellos</span><span id="stLbl" style="color:var(--sage)">0 / 7</span></div>
      <div class="stamps" id="stGrid"></div>
      <div class="rew"><span>🎁 <strong>Premio:</strong> <span id="rewL">Cita + postre gratis</span></span><span id="rewI">🔒</span></div>
      <button type="button" class="btn btn-g" id="bClaim" style="display:none;margin-top:10px">🎉 ¡Canjear premio y reiniciar!</button>
    </div>

    <div class="card card-fact">
      <div class="ctitle" style="margin-bottom:8px">
        <span class="pill-fact">🌿 ¿Sabías que...?</span>
        <button type="button" class="btn-mini-fact" id="bNextFact">Otro dato ↻</button>
      </div>
      <p class="deco-text" id="factTxt"></p>
    </div>

    <div class="card card-mot">
      <div class="ctitle" style="margin-bottom:8px">
        <span class="pill-mot">💖 Frase del día</span>
        <button type="button" class="btn-mini-mot" id="bNextMot">Otra frase ↻</button>
      </div>
      <p class="deco-text deco-quote" id="motTxt"></p>
    </div>
  </section>

  <section id="t-calendar" class="tab">
    <div class="card">
      <div class="cal-h">
        <button type="button" class="btn-o" id="bPM">◀</button>
        <strong id="calT" style="color:var(--coffee)"></strong>
        <button type="button" class="btn-o" id="bNM">▶</button>
      </div>
      <div class="cal-g"><div class="dow">L</div><div class="dow">M</div><div class="dow">M</div><div class="dow">J</div><div class="dow">V</div><div class="dow">S</div><div class="dow">D</div></div>
      <div class="cal-g" id="calG"></div>
      <p style="font-size:.78rem;color:var(--muted);margin:12px 0 0;text-align:center">Toca un día para ver detalle, sueño y foto. (Solo Admin puede editar).</p>
    </div>
  </section>

  <section id="t-stats" class="tab">
    <div class="card">
      <div class="ctitle"><span>Resumen Histórico</span></div>
      <div class="stats-g">
        <div class="st-box"><div class="st-v" id="sOk" style="color:var(--sage)">0</div><div class="st-l">Días cumplidos</div></div>
        <div class="st-box"><div class="st-v" id="sOv" style="color:var(--danger)">0</div><div class="st-l">Días perdidos</div></div>
        <div class="st-box"><div class="st-v" id="sSt">0</div><div class="st-l">Racha actual</div></div>
        <div class="st-box"><div class="st-v" id="sRw">0</div><div class="st-l">Premios canjeados</div></div>
      </div>
      <div class="st-box"><div class="st-v" id="sAv">0.0</div><div class="st-l">Promedio cafés/día</div></div>
    </div>
    <div class="card"><div class="ctitle"><span>Últimos 7 días</span></div><div class="chart" id="sCh"></div></div>
  </section>

  <section id="t-settings" class="tab">
    <div id="setLock" class="card" style="text-align:center">
      <p style="font-size:2rem;margin:0 0 8px">🔒</p>
      <h3 style="margin:0 0 6px;color:var(--coffee)">Solo para Admin (Pareja)</h3>
      <p style="font-size:.88rem;color:var(--muted);margin:0 0 14px">Ingresa el PIN para editar el premio, sellos, calendario o enviar mensajes.</p>
      <button type="button" class="btn" id="bUnl">Desbloquear modo Admin</button>
    </div>
    <div id="setAdm" style="display:none">
      <div class="card">
        <div class="ctitle"><span>Enviar mensaje a tu pareja</span></div>
        <div class="fg"><label>Tono</label><select id="iTone" class="fc"><option value="motivacional">💚 Motivacional</option><option value="recordatorio">☕ Recordatorio</option><option value="regano">😠 Regaño cariñoso</option><option value="premio">🎁 Premio</option></select></div>
        <div class="fg"><label>Mensaje</label><textarea id="iMsg" rows="2" class="fc" placeholder="Escribe algo lindo..."></textarea></div>
        <button type="button" class="btn" id="bSend">Enviar mensaje</button>
      </div>
      <div class="card">
        <div class="ctitle"><span>Reglas del Reto</span></div>
        <div class="fg"><label>Límite semana (L-V con foto de entreno)</label><input type="number" id="iLimW" min="1" max="15" class="fc"/></div>
        <div class="fg"><label>Límite fin de semana (S-D)</label><input type="number" id="iLimF" min="0" max="15" class="fc"/></div>
        <div class="fg"><label>Premio</label><input type="text" id="iRew" class="fc"/></div>
        <div class="fg"><label>Sellos actuales (0-7)</label><input type="number" id="iStm" min="0" max="7" class="fc"/></div>
        <div class="fg"><label>PIN de Admin</label><input type="password" id="iPin" class="fc" placeholder="Nuevo PIN"/></div>
        <button type="button" class="btn" id="bSave">Guardar cambios</button>
      </div>
      <button type="button" class="btn-o" id="bExit" style="width:100%;padding:12px">Salir de modo Admin</button>
    </div>
  </section>
</div>

<nav class="nav">
  <button type="button" class="nb act" data-t="home"><span class="ico">☕</span><span>Inicio</span></button>
  <button type="button" class="nb" data-t="calendar"><span class="ico">📅</span><span>Calendario</span></button>
  <button type="button" class="nb" data-t="stats"><span class="ico">📊</span><span>Stats</span></button>
  <button type="button" class="nb" data-t="settings"><span class="ico">⚙️</span><span>Ajustes</span></button>
</nav>

<div class="mod" id="mClose"><div class="mod-b"><div id="cdEm" style="margin-bottom:10px"></div><h3 id="cdTi" style="margin:0 0 8px;color:var(--coffee)"></h3><p id="cdDe" style="font-size:.92rem;color:var(--muted);margin:0 0 18px"></p><button type="button" class="btn" id="bConfC">Guardar registro de hoy</button><button type="button" class="btn-o" id="bCancC" style="width:100%;margin-top:8px">Cancelar</button></div></div>

<div class="mod" id="mPin"><div class="mod-b"><h3 style="margin:0 0 8px;color:var(--coffee)">🔐 Modo Admin</h3><p style="font-size:.86rem;color:var(--muted);margin:0 0 14px">Ingresa la clave para continuar</p><input type="password" id="pIn" class="fc" style="text-align:center;font-size:1.3rem;letter-spacing:4px" placeholder="••••"/><button type="button" class="btn" id="bVerP" style="margin-top:12px">Entrar</button><button type="button" class="btn-o" id="bCanP" style="width:100%;margin-top:8px">Cancelar</button></div></div>

<div class="mod" id="mDet">
  <div class="mod-b">
    <h3 id="dtTi" style="margin:0 0 8px;color:var(--coffee)"></h3>
    <p id="dtDe" style="font-size:.92rem;color:var(--muted);margin:0 0 10px;line-height:1.45"></p>
    <img id="dtImg" class="proof-img" style="display:none;margin:0 auto 12px" alt="Foto prueba"/>
    <div id="dtEd" style="display:none;text-align:left;margin-bottom:12px">
      <label style="font-size:.8rem;font-weight:700">Editar cafés (Solo Admin):</label>
      <input type="number" id="dtCnt" min="0" max="20" class="fc" style="margin-top:4px"/>
      <button type="button" class="btn" id="bSavD" style="margin-top:8px">Guardar</button>
      <button type="button" class="btn btn-d" id="bDelD" style="margin-top:6px">Borrar</button>
    </div>
    <button type="button" class="btn-o" id="bCloD" style="width:100%">Cerrar</button>
  </div>
</div>

<div class="mod" id="mInst"><div class="mod-b" style="text-align:left"><h3 style="margin:0 0 10px;color:var(--coffee);text-align:center">📲 Agregar a pantalla de inicio</h3><p style="font-size:.85rem;margin:0 0 8px"><strong>Android (Chrome):</strong> 3 puntos (⋮) &gt; <em>Agregar a la pantalla principal</em>.</p><p style="font-size:.85rem;margin:0 0 14px"><strong>iPhone (Safari):</strong> <em>Compartir</em> &gt; <em>Agregar a pantalla de inicio</em>.</p><button type="button" class="btn" id="bCloI">¡Entendido!</button></div></div>

<script>
document.addEventListener('DOMContentLoaded',()=>{
const DB_URL = 'https://reto-cafe-default-rtdb.firebaseio.com';
const K='reto_cafe_v14';
const MIN_SLEEP_MINS = 270;

const FACTS=[
  'El exceso de cafeína altera el sueño profundo incluso si tomas el último café 6 horas antes de dormir.',
  'Demasiado café eleva el cortisol (hormona del estrés) y puede aumentar la ansiedad o irritabilidad.',
  'Reducir el café gradualmente mejora tu hidratación diaria, tu piel y tu descanso nocturno.',
  'El café en exceso puede generar acidez estomacal y disminuir la absorción de hierro en las comidas.',
  'La vida media de la cafeína es de unas 5 a 6 horas: la mitad sigue en tu cuerpo mucho después de tomarla.',
  'Dormir bien sin exceso de cafeína mejora la memoria, la concentración y el estado de ánimo al día siguiente.',
  'Tomar un vaso de agua antes de cada café ayuda a reducir la deshidratación y el dolor de cabeza por abstinencia.',
  'La cafeína bloquea los receptores de adenosina, que son los que le avisan a tu cerebro que ya necesita descansar.',
  'Cuando consumes menos café, tu cuerpo vuelve a producir energía de forma más estable sin tantos bajones.',
  'Un consumo moderado de café puede proteger la salud cardiovascular, pero pasarse del límite eleva la frecuencia cardíaca.',
  'Evitar el café en ayunas disminuye la irritación gástrica y evita picos bruscos de ansiedad por la mañana.',
  'La falta de sueño acumulada hace que el cerebro pida más cafeína, creando un círculo difícil de romper.',
  'Cambiar el tercer café del día por agua fría, té sin teína o una fruta fresca te despierta sin afectar tu noche.',
  'Dormir al menos 6 a 8 horas seguidas ayuda a que los músculos se recuperen mejor después de entrenar.',
  'Demasiada cafeína puede provocar pequeños temblores en las manos y sensación de agotamiento nervioso.',
  'Reducir una taza al día ya empieza a normalizar tu ciclo natural de sueño en pocos días.'
];
const MOTS=[
  '“Cada taza que decides no tomar hoy es un voto a favor de tu energía natural.”',
  '“Tú controlas el hábito y no al revés. ¡Un sello verde a la vez!”',
  '“Lo estás haciendo increíble, tu cuerpo y tu descanso te lo agradecen hoy.”',
  '“Un paso pequeño cada día suma grandes logros. ¡Sigue así, tú puedes!”',
  '“Dormir bien también es cuidarte y demostrar amor propio. ¡Hoy ganas tú!”',
  '“No se trata de ser perfecto, se trata de avanzar un poquito más cada día.”',
  '“Tu salud vale mucho más que un café extra. ¡Orgullosa de tu esfuerzo!”',
  '“Qué bonito verte cumplir tus metas, incluso en los días más pesados.”',
  '“La constancia le gana al cansancio: hoy estás construyendo un hábito genial.”',
  '“Respira hondo, toma agua y sigue firme: ya estás más cerca de tu premio.”',
  '“Cada lobito ganado es una prueba de que sí puedes lograr lo que te propones.”',
  '“Descansar a tiempo es el mejor combustible para rendir mañana.”',
  '“Incluso si un día cuesta más, volver a intentarlo hoy ya es una victoria.”',
  '“Eres mucho más fuerte que un antojo de café. ¡Vamos por ese sello!”',
  '“Cuidarte hoy es regalarnos más energía y mejores momentos juntos.”',
  '“Un día cumplido hoy es una preocupación menos para tu descanso de esta noche.”'
];
const today=()=>{const d=new Date();return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`};
const nowHHMM=()=>{const d=new Date();return `${String(d.getHours()).padStart(2,'0')}:${String(d.getMinutes()).padStart(2,'0')}`};
const isWeekend=(dateStr)=>{const p=dateStr.split('-');const day=new Date(+p[0],+p[1]-1,+p[2]).getDay();return day===0||day===6};

function calcSleepMinutes(start, end){
  if(!start || !end) return null;
  const [sh, sm] = start.split(':').map(Number);
  const [eh, em] = end.split(':').map(Number);
  let startM = sh * 60 + sm;
  let endM = eh * 60 + em;
  if(endM <= startM) endM += 1440;
  return endM - startM;
}
function formatMins(m){
  if(m === null || isNaN(m)) return '';
  const h = Math.floor(m / 60), min = m % 60;
  return `${h}h ${String(min).padStart(2,'0')}m`;
}

const DEF={limitWeek:3,limitWeekend:2,reward:'Cita + postre gratis',pin:'1315',stamps:0,rewardsClaimed:0,todayCount:0,todayPhoto:null,todaySleepStart:'',todaySleepEnd:'',pendingSleepStart:'',lastDate:today(),history:{},partnerMsg:{tone:'motivacional',text:'¡Hoy es un gran día para cuidarte y ganar tu sello!'}};
let s=DEF;try{const r=localStorage.getItem(K);if(r)s=Object.assign({},DEF,JSON.parse(r))}catch{}
let adm=false,cDate=new Date(),fi=Math.floor(Math.random()*FACTS.length),mi=Math.floor(Math.random()*MOTS.length),selD=null;
let isSaving=false, lastLocalEdit=0;
const $=id=>document.getElementById(id);
const om=id=>$(id).classList.add('open'),cm=id=>$(id).classList.remove('open');

function syncStampsFromHistory(){
  const entries = Object.values(s.history || {});
  const okCount = entries.filter(v => v && v.ok).length;
  s.stamps = Math.min(7, okCount);
}

function dbEndpoint(){
  if(!DB_URL||DB_URL.includes('PEGA_AQUI')) return null;
  return DB_URL.replace(/\/+$/,'')+'/reto_cafe.json';
}
function setDot(status){
  const d=$('syncDot');d.className='sync-dot '+(status||'');
}
async function sv(){
  lastLocalEdit = Date.now();
  isSaving = true;
  try{localStorage.setItem(K,JSON.stringify(s))}catch{}
  const url=dbEndpoint();if(!url){isSaving=false;return;}
  try{
    const res=await fetch(url,{method:'PUT',headers:{'Content-Type':'application/json'},body:JSON.stringify(s)});
    setDot(res.ok?'ok':'err');
  }catch{setDot('err')}
  finally{isSaving=false;lastLocalEdit=Date.now();}
}
async function syncFromCloud(){
  const url=dbEndpoint();if(!url) return;
  if(isSaving || (Date.now()-lastLocalEdit<6000)) return;
  const reqTime = Date.now();
  try{
    const res=await fetch(url+'?t='+reqTime);
    if(!res.ok){setDot('err');return}
    const data=await res.json();
    if(isSaving || lastLocalEdit >= reqTime) return;
    setDot('ok');
    if(data&&typeof data==='object'){
      const t = today();
      if(s.lastDate === t && data.lastDate === t){
        if((s.todayCount > 0 && !data.todayCount) || (s.pendingSleepStart && !data.pendingSleepStart) || (s.todaySleepStart && !data.todaySleepStart) || (s.todaySleepEnd && !data.todaySleepEnd)){
          sv();
          return;
        }
      }
      s=Object.assign({},DEF,data);
      if(!s.history)s.history={};
      syncStampsFromHistory();
      try{localStorage.setItem(K,JSON.stringify(s))}catch{}
      rAll();
      if($('t-calendar').classList.contains('act'))rCal();
      if($('t-stats').classList.contains('act'))rSt();
    }
  }catch{setDot('err')}
}

function effectiveLimit(dateStr,hasPhoto){
  if(isWeekend(dateStr)) return s.limitWeekend;
  return hasPhoto ? s.limitWeek : Math.min(2,s.limitWeek);
}

function tab(n){
  document.querySelectorAll('.tab').forEach(e=>e.classList.remove('act'));
  $('t-'+n).classList.add('act');
  document.querySelectorAll('.nb').forEach(b=>b.classList.toggle('act',b.dataset.t===n));
  if(n==='calendar')rCal();if(n==='stats')rSt();if(n==='settings')rSet();
}

function rAll(){
  const t=today();
  if(s.lastDate!==t){
    if(s.todayCount > 0 && !s.history[s.lastDate]){
      const oldLim = effectiveLimit(s.lastDate, !!s.todayPhoto);
      s.history[s.lastDate] = {
        count: s.todayCount,
        limit: oldLim,
        ok: s.todayCount <= oldLim,
        photo: s.todayPhoto || null,
        sleepStart: s.todaySleepStart || '',
        sleepEnd: s.todaySleepEnd || '',
        sleepMins: calcSleepMinutes(s.todaySleepStart, s.todaySleepEnd)
      };
    }
    s.lastDate=t;
    const h=s.history[t];
    s.todayCount=h?h.count:0;
    s.todayPhoto=h?h.photo:null;
    if(s.pendingSleepStart){
      s.todaySleepStart = s.pendingSleepStart;
      s.todaySleepEnd = '';
    } else {
      s.todaySleepStart = h?(h.sleepStart||''):'';
      s.todaySleepEnd = h?(h.sleepEnd||''):'';
    }
    sv();
  }
  syncStampsFromHistory();

  const wknd=isWeekend(t);
  const lim=effectiveLimit(t,!!s.todayPhoto);

  $('dLbl').textContent=t+(wknd?' (Fin de sem)':' (Semana)');
  $('cnt').textContent=s.todayCount;
  $('limL').textContent=wknd?`Límite fin de sem: ${lim}`:(s.todayPhoto?`Límite: ${lim} (con foto)`:`Límite: ${lim} (3º con foto)`);
  $('bMin').disabled = !adm || s.todayCount === 0;

  $('wkndNote').style.display=wknd?'block':'none';
  $('proofBox').style.display=wknd?'none':'block';
  if(!wknd){
    if(s.todayPhoto){
      $('proofBox').className='proof-box proof-ok';
      $('proofText').textContent='✅ ¡Foto subida! 3er café de entrenamiento desbloqueado.';
      $('proofLbl').textContent='📷 Cambiar foto';
      $('proofPreviewWrap').style.display='block';
      $('proofImg').src=s.todayPhoto;
    }else{
      $('proofBox').className='proof-box';
      $('proofText').textContent='🏋️ ¿3er café de entrenamiento? Sube foto de prueba (si no, tu límite hoy es 2).';
      $('proofLbl').textContent='📷 Subir foto de prueba';
      $('proofPreviewWrap').style.display='none';
    }
  }

  const hasStart = !!(s.todaySleepStart || s.pendingSleepStart);
  const hasEnd = !!s.todaySleepEnd;
  $('lblSleepStart').textContent = hasStart ? `🔒 ${s.pendingSleepStart || s.todaySleepStart}` : '— : —';
  $('lblSleepEnd').textContent = hasEnd ? `🔒 ${s.todaySleepEnd}` : '— : —';
  $('bSleepNow').disabled = !!s.pendingSleepStart;
  $('bWakeNow').disabled = !hasStart || hasEnd;
  $('slAdmRow').style.display = adm ? 'block' : 'none';

  const slMins = calcSleepMinutes(s.todaySleepStart || s.pendingSleepStart, s.todaySleepEnd);
  const sleepBad = (slMins !== null && slMins < MIN_SLEEP_MINS);
  const slEl = $('sleepStatus');
  if(!hasStart && !hasEnd){
    slEl.className='sleep-status sl-none';
    slEl.textContent='Toca "Me voy a dormir" cuando te acuestes.';
  }else if(hasStart && !hasEnd){
    slEl.className='sleep-status sl-none';
    slEl.textContent=`🌙 Dormiste a las ${s.pendingSleepStart || s.todaySleepStart}. Mañana toca "Ya desperté".`;
  }else if(sleepBad){
    slEl.className='sleep-status sl-bad';
    slEl.textContent=`✖ Dormiste ${formatMins(slMins)} (< 4h 30m): pierdes el sello hoy.`;
  }else if(slMins !== null){
    slEl.className='sleep-status sl-ok';
    slEl.textContent=`🐺❤️🐺 Dormiste ${formatMins(slMins)}: descanso cumplido.`;
  }else{
    slEl.className='sleep-status sl-none';
    slEl.textContent=`☀️ Despertaste a las ${s.todaySleepEnd}. Falta la hora de dormir.`;
  }

  const pct=lim>0?Math.min(1,s.todayCount/lim):(s.todayCount>0?1:0);
  $('liq').setAttribute('y',108-(pct*75));
  if(s.todayCount>lim || sleepBad){
    $('liq').setAttribute('fill','#C95B5B');
    $('mood').textContent='✖';
    $('mood').style.color='#C95B5B';
    $('mood').style.fontSize='1.8rem';
    $('bdg').className='badge b-over';
    if(sleepBad && s.todayCount<=lim) $('bdg').textContent='✖ Pierdes el sello por poco sueño';
    else if(!wknd&&s.todayCount===3&&!s.todayPhoto) $('bdg').textContent='✖ ¡Falta foto de entreno!';
    else $('bdg').textContent='✖ ¡Te pasaste del límite!';
  }else if(s.todayCount===lim){
    $('liq').setAttribute('fill','#D98A4E');
    $('mood').textContent='😐';
    $('mood').style.color='#3A2A22';
    $('mood').style.fontSize='1.8rem';
    $('bdg').className='badge b-warn';
    $('bdg').textContent='¡En el límite exacto!';
  }else{
    $('liq').setAttribute('fill','#6B8E6E');
    $('mood').textContent='😊';
    $('mood').style.color='#3A2A22';
    $('mood').style.fontSize='1.8rem';
    $('bdg').className='badge b-ok';
    $('bdg').textContent='Dentro del límite';
  }

  const tl={motivacional:'💚 Mensaje motivacional',recordatorio:'☕ Recordatorio',regano:'😠 Regaño cariñoso',premio:'🎁 Premio'};
  $('mCard').className='card msg '+(s.partnerMsg.tone||'motivacional');
  $('mMeta').textContent=tl[s.partnerMsg.tone]||'💚 Mensaje';
  $('mText').textContent=s.partnerMsg.text||'';

  $('stLbl').textContent=`${s.stamps} / 7`;$('rewL').textContent=s.reward;
  $('stGrid').innerHTML='';
  const todayHist = s.history[t];
  const failNow = (s.todayCount>lim || sleepBad);
  for(let i=1;i<=7;i++){
    const d=document.createElement('div');
    if(i<=s.stamps){
      if(i===s.stamps && todayHist && todayHist.ok && failNow){
        d.className='slot lost';
        d.textContent='✖';
      }else{
        d.className='slot on';
        d.textContent='🐺❤️🐺';
      }
    }else if(i===s.stamps+1 && ((todayHist && !todayHist.ok) || failNow)){
      d.className='slot lost';
      d.textContent='✖';
    }else{
      d.className='slot';
      d.textContent=i;
    }
    $('stGrid').appendChild(d);
  }

  $('rewI').textContent=s.stamps>=7?'🔓':'🔒';
  $('bClaim').style.display=s.stamps>=7?'block':'none';
  $('bRole').textContent=adm?'👑 Admin':'👤 Él';$('bRole').classList.toggle('adm',adm);
  $('factTxt').textContent=FACTS[fi];
  $('motTxt').textContent=MOTS[mi];
}

function chg(d){
  if(d < 0 && !adm){
    alert('Solo Admin (tu pareja) puede restar un café.');
    return;
  }
  if(d > 0 && !adm){
    if(!confirm(`¿Confirmas que sumas el café #${s.todayCount + 1}?`)) return;
  }
  lastLocalEdit = Date.now();
  s.todayCount=Math.max(0,s.todayCount+d);
  const lim=effectiveLimit(today(),!!s.todayPhoto);
  if(s.todayCount>lim&&d>0){const c=$('cCard');c.classList.remove('shake');void c.offsetWidth;c.classList.add('shake');if(navigator.vibrate)navigator.vibrate([100,50,100])}
  sv();rAll();
}

$('bSleepNow').onclick=()=>{
  if(s.pendingSleepStart) return;
  const h=nowHHMM();
  if(confirm(`¿Confirmas que te vas a dormir ahora (${h})?\nEsta hora quedará guardada hasta que despiertes.`)){
    s.pendingSleepStart=h;
    s.todaySleepStart=h;
    s.todaySleepEnd='';
    sv();rAll();
  }
};
$('bWakeNow').onclick=()=>{
  if(!s.pendingSleepStart && !s.todaySleepStart){
    alert('Primero presiona "Me voy a dormir" cuando te acuestes.');
    return;
  }
  const h=nowHHMM();
  if(confirm(`¿Confirmas que ya despertaste ahora (${h})?\nSe calcularán tus horas de sueño.`)){
    s.todaySleepEnd=h;
    s.pendingSleepStart='';
    sv();rAll();
  }
};
$('bResetSleep').onclick=()=>{
  if(!adm) return;
  if(confirm('¿Borrar las horas de sueño de hoy para volver a marcarlas?')){
    s.pendingSleepStart='';
    s.todaySleepStart='';
    s.todaySleepEnd='';
    sv();rAll();
  }
};

$('photoInput').onchange=(e)=>{
  const file=e.target.files[0];if(!file)return;
  const reader=new FileReader();
  reader.onload=(ev)=>{
    const img=new Image();
    img.onload=()=>{
      const cv=document.createElement('canvas');const max=500;
      let w=img.width,h=img.height;if(w>max){h=Math.round(h*max/w);w=max}
      cv.width=w;cv.height=h;cv.getContext('2d').drawImage(img,0,0,w,h);
      s.todayPhoto=cv.toDataURL('image/jpeg',0.65);
      sv();rAll();
    };
    img.src=ev.target.result;
  };
  reader.readAsDataURL(file);
};
$('bClearPhoto').onclick=()=>{s.todayPhoto=null;$('photoInput').value='';sv();rAll()};

function rCal(){
  const y=cDate.getFullYear(),m=cDate.getMonth(),ms=['Enero','Febrero','Marzo','Abril','Mayo','Junio','Julio','Agosto','Septiembre','Octubre','Noviembre','Diciembre'];
  $('calT').textContent=`${ms[m]} ${y}`;$('calG').innerHTML='';
  const off=(new Date(y,m,1).getDay()+6)%7,dim=new Date(y,m+1,0).getDate(),t=today();
  for(let i=0;i<off;i++){const e=document.createElement('div');e.className='day emp';$('calG').appendChild(e)}
  for(let d=1;d<=dim;d++){
    const ds=`${y}-${String(m+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`,r=s.history[ds],c=document.createElement('div');
    c.className='day'+(ds===t?' tod':'')+(r?(r.ok?' ok':' over'):'');
    c.innerHTML=`${d}${r?`<span>${r.ok?'🐺❤️🐺':'✖'}${r.photo?'📷':''}</span>`:''}`;
    c.onclick=()=>{
      selD=ds;$('dtTi').textContent='📅 '+ds;
      if(r){
        const slTxt = r.sleepMins!=null ? ` • Sueño: ${formatMins(r.sleepMins)} (${r.sleepStart}–${r.sleepEnd})` : '';
        $('dtDe').textContent=`Cafés: ${r.count} (límite: ${r.limit})${slTxt}. ${r.ok?'🐺❤️🐺 Sello ganado':'✖ Sello perdido'}.`;
      }else{
        $('dtDe').textContent='Sin registro.';
      }
      if(r&&r.photo){$('dtImg').src=r.photo;$('dtImg').style.display='block'}else{$('dtImg').style.display='none'}
      $('dtEd').style.display=adm?'block':'none';
      $('dtCnt').value=r?r.count:0;
      om('mDet');
    };
    $('calG').appendChild(c);
  }
}

function rSt(){
  const en=Object.entries(s.history).sort((a,b)=>a[0].localeCompare(b[0]));
  let ok=0,ov=0,tot=0;en.forEach(([,v])=>{if(v.ok)ok++;else ov++;tot+=v.count});
  let stk=0;for(let i=en.length-1;i>=0;i--)if(en[i][1].ok)stk++;else break;
  $('sOk').textContent=ok;$('sOv').textContent=ov;$('sSt').textContent=stk;$('sRw').textContent=s.rewardsClaimed;$('sAv').textContent=en.length?(tot/en.length).toFixed(1):'0.0';
  $('sCh').innerHTML='';const mx=Math.max(s.limitWeek+1,...en.slice(-7).map(([,v])=>v.count),1);
  for(let i=6;i>=0;i--){
    const d=new Date();d.setDate(d.getDate()-i);
    const ds=`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`,r=s.history[ds],v=r?r.count:0;
    const col=document.createElement('div');col.className='b-col';
    col.innerHTML=`<div class="b-num">${r?v:'-'}</div><div class="b-fill ${r&&!r.ok?'over':''}" style="height:${r?Math.max(6,Math.round(v/mx*85)):4}%"></div><div class="b-lbl">${d.getDate()}/${d.getMonth()+1}</div>`;
    $('sCh').appendChild(col);
  }
}

function rSet(){
  $('setLock').style.display=adm?'none':'block';$('setAdm').style.display=adm?'block':'none';
  if(adm){$('iLimW').value=s.limitWeek;$('iLimF').value=s.limitWeekend;$('iRew').value=s.reward;$('iStm').value=s.stamps;$('iPin').value=s.pin}
}

function conf(){
  const cv=$('cf'),x=cv.getContext('2d');cv.width=innerWidth;cv.height=innerHeight;
  const p=Array.from({length:60},()=>({x:Math.random()*cv.width,y:-10,r:Math.random()*6+4,d:Math.random()*4+2,c:['#6B8E6E','#D98A4E','#F1C40F','#E91E63','#5C4033'][Math.floor(Math.random()*5)]}));
  let fr=0;(function dr(){x.clearRect(0,0,cv.width,cv.height);p.forEach(a=>{x.fillStyle=a.c;x.fillRect(a.x,a.y,a.r,a.r);a.y+=a.d});if(++fr<90)requestAnimationFrame(dr);else x.clearRect(0,0,cv.width,cv.height)})();
}

$('bPlu').onclick=()=>chg(1);$('bMin').onclick=()=>chg(-1);
$('bClose').onclick=()=>{
  const slMins=calcSleepMinutes(s.todaySleepStart, s.todaySleepEnd);
  if(slMins === null){
    alert('Primero registra ambas horas de sueño con los botones "Me voy a dormir" y "Ya desperté".');
    return;
  }
  const lim=effectiveLimit(today(),!!s.todayPhoto);
  const coffeeOk=s.todayCount<=lim;
  const sleepOk=slMins>=MIN_SLEEP_MINS;
  const ok=coffeeOk && sleepOk;
  if(ok){
    $('cdEm').innerHTML='<div class="wolves-win">🐺❤️🐺</div>';
    $('cdTi').textContent='¡Meta cumplida hoy!';
  }else{
    $('cdEm').innerHTML='<div class="big-x">✖</div>';
    $('cdTi').textContent=!sleepOk?'¡Dormiste menos de 4h 30m!':'¡Ups! Te pasaste de café';
  }
  let msg=`Cafés: ${s.todayCount} de ${lim}. Sueño: ${formatMins(slMins)}. `;
  if(ok) msg+='¿Guardar y ganar tu sello de lobos enamorados?';
  else if(!sleepOk) msg+='Por dormir menos de 4h 30m pierdes el sello automáticamente.';
  else msg+='Te pasaste del límite de café. Se registrará con una X.';
  $('cdDe').textContent=msg;
  om('mClose');
};
$('bConfC').onclick=()=>{
  const t=today(),lim=effectiveLimit(t,!!s.todayPhoto);
  const slMins=calcSleepMinutes(s.todaySleepStart, s.todaySleepEnd);
  const ok=(s.todayCount<=lim) && (slMins!==null && slMins>=MIN_SLEEP_MINS);
  s.history[t]={count:s.todayCount,limit:lim,ok,photo:s.todayPhoto||null,sleepStart:s.todaySleepStart,sleepEnd:s.todaySleepEnd,sleepMins:slMins};
  syncStampsFromHistory();
  if(ok) conf();
  sv();cm('mClose');rAll();
};
$('bCancC').onclick=()=>cm('mClose');
$('bClaim').onclick=()=>{if(!adm){alert('Pídele a tu pareja (Admin) que canjee el premio.');return}s.rewardsClaimed++;s.history={};s.stamps=0;conf();sv();rAll()};
$('bNextFact').onclick=()=>{fi=(fi+1)%FACTS.length;$('factTxt').textContent=FACTS[fi]};
$('bNextMot').onclick=()=>{mi=(mi+1)%MOTS.length;$('motTxt').textContent=MOTS[mi]};
$('bPM').onclick=()=>{cDate.setMonth(cDate.getMonth()-1);rCal()};$('bNM').onclick=()=>{cDate.setMonth(cDate.getMonth()+1);rCal()};
$('bInst').onclick=()=>om('mInst');$('bCloI').onclick=()=>cm('mInst');
$('bRole').onclick=()=>{if(adm)tab('settings');else{$('pIn').value='';om('mPin')}};
$('bUnl').onclick=()=>{$('pIn').value='';om('mPin')};$('bCanP').onclick=()=>cm('mPin');
$('bVerP').onclick=()=>{if($('pIn').value===s.pin){adm=true;cm('mPin');rAll();rSet()}else alert('PIN incorrecto.')};
$('bExit').onclick=()=>{adm=false;rAll();rSet()};
$('bSend').onclick=()=>{const x=$('iMsg').value.trim();if(!x)return;s.partnerMsg={tone:$('iTone').value,text:x};$('iMsg').value='';sv();rAll();alert('Mensaje enviado.')};
$('bSave').onclick=()=>{
  s.limitWeek=Math.max(1,parseInt($('iLimW').value||'3',10));
  s.limitWeekend=Math.max(0,parseInt($('iLimF').value||'2',10));
  s.reward=$('iRew').value.trim()||'Premio';
  const newStm=Math.min(7,Math.max(0,parseInt($('iStm').value||'0',10)));
  if(newStm===0){s.history={};s.todayCount=0;s.todayPhoto=null;}
  s.stamps=newStm;
  const np=$('iPin').value.trim();if(np)s.pin=np;
  sv();rAll();alert('Guardado.');
};
$('bSavD').onclick=()=>{
  if(!adm||!selD)return;
  const c=Math.max(0,parseInt($('dtCnt').value||'0',10)),old=s.history[selD]||{};
  const ph=old.photo||null,lim=effectiveLimit(selD,!!ph);
  const slOk = old.sleepMins==null ? true : old.sleepMins>=MIN_SLEEP_MINS;
  s.history[selD]=Object.assign({},old,{count:c,limit:lim,ok:(c<=lim)&&slOk,photo:ph});
  if(selD===today())s.todayCount=c;
  syncStampsFromHistory();
  sv();cm('mDet');rCal();rAll();
};
$('bDelD').onclick=()=>{if(!adm||!selD)return;delete s.history[selD];syncStampsFromHistory();sv();cm('mDet');rCal();rAll()};
$('bCloD').onclick=()=>cm('mDet');
document.querySelectorAll('.nb').forEach(b=>b.onclick=()=>tab(b.dataset.t));

rAll();
syncFromCloud();
setInterval(syncFromCloud, 8000);
});
</script>
</body>
</html>
