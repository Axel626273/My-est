<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>¿Qué tipo de persona eres?</title>

<style>
body{
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg,#667eea,#764ba2);
    margin:0;
    padding:20px;
}

.tarjeta{
    max-width:500px;
    margin:auto;
    background:white;
    padding:25px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 5px 20px rgba(0,0,0,.2);
}

.progreso{
    width:100%;
    height:12px;
    background:#ddd;
    border-radius:20px;
    overflow:hidden;
    margin-bottom:20px;
}

.barra{
    height:100%;
    width:0%;
    background:#764ba2;
    transition:.3s;
}

button{
    width:100%;
    padding:14px;
    margin-top:10px;
    border:none;
    border-radius:12px;
    font-size:16px;
    cursor:pointer;
}

.si{
    background:#4CAF50;
    color:white;
}

.no{
    background:#f44336;
    color:white;
}

.compartir{
    background:#25D366;
    color:white;
}
</style>
</head>

<body>

<div class="tarjeta">

<h1>✨ ¿Qué tipo de persona eres? ✨</h1>

<div class="progreso">
<div class="barra" id="barra"></div>
</div>

<p id="contador">Pregunta 1 de 15</p>

<h2 id="pregunta"></h2>

<button class="si" onclick="responder(true)">Sí</button>
<button class="no" onclick="responder(false)">No</button>

<div id="resultado"></div>

</div>

<script>

const preguntas = [
"¿Te gusta aprender cosas nuevas?",
"¿Ayudas a otras personas cuando puedes?",
"¿Te consideras creativo?",
"¿Te gusta cumplir tus metas?",
"¿Te emocionan los nuevos retos?",
"¿Te gusta trabajar en equipo?",
"¿Te esfuerzas por mejorar cada día?",
"¿Te gusta hacer reír a los demás?",
"¿Te consideras responsable?",
"¿Te gusta probar cosas nuevas?",
"¿Te adaptas rápido a los cambios?",
"¿Te gusta escuchar a otras personas?",
"¿Te consideras amable?",
"¿Intentas mantener una actitud positiva?",
"¿Tienes sueños grandes para tu futuro?"
];

let actual = 0;
let puntos = 0;

const pregunta = document.getElementById("pregunta");
const contador = document.getElementById("contador");
const barra = document.getElementById("barra");

mostrar();

function mostrar(){
    pregunta.innerText = preguntas[actual];
    contador.innerText = `Pregunta ${actual+1} de ${preguntas.length}`;
    barra.style.width = ((actual)/preguntas.length)*100 + "%";
}

function responder(si){

    if(si) puntos++;

    actual++;

    if(actual < preguntas.length){
        mostrar();
    }else{

        barra.style.width = "100%";

        let porcentaje = Math.round((puntos/preguntas.length)*100);

        let tipo = "";

        if(porcentaje >= 80){
            tipo = "🚀 Soñador y Determinado";
        }
        else if(porcentaje >= 60){
            tipo = "🌟 Positivo y Creativo";
        }
        else if(porcentaje >= 40){
            tipo = "🤔 Reflexivo";
        }
        else{
            tipo = "😎 Tranquilo";
        }

        document.querySelector(".si").style.display="none";
        document.querySelector(".no").style.display="none";
        pregunta.style.display="none";
        contador.style.display="none";

        document.getElementById("resultado").innerHTML = `
        <h2>${tipo}</h2>
        <h3>Coincidencia: ${porcentaje}%</h3>
        <p>Comparte tu resultado con tus amigos.</p>

        <button class="compartir" onclick="compartir()">
        Compartir en WhatsApp
        </button>
        `;
    }
}

function compartir(){
    let texto =
    "✨ Hice este test de personalidad y obtuve un resultado. ¡Hazlo tú también!";

    window.open(
    "https://wa.me/?text=" + encodeURIComponent(texto),
    "_blank"
    );
}

</script>

</body>
</html>
