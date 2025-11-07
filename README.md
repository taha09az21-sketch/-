<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>گوست‌سی‌پی</title>
<style>
body {
  margin: 0;
  font-family: "Vazir", sans-serif;
  background: #0d0d0d;
  color: #fff;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
h1,h2,h3 { color: #ffc800; margin: 0.5em 0; }
button {
  cursor: pointer;
  border: none;
  background: #ffc800;
  color: #000;
  padding: 8px 14px;
  border-radius: 6px;
  transition: 0.3s;
}
button:hover { background: #ffe047; }
header {
  background: #111;
  padding: 1rem;
  text-align: center;
  border-bottom: 2px solid #ffc800;
  position: relative;
}
#menuBtn, #adminMenuBtn {
  position: absolute;
  top: 15px;
  left: 15px;
  background: none;
  font-size: 22px;
  color: #ffc800;
  border: none;
}
#menu, #adminMenu {
  display: none;
  position: absolute;
  left: 10px;
  top: 50px;
  background: #1a1a1a;
  border: 1px solid #333;
  border-radius: 8px;
  overflow: hidden;
  z-index: 10;
}
#menu button, #adminMenu button {
  display: block;
  width: 150px;
  background: none;
  color: #ffc800;
  border-bottom: 1px solid #333;
  text-align: right;
  padding: 10px;
}
#menu button:last-child, #adminMenu button:last-child { border: none; }
#menu button:hover, #adminMenu button:hover { background: #333; }
#home {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
#home button {
  margin: 10px;
  width: 180px;
  font-size: 1.1rem;
}
section {
  display: none;
  flex: 1;
  padding: 1rem;
}
.grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: repeat(auto-fill,minmax(200px,1fr));
}
.card {
  background: #1a1a1a;
  border: 1px solid #333;
  border-radius: 10px;
  padding: 10px;
  text-align: center;
}
.card img {
  width: 100%;
  border-radius: 8px;
}
.form {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-width: 400px;
}
input,textarea {
  background: #222;
  border: 1px solid #444;
  border-radius: 6px;
  color: #fff;
  padding: 8px;
}
.actions {
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
}

