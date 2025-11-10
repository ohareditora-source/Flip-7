<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Flip 7 — PWA</title>
<link rel="manifest" href="/manifest.json">
<meta name="theme-color" content="#0f1113" />
<style>
  body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial;margin:14px;background:#0f1113;color:#eef}
  header{display:flex;align-items:center;gap:12px}
  h1{margin:0;font-size:18px}
  .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
  button,input[type=number],input[type=file]{padding:8px 10px;border-radius:8px;border:1px solid #333;background:#151515;color:#fff}
  #pages{display:flex;flex-wrap:wrap;gap:8px;max-height:260px;overflow:auto;padding:4px;border-radius:8px}
  .thumb{width:84px;height:120px;object-fit:cover;border-radius:6px;border:1px solid #222;background:#111}
  .players{display:flex;gap:12px;flex-wrap:wrap;margin-top:12px}
  .pile{background:#0b0b0b;padding:8px;border-radius:8px;border:1px solid #222;min-width:180px}
  .pile h3{margin:0 0 8px;font-size:14px}
  .cardlist{display:flex;flex-wrap:wrap;gap:6px}
  .cardlist img{width:48px;height:68px;object-fit:cover;border-radius:4px;border:1px solid #222}
  #status{color:#9aa;margin-top:8px}
  footer{margin-top:16px;color:#888;font-size:13px}
</style>
</head>
<body>
  <header>
    <img src="" id="icon" alt="" style="width:36px;height:36px;border-radius:6px;display:none">
    <h1>Flip 7</h1>
  </header>

  <div class="controls">
    <input id="pdfInput" type="file" accept="application/pdf">
    <button id="extractBtn">Extract cards from PDF</button>
    <button id="shuffleBtn" disabled>Shuffle</button>
    <button id="dealBtn" disabled>Deal</button>
    <label>Players <input id="playersCount" type="number" value="2" min="2" max="8" style="width:64px"></label>
  </div>

  <div id="status">Selecione o PDF (ex.: Flip_7_HDPNP.pdf) e clique em Extract cards from PDF.</div>

  <div id="pages" aria-live="polite"></div>

  <div class="players" id="playersArea"></div>

  <footer><small>Abra o site, extraia as cartas do PDF, clique Shuffle e Deal. Depois de instalar como PWA, o app funcionará offline (após o primeiro acesso online).</small></footer>

<!-- PDF.js via CDN -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.8.162/pdf.min.js"></script>
<script>
if(window['pdfjsLib']){
  pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.8.162/pdf.worker.min.js';
} else {
  document.getElementById('status').textContent = 'Erro: PDF.js não carregou. Verifique conexão.';
}

const pdfInput = document.getElementById('pdfInput');
const extractBtn = document.getElementById('extractBtn');
const pagesDiv = document.getElementById('pages');
const status = document.getElementById('status');
const shuffleBtn = document.getElementById('shuffleBtn');
const dealBtn = document.getElementById('dealBtn');
const playersCount = document.getElementById('playersCount');
const playersArea = document.getElementById('playersArea');

let cardImages = [];

async function renderPageToImage(pdf, pageNum, scale=1.5){
  const page = await pdf.getPage(pageNum);
  const viewport = page.getViewport({scale});
  const canvas = document.createElement('canvas');
  canvas.width = viewport.width;
  canvas.height = viewport.height;
  const ctx = canvas.getContext('2d');
  await page.render({canvasContext: ctx, viewport}).promise;
  return canvas.toDataURL('image/png');
}

extractBtn.addEventListener('click', async ()=>{
  const file = pdfInput.files[0];
  if(!file){ status.textContent = 'Selecione um arquivo PDF primeiro.'; return; }
  status.textContent = 'Lendo PDF — aguarde...';
  pagesDiv.innerHTML = '';
  playersArea.innerHTML = '';
  cardImages = [];
  shuffleBtn.disabled = true;
  dealBtn.disabled = true;
  try {
    const arrayBuf = await file.arrayBuffer();
    const pdf = await pdfjsLib.getDocument({data: arrayBuf}).promise;
    const nPages = pdf.numPages;
    status.textContent = `PDF carregado: ${nPages} página(s). Renderizando...`;
    const limit = Math.min(nPages, 500);
    for(let i=1;i<=limit;i++){
      status.textContent = `Renderizando página ${i}/${limit}...`;
      try{
        const dataUrl = await renderPageToImage(pdf, i, 1.5);
        cardImages.push(dataUrl);
        const img = document.createElement('img');
        img.src = dataUrl;
        img.className = 'thumb';
        img.alt = `Card ${i}`;
        pagesDiv.appendChild(img);
      }catch(e){
        console.warn('erro renderizando', i, e);
      }
      await new Promise(r=>setTimeout(r, 50));
    }
    status.textContent = `Feito — ${cardImages.length} imagens geradas. Clique Shuffle e depois Deal.`;
    shuffleBtn.disabled = false;
    dealBtn.disabled = false;
  } catch(err){
    console.error(err);
    status.textContent = 'Erro ao processar o PDF: ' + (err && err.message ? err.message : err);
  }
});

function renderThumbs(list){
  pagesDiv.innerHTML = '';
  list.forEach(src=>{
    const img = document.createElement('img');
    img.src = src;
    img.className = 'thumb';
    pagesDiv.appendChild(img);
  });
}
function shuffleArray(array){
  for(let i = array.length -1; i>0; i--){
    const j = Math.floor(Math.random()*(i+1));
    [array[i], array[j]] = [array[j], array[i]];
  }
}
shuffleBtn.addEventListener('click', ()=>{
  shuffleArray(cardImages);
  renderThumbs(cardImages);
});
dealBtn.addEventListener('click', ()=>{
  const nPlayers = Math.max(2, Math.min(8, parseInt(playersCount.value) || 2));
  playersArea.innerHTML = '';
  const piles = Array.from({length:nPlayers}, ()=>[]);
  let idx = 0;
  for(const c of cardImages){
    piles[idx % nPlayers].push(c);
    idx++;
  }
  piles.forEach((pile,i)=>{
    const container = document.createElement('div');
    container.className = 'pile';
    const h = document.createElement('h3');
    h.textContent = `Player ${i+1} — ${pile.length} cards`;
    container.appendChild(h);
    const list = document.createElement('div');
    list.className = 'cardlist';
    pile.forEach(card=>{
      const img = document.createElement('img');
      img.src = card;
      list.appendChild(img);
    });
    container.appendChild(list);
    playersArea.appendChild(container);
  });
});

// register service worker
if('serviceWorker' in navigator){
  navigator.serviceWorker.register('/sw.js').then(()=>console.log('SW registered')).catch(e=>console.warn(e));
}
</script>
</body>
</html>
{
  "name": "Flip 7",
  "short_name": "Flip7",
  "start_url": "/index.html",
  "display": "standalone",
  "background_color": "#0f1113",
  "theme_color": "#0f1113",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
const CACHE_NAME = 'flip7-cache-v1';
const OFFLINE_URLS = [
  '/',
  '/index.html',
  '/manifest.json'
  // Não incluí pdf.js CDN aqui; o navegador vai buscá-lo. Se quiser, adicione URLs CDN específicos.
];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME).then(cache => {
      return cache.addAll(OFFLINE_URLS).catch(err=>{
        console.warn('Cache addAll failed', err);
      });
    })
  );
  self.skipWaiting();
});

self.addEventListener('activate', event => {
  event.waitUntil(self.clients.claim());
});

self.addEventListener('fetch', event => {
  const req = event.request;
  // Try network first for dynamic files (PDFs run from user selection), but fallback to cache
  event.respondWith(
    fetch(req).then(resp=>{
      // Optionally cache GET requests for future
      return resp;
    }).catch(()=>{
      return caches.match(req).then(match => match || caches.match('/index.html'));
    })
  );
});