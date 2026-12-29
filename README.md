<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Zaingamingplayer Bloxd io Update</title> <img src="https://iili.io/wLqpCyd7.jpg" alt="wLqpCyd7.jpg" border="0"></a>
</head>
<body style="background:lime;margin:0;padding:20px;font-family:Arial">

<div style="background:white;color:black;padding:20px;border-radius:15px;text-align:center;max-width:600px;margin:auto">
  <h1>🎮 Zaingamingplayer Bloxd io Update</h1>
  <h1>🎉 Your Welcome! 🎉</h1>
  <h2>👑 Owner: @Zain_Red_YouTube</h2>
  <p>📅 Join Date: January 1, 2023</p>
  <p>Welcome to My Bloxd Shop!</p>
  <a href="https://bloxd.io" target="_blank">
    <button style="background:#00c853;color:white;border:0;padding:15px 30px;font-size:20px;border-radius:10px;cursor:pointer">▶️ PLAY BLOXD.IO</button>
  </a>
  <br><br>
  <a href="https://www.youtube.com/@Zain_Red_YouTube" target="_blank" style="color:#ff0000;font-size:18px;font-weight:bold">🔴 My YouTube: @Zain_Red_YouTube</a>

  <hr>

  <h2>👤 Your Profile</h2>
  <input id="username" placeholder="Your Username / Your Name" style="padding:10px;width:90%;border-radius:8px"><br><br>
  
  <select id="gender" style="padding:10px;width:95%;border-radius:8px">
    <option>👨 Man</option>
    <option>👩 Woman</option>
    <option>👦 Boy</option>
    <option>👧 Girl</option>
  </select><br><br>

  <label>🎂 Birth Date:</label><br>
  <input type="date" id="birth" min="1850-01-01" max="2023-01-01" style="padding:10px;width:90%;border-radius:8px"><br><br>

  <button onclick="saveProfile()" style="background:black;color:lime;padding:12px 25px;border:0;border-radius:10px;font-size:18px">✅ Join Now</button>
  <p id="profile"></p>

  <hr>

  <h2>💬 Message Chat</h2>
  <p style="color:red;font-weight:bold">⚠️ Gali / Bad Word = 🚫 Your Banned! Date: Max 2 Days Ban</p>
  <div id="chat" style="background:#eee;height:150px;overflow:auto;text-align:left;padding:10px;border-radius:10px"></div><br>
  <input id="msg" placeholder="Your message likho..." style="padding:10px;width:70%;border-radius:8px">
  <button onclick="sendMsg()" style="background:#00c853;color:white;padding:10px 15px;border:0;border-radius:8px">Send ➤</button>

</div>

<script>
// View Counter 0 1 2 3...
let v = localStorage.getItem("views") || 0;
v++; localStorage.setItem("views", v);
document.getElementById("views").innerText = v;

function saveProfile(){
  let name = document.getElementById("username").value || "Player";
  let gender = document.getElementById("gender").value;
  let birth = document.getElementById("birth").value;
  document.getElementById("profile").innerHTML = "✅ Welcome <b>"+name+"</b> | "+gender+"<br>🎂 Birth Date: "+birth+"<br>📅 Join: January 1, 2023";
}

function sendMsg(){
  let name = document.getElementById("username").value || "Player";
  let gender = document.getElementById("gender").value;
  let msg = document.getElementById("msg").value;
  if(msg=="") return;
  <img src="https://iili.io/XLc5PL7x.png" alt="XLc5PL7x.png" border="0">
  document.getElementById("chat").innerHTML += "<p><b>"+gender+" "+name+":</b> "+msg+"</p>";
  document.getElementById("msg").value="";
}
</script>
<img src="https://iili.io/XLc5PL7x.png" alt="XLc5PL7x.png" border="0">

</body>
</html>
