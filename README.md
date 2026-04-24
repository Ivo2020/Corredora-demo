<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Corredora Premium</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #f5f5f5;
}

header {
    background: #1e2a38;
    color: white;
    padding: 20px;
    text-align: center;
}

nav {
    background: #2c3e50;
    padding: 10px;
    text-align: center;
}

nav a {
    color: white;
    margin: 0 15px;
    text-decoration: none;
}

.hero {
    background: url('https://images.unsplash.com/photo-1560518883-ce09059eeffa') center/cover;
    height: 300px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: 30px;
}

.container {
    padding: 20px;
}

.propiedades {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

.propiedad {
    background: white;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.propiedad img {
    width: 100%;
}

.propiedad h3 {
    margin: 10px;
}

.propiedad p {
    margin: 10px;
}

.boton {
    display: block;
    margin: 10px;
    padding: 10px;
    background: #27ae60;
    color: white;
    text-align: center;
    text-decoration: none;
    border-radius: 5px;
}

footer {
    background: #1e2a38;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 20px;
}
</style>

</head>

<body>

<header>
<h1>Corredora Premium</h1>
<p>Compra, vende y arrienda propiedades</p>
</header>

<nav>
<a href="#">Inicio</a>
<a href="#">Propiedades</a>
<a href="#">Contacto</a>
</nav>

<div class="hero">
Encuentra tu próxima propiedad
</div>

<div class="container">

<h2>Propiedades destacadas</h2>

<div class="propiedades">

<div class="propiedad">
<img src="https://images.unsplash.com/photo-1570129477492-45c003edd2be">
<h3>Casa en Maipú</h3>
<p>$120.000.000</p>
<p>3 dormitorios - 2 baños</p>
<a class="boton" href="#">Ver más</a>
</div>

<div class="propiedad">
<img src="https://images.unsplash.com/photo-1568605114967-8130f3a36994">
<h3>Departamento Santiago</h3>
<p>$80.000.000</p>
<p>2 dormitorios - 1 baño</p>
<a class="boton" href="#">Ver más</a>
</div>

<div class="propiedad">
<img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c">
<h3>Casa con piscina</h3>
<p>$210.000.000</p>
<p>4 dormitorios - 3 baños</p>
<a class="boton" href="#">Ver más</a>
</div>

</div>

</div>

<footer>
<p>Contacto: +56 9 1234 5678 | contacto@corredora.cl</p>
</footer>

</body>
</html>
