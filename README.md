# index.html.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#07110d">
<title>EarnHub</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#07110d;color:#fff;font-family:Arial,sans-serif;padding:20px 16px 90px}
header{display:flex;justify-content:space-between;align-items:center}
.logo{font-size:24px;font-weight:800;color:#75f5a4}
.tag{color:#9ca9a1;font-size:12px}
h1{font-size:25px;margin:28px 0 5px}
p{color:#9ca9a1;font-size:14px}
.balance{background:linear-gradient(130deg,#174b32,#10251b);padding:22px;border-radius:20px;margin-top:22px;border:1px solid #286c47}
.balance small{color:#b6d8c2}
.amount{font-size:34px;font-weight:bold;margin:10px 0}
.section{margin-top:28px}
.section h2{font-size:18px}
.tasks{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.task{background:#111e17;padding:17px 12px;border-radius:15px;border:1px solid #20372a}
.task b{display:block;margin:10px 0 5px}
.task span{color:#8ed9a7;font-size:12px}
.icon{font-size:25px}
button{border:0;border-radius:10px;padding:11px 15px;background:#71e99c;color:#07110d;font-weight:bold;margin-top:10px}
.nav{position:fixed;bottom:0;left:0;right:0;background:#101b14;border-top:1px solid #26392c;display:flex;justify-content:space-around;padding:13px 5px}
.nav button{background:transparent;color:#aab8ae;margin:0;padding:8px;font-size:12px}
.nav button.active{color:#76f3a2}
.page{display:none}.page.active{display:block}
.note{font-size:11px;line-height:1.5;color:#829087;margin-top:22px}
</style>
</head>
<body>
<header>
<div class="logo">✦ EarnHub</div>
<div class="tag">GLOBAL OPPORTUNITIES 🌍</div>
</header>

<div id="home" class="page active">
<h1>Welcome to EarnHub!</h1>
<p>Explore opportunities. Complete tasks. Grow.</p>
<div class="balance">
<small>Your demo EHP balance</small>
<div class="amount"><span id="points">100</span> EHP</div>
<small>Demo points only · No cash value</small>
</div>
<div class="section">
<h2>Explore EarnHub</h2>
<div class="tasks">
<div class="task"><div class="icon">📋</div><b>Daily Tasks</b><span>Discover opportunities</span></div>
<div class="task"><div class="icon">🎁</div><b>Rewards</b><span>Demo rewards area</span></div>
<div class="task"><div class="icon">👥</div><b>Referrals</b><span>Invite friends</span></div>
<div class="task"><div class="icon">👛</div><b>Wallet</b><span>View demo points</span></div>
</div>
</div>
</div>

<div id="tasks" class="page">
<h1>Tasks</h1>
<p>New opportunities will appear here.</p>
<div class="task"><div class="icon">🚀</div><b>Coming Soon</b><span>Tasks are not active yet.</span></div>
</div>

<div id="wallet" class="page">
<h1>My Wallet</h1>
<div class="balance"><small>Demo balance</small><div class="amount"><span id="walletPoints">100</span> EHP</div><small>These points cannot be withdrawn or exchanged.</small></div>
</div>

<div id="profile" class="page">
<h1>My Profile</h1>
<div class="task"><b>EarnHub Member</b><span>Welcome to the community 🌍</span></div>
<p>Account features will be added later.</p>
</div>

<p class="note">EarnHub is currently a demo. No real earning, advertisements, deposits or withdrawals are active. Never pay anyone to access tasks.</p>

<nav class="nav">
<button class="active" onclick="showPage('home',this)">🏠 Home</button>
<button onclick="showPage('tasks',this)">📋 Tasks</button>
<button onclick="showPage('wallet',this)">👛 Wallet</button>
<button onclick="showPage('profile',this)">👤 Profile</button>
</nav>

<script>
const tg=window.Telegram?.WebApp;
if(tg){tg.ready();tg.expand();}
function showPage(id,button){
document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
document.getElementById(id).classList.add('active');
document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
button.classList.add('active');
}
</script>
</body>
</html>

