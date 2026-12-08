[JobRoom_ Find work. Find workers.html](https://github.com/user-attachments/files/36033065/JobRoom_.Find.work.Find.workers.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>JobRoom: Find work. Find workers.</title>
<meta name="claude:search" content="JobRoom is a prototype job board website. Visitors enter their email, choose whether they are looking for a job or hiring, then pick a job room by field such as tech, creative, sales or healthcare. A payment screen offers a monthly or yearly plan. Clean card layout. Similar to a simple job-search landing page.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f7fb;--card:#fff;--ink:#14161f;--mute:#5d6377;--line:#e3e6ef;--brand:#2f5bea;--brand-ink:#fff;--warn:#fff4e0;--warnink:#7a4a00;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#10131b;--card:#181c27;--ink:#eef0f7;--mute:#a3a9bd;--line:#2a3042;--brand:#6c8dff;--brand-ink:#0b1020;--warn:#2d2410;--warnink:#f1c778}}
:root[data-theme="dark"]{--bg:#10131b;--card:#181c27;--ink:#eef0f7;--mute:#a3a9bd;--line:#2a3042;--brand:#6c8dff;--brand-ink:#0b1020;--warn:#2d2410;--warnink:#f1c778}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;line-height:1.5}
.wrap{max-width:860px;margin:0 auto;padding:20px 16px 48px}
header{display:flex;align-items:center;justify-content:space-between;padding:8px 0 20px}
.logo{font-weight:800;font-size:1.25rem}
.logo span{color:var(--brand)}
.who{font-size:.85rem;color:var(--mute);overflow-wrap:anywhere;text-align:right}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:22px}
h1{font-size:1.8rem;line-height:1.2;margin:0 0 8px}
h2{font-size:1.3rem;margin:0 0 6px}
p{margin:0 0 14px;color:var(--mute)}
label{display:block;font-weight:600;margin-bottom:6px;color:var(--ink)}
input[type=email]{width:100%;padding:13px 14px;border-radius:12px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font-size:1rem}
button{font:inherit;cursor:pointer;border:0;border-radius:12px;padding:13px 18px;font-weight:700;background:var(--brand);color:var(--brand-ink)}
button.ghost{background:transparent;color:var(--ink);border:1px solid var(--line)}
button:disabled{opacity:.55;cursor:not-allowed}
.row{display:flex;gap:12px;flex-wrap:wrap}
.row>*{flex:1 1 220px}
.err{color:#c0392b;font-size:.9rem;min-height:1.2em;margin-top:6px}
.choice{text-align:left;padding:18px;background:var(--card);color:var(--ink);border:1px solid var(--line)}
.choice b{display:block;font-size:1.05rem;margin-bottom:4px}
.choice small{color:var(--mute);font-weight:400}
.rooms{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:12px;margin-top:14px}
.room{background:var(--card);color:var(--ink);border:1px solid var(--line);padding:16px;text-align:left}
.room .em{font-size:1.5rem;display:block;margin-bottom:6px}
.room small{display:block;color:var(--mute);font-weight:400}
.pay{margin-top:18px;border:2px solid var(--brand)}
.notice{background:var(--warn);color:var(--warnink);padding:12px 14px;border-radius:12px;margin:12px 0;font-size:.92rem}
.plans{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px;margin:14px 0}
.plan{border:1px solid var(--line);border-radius:14px;padding:16px;background:var(--bg);cursor:pointer;display:block}
.plan input{margin-right:8px}
.plan .price{font-size:1.5rem;font-weight:800;display:block;color:var(--ink)}
.plan .sub{color:var(--mute);font-size:.88rem}
.plan.on{border-color:var(--brand);box-shadow:0 0 0 2px var(--brand) inset}
.hidden{display:none}
.back{margin-bottom:14px}
</style>
</head>
<body>
<div class="wrap">
<header><div class="logo">Job<span>Room</span></div><div class="who" id="who"></div></header>

<section id="s1" class="card">
<h1>Find work. Find workers.</h1>
<p>Enter your email to get access to the job rooms.</p>
<label for="em">Your email</label>
<input id="em" type="email" placeholder="you@example.com" autocomplete="email">
<div class="err" id="err"></div>
<button id="go" style="margin-top:8px">Continue</button>
</section>

<section id="s2" class="hidden">
<h2>What brings you here?</h2>
<p>Choose one to continue.</p>
<div class="row">
<button class="choice" data-role="seeker"><b>🔎 I’m looking for a job</b><small>Browse rooms by the kind of work you want.</small></button>
<button class="choice" data-role="employer"><b>🏢 I need employees</b><small>Find people by field and skill.</small></button>
</div>
</section>

<section id="s3" class="hidden">
<button class="ghost back" id="back3">← Back</button>
<h2 id="t3"></h2>
<p id="d3"></p>
<div class="rooms" id="rooms"></div>

<div id="paybox" class="card pay hidden">
<h2>Payment required to enter <span id="rn"></span></h2>
<p>Choose a plan to unlock this room.</p>
<div class="plans">
<label class="plan on" id="pm"><input type="radio" name="plan" value="m" checked><span class="price">$10</span><span class="sub">per month</span></label>
<label class="plan" id="py"><input type="radio" name="plan" value="y"><span class="price">$90</span><span class="sub">per year (about $7.50 a month)</span></label>
</div>
<button id="paybtn">Pay and enter</button>
<div class="notice" id="note" style="display:none">This is a preview. Payments are not connected yet, so nothing was charged and the room stays locked.</div>
</div>
</section>
</div>

<script>
(function(){
var st={email:"",role:"",room:""};
var $=function(i){return document.getElementById(i)};
var seekerRooms=[["💻","Tech & IT","Developers, support, data"],["🎨","Creative & Design","Graphics, branding, content"],["🎬","Video Editing","Editors, motion, social video"],["📈","Sales & Marketing","Sales reps, social media"],["🛎️","Customer Service","Call center, chat support"],["🏥","Healthcare","Nurses, caregivers"],["🧾","Admin & Finance","Assistants, accounting"],["🏗️","Construction & Trades","Builders, electricians"],["📚","Education","Teachers, tutors"]];
function show(id){["s1","s2","s3"].forEach(function(x){$(x).classList.toggle("hidden",x!==id)});window.scrollTo(0,0)}
try{var saved=sessionStorage.getItem("jr_email");if(saved){st.email=saved;$("who").textContent=saved;show("s2")}}catch(e){}
$("go").onclick=function(){
var v=$("em").value.trim();
if(!/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(v)){$("err").textContent="Please enter a valid email address.";return}
$("err").textContent="";st.email=v;$("who").textContent=v;
try{sessionStorage.setItem("jr_email",v)}catch(e){}
show("s2")};
$("em").addEventListener("keydown",function(e){if(e.key==="Enter")$("go").click()});
document.querySelectorAll("[data-role]").forEach(function(b){b.onclick=function(){
st.role=b.getAttribute("data-role");
$("t3").textContent=st.role==="seeker"?"Pick the job you want":"Pick who you want to hire";
$("d3").textContent=st.role==="seeker"?"Choose a room to look for openings in that field.":"Choose a room to find people in that field.";
var box=$("rooms");box.textContent="";
seekerRooms.forEach(function(r){
var btn=document.createElement("button");btn.className="room";
var em=document.createElement("span");em.className="em";em.textContent=r[0];
var nm=document.createElement("b");nm.textContent=r[1];
var sm=document.createElement("small");sm.textContent=r[2];
btn.appendChild(em);btn.appendChild(nm);btn.appendChild(sm);
btn.onclick=function(){st.room=r[1];$("rn").textContent="“"+r[1]+"”";$("note").style.display="none";$("paybox").classList.remove("hidden");$("paybox").scrollIntoView({behavior:"smooth",block:"center"})};
box.appendChild(btn)});
$("paybox").classList.add("hidden");show("s3")}});
$("back3").onclick=function(){show("s2")};
function sync(){var y=document.querySelector('input[name=plan]:checked').value==="y";$("py").classList.toggle("on",y);$("pm").classList.toggle("on",!y)}
document.querySelectorAll("input[name=plan]").forEach(function(r){r.onchange=sync});
$("paybtn").onclick=function(){$("note").style.display="block"};
})();
</script>
</body>
</html>
