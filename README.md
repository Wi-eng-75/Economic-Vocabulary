# Economic-Vocabulary<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Matching Game — Economics & Business Vocabulary</title>
  <style>
    :root{--bg:#f7f7fb;--card:#ffffff;--accent:#2b7a78;--muted:#666}
    *{box-sizing:border-box;font-family:Inter,Segoe UI,Roboto,system-ui,Arial}
    body{margin:0;background:var(--bg);color:#222;padding:24px;display:flex;flex-direction:column;align-items:center}
    .container{width:100%;max-width:1000px}
    header{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px}
    h1{font-size:20px;margin:0}
    p.lead{margin:6px 0 0;color:var(--muted)}
    .controls{display:flex;gap:8px}
    button{background:var(--accent);border:0;color:white;padding:8px 12px;border-radius:10px;cursor:pointer}
    button.ghost{background:transparent;color:var(--accent);border:1px solid var(--accent)}
    .game{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-top:14px}
    .panel{background:var(--card);padding:12px;border-radius:12px;box-shadow:0 6px 18px rgba(25,25,25,0.06)}
    .panel h2{margin:0 0 8px;font-size:16px}
    .cards{display:flex;flex-wrap:wrap;gap:10px}
    .card{flex:1 0 calc(50% - 10px);min-width:150px;background:linear-gradient(180deg,#fff,#fbfbff);padding:10px;border-radius:8px;border:1px solid #e6e6f0;cursor:pointer;user-select:none;display:flex;align-items:center;justify-content:center;min-height:48px}
    .card.hidden{background:#f0f3f5;color:transparent;border-style:dashed}
    .card.matched{background:linear-gradient(90deg,#c8f7e5,#e2fff4);border-color:#9be6c9;cursor:default}
    .status{display:flex;gap:12px;align-items:center}
    .small{font-size:13px;color:var(--muted)}
    footer{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}
    @media (max-width:720px){.card{flex:1 0 calc(100% - 10px)}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Matching Game — Economics & Business Vocabulary</h1>
        <p class="lead">Match the English word with its Indonesian meaning. Click an English card, then click the matching Indonesian card.</p>
      </div>
      <div class="controls">
        <div class="status small">Attempts: <span id="attempts">0</span></div>
        <div class="status small">Score: <span id="score">0</span></div>
        <button id="shuffleBtn">Shuffle / Restart</button>
        <button id="showAll" class="ghost">Show All</button>
      </div>
    </header>

    <main class="game">
      <section class="panel">
        <h2>English</h2>
        <div id="english" class="cards" aria-live="polite"></div>
      </section>

      <section class="panel">
        <h2>Indonesian</h2>
        <div id="indonesian" class="cards" aria-live="polite"></div>
      </section>
    </main>

    <footer>
      Tip: This file is a single HTML page — upload it to GitHub and enable GitHub Pages (or drag to your browser) to play.
    </footer>
  </div>

  <script>
    // Vocabulary pairs (english -> indonesian)
    const PAIRS = [
      ['Economy','Perekonomian'],
      ['Business','Bisnis'],
      ['Entrepreneur','Pengusaha'],
      ['Investment','Investasi'],
      ['Market','Pasar'],
      ['Profit','Keuntungan / Laba'],
      ['Loss','Kerugian'],
      ['Revenue','Pendapatan'],
      ['Expense','Pengeluaran'],
      ['Supply','Penawaran'],
      ['Demand','Permintaan'],
      ['Trade','Perdagangan'],
      ['Competition','Persaingan'],
      ['Marketing','Pemasaran'],
      ['Strategy','Strategi'],
      ['Management','Manajemen'],
      ['Accounting','Akuntansi'],
      ['Finance','Keuangan'],
      ['Budget','Anggaran'],
      ['Tax','Pajak'],
      ['Product','Produk'],
      ['Service','Jasa'],
      ['Customer','Pelanggan'],
      ['Contract','Kontrak'],
      ['Entrepreneurship','Kewirausahaan']
    ];

    const englishEl = document.getElementById('english');
    const indonesianEl = document.getElementById('indonesian');
    const attemptsEl = document.getElementById('attempts');
    const scoreEl = document.getElementById('score');
    const shuffleBtn = document.getElementById('shuffleBtn');
    const showAllBtn = document.getElementById('showAll');

    let attempts = 0; let score = 0; let firstPick = null; let lock = false;
    let currentPairs = [];

    function shuffle(array){
      for(let i=array.length-1;i>0;i--){
        const j=Math.floor(Math.random()*(i+1));[array[i],array[j]]=[array[j],array[i]];
      }
      return array;
    }

    function buildGame(){
      attempts = 0; score = 0; firstPick = null; lock = false;
      attemptsEl.textContent = attempts; scoreEl.textContent = score;

      // copy and shuffle pairs
      currentPairs = PAIRS.map((p,i)=>({id:i,eng:p[0],ind:p[1]}));
      const engOrder = shuffle(currentPairs.slice().map(p=>p));
      const indOrder = shuffle(currentPairs.slice().map(p=>p));

      englishEl.innerHTML=''; indonesianEl.innerHTML='';

      engOrder.forEach(item=>{
        const card = document.createElement('button');
        card.className='card';
        card.setAttribute('data-id', item.id);
        card.setAttribute('data-side','eng');
        card.innerHTML = `<span>${item.eng}</span>`;
        card.addEventListener('click', onCardClick);
        englishEl.appendChild(card);
      });

      indOrder.forEach(item=>{
        const card = document.createElement('button');
        card.className='card hidden';
        card.setAttribute('data-id', item.id);
        card.setAttribute('data-side','ind');
        card.innerHTML = `<span>${item.ind}</span>`;
        card.addEventListener('click', onCardClick);
        indonesianEl.appendChild(card);
      });
    }

    function onCardClick(e){
      if(lock) return;
      const btn = e.currentTarget;
      if(btn.classList.contains('matched')) return;

      const side = btn.getAttribute('data-side');
      const id = btn.getAttribute('data-id');

      // show hidden indonesian card when clicked
      if(side==='ind') btn.classList.remove('hidden');

      if(!firstPick){
        firstPick = {id,side,el:btn};
        return;
      }

      // if same element clicked twice
      if(firstPick.el===btn) return;

      lock = true; // prevent more clicks until resolved
      attempts++;
      attemptsEl.textContent = attempts;

      // check match: must be same id and different sides
      if(firstPick.id === id && firstPick.side !== side){
        // match!
        setTimeout(()=>{
          firstPick.el.classList.add('matched');
          btn.classList.add('matched');
          firstPick.el.disabled = true; btn.disabled = true;
          score++;
          scoreEl.textContent = score;
          firstPick = null;
          lock = false;
          checkWin();
        },300);
      } else {
        // not match
        setTimeout(()=>{
          // hide indonesian card if it was revealed
          if(side==='ind') btn.classList.add('hidden');
          if(firstPick.side==='ind') firstPick.el.classList.add('hidden');
          firstPick = null;
          lock = false;
        },700);
      }
    }

    function checkWin(){
      const totalMatches = PAIRS.length;
      if(score === totalMatches){
        setTimeout(()=>{
          alert(`Well done! You matched all ${totalMatches} pairs in ${attempts} attempts.`);
        },200);
      }
    }

    shuffleBtn.addEventListener('click', buildGame);
    showAllBtn.addEventListener('click', ()=>{
      // reveal all indonesian meanings
      document.querySelectorAll('#indonesian .card.hidden').forEach(c=>c.classList.remove('hidden'));
    });

    // init
    buildGame();
  </script>
</body>
</html>
