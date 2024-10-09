<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tienda de Ebooks y Productos de Printify</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f4;
    }
    header {
      background-color: #333;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #555;
      padding: 10px;
    }
    nav a {
      color: white;
      padding: 14px 20px;
      text-decoration: none;
      text-align: center;
    }
    nav a:hover {
      background-color: #444;
    }
    .container {
      padding: 20px;
      text-align: center;
    }
    .product {
      border: 1px solid #ccc;
      background-color: white;
      margin: 20px;
      padding: 20px;
      border-radius: 8px;
      display: inline-block;
      width: 200px;
    }
    .product img {
      max-width: 100%;
    }
    footer {
      text-align: center;
      padding: 10px;
      background-color: #333;
      color: #fff;
      position: absolute;
      width: 100%;
      bottom: 0;
    }
  </style>
</head>
<body>

  <header>
    <h1>Tienda de Ebooks y Productos de Printify</h1>
  </header>

  <nav>
    <a href="#inicio">Inicio</a>
    <a href="#ebooks">Tienda de Ebooks</a>
    <a href="#printify">Productos Printify</a>
    <a href="#sobre-mi">Sobre mí</a>
    <a href="#contacto">Contacto</a>
  </nav>

  <div class="container" id="inicio">
    <h2>Bienvenido a mi Tienda</h2>
    <p>Aquí puedes encontrar mis ebooks y productos personalizados de Printify.</p>
  </div>

  <div class="container" id="ebooks">
    <h2>Tienda de Ebooks</h2>
    <div class="product">
      <img src="ebook1.jpg" alt="Ebook 1">
      <h3>Salud en los Alimentos</h3>
      <p>$9.99 USD</p>
      <a href="#">Comprar Ahora</a>
    </div>
    <div class="product">
      <img src="ebook2.jpg" alt="Ebook 2">
      <h3>El Poder Del Cambio</h3>
      <p>$14.99 USD</p>
      <a href="#">Comprar Ahora</a>
    </div>
  </div>

  <div class="container" id="printify">
    <h2>Productos de Printify</h2>
    <p>Visita mi tienda en Printify para encontrar productos personalizados.</p>
    <a href="https://printify.com/tu-tienda">Ver Productos en Printify</a>
  </div>

  <div class="container" id="sobre-mi">
    <h2>Sobre mí</h2>
    <p>¡Hola! Soy Patricio Izquierdo Aguilar, un apasionado del diseño gráfico y los ebooks. He superado desafíos importantes y ahora me dedico a compartir mi experiencia con el mundo.</p>
  </div>

  <div class="container" id="contacto">
    <h2>Contacto</h2>
    <p>Si tienes alguna pregunta, no dudes en escribirme.</p>
    <form action="#" method="POST">
      <input type="text" name="nombre" placeholder="Tu nombre" required><br><br>
      <input type="email" name="email" placeholder="Tu correo electrónico" required><br><br>
      <textarea name="mensaje" placeholder="Tu mensaje" required></textarea><br><br>
      <button type="submit">Enviar</button>
    </form>
  </div>

  <footer>
    <p>&copy; 2024 Patricio Izquierdo Aguilar</p>
  </footer>

</body>
</html> to the Mi-tienda-de-EBOOKS wiki!
