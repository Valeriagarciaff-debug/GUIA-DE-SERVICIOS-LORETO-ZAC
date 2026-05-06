<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Guía de Servicios en Loreto</title>

<style>
:root{
--azul:#3b82f6;
--morado:#8b5cf6;
--rosa:#ec4899;
--texto:#f1f5f9;
}

body{
font-family:'Segoe UI',sans-serif;
margin:0;
background: linear-gradient(rgba(0,0,0,0.7),rgba(0,0,0,0.8)), url("loreto.jpg");
background-size:cover;
background-position:center;
background-attachment:fixed;
color:var(--texto);
}

header{
text-align:center;
padding:60px 15px;
background: rgba(0,0,0,0.4);
backdrop-filter: blur(10px);
}

header h1{
font-size: clamp(22px, 5vw, 34px);
}

nav{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:10px;
background: rgba(255,255,255,0.15);
backdrop-filter: blur(10px);
padding:10px;
position:sticky;
top:0;
}

nav a{
color:white;
text-decoration:none;
}

.section{
max-width:1100px;
margin:auto;
padding:20px 15px;
}

input{
width:100%;
padding:12px;
border-radius:12px;
border:none;
margin:10px 0;
}

button{
border:none;
padding:10px 12px;
border-radius:10px;
margin:4px;
cursor:pointer;
background: linear-gradient(45deg,var(--rosa),var(--morado));
color:white;
}

#lista{
display:grid;
grid-template-columns:1fr;
gap:15px;
}

@media(min-width:600px){
#lista{grid-template-columns:1fr 1fr;}
}

@media(min-width:900px){
#lista{grid-template-columns:1fr 1fr 1fr;}
}

.card{
background: rgba(255,255,255,0.15);
backdrop-filter: blur(10px);
padding:15px;
border-radius:15px;
transition:.3s;
}

.card:hover{
transform:translateY(-5px);
}

.card h3{
margin:5px 0;
}

.card p{
margin:3px 0;
font-size:13px;
}

.card a{
color:#93c5fd;
text-decoration:none;
}

.fav{
float:right;
cursor:pointer;
}

.estrellas span{
font-size:18px;
cursor:pointer;
}

iframe{
width:100%;
height:220px;
border-radius:15px;
border:none;
}

form{
background: rgba(255,255,255,0.9);
padding:15px;
border-radius:15px;
color:black;
}
</style>
</head>

<body>

<header>
<h1>Guía de Servicios en Loreto</h1>
<p>Encuentra servicios fácil y rápido</p>
</header>

<nav>
<a href="#servicios">Servicios</a>
<a href="#mapa">Mapa</a>
<a href="#registro">Registrar</a>
</nav>

<div class="section" id="servicios">

<h2>Servicios</h2>

<input type="text" placeholder="Buscar..." onkeyup="buscar(this.value)">

<div>
<button onclick="filtrar('cerrajería')">🔐</button>
<button onclick="filtrar('comida')">🍽️</button>
<button onclick="filtrar('carpintería')">🪵</button>
<button onclick="filtrar('eléctrico')">⚡</button>
<button onclick="filtrar('cerámica')">🏺</button>
<button onclick="filtrar('albañil')">🧱</button>
<button onclick="mostrar(negocios)">🔄</button>
</div>

<div id="lista"></div>
</div>

<div class="section" id="mapa">
<h2>Ubicación</h2>
<iframe src="https://maps.google.com/maps?q=Loreto%20Zacatecas&output=embed"></iframe>
</div>

<div class="section" id="registro">
<h2>Registrar negocio</h2>

<form action="https://formsubmit.co/lopezandrea80444@gmail.com" method="POST">
<input name="Nombre" placeholder="Nombre" required>
<input name="Tipo" placeholder="Tipo" required>
<input name="Dirección" placeholder="Dirección" required>
<input name="Teléfono" placeholder="Teléfono" required>

<button type="submit">Enviar</button>

<input type="hidden" name="_captcha" value="false">
<input type="hidden" name="_next" value="gracias.html">
<input type="hidden" name="_subject" value="Nuevo negocio registrado">

</form>

</div>

<script>

let negocios=[

{nombre:"Cerrajería Loreto",tipo:"cerrajería",direccion:"Colegio Militar 501, Centro, Loreto Zacatecas",telefono:"4961258989"},

{nombre:"La Mancha",tipo:"comida",direccion:"Heroico Colegio Militar #615",telefono:"4961349697"},

{nombre:"Carpintería Hernández",tipo:"carpintería",direccion:"Silvestre Revueltas 900-A",telefono:"4961226521"},

{nombre:"Embobinados Loreto",tipo:"eléctrico",direccion:"Loreto",telefono:"4962091629"},

{nombre:"Cerámica y Novedades Rosa",tipo:"cerámica",direccion:"Francisco Villa #509-B",telefono:"4961558660"},

{nombre:"Gorditas Doña Tere",tipo:"comida",direccion:"Frente a la escuela Jaime",telefono:"4961395021"},

{nombre:"Albañil Andrés",tipo:"albañil",direccion:"Sin dirección disponible",telefono:"4961015517"}

];

function mostrar(lista){
let html="";
lista.forEach(n=>{
let rating=localStorage.getItem(n.nombre)||0;
let fav=localStorage.getItem("fav_"+n.nombre);

html+=`
<div class="card">
<div class="fav" onclick="toggleFav('${n.nombre}')">${fav?'❤️':'🤍'}</div>

<h3>${n.nombre}</h3>
<p>${n.tipo}</p>
<p>${n.direccion}</p>
<p><a href="tel:${n.telefono}">📞 ${n.telefono}</a></p>

<div class="estrellas">
${[1,2,3,4,5].map(num=>`
<span onclick="calificar('${n.nombre}',${num})"
style="color:${num<=rating?'gold':'gray'}">★</span>
`).join('')}
</div>

<p>${rating} ⭐</p>
</div>
`;
});
document.getElementById("lista").innerHTML=html;
}

function buscar(texto){
texto=texto.toLowerCase();
mostrar(negocios.filter(n=>
n.nombre.toLowerCase().includes(texto) ||
n.tipo.toLowerCase().includes(texto)
));
}

function filtrar(tipo){
mostrar(negocios.filter(n=>n.tipo.includes(tipo)));
}

function calificar(nombre,valor){
localStorage.setItem(nombre,valor);
mostrar(negocios);
}

function toggleFav(nombre){
let key="fav_"+nombre;
if(localStorage.getItem(key)){
localStorage.removeItem(key);
}else{
localStorage.setItem(key,true);
}
mostrar(negocios);
}

mostrar(negocios);

</script>

</body>
</html>
