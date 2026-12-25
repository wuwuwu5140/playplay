<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>代码编写可视化 · 打地鼠</title>
<style>
  * { box-sizing: border-box; }
  html, body { height: 100%; }
  body { margin: 0; display: flex; flex-direction: column; background: #0b0f17; color: #e6edf3;
         font-family: "Microsoft YaHei", "PingFang SC", system-ui, sans-serif; overflow: hidden; }

  .topbar { display: flex; align-items: center; justify-content: space-between; padding: 10px 20px;
            background: #111827; border-bottom: 1px solid #1f2937; flex-wrap: wrap; gap: 10px; }
  .brand { font-size: 15px; font-weight: 600; letter-spacing: .5px; }
  .brand .sep { color: #4b5563; margin: 0 6px; }
  .controls { display: flex; align-items: center; gap: 12px; font-size: 13px; }
  .controls button { background: #1f2937; color: #e6edf3; border: 1px solid #374151; border-radius: 6px;
                     padding: 6px 12px; cursor: pointer; font-size: 13px; font-family: inherit; transition: background .15s; }
  .controls button:hover { background: #374151; }
  .controls button:disabled { opacity: .45; cursor: default; }
  .speed { display: flex; align-items: center; gap: 6px; color: #9ca3af; }
  input[type=range] { width: 90px; accent-color: #58a6ff; }
  #speedVal { width: 36px; color: #9ca3af; font-family: Consolas, monospace; }

  main { flex: 1; display: flex; gap: 16px; padding: 16px 20px; min-height: 0; }

  .editor { flex: 1.15; min-width: 0; display: flex; flex-direction: column; background: #0d1117;
            border: 1px solid #1f2937; border-radius: 10px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,.35); }
  .editor-head { display: flex; align-items: center; gap: 12px; padding: 10px 14px; background: #161b22;
                 border-bottom: 1px solid #21262d; }
  .dots { display: flex; gap: 6px; }
  .dots i { width: 11px; height: 11px; border-radius: 50%; display: block; }
  .dots i:nth-child(1) { background: #ff5f57; }
  .dots i:nth-child(2) { background: #febc2e; }
  .dots i:nth-child(3) { background: #28c840; }
  .dots.light i { background: #cbd5e1; }
  .filename { font-family: Consolas, "Cascadia Code", monospace; font-size: 13px; color: #8b949e; flex: 1; }
  .status { font-size: 12px; color: #3fb950; display: flex; align-items: center; gap: 6px; white-space: nowrap; }
  .status .pulse { width: 8px; height: 8px; border-radius: 50%; background: #3fb950; animation: pulse 1.2s infinite; }
  .status.done .pulse { animation: none; }
  @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: .3; } }

  .code-wrap { flex: 1; overflow-y: auto; padding: 12px 0; scrollbar-width: thin; scrollbar-color: #30363d transparent; }
  .code-wrap::-webkit-scrollbar { width: 8px; }
  .code-wrap::-webkit-scrollbar-thumb { background: #30363d; border-radius: 4px; }
  .code { font-family: Consolas, "Cascadia Code", "Courier New", monospace; font-size: 13.5px; line-height: 1.65; }
  .line { display: flex; white-space: pre; }
  .ln { flex: 0 0 46px; text-align: right; padding-right: 14px; color: #484f58; user-select: none; }
  .src { flex: 1; white-space: pre; padding-right: 16px; color: #c9d1d9; min-height: 1.65em; }
  .c-comment { color: #6a737d; font-style: italic; }
  .c-string { color: #a5d6ff; }
  .c-tag { color: #7ee787; }
  .c-keyword { color: #ff7b72; }
  .c-number { color: #79c0ff; }
  .cursor { display: inline-block; width: 8px; height: 16px; background: #58a6ff; vertical-align: -3px;
            margin-left: 1px; animation: blink .9s steps(1) infinite; }
  @keyframes blink { 50% { opacity: 0; } }
  .editor-foot { display: flex; justify-content: space-between; padding: 6px 14px; background: #161b22;
                 border-top: 1px solid #21262d; font-size: 12px; color: #8b949e; font-family: Consolas, monospace; }

  .preview { flex: 1; min-width: 0; display: flex; }
  .browser { flex: 1; display: flex; flex-direction: column; background: #fff; border-radius: 10px;
             overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,.35); }
  .browser-bar { display: flex; align-items: center; gap: 12px; padding: 9px 14px; background: #e5e7eb; }
  .addr { flex: 1; background: #fff; border-radius: 6px; padding: 4px 12px; font-size: 12px; color: #6b7280;
          font-family: Consolas, monospace; }
  .frame-wrap { flex: 1; position: relative; min-height: 0; }
  iframe { width: 100%; height: 100%; border: 0; display: block; background: #eef2f7; }
  .waiting { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center;
             justify-content: center; gap: 8px; background: #f8fafc; color: #475569;
             transition: opacity .4s; }
  .waiting.hidden { opacity: 0; pointer-events: none; }
  .wait-icon { font-size: 40px; animation: float 1.6s ease-in-out infinite; }
  @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
  .wait-title { font-size: 17px; font-weight: 600; color: #334155; }
  .wait-sub { font-size: 13px; color: #94a3b8; }

  @media (max-width: 860px) {
    body { overflow: auto; height: auto; }
    main { flex-direction: column; }
    .editor { min-height: 420px; }
    .preview { min-height: 340px; }
  }
</style>
</head>
<body>

<div class="topbar">
  <div class="brand">⌨ 代码编写可视化<span class="sep">/</span>打地鼠小游戏</div>
  <div class="controls">
    <button id="btnReplay">↻ 重播</button>
    <button id="btnSkip">⏭ 立即完成</button>
    <label class="speed">速度 <input id="speed" type="range" min="0.5" max="3" step="0.5" value="1"></label>
    <span id="speedVal">1x</span>
  </div>
</div>

<main>
  <section class="editor">
    <div class="editor-head">
      <div class="dots"><i></i><i></i><i></i></div>
      <div class="filename">whack-a-mole.html</div>
      <div class="status" id="status"><span class="pulse"></span><span id="statusText">编写中…</span></div>
    </div>
    <div class="code-wrap" id="codeWrap">
      <div class="code" id="code"></div>
    </div>
    <div class="editor-foot">
      <span id="progress">0 / 0 字符</span>
      <span>HTML + CSS + JavaScript</span>
    </div>
  </section>

  <section class="preview">
    <div class="browser">
      <div class="browser-bar">
        <div class="dots light"><i></i><i></i><i></i></div>
        <div class="addr">preview://whack-a-mole.html</div>
      </div>
      <div class="frame-wrap">
        <iframe id="frame" title="游戏预览"></iframe>
        <div class="waiting" id="waiting">
          <div class="wait-icon">⏳</div>
          <div class="wait-title">等待代码编写完成…</div>
          <div class="wait-sub">编写完成后游戏会自动运行</div>
        </div>
      </div>
    </div>
  </section>
</main>

<script>
  // ===== 被编写并在右侧运行的游戏源码 =====
  const GAME_SRC = `<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>打地鼠</title>
<style>
  body { margin: 0; display: flex; justify-content: center; align-items: center;
         min-height: 100vh; background: #eef2f7; font-family: sans-serif; }
  #game { text-align: center; }
  h2 { margin: 0 0 12px; color: #333; }
  #grid { display: grid; grid-template-columns: repeat(3, 90px); gap: 10px; }
  .hole { position: relative; width: 90px; height: 90px; border-radius: 14px; background: #8d6e63;
          display: flex; align-items: center; justify-content: center;
          font-size: 44px; cursor: pointer; user-select: none; }
  .hole.mole { background: #ffca28; }
  .hole::after { content: "🕳️"; }
  .hole.mole::after { content: "🐹"; }
  .hole .name { display: none; position: absolute; top: 3px; left: 50%; transform: translateX(-50%);
                font-size: 14px; font-weight: bold; line-height: 1.2; color: #c62828;
                background: #fff; border-radius: 8px; padding: 1px 6px; white-space: nowrap; }
  .hole.mole .name { display: block; }
  #info { margin-top: 12px; font-size: 18px; color: #333; }
  button { margin-top: 10px; padding: 8px 22px; font-size: 16px; cursor: pointer; }
</style>
</head>
<body>
<div id="game">
  <h2>打地鼠</h2>
  <div id="grid"></div>
  <div id="info">得分：<span id="score">0</span>　时间：<span id="time">15</span></div>
  <button id="start">开始游戏</button>
</div>
<script>
  const grid = document.getElementById('grid');
  const scoreEl = document.getElementById('score');
  const timeEl = document.getElementById('time');
  let score = 0, time = 15, playing = false, timer = null, moleTimer = null;

  const names = ['思衡', '思怿'];

  for (let i = 0; i < 9; i++) {
    const hole = document.createElement('div');
    hole.className = 'hole';
    const nameEl = document.createElement('span');
    nameEl.className = 'name';
    hole.appendChild(nameEl);
    hole.onclick = () => {
      if (!playing || !hole.classList.contains('mole')) return;
      score += 10;
      scoreEl.textContent = score;
      hole.classList.remove('mole');
    };
    grid.appendChild(hole);
  }
  const holes = [...document.querySelectorAll('.hole')];

  function showMole() {
    const hole = holes[Math.floor(Math.random() * holes.length)];
    hole.querySelector('.name').textContent = names[Math.floor(Math.random() * names.length)];
    hole.classList.add('mole');
    setTimeout(() => hole.classList.remove('mole'), 700);
  }

  document.getElementById('start').onclick = () => {
    if (playing) return;
    playing = true;
    score = 0; time = 15;
    scoreEl.textContent = score;
    timeEl.textContent = time;
    moleTimer = setInterval(showMole, 550);
    timer = setInterval(() => {
      timeEl.textContent = --time;
      if (time <= 0) {
        clearInterval(timer);
        clearInterval(moleTimer);
        playing = false;
        holes.forEach(h => h.classList.remove('mole'));
        alert('游戏结束！得分：' + score);
      }
    }, 1000);
  };
<\/script>
</body>
</html>`;

  const TOTAL = GAME_SRC.length;
  const BASE_CPS = 160; // 1x 速度下每秒字符数

  const codeEl = document.getElementById('code');
  const codeWrap = document.getElementById('codeWrap');
  const progressEl = document.getElementById('progress');
  const statusEl = document.getElementById('status');
  const statusTextEl = document.getElementById('statusText');
  const frameEl = document.getElementById('frame');
  const waitingEl = document.getElementById('waiting');
  const speedEl = document.getElementById('speed');
  const speedValEl = document.getElementById('speedVal');
  const btnReplay = document.getElementById('btnReplay');
  const btnSkip = document.getElementById('btnSkip');

  let pos = 0;
  let lastTs = 0;
  let frac = 0;
  let finished = false;
  let rafId = 0;

  function escapeHtml(s) {
    return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
  }

  function highlight(text) {
    const esc = escapeHtml(text);
    return esc.replace(
      /(&lt;!--[\s\S]*?--&gt;|\/\/[^\n]*)|("(?:[^"\\\n]|\\.)*"|'(?:[^'\\\n]|\\.)*')|(&lt;\/?[!a-zA-Z][\w-]*|\/?&gt;)|\b(const|let|var|function|return|if|else|for|of|in|new|true|false|null|document|window|setInterval|clearInterval|setTimeout|Math|alert)\b|\b(\d+)\b/g,
      function (m, comment, str, tag, kw, num) {
        if (comment) return '<span class="c-comment">' + comment + '</span>';
        if (str) return '<span class="c-string">' + str + '</span>';
        if (tag) return '<span class="c-tag">' + tag + '</span>';
        if (kw) return '<span class="c-keyword">' + kw + '</span>';
        if (num) return '<span class="c-number">' + num + '</span>';
        return m;
      }
    );
  }

  function render() {
    const typed = GAME_SRC.slice(0, pos);
    const lines = highlight(typed).split('\n');
    let html = '';
    for (let i = 0; i < lines.length; i++) {
      const isLast = i === lines.length - 1;
      const cursor = isLast && !finished ? '<span class="cursor"></span>' : '';
      html += '<div class="line"><span class="ln">' + (i + 1) + '</span><span class="src">' + lines[i] + cursor + '</span></div>';
    }
    codeEl.innerHTML = html;
    progressEl.textContent = pos + ' / ' + TOTAL + ' 字符';
    codeWrap.scrollTop = codeWrap.scrollHeight;
  }

  function finish() {
    finished = true;
    pos = TOTAL;
    render();
    statusEl.classList.add('done');
    statusTextEl.textContent = '已完成 ✓ 正在运行';
    btnSkip.disabled = true;
    frameEl.srcdoc = GAME_SRC;
    setTimeout(function () { waitingEl.classList.add('hidden'); }, 250);
  }

  function tick(ts) {
    if (finished) return;
    if (!lastTs) lastTs = ts;
    const dt = Math.min(ts - lastTs, 100);
    lastTs = ts;
    frac += dt / 1000 * BASE_CPS * parseFloat(speedEl.value);
    const add = Math.floor(frac);
    if (add > 0) {
      frac -= add;
      pos = Math.min(TOTAL, pos + add);
      render();
    }
    if (pos >= TOTAL) { finish(); return; }
    rafId = requestAnimationFrame(tick);
  }

  function startTyping() {
    cancelAnimationFrame(rafId);
    pos = 0; lastTs = 0; frac = 0; finished = false;
    statusEl.classList.remove('done');
    statusTextEl.textContent = '编写中…';
    btnSkip.disabled = false;
    waitingEl.classList.remove('hidden');
    frameEl.srcdoc = '';
    render();
    rafId = requestAnimationFrame(tick);
  }

  speedEl.addEventListener('input', function () {
    speedValEl.textContent = speedEl.value + 'x';
  });
  btnReplay.addEventListener('click', startTyping);
  btnSkip.addEventListener('click', function () {
    if (finished) return;
    cancelAnimationFrame(rafId);
    finish();
  });

  startTyping();
</script>
</body>
</html>
