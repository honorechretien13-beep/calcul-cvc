# calcul-cvc
App Climatec
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#12304b">
<title>Calcul CVC Pro</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#eef2f6;color:#12304b;font-family:Arial,sans-serif}
header{background:#12304b;color:white;padding:25px 20px;text-align:center}
header h1{margin:0;font-size:27px}
header p{margin:8px 0 0;color:#c9dce9;font-size:14px}
main{max-width:650px;margin:auto;padding:16px}
nav{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:20px}
button{border:0;border-radius:10px;padding:15px 10px;font-size:15px;cursor:pointer;background:white;color:#12304b;font-weight:bold;box-shadow:0 2px 6px #0001}
button.active{background:#087eb5;color:white}
.panel{background:white;border-radius:14px;padding:20px;box-shadow:0 3px 12px #0001}
h2{font-size:21px;margin-top:0}
label{display:block;font-size:14px;font-weight:bold;margin:16px 0 6px}
input,select{width:100%;padding:13px;border:1px solid #bdcbd5;border-radius:8px;font-size:18px;background:#fafcfe;color:#12304b}
.result{background:#e8f5fc;border-left:5px solid #087eb5;padding:20px;margin-top:20px;border-radius:8px}
.result strong{display:block;font-size:32px;margin-top:8px}
.note{font-size:13px;color:#607080;line-height:1.6}
footer{text-align:center;padding:20px;font-size:12px;color:#607080}
</style>
</head>
<body>
<header>
<h1>❄ Calcul CVC Pro</h1>
<p>Froid · Chauffage · Hydraulique · Aéraulique</p>
</header>

<main>
<nav id="menu"></nav>
<section class="panel">
<h2 id="titre"></h2>
<div id="champs"></div>
<div class="result">
Résultat
<strong id="resultat">—</strong>
</div>
<p class="note" id="note"></p>
</section>
</main>

<footer>Calcul CVC Pro — Version 1.0<br>
Outil d'aide au dimensionnement technique</footer>

<script>
const outils = [
{
nom:"❄ Puissance froid",
titre:"Puissance frigorifique",
champs:[
["depart","Départ eau (°C)",7],
["retour","Retour eau (°C)",12],
["debit","Débit d'eau (m³/h)",50]
],
calcul:v=>v.retour>v.depart && v.debit>=0
?v.debit*(v.retour-v.depart)*1.163:NaN,
unite:"kW",
note:"P = débit × ΔT × 1,163. Eau pure. La puissance disponible du groupe froid dépend également des performances constructeur."
},
{
nom:"🔥 Puissance chaud",
titre:"Puissance calorifique",
champs:[
["depart","Départ eau (°C)",80],
["retour","Retour eau (°C)",60],
["debit","Débit d'eau (m³/h)",20]
],
calcul:v=>v.depart>v.retour && v.debit>=0
?v.debit*(v.depart-v.retour)*1.163:NaN,
unite:"kW",
note:"Calcul hydraulique approximatif pour de l'eau pure."
},
{
nom:"💧 Débit hydraulique",
titre:"Débit d'eau nécessaire",
champs:[
["puissance","Puissance (kW)",440],
["depart","Départ eau (°C)",7],
["retour","Retour eau (°C)",12]
],
calcul:v=>v.puissance>=0
?v.puissance/(1.163*Math.abs(v.retour-v.depart)):NaN,
unite:"m³/h",
note:"Débit = puissance / (1,163 × ΔT). Applicable en froid et en chauffage pour de l'eau pure."
},
{
nom:"🌡 Delta T",
titre:"Écart de température",
champs:[
["puissance","Puissance (kW)",440],
["debit","Débit d'eau (m³/h)",75]
],
calcul:v=>v.debit>0 && v.puissance>=0
?v.puissance/(1.163*v.debit):NaN,
unite:"°C",
note:"ΔT = puissance / (débit × 1,163)."
},
{
nom:"🧪 Eau glycolée",
titre:"Puissance avec eau glycolée",
champs:[
["debit","Débit (m³/h)",50],
["delta","Delta T (°C)",5],
["rho","Masse volumique (kg/m³)",1000],
["cp","Chaleur spécifique (kJ/kg/K)",4.186]
],
calcul:v=>v.debit>=0 && v.delta>=0 && v.rho>0 && v.cp>0
?v.debit*v.delta*v.rho*v.cp/3600:NaN,
unite:"kW",
note:"Renseigner la masse volumique et la chaleur spécifique selon le type de glycol, sa concentration et sa température. Les valeurs initiales correspondent à l'eau pure."
},
{
nom:"💨 Chauffage air",
titre:"Puissance de chauffage d'air",
champs:[
["debit","Débit d'air (m³/h)",20000],
["entree","Température entrée (°C)",20],
["sortie","Température souhaitée (°C)",60]
],
calcul:v=>v.sortie>=v.entree && v.debit>=0
?v.debit*(v.sortie-v.entree)*0.00034:NaN,
unite:"kW",
note:"Puissance sensible approximative. Air de densité standard. Hors pertes thermiques, humidité et renouvellement supplémentaire."
},
{
nom:"🔄 Brassage air",
titre:"Débit de brassage d'air",
champs:[
["longueur","Longueur du local (m)",6],
["largeur","Largeur du local (m)",4],
["hauteur","Hauteur du local (m)",3.5],
["taux","Nombre de brassages par heure",10]
],
calcul:v=>Object.values(v).every(x=>x>=0)
?v.longueur*v.largeur*v.hauteur*v.taux:NaN,
unite:"m³/h",
note:"Débit de brassage = volume × taux de brassage. Ne constitue pas un dimensionnement réglementaire de ventilation."
},
{
nom:"🛢 Volume tampon",
titre:"Volume tampon théorique",
champs:[
["puissance","Puissance excédentaire (kW)",100],
["temps","Temps minimal de fonctionnement (min)",5],
["delta","Variation de température admissible (°C)",5]
],
calcul:v=>v.puissance>=0 && v.temps>=0 && v.delta>0
?v.puissance*v.temps*60/(4.186*v.delta):NaN,
unite:"litres",
note:"Volume total d'eau théorique nécessaire pour limiter les cycles courts. Déduire le volume utile existant et respecter le minimum constructeur."
},
{
nom:"🔢 Conversions",
titre:"Conversion de puissance",
champs:[
["puissance","Puissance (kW)",100]
],
calcul:v=>v.puissance>=0
?v.puissance*860:NaN,
unite:"frigories/h",
note:"1 kW ≈ 860 frigories/h ≈ 3 412 BTU/h."
}
];

let actif=0;
const sauvegarde={};
const menu=document.getElementById("menu");

outils.forEach((outil,i)=>{
const bouton=document.createElement("button");
bouton.textContent=outil.nom;
bouton.onclick=()=>ouvrir(i);
menu.appendChild(bouton);
});

function ouvrir(i){
actif=i;
const outil=outils[i];
document.getElementById("titre").textContent=outil.titre;
document.getElementById("note").textContent=outil.note;
const zone=document.getElementById("champs");
zone.innerHTML="";
outil.champs.forEach(([id,nom,valeur])=>{
const label=document.createElement("label");
label.textContent=nom;
label.htmlFor=id;
const input=document.createElement("input");
input.id=id;
input.type="number";
input.step="any";
input.inputMode="decimal";
input.value=sauvegarde[i]?.[id]??valeur;
input.addEventListener("input",calculer);
zone.append(label,input);
});
Array.from(menu.children).forEach((b,j)=>{
b.classList.toggle("active",i===j);
});
calculer();
}

function calculer(){
const outil=outils[actif];
const valeurs={};
let valide=true;
outil.champs.forEach(([id])=>{
const champ=document.getElementById(id);
valeurs[id]=champ.valueAsNumber;
if(!Number.isFinite(valeurs[id]))valide=false;
});
sauvegarde[actif]=valeurs;
const resultat=valide?outil.calcul(valeurs):NaN;
document.getElementById("resultat").textContent=
Number.isFinite(resultat)
?resultat.toLocaleString("fr-FR",{maximumFractionDigits:2})+" "+outil.unite
:"Vérifier les valeurs";
}

ouvrir(0);
</script>
</body>
</html>
