# blackhat
hacker 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>System Breach</title>
<style>
body{
  background:black;
  color:#00ff00;
  font-family: monospace;
  text-align:center;
  padding-top:50px;
}
h1{font-size:28px;}
#log{margin-top:30px; white-space:pre-line;}
.blink{animation:blink 1s infinite;}
@keyframes blink{50%{opacity:0;}}
</style>
</head>
<body>

<h1 class="blink">⚠ SYSTEM BREACH DETECTED ⚠</h1>
<div id="log"></div>

<script>
const msgs = [
"Conectando ao servidor...",
"Rastreando dispositivo...",
"Localizando IP...",
"Acessando dados privados...",
"Extraindo informações...",
"Seus dados foram vazados.",
"Você está sendo rastreado."
];

let i=0;
function type(){
  if(i<msgs.length){
    document.getElementById("log").innerHTML += msgs[i] + "\n";
    i++;
    setTimeout(type, 900);
  }
}
type();
</script>

</body>
</html>
