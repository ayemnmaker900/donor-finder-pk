<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Blood Donor Directory Pakistan</title>
<style>
body{margin:0;background:#faf6f5;color:#241618;font:16px/1.5 system-ui,sans-serif}
h1,h2{font-family:Georgia,serif;margin:0}
.wrap{max-width:760px;margin:0 auto;padding:20px 16px 48px}
header p{margin:6px 0 0;color:#6d5a5c}
.tabs{display:flex;gap:8px;margin:20px 0 16px}
.tab{flex:1;padding:12px;border:1.5px solid #b3122b;background:transparent;color:#b3122b;border-radius:10px;font:inherit;font-weight:600}
.tab.on{background:#b3122b;color:#fff}
.filters{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px}
.full{grid-column:1/-1}
label{display:block;font-size:.85rem;color:#6d5a5c;margin-bottom:3px}
select,input{width:100%;padding:11px 10px;font:inherit;background:#fff;border:1px solid #e8dcdb;border-radius:8px;box-sizing:border-box}
.count{color:#6d5a5c;margin:12px 0}
.card{background:#fff;border:1px solid #e8dcdb;border-radius:12px;padding:14px;margin-bottom:10px;display:grid;grid-template-columns:56px 1fr;gap:12px}
.bg{width:56px;height:56px;border-radius:50%;background:#b3122b;color:#fff;display:grid;place-items:center;font:700 1.15rem Georgia,serif}
.name{font-weight:600}
.meta{color:#6d5a5c;font-size:.92rem}
.tag{display:inline-block;padding:2px 9px;border-radius:99px;font-size:.82rem;font-weight:600;margin-top:4px}
.free{background:#e4f2ea;color:#1f6b4a}
.paid{background:#fbefd5;color:#8a5a00}
.acts{display:flex;gap:8px;margin-top:10px}
.acts a{padding:8px 14px;border-radius:8px;text-decoration:none;font-weight:600;font-size:.92rem;border:1.5px solid #b3122b;color:#b3122b}
.acts a.wa{background:#b3122b;color:#fff}
.empty{padding:28px 12px;text-align:center;color:#6d5a5c;border:1px dashed #e8dcdb;border-radius:12px}
form{display:grid;gap:12px}
button.go{padding:13px;border:0;border-radius:10px;background:#b3122b;color:#fff;font:inherit;font-weight:700}
.msg{padding:12px;border-radius:10px;background:#e4f2ea;color:#1f6b4a;font-weight:600;margin-top:12px}
.note{font-size:.85rem;color:#6d5a5c;margin-top:24px}
[hidden]{display:none!important}
</style>
</head>
<body>
<div class="wrap">
<header>
<h1>Blood Donor Directory</h1>
<p>Find a blood donor in your city, or register to donate. Sample data only.</p>
</header>

<div class="tabs">
<button class="tab on" id="t-find">I need a donor</button>
<button class="tab" id="t-reg">I want to donate</button>
</div>

<section id="find">
<div class="filters">
<div><label for="fc">City</label><select id="fc"></select></div>
<div><label for="fb">Blood group</label><select id="fb"></select></div>
<div class="full"><label for="ft">Donor type</label>
<select id="ft"><option value="">All donors</option><option>Free</option><option>Paid</option></select></div>
</div>
<div class="count" id="count"></div>
<div id="list"></div>
</section>

<section id="reg" hidden>
<h2 style="font-size:1.3rem;margin-bottom:12px">Register as a donor</h2>
<form id="form">
<div><label for="n">Full name</label><input id="n" required maxlength="60"></div>
<div><label for="rb">Blood group</label><select id="rb" required></select></div>
<div><label for="rc">City</label><select id="rc" required></select></div>
<div><label for="p">Phone (e.g. 0300 1234567)</label><input id="p" type="tel" required maxlength="16"></div>
<div><label for="rt">Free or paid?</label>
<select id="rt" required><option value="Free">Free: I donate without payment</option><option value="Paid">Paid: I charge a fee</option></select></div>
<div id="pw" hidden><label for="pr">Fee in Rs.</label><input id="pr" type="number" min="0" step="100"></div>
<button class="go" type="submit">Add me to the directory</button>
</form>
<div class="msg" id="ok" hidden>Added. You now appear under "I need a donor".</div>
</section>

<p class="note">All names and numbers are dummy data. Always confirm blood group and health status at a hospital or licensed blood bank before donation.</p>
</div>

<script>
var cities=["Karachi","Lahore","Islamabad","Rawalpindi","Peshawar","Quetta","Multan","Faisalabad","Hyderabad","Sialkot"];
var groups=["A+","A-","B+","B-","O+","O-","AB+","AB-"];
var names=["Ahmed Raza","Ayesha Khan","Bilal Hussain","Sana Malik","Usman Ali","Fatima Zahra","Hamza Sheikh","Hira Noor","Imran Qureshi","Maryam Iqbal","Zain Abbas","Nadia Butt","Faisal Mehmood","Sidra Aslam","Talha Chaudhry","Areeba Siddiqui","Kamran Baloch","Rabia Tariq","Hassan Javed","Mehwish Anwar","Saad Rehman","Laiba Farooq","Danish Shah","Komal Yousaf","Omar Farooqi","Zoya Hashmi","Adeel Naseer","Iqra Saleem","Waqar Ahmad","Noman Ghani"];
var donors=names.map(function(n,i){
  var paid=i%3===2;
  return {name:n,group:groups[(i*3+1)%8],city:cities[(i*7+2)%10],phone:"030"+(i%5)+" "+(1000000+i*37311).toString().slice(0,7),type:paid?"Paid":"Free",price:paid?(2000+(i%4)*1000):0};
});
function $(id){return document.getElementById(id)}
function fill(sel,items,first){sel.innerHTML=(first?'<option value="">'+first+'</option>':'')+items.map(function(x){return '<option>'+x+'</option>'}).join('')}
fill($("fc"),cities,"All cities");fill($("fb"),groups,"All groups");fill($("rb"),groups);fill($("rc"),cities);
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function wa(p){var d=p.replace(/\D/g,"");if(d.charAt(0)==="0")d="92"+d.slice(1);return "https://wa.me/"+d}
function render(){
  var c=$("fc").value,b=$("fb").value,t=$("ft").value;
  var r=donors.filter(function(d){return (!c||d.city===c)&&(!b||d.group===b)&&(!t||d.type===t)});
  $("count").textContent=r.length+(r.length===1?" donor found":" donors found");
  $("list").innerHTML=r.length?r.map(function(d){
    var tag=d.type==="Free"?'<span class="tag free">Free donor</span>':'<span class="tag paid">Paid: Rs. '+Number(d.price).toLocaleString()+'</span>';
    return '<div class="card"><div class="bg">'+esc(d.group)+'</div><div><div class="name">'+esc(d.name)+'</div><div class="meta">'+esc(d.city)+'</div>'+tag+
    '<div class="acts"><a href="tel:'+esc(d.phone.replace(/\s/g,""))+'">Call</a><a class="wa" href="'+esc(wa(d.phone))+'" target="_blank" rel="noopener">WhatsApp</a></div></div></div>';
  }).join(""):'<div class="empty">No donors match these filters. Try another city or blood group.</div>';
}
["fc","fb","ft"].forEach(function(id){$(id).addEventListener("change",render)});
function show(f){
  $("find").hidden=!f;$("reg").hidden=f;
  $("t-find").className="tab"+(f?" on":"");$("t-reg").className="tab"+(f?"":" on");
}
$("t-find").onclick=function(){show(true)};
$("t-reg").onclick=function(){show(false);$("ok").hidden=true};
$("rt").addEventListener("change",function(){$("pw").hidden=this.value!=="Paid"});
$("form").addEventListener("submit",function(e){
  e.preventDefault();
  var paid=$("rt").value==="Paid";
  donors.unshift({name:$("n").value.trim(),group:$("rb").value,city:$("rc").value,phone:$("p").value.trim(),type:$("rt").value,price:paid?(Number($("pr").value)||0):0});
  this.reset();$("pw").hidden=true;$("ok").hidden=false;render();
});
render();
</script>
</body>
</html>
