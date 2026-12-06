
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>FF Sensitivity Tool</title>

<style>
body {
  background: #101010;
  color: white;
  font-family: Arial;
  text-align: center;
  padding: 15px;
}
.container {
  max-width: 420px;
  margin: auto;
  background: #202020;
  padding: 20px;
  border-radius: 15px;
}
h2 {color: red;}
select, button {
  width: 100%;
  padding: 13px;
  margin: 10px 0;
  border-radius: 8px;
  border: none;
  font-size: 16px;
}
select {background: #333; color: white;}
button {
  background: red;
  color: white;
  font-weight: bold;
}
.result {
  background: #303030;
  padding: 12px;
  margin: 10px 0;
  border-radius: 8px;
  text-align: left;
}
</style>
</head>

<body>
<div class="container">
<h2>🔥 FF SENSITIVITY</h2>
<p>Select Your Mobile</p>

<select id="phone" onchange="showSettings()">
<option value="">Select Mobile</option>
<option value="moto">Moto G04</option>
<option value="redmi">Redmi</option>
<option value="samsung">Samsung</option>
<option value="realme">Realme</option>
<option value="vivo">Vivo</option>
<option value="oppo">Oppo</option>
</select>

<div id="settings">
Select your mobile first
</div>

<button onclick="copySettings()">COPY SETTINGS</button>
</div>

<script>
const data = {
moto: [185,175,165,150,90,100],
redmi: [190,180,170,155,95,105],
samsung: [180,170,160,145,85,95],
realme: [190,180,170,155,90,100],
vivo: [185,175,165,150,90,100],
oppo: [180,175,160,145,85,95]
};

function showSettings() {
 let phone = document.getElementById("phone").value;
 let names = [
 "General",
 "Red Dot",
 "2X Scope",
 "4X Scope",
 "Sniper Scope",
 "Free Look"
 ];

 if (!phone) {
  document.getElementById("settings").innerHTML =
  "Select your mobile first";
  return;
 }

 let values = data[phone];
 let html = "";

 names.forEach((name, i) => {
  html += `<div class="result">
  ${name}: <b>${values[i]}</b>
  </div>`;
 });

 document.getElementById("settings").innerHTML = html;
}

function copySettings() {
 let phone = document.getElementById("phone").value;
 if (!phone) {
  alert("Select your mobile first!");
  return;
 }

 let names = ["General","Red Dot","2X Scope",
 "4X Scope","Sniper Scope","Free Look"];

 let output = names.map((n,i) =>
 n + ": " + data[phone][i]).join("\n");

 navigator.clipboard.writeText(output)
 .then(() => alert("Settings Copied!"))
 .catch(() => alert(output));
}
</script>
</body>
</html>
