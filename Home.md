<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Servicios Tecnológicos</title>
    <link rel="stylesheet" href="styles.css">
    <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(to bottom, #333, #990000);
            color: white;
        }
        header {
            background: #222;
            padding: 20px;
            text-align: center;
        }
        nav ul {
            list-style: none;
            padding: 0;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
        }
        nav ul li {
            margin: 10px;
        }
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            padding: 10px;
            display: inline-block;
        }
        #hero img {
            width: 100%;
            height: auto;
            max-height: 500px;
            object-fit: cover;
        }
        #formulario {
            padding: 20px;
            text-align: center;
        }
        form {
            max-width: 400px;
            margin: auto;
            background: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 10px;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border: none;
            border-radius: 5px;
        }
        button {
            background: #990000;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background: #cc0000;
        }
        footer {
            background: #222;
            padding: 20px;
            text-align: center;
        }
        .whatsapp-button {
            display: inline-block;
            background: #25D366;
            color: white;
            padding: 10px 20px;
            text-decoration: none;
            border-radius: 5px;
        }
        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
                align-items: center;
            }
            form {
                width: 90%;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Servicios Tecnológicos</h1>
        <nav>
            <ul>
                <li><a href="#servicios">Servicios</a></li>
                <li><a href="#proyectos">Proyectos</a></li>
                <li><a href="#auditorias">Auditorías</a></li>
                <li><a href="#contacto">Contáctenos</a></li>
                <li><a href="#carrito">Carrito de Compras</a></li>
            </ul>
        </nav>
    </header>
    
    <section id="hero">
        <img src="tech-image.jpg" alt="Servicios Tecnológicos">
    </section>
    
    <section id="formulario">
        <h2>Envíanos tus preguntas</h2>
        <form action="enviar_formulario.php" method="post">
            <label for="nombre">Nombre:</label>
            <input type="text" id="nombre" name="nombre" required>
            
            <label for="email">Correo Electrónico:</label>
            <input type="email" id="email" name="email" required>
            
            <label for="mensaje">Mensaje:</label>
            <textarea id="mensaje" name="mensaje" required></textarea>
            
            <button type="submit">Enviar</button>
        </form>
    </section>
    
    <footer>
        <p>Dirección: Calle 123, Ciudad</p>
        <p>Teléfono: +123 456 7890</p>
        <a href="https://wa.me/1234567890" class="whatsapp-button">WhatsApp</a>
    </footer>
</body>
</html>
