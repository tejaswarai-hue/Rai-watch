<!doctype html>  
<html lang="en">  
<head>  
<meta charset="utf-8">  
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">  
<meta name="theme-color" content="#090909">  
<title>WATCHINTEL — Private Sourcing Desk</title>  
<style>  
:root{--bg:#090909;--panel:#141414;--panel2:#1c1b18;--gold:#c8a85b;--gold2:#ead49a;--muted:#a6a095;--line:#302b20;--green:#8cc9a1;--red:#e58b83;--white:#f5f1e8}  
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--white);font:15px -apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;padding-bottom:88px}  
header{position:sticky;top:0;z-index:5;background:rgba(9,9,9,.96);backdrop-filter:blur(14px);border-bottom:1px solid var(--line);padding:16px 16px 12px}  
.brand{display:flex;align-items:center;justify-content:space-between}.logo{font:700 22px Georgia,serif;letter-spacing:2px;color:var(--gold2)}.sub{font-size:10px;letter-spacing:2px;color:var(--muted);margin-top:4px}.pill{border:1px solid #66552d;border-radius:20px;padding:6px 9px;color:var(--gold2);font-size:10px;letter-spacing:1px}  
main{max-width:850px;margin:auto;padding:16px}.view{display:none}.view.active{display:block}.eyebrow{font-size:10px;letter-spacing:2px;color:var(--gold);text-transform:uppercase;margin:5px 0 12px}  
h1{font:26px Georgia,serif;font-weight:500;margin:4px 0 16px}h2{font:20px Georgia,serif;font-weight:500;margin:4px 0 12px}  
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.stat,.card{background:linear-gradient(145deg,#191816,#111);border:1px solid var(--line);border-radius:14px;padding:14px}.stat strong{font:26px Georgia,serif;color:var(--gold2);display:block}.stat span{font-size:11px;color:var(--muted)}  
.actions{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0}.btn{background:var(--gold);color:#17130a;border:0;border-radius:10px;padding:12px 15px;font-weight:700;font-size:13px;cursor:pointer}.btn.secondary{background:#211e17;color:var(--gold2);border:1px solid #5c4c2a}.btn.ghost{background:transparent;border:1px solid var(--line);color:var(--white)}button:active{transform:scale(.98)}  
input,select,textarea{width:100%;background:#0e0e0d;border:1px solid #39342a;color:var(--white);border-radius:10px;padding:12px;font:14px inherit;outline:none}input:focus,select:focus,textarea:focus{border-color:var(--gold)}label{display:block;color:var(--muted);font-size:11px;margin:12px 0 6px}.row{display:flex;gap:9px}.row>*{flex:1;min-width:0}.muted{color:var(--muted)}.small{font-size:11px}.sectionhead{display:flex;justify-content:space-between;align-items:center;margin:20px 0 10px}.item{background:var(--panel);border:1px solid var(--line);border-radius:13px;padding:13px;margin:9px 0}.itemtop{display:flex;justify-content:space-between;gap:10px}.watch{font-weight:700;color:var(--gold2);font-size:15px}.meta{font-size:11px;color:var(--muted);line-height:1.6;margin-top:5px}.tag{display:inline-block;border:1px solid #554727;color:var(--gold2);border-radius:20px;padding:4px 7px;font-size:10px;margin:7px 4px 0 0}.tag.green{border-color:#355742;color:var(--green)}.tag.red{border-color:#633a35;color:var(--red)}.source{border-left:2px solid var(--gold);padding:7px 9px;margin-top:9px;color:#c8c1b3;background:#111;font-size:12px;white-space:pre-wrap;overflow-wrap:anywhere}  
nav{position:fixed;bottom:0;left:0;right:0;background:rgba(14,14,13,.97);border-top:1px solid var(--line);display:flex;justify-content:space-around;padding:9px 4px calc(9px + env(safe-area-inset-bottom));z-index:10}  
nav button{background:none;border:0;color:var(--muted);font-size:10px;padding:5px 3px;min-width:58px}nav button b{display:block;font-size:18px;font-weight:400;margin-bottom:3px}nav button.active{color:var(--gold2)}  
.notice{background:#211e17;border:1px solid #5b4b2a;border-radius:12px;padding:12px;font-size:12px;color:#d7c79f;line-height:1.5;margin:12px 0}  
.empty{text-align:center;padding:30px 12px;color:var(--muted);border:1px dashed #48402e;border-radius:13px;margin-top:12px}  
hr{border:0;border-top:1px solid var(--line);margin:16px 0}.inline{display:flex;align-items:center;gap:8px}.inline input{width:auto}  
.hidden{display:none!important}  
@media(min-width:650px){.grid{grid-template-columns:repeat(4,1fr)}main{padding:24px}.stat strong{font-size:30px}}  
</style>  
</head>  
<body>  
<header><div class="brand"><div><div class="logo">WATCHINTEL</div><div class="sub">PRIVATE GLOBAL SOURCING DESK</div></div><div class="pill">PERSONAL WORKSPACE</div></div></header>  
<main>  
<section id="home" class="view active">  
 <div class="eyebrow">Overview</div><h1>Your demand intelligence desk.</h1>  
 <div class="grid">  
  <div class="stat"><strong id="sTotal">0</strong><span>Captured messages</span></div>  
  <div class="stat"><strong id="sBuyers">0</strong><span>Buying requirements</span></div>  
  <div class="stat"><strong id="sUrgent">0</strong><span>Urgent requirements</span></div>  
  <div class="stat"><strong id="sDealers">0</strong><span>Dealer identities</span></div>  
 </div>  
 <div class="actions"><button class="btn" onclick="show('capture')">＋ Capture inquiry</button><button class="btn secondary" onclick="show('import')">Import WhatsApp export</button></div>  
 <div class="sectionhead"><h2>Latest requirements</h2><button class="btn ghost" onclick="show('finder')">Find buyers</button></div>  
 <div id="recent"></div>  
 <div class="notice">Prototype note: this version imports WhatsApp chat-export text/CSV files and manually pasted messages. It does not silently read WhatsApp or connect to your groups.</div>  
</section>  
<section id="finder" class="view">  
 <div class="eyebrow">Search intelligence</div><h1>Find a buyer.</h1>  
 <input id="q" placeholder="Search brand, model, reference, dealer, city…" oninput="renderRequirements()">  
 <div class="row"><select id="brandFilter" onchange="renderRequirements()"><option value="">All brands</option><option>Rolex</option><option>Patek Philippe</option><option>Audemars Piguet</option><option>Richard Mille</option><option>Vacheron Constantin</option><option>Other</option></select><select id="statusFilter" onchange="renderRequirements()"><option value="">All intents</option><option value="BUY">Buying</option><option value="SELL">Selling offers</option><option value="REVIEW">Needs review</option></select></div>  
 <div class="sectionhead"><h2>Matching records</h2><span class="muted small" id="resultCount">0 results</span></div><div id="results"></div>  
</section>  
<section id="capture" class="view">  
 <div class="eyebrow">Quick intake</div><h1>Capture a message.</h1>  
 <label>Paste WhatsApp message</label><textarea id="messageText" rows="5" placeholder="Example: Need Daytona 126500 black dial full set, Dubai, best price…"></textarea>  
 <div class="row"><div><label>Dealer / sender</label><input id="sender" placeholder="Dealer name"></div><div><label>WhatsApp group</label><input id="group" placeholder="Group name"></div></div>  
 <label>Message date (optional)</label><input id="msgDate" type="datetime-local">  
 <div class="actions"><button class="btn" onclick="captureMessage()">Analyse & save</button><button class="btn ghost" onclick="clearCapture()">Clear</button></div>  
 <div id="captureResult"></div>  
</section>  
<section id="import" class="view">  
 <div class="eyebrow">Bulk intake</div><h1>Import WhatsApp history.</h1>  
 <div class="notice">On iPhone: open a WhatsApp group → tap the group name → Export Chat → choose Without Media → save the .txt file to Files. Then select it below. Imports are processed in this browser.</div>  
 <label>Choose .txt or .csv export</label><input id="fileInput" type="file" accept=".txt,.csv,text/plain,text/csv">  
 <div class="actions"><button class="btn" onclick="importFile()">Import messages</button></div>  
 <div id="importResult" class="muted small"></div>  
 <hr><h2>How import works</h2><p class="muted small">The prototype recognises common WhatsApp export timestamps and sender prefixes. It uses conservative keyword/reference extraction. Messages without a clear buying intent are kept as review or non-buying records, not silently treated as buyers.</p>  
</section>  
<section id="dealers" class="view">  
 <div class="eyebrow">Network intelligence</div><h1>Dealer directory.</h1>  
 <input id="dealerQ" placeholder="Search dealer or group…" oninput="renderDealers()">  
 <div id="dealerList"></div>  
</section>  
<section id="settings" class="view">  
 <div class="eyebrow">Workspace controls</div><h1>Data & privacy.</h1>  
 <div class="card"><h2>Local prototype storage</h2><p class="muted small">Your imported data is stored in this browser on this device using local storage. It is not synced to a cloud database and will not automatically appear on another device. Avoid importing sensitive information on a shared device.</p><button class="btn secondary" onclick="downloadBackup()">Export backup JSON</button></div>  
 <div class="card" style="margin-top:12px"><h2>Reset workspace</h2><p class="muted small">Permanently clears records saved by this prototype in this browser.</p><button class="btn ghost" onclick="resetData()">Delete all local data</button></div>  
 <div class="notice">AI note: this first prototype uses transparent rule-based extraction, not a connected AI service. Reference numbers, watch variants and dealer identity should be checked before acting on a lead.</div>  
</section>  
</main>  
<nav>  
 <button class="active" data-view="home" onclick="show('home')"><b>⌂</b>Home</button>  
 <button data-view="finder" onclick="show('finder')"><b>⌕</b>Watch Finder</button>  
 <button data-view="capture" onclick="show('capture')"><b>＋</b>Capture</button>  
 <button data-view="dealers" onclick="show('dealers')"><b>♙</b>Dealers</button>  
 <button data-view="settings" onclick="show('settings')"><b>⚙</b>Settings</button>  
</nav>  
<script>  
const KEY='watchintel_v1';  
let records=JSON.parse(localStorage.getItem(KEY)||'[]');  
function save(){localStorage.setItem(KEY,JSON.stringify(records));updateStats();renderRequirements();renderDealers();renderRecent()}  
function show(id){document.querySelectorAll('.view').forEach(x=>x.classList.toggle('active',x.id===id));document.querySelectorAll('nav button').forEach(x=>x.classList.toggle('active',x.dataset.view===id));if(id==='finder')renderRequirements();if(id==='dealers')renderDealers();window.scrollTo(0,0)}  
function classify(t){let s=t.toLowerCase();let buy=/\b(need|looking for|lf|wtb|want to buy|buying|buyer|require|required|wanted|searching for|anyone have|anyone got|urgently|urgent)\b/.test(s);let sell=/\b(available|for sale|wts|selling|have this|offer|stock|in hand)\b/.test(s);if(buy&&!sell)return 'BUY';if(sell&&!buy)return 'SELL';if(buy&&sell)return 'REVIEW';return 'REVIEW'}  
function extract(t){  
 let s=t.toLowerCase(), brand='Other', model='',ref='',dial='',material='',condition='',set='',location='',budget='',currency='',urgency=/\b(urgent|urgently|immediate|asap|ready buyer)\b/i.test(t);  
 const brands=[['Rolex',/rolex/],['Patek Philippe',/patek|nautilus|aquanaut/],['Audemars Piguet',/audemars|\bap\b|royal oak/],['Richard Mille',/richard mille|\brm\s?\d/],['Vacheron Constantin',/vacheron|overseas/]];  
 for(const [b,re] of brands)if(re.test(s)){brand=b;break}  
 const models=['Daytona','Submariner','GMT-Master II','Datejust','Day-Date','Sky-Dweller','Nautilus','Aquanaut','Royal Oak','Royal Oak Offshore','Overseas'];  
 for(const m of models)if(s.includes(m.toLowerCase())){model=m;break}  
 let m=t.match(/\b\d{4,6}[A-Z]{0,3}(?:[-/]\d{2,4})?\b/i);if(m)ref=m[0].toUpperCase();  
 if(/black|blk/i.test(t))dial='Black';else if(/blue|blu/i.test(t))dial='Blue';else if(/green|grn/i.test(t))dial='Green';else if(/white|wht/i.test(t))dial='White';else if(/silver/i.test(t))dial='Silver';  
 if(/steel|stainless/i.test(t))material='Steel';else if(/rose gold/i.test(t))material='Rose gold';else if(/yellow gold/i.test(t))material='Yellow gold';else if(/white gold/i.test(t))material='White gold';else if(/platinum/i.test(t))material='Platinum';  
 if(/full set|complete set|box and papers/i.test(t))set='Full set';else if(/watch only/i.test(t))set='Watch only';  
 if(/unworn|brand new|new sticker/i.test(t))condition='Unworn / new';else if(/used|pre.?owned/i.test(t))condition='Pre-owned';  
 let loc=['Dubai','London','Hong Kong','Singapore','New York','Geneva','Mumbai','Delhi','Tokyo','Jabalpur'];  
 for(const l of loc)if(s.includes(l.toLowerCase())){location=l;break}  
 let money=t.match(/(?:USD|USDT|EUR|GBP|AED|INR|HKD|SGD|\$|€|£|₹)\s?\d[\d,.]*/i);if(money){budget=money[0];currency=(money[0].match(/USD|USDT|EUR|GBP|AED|INR|HKD|SGD|\$|€|£|₹/i)||[])[0]||''}  
 return {brand,model,ref,dial,material,condition,set,location,budget,currency,urgency}  
}  
function addRecord(text,sender='',group='',date=''){  
 let x=extract(text),intent=classify(text),id=(crypto.randomUUID?crypto.randomUUID():String(Date.now()+Math.random()));  
 records.unshift({id,text,sender:sender.trim()||'Unknown sender',group:group.trim()||'Unknown group',date:date||new Date().toISOString(),intent,...x,status:intent==='BUY'?'Active':intent==='SELL'?'Offer':'Review'});  
 save();return records[0]  
}  
function captureMessage(){let t=document.getElementById('messageText').value.trim();if(!t){alert('Paste a message first.');return}let dVal=document.getElementById('msgDate').value;let r=addRecord(t,document.getElementById('sender').value,document.getElementById('group').value,dVal?new Date(dVal).toISOString():'');document.getElementById('captureResult').innerHTML=card(r);document.getElementById('messageText').value=''}  
function clearCapture(){['messageText','sender','group','msgDate'].forEach(id=>document.getElementById(id).value='');document.getElementById('captureResult').innerHTML=''}  
function parseWhatsApp(txt){let lines=txt.replace(/\r/g,'').split('\n'),out=[],cur=null;const re=/^\[?(\d{1,2}[./-]\d{1,2}[./-]\d{2,4}),?\s+(\d{1,2}:\d{2}(?::\d{2})?(?:\s?[AP]M)?)\]?\s?[-–]\s?(.*?):\s(.*)$/i;for(let line of lines){let m=line.match(re);if(m){if(cur)out.push(cur);cur={date:m[1]+' '+m[2],sender:m[3],text:m[4]}}else if(cur&&line.trim())cur.text+='\n'+line}if(cur)out.push(cur);return out}  
async function importFile(){let f=document.getElementById('fileInput').files[0];if(!f){alert('Choose a .txt or .csv file first.');return}let txt=await f.text(),msgs=parseWhatsApp(txt);if(!msgs.length){document.getElementById('importResult').textContent='No recognisable WhatsApp text messages found. Try a standard WhatsApp .txt export. CSV imports are currently treated as text and may need formatting.';return}let group=prompt('Enter the WhatsApp group name for this export:')||'Imported group';let count=0;for(let m of msgs){addRecord(m.text,m.sender,group,m.date);count++}document.getElementById('importResult').textContent=`Imported ${count} messages from ${f.name}. Check the Review queue for uncertain classifications.`;document.getElementById('fileInput').value=''}  
function fmtDate(d){let dt=new Date(d);return isNaN(dt.getTime())?String(d||''):dt.toLocaleString()}  
function fmtShortDate(d){let dt=new Date(d);return isNaN(dt.getTime())?String(d||''):dt.toLocaleDateString()}  
function card(r){let title=[r.brand,r.model,r.ref].filter(Boolean).join(' · ')||'Unidentified watch inquiry';let tag=r.intent==='BUY'?'<span class="tag green">BUYING</span>':r.intent==='SELL'?'<span class="tag red">SELLING OFFER</span>':'<span class="tag">REVIEW</span>';return `<div class="item"><div class="itemtop"><div class="watch">${esc(title)}</div>${tag}</div><div class="meta">${esc(r.sender)} · ${esc(r.group)}<br>${esc(fmtDate(r.date))}${r.location?' · '+esc(r.location):''}</div><div>${r.urgency?'<span class="tag red">URGENT</span>':''}${r.dial?'<span class="tag">'+esc(r.dial)+' dial</span>':''}${r.set?'<span class="tag">'+esc(r.set)+'</span>':''}${r.budget?'<span class="tag">'+esc(r.budget)+'</span>':''}</div><div class="source">${esc(r.text)}</div><div class="actions"><button class="btn secondary" onclick="changeStatus('${r.id}')">Change status</button><button class="btn ghost" onclick="deleteRecord('${r.id}')">Delete</button></div></div>`}  
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}  
function renderRecent(){document.getElementById('recent').innerHTML=records.filter(r=>r.intent==='BUY').slice(0,4).map(card).join('')||'<div class="empty">No requirements yet. Import a WhatsApp export or capture your first inquiry.</div>'}  
function renderRequirements(){let q=(document.getElementById('q')?.value||'').toLowerCase(),b=document.getElementById('brandFilter')?.value||'',st=document.getElementById('statusFilter')?.value||'';let a=records.filter(r=>(!q||[r.text,r.sender,r.group,r.brand,r.model,r.ref,r.location].join(' ').toLowerCase().includes(q))&&(!b||r.brand===b)&&(!st||r.intent===st));document.getElementById('results').innerHTML=a.slice(0,150).map(card).join('')||'<div class="empty">No matching records found.</div>';document.getElementById('resultCount').textContent=a.length+' results'}  
function renderDealers(){let q=(document.getElementById('dealerQ')?.value||'').toLowerCase(),map={};records.forEach(r=>{let k=r.sender;map[k]??={name:k,groups:new Set(),count:0,buy:0,last:r.date};map[k].groups.add(r.group);map[k].count++;if(r.intent==='BUY')map[k].buy++;if(new Date(r.date)>new Date(map[k].last))map[k].last=r.date});let a=Object.values(map).filter(d=>(d.name+' '+[...d.groups].join(' ')).toLowerCase().includes(q)).sort((x,y)=>y.buy-x.buy);document.getElementById('dealerList').innerHTML=a.map(d=>`<div class="item"><div class="watch">${esc(d.name)}</div><div class="meta">${d.buy} buying requirements · ${d.count} messages · ${d.groups.size} groups<br>Last seen: ${esc(fmtShortDate(d.last))}<br>${[...d.groups].map(esc).join(', ')}</div></div>`).join('')||'<div class="empty">Dealer profiles appear as messages are imported.</div>'}  
function changeStatus(id){let r=records.find(x=>x.id===id);if(!r)return;let v=prompt('Enter status: Active, Sourced, Closed, Stale, Offer, Review',r.status);if(v){r.status=v;save()}}  
function deleteRecord(id){if(confirm('Delete this captured message?')){records=records.filter(x=>x.id!==id);save()}}  
function updateStats(){document.getElementById('sTotal').textContent=records.length;document.getElementById('sBuyers').textContent=records.filter(r=>r.intent==='BUY').length;document.getElementById('sUrgent').textContent=records.filter(r=>r.intent==='BUY'&&r.urgency).length;document.getElementById('sDealers').textContent=new Set(records.map(r=>r.sender)).size}  
function downloadBackup(){let blob=new Blob([JSON.stringify(records,null,2)],{type:'application/json'}),a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='watchintel-backup.json';a.click();URL.revokeObjectURL(a.href)}  
function resetData(){if(confirm('Delete every WatchIntel record stored in this browser? This cannot be undone.')){records=[];save()}}  
updateStats();renderRecent();renderRequirements();renderDealers();  
</script>  
</body></html>  
