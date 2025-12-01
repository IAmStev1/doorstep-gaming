# doorstep-gaming
video game rental 
i love video games and wish to share that passion
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>DoorstepGaming — Condo Game Rentals</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0f1724; --card:#0b1220; --muted:#9aa4b2; --accent:#00c2a8; --danger:#ff6b6b;
    --glass: rgba(255,255,255,0.03);
    font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    color-scheme: dark;
  }
  *{box-sizing:border-box}
  body{
    margin:0; background:linear-gradient(180deg,var(--bg),#07101a 120%);
    color:#e6eef6; min-height:100vh; padding:28px;
  }
  .container{max-width:1100px;margin:0 auto;}
  header{display:flex;gap:16px;align-items:center;margin-bottom:18px}
  .logo{background:linear-gradient(90deg,#00c2a8,#2de6c9);color:#022224;font-weight:700;padding:10px 14px;border-radius:10px;font-size:18px;}
  h1{margin:0;font-size:20px}
  p.subtitle{margin:0;color:var(--muted);font-size:13px}
  .grid{display:grid;grid-template-columns:1fr 420px;gap:18px;margin-top:18px}
  .card{background:var(--card);border-radius:12px;padding:14px;box-shadow:0 6px 18px rgba(2,6,10,0.6)}
  .small{font-size:13px;color:var(--muted)}
  table{width:100%;border-collapse:collapse;margin-top:8px}
  th,td{padding:8px 10px;text-align:left;border-bottom:1px dashed rgba(255,255,255,0.03);font-size:13px}
  th{color:var(--muted);font-weight:600}
  .tag{display:inline-block;padding:4px 8px;border-radius:999px;font-size:12px;background:var(--glass);color:var(--muted)}
  .popular{background:linear-gradient(90deg,#ffd86b,#ff9f43);color:#2b1600;font-weight:700}
  .btn{display:inline-block;padding:8px 10px;border-radius:8px;background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.03);cursor:pointer}
  .btn-primary{background:linear-gradient(90deg,var(--accent),#3be8c7);color:#022224;border:none}
  .muted{color:var(--muted)}
  .controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
  input[type="text"], input[type="number"], select{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px;border-radius:8px;color:inherit;width:100%}
  .row{display:flex;gap:8px}
  .col{flex:1}
  .right{display:flex;gap:8px;align-items:center;justify-content:flex-end}
  footer{margin-top:18px;color:var(--muted);font-size:13px;text-align:center}
  .status-available{color:#8fe78f;font-weight:700}
  .status-rented{color:#ffd86b;font-weight:700}
  .danger{color:var(--danger)}
  .input-inline{display:flex;gap:6px;align-items:center}
  .tiny{font-size:12px;padding:6px 8px;border-radius:6px}
  .export{margin-top:8px;text-align:right}
  @media (max-width:980px){ .grid{grid-template-columns:1fr} }
</style>
</head>
<body>
<div class="container">
  <header>
    <div class="logo">DoorstepGaming</div>
    <div>
      <h1>DoorstepGaming — Condo game rental</h1>
      <p class="subtitle">Rent Nintendo Switch & Xbox games. $1.50/wk (regular) — $3/wk (popular). Delivery inside condo +$1. Deposit: $15. Contact: <a href="mailto:patelyogi15@gmail.com" style="color:var(--accent)">patelyogi15@gmail.com</a></p>
    </div>
    <div style="margin-left:auto" class="small muted">Cash only • Min 1 wk — Max 6 wks</div>
  </header>

  <div class="grid">
    <!-- Left: Spreadsheet / Inventory -->
    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div>
          <strong>Inventory & Rentals</strong><div class="small muted">Interactive table — edit, rent, return, export CSV</div>
        </div>
        <div class="controls">
          <input id="searchBox" placeholder="Search title or platform" style="width:240px" />
          <select id="filterStatus">
            <option value="all">All statuses</option>
            <option value="available">Available</option>
            <option value="rented">Rented</option>
          </select>
          <button class="btn" id="exportCSV">Export CSV</button>
        </div>
      </div>

      <table id="gamesTable" style="margin-top:12px">
        <thead>
          <tr>
            <th style="width:32%">Title</th>
            <th>Platform</th>
            <th>Price/wk</th>
            <th>Status</th>
            <th>Due in</th>
            <th style="width:150px">Actions</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>

      <div style="margin-top:10px;display:flex;gap:8px;align-items:center">
        <input id="newTitle" placeholder="Game title" />
        <select id="newPlatform" style="width:120px">
          <option>Switch</option>
          <option>Xbox</option>
          <option>Other</option>
        </select>
        <label class="input-inline"><input type="checkbox" id="newPopular" /> Popular</label>
        <button class="btn btn-primary" id="addGame">Add Game</button>
      </div>
      <div class="small muted" style="margin-top:10px">Tip: mark a game as Popular to charge $3/week. Regular is $1.50/week. Deposit $15 per game.</div>
    </div>

    <!-- Right: Rental form / summary -->
    <div class="card">
      <div><strong>Rent a Game</strong><div class="small muted">Select a game and fill rental details</div></div>
      <div style="margin-top:12px">
        <label class="small muted">Selected game</label>
        <select id="selectGame" style="width:100%;margin-top:6px"></select>

        <div style="margin-top:12px" class="row">
          <div class="col">
            <label class="small muted">Duration (weeks)</label>
            <select id="weeks" style="margin-top:6px">
              <option>1</option><option>2</option><option>3</option><option>4</option><option>5</option><option>6</option>
            </select>
          </div>
          <div class="col">
            <label class="small muted">Delivery</label>
            <select id="delivery" style="margin-top:6px">
              <option value="meetup">Meetup (Block C) — Free</option>
              <option value="home">Home delivery (within condo) — $1</option>
            </select>
          </div>
        </div>

        <div style="margin-top:12px">
          <label class="small muted">Payment collected (cash)</label>
          <select id="cashCollected" style="margin-top:6px">
            <option value="no">No — to collect on delivery</option>
            <option value="yes">Yes — collected</option>
          </select>
        </div>

        <div style="margin-top:12px;display:flex;gap:8px;align-items:center">
          <button class="btn btn-primary" id="confirmRent">Confirm Rent</button>
          <button class="btn" id="clearSelection">Clear</button>
        </div>

        <div style="margin-top:12px">
          <div class="small muted">Rental summary</div>
          <div style="margin-top:6px;padding:10px;border-radius:10px;background:rgba(255,255,255,0.02)">
            <div><strong id="summaryTitle">—</strong> <span id="summaryTag" class="tag" style="margin-left:8px"></span></div>
            <div class="small muted" id="summaryPlatform"></div>
            <div style="margin-top:8px">
              <div class="small muted">Rental cost: <span id="rentalCost">$0.00</span></div>
              <div class="small muted">Delivery fee: <span id="deliveryFee">$0.00</span></div>
              <div class="small muted">Deposit: <span id="depositAmt">$15.00</span></div>
              <div style="margin-top:6px"><strong>Total due now (cash): <span id="totalNow">$0.00</span></strong></div>
              <div class="small muted" id="dueDateText"></div>
            </div>
          </div>
        </div>

        <div style="margin-top:16px">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div><strong>Active rentals</strong><div class="small muted">Quick list</div></div>
            <div><button class="btn" id="exportRentals">Export Rentals CSV</button></div>
          </div>
          <table style="margin-top:8px">
            <thead>
              <tr><th>Title</th><th>Due Date</th><th>Weeks</th><th>Delivery</th><th>Cash</th><th></th></tr>
            </thead>
            <tbody id="rentalsList"></tbody>
          </table>
        </div>

        <div style="margin-top:12px" class="small muted">Note: A $15 deposit is required for each game. If the game is returned damaged, the deposit will be taken. Damage must be recorded when returning.</div>
      </div>
    </div>
  </div>

  <footer>
    <div>Built for DoorstepGaming — contact <a href="mailto:patelyogi15@gmail.com" style="color:var(--accent)">patelyogi15@gmail.com</a></div>
  </footer>
</div>

<script>
/*
 DoorstepGaming interactive single-file app
 - Inventory and rentals are stored in localStorage under keys 'dg_inventory' and 'dg_rentals'
 - Pricing: regular = 1.5/wk, popular = 3/wk, deposit = 15, delivery +1 for condo
 - Min 1 wk, max 6 weeks enforced
*/

// Utilities
const $ = id => document.getElementById(id);
const money = v => '$' + Number(v).toFixed(2);
const TODAY = () => new Date();

// initial sample data
const SAMPLE_GAMES = [
  { id: genId(), title: "Mario Kart 8 Deluxe", platform: "Switch", popular: true, status: "available", rentedUntil: null },
  { id: genId(), title: "Zelda: Breath of the Wild", platform: "Switch", popular: true, status: "available", rentedUntil: null },
  { id: genId(), title: "FIFA 24", platform: "Xbox", popular: false, status: "available", rentedUntil: null },
  { id: genId(), title: "Forza Horizon 5", platform: "Xbox", popular: false, status: "available", rentedUntil: null },
  { id: genId(), title: "Indie Puzzle Pack", platform: "Switch", popular: false, status: "available", rentedUntil: null }
];

const KEYS = {
  inventory: 'dg_inventory_v1',
  rentals: 'dg_rentals_v1'
}
const PRICING = { regular: 1.5, popular: 3, deposit: 15, delivery: 1 }

// state
let inventory = load(KEYS.inventory) || SAMPLE_GAMES;
let rentals = load(KEYS.rentals) || [];

function genId(){ return 'g_' + Math.random().toString(36).slice(2,9) }

// storage helpers
function save(key, data){ localStorage.setItem(key, JSON.stringify(data)) }
function load(key){ try { return JSON.parse(localStorage.getItem(key)) } catch(e){ return null } }

// formatting
function daysBetween(a,b){ return Math.ceil((b - a)/(1000*60*60*24)) }
function addWeeks(date, weeks){
  let d = new Date(date); d.setDate(d.getDate() + (7*weeks)); return d;
}
function prettyDate(d){ if(!d) return '-'; let dt=new Date(d); return dt.toLocaleDateString(); }

// render functions
function renderTable(){
  const tbody = document.querySelector('#gamesTable tbody');
  tbody.innerHTML = '';
  const q = $('searchBox').value.trim().toLowerCase();
  const statusFilter = $('filterStatus').value;

  inventory.forEach(g => {
    if(q){
      if(!(g.title.toLowerCase().includes(q) || g.platform.toLowerCase().includes(q))) return;
    }
    if(statusFilter !== 'all' && g.status !== statusFilter) return;
    const tr = document.createElement('tr');

    const pricePerWeek = g.popular ? PRICING.popular : PRICING.regular;
    const dueText = g.status === 'rented' && g.rentedUntil ? computeDueText(g.rentedUntil) : '-';

    tr.innerHTML = `
      <td>
        <div style="display:flex;gap:10px;align-items:center">
          <div>
            <div style="font-weight:600">${escapeHtml(g.title)}</div>
            <div class="small muted">${escapeHtml(g.platform)}</div>
          </div>
        </div>
      </td>
      <td>${escapeHtml(g.platform)}</td>
      <td>${money(pricePerWeek)}/wk ${g.popular ? '<span class="tag popular" style="margin-left:6px">POPULAR</span>':''}</td>
      <td>${g.status === 'available' ? '<span class="status-available">Available</span>' : '<span class="status-rented">Rented</span>'}</td>
      <td>${dueText}</td>
      <td>
        ${g.status === 'available' ? `<button class="tiny btn" data-act="rent" data-id="${g.id}">Rent</button>` : `<button class="tiny btn" data-act="return" data-id="${g.id}">Return</button>`}
        <button class="tiny btn" data-act="edit" data-id="${g.id}">Edit</button>
        <button class="tiny btn danger" data-act="delete" data-id="${g.id}">Delete</button>
      </td>
    `;
    tbody.appendChild(tr);
  });

  // attach handlers
  tbody.querySelectorAll('button').forEach(b => {
    b.addEventListener('click', e => {
      const act = b.dataset.act, id = b.dataset.id;
      if(act === 'rent') openRentFor(id);
      if(act === 'return') openReturnFor(id);
      if(act === 'edit') editGame(id);
      if(act === 'delete') {
        if(confirm('Delete this game from inventory?')) {
          inventory = inventory.filter(x=>x.id!==id);
          save(KEYS.inventory, inventory); renderTable(); renderSelectors(); renderRentals();
        }
      }
    })
  })
}

function computeDueText(dueIso){
  const due = new Date(dueIso);
  const now = new Date();
  const days = daysBetween(now, due);
  if(days <= 0) return 'Due today / overdue';
  if(days < 7) return `${days} day(s)`;
  const w = Math.ceil(days/7);
  return `${w} week(s) (${prettyDate(due)})`;
}

function renderSelectors(){
  const sel = $('selectGame');
  sel.innerHTML = '<option value="">-- choose a game --</option>';
  inventory.filter(g=>g.status==='available').forEach(g=>{
    const opt = document.createElement('option');
    opt.value = g.id;
    opt.textContent = `${g.title} — ${g.platform} ${g.popular ? '(Popular)' : ''}`;
    sel.appendChild(opt);
  });

  // also populate the simple dropdown in the table add/edit if needed
}

// rentals list
function renderRentals(){
  const tbody = $('rentalsList');
  tbody.innerHTML = '';
  rentals.forEach(r=>{
    const due = prettyDate(r.dueDate);
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${escapeHtml(r.title)}</td>
      <td>${due}</td>
      <td>${r.weeks}</td>
      <td>${r.delivery}</td>
      <td>${r.cashCollected ? 'Yes' : 'No'}</td>
      <td>
        <button class="tiny btn" data-act="return" data-id="${r.id}">Return</button>
      </td>
    `;
    tbody.appendChild(tr);
  });

  tbody.querySelectorAll('button').forEach(b=>{
    b.addEventListener('click', () => {
      const id = b.dataset.id;
      openReturnFor(id); // id might be rental id
    })
  });
}

// create or edit game
function addGameFromForm(){
  const title = $('newTitle').value.trim();
  if(!title){ alert('Please enter game title'); return; }
  const platform = $('newPlatform').value;
  const popular = $('newPopular').checked;
  const g = { id: genId(), title, platform, popular, status: 'available', rentedUntil: null };
  inventory.unshift(g);
  save(KEYS.inventory, inventory);
  $('newTitle').value=''; $('newPopular').checked=false;
  renderTable(); renderSelectors();
}

// open rent flow for a game id (could be from inventory id or rental id)
function openRentFor(id){
  // if id corresponds to a rental, open return flow
  const game = inventory.find(g=>g.id===id);
  if(!game){
    alert('Game not found.');
    return;
  }
  $('selectGame').value = game.id;
  updateSummary();
  window.scrollTo({top:0, behavior:'smooth'});
}

// open return flow for a game (when rented). The id could be inventory id or rental id
function openReturnFor(id){
  // find rental by game id
  let rental = rentals.find(r=>r.gameId === id) || rentals.find(r=>r.id===id);
  if(!rental){
    // maybe user clicked 'Return' in inventory on a rented game -> find rental
    const g = inventory.find(x=>x.id===id);
    if(g && g.status==='rented'){
      rental = rentals.find(r=>r.gameId===g.id);
    }
  }
  if(!rental){ alert('Active rental not found for this game.'); return; }
  // show prompt to return
  const damage = confirm(`Return "${rental.title}". Is the game damaged? (OK = damaged — deposit will be taken)`);
  // process return
  // set inventory status to available
  inventory = inventory.map(g => {
    if(g.id === rental.gameId) {
      g.status = 'available';
      g.rentedUntil = null;
    }
    return g;
  });
  // remove rental
  rentals = rentals.filter(r=>r.id !== rental.id);
  // if damaged, note deposit taken (in real system you'd log this)
  if(damage){
    alert('Deposit of $' + PRICING.deposit + ' will be taken to cover damage.');
    // For bookkeeping: we could append a record. For now we just alert.
  } else {
    alert('Thanks — return recorded. Deposit released.');
  }
  save(KEYS.inventory, inventory); save(KEYS.rentals, rentals);
  renderTable(); renderSelectors(); renderRentals();
}

// confirm rent
function confirmRent(){
  const selectedId = $('selectGame').value;
  if(!selectedId){ alert('Choose a game to rent.'); return; }
  const weeks = Number($('weeks').value);
  if(isNaN(weeks) || weeks < 1 || weeks > 6){ alert('Duration must be 1 to 6 weeks'); return; }
  const deliveryOpt = $('delivery').value;
  const cash = $('cashCollected').value === 'yes';

  const game = inventory.find(g=>g.id===selectedId);
  if(!game) return alert('Selected game not available.');

  // compute costs
  const pper = game.popular ? PRICING.popular : PRICING.regular;
  const rentalCost = pper * weeks;
  const deliveryFee = (deliveryOpt === 'home') ? PRICING.delivery : 0;
  const deposit = PRICING.deposit;
  const totalNow = rentalCost + deliveryFee + deposit;

  // create rental record
  const start = new Date();
  const dueDate = addWeeks(start, weeks);
  const record = {
    id: genId(),
    gameId: game.id,
    title: game.title,
    platform: game.platform,
    weeks,
    delivery: deliveryOpt === 'home' ? 'Home (condo)' : 'Meetup (Block C)',
    startDate: start.toISOString(),
    dueDate: dueDate.toISOString(),
    rentalCost,
    deliveryFee,
    deposit,
    totalNow,
    cashCollected: cash
  };

  // update inventory
  inventory = inventory.map(g => {
    if(g.id === game.id){
      g.status = 'rented';
      g.rentedUntil = dueDate.toISOString();
    }
    return g;
  });

  rentals.unshift(record);
  save(KEYS.inventory, inventory); save(KEYS.rentals, rentals);
  renderTable(); renderSelectors(); renderRentals();
  alert(`Rented "${game.title}" for ${weeks} week(s). Total (incl deposit + delivery): ${money(totalNow)}. ${cash ? 'Cash recorded as collected.' : 'Collect cash on delivery.'}`);
  // reset selection
  $('selectGame').value = '';
  updateSummary();
}

// edit game inline
function editGame(id){
  const g = inventory.find(x=>x.id===id);
  if(!g) return;
  const newTitle = prompt('Edit title', g.title);
  if(newTitle === null) return;
  g.title = newTitle.trim() || g.title;
  const newPlat = prompt('Edit platform', g.platform);
  if(newPlat !== null) g.platform = newPlat.trim() || g.platform;
  const pop = confirm('Mark as Popular? (OK = popular, Cancel = regular)');
  g.popular = pop;
  save(KEYS.inventory, inventory); renderTable(); renderSelectors(); renderRentals();
}

// summary UI updates
function updateSummary(){
  const sel = $('selectGame');
  const id = sel.value;
  if(!id){
    $('summaryTitle').textContent = '—';
    $('summaryTag').textContent = '';
    $('summaryPlatform').textContent = '';
    $('rentalCost').textContent = money(0);
    $('deliveryFee').textContent = money(0);
    $('depositAmt').textContent = money(PRICING.deposit);
    $('totalNow').textContent = money(0);
    $('dueDateText').textContent = '';
    return;
  }
  const game = inventory.find(g=>g.id===id);
  if(!game) return;
  const weeks = Number($('weeks').value);
  const deliveryOpt = $('delivery').value;
  const pper = game.popular ? PRICING.popular : PRICING.regular;
  const rentalCost = pper * weeks;
  const deliveryFee = deliveryOpt === 'home' ? PRICING.delivery : 0;
  const deposit = PRICING.deposit;
  const total = rentalCost + deliveryFee + deposit;
  $('summaryTitle').textContent = game.title;
  $('summaryTag').textContent = game.popular ? 'Popular' : 'Regular';
  $('summaryPlatform').textContent = game.platform;
  $('rentalCost').textContent = money(rentalCost);
  $('deliveryFee').textContent = money(deliveryFee);
  $('depositAmt').textContent = money(deposit);
  $('totalNow').textContent = money(total);
  const dueDate = addWeeks(new Date(), weeks);
  $('dueDateText').textContent = `Due back: ${prettyDate(dueDate)} (${weeks} week(s))`;
}

// helpers
function escapeHtml(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;') }

// CSV export of inventory and rentals
function exportCSVInventory(){
  const rows = [['id','title','platform','popular','status','rentedUntil']];
  inventory.forEach(g => rows.push([g.id,g.title,g.platform,g.popular ? '1' : '0', g.status, g.rentedUntil || '']));
  downloadCSV(rows, 'doorstepgaming_inventory.csv');
}
function exportCSVRentals(){
  const rows = [['id','gameId','title','platform','weeks','startDate','dueDate','rentalCost','deliveryFee','deposit','totalNow','cashCollected']];
  rentals.forEach(r => rows.push([r.id, r.gameId, r.title, r.platform, r.weeks, r.startDate, r.dueDate, r.rentalCost, r.deliveryFee, r.deposit, r.totalNow, r.cashCollected ? '1':'0']));
  downloadCSV(rows, 'doorstepgaming_rentals.csv');
}
function downloadCSV(rows, filename){
  const csv = rows.map(r => r.map(c => `"${String(c).replace(/"/g,'""')}"`).join(',')).join('\n');
  const blob = new Blob([csv], {type:'text/csv'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename; a.click();
  URL.revokeObjectURL(url);
}

// events
document.getElementById('addGame').addEventListener('click', addGameFromForm);
document.getElementById('confirmRent').addEventListener('click', confirmRent);
document.getElementById('clearSelection').addEventListener('click', ()=>{
  $('selectGame').value=''; updateSummary();
});
document.getElementById('weeks').addEventListener('change', updateSummary);
document.getElementById('delivery').addEventListener('change', updateSummary);
document.getElementById('selectGame').addEventListener('change', updateSummary);
document.getElementById('searchBox').addEventListener('input', renderTable);
document.getElementById('filterStatus').addEventListener('change', renderTable);
document.getElementById('exportCSV').addEventListener('click', exportCSVInventory);
document.getElementById('exportRentals').addEventListener('click', exportCSVRentals);

// initialization
function init(){
  // ensure inventory has unique ids (in case)
  inventory = inventory.map(g => g.id ? g : {...g, id: genId()});
  save(KEYS.inventory, inventory);
  save(KEYS.rentals, rentals);
  renderTable();
  renderSelectors();
  renderRentals();
  updateSummary();
}
init();

// small autosync: mark rentals overdue and show availability accordingly (not auto-delete)
setInterval(() => {
  // if rentedUntil has passed, keep it rented but visually show overdue
  // this function can be expanded
  renderTable();
  renderRentals();
}, 60_000);

</script>
