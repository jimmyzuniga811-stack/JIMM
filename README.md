<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>INSTITUTO GUBERNAMENTAL JOSE RAMIREZ SOTO</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family: Arial, sans-serif;
    background-color: white;
}

/* HEADER */
header{
    background-color: #800020; /* Azul */
    color:white;
    display:flex;
    justify-content: space-between;
    align-items: center;
    padding:15px 40px;
}

.logo{
    font-size:22px;
    font-weight: bold;
}

nav ul{
    list-style: none;
    display: flex;
}

nav ul li{
    margin-left:20px;
}

nav ul li a{
    text-decoration:none;
    color:white;
    font-weight:bold;
    transition:0.3s;
}

nav ul li a:hover{
    color:#800020; /* Ocre */
}

/* IMAGEN PRINCIPAL */
.banner{
    background-image: url("img/WhatsApp\ Image\ 2026-03-04\ at\ 2.26.39\ PM.jpeg");
    background-size: cover;
    background-position: center;
    height:400px;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
    font-size:35px;
    font-weight: bold;
    text-shadow: 2px 2px 5px black;
}

/* SERVICIOS */
.servicios{
    padding: 50px;
    background-color: #f1faee;
    text-align: center;
}

.servicios h2{
    margin-bottom:30px;
    color:#e63946; /* Rojo */
}

.contenedor-servicios{
    display: flex;
    justify-content: space-around;
    flex-wrap:wrap;
}

.card{
    background: white;
    width:300px;
    padding:20px;
    margin:15px;
    border-radius:10px;
    box-shadow:0px 4px 8px rgba(0, 0, 0, 0.2);
    border-top:5px solid #800020; /* Ocre */
    transition:0.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card h3{
    margin-bottom:15px;
    color:#800020; /* Azul */
}

/* INFORMACION */
.informacion{
    padding:50px;
    text-align:center;
    background-color: white;
}

.informacion h2{
    color:#e63946;
    margin-bottom:20px;
}

footer{
    background-color: #800020;
    color: white;
    text-align: center;
    padding: 20px 40px;
    margin-top:30px;
}

</style>
</head>

<body>

<header>
    <div class="logo">INSTITUTO JOSÉ RAMÍREZ SOTO</div>
    <nav>
        <ul>
            <li><a href="index.html">Inicio</a></li>
            <li><a href="servicios.html">Servicios</a></li>
            <li><a href="contacto.html">Contacto</a></li>
             <li><a href="carreras.html">Carreras</a></li>
        </ul>
    </nav>
</header>

<section class="banner">
    Educación con Valores y Excelencia
</section>

<section class="servicios">
    <h2>Nuestros Servicios</h2>
    <div class="contenedor-servicios">
        <div class="card">
            <h3>Bachillerato Técnico</h3>
            <p>Formación académica y técnica para el desarrollo profesional.</p>
        </div>
        <div class="card">
            <h3>Laboratorios</h3>
            <p>Espacios equipados para prácticas científicas y tecnológicas.</p>
        </div>
        <div class="card">
            <h3>Actividades Deportivas</h3>
            <p>Fomento del deporte y la disciplina en nuestros estudiantes.</p>
        </div>
    </div>
</section>

<section class="informacion">
    <h2>Sobre Nosotros</h2>
    <p>Somos una institución comprometida con la educación de calidad, formando jóvenes responsables y preparados para el futuro.</p>
</section>

<footer>
    © 2026 Instituto Gubernamental José Ramírez Soto - Todos los derechos reservados para Alexander Zuniga
</footer>

</body>
</html>
