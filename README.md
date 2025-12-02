# Kretingos_apokalipse
Game
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Kretingos Apokalipsė</title>
<style>
body{font-family:sans-serif;padding:20px;} 
button{margin:5px;padding:10px;}
</style>
</head>
<body>
<h1>Kretingos Apokalipsė</h1>
<div id="text">Tu atsibundi prie Trečio Prūdo. Mieste chaosas. Kur eisi?</div>
<div id="choices"></div>
<script>
const scenes={
 start:{text:"Tu atsibundi prie Trečio Prūdo. Kur eisi?",
  choices:[
   {t:"Į pranciškonus",go:"fr"},
   {t:"Į stadioną",go:"stad"},
   {t:"Į ligoninę",go:"hosp"},
   {t:"Į parduotuves",go:"shops"}
  ]},
 fr:{text:"Pranciškonai slepiasi požemiuose. Vienas jų klausia: „Ar padėsi ginti miestą?“",
  choices:[
   {t:"Taip",go:"fr_yes"},
   {t:"Ne",go:"fr_no"}
  ]},
 fr_yes:{text:"Gauni improvizuotą ginklą ir užduotį sutvarkyti chaosą stadione.",choices:[{t:"Į stadioną",go:"stad"}]},
 fr_no:{text:"Pranciškonai tave išvaro. Gatvėje girdisi sprogimai.",choices:[{t:"Bėgti į parduotuves",go:"shops"}]},
 stad:{text:"Stadione minia panikuoja. Draugas šaukia, kad matė ateivius virš ligoninės.",choices:[{t:"Į ligoninę",go:"hosp"}]},
 hosp:{text:"Ligoninė apleista. Viduje kažkas juda. Kažkas sugriebia tave.",choices:[{t:"Rėkti",go:"end"},{t:"Bėgti",go:"start"}]},
 shops:{text:"Parduotuvių kvartalas išplėštas. Randi maisto ir radijo raciją.",choices:[{t:"Eiti į pranciškonus",go:"fr"}]},
 end:{text:"Tamsa tave praryja. Kretingos likimas lieka neaiškus.",choices:[{t:"Pradėti iš naujo",go:"start"}]}
};
function show(s){
 document.getElementById("text").textContent=scenes[s].text;
 let c=document.getElementById("choices");
 c.innerHTML="";
 scenes[s].choices.forEach(ch=>{
   let b=document.createElement("button");
   b.textContent=ch.t;
   b.onclick=()=>show(ch.go);
   c.appendChild(b);
 });
}
show("start");
</script>
</body>
</html>