/* پشتیبانی */
#chatBox, #cardInfo, #adminChatList, #adminChatBox {
  display: none;
  background: #111;
  border-top: 2px solid #ffc800;
  padding: 10px;
}
#messages, #adminMessages {
  height: 200px;
  overflow-y: auto;
  background: #000;
  border: 1px solid #333;
  border-radius: 8px;
  padding: 5px;
}
.msg {
  margin: 5px;
  padding: 6px 10px;
  background: #222;
  border-radius: 8px;
  max-width: 70%;
}
.msg.you { background: #444; margin-left: auto; }
.msg img { width: 100px; border-radius: 6px; margin-top: 5px; }
</style>
</head>
<body>
<header>
  <h1>🔥 گوست‌سی‌پی 🔥</h1>
  <button id="menuBtn" onclick="toggleMenu()">☰</button>
  <div id="menu">
    <button onclick="openChat()">پشتیبانی</button>
    <button onclick="openCard()">شماره کارت</button>
  </div>
</header>

<section id="home" style="display:flex;">
  <h2>انتخاب بخش</h2>
  <div>
    <button onclick="showSection('customer')">بخش مشتری</button>
    <button onclick="askPassword()">پنل مدیریت</button>
  </div>
</section>

<!-- بخش مشتری -->
<section id="customer">
  <h2>🎮 آگهی‌ها</h2>
  <div id="productList" class="grid"></div>
  <div id="chatBox">
    <h3>💬 پشتیبانی</h3>
    <div id="messages"></div>
    <div style="margin-top:10px;display:flex;gap:5px;">
      <input type="text" id="chatInput" placeholder="پیامت را بنویس..." style="flex:1;">
      <input type="file" id="chatImage" accept="image/*" style="display:none;">
      <button onclick="sendMessage()">📩</button>
      <button onclick="document.getElementById('chatImage').click()">🖼️</button>
    </div>
  </div>
  <div id="cardInfo">
    <h3>💳 شماره کارت</h3>
    <p>به شماره کارت زیر واریز نمایید:</p>
    <p><b>6219 8619 5547 2039</b></p>
    <p>به نام <b>محمدطاها فروتن کقالق</b></p>
    <p>بانک سامان</p>
  </div>
  <div style="text-align:center;margin-top:20px;">
    <button onclick="backHome()">بازگشت</button>
  </div>
</section>

<!-- بخش مدیریت -->
<section id="admin">
  <h2>⚙️ مدیریت آگهی‌ها</h2>
  <button id="adminMenuBtn" onclick="toggleAdminMenu()">☰</button>
  <div id="adminMenu">
    <button onclick="openAdminChatList()">پیام‌ها</button>
  </div>
  <form class="form" onsubmit="return false;">
    <label>عکس محصول:</label>
    <input type="file" id="image" accept="image/*">
    <label>توضیحات:</label>
    <textarea id="desc" rows="2" placeholder="توضیحات محصول"></textarea>
    <label>قیمت (تومان):</label>
    <input type="number" id="price" placeholder="قیمت">
    <button onclick="addAd()">ثبت آگهی</button>
  </form>
  <h3 style="margin-top:20px;">لیست آگهی‌ها</h3>
  <div id="adminList" class="grid"></div>

  <div id="adminChatList">
    <h3>📱 کاربران</h3>
    <div id="chatUsers"></div>
  </div>

  <div id="adminChatBox">
    <h3>💬 پیام‌ها</h3>
    <div id="adminMessages"></div>
    <div style="margin-top:10px;display:flex;gap:5px;">
      <input type="text" id="adminInput" placeholder="پاسخ مدیر..." style="flex:1;">
      <button onclick="sendAdminMessage()">📩</button>
    </div>
  </div>

  <div style="text-align:center;margin-top:20px;">
    <button onclick="backHome()">بازگشت</button>
  </div>
</section>

<script>
const deviceId = localStorage.getItem('deviceId') || 'dev-' + Math.random().toString(36).substr(2,9);
localStorage.setItem('deviceId', deviceId);

let ads = JSON.parse(localStorage.getItem('ads')||'[]');
let chats = JSON.parse(localStorage.getItem('chats')||'{}');
function save(){ localStorage.setItem('ads',JSON.stringify(ads)); localStorage.setItem('chats',JSON.stringify(chats)); }

function renderCustomer(){
  const list=document.getElementById('productList');
  list.innerHTML='';
  ads.forEach(a=>{
    const card=document.createElement('div');
    card.className='card';
    card.innerHTML=`<img src="${a.img}"><h3>${a.desc}</h3><p>${a.price} تومان</p>`;
    list.appendChild(card);
  });
}

function renderAdmin(){
  const list=document.getElementById('adminList');
  list.innerHTML='';
  ads.forEach((a,i)=>{
    const card=document.createElement('div');
    card.className='card';
    card.innerHTML=`<img src="${a.img}"><h4>${a.desc}</h4><p>${a.price} تومان</p>
    <div class='actions'><button onclick='editAd(${i})'>ویرایش</button><button onclick='delAd(${i})'>حذف</button></div>`;
    list.appendChild(card);
  });
}

function addAd(){
  const f=document.getElementById('image').files[0];
  const d=document.getElementById('desc').value.trim();
  const p=document.getElementById('price').value.trim();
  if(!f||!d||!p){alert('پر کنید');return;}
  const r=new FileReader();
  r.onload=()=>{
    ads.push({img:r.result,desc:d,price:p});
    save();renderAdmin();
    alert('ثبت شد');
  };
  r.readAsDataURL(f);
}

function delAd(i){ if(confirm('حذف؟')){ads.splice(i,1);save();renderAdmin();} }
function editAd(i){
  const d=prompt('توضیحات جدید',ads[i].desc);
  const p=prompt('قیمت جدید',ads[i].price);
  if(d&&p){ads[i].desc=d;ads[i].price=p;save();renderAdmin();}
}

function showSection(id){
  document.querySelectorAll('section').forEach(s=>s.style.display='none');
  document.getElementById(id).style.display='block';
  if(id==='customer')renderCustomer();
  if(id==='admin')renderAdmin();
}
function backHome(){
  document.querySelectorAll('section').forEach(s=>s.style.display='none');
  document.getElementById('home').style.display='flex';
}
function askPassword(){
  const pass=prompt('رمز پنل مدیریت را وارد کنید:');
  if(pass==='ایران و آلمان سلام سیپی'){showSection('admin');}
  else if(pass!==null)alert('رمز اشتباه');
}

function toggleMenu(){
  const m=document.getElementById('menu');
  m.style.display=(m.style.display==='block'?'none':'block');
}
function toggleAdminMenu(){
  const m=document.getElementById('adminMenu');
  m.style.display=(m.style.display==='block'?'none':'block');
}

/* چت مشتری */
function openChat(){
  document.getElementById('cardInfo').style.display='none';
  document.getElementById('chatBox').style.display='block';
  toggleMenu(); renderMessages();
}
function openCard(){
  document.getElementById('chatBox').style.display='none';
  document.getElementById('cardInfo').style.display='block';
  toggleMenu();
}

function renderMessages(){
  const box=document.getElementById('messages');
  box.innerHTML='';
  const msgs=chats[deviceId]||[];
  msgs.forEach(m=>{
    const div=document.createElement('div');
    div.className='msg '+(m.from==='you'?'you':'');
    if(m.text)div.innerHTML+=m.text;
    box.appendChild(div);
  });
  box.scrollTop=box.scrollHeight;
}

function sendMessage(){
  const inp=document.getElementById('chatInput');
  if(!inp.value)return;
  chats[deviceId]=chats[deviceId]||[];
  chats[deviceId].push({from:'you',text:inp.value});
  save();renderMessages();inp.value='';
}

/* چت مدیر */
function openAdminChatList(){
  document.getElementById('adminChatBox').style.display='none';
  document.getElementById('adminChatList').style.display='block';
  toggleAdminMenu();
  const box=document.getElementById('chatUsers');
  box.innerHTML='';
  Object.keys(chats).forEach(id=>{
    const b=document.createElement('button');
    b.textContent='کاربر: '+id;
    b.style.display='block'; b.style.margin='5px 0';
    b.onclick=()=>openAdminChat(id);
    box.appendChild(b);
  });
}
let currentChatUser=null;
function openAdminChat(id){
  currentChatUser=id;
  document.getElementById('adminChatList').style.display='none';
  document.getElementById('adminChatBox').style.display='block';
  renderAdminMessages();
}
function renderAdminMessages(){
  const box=document.getElementById('adminMessages');
  box.innerHTML='';
  const msgs=chats[currentChatUser]||[];
  msgs.forEach(m=>{
    const div=document.createElement('div');
    div.className='msg '+(m.from==='admin'?'you':'');
    div.textContent=m.text;
    box.appendChild(div);
  });
  box.scrollTop=box.scrollHeight;
}
function sendAdminMessage(){
  const inp=document.getElementById('adminInput');
  if(!inp.value)return;
  chats[currentChatUser].push({from:'admin',text:inp.value});
  save();renderAdminMessages();inp.value='';
}
</script>
</body>
</html>

