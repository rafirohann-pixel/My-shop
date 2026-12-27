<!DOCTYPE html>

<html lang="bn">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>নকশি বাজার | ডেমো ই-কমার্স</title>

<meta name="claude:search" content="নকশি বাজার: বাংলা ডেমো অনলাইন দোকান। পণ্য খোঁজা ও ফিল্টার, উইশলিস্ট, কার্ট, কুপন, চেকআউট, অর্ডার ট্র্যাকিং ও ডেমো অ্যাডমিন প্যানেল আছে।">

<style>

/\* ===== ১. রং ও সাধারণ স্টাইল ===== \*/

:root{--main:#0f766e;--accent:#f59e0b;--bg:#f6f7f5;--card:#fff;--text:#1f2937;--muted:#6b7280;--line:#d9dedb;--soft:#ecfdf5}

body.dark{--bg:#0f1716;--card:#18221f;--text:#e5e7eb;--muted:#9ca3af;--line:#2f3d39;--soft:#1f2f2b;--main:#14867c}

\*{box-sizing:border-box;margin:0;padding:0}

body{font-family:'Hind Siliguri','Noto Sans Bengali',system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.6}

a{color:inherit;text-decoration:none}

button,input,select,textarea{font:inherit;color:var(--text)}

input,select,textarea{padding:10px;border:1px solid var(--line);border-radius:8px;background:var(--card);width:100%}

.btn{display:inline-block;cursor:pointer;border:0;border-radius:8px;padding:9px 16px;background:var(--main);color:#fff}

.btn.light{background:var(--soft);color:var(--text)}

.btn.warn{background:var(--accent);color:#1f2937;font-weight:700}

.btn:disabled{opacity:.5;cursor:not-allowed}

/\* ===== ২. হেডার ও মেনু ===== \*/

header{position:sticky;top:0;z-index:5;background:var(--card);box-shadow:0 1px 6px #0002;display:flex;flex-wrap:wrap;gap:8px;justify-content:space-between;align-items:center;padding:10px 4%}

.logo{font-size:1.35rem;font-weight:700;color:var(--main)}

nav{display:flex;flex-wrap:wrap;gap:4px;align-items:center}

nav a,nav button{padding:6px 10px;border-radius:8px;border:0;background:none;cursor:pointer}

nav a.active{background:var(--main);color:#fff}

/\* ===== ৩. পেজের অংশ ===== \*/

main{max-width:1100px;margin:0 auto;padding:20px 14px;min-height:70vh}

.hero{background:linear-gradient(135deg,#0f766e,#134e4a);color:#fff;text-align:center;padding:44px 16px;border-radius:14px}

.hero h1{font-size:2rem}

h2{margin:22px 0 12px}

.cats,.features{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}

.box{background:var(--card);border-radius:12px;padding:16px;box-shadow:0 1px 4px #0001}

.center{text-align:center}

.filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px;margin-bottom:16px}

.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:16px}

.card{display:flex;flex-direction:column;gap:6px;text-align:center;position:relative}

.pic{font-size:4.2rem;background:var(--soft);border-radius:10px;padding:10px;display:block}

.heart{position:absolute;top:22px;right:22px;border:0;background:var(--card);border-radius:50%;width:36px;height:36px;cursor:pointer}

.price{font-weight:700;color:var(--main);font-size:1.2rem}

.muted{color:var(--muted);font-size:.92rem}

.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:16px;align-items:start}

.row{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;border-bottom:1px solid var(--line);padding:10px 0}

form,.stack{display:grid;gap:10px}

.steps{display:flex;gap:6px;margin:8px 0;flex-wrap:wrap}

.steps span{padding:3px 10px;border-radius:20px;background:var(--soft);font-size:.85rem}

.steps span.on{background:var(--main);color:#fff}

.note{background:#fef3c7;color:#713f12;border-radius:8px;padding:10px;font-size:.9rem}

\#toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#111827;color:#fff;padding:10px 18px;border-radius:8px;display:none;z-index:20}

footer{text-align:center;padding:24px;color:var(--muted)}

</style>

</head>

<body>



<!-- ===== হেডার ও মেনু ===== -->

<header>

&#x20; <a class="logo" href="#home">🛍️ নকশি বাজার</a>

&#x20; <nav>

&#x20;   <a href="#home">হোম</a>

&#x20;   <a href="#shop">দোকান</a>

&#x20;   <a href="#wishlist">❤️ পছন্দ (<span id="wishCount">০</span>)</a>

&#x20;   <a href="#cart">🛒 কার্ট (<span id="cartCount">০</span>)</a>

&#x20;   <a href="#orders">📦 অর্ডার</a>

&#x20;   <a href="#admin">⚙️ অ্যাডমিন</a>

&#x20;   <a href="#about">পরিচিতি</a>

&#x20;   <button id="theme" aria-label="ডার্ক মোড">🌙</button>

&#x20; </nav>

</header>



<main id="app"></main>

<div id="toast" role="status"></div>

<footer>© ২০২৬ নকশি বাজার — শিক্ষামূলক ডেমো প্রজেক্ট। কোনো আসল বিক্রি হয় না।</footer>



<script>

// ===== ১. পণ্যের ডাটা =====

const P = (id,name,price,cat,icon,stock,info) => ({id,name,price,cat,icon,stock,info});

const defaults = \[

&#x20; P(1,"সুতি শাড়ি",950,"পোশাক","🥻",12,"আরামদায়ক সুতি কাপড়ের শাড়ি।"),

&#x20; P(2,"টি-শার্ট",350,"পোশাক","👕",30,"নরম কাপড়ের হাফ হাতা টি-শার্ট।"),

&#x20; P(3,"জিন্স প্যান্ট",890,"পোশাক","👖",15,"টেকসই ডেনিম জিন্স।"),

&#x20; P(4,"স্নিকার জুতা",1450,"পোশাক","👟",8,"হাঁটার জন্য হালকা জুতা।"),

&#x20; P(5,"হেডফোন",1200,"ইলেকট্রনিক্স","🎧",10,"স্পষ্ট শব্দের তারযুক্ত হেডফোন।"),

&#x20; P(6,"স্মার্ট ঘড়ি",1850,"ইলেকট্রনিক্স","⌚",6,"সময় ও পদক্ষেপ দেখার ঘড়ি।"),

&#x20; P(7,"কম্পিউটার মাউস",420,"ইলেকট্রনিক্স","🖱️",25,"ইউএসবি অপটিক্যাল মাউস।"),

&#x20; P(8,"কিবোর্ড",750,"ইলেকট্রনিক্স","⌨️",0,"ফুল সাইজ কিবোর্ড।"),

&#x20; P(9,"চায়ের কাপ সেট",480,"ঘর ও রান্না","☕",18,"ছয়টি কাপের সেট।"),

&#x20; P(10,"টেবিল ল্যাম্প",720,"ঘর ও রান্না","💡",9,"পড়ার টেবিলের বাতি।"),

&#x20; P(11,"রান্নার কড়াই",680,"ঘর ও রান্না","🍳",14,"ননস্টিক প্যান।"),

&#x20; P(12,"দেয়াল ঘড়ি",550,"ঘর ও রান্না","🕰️",7,"ঘর সাজানোর ঘড়ি।"),

&#x20; P(13,"গল্পের বই",250,"বই ও স্টেশনারি","📖",40,"ছোটদের গল্পের বই।"),

&#x20; P(14,"খাতা (৫টি)",200,"বই ও স্টেশনারি","📓",50,"রুল টানা খাতা।"),

&#x20; P(15,"রং পেন্সিল",180,"বই ও স্টেশনারি","🖍️",35,"২৪ রঙের সেট।"),

&#x20; P(16,"স্কুল ব্যাগ",650,"বই ও স্টেশনারি","🎒",11,"বড় পকেটসহ ব্যাগ।"),

&#x20; P(17,"ফুটবল",600,"খেলাধুলা","⚽",20,"সাইজ ৫ ফুটবল।"),

&#x20; P(18,"ক্রিকেট ব্যাট",1100,"খেলাধুলা","🏏",5,"কাঠের ব্যাট।")

&#x20; P(19,"i phone 12",200,"MOBILE",2,"i phone 12")

];



// ===== ২. ডাটা সেভ ও লোড (localStorage) =====

function load(key, fallback){ try{ return JSON.parse(localStorage.getItem("nb\_"+key)) ?? fallback; }catch(e){ return fallback; } }

function store(){ try{ for(const \[k,v] of Object.entries({products,cart,wish,orders,notes,dark})) localStorage.setItem("nb\_"+k, JSON.stringify(v)); }catch(e){} }

let products = load("products", defaults), cart = load("cart", {}), wish = load("wish", \[]),

&#x20;   orders = load("orders", \[]), notes = load("notes", {}), dark = load("dark", false);

let coupon = "", filter = {q:"", cat:"all", sort:"new", max:""};



// ===== ৩. ছোট সহায়ক ফাংশন =====

const $ = id => document.getElementById(id);

const bn = n => n.toLocaleString("bn-BD");

const tk = n => "৳" + bn(n);

const esc = s => String(s).replace(/\[\&<>"']/g, c => ({"\&":"\&amp;","<":"\&lt;",">":"\&gt;",'"':"\&quot;","'":"\&#39;"}\[c]));

const find = id => products.find(p => p.id === id);

const cats = () => \[...new Set(products.map(p => p.cat))];

function toast(msg){ const t=$("toast"); t.textContent=msg; t.style.display="block"; clearTimeout(t.timer); t.timer=setTimeout(()=>t.style.display="none",1800); }



// ===== ৪. কার্ট ও উইশলিস্ট =====

function addCart(id, qty=1){

&#x20; const p = find(id), now = cart\[id] || 0;

&#x20; if(qty > 0 \&\& now + qty > p.stock){ toast("স্টকে আর নেই"); return; }

&#x20; cart\[id] = now + qty;

&#x20; if(cart\[id] <= 0) delete cart\[id];

&#x20; if(qty > 0) toast("কার্টে যোগ হয়েছে");

&#x20; refresh();

}

function removeCart(id){ delete cart\[id]; refresh(); }

function toggleWish(id){

&#x20; wish = wish.includes(id) ? wish.filter(x => x !== id) : \[...wish, id];

&#x20; refresh();

}



// ===== ৫. মোট হিসাব: সাবটোটাল, ছাড়, ডেলিভারি =====

function totals(area="dhaka"){

&#x20; let sub = 0;

&#x20; for(const \[id,q] of Object.entries(cart)){ const p=find(+id); if(p) sub += p.price\*q; }

&#x20; const off = coupon === "SAVE10" ? Math.round(sub\*0.1) : 0;

&#x20; const ship = sub === 0 || sub >= 3000 ? 0 : (area === "dhaka" ? 60 : 120);

&#x20; return {sub, off, ship, total: sub - off + ship};

}

function summary(area){

&#x20; const t = totals(area);

&#x20; return `<div class="row"><span>পণ্যের দাম</span><b>${tk(t.sub)}</b></div>

&#x20; <div class="row"><span>ছাড়</span><b>− ${tk(t.off)}</b></div>

&#x20; <div class="row"><span>ডেলিভারি চার্জ</span><b>${tk(t.ship)}</b></div>

&#x20; <div class="row"><span>সর্বমোট</span><b class="price">${tk(t.total)}</b></div>`;

}



// ===== ৬. পণ্যের কার্ড =====

function card(p){

&#x20; return `<div class="box card">

&#x20;   <button class="heart" onclick="toggleWish(${p.id})" aria-label="পছন্দের তালিকা">${wish.includes(p.id)?"❤️":"🤍"}</button>

&#x20;   <a class="pic" href="#p-${p.id}">${esc(p.icon)}</a>

&#x20;   <a href="#p-${p.id}"><b>${esc(p.name)}</b></a>

&#x20;   <span class="muted">${esc(p.cat)} • ${p.stock ? "স্টক: "+bn(p.stock) : "স্টক শেষ"}</span>

&#x20;   <span class="price">${tk(p.price)}</span>

&#x20;   <button class="btn" onclick="addCart(${p.id})" ${p.stock?"":"disabled"}>কার্টে যোগ করুন</button>

&#x20; </div>`;

}

const grid = list => list.length ? `<div class="grid">${list.map(card).join("")}</div>` : `<div class="box center">কোনো পণ্য পাওয়া যায়নি।</div>`;



// ===== ৭. আলাদা আলাদা পেজ =====

const pages = {

&#x20; home(){

&#x20;   return `<section class="hero"><h1>ঘরে বসেই কেনাকাটা</h1>

&#x20;     <p>৳৩,০০০ বা তার বেশি কেনাকাটায় ডেলিভারি ফ্রি • কুপন: SAVE10</p><br>

&#x20;     <a class="btn warn" href="#shop">দোকানে যান</a></section>

&#x20;     <h2>ক্যাটাগরি</h2><div class="cats">${cats().map((c,i)=>`<button class="btn light" onclick="pickCat(${i})">${esc(c)}</button>`).join("")}</div>

&#x20;     <h2>বাছাই করা পণ্য</h2>${grid(products.slice(0,4))}

&#x20;     <h2>কেন নকশি বাজার?</h2><div class="features">

&#x20;     <div class="box center">🚚<br>দ্রুত ডেলিভারি</div><div class="box center">💵<br>ক্যাশ অন ডেলিভারি</div><div class="box center">📦<br>অর্ডার ট্র্যাকিং</div></div>`;

&#x20; },

&#x20; shop(){

&#x20;   return `<h2>দোকান</h2><div class="filters">

&#x20;     <input type="search" id="q" placeholder="পণ্য খুঁজুন..." value="${esc(filter.q)}" oninput="setFilter('q',this.value)">

&#x20;     <select id="cat" onchange="setFilter('cat',this.value)"><option value="all">সব ক্যাটাগরি</option>

&#x20;       ${cats().map(c=>`<option ${filter.cat===c?"selected":""}>${esc(c)}</option>`).join("")}</select>

&#x20;     <select onchange="setFilter('sort',this.value)">

&#x20;       ${\[\["new","সাধারণ ক্রম"],\["low","দাম: কম থেকে বেশি"],\["high","দাম: বেশি থেকে কম"]].map((\[v,n])=>`<option value="${v}" ${filter.sort===v?"selected":""}>${n}</option>`).join("")}</select>

&#x20;     <input type="number" min="0" placeholder="সর্বোচ্চ দাম (৳)" value="${esc(filter.max)}" oninput="setFilter('max',this.value)">

&#x20;   </div><div id="results">${results()}</div>`;

&#x20; },

&#x20; product(id){

&#x20;   const p = find(id); if(!p) return `<div class="box">পণ্যটি পাওয়া যায়নি। <a class="btn" href="#shop">দোকানে ফিরুন</a></div>`;

&#x20;   return `<p><a href="#shop">← দোকানে ফিরুন</a></p><div class="two">

&#x20;     <div class="box center"><span class="pic" style="font-size:8rem">${esc(p.icon)}</span></div>

&#x20;     <div class="box stack"><h2>${esc(p.name)}</h2><span class="price">${tk(p.price)}</span><p>${esc(p.info)}</p>

&#x20;       <span class="muted">${esc(p.cat)} • স্টক: ${bn(p.stock)}</span>

&#x20;       <label>পরিমাণ <input id="qty" type="number" min="1" max="${p.stock}" value="1"></label>

&#x20;       <button class="btn" onclick="addCart(${p.id}, Math.max(1, parseInt($('qty').value)||1))" ${p.stock?"":"disabled"}>কার্টে যোগ করুন</button>

&#x20;       <button class="btn light" onclick="toggleWish(${p.id})">${wish.includes(p.id)?"❤️ পছন্দ থেকে সরান":"🤍 পছন্দে রাখুন"}</button></div></div>

&#x20;     <h2>আপনার মন্তব্য</h2><form class="box" onsubmit="addNote(event,${p.id})">

&#x20;       <input id="note" required placeholder="এই পণ্য নিয়ে কিছু লিখুন"><button class="btn">মন্তব্য যোগ করুন</button>

&#x20;       ${(notes\[p.id]||\[]).map(n=>`<div class="row">${esc(n)}</div>`).join("")}</form>

&#x20;     <h2>একই ধরনের পণ্য</h2>${grid(products.filter(x=>x.cat===p.cat \&\& x.id!==p.id).slice(0,4))}`;

&#x20; },

&#x20; wishlist(){ return `<h2>পছন্দের তালিকা</h2>${grid(products.filter(p=>wish.includes(p.id)))}`; },

&#x20; cart(){

&#x20;   const items = Object.entries(cart).map((\[id,q])=>\[find(+id),q]).filter((\[p])=>p);

&#x20;   if(!items.length) return `<h2>কার্ট</h2><div class="box center">কার্ট খালি। <a class="btn" href="#shop">কেনাকাটা করুন</a></div>`;

&#x20;   return `<h2>কার্ট</h2><div class="two"><div class="box">${items.map((\[p,q])=>`<div class="row">

&#x20;       <span>${esc(p.icon)} ${esc(p.name)}<br><span class="muted">${tk(p.price)} × ${bn(q)}</span></span>

&#x20;       <span><button class="btn light" onclick="addCart(${p.id},-1)">−</button> ${bn(q)}

&#x20;       <button class="btn light" onclick="addCart(${p.id},1)">+</button>

&#x20;       <button class="btn light" onclick="removeCart(${p.id})" aria-label="মুছুন">🗑️</button></span></div>`).join("")}</div>

&#x20;     <div class="box stack"><form onsubmit="applyCoupon(event)"><input id="code" placeholder="কুপন কোড (SAVE10)" value="${coupon}"><button class="btn light">কুপন ব্যবহার করুন</button></form>

&#x20;       ${summary("dhaka")}<a class="btn warn center" href="#checkout">চেকআউট করুন</a></div></div>`;

&#x20; },

&#x20; checkout(){

&#x20;   if(!totals().sub) return pages.cart();

&#x20;   return `<h2>চেকআউট</h2><div class="two"><form class="box" onsubmit="placeOrder(event)">

&#x20;     <p class="note">ডেমো সাইট: আসল নাম, নম্বর বা ঠিকানা দেবেন না। কোনো টাকা নেওয়া হয় না।</p>

&#x20;     <input id="name" required placeholder="নাম (যেমন: ডেমো ক্রেতা)">

&#x20;     <input id="phone" required inputmode="numeric" pattern="01\[0-9]{9}" placeholder="১১ সংখ্যার নম্বর (01000000000)" title="01 দিয়ে শুরু ১১টি ইংরেজি সংখ্যা">

&#x20;     <textarea id="address" required placeholder="ঠিকানা"></textarea>

&#x20;     <select id="area" onchange="$('sum').innerHTML=summary(this.value)"><option value="dhaka">ঢাকার ভেতরে</option><option value="outside">ঢাকার বাইরে</option></select>

&#x20;     <select id="pay"><option>ক্যাশ অন ডেলিভারি</option></select>

&#x20;     <button class="btn warn">অর্ডার নিশ্চিত করুন</button></form>

&#x20;     <div class="box" id="sum">${summary("dhaka")}</div></div>`;

&#x20; },

&#x20; orders(){

&#x20;   const stages = \["অর্ডার গৃহীত","প্যাকিং","রাস্তায়","ডেলিভারি সম্পন্ন"];

&#x20;   if(!orders.length) return `<h2>আমার অর্ডার</h2><div class="box center">এখনো কোনো অর্ডার নেই।</div>`;

&#x20;   return `<h2>আমার অর্ডার</h2><div class="stack">${orders.map(o=>`<div class="box">

&#x20;     <div class="row"><b>অর্ডার #${o.no}</b><span class="muted">${esc(o.date)}</span><b>${tk(o.total)}</b></div>

&#x20;     <p>${o.items.map(esc).join(", ")}</p><p class="muted">ক্রেতা: ${esc(o.name)}</p>

&#x20;     ${o.cancelled ? "<p>❌ বাতিল করা হয়েছে</p>" : `<div class="steps">${stages.map((s,i)=>`<span class="${i<=o.stage?"on":""}">${s}</span>`).join("")}</div>`}

&#x20;     ${!o.cancelled \&\& o.stage===0 ? `<button class="btn light" onclick="cancelOrder(${o.no})">অর্ডার বাতিল</button>` : ""}</div>`).join("")}</div>`;

&#x20; },

&#x20; admin(){

&#x20;   const live = orders.filter(o=>!o.cancelled);

&#x20;   return `<h2>অ্যাডমিন প্যানেল (ডেমো)</h2><p class="note">শেখার জন্য পাসওয়ার্ড ছাড়া রাখা হয়েছে। এখানকার পরিবর্তন শুধু এই ব্রাউজারে থাকে।</p>

&#x20;     <div class="features" style="margin-top:12px"><div class="box center">মোট পণ্য<br><b class="price">${bn(products.length)}</b></div>

&#x20;     <div class="box center">চালু অর্ডার<br><b class="price">${bn(live.length)}</b></div>

&#x20;     <div class="box center">মোট বিক্রি (ডেমো)<br><b class="price">${tk(live.reduce((s,o)=>s+o.total,0))}</b></div></div>

&#x20;     <div class="two" style="margin-top:16px"><form class="box" onsubmit="addProduct(event)"><b>নতুন পণ্য যোগ করুন</b>

&#x20;       <input id="aName" required placeholder="পণ্যের নাম"><input id="aPrice" type="number" min="1" required placeholder="দাম">

&#x20;       <input id="aStock" type="number" min="0" required placeholder="স্টক">

&#x20;       <select id="aCat">${cats().map(c=>`<option>${esc(c)}</option>`).join("")}</select>

&#x20;       <input id="aIcon" maxlength="4" placeholder="ছবি হিসেবে ইমোজি (যেমন 🎁)">

&#x20;       <button class="btn">পণ্য যোগ করুন</button></form>

&#x20;     <div class="box"><b>অর্ডারের অবস্থা বদলান</b>${live.map(o=>`<div class="row"><span>#${o.no}</span>

&#x20;       <button class="btn light" onclick="nextStage(${o.no})" ${o.stage>=3?"disabled":""}>পরের ধাপে নিন</button></div>`).join("")||"<p>কোনো অর্ডার নেই।</p>"}</div></div>

&#x20;     <h2>পণ্যের তালিকা</h2><div class="box">${products.map(p=>`<div class="row"><span>${esc(p.icon)} ${esc(p.name)} — ${tk(p.price)}</span>

&#x20;       <button class="btn light" onclick="deleteProduct(${p.id})">মুছুন</button></div>`).join("")}</div><br>

&#x20;     <button class="btn warn" onclick="resetAll()">সব ডাটা আগের অবস্থায় নিন</button>`;

&#x20; },

&#x20; about(){

&#x20;   return `<h2>পরিচিতি</h2><div class="box stack"><p>নকশি বাজার একটি শিক্ষামূলক ডেমো অনলাইন দোকান।</p>

&#x20;     <p>HTML, CSS ও JavaScript দিয়ে AI-এর সাহায্যে তৈরি। কোনো সার্ভার, ডাটাবেস বা আসল পেমেন্ট নেই।</p></div>

&#x20;     <h2>সাধারণ প্রশ্ন</h2><div class="box stack">

&#x20;     <details><summary>ডেলিভারি চার্জ কত?</summary>ঢাকার ভেতরে ৳৬০, বাইরে ৳১২০। ৳৩,০০০ থেকে ফ্রি।</details>

&#x20;     <details><summary>কুপন আছে?</summary>SAVE10 লিখলে পণ্যের দামে ১০% ছাড়।</details>

&#x20;     <details><summary>অর্ডার বাতিল করা যায়?</summary>প্যাকিং শুরুর আগে "অর্ডার" পেজ থেকে।</details></div>`;

&#x20; }

};



// ===== ৮. ফিল্টার ও সর্ট =====

function results(){

&#x20; let list = products.filter(p => p.name.toLowerCase().includes(filter.q.trim().toLowerCase())

&#x20;   \&\& (filter.cat==="all" || p.cat===filter.cat) \&\& (!filter.max || p.price <= +filter.max));

&#x20; if(filter.sort==="low") list.sort((a,b)=>a.price-b.price);

&#x20; if(filter.sort==="high") list.sort((a,b)=>b.price-a.price);

&#x20; return `<p class="muted">${bn(list.length)}টি পণ্য</p>` + grid(list);

}

function setFilter(k,v){ filter\[k]=v; $("results").innerHTML = results(); }

function pickCat(i){ filter = {q:"",cat:cats()\[i],sort:"new",max:""}; location.hash="shop"; }



// ===== ৯. ফর্মের কাজ: কুপন, অর্ডার, মন্তব্য, অ্যাডমিন =====

function applyCoupon(e){

&#x20; e.preventDefault();

&#x20; const c = $("code").value.trim().toUpperCase();

&#x20; coupon = c === "SAVE10" ? c : "";

&#x20; toast(coupon ? "১০% ছাড় যোগ হয়েছে" : "কুপনটি সঠিক নয়");

&#x20; render();

}

function placeOrder(e){

&#x20; e.preventDefault();

&#x20; const t = totals($("area").value), items = \[];

&#x20; for(const \[id,q] of Object.entries(cart)){ const p=find(+id); if(p){ items.push(`${p.name} × ${bn(q)}`); p.stock -= q; } }

&#x20; orders.unshift({no: 1001 + orders.length, date: new Date().toLocaleDateString("bn-BD"), name: $("name").value, items, lines: {...cart}, total: t.total, stage: 0});

&#x20; cart = {}; coupon = ""; store(); location.hash = "orders"; toast("✅ অর্ডার সম্পন্ন (ডেমো)");

}

function cancelOrder(no){

&#x20; const o = orders.find(o=>o.no===no); o.cancelled = true;

&#x20; for(const \[id,q] of Object.entries(o.lines)){ const p=find(+id); if(p) p.stock += q; }

&#x20; refresh();

}

function nextStage(no){ orders.find(o=>o.no===no).stage++; refresh(); }

function addNote(e,id){ e.preventDefault(); (notes\[id] ||= \[]).push($("note").value); refresh(); }

function addProduct(e){

&#x20; e.preventDefault();

&#x20; const id = Math.max(0, ...products.map(p=>p.id), ...orders.flatMap(o=>Object.keys(o.lines).map(Number))) + 1;

&#x20; products.unshift(P(id, $("aName").value, +$("aPrice").value, $("aCat").value || "অন্যান্য", $("aIcon").value || "🎁", +$("aStock").value, "নতুন যোগ করা পণ্য।"));

&#x20; toast("পণ্য যোগ হয়েছে"); refresh();

}

function deleteProduct(id){ products = products.filter(p=>p.id!==id); delete cart\[id]; wish = wish.filter(x=>x!==id); refresh(); }

function resetAll(){

&#x20; products = defaults.map(p=>({...p})); cart={}; wish=\[]; orders=\[]; notes={}; coupon="";

&#x20; toast("রিসেট হয়েছে"); refresh();

}



// ===== ১০. পেজ দেখানো (রাউটিং) =====

function render(){

&#x20; const hash = location.hash.slice(1) || "home";

&#x20; $("app").innerHTML = hash.startsWith("p-") ? pages.product(+hash.slice(2)) : (pages\[hash] || pages.home)();

&#x20; document.querySelectorAll("nav a").forEach(a => a.classList.toggle("active", a.getAttribute("href") === "#"+hash));

&#x20; $("cartCount").textContent = bn(Object.values(cart).reduce((a,b)=>a+b,0));

&#x20; $("wishCount").textContent = bn(wish.length);

&#x20; document.body.classList.toggle("dark", dark);

}

function refresh(){ store(); render(); }

$("theme").onclick = () => { dark = !dark; store(); document.body.classList.toggle("dark", dark); };

addEventListener("hashchange", () => { render(); scrollTo(0,0); });

render();

</script>

</body>

1. </html>

