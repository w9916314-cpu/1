
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>XII TEAM | HACK CODES STORE</title>
<style>
:root{--bg:#05030c;--panel:#0d0919;--panel2:#130b25;--line:#542080;--purple:#a000ff;--pink:#d000ff;--gold:#ffc84a;--green:#00f59b;--blue:#168bff;--text:#f8f3ff;--muted:#a99ab9}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at 50% -20%,#35105a 0,#090512 48%,#030208 100%);color:var(--text);font-family:Arial,Tahoma,sans-serif;min-height:100vh}
button,input,textarea,select{font:inherit}
button{cursor:pointer;color:white;border:1px solid #8128c4;background:linear-gradient(110deg,#6800c9,#c000ff);padding:11px 15px;border-radius:10px;transition:.2s}
button:hover{filter:brightness(1.2);transform:translateY(-2px);box-shadow:0 0 18px #a000ff66}
input,textarea,select{width:100%;padding:12px;margin:7px 0;background:#080511;color:#fff;border:1px solid #4d2672;border-radius:9px;outline:none}
input:focus,textarea:focus,select:focus{border-color:#c000ff;box-shadow:0 0 10px #a000ff44}
.topbar{height:86px;display:flex;align-items:center;justify-content:space-between;padding:10px 24px;border-bottom:1px solid #431568;background:#080511eF;position:sticky;top:0;z-index:10}
.brand{font-weight:1000;font-size:26px;text-shadow:0 0 18px #c000ff}
.brand span{color:var(--gold)}
.topright{display:flex;align-items:center;gap:12px}
.userpill{border:1px solid #68279b;background:#120a20;border-radius:30px;padding:10px 16px}
.dot{display:inline-block;width:9px;height:9px;background:#00ff73;border-radius:50%;margin-left:7px;box-shadow:0 0 10px #00ff73}
.shell{display:grid;grid-template-columns:220px 1fr;min-height:calc(100vh - 86px)}
aside{padding:17px 13px;background:#080511;border-left:1px solid #371354;position:sticky;top:86px;height:calc(100vh - 86px);overflow:auto}
.navbtn{width:100%;display:flex;align-items:center;gap:13px;text-align:right;background:transparent;border:1px solid transparent;margin:4px 0;color:#e7dff2}
.navbtn.active,.navbtn:hover{background:linear-gradient(90deg,#7000bd88,#240b3b);border-color:#8b26d0;box-shadow:0 0 16px #9d00ff55}
.navico{font-size:20px;width:28px;text-align:center}
.sidepromo{margin-top:22px;border:1px solid #7021a9;border-radius:15px;padding:20px 8px;text-align:center;background:radial-gradient(circle,#3a0c65,#10071c 70%);min-height:180px;display:grid;place-content:center;gap:10px}
.sidepromo b{font-size:25px;color:var(--gold);text-shadow:0 0 12px #ffb000}
main{padding:22px;min-width:0;max-width:1600px;width:100%;margin:auto}
.welcome{display:flex;align-items:center;justify-content:space-between;margin:3px 0 20px}
.welcome h1{font-size:28px;margin:0}
.welcome p{color:var(--muted);margin:8px 0 0}
.stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px}
.stat{padding:20px;border:1px solid var(--line);border-radius:16px;background:linear-gradient(145deg,#1a0b2b,#090613);min-height:142px;position:relative;overflow:hidden}
.stat:after{content:"";position:absolute;width:110px;height:110px;border-radius:50%;filter:blur(35px);opacity:.25;left:-20px;top:-25px;background:var(--glow,#b000ff)}
.stat .ico{font-size:28px;color:var(--glow,#b000ff)}
.stat strong{display:block;font-size:27px;margin:8px 0}
.stat small{color:#c9bbd8}
.panels{display:grid;grid-template-columns:1.7fr 1fr;gap:15px;margin-top:16px}
.panel{background:linear-gradient(145deg,#10091c,#090611);border:1px solid #552080;border-radius:16px;padding:17px;min-width:0;box-shadow:0 8px 30px #0005}
.panelhead{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}
.panelhead h3{margin:0;font-size:18px}
.muted{color:var(--muted)}
.chart{height:230px;width:100%;display:block}
.chartlabels{display:flex;justify-content:space-between;color:#c9b7da;font-size:12px;margin-top:4px}
.lower{display:grid;grid-template-columns:1.4fr 1fr;gap:15px;margin-top:16px}
.tablewrap{overflow:auto}
table{width:100%;border-collapse:collapse;white-space:nowrap}
th,td{padding:12px 9px;text-align:right;border-bottom:1px solid #28153a;font-size:13px}
th{color:#cdb8df}
td{color:#f2eafa}
.status{padding:5px 9px;border-radius:20px;font-size:12px;background:#075b3b;color:#7bffc5}
.status.wait{background:#513c08;color:#ffe28a}
.activity{display:grid;gap:12px}
.activityitem{display:flex;align-items:center;gap:12px;padding-bottom:10px;border-bottom:1px solid #261438}
.bubble{width:36px;height:36px;display:grid;place-items:center;border-radius:50%;background:#310b53;color:#dbaaff;font-size:18px}
.activityitem small{display:block;color:var(--muted);margin-top:4px}
.bottomgrid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:15px;margin-top:16px}
.quick button{width:100%;min-height:48px;margin:6px 0;text-align:right;background:linear-gradient(110deg,#170a28,#241039);border:1px solid #69309a;box-shadow:inset 0 0 12px #9d00ff18,0 0 10px #9d00ff18}
.quick button:hover{border-color:#d000ff;box-shadow:0 0 18px #a000ff66}
.health{text-align:center}
.health .check{font-size:46px;color:var(--green);text-shadow:0 0 18px #00ff9b;margin:12px}
.page-title{margin:0 0 16px}
.cards{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:15px}
.product{border:1px solid #592080;border-radius:14px;overflow:hidden;background:#10091b}
.product img{width:100%;height:155px;object-fit:cover;background:#1b0c2c}
.product .body{padding:14px}
.product h3{margin:0 0 8px}
.product p{color:#b8a7c8;line-height:1.6}
.price{color:var(--green);font-size:21px;margin:12px 0}
.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.formgrid .full{grid-column:1/-1}
.rowactions{display:flex;gap:8px;flex-wrap:wrap}
.secondary{background:#1b1028;border-color:#61318b}
.danger{background:linear-gradient(100deg,#8b1028,#d02b50);border-color:#e04c6a}
.notice{padding:12px;border:1px solid #6e3a99;background:#180d27;border-radius:10px;color:#d9c9e8;margin:10px 0;font-size:13px}
.maintenance{border-color:#b97824!important;background:linear-gradient(120deg,#33200b,#1b1020)!important;color:#ffe0a0!important}
.maint-badge{display:inline-block;padding:6px 10px;border:1px solid #b97824;border-radius:20px;color:#ffd27a;background:#38230c;font-size:12px;box-shadow:0 0 12px #ffb00022}
.success-code{margin-top:18px;padding:24px;border:1px solid #00f59b;border-radius:16px;background:radial-gradient(circle at top,#06452f88,#08130f 72%);box-shadow:0 0 30px #00f59b44;animation:successPulse 2s ease-in-out infinite}
.success-code h2{color:var(--green);direction:ltr;word-break:break-all;text-shadow:0 0 15px #00f59b88}
@keyframes successPulse{0%,100%{box-shadow:0 0 18px #00f59b33}50%{box-shadow:0 0 32px #00f59b77}}
.modal{display:none;position:fixed;inset:0;background:#000c;z-index:30;align-items:center;justify-content:center;padding:15px}
.modal.show{display:flex}
.modalbox{background:#11091d;border:1px solid #a000ff;box-shadow:0 0 35px #8c00d955;border-radius:16px;padding:24px;width:min(460px,100%);max-height:90vh;overflow:auto}
.modalbox h2{margin-top:0}
.modalbox button{width:100%;margin-top:7px}
#toast{position:fixed;bottom:20px;left:20px;z-index:60;background:#190b2a;border:1px solid #9c29df;border-radius:12px;padding:14px 18px;display:none;box-shadow:0 0 20px #a000ff55}
#loader{position:fixed;inset:0;z-index:100;background:#05030c;display:grid;place-content:center;text-align:center;gap:15px}
.spin{width:38px;height:38px;border:4px solid #30203e;border-top-color:#d000ff;border-radius:50%;animation:spin .7s linear infinite;margin:auto}
@keyframes spin{to{transform:rotate(360deg)}}
.glowline{height:2px;background:linear-gradient(90deg,transparent,#a000ff,#ffc84a,#a000ff,transparent);margin-top:20px;box-shadow:0 0 12px #a000ff}
.authscreen{display:none;min-height:100vh;place-items:center;padding:20px}
.authcard{width:min(430px,100%);padding:28px;border:1px solid #7822ae;border-radius:18px;background:#10091c;box-shadow:0 0 45px #9000df44}
.authcard .brand{text-align:center;margin-bottom:20px}
@media(max-width:1000px){.stats{grid-template-columns:repeat(2,1fr)}.bottomgrid{grid-template-columns:1fr 1fr}.cards{grid-template-columns:repeat(2,1fr)}}
@media(max-width:720px){.shell{grid-template-columns:1fr}aside{position:relative;top:0;height:auto;display:grid;grid-template-columns:repeat(3,1fr);padding:8px}.navbtn{font-size:12px;justify-content:center;gap:5px;padding:9px 3px}.navico{width:auto}.sidepromo{display:none}main{padding:13px}.panels,.lower{grid-template-columns:1fr}.topbar{height:70px;padding:8px 12px}.shell{min-height:calc(100vh - 70px)}.topright .userpill{display:none}}
@media(max-width:430px){.stats{gap:8px}.stat{padding:13px;min-height:120px}.stat strong{font-size:21px}.cards{gap:9px}.product img{height:115px}.product .body{padding:10px}.product h3{font-size:15px}.bottomgrid{grid-template-columns:1fr}.welcome h1{font-size:22px}.formgrid{grid-template-columns:1fr}}
</style>
</head>
<body>
<div id="loader"><div class="brand">👑 XII <span>TEAM</span></div><div class="spin"></div><span class="muted">جاري تجهيز المتجر...</span></div>

<section class="authscreen" id="authScreen">
 <div class="authcard">
  <div class="brand">👑 XII <span>TEAM</span></div>
  <h2 id="authTitle">تسجيل الدخول</h2>
  <input id="authName" placeholder="اسم المستخدم" style="display:none">
  <input id="authEmail" type="email" placeholder="البريد الإلكتروني">
  <input id="authPass" type="password" placeholder="كلمة المرور">
  <button id="authSubmit" onclick="authAction()">دخول</button>
  <button class="secondary" onclick="switchAuth()">إنشاء حساب جديد / دخول</button>
  <div id="authMsg" class="notice" style="display:none"></div>
  <div class="notice">حساب الأدمن: admin@xiiteam.local<br>كلمة المرور: Admin12345</div>
 </div>
</section>

<div id="site" style="display:none">
<header class="topbar">
 <div class="brand">👑 XII <span>TEAM</span></div>
 <div class="topright"><button class="secondary" onclick="toggleSound()" id="soundBtn">🔊 الصوت</button><div class="userpill"><span class="dot"></span><span id="topUser">Admin</span> 👑</div><button class="secondary" onclick="logout()">خروج</button></div>
</header>
<div class="shell">
<aside>
 <button class="navbtn active" data-page="dashboard" onclick="showPage('dashboard',this)"><span class="navico">⌂</span>لوحة التحكم</button>
 <button class="navbtn" data-page="orders" onclick="showPage('orders',this)"><span class="navico">🛒</span>الطلبات</button>
 <button class="navbtn" data-page="products" onclick="showPage('products',this)"><span class="navico">📦</span>المنتجات</button>
 <button class="navbtn" data-page="categories" onclick="showPage('categories',this)"><span class="navico">▦</span>الأقسام</button>
 <button class="navbtn" data-page="users" onclick="showPage('users',this)"><span class="navico">👥</span>المستخدمون</button>
 <button class="navbtn" data-page="payments" onclick="showPage('payments',this)"><span class="navico">💳</span>طرق الدفع</button>
 <button class="navbtn" data-page="notifications" onclick="showPage('notifications',this)"><span class="navico">🔔</span>الإشعارات</button>
 <button class="navbtn" data-page="settings" onclick="showPage('settings',this)"><span class="navico">⚙</span>الإعدادات</button>
 <button class="navbtn" data-page="activity" onclick="showPage('activity',this)"><span class="navico">◷</span>سجل النشاطات</button>
 <div class="sidepromo"><b>♛</b><strong style="font-size:25px">XII TEAM</strong><span>More Than a Store</span></div>
</aside>
<main id="main"></main>
</div>
<div class="glowline"></div>
</div>
<div class="modal" id="modal"><div class="modalbox" id="modalContent"></div></div>
<div id="toast"></div>

<script>
const KEY="xii_visual_store_v1",SESSION="xii_visual_session";
let db,currentUser=null,selectedProduct=null,soundEnabled=true,authMode="login";
const $=id=>document.getElementById(id);

function loadDB(){try{return JSON.parse(localStorage.getItem(KEY))||{users:[],products:[],orders:[],payments:[],notifications:[],activity:[],categories:["أكواد ألعاب","اشتراكات","برامج"],settings:{}}}catch(e){return {users:[],products:[],orders:[],payments:[],notifications:[],activity:[],categories:[],settings:{}}}}
function save(){localStorage.setItem(KEY,JSON.stringify(db))}
function id(){return "XII"+Math.random().toString(36).slice(2,9).toUpperCase()}
function esc(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function seed(){db=loadDB();if(!db.users.some(u=>u.email==="admin@xiiteam.local"))db.users.push({id:"XII-ADMIN",name:"Mostafa Admin",email:"admin@xiiteam.local",pass:"Admin12345",balance:0,admin:true,banned:false,created:new Date().toISOString()});save()}
function beep(type="click"){if(!soundEnabled)return;try{let c=new(window.AudioContext||window.webkitAudioContext)(),o=c.createOscillator(),g=c.createGain();let f={click:520,success:880,error:220,notice:660,buy:1040}[type]||520;o.type="sine";o.frequency.setValueAtTime(f,c.currentTime);o.frequency.exponentialRampToValueAtTime(f*1.35,c.currentTime+.09);g.gain.setValueAtTime(.045,c.currentTime);g.gain.exponentialRampToValueAtTime(.001,c.currentTime+.18);o.connect(g);g.connect(c.destination);o.start();o.stop(c.currentTime+.19)}catch(e){}}
function toast(t,type="success"){ $("toast").textContent=t;$("toast").style.display="block";beep(type);setTimeout(()=>$("toast").style.display="none",2800)}
function log(message){db.activity.unshift({message,date:new Date().toLocaleString("ar-EG")});db.activity=db.activity.slice(0,80);db.notifications.unshift({message,date:"الآن"});db.notifications=db.notifications.slice(0,40);save()}
function isAdmin(){return !!currentUser?.admin}
function openAuth(mode){authMode=mode;$("authTitle").textContent=mode==="login"?"تسجيل الدخول":"إنشاء حساب جديد";$("authSubmit").textContent=mode==="login"?"دخول":"إنشاء حساب";$("authName").style.display=mode==="register"?"block":"none";$("authMsg").style.display="none"}
function switchAuth(){openAuth(authMode==="login"?"register":"login")}

function authAction(){
 let email=$("authEmail").value.trim().toLowerCase(),pass=$("authPass").value,name=$("authName").value.trim(),msg=$("authMsg");
 try{
  if(!email||!pass)throw Error("أدخل البريد وكلمة المرور");
  if(authMode==="register"){
   if(name.length<3)throw Error("اسم المستخدم يجب أن يكون 3 أحرف على الأقل");
   if(pass.length<6)throw Error("كلمة المرور يجب أن تكون 6 أحرف على الأقل");
   if(db.users.some(u=>u.email===email))throw Error("البريد مستخدم بالفعل");
   let u={id:id(),name,email,pass,balance:0,admin:false,banned:false,created:new Date().toISOString()};
   db.users.push(u);save();log("تم إنشاء حساب جديد: "+name);enter(u);
  }else{
   let u=db.users.find(u=>u.email===email&&u.pass===pass);
   if(!u)throw Error("بيانات الدخول غير صحيحة");
   if(u.banned)throw Error("هذا الحساب موقوف");
   enter(u);
  }
  msg.style.display="none";beep("success");
 }catch(e){msg.textContent=e.message;msg.style.display="block";beep("error")}
}
function enter(u){currentUser=u;localStorage.setItem(SESSION,u.email);$("authScreen").style.display="none";$("site").style.display="block";$("topUser").textContent=u.name;showPage(u.admin?"dashboard":"products")}
function logout(){currentUser=null;localStorage.removeItem(SESSION);$("site").style.display="none";$("authScreen").style.display="grid";openAuth("login");toast("تم تسجيل الخروج")}
function requireAdmin(){if(!isAdmin()){toast("هذه الصفحة للأدمن فقط","error");return false}return true}

function showPage(page,btn){
 if(btn){document.querySelectorAll(".navbtn").forEach(x=>x.classList.remove("active"));btn.classList.add("active")}
 else{document.querySelectorAll(".navbtn").forEach(x=>x.classList.toggle("active",x.dataset.page===page))}
 let m=$("main");
 if(page==="dashboard")dashboard(m);
 if(page==="orders")ordersPage(m);
 if(page==="products")productsPage(m);
 if(page==="categories")categoriesPage(m);
 if(page==="users")usersPage(m);
 if(page==="payments")paymentsPage(m);
 if(page==="notifications")notificationsPage(m);
 if(page==="settings")settingsPage(m);
 if(page==="activity")activityPage(m);
}
function heading(title,sub="إدارة متجر XII TEAM"){return `<div class="welcome"><div><h1>${title}</h1><p>${sub}</p></div><span class="muted">● متصل الآن</span></div>`}

function dashboard(m){
 if(!requireAdmin())return;
 let total=db.users.length,orders=db.orders.length,products=db.products.length,revenue=db.orders.reduce((a,o)=>a+Number(o.price||0),0);
 let recent=db.orders.slice(-5).reverse(),notifs=db.notifications.slice(0,5);
 m.innerHTML=heading("لوحة التحكم","مرحبًا بك في مركز إدارة XII TEAM")+
 `<section class="stats">
 <div class="stat" style="--glow:#b000ff"><div class="ico">👥</div><strong>${total.toLocaleString("en-US")}</strong><small>إجمالي المستخدمين</small></div>
 <div class="stat" style="--glow:#00ff91"><div class="ico">🛒</div><strong>${orders.toLocaleString("en-US")}</strong><small>إجمالي الطلبات</small></div>
 <div class="stat" style="--glow:#ffc84a"><div class="ico">💰</div><strong>$${revenue.toLocaleString("en-US")}</strong><small>إجمالي المبيعات المسجلة</small></div>
 <div class="stat" style="--glow:#168bff"><div class="ico">📦</div><strong>${products.toLocaleString("en-US")}</strong><small>إجمالي المنتجات</small></div>
 </section>
 <section class="panels">
 <div class="panel"><div class="panelhead"><h3>📈 ملخص المبيعات</h3><span class="muted">آخر 7 أيام</span></div>${salesChart()}</div>
 <div class="panel"><div class="panelhead"><h3>⚡ آخر الإشعارات</h3><button class="secondary" onclick="showPage('notifications')">عرض الكل</button></div><div class="activity">${notifs.map(n=>`<div class="activityitem"><div class="bubble">✦</div><div>${esc(n.message)}<small>${esc(n.date)}</small></div></div>`).join("")||'<span class="muted">لا توجد إشعارات بعد</span>'}</div></div>
 </section>
 <section class="lower">
 <div class="panel"><div class="panelhead"><h3>🧾 أحدث الطلبات</h3><button class="secondary" onclick="showPage('orders')">كل الطلبات</button></div><div class="tablewrap"><table><thead><tr><th>رقم الطلب</th><th>المستخدم</th><th>المنتج</th><th>المبلغ</th><th>الحالة</th></tr></thead><tbody>${recent.map(o=>`<tr><td>${esc(o.id)}</td><td>${esc(o.user)}</td><td>${esc(o.product)}</td><td>$${o.price}</td><td><span class="status">مكتمل</span></td></tr>`).join("")||'<tr><td colspan="5">لا توجد طلبات حتى الآن</td></tr>'}</tbody></table></div></div>
 <div class="panel"><div class="panelhead"><h3>💹 إحصائيات المتجر</h3></div><h2 style="font-size:30px;color:var(--green)">$${revenue}</h2><p class="muted">إجمالي قيمة الطلبات المسجلة</p><div class="notice">الأرقام هنا محسوبة من عمليات الشراء المحفوظة في هذا المتصفح.</div></div>
 </section>
 <section class="bottomgrid">
 <div class="panel quick"><div class="panelhead"><h3>🚀 إجراءات سريعة</h3></div><button onclick="showPage('products');setTimeout(()=>document.getElementById('newProduct')?.scrollIntoView({behavior:'smooth'}),50)">＋ إضافة منتج</button><button onclick="showPage('orders')">🛒 إدارة الطلبات</button><button onclick="showPage('notifications')">🔔 الإشعارات</button><button onclick="showPage('settings')">⚙ الإعدادات</button></div>
 <div class="panel health"><div class="panelhead"><h3>⌁ حالة النظام</h3></div><div class="check">✓</div><strong style="color:var(--green)">الموقع يعمل</strong><p class="muted">آخر تحديث: الآن</p></div>
 <div class="panel" style="display:grid;place-content:center;text-align:center;background:radial-gradient(circle,#380b63,#090511)"><div style="font-size:30px;color:var(--gold)">♛</div><h2>XII TEAM</h2><p>Hack Codes Store</p><span style="color:#d000ff">★★★★★</span></div>
 </section>`;
}

function salesChart(){
 let vals=db.orders.slice(-12).map(o=>Number(o.price));
 if(!vals.length)vals=[10,18,14,25,20,32,28,40,35,48,44,58];
 let max=Math.max(...vals,60),pts=vals.map((v,i)=>`${30+i*(620/(vals.length-1||1))},${190-v/max*155}`).join(" ");
 return `<svg class="chart" viewBox="0 0 680 220" preserveAspectRatio="none"><defs><linearGradient id="area" x1="0" x2="0" y1="0" y2="1"><stop offset="0" stop-color="#a000ff" stop-opacity=".65"/><stop offset="1" stop-color="#a000ff" stop-opacity="0"/></linearGradient></defs>${[35,80,125,170,205].map(y=>`<line x1="30" y1="${y}" x2="660" y2="${y}" stroke="#39204e" stroke-width="1"/>`).join("")}<polygon points="30,205 ${pts} 660,205" fill="url(#area)"/><polyline points="${pts}" fill="none" stroke="#d000ff" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>${vals.map((v,i)=>{let x=30+i*(620/(vals.length-1||1)),y=190-v/max*155;return `<circle cx="${x}" cy="${y}" r="4" fill="#f3c5ff" stroke="#a000ff" stroke-width="3"/>`}).join("")}</svg><div class="chartlabels"><span>الأقدم</span><span>منتصف الفترة</span><span>الأحدث</span></div>`;
}

function productsPage(m){
 m.innerHTML=heading("📦 المنتجات","إضافة المنتجات وإدارة المخزون")+
 (isAdmin()?`<div class="panel" id="newProduct"><div class="panelhead"><h3>إضافة منتج جديد</h3></div><div class="formgrid"><input id="pname" placeholder="اسم المنتج"><input id="pprice" type="number" min="0" placeholder="السعر"><input id="pcat" placeholder="القسم"><input id="pimage" type="file" accept="image/*"><textarea class="full" id="pdesc" placeholder="وصف المنتج"></textarea><textarea class="full" id="pcodes" placeholder="الأكواد — كل كود في سطر"></textarea></div><button onclick="addProduct()">حفظ المنتج</button></div>`:"")+
 `<div class="cards">${db.products.map(p=>`<div class="product"><img src="${p.image||'https://placehold.co/600x400/160b26/a100ff?text=XII+TEAM'}"><div class="body"><h3>${esc(p.name)}</h3><p>${esc(p.desc||"")}</p><div class="price">$${p.price}</div><p>المخزون: ${p.codes.length}</p>${p.maintenance?'<span class="maint-badge">⚠ تحت الصيانة</span>':''}${!isAdmin()?(p.maintenance?`<button class="maintenance" style="width:100%;margin-top:10px" disabled>الشراء متوقف للصيانة</button>`:`<button style="width:100%" onclick="buyProduct('${p.id}')">شراء المنتج</button>`):`<div class="rowactions"><button class="${p.maintenance?'':'secondary'} maintenance" onclick="toggleMaintenance('${p.id}')">${p.maintenance?'▶ إلغاء الصيانة':'⚙ تفعيل الصيانة'}</button><button class="danger" onclick="deleteProduct('${p.id}')">حذف المنتج</button></div>`}</div></div>`).join("")||'<div class="panel">لا توجد منتجات حاليًا.</div>'}</div>`;
}

function addProduct(){
 if(!requireAdmin())return;
 let name=$("pname").value.trim(),price=Number($("pprice").value),codes=$("pcodes").value.split("\n").map(x=>x.trim()).filter(Boolean);
 if(!name||price<=0||!codes.length)return toast("أدخل الاسم والسعر والأكواد","error");
 let finish=image=>{db.products.push({id:id(),name,price,cat:$("pcat").value,desc:$("pdesc").value,image,codes,maintenance:false});log("تمت إضافة منتج: "+name);save();toast("تمت إضافة المنتج");productsPage($("main"))};
 let f=$("pimage").files[0];
 if(f){let r=new FileReader();r.onload=()=>finish(r.result);r.readAsDataURL(f)}else finish("");
}
function deleteProduct(pid){if(!requireAdmin()||!confirm("حذف المنتج؟"))return;db.products=db.products.filter(p=>p.id!==pid);log("تم حذف منتج");save();productsPage($("main"));toast("تم حذف المنتج")}
function toggleMaintenance(pid){
 if(!requireAdmin())return;
 let p=db.products.find(x=>x.id===pid);if(!p)return;
 p.maintenance=!p.maintenance;
 log((p.maintenance?"تم تفعيل صيانة المنتج: ":"تم إلغاء صيانة المنتج: ")+p.name);
 save();productsPage($("main"));
 toast(p.maintenance?"تم تفعيل الصيانة وإيقاف الشراء":"تم إلغاء الصيانة وإتاحة الشراء");
}
function buyProduct(pid){
 let p=db.products.find(x=>x.id===pid);
 if(p?.maintenance)return toast("المنتج تحت الصيانة والشراء متوقف","error");
 if(!p||!p.codes.length)return toast("المنتج غير متوفر","error");
 selectedProduct=p;
 $("modalContent").innerHTML=`<h2>تأكيد الشراء</h2><p>${esc(p.name)}</p><h2 style="color:var(--green)">$${p.price}</h2><div class="notice">سيتم خصم الرصيد من حسابك وتسليم كود واحد من المخزون عند تأكيد الطلب.</div><button onclick="confirmBuy()">تأكيد الشراء</button><button class="secondary" onclick="closeModal()">إلغاء</button>`;
 $("modal").classList.add("show");
}
function confirmBuy(){
 let p=db.products.find(x=>x.id===selectedProduct?.id),u=db.users.find(x=>x.id===currentUser.id);
 if(p?.maintenance){closeModal();return toast("تم إيقاف الشراء لأن المنتج دخل الصيانة","error")}
 if(!p||!p.codes.length)return toast("نفد المخزون","error");
 if(u.balance<p.price)return toast("رصيدك غير كافٍ","error");
 let code=p.codes.shift();u.balance-=p.price;
 db.orders.push({id:id(),user:u.name,email:u.email,product:p.name,price:p.price,code,date:new Date().toLocaleString("ar-EG")});
 log("تم إتمام طلب "+p.name+" للمستخدم "+u.name);save();closeModal();toast("تم الشراء وتسليم الكود");beep("buy");
 if(!isAdmin()){
  $("main").innerHTML=heading("🎉 تم الشراء بنجاح")+`<div class="success-code"><div style="font-size:34px">🏆</div><h2>مبروك! تمت العملية بنجاح</h2><p>كود المنتج الخاص بك</p><h2>${esc(code)}</h2><button onclick="navigator.clipboard?.writeText(${JSON.stringify(code)}).then(()=>toast('تم نسخ الكود')).catch(()=>toast('انسخ الكود يدويًا'))">نسخ الكود</button></div><p class="muted">تم تسليم الكود وحذفه من المخزون تلقائيًا.</p><button onclick="showPage('orders')">عرض طلباتي</button>`;
 }else productsPage($("main"));
}
function closeModal(){$("modal").classList.remove("show")}

function ordersPage(m){
 let arr=isAdmin()?db.orders:db.orders.filter(o=>o.email===currentUser.email);
 m.innerHTML=heading("🛒 الطلبات","سجل عمليات الشراء")+`<div class="panel tablewrap"><table><thead><tr><th>رقم الطلب</th><th>المستخدم</th><th>المنتج</th><th>السعر</th><th>الكود</th><th>التاريخ</th></tr></thead><tbody>${arr.map(o=>`<tr><td>${esc(o.id)}</td><td>${esc(o.user)}</td><td>${esc(o.product)}</td><td>$${o.price}</td><td>${isAdmin()?esc(o.code):"تم التسليم"}</td><td>${esc(o.date)}</td></tr>`).join("")||'<tr><td colspan="6">لا توجد طلبات</td></tr>'}</tbody></table></div>`;
}
function usersPage(m){
 if(!requireAdmin())return;
 m.innerHTML=heading("👥 المستخدمون","إدارة حسابات المتجر")+`<div class="panel tablewrap"><table><thead><tr><th>الاسم</th><th>البريد</th><th>ID</th><th>الرصيد</th><th>الحالة</th><th>إجراء</th></tr></thead><tbody>${db.users.map(u=>`<tr><td>${esc(u.name)}</td><td>${esc(u.email)}</td><td>${esc(u.id)}</td><td>$${u.balance}</td><td>${u.banned?"موقوف":"نشط"}</td><td>${u.admin?"أدمن":`<button class="secondary" onclick="toggleBan('${u.id}')">${u.banned?"فك الحظر":"حظر"}</button>`}</td></tr>`).join("")}</tbody></table></div>`;
}
function toggleBan(uid){let u=db.users.find(x=>x.id===uid);if(!u||u.admin)return;u.banned=!u.banned;save();log((u.banned?"تم حظر ":"تم فك حظر ")+u.name);usersPage($("main"));toast("تم تحديث حالة المستخدم")}

function categoriesPage(m){
 if(!requireAdmin())return;
 m.innerHTML=heading("▦ الأقسام","إدارة تصنيفات المنتجات")+`<div class="panel"><input id="catname" placeholder="اسم القسم"><button onclick="addCategory()">إضافة قسم</button><div class="activity" style="margin-top:15px">${db.categories.map(c=>`<div class="activityitem"><span>${esc(c)}</span><button class="danger" onclick="removeCategory('${esc(c)}')">حذف</button></div>`).join("")}</div></div>`;
}
function addCategory(){let c=$("catname").value.trim();if(!c)return;if(!db.categories.includes(c))db.categories.push(c);save();categoriesPage($("main"));toast("تمت إضافة القسم")}
function removeCategory(c){db.categories=db.categories.filter(x=>x!==c);save();categoriesPage($("main"))}

function paymentsPage(m){
 if(!requireAdmin())return;
 m.innerHTML=heading("💳 طرق الدفع","إدارة وسائل الدفع المعروضة في المتجر")+`<div class="panel"><h3>إضافة طريقة دفع</h3><div class="notice">هذه الواجهة تحفظ إعدادات عرض طريقة الدفع فقط. لا تستقبل تحويلات ولا تتحقق من المدفوعات ولا تخصم أموالًا.</div><input id="payname" placeholder="اسم طريقة الدفع"><input id="paydetails" placeholder="تفاصيل أو تعليمات الدفع"><button onclick="addPayment()">إضافة الطريقة</button></div><div class="panel"><h3>الطرق الحالية</h3>${db.payments.map((p,i)=>`<div class="activityitem"><div><b>${esc(p.name)}</b><small>${esc(p.details)}</small></div><button class="danger" onclick="removePayment(${i})">حذف</button></div>`).join("")||"لم تتم إضافة طرق دفع"}</div>`;
}
function addPayment(){let name=$("payname").value.trim(),details=$("paydetails").value.trim();if(!name||!details)return toast("أكمل البيانات","error");db.payments.push({name,details});log("تمت إضافة طريقة دفع: "+name);save();paymentsPage($("main"));toast("تمت إضافة الطريقة")}
function removePayment(i){db.payments.splice(i,1);save();paymentsPage($("main"))}

function notificationsPage(m){
 m.innerHTML=heading("🔔 الإشعارات","آخر أحداث المتجر")+`<div class="panel">${db.notifications.map(n=>`<div class="activityitem"><div class="bubble">✦</div><div>${esc(n.message)}<small>${esc(n.date)}</small></div></div>`).join("")||"لا توجد إشعارات"}</div>`;
}
function activityPage(m){
 if(!requireAdmin())return;
 m.innerHTML=heading("◷ سجل النشاطات","العمليات المسجلة داخل المتجر")+`<div class="panel">${db.activity.map(a=>`<div class="activityitem"><div class="bubble">◷</div><div>${esc(a.message)}<small>${esc(a.date)}</small></div></div>`).join("")||"لا توجد نشاطات"}</div>`;
}
function settingsPage(m){
 if(!requireAdmin())return;
 m.innerHTML=heading("⚙ الإعدادات","إعدادات واجهة المتجر")+`<div class="panel"><h3>إعدادات المتجر</h3><input id="storetitle" placeholder="اسم المتجر" value="${esc(db.settings.title||"XII TEAM STORE")}"><button onclick="db.settings.title=$('storetitle').value;save();toast('تم حفظ الإعدادات')">حفظ الإعدادات</button><div class="notice">تغيير الإعدادات هنا محلي على هذا المتصفح فقط.</div></div>`;
}
function toggleSound(){soundEnabled=!soundEnabled;$("soundBtn").textContent=soundEnabled?"🔊 الصوت":"🔇 كتم الصوت";if(soundEnabled)beep("success")}
window.addEventListener("load",()=>{seed();let email=localStorage.getItem(SESSION),u=db.users.find(x=>x.email===email&&!x.banned);if(u)enter(u);else{$("authScreen").style.display="grid";openAuth("login")}$("loader").style.display="none"});
</script>
</body>
</html>
