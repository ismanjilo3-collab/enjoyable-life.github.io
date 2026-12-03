
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Enjoyable Life -247</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#f1f5ff;color:#172554}
header{padding:28px 15px;text-align:center;color:white;background:linear-gradient(120deg,#172554,#2563eb,#9333ea)}
header h1{margin:0}
main{max-width:850px;margin:20px auto;padding:14px}
.card{background:white;padding:20px;margin:15px 0;border-radius:15px;box-shadow:0 3px 14px #0001}
input{width:100%;padding:13px;margin:8px 0;border:1px solid #cbd5e1;border-radius:8px}
button{padding:13px;border:0;border-radius:8px;background:#2563eb;color:white;font-weight:bold;cursor:pointer}
.full{width:100%;margin:6px 0}
.menu{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.hidden{display:none}
.info{color:#64748b;line-height:1.5}
footer{text-align:center;padding:25px;color:#64748b}
</style>
</head>
<body>

<header>
<h1>Enjoyable Life -247</h1>
<p>Learn • Participate • Grow</p>
</header>

<main>
<section class="card" id="login">
<h2>Welcome</h2>
<p>Create your account or log in.</p>
<input id="name" placeholder="Full name">
<input id="phone" placeholder="Phone number">
<input id="password" type="password" placeholder="Password">
<button class="full" onclick="register()">Create Account</button>
<button class="full" onclick="loginUser()">Log In</button>
<p id="message" class="info"></p>
</section>

<section id="dashboard" class="hidden">
<div class="card">
<h2>My Dashboard</h2>
<p id="welcome"></p>
<p class="info">Welcome to Enjoyable Life -247.</p>
</div>

<div class="card">
<h3>Platform Menu</h3>
<div class="menu">
<button onclick="showPage('tasks')">Tasks & Rewards</button>
<button onclick="showPage('team')">My Team</button>
<button onclick="showPage('profile')">My Profile</button>
<button onclick="showPage('withdraw')">Withdrawals</button>
<button onclick="showPage('about')">About Us</button>
<button onclick="showPage('help')">Help Center</button>
</div>
</div>

<div class="card" id="page">
<h3>Welcome!</h3>
<p>Select a menu item.</p>
</div>
<button class="full" onclick="logout()">Log Out</button>
</section>
</main>

<footer>© 2026 Enjoyable Life -247</footer>

<script>
function register(){
 const name=document.getElementById("name").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const password=document.getElementById("password").value;
 if(!name||!phone||!password){
  document.getElementById("message").textContent="Please fill in all fields.";
  return;
 }
 document.getElementById("message").textContent=
 "Account registration needs the secure server connection to be configured.";
}
function loginUser(){
 document.getElementById("message").textContent=
 "Login needs the secure authentication service to be connected.";
}
function showPage(page){
 const pages={
 tasks:["Tasks & Rewards","Verified tasks will be displayed here after the task system is configured."],
 team:["My Team","Referral features will be available after secure backend setup."],
 profile:["My Profile","Your account profile will be displayed here."],
 withdraw:["Withdrawal Requests","Withdrawal service is not active until official payment integration and secure approval are configured."],
 about:["About Us","Enjoyable Life -247 is a platform for learning and participation."],
 help:["Help Center","Contact the platform administrator for support."]
 };
 document.getElementById("page").innerHTML=
 "<h3>"+pages[page][0]+"</h3><p class='info'>"+pages[page][1]+"</p>";
}
function logout(){
 document.getElementById("dashboard").classList.add("hidden");
 document.getElementById("login").classList.remove("hidden");
}
</script>
</body>
</html>
