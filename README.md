# Sanaya-Store
<!DOCTYPE html>
<html lang="hi"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Sanaya Store</title>
<style>
body{font-family:Arial,sans-serif;margin:0;background:#f5f5f5}
header{background:#9b1d5a;color:#fff;padding:16px;text-align:center}
.bar{display:flex;flex-wrap:wrap;gap:8px;padding:12px;background:#fff;position:sticky;top:0}
.bar button,.bar input{padding:8px 12px;border-radius:6px;border:1px solid #ccc}
.bar button.on{background:#9b1d5a;color:#fff}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:12px;padding:12px}
.card{background:#fff;border-radius:8px;padding:10px;box-shadow:0 1px 3px #0002}
.img{height:110px;background:#eee;border-radius:6px;display:flex;align-items:center;justify-content:center;font-size:40px}
.price{font-weight:bold;color:#0a7a2f;margin:6px 0}
.btn{width:100%;background:#9b1d5a;color:#fff;border:0;padding:9px;border-radius:6px;cursor:pointer}
#modal{display:none;position:fixed;inset:0;background:#0008;align-items:center;justify-content:center}
#box{background:#fff;padding:18px;border-radius:10px;width:90%;max-width:360px}
#box input,#box textarea{width:100%;box-sizing:border-box;margin:6px 0;padding:9px;border:1px solid #ccc;border-radius:6px}
#msg{margin-top:8px;font-size:14px}
</style></head><body>
<header><h2>Sanaya Store</h2><div>Kapde • Chappal • Jewellery • Bag aur bahut kuch</div></header>
<div class="bar" id="bar"></div>
<div class="bar"><input id="q" placeholder="Search karein..." oninput="draw()" style="flex:1"></div>
<div class="grid" id="g"></div>

<div id="modal"><div id="box">
<h3 id="t"></h3>
<input id="nm" placeholder="Aapka naam">
<input id="ph" type="tel" placeholder="Mobile number">
<input id="qt" type="number" min="1" value="1" placeholder="Quantity">
<input id="sz" placeholder="Size / Colour (agar ho)">
<textarea id="ad" rows="3" placeholder="Poora pata (pincode ke saath)"></textarea>
<button class="btn" onclick="send()">Order Karein</button>
<button class="btn" style="background:#888;margin-top:6px" onclick="closeM()">Band karein</button>
<div id="msg"></div>
</div></div>

<script>
const EMAIL="asadquraishi27@gmail.com";
const CATS=["Sab","Kapde","Chappal","Jewellery","Bag","Kids","Ghar"];
let cat="Sab",cur=null;
/* Yahan apne products badlein: n=naam, p=customer price, k=category, e=emoji */
const items=[
{n:"Cotton Kurti",p:350,k:"Kapde",e:"👚"},
{n:"Saree",p:500,k:"Kapde",e:"🥻"},
{n:"Men T-Shirt",p:280,k:"Kapde",e:"👕"},
{n:"Ladies Chappal",p:250,k:"Chappal",e:"🩴"},
{n:"Men Sandal",p:320,k:"Chappal",e:"👞"},
{n:"Jhumka Set",p:190,k:"Jewellery",e:"💍"},
{n:"Handbag",p:400,k:"Bag",e:"👜"},
{n:"Kids Dress",p:300,k:"Kids",e:"👗"},
{n:"Kitchen Set",p:450,k:"Ghar",e:"🍳"}];
function bar(){document.getElementById("bar").innerHTML=CATS.map(c=>`<button class="${c==cat?'on':''}" onclick="cat='${c}';bar();draw()">${c}</button>`).join("")}
function draw(){const q=document.getElementById("q").value.toLowerCase();
document.getElementById("g").innerHTML=items.map((i,x)=>({...i,x})).filter(i=>(cat=="Sab"||i.k==cat)&&i.n.toLowerCase().includes(q)).map(i=>
`<div class="card"><div class="img">${i.e}</div><div>${i.n}</div><div class="price">₹${i.p}</div><button class="btn" onclick="openM(${i.x})">Order Karein</button></div>`).join("")}
function openM(x){cur=items[x];document.getElementById("t").textContent=cur.n+" - ₹"+cur.p;document.getElementById("msg").textContent="";document.getElementById("modal").style.display="flex"}
function closeM(){document.getElementById("modal").style.display="none"}
async function send(){
const v=id=>document.getElementById(id).value.trim(),m=document.getElementById("msg");
if(!v("nm")||!v("ph")||!v("ad")){m.textContent="Naam, mobile aur pata zaroori hai.";return}
m.textContent="Bhej rahe hain...";
const qty=+v("qt")||1;
try{
const r=await fetch("https://formsubmit.co/ajax/"+EMAIL,{method:"POST",headers:{"Content-Type":"application/json","Accept":"application/json"},
body:JSON.stringify({_subject:"Sanaya Store - Naya Order: "+cur.n,Product:cur.n,Price:cur.p,Quantity:qty,Total:cur.p*qty,Size_Colour:v("sz"),Naam:v("nm"),Mobile:v("ph"),Pata:v("ad")})});
const d=await r.json();
if(d.success==="true"||d.success===true){m.textContent="Order mil gaya! Hum jaldi sampark karenge.";}
else{m.textContent="Dikkat aayi, dobara try karein.";}
}catch(e){m.textContent="Internet ya network dikkat. Dobara try karein."}}
bar();draw();
</script></body></html>
