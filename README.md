<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>SENAV Extintores</title>
<script src="https://cdn.jsdelivr.net/npm/xlsx/dist/xlsx.full.min.js"></script>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body { font-family: Arial; background:#eef2f6; margin:15px; }
header { display:flex; gap:15px; border-bottom:3px solid #0b3c5d; padding-bottom:10px; }
.logo { width:80px;height:80px;border:2px solid #0b3c5d;display:flex;align-items:center;justify-content:center; }
h1 { margin:0;color:#0b3c5d; }
.form, .login { background:#fff;padding:12px;border-radius:8px;margin-top:10px; }
input,select,button { padding:6px;margin:4px;width:100%; }
button { background:#0b3c5d;color:#fff;border:none;border-radius:5px; }
.mes { background:#0b3c5d;color:white;padding:6px;margin-top:20px; }
table { width:100%;border-collapse:collapse;background:white; }
th,td { border:1px solid #ccc;padding:5px;text-align:center; }
.vigente { background:#c7f2c2; }
.vencido { background:#f8b4b4; }
@media print { button,.form,.login { display:none; } }
</style>
</head>

<body>

<header>
<div class="logo">LOGO</div>
<div>
<h1>SENAV</h1>
<b>Servicios Navales de Mazatlán</b><br>Inventario de Extintores
</div>
</header>

<div class="login">
<b>Login</b><br>
Usuario <input id="user" placeholder="Usuario">
Contraseña <input type="password" id="pass" placeholder="Contraseña">
<button onclick="login()">Entrar</button>
<div id="loginMsg" style="color:red;"></div>
</div>

<div class="form" style="display:none">
<b>Registrar extintor</b><br>
Agente <select id="agente"><option>PQS</option><option>CO2</option></select>
Estado <select id="estado"><option>Bueno</option><option>Regular</option><option>Malo</option></select>
Ubicación <input id="ubicacion">
Fecha Recarga <input type="date" id="fecha">
Observaciones <input id="obs">
<button onclick="agregar()">Agregar</button>
<button onclick="exportar()">Exportar Excel</button>
<button onclick="window.print()">Imprimir</button>
</div>

<div id="listas"></div>

<script>
// 🟢 USUARIOS (editar aquí para agregar más)
const usuarios = [
  {user:"admin", pass:"1234"},
  {user:"seguridad", pass:"5678"}
];

// 🟢 DATOS
const meses=["ENERO","FEBRERO","MARZO","ABRIL","MAYO","JUNIO","JULIO","AGOSTO","SEPTIEMBRE","OCTUBRE","NOVIEMBRE","DICIEMBRE"];
let datos=JSON.parse(localStorage.getItem("senav"))||[];
let currentUser = null;

// 🟢 LOGIN
function login(){
  const u=document.getElementById("user").value;
  const p=document.getElementById("pass").value;
  const valid=usuarios.find(x=>x.user===u && x.pass===p);
  if(valid){
    currentUser=u;
    document.querySelector(".login").style.display="none";
    document.querySelector(".form").style.display="block";
    mostrar();
  } else {
    document.getElementById("loginMsg").innerText="Usuario o contraseña incorrecta";
  }
}

// 🟢 AGREGAR REGISTRO
function agregar(){
  if(!currentUser) return alert("Debes ingresar primero");
  const hoy=new Date();
  const mes=meses[hoy.getMonth()], anio=hoy.getFullYear();
  const f=new Date(fecha.value);
  if(!f.valueOf()) return alert("Selecciona fecha");
  let v=new Date(f); v.setFullYear(v.getFullYear() + (agente.value==="PQS"?1:2));
  datos.push({
    mes,anio,agente:agente.value,estado:estado.value,
    ubicacion:ubicacion.value,fecha:fecha.value,
    venc:v.toISOString().split("T")[0],
    vigencia:new Date()>v?"VENCIDO":"VIGENTE",
    obs:obs.value, user:currentUser
  });
  localStorage.setItem("senav",JSON.stringify(datos));
  mostrar();
}

// 🟢 MOSTRAR LISTAS POR MES
function mostrar(){
  listas.innerHTML="";
  const g={};
  datos.forEach(d=>{const k=d.mes+" "+d.anio;(g[k]=g[k]||[]).push(d)});
  for(let k in g){
    listas.innerHTML+=`<div class="mes">${k}</div><table>
    <tr><th>#</th><th>Agente</th><th>Ubicación</th><th>Estado</th><th>Recarga</th><th>Vence</th><th>Vigencia</th><th>Usuario</th></tr>`+
    g[k].map((d,i)=>`<tr class="${d.vigencia=="VENCIDO"?"vencido":"vigente"}">
    <td>${i+1}</td><td>${d.agente}</td><td>${d.ubicacion}</td>
    <td>${d.estado}</td><td>${d.fecha}</td><td>${d.venc}</td><td>${d.vigencia}</td><td>${d.user}</td>
    </tr>`).join("")+"</table>";
  }
}

// 🟢 EXPORTAR
function exportar(){
  const wb=XLSX.utils.book_new();
  const g={};
  datos.forEach(d=>{const k=d.mes+" "+d.anio;(g[k]=g[k]||[]).push(d)});
  for(let k in g){
    const ws=XLSX.utils.json_to_sheet(g[k]);
    XLSX.utils.book_append_sheet(wb,ws,k);
  }
  XLSX.writeFile(wb,"SENAV_EXTINTORES.xlsx");
}
</script>

</body>
</html>
