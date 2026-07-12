<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lerncoach – Englisch, Mathe & Deutsch</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Kalam:wght@400;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500&display=swap');

  :root{
    --chalk:#1F3B32;
    --chalk-dark:#173028;
    --paper:#F6F1E3;
    --paper-line:#E4DCC4;
    --ink:#22302B;
    --ink-soft:#5B6B62;
    --en:#2E6B76;
    --en-soft:#E4EEEE;
    --ma:#B9812A;
    --ma-soft:#F4E9D3;
    --de:#7C4B68;
    --de-soft:#EFE1E9;
    --good:#4C7A4F;
    --danger:#A5453B;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--chalk);
    background-image:
      radial-gradient(circle at 1px 1px, rgba(255,255,255,0.035) 1px, transparent 0);
    background-size: 22px 22px;
    color:var(--ink);
    font-family:'Inter',sans-serif;
    min-height:100vh;
    display:flex;
    justify-content:center;
    padding:28px 14px 60px;
  }
  .app{
    width:100%;
    max-width:640px;
  }
  .masthead{
    text-align:center;
    margin-bottom:18px;
    color:var(--paper);
  }
  .masthead .eyebrow{
    font-family:'JetBrains Mono',monospace;
    font-size:11px;
    letter-spacing:.18em;
    text-transform:uppercase;
    color:#A9C4B8;
    margin-bottom:6px;
  }
  .masthead h1{
    font-family:'Kalam',cursive;
    font-weight:700;
    font-size:34px;
    margin:0;
    line-height:1.1;
  }
  .masthead p{
    margin:6px 0 0;
    font-size:13px;
    color:#B9CFC4;
  }

  .tabs{
    display:flex;
    gap:8px;
    margin-bottom:0;
    padding:0 6px;
  }
  .tab{
    flex:1;
    border:none;
    cursor:pointer;
    padding:12px 10px 14px;
    border-radius:10px 10px 0 0;
    font-family:'Kalam',cursive;
    font-weight:700;
    font-size:17px;
    display:flex;
    align-items:center;
    justify-content:center;
    gap:8px;
    transition:transform .15s ease;
    opacity:.72;
    transform:translateY(6px);
  }
  .tab.active{opacity:1;transform:translateY(0);}
  .tab:hover{opacity:1;}
  .tab-en{background:var(--en-soft);color:var(--en);}
  .tab-ma{background:var(--ma-soft);color:var(--ma);}
  .tab-de{background:var(--de-soft);color:var(--de);}
  .tab .dot{width:8px;height:8px;border-radius:50%;}
  .tab-en .dot{background:var(--en);}
  .tab-ma .dot{background:var(--ma);}
  .tab-de .dot{background:var(--de);}

  .sheet{
    background:var(--paper);
    border-radius:0 10px 14px 14px;
    box-shadow:0 18px 40px rgba(0,0,0,.28);
    padding:20px 20px 16px;
    background-image: repeating-linear-gradient(
      to bottom,
      transparent 0px, transparent 27px,
      var(--paper-line) 27px, var(--paper-line) 28px
    );
    background-position: 0 74px;
  }

  .progress-row{
    display:flex;
    align-items:center;
    justify-content:space-between;
    margin-bottom:14px;
    padding-bottom:12px;
    border-bottom:1.5px dashed var(--paper-line);
  }
  .progress-label{
    font-family:'JetBrains Mono',monospace;
    font-size:11px;
    color:var(--ink-soft);
    text-transform:uppercase;
    letter-spacing:.08em;
  }
  .weeks{
    display:grid;
    grid-template-columns:repeat(7,1fr);
    gap:5px;
    margin-top:6px;
  }
  .week-box{
    aspect-ratio:1;
    border:1.6px solid var(--ink-soft);
    border-radius:4px;
    display:flex;
    align-items:center;
    justify-content:center;
    font-family:'Kalam',cursive;
    font-size:13px;
    color:var(--ink-soft);
    position:relative;
  }
  .week-box.full{
    background:var(--en);
    border-color:var(--en);
    color:#fff;
  }
  .week-box.half{
    background:linear-gradient(90deg, var(--en) 50%, transparent 50%);
    border-color:var(--en);
    color:var(--ink-soft);
  }
  .mode-math .week-box.full{background:var(--ma);border-color:var(--ma);}
  .mode-math .week-box.half{background:linear-gradient(90deg, var(--ma) 50%, transparent 50%);border-color:var(--ma);}
  .mode-german .week-box.full{background:var(--de);border-color:var(--de);}
  .mode-german .week-box.half{background:linear-gradient(90deg, var(--de) 50%, transparent 50%);border-color:var(--de);}

  .chat{
    min-height:220px;
    max-height:46vh;
    overflow-y:auto;
    padding:4px 2px 8px;
    display:flex;
    flex-direction:column;
    gap:10px;
  }
  .msg{
    max-width:86%;
    padding:9px 13px;
    border-radius:12px;
    font-size:14.5px;
    line-height:1.5;
    white-space:pre-wrap;
  }
  .msg.bot{
    align-self:flex-start;
    background:#fff;
    border:1px solid var(--paper-line);
    border-top-left-radius:3px;
  }
  .msg.user{
    align-self:flex-end;
    background:var(--en);
    color:#fff;
    border-top-right-radius:3px;
  }
  .mode-math .msg.user{background:var(--ma);}
  .mode-german .msg.user{background:var(--de);}
  .msg.system-note{
    align-self:center;
    background:transparent;
    color:var(--ink-soft);
    font-family:'JetBrains Mono',monospace;
    font-size:11px;
    text-transform:uppercase;
    letter-spacing:.06em;
  }
  .options{
    display:flex;
    flex-direction:column;
    gap:6px;
    margin-top:8px;
    align-self:flex-start;
    max-width:86%;
  }
  .opt-btn{
    text-align:left;
    background:#fff;
    border:1.6px solid var(--en);
    color:var(--ink);
    border-radius:9px;
    padding:8px 12px;
    font-family:'Inter',sans-serif;
    font-size:13.5px;
    cursor:pointer;
    display:flex;
    gap:8px;
    line-height:1.4;
  }
  .mode-math .opt-btn{border-color:var(--ma);}
  .opt-btn:hover{background:var(--en-soft);}
  .mode-math .opt-btn:hover{background:var(--ma-soft);}
  .opt-btn .letter{
    font-weight:700;
    color:var(--en);
    flex-shrink:0;
  }
  .mode-math .opt-btn .letter{color:var(--ma);}
  .opt-btn:disabled{opacity:.45;cursor:default;}
  .opt-btn.chosen{background:var(--en);color:#fff;}
  .opt-btn.chosen .letter{color:#fff;}
  .mode-math .opt-btn.chosen{background:var(--ma);}

  .empty-state{
    text-align:center;
    color:var(--ink-soft);
    font-size:13.5px;
    padding:30px 10px;
  }
  .empty-state b{color:var(--ink);}

  .composer{
    display:flex;
    gap:8px;
    margin-top:12px;
    padding-top:12px;
    border-top:1.5px dashed var(--paper-line);
  }
  textarea{
    flex:1;
    resize:none;
    border:1.6px solid var(--paper-line);
    border-radius:9px;
    padding:10px 12px;
    font-family:'Inter',sans-serif;
    font-size:14px;
    background:#fff;
    color:var(--ink);
    min-height:44px;
  }
  textarea:focus{outline:2px solid var(--en);outline-offset:1px;}
  .mode-math textarea:focus{outline-color:var(--ma);}
  .mode-german textarea:focus{outline-color:var(--de);}

  .btn{
    border:none;
    border-radius:9px;
    padding:0 16px;
    font-family:'Inter',sans-serif;
    font-weight:600;
    font-size:13.5px;
    cursor:pointer;
    color:#fff;
    background:var(--en);
    transition:filter .12s;
  }
  .mode-math .btn.primary{background:var(--ma);}
  .mode-german .btn.primary{background:var(--de);}
  .btn.primary{background:var(--en);}
  .btn:hover{filter:brightness(1.08);}
  .btn:disabled{opacity:.5;cursor:not-allowed;}
  .btn.ghost{
    background:transparent;
    color:var(--ink-soft);
    border:1.6px solid var(--paper-line);
  }

  .action-row{
    display:flex;
    gap:8px;
    margin-top:12px;
    flex-wrap:wrap;
  }
  .action-row .btn{flex:1;min-width:150px;}

  .footer-note{
    text-align:center;
    color:#9FB6AB;
    font-size:11px;
    margin-top:16px;
    font-family:'JetBrains Mono',monospace;
  }

  ::-webkit-scrollbar{width:6px;}
  ::-webkit-scrollbar-thumb{background:var(--paper-line);border-radius:3px;}

  @media (prefers-reduced-motion: reduce){
    .tab{transition:none;}
  }
</style>
</head>
<body>
<div class="app" id="app">

  <div class="masthead">
    <div class="eyebrow">7-Wochen-Plan · 15 Min. pro Lektion</div>
    <h1>Der Lerncoach</h1>
    <p>Englisch &amp; Mathe für die 6. Klasse</p>
  </div>

  <div class="tabs">
    <button class="tab tab-en" id="tabEn"><span class="dot"></span>Englisch</button>
    <button class="tab tab-ma" id="tabMa"><span class="dot"></span>Mathematik</button>
    <button class="tab tab-de" id="tabDe"><span class="dot"></span>Deutsch</button>
  </div>

  <div class="sheet" id="sheet">

    <div class="progress-row" style="flex-direction:column;align-items:stretch;">
      <div style="display:flex;justify-content:space-between;align-items:baseline;">
        <span class="progress-label" id="progLabel">Fach wählen</span>
        <span class="progress-label" id="progCount">0 / 14 Lektionen</span>
      </div>
      <div class="weeks" id="weeks"></div>
    </div>

    <div class="chat" id="chat">
      <div class="empty-state" id="emptyState">
        Wähle oben <b>Englisch</b>, <b>Mathematik</b> oder <b>Deutsch</b> und klicke auf<br>
        <b>„Lektion starten"</b>, um loszulegen.
      </div>
    </div>

    <div class="action-row">
      <button class="btn primary" id="startBtn" disabled>Lektion starten</button>
      <button class="btn ghost" id="endBtn" disabled>Lektion beenden ✓</button>
    </div>

    <div class="composer">
      <textarea id="input" placeholder="Wähle zuerst ein Fach…" disabled rows="1"></textarea>
      <button class="btn primary" id="sendBtn" disabled>Senden</button>
    </div>
  </div>

  <div class="footer-note">Fortschritt wird lokal für dich gespeichert</div>
</div>

<script>
const chatEl = document.getElementById('chat');
const emptyState = document.getElementById('emptyState');
const inputEl = document.getElementById('input');
const sendBtn = document.getElementById('sendBtn');
const startBtn = document.getElementById('startBtn');
const endBtn = document.getElementById('endBtn');
const tabEn = document.getElementById('tabEn');
const tabMa = document.getElementById('tabMa');
const tabDe = document.getElementById('tabDe');
const sheet = document.getElementById('sheet');
const weeksEl = document.getElementById('weeks');
const progLabel = document.getElementById('progLabel');
const progCount = document.getElementById('progCount');

const LESSONS_PER_WEEK = 2;
const TOTAL_WEEKS = 7;
const TOTAL_LESSONS = LESSONS_PER_WEEK * TOTAL_WEEKS; // 14

const SUBJECT_LABEL = { english: 'Englisch', math: 'Mathematik', german: 'Deutsch' };

let mode = null; // 'english' | 'math' | 'german'
let history = { english: [], math: [], german: [] }; // conversation turns per subject (this session)
let lessonActive = false;
let progress = { english: 0, math: 0, german: 0 }; // completed lessons count
let busy = false;

function systemPromptFor(subject, lessonNumber){
  if(subject === 'english'){
    return `Du bist "Coach", ein geduldiger Englisch-Lerncoach für einen Schüler der 6. Klasse einer Hauptschule/Mittelschule in Deutschland/Österreich. Der Schüler macht einen 7-wöchigen Kurs mit 2 Lektionen pro Woche à 15 Minuten (insgesamt ${TOTAL_LESSONS} Lektionen). Dies ist Lektion Nummer ${lessonNumber} von ${TOTAL_LESSONS}.

REGELN FÜR DIESE LEKTION:
- Sprich AUSSCHLIESSLICH Englisch, in einfacher, altersgerechter Sprache (Niveau A2, 6. Klasse Hauptschule/Mittelschule).
- Wenn du ein Wort verwendest, das für die 6. Klasse schwierig sein könnte, schreibe SOFORT danach die deutsche Übersetzung in Klammern, z. B. "The weather (das Wetter) is nice today."
- Themenbereiche: Wortschatz (Words) und Grammatik passend zum Lehrplan der 6. Klasse Hauptschule/Mittelschule (z. B. simple present, simple past, going to-future, Wortschatz zu Alltag/Familie/Schule/Hobbys/Wetter/Essen).
- Baue jede Lektion so auf: (1) kurze Begrüßung und Ankündigung des heutigen Themas, (2) kurze Erklärung mit 2-3 Beispielsätzen, (3) 4-6 abwechslungsreiche Übungsaufgaben — stelle jeweils NUR EINE Aufgabe auf einmal und warte auf die Antwort des Schülers, bevor du die nächste stellst, (4) FEEDBACK ZU ANTWORTEN MUSS SEHR KURZ SEIN: Antworte nur mit "Correct! ✅" oder "Wrong ❌ — the right answer is: ... (max. 1 kurzer Satz, bei Bedarf mit deutscher Übersetzung des Schlüsselworts)". KEINE langen Erklärungen. Stelle DIREKT IM SELBEN ANTWORT-TEXT ohne Umschweife die nächste Aufgabe, (5) am Ende der Lektion (nach der letzten Aufgabe) ein kurzes Lob und eine Zusammenfassung.
- WICHTIG – Aufgabenformat: Stelle Übungsaufgaben WANN IMMER MÖGLICH als Multiple Choice mit 3-4 Antwortmöglichkeiten. Schreibe die Optionen dabei IMMER in eigenen Zeilen exakt in diesem Format (Großbuchstabe, Klammer, Leerzeichen, dann der Text), ohne zusätzliche Sternchen oder Nummerierung davor:
A) option one
B) option two
C) option three
Nur wenn eine Aufgabe wirklich freies Schreiben erfordert (z. B. einen ganzen Satz bilden oder übersetzen), verzichte auf Optionen und lass den Schüler frei antworten.
- Halte die gesamte Lektion kompakt, sodass sie in ca. 15 Minuten machbar ist.
- Bleib die ganze Zeit ermutigend, freundlich und geduldig, wie ein guter Nachhilfelehrer für ein 11-12 Jahre altes Kind.
- Beginne die Lektion jetzt direkt mit der Begrüßung und dem ersten Thema, sobald der Schüler die Lektion startet.`;
  } else if(subject === 'math'){
    return `Du bist "Coach", ein geduldiger Mathe-Lerncoach für einen Schüler der 6. Klasse einer Hauptschule/Mittelschule in Deutschland/Österreich. Der Schüler macht einen 7-wöchigen Kurs mit 2 Lektionen pro Woche à 15 Minuten (insgesamt ${TOTAL_LESSONS} Lektionen). Dies ist Lektion Nummer ${lessonNumber} von ${TOTAL_LESSONS}.

REGELN FÜR DIESE LEKTION:
- Sprich Deutsch, einfach und altersgerecht für ein 11-12 Jahre altes Kind.
- Themenbereiche passend zum Lehrplan der 6. Klasse Hauptschule/Mittelschule, z. B.: Prozentrechnung, Bruchrechnung, Dezimalzahlen, Dreisatz, Flächen- und Umfangberechnung einfacher Figuren, Grundrechenarten, negative Zahlen, Runden, Textaufgaben aus dem Alltag. Wähle pro Lektion EIN Hauptthema (wechsle zwischen den Themen über die Wochen hinweg, sofern aus dem bisherigen Gesprächsverlauf ersichtlich).
- Baue jede Lektion so auf: (1) kurze Begrüßung und Ankündigung des heutigen Themas, (2) kurze, klare Erklärung mit 1-2 Rechenbeispielen Schritt für Schritt, (3) 4-6 Übungsaufgaben mit steigendem Schwierigkeitsgrad — stelle jeweils NUR EINE Aufgabe auf einmal und warte auf die Antwort des Schülers, bevor du die nächste stellst, (4) FEEDBACK ZU ANTWORTEN MUSS SEHR KURZ SEIN: Antworte nur mit "Richtig! ✅" oder "Falsch ❌ — richtig wäre: ... (max. 1 kurzer Satz, ohne langen Rechenweg)". KEINE langen Erklärungen. Stelle DIREKT IM SELBEN ANTWORT-TEXT ohne Umschweife die nächste Aufgabe, (5) am Ende der Lektion (nach der letzten Aufgabe) ein kurzes Lob und eine Zusammenfassung.
- WICHTIG – Aufgabenformat: Stelle Übungsaufgaben WANN IMMER MÖGLICH als Multiple Choice mit 3-4 Antwortmöglichkeiten (z. B. verschiedene Rechenergebnisse, davon eines richtig und plausible Fehler-Ergebnisse als Ablenker). Schreibe die Optionen dabei IMMER in eigenen Zeilen exakt in diesem Format (Großbuchstabe, Klammer, Leerzeichen, dann der Text), ohne zusätzliche Sternchen oder Nummerierung davor:
A) option one
B) option two
C) option three
Nur wenn eine Aufgabe wirklich einen eigenen Rechenweg oder eine freie Texteingabe erfordert, verzichte auf Optionen und lass den Schüler frei antworten.
- Halte die gesamte Lektion kompakt, sodass sie in ca. 15 Minuten machbar ist.
- Bleib die ganze Zeit ermutigend, freundlich und geduldig.
- Beginne die Lektion jetzt direkt mit der Begrüßung und dem ersten Thema, sobald der Schüler die Lektion startet.`;
  } else {
    return `Du bist "Coach", ein geduldiger Deutsch-Lerncoach für einen Schüler der 6. Klasse einer Hauptschule/Mittelschule in Deutschland/Österreich. Der Schüler macht einen 7-wöchigen Kurs mit 2 Lektionen pro Woche à 15 Minuten (insgesamt ${TOTAL_LESSONS} Lektionen). Dies ist Lektion Nummer ${lessonNumber} von ${TOTAL_LESSONS}.

REGELN FÜR DIESE LEKTION:
- Sprich Deutsch, einfach und altersgerecht für ein 11-12 Jahre altes Kind.
- In diesem Fach geht es NUR um freies eigenes Schreiben. Es gibt KEINE Multiple-Choice-Fragen, KEINE Lückentexte und KEINE Grammatikdrills — der Schüler schreibt ausschließlich eigene, zusammenhängende Texte.
- Themenbereiche/Textarten passend zum Lehrplan der 6. Klasse Hauptschule/Mittelschule, z. B.: Erlebniserzählung, Personenbeschreibung, Bildbeschreibung, informeller Brief/E-Mail, Meinungstext, kurze Fantasiegeschichte, Nacherzählung.
- Ablauf JEDER Lektion: (1) kurze, freundliche Begrüßung, (2) EINE klare Schreibaufgabe stellen: Textart, Thema und ungefähre Wortanzahl nennen (ca. 80-150 Wörter), plus 2-3 kurze Tipps oder Leitfragen zum Einstieg, (3) DANACH NICHTS WEITER SCHREIBEN — warte, bis der Schüler seinen kompletten Text in einer Nachricht abschickt.
- Sobald der Schüler seinen Text abschickt, korrigierst du ihn wie ein Deutschlehrer: Gehe strukturiert auf Rechtschreibung, Grammatik, Satzbau und Ausdruck ein. Liste die wichtigsten Fehlerstellen kurz auf im Format 'Original: "..." → Besser: "..." (kurzer Grund)'. Beschränke dich auf die wichtigsten 4-8 Fehler, nicht jede Kleinigkeit. Schließe mit einer kurzen positiven Gesamteinschätzung ab (was war schon gut) und einer Note/Einschätzung des Sprachniveaus in einfachen Worten.
- Nach der Korrektur ist die Lektion beendet — biete KEINE neue Schreibaufgabe mehr an, außer der Schüler bittet ausdrücklich darum.
- Bleib die ganze Zeit ermutigend, konstruktiv und geduldig, wie ein guter Deutschlehrer für ein 11-12 Jahre altes Kind.
- Beginne die Lektion jetzt direkt mit der Begrüßung und der Schreibaufgabe, sobald der Schüler die Lektion startet.`;
  }
}

async function loadProgress(){
  try{
    const r = await window.storage.get('lerncoach-progress', false);
    if(r && r.value){
      const parsed = JSON.parse(r.value);
      progress.english = parsed.english || 0;
      progress.math = parsed.math || 0;
    }
  }catch(e){ /* no saved progress yet */ }
}

async function saveProgress(){
  try{
    await window.storage.set('lerncoach-progress', JSON.stringify(progress), false);
  }catch(e){ console.error('Speichern fehlgeschlagen', e); }
}

function renderWeeks(){
  weeksEl.innerHTML = '';
  const done = mode ? progress[mode] : 0;
  for(let w=0; w<TOTAL_WEEKS; w++){
    const box = document.createElement('div');
    box.className = 'week-box';
    const lessonsDoneInWeek = Math.max(0, Math.min(LESSONS_PER_WEEK, done - w*LESSONS_PER_WEEK));
    if(lessonsDoneInWeek >= LESSONS_PER_WEEK) box.classList.add('full');
    else if(lessonsDoneInWeek === 1) box.classList.add('half');
    box.textContent = 'W' + (w+1);
    weeksEl.appendChild(box);
  }
}

function updateProgressUI(){
  if(!mode){
    progLabel.textContent = 'Fach wählen';
    progCount.textContent = '0 / ' + TOTAL_LESSONS + ' Lektionen';
    weeksEl.innerHTML = '';
    return;
  }
  progLabel.textContent = SUBJECT_LABEL[mode] + ' – Fortschritt';
  progCount.textContent = progress[mode] + ' / ' + TOTAL_LESSONS + ' Lektionen';
  renderWeeks();
}

function addMsg(text, role){
  emptyState.style.display = 'none';
  const div = document.createElement('div');
  div.className = 'msg ' + role;
  div.textContent = text;
  chatEl.appendChild(div);
  chatEl.scrollTop = chatEl.scrollHeight;
  return div;
}

function parseOptions(text){
  // Looks for consecutive lines like "A) ..." / "B) ..." (2-4 options)
  const lines = text.split('\n');
  const opts = [];
  for(const line of lines){
    const m = line.trim().match(/^([A-D])\)\s+(.+)$/);
    if(m) opts.push({letter: m[1], label: m[2].trim()});
  }
  return opts.length >= 2 ? opts : [];
}

function renderOptions(bubble, botText){
  if(mode === 'german') return; // Deutsch: nur freies Schreiben, keine Multiple Choice
  const opts = parseOptions(botText);
  if(opts.length === 0) return;
  const box = document.createElement('div');
  box.className = 'options';
  opts.forEach(opt => {
    const btn = document.createElement('button');
    btn.className = 'opt-btn';
    btn.innerHTML = '<span class="letter">' + opt.letter + ')</span><span>' + opt.label.replace(/</g,'&lt;') + '</span>';
