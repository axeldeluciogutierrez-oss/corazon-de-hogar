<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menú Corazón de Hogar - QR</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=Montserrat:wght@300;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --azul-cobalto: #00468b;
            --hueso: #f9f7f2;
            --dorado-brillante: #d4af37;
        }

        body {
            margin: 0; padding: 0;
            background-color: var(--hueso);
            background-image: url('https://www.transparenttextures.com/patterns/cream-paper.png');
            font-family: 'Montserrat', sans-serif;
        }

        .menu-container {
            max-width: 800px;
            margin: 40px auto;
            background: #fff;
            padding: 50px;
            border: 2px solid var(--azul-cobalto);
            box-shadow: 0 0 30px rgba(0,0,0,0.1);
            position: relative;
        }

        header { text-align: center; margin-bottom: 40px; }

        .brand-name {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            margin: 0;
            background: linear-gradient(to right, #bf953f, #fcf6ba, #b38728, #fbf5b7, #aa771c);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shine 3s infinite linear;
            background-size: 200% auto;
        }

        @keyframes shine { to { background-position: 200% center; } }

        .section-header {
            font-family: 'Playfair Display', serif;
            color: var(--azul-cobalto);
            font-size: 1.8rem;
            border-bottom: 2px solid var(--dorado-brillante);
            margin: 30px 0 20px;
        }

        .item { display: flex; justify-content: space-between; margin-bottom: 10px; border-bottom: 1px dotted #ddd; }
        .price { font-weight: bold; color: var(--azul-cobalto); }

        /* SECCIÓN QR */
        .qr-section {
            margin-top: 50px;
            padding: 30px;
            border-top: 2px solid var(--azul-cobalto);
            text-align: center;
            background: var(--hueso);
        }

        .qr-code {
            border: 10px solid #fff;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            margin-bottom: 15px;
        }

        .qr-text {
            color: var(--azul-cobalto);
            font-weight: 600;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        footer { text-align: center; margin-top: 20px; font-size: 0.8rem; color: #777; }
    </style>
</head>
<body>

<div class="menu-container">
    <header>
        <h1 class="brand-name">Corazón de Hogar</h1>
        <p style="letter-spacing: 3px; color: var(--azul-cobalto);">MENÚ ARTESANAL LOCAL</p>
    </header>

    <div class="section-header">Panadería & Cocina</div>
    <div class="item"><span>Concha Tradicional</span> <span class="price">$22</span></div>
    <div class="item"><span>Bísquet de Mantequilla</span> <span class="price">$25</span></div>
    <div class="item"><span>Lomo a la Naranja (Porción)</span> <span class="price">$145</span></div>
    <div class="item"><span>Pechuga Champiñón (Porción)</span> <span class="price">$135</span></div>
    <div class="item"><span>Mole con Pollo (Pieza)</span> <span class="price">$125</span></div>
    
    <div class="section-header">Salsas & Bebidas</div>
    <div class="item"><span>Salsa Macha (250ml)</span> <span class="price">$65</span></div>
    <div class="item"><span>Horchata de Arroz</span> <span class="price">$40</span></div>
    <div class="item"><span>Café de Olla</span> <span class="price">$38</span></div>

    <div class="qr-section">
        <p class="qr-text">Escanea para Pedidos Directos</p>
        <img class="qr-code" 
             src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=https://wa.me/5657750774?text=Hola%20Corazón%20de%20Hogar,%20me%20gustaría%20hacer%20un%20pedido" 
             alt="QR Pedidos">
        <p style="font-size: 0.8rem;">Víctor | 56 5775 0774</p>
    </div>

    <footer>
        axeldeluciogutierrez@gmail.com <br>
        © 2026 Corazón de Hogar
    </footer>
</div>

</body>
</html>
