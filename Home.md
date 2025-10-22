Welcome to the Fruti--Fruti- wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fruti-Fruti - Helados Artesanales Premium</title>
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Animate.css -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
    <style>
        :root {
            --verde-claro: #DAF7A6;
            --amarillo: #FFC300;
            --naranja: #FF5733;
            --rojo-claro: #C70039;
            --rojo-oscuro: #900C3F;
            --morado: #581845;
            --blanco-crema: #FFF9F0;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            color: #333;
            background-color: var(--blanco-crema);
            overflow-x: hidden;
        }
        
        h1, h2, h3, h4, h5 {
            font-family: 'Playfair Display', serif;
            font-weight: 600;
        }
        
        .bg-verde-claro {
            background-color: var(--verde-claro);
        }
        
        .bg-amarillo {
            background-color: var(--amarillo);
        }
        
        .bg-naranja {
            background-color: var(--naranja);
        }
        
        .bg-rojo-claro {
            background-color: var(--rojo-claro);
        }
        
        .bg-rojo-oscuro {
            background-color: var(--rojo-oscuro);
        }
        
        .bg-morado {
            background-color: var(--morado);
        }
        
        .text-verde-claro {
            color: var(--verde-claro);
        }
        
        .text-amarillo {
            color: var(--amarillo);
        }
        
        .text-naranja {
            color: var(--naranja);
        }
        
        .text-rojo-claro {
            color: var(--rojo-claro);
        }
        
        .text-rojo-oscuro {
            color: var(--rojo-oscuro);
        }
        
        .text-morado {
            color: var(--morado);
        }
        
        .hero-section {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1501443762994-82bd5dace89a?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            position: relative;
            overflow: hidden;
        }
        
        .hero-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, transparent 0%, rgba(0,0,0,0.7) 100%);
            z-index: 1;
        }
        
        .hero-content {
            position: relative;
            z-index: 2;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            transform: translateY(20px);
            opacity: 0;
            transition: all 1s ease;
        }
        
        .hero-content.animate {
            transform: translateY(0);
            opacity: 1;
        }
        
        .product-card {
            transition: all 0.4s ease;
            border-radius: 15px;
            overflow: hidden;
            border: none;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            margin-bottom: 30px;
            background: white;
            transform: translateY(50px);
            opacity: 0;
        }
        
        .product-card.animate {
            transform: translateY(0);
            opacity: 1;
        }
        
        .product-card:hover {
            transform: translateY(-15px) scale(1.03) !important;
            box-shadow: 0 15px 30px rgba(0,0,0,0.2);
        }
        
        .product-card .card-img-top {
            height: 250px;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .product-card:hover .card-img-top {
            transform: scale(1.1);
        }
        
        .btn-fruti {
            background-color: var(--naranja);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 30px;
            font-weight: bold;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.9rem;
            position: relative;
            overflow: hidden;
        }
        
        .btn-fruti:hover {
            background-color: var(--rojo-claro);
            transform: scale(1.05);
            color: white;
            box-shadow: 0 5px 15px rgba(199, 0, 57, 0.4);
        }
        
        .btn-fruti::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.3), transparent);
            transform: translateX(-100%) rotate(45deg);
            transition: transform 0.6s ease;
        }
        
        .btn-fruti:hover::after {
            transform: translateX(100%) rotate(45deg);
        }
        
        .nav-link {
            color: var(--morado);
            font-weight: 500;
            margin: 0 10px;
            position: relative;
            padding: 8px 0;
            transition: all 0.3s ease;
        }
        
        .nav-link:hover {
            color: var(--naranja);
            transform: translateY(-3px);
        }
        
        .nav-link:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: 0;
            left: 0;
            background-color: var(--naranja);
            transition: width 0.3s;
        }
        
        .nav-link:hover:after {
            width: 100%;
        }
        
        .navbar-brand {
            font-family: 'Playfair Display', serif;
            font-weight: 700;
            transition: transform 0.3s ease;
        }
        
        .navbar-brand:hover {
            transform: scale(1.05);
        }
        
        footer {
            background-color: var(--morado);
            color: white;
            padding: 40px 0 20px;
            position: relative;
        }
        
        footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 10px;
            background: linear-gradient(90deg, var(--naranja), var(--rojo-claro), var(--morado));
        }
        
        .certificado {
            max-width: 150px;
            transition: transform 0.3s;
        }
        
        .certificado:hover {
            transform: scale(1.05) rotate(5deg);
        }
        
        .team-member {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            border-radius: 15px;
            transition: all 0.3s;
            background: white;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transform: scale(0.95);
            opacity: 0;
        }
        
        .team-member.animate {
            transform: scale(1);
            opacity: 1;
        }
        
        .team-member:hover {
            transform: translateY(-10px) scale(1.03) !important;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        
        .team-member h5 {
            color: var(--rojo-oscuro);
            margin-top: 15px;
            font-weight: 600;
        }
        
        .team-icon {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            margin: 0 auto 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            color: white;
            transition: transform 0.3s ease;
        }
        
        .team-member:hover .team-icon {
            transform: rotate(15deg) scale(1.1);
        }
        
        .mission-vision {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            margin-bottom: 30px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            transform: translateY(30px);
            opacity: 0;
        }
        
        .mission-vision.animate {
            transform: translateY(0);
            opacity: 1;
        }
        
        .mission-vision:hover {
            transform: translateY(-5px) scale(1.02) !important;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
        }
        
        .mission-vision i {
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: var(--naranja);
            transition: transform 0.3s ease;
        }
        
        .mission-vision:hover i {
            transform: scale(1.2) rotate(10deg);
        }
        
        .mission-vision h4 {
            position: relative;
            display: inline-block;
        }
        
        .mission-vision h4::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 3px;
            background-color: var(--naranja);
            transition: width 0.3s ease;
        }
        
        .mission-vision:hover h4::after {
            width: 100%;
        }
        
        .flavor-badge {
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            margin: 5px;
            font-size: 0.8rem;
            font-weight: 500;
            background-color: var(--verde-claro);
            color: #333;
            transition: all 0.3s ease;
        }
        
        .flavor-badge:hover {
            transform: translateY(-3px) scale(1.1);
            box-shadow: 0 5px 10px rgba(0,0,0,0.1);
        }
        
        .testimonial-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 30px;
            transition: all 0.3s;
            transform: translateY(30px);
            opacity: 0;
        }
        
        .testimonial-card.animate {
            transform: translateY(0);
            opacity: 1;
        }
        
        .testimonial-card:hover {
            transform: translateY(-10px) scale(1.03) !important;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        
        .testimonial-img {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid var(--amarillo);
            margin-bottom: 15px;
            transition: transform 0.3s ease;
        }
        
        .testimonial-card:hover .testimonial-img {
            transform: scale(1.1) rotate(5deg);
        }
        
        .section-title {
            position: relative;
            display: inline-block;
            margin-bottom: 40px;
            transform: translateY(20px);
            opacity: 0;
        }
        
        .section-title.animate {
            transform: translateY(0);
            opacity: 1;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            width: 50px;
            height: 3px;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            background-color: var(--naranja);
            transition: width 0.3s ease;
        }
        
        .section-title:hover:after {
            width: 80px;
        }
        
        .process-step {
            text-align: center;
            padding: 30px 20px;
            border-radius: 15px;
            background: white;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 30px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            transform: scale(0.95);
            opacity: 0;
        }
        
        .process-step.animate {
            transform: scale(1);
            opacity: 1;
        }
        
        .process-step:hover {
            transform: translateY(-10px) scale(1.03) !important;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        
        .process-step::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 5px;
            height: 0;
            background: linear-gradient(to bottom, var(--naranja), var(--rojo-claro));
            transition: height 0.5s ease;
        }
        
        .process-step:hover::before {
            height: 100%;
        }
        
        .process-step i {
            font-size: 2.5rem;
            color: var(--naranja);
            margin-bottom: 20px;
            transition: transform 0.3s ease;
        }
        
        .process-step:hover i {
            transform: scale(1.2) rotate(15deg);
        }
        
        .process-step .step-number {
            display: inline-block;
            width: 40px;
            height: 40px;
            background-color: var(--morado);
            color: white;
            border-radius: 50%;
            line-height: 40px;
            margin-bottom: 15px;
            font-weight: bold;
            transition: all 0.3s ease;
        }
        
        .process-step:hover .step-number {
            background-color: var(--rojo-claro);
            transform: rotate(360deg);
        }
        
        .gallery-img {
            border-radius: 15px;
            overflow: hidden;
            margin-bottom: 30px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: all 0.3s;
            transform: translateY(30px);
            opacity: 0;
        }
        
        .gallery-img.animate {
            transform: translateY(0);
            opacity: 1;
        }
        
        .gallery-img:hover {
            transform: scale(1.03) translateY(-5px) !important;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }
        
        .gallery-img img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .gallery-img:hover img {
            transform: scale(1.1);
        }
        
        .promo-banner {
            background: linear-gradient(135deg, var(--naranja), var(--rojo-claro));
            color: white;
            padding: 40px 0;
            border-radius: 15px;
            margin: 50px 0;
            text-align: center;
            position: relative;
            overflow: hidden;
            transform: scale(0.95);
            opacity: 0;
        }
        
        .promo-banner.animate {
            transform: scale(1);
            opacity: 1;
        }
        
        .promo-banner:before {
            content: '';
            position: absolute;
            top: -50px;
            right: -50px;
            width: 200px;
            height: 200px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            animation: pulse 6s infinite linear;
        }
        
        .promo-banner:after {
            content: '';
            position: absolute;
            bottom: -30px;
            left: -30px;
            width: 150px;
            height: 150px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            animation: pulse 8s infinite linear reverse;
        }
        
        .promo-banner h2 {
            position: relative;
            z-index: 2;
            font-weight: 700;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .promo-banner .btn {
            position: relative;
            z-index: 2;
            background: white;
            color: var(--naranja);
            font-weight: bold;
            transition: all 0.3s ease;
        }
        
        .promo-banner .btn:hover {
            background: var(--morado);
            color: white;
            transform: scale(1.1);
        }
        
        .flavor-selector {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            margin-bottom: 30px;
            transform: translateY(30px);
            opacity: 0;
        }
        
        .flavor-selector.animate {
            transform: translateY(0);
            opacity: 1;
        }
        
        .flavor-option {
            display: flex;
            align-items: center;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 15px;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
            transform: translateX(-20px);
            opacity: 0;
        }
        
        .flavor-option.animate {
            transform: translateX(0);
            opacity: 1;
        }
        
        .flavor-option:hover {
            border-color: var(--naranja);
            transform: translateX(10px) !important;
        }
        
        .flavor-option.active {
            border-color: var(--naranja);
            background-color: rgba(255, 87, 51, 0.1);
        }
        
        .flavor-color {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            margin-right: 15px;
            transition: transform 0.3s ease;
        }
        
        .flavor-option:hover .flavor-color {
            transform: scale(1.2);
        }
        
        /* Process Interactive */
        .process-container {
            position: relative;
            margin: 50px 0;
        }
        
        .process-line {
            position: absolute;
            top: 0;
            left: 50%;
            width: 4px;
            height: 100%;
            background: linear-gradient(to bottom, var(--naranja), var(--rojo-claro));
            transform: translateX(-50%);
            z-index: 1;
        }
        
        .process-dot {
            position: absolute;
            top: 0;
            left: 50%;
            width: 20px;
            height: 20px;
            background-color: var(--naranja);
            border-radius: 50%;
            transform: translate(-50%, -50%);
            z-index: 2;
            border: 4px solid white;
            box-shadow: 0 0 0 3px var(--naranja);
            transition: all 0.3s ease;
        }
        
        .process-step-interactive {
            position: relative;
            z-index: 3;
            padding: 20px;
            margin-bottom: 60px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            opacity: 0;
            transform: translateX(-100px);
        }
        
        .process-step-interactive:nth-child(even) {
            margin-left: auto;
            transform: translateX(100px);
        }
        
        .process-step-interactive.animate {
            opacity: 1;
            transform: translateX(0);
        }
        
        .process-step-interactive:hover {
            transform: translateY(-10px) scale(1.03) !important;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }
        
        .process-step-interactive::before {
            content: '';
            position: absolute;
            top: 30px;
            width: 30px;
            height: 3px;
            background-color: var(--naranja);
        }
        
        .process-step-interactive:nth-child(odd)::before {
            right: -30px;
        }
        
        .process-step-interactive:nth-child(even)::before {
            left: -30px;
        }
        
        /* Google Maps */
        .map-container {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transform: perspective(1000px) rotateX(10deg);
            transition: all 0.5s ease;
            height: 400px;
        }
        
        .map-container:hover {
            transform: perspective(1000px) rotateX(0);
            box-shadow: 0 15px 40px rgba(0,0,0,0.2);
        }
        
        .map-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, rgba(88,24,69,0.2) 0%, rgba(199,0,57,0.1) 100%);
            z-index: 2;
            pointer-events: none;
            transition: all 0.5s ease;
        }
        
        .map-container:hover .map-overlay {
            opacity: 0;
        }
        
        /* Animations */
        @keyframes pulse {
            0% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.2); opacity: 0.8; }
            100% { transform: scale(1); opacity: 0.5; }
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0px); }
        }
        
        .float-animation {
            animation: float 3s ease-in-out infinite;
        }
        
        @keyframes fadeInLeft {
            from { opacity: 0; transform: translateX(-50px); }
            to { opacity: 1; transform: translateX(0); }
        }
        
        @keyframes fadeInRight {
            from { opacity: 0; transform: translateX(50px); }
            to { opacity: 1; transform: translateX(0); }
        }
        
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-50px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        @keyframes rotateIn {
            from { opacity: 0; transform: rotate(-15deg); }
            to { opacity: 1; transform: rotate(0); }
        }
        
        /* Ajuste para 5 miembros del equipo */
        @media (min-width: 768px) {
            .team-member-col {
                flex: 0 0 auto;
                width: 20%;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar navbar-expand-lg navbar-light bg-white sticky-top shadow-sm">
        <div class="container">
            <a class="navbar-brand" href="#">
                <h2 class="m-0 text-morado"><i class="fas fa-ice-cream text-naranja"></i> Fruti-Fruti</h2>
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#inicio">Inicio</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#nosotros">Nosotros</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#productos">Productos</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#sabores">Sabores</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#proceso">Proceso</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#pedidos">Pedidos</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#contacto">Contacto</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="inicio" class="hero-section">
        <div class="container text-center hero-content">
            <h1 class="display-3 fw-bold mb-4 animate__animated animate__fadeInDown">Helados Artesanales Fruti-Fruti</h1>
            <p class="lead mb-5 fs-4 animate__animated animate__fadeIn animate__delay-1s">Disfruta del auténtico sabor natural en cada bocado, elaborado con amor y los mejores ingredientes</p>
            <div class="d-flex justify-content-center gap-3 animate__animated animate__fadeInUp animate__delay-2s">
                <a href="#productos" class="btn btn-fruti btn-lg">Nuestros Productos</a>
                <a href="#pedidos" class="btn btn-outline-light btn-lg">Ordenar Ahora</a>
            </div>
        </div>
        
        <div class="ice-cream-float" style="position: absolute; top: 20%; left: 10%; font-size: 3rem; color: white; opacity: 0.8; animation: float 4s ease-in-out infinite;">
            <i class="fas fa-ice-cream"></i>
        </div>
        <div class="ice-cream-float" style="position: absolute; top: 70%; right: 15%; font-size: 2rem; color: white; opacity: 0.6; animation: float 5s ease-in-out infinite 1s;">
            <i class="fas fa-ice-cream"></i>
        </div>
        <div class="ice-cream-float" style="position: absolute; bottom: 10%; left: 20%; font-size: 4rem; color: white; opacity: 0.4; animation: float 6s ease-in-out infinite 0.5s;">
            <i class="fas fa-ice-cream"></i>
        </div>
    </section>

    <!-- About Section -->
    <section id="nosotros" class="py-5 bg-verde-claro">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-lg-6 mb-4 mb-lg-0">
                    <h2 class="text-morado mb-4 section-title">Nuestra Historia</h2>
                    <p class="lead">Desde 2019 endulzando tus momentos especiales en Lerma, Campeche</p>
                    <p>Fruti-Fruti nació como un sueño familiar de llevar helados de calidad premium a nuestra comunidad. Lo que comenzó como un pequeño negocio local se ha convertido en un referente de helados artesanales en la región, gracias a nuestra pasión por los sabores auténticos y los ingredientes naturales.</p>
                    <p>Nuestro proceso de elaboración mantiene los estándares más altos de calidad, utilizando frutas frescas de temporada, leche de vacas criadas en pastoreo y ingredientes 100% naturales. Cada helado y paleta que producimos es un testimonio de nuestro compromiso con la excelencia y la satisfacción del cliente.</p>
                    
                    <div class="row mt-5">
                        <div class="col-md-6 mb-4">
                            <div class="mission-vision h-100">
                                <i class="fas fa-bullseye"></i>
                                <h4 class="text-morado">Misión</h4>
                                <p>En Fruti-Fruti, no solo hacemos helados, ¡creamos experiencias memorables! Nuestra misión es revolucionar el mundo de los helados artesanales combinando tradición e innovación. Utilizamos solo los ingredientes más frescos y naturales, directamente de productores locales, para ofrecer sabores que despiertan emociones y crean momentos inolvidables.</p>
                                <p class="mt-3"><i class="fas fa-heart text-naranja me-2"></i> <strong>Compromiso con la calidad:</strong> Cada helado es una obra maestra de sabor y textura.</p>
                                <p><i class="fas fa-leaf text-naranja me-2"></i> <strong>Sostenibilidad:</strong> Respetamos el medio ambiente en cada paso de nuestro proceso.</p>
                            </div>
                        </div>
                        <div class="col-md-6 mb-4">
                            <div class="mission-vision h-100">
                                <i class="fas fa-eye"></i>
                                <h4 class="text-morado">Visión</h4>
                                <p>¡Soñamos en grande! Para 2028, Fruti-Fruti será sinónimo de helado artesanal premium en todo el sureste de México. Visualizamos:</p>
                                <ul>
                                    <li>Una red de heladerías que mantienen nuestro espíritu artesanal</li>
                                    <li>Innovación constante en sabores y presentaciones</li>
                                    <li>Ser referentes en responsabilidad social y sostenibilidad</li>
                                    <li>Exportar nuestros sabores únicos a mercados internacionales</li>
                                </ul>
                                <p class="mt-3 text-naranja"><i class="fas fa-rocket me-2"></i> <strong>¡El cielo no es el límite, es solo el comienzo!</strong></p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="d-flex align-items-center mt-4 animate__animated animate__fadeInLeft">
                        <img src="https://img.icons8.com/color/48/000000/certificate.png" alt="Certificado" class="certificado me-3">
                        <span>Certificación Sanitaria No. HAC-2023-0456</span>
                    </div>
                </div>
                <div class="col-lg-6 animate__animated animate__fadeInRight">
                    <img src="https://images.unsplash.com/photo-1579954115545-a95591f28bfc?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Helados Fruti-Fruti" class="img-fluid rounded shadow-lg">
                </div>
            </div>
        </div>
    </section>

    <!-- Values Section -->
    <section class="py-5 bg-white">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Nuestros Valores</h2>
            <div class="row">
                <div class="col-md-4 mb-4">
                    <div class="text-center p-4 animate__animated animate__fadeInUp">
                        <div class="bg-amarillo rounded-circle mx-auto d-flex align-items-center justify-content-center mb-4" style="width: 80px; height: 80px;">
                            <i class="fas fa-heart fa-2x text-white"></i>
                        </div>
                        <h4 class="text-rojo-oscuro">Pasión</h4>
                        <p>Amamos lo que hacemos y eso se refleja en cada producto. Nuestra pasión por los helados artesanales es el motor que nos impulsa a innovar y mejorar cada día.</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="text-center p-4 animate__animated animate__fadeInUp animate__delay-1s">
                        <div class="bg-naranja rounded-circle mx-auto d-flex align-items-center justify-content-center mb-4" style="width: 80px; height: 80px;">
                            <i class="fas fa-leaf fa-2x text-white"></i>
                        </div>
                        <h4 class="text-rojo-oscuro">Naturalidad</h4>
                        <p>Utilizamos solo ingredientes 100% naturales, sin conservantes ni colorantes artificiales. Respetamos los sabores auténticos de cada ingrediente.</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="text-center p-4 animate__animated animate__fadeInUp animate__delay-2s">
                        <div class="bg-rojo-claro rounded-circle mx-auto d-flex align-items-center justify-content-center mb-4" style="width: 80px; height: 80px;">
                            <i class="fas fa-hands-helping fa-2x text-white"></i>
                        </div>
                        <h4 class="text-rojo-oscuro">Comunidad</h4>
                        <p>Creemos en el comercio justo y apoyamos a productores locales. Más del 70% de nuestros ingredientes provienen de pequeños productores de la región.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Team Section -->
    <section class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Nuestro Equipo</h2>
            <p class="text-center mb-5 lead mx-auto" style="max-width: 800px;">Detrás de cada delicioso helado hay un equipo apasionado que trabaja con dedicación para brindarte la mejor experiencia. Conoce a las personas que hacen posible Fruti-Fruti.</p>
            
            <div class="row justify-content-center">
                <!-- Miembro 1 -->
                <div class="col-md-4 col-lg-2 team-member-col">
                    <div class="team-member">
                        <div class="team-icon bg-amarillo">
                            <i class="fas fa-user"></i>
                        </div>
                        <h5>Sonia Pineda López</h5>
                        <p class="text-muted">Fundadora y Maestra Heladera</p>
                        <p class="small">Con más de 15 años de experiencia en heladería artesanal, Sonia es el alma de Fruti-Fruti y creadora de nuestros sabores signature.</p>
                    </div>
                </div>
                <!-- Miembro 2 -->
                <div class="col-md-4 col-lg-2 team-member-col">
                    <div class="team-member">
                        <div class="team-icon bg-naranja">
                            <i class="fas fa-user"></i>
                        </div>
                        <h5>Hannia Monserrat Torres</h5>
                        <p class="text-muted">Jefa de Producción</p>
                        <p class="small">Especialista en control de calidad, asegura que cada lote cumpla con nuestros altos estándares antes de llegar a tus manos.</p>
                    </div>
                </div>
                <!-- Miembro 3 -->
                <div class="col-md-4 col-lg-2 team-member-col">
                    <div class="team-member">
                        <div class="team-icon bg-rojo-claro">
                            <i class="fas fa-user"></i>
                        </div>
                        <h5>Karen Mut Balan</h5>
                        <p class="text-muted">Creativa de Sabores</p>
                        <p class="small">Nuestra experta en combinaciones de sabores, Karen desarrolla nuevas recetas que sorprenden y deleitan a nuestros clientes.</p>
                    </div>
                </div>
                <!-- Miembro 4 -->
                <div class="col-md-4 col-lg-2 team-member-col">
                    <div class="team-member">
                        <div class="team-icon bg-rojo-oscuro">
                            <i class="fas fa-user"></i>
                        </div>
                        <h5>Elias Caamal Pérez</h5>
                        <p class="text-muted">Logística y Distribución</p>
                        <p class="small">Garantiza que nuestros productos lleguen frescos y en perfecto estado a todos nuestros puntos de venta y clientes.</p>
                    </div>
                </div>
                <!-- Miembro 5 -->
                <div class="col-md-4 col-lg-2 team-member-col">
                    <div class="team-member">
                        <div class="team-icon bg-morado">
                            <i class="fas fa-user"></i>
                        </div>
                        <h5>Mateo Pech Paredes</h5>
                        <p class="text-muted">Atención al Cliente</p>
                        <p class="small">La sonrisa de Fruti-Fruti, Mateo se asegura de que cada visita a nuestra heladería sea una experiencia memorable.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Process Section -->
    <section id="proceso" class="py-5 bg-rojo-claro text-white">
        <div class="container">
            <h2 class="text-center mb-5 section-title">Nuestro Proceso Artesanal</h2>
            <p class="text-center lead mb-5 mx-auto" style="max-width: 800px;">Cada helado Fruti-Fruti es el resultado de un cuidadoso proceso que combina tradición, calidad y pasión. Conoce cómo transformamos los mejores ingredientes en experiencias inolvidables.</p>
            
            <div class="process-container">
                <div class="process-line"></div>
                
                <div class="row">
                    <div class="col-lg-6">
                        <!-- Paso 1 -->
                        <div class="process-step-interactive">
                            <div class="step-number bg-amarillo text-white d-inline-block mb-3">1</div>
                            <h3 class="text-amarillo">Selección de Ingredientes</h3>
                            <p>Visitamos personalmente a nuestros proveedores para seleccionar las frutas más frescas y los ingredientes de mayor calidad. Cada ingrediente pasa por un riguroso control de calidad.</p>
                            <div class="ratio ratio-16x9 mt-3">
                                <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" title="Proceso de selección" allowfullscreen></iframe>
                            </div>
                        </div>
                        
                        <!-- Paso 3 -->
                        <div class="process-step-interactive">
                            <div class="step-number bg-naranja text-white d-inline-block mb-3">3</div>
                            <h3 class="text-naranja">Mezcla Perfecta</h3>
                            <p>Combinamos los ingredientes en pequeñas tandas usando recetas tradicionales y técnicas perfeccionadas por años de experiencia. El equilibrio perfecto entre ciencia y arte.</p>
                            <div class="mt-3">
                                <button class="btn btn-outline-light btn-sm ver-receta" data-receta="mezcla">Ver técnica de mezclado</button>
                            </div>
                        </div>
                        
                        <!-- Paso 5 -->
                        <div class="process-step-interactive">
                            <div class="step-number bg-rojo-claro text-white d-inline-block mb-3">5</div>
                            <h3 class="text-rojo-claro">Almacenamiento</h3>
                            <p>Mantenemos nuestros productos a temperaturas óptimas en cámaras frigoríficas especializadas para garantizar su frescura hasta el momento de su consumo.</p>
                            <div class="mt-3">
                                <div class="progress">
                                    <div class="progress-bar bg-rojo-claro" role="progressbar" style="width: 100%" aria-valuenow="100" aria-valuemin="0" aria-valuemax="100">-18°C</div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-lg-6" style="margin-top: 100px;">
                        <!-- Paso 2 -->
                        <div class="process-step-interactive">
                            <div class="step-number bg-verde-claro text-dark d-inline-block mb-3">2</div>
                            <h3 class="text-verde-claro">Preparación Artesanal</h3>
                            <p>Lavamos, pelamos y procesamos las frutas manualmente para preservar sus propiedades naturales y sabores auténticos. Nada de procesos industriales que afecten la calidad.</p>
                            <div class="mt-3">
                                <div class="d-flex justify-content-around">
                                    <span class="badge bg-verde-claro text-dark"><i class="fas fa-clock me-1"></i> 24 hrs</span>
                                    <span class="badge bg-verde-claro text-dark"><i class="fas fa-temperature-low me-1"></i> 4°C</span>
                                    <span class="badge bg-verde-claro text-dark"><i class="fas fa-hand-paper me-1"></i> Manual</span>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Paso 4 -->
                        <div class="process-step-interactive">
                            <div class="step-number bg-rojo-oscuro text-white d-inline-block mb-3">4</div>
                            <h3 class="text-rojo-oscuro">Elaboración</h3>
                            <p>Utilizamos máquinas de congelación lenta que permiten obtener la textura cremosa característica de nuestros helados. El proceso puede durar hasta 48 horas para lograr la perfección.</p>
                            <div class="mt-3">
                                <button class="btn btn-outline-light btn-sm" data-bs-toggle="collapse" data-bs-target="#procesoDetalle">Ver detalles técnicos</button>
                                <div class="collapse mt-2" id="procesoDetalle">
                                    <div class="card card-body bg-dark text-white">
                                        <small>Temperatura: -5°C inicial | Velocidad: 20 rpm | Tiempo: 24-48 hrs</small>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Paso 6 -->
                        <div class="process-step-interactive">
                            <div class="step-number bg-morado text-white d-inline-block mb-3">6</div>
                            <h3 class="text-morado">Distribución</h3>
                            <p>Transportamos los helados en vehículos refrigerados especiales para que lleguen en perfecto estado a tu mesa. Monitoreamos constantemente la temperatura durante el transporte.</p>
                            <div class="mt-3">
                                <div class="d-flex align-items-center">
                                    <i class="fas fa-temperature-low me-2"></i>
                                    <small class="me-3">Temperatura actual: <strong>-20°C</strong></small>
                                    <i class="fas fa-map-marker-alt me-2"></i>
                                    <small>Ruta de entrega: <strong>Lerma - Campeche</strong></small>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-5">
                <button id="playProcess" class="btn btn-outline-light btn-lg me-3">
                    <i class="fas fa-play me-2"></i> Ver proceso completo
                </button>
                <button class="btn btn-fruti btn-lg">
                    <i class="fas fa-book me-2"></i> Descargar folleto
                </button>
            </div>
        </div>
    </section>

    <!-- Flavors Section -->
    <section id="sabores" class="py-5 bg-white">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Nuestros Sabores</h2>
            <p class="text-center lead mb-5 mx-auto" style="max-width: 800px;">Explora nuestra amplia variedad de sabores, desde clásicos atemporales hasta creaciones exclusivas que te sorprenderán.</p>
            
            <div class="row">
                <div class="col-lg-4 mb-4">
                    <div class="flavor-selector">
                        <h4 class="text-morado mb-4">Sabores Clásicos</h4>
                        <div class="flavor-option active">
                            <div class="flavor-color" style="background-color: #FFF9C4;"></div>
                            <div>
                                <h5 class="mb-1">Vainilla Premium</h5>
                                <p class="small mb-0">Vainilla de Madagascar con notas caramelizadas</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #5D4037;"></div>
                            <div>
                                <h5 class="mb-1">Chocolate Belga</h5>
                                <p class="small mb-0">Chocolate oscuro 70% cacao de Bélgica</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #FFCDD2;"></div>
                            <div>
                                <h5 class="mb-1">Fresa Silvestre</h5>
                                <p class="small mb-0">Fresas cultivadas en suelo volcánico</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #FFE082;"></div>
                            <div>
                                <h5 class="mb-1">Nuez de la India</h5>
                                <p class="small mb-0">Nuez caramelizada con toques de canela</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="col-lg-4 mb-4">
                    <div class="flavor-selector">
                        <h4 class="text-morado mb-4">Sabores Tropicales</h4>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #FFD54F;"></div>
                            <div>
                                <h5 class="mb-1">Mango Ataulfo</h5>
                                <p class="small mb-0">Mango de Chiapas con un toque de lima</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #AED581;"></div>
                            <div>
                                <h5 class="mb-1">Piña Colada</h5>
                                <p class="small mb-0">Piña natural con coco fresco y ron</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #F48FB1;"></div>
                            <div>
                                <h5 class="mb-1">Guanábana</h5>
                                <p class="small mb-0">Guanábana cultivada en Tabasco</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #CE93D8;"></div>
                            <div>
                                <h5 class="mb-1">Zapote Negro</h5>
                                <p class="small mb-0">Receta tradicional yucateca</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="col-lg-4 mb-4">
                    <div class="flavor-selector">
                        <h4 class="text-morado mb-4">Creaciones Especiales</h4>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #BCAAA4;"></div>
                            <div>
                                <h5 class="mb-1">Café con Chocolate</h5>
                                <p class="small mb-0">Café orgánico de Chiapas con chocolate</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #A5D6A7;"></div>
                            <div>
                                <h5 class="mb-1">Pistache</h5>
                                <p class="small mb-0">Pistache iraní con trozos de almendra</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #FFAB91;"></div>
                            <div>
                                <h5 class="mb-1">Chile Habanero</h5>
                                <p class="small mb-0">Mango con un toque picante de habanero</p>
                            </div>
                        </div>
                        <div class="flavor-option">
                            <div class="flavor-color" style="background-color: #9FA8DA;"></div>
                            <div>
                                <h5 class="mb-1">Blueberry Cheesecake</h5>
                                <p class="small mb-0">Arándanos con trozos de galleta</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-4">
                <h5 class="text-morado mb-3">Sabores de Temporada</h5>
                <div>
                    <span class="flavor-badge bg-amarillo">Mamey</span>
                    <span class="flavor-badge bg-naranja">Zarzamora</span>
                    <span class="flavor-badge bg-rojo-claro">Granada</span>
                    <span class="flavor-badge bg-verde-claro">Chicozapote</span>
                    <span class="flavor-badge bg-morado text-white">Tamarindo</span>
                    <span class="flavor-badge bg-amarillo">Ciruela</span>
                    <span class="flavor-badge bg-naranja">Maracuyá</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="productos" class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Nuestros Productos</h2>
            <p class="text-center lead mb-5 mx-auto" style="max-width: 800px;">Descubre nuestra variedad de productos artesanales, cada uno elaborado con los más altos estándares de calidad y sabor.</p>
            
            <div class="row g-4">
                <!-- Product 1 -->
                <div class="col-md-6 col-lg-4">
                    <div class="product-card card h-100">
                        <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" class="card-img-top" alt="Helado Artesanal">
                        <div class="card-body">
                            <h5 class="card-title text-rojo-oscuro">Helados Artesanales</h5>
                            <p class="card-text">Elaborados con fruta fresca y leche de la más alta calidad. Sabores tradicionales y creaciones exclusivas en presentaciones de 1L, 500ml y conos individuales.</p>
                            <ul class="list-unstyled">
                                <li><i class="fas fa-check text-verde-claro"></i> Vainilla Premium - $120 (1L)</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Chocolate Belga - $130 (1L)</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Fresa Natural - $125 (1L)</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Mango Ataulfo - $135 (1L)</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Cono sencillo - $35</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Cono doble - $60</li>
                            </ul>
                        </div>
                        <div class="card-footer bg-white border-0">
                            <a href="#pedidos" class="btn btn-fruti w-100">Ordenar Ahora</a>
                        </div>
                    </div>
                </div>
                
                <!-- Product 2 -->
                <div class="col-md-6 col-lg-4">
                    <div class="product-card card h-100">
                        <img src="https://images.unsplash.com/photo-1589985270826-4b7bb135bc9d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" class="card-img-top" alt="Paletas de Fruta">
                        <div class="card-body">
                            <h5 class="card-title text-rojo-oscuro">Paletas de Fruta Natural</h5>
                            <p class="card-text">100% fruta, sin conservantes ni colorantes artificiales. Refrescantes y saludables en variedad de sabores clásicos y combinaciones innovadoras.</p>
                            <ul class="list-unstyled">
                                <li><i class="fas fa-check text-verde-claro"></i> Sandía con Chile - $25</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Mango con Chamoy - $28</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Piña y Coco - $30</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Frutos Rojos - $32</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Guanábana - $28</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Tamarindo - $25</li>
                            </ul>
                        </div>
                        <div class="card-footer bg-white border-0">
                            <a href="#pedidos" class="btn btn-fruti w-100">Ordenar Ahora</a>
                        </div>
                    </div>
                </div>
                
                <!-- Product 3 -->
                <div class="col-md-6 col-lg-4">
                    <div class="product-card card h-100">
                        <img src="https://images.unsplash.com/photo-1577234286642-fc512a5f8f11?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" class="card-img-top" alt="Postres Helados">
                        <div class="card-body">
                            <h5 class="card-title text-rojo-oscuro">Postres Helados</h5>
                            <p class="card-text">Deliciosas combinaciones para ocasiones especiales. Perfectos para celebraciones, reuniones familiares o simplemente para consentirte.</p>
                            <ul class="list-unstyled">
                                <li><i class="fas fa-check text-verde-claro"></i> Sundae Fruti-Fruti - $80</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Banana Split - $95</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Copa de Helado (3 sabores) - $110</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Tarta Helada (6 personas) - $350</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Fondue de Chocolate - $150 (2 personas)</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Bola de Helado Gigante - $250 (8-10 personas)</li>
                            </ul>
                        </div>
                        <div class="card-footer bg-white border-0">
                            <a href="#pedidos" class="btn btn-fruti w-100">Ordenar Ahora</a>
                        </div>
                    </div>
                </div>
                
                <!-- Product 4 -->
                <div class="col-md-6 col-lg-4">
                    <div class="product-card card h-100">
                        <img src="https://images.unsplash.com/photo-1509440159596-0249088772ff?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" class="card-img-top" alt="Helados para Eventos">
                        <div class="card-body">
                            <h5 class="card-title text-rojo-oscuro">Helados para Eventos</h5>
                            <p class="card-text">Servicio especializado para fiestas, bodas y eventos corporativos. Personalizamos el menú según tus necesidades y preferencias.</p>
                            <ul class="list-unstyled">
                                <li><i class="fas fa-check text-verde-claro"></i> Carrito de Helados (50 porciones) - $1,500</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Mesa de Postres Helados - $2,000</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Minibar de Helados - $3,500</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Paletera Artesanal (100 paletas) - $2,200</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Tarta Helada Gigante - $800 (20 personas)</li>
                            </ul>
                        </div>
                        <div class="card-footer bg-white border-0">
                            <a href="#pedidos" class="btn btn-fruti w-100">Ordenar Ahora</a>
                        </div>
                    </div>
                </div>
                
                <!-- Product 5 -->
                <div class="col-md-6 col-lg-4">
                    <div class="product-card card h-100">
                        <img src="https://images.unsplash.com/photo-1571115177098-24ec42ed204d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" class="card-img-top" alt="Kits de Helado">
                        <div class="card-body">
                            <h5 class="card-title text-rojo-oscuro">Kits de Helado en Casa</h5>
                            <p class="card-text">Lleva la experiencia Fruti-Fruti a tu hogar con nuestros kits especiales para preparar helado artesanal en familia.</p>
                            <ul class="list-unstyled">
                                <li><i class="fas fa-check text-verde-claro"></i> Kit Básico (Vainilla) - $250</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Kit Chocolate - $280</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Kit Frutas Tropicales - $300</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Kit Premium (3 sabores) - $450</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Kit Experto con Máquina Manual - $600</li>
                            </ul>
                        </div>
                        <div class="card-footer bg-white border-0">
                            <a href="#pedidos" class="btn btn-fruti w-100">Ordenar Ahora</a>
                        </div>
                    </div>
                </div>
                
                <!-- Product 6 -->
                <div class="col-md-6 col-lg-4">
                    <div class="product-card card h-100">
                        <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" class="card-img-top" alt="Productos Derivados">
                        <div class="card-body">
                            <h5 class="card-title text-rojo-oscuro">Productos Derivados</h5>
                            <p class="card-text">Complementa tu experiencia con nuestros productos relacionados, todos elaborados con los mismos estándares de calidad.</p>
                            <ul class="list-unstyled">
                                <li><i class="fas fa-check text-verde-claro"></i> Salsa de Chocolate Artesanal - $90</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Caramelo para Helado - $75</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Granola Crocante - $85</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Fruta Deshidratada - $95</li>
                                <li><i class="fas fa-check text-verde-claro"></i> Conos Artesanales (paq/12) - $60</li>
                            </ul>
                        </div>
                        <div class="card-footer bg-white border-0">
                            <a href="#pedidos" class="btn btn-fruti w-100">Ordenar Ahora</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Promo Banner -->
    <section class="promo-banner">
        <div class="container">
            <h2 class="display-5 fw-bold mb-4">¡Promoción Especial de Verano!</h2>
            <p class="lead mb-5">20% de descuento en todos nuestros helados artesanales y paletas de fruta durante todo julio</p>
            <a href="#pedidos" class="btn btn-lg px-5 py-3">APROVECHA LA OFERTA</a>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="py-5 bg-white">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Lo que dicen nuestros clientes</h2>
            <p class="text-center lead mb-5 mx-auto" style="max-width: 800px;">La satisfacción de nuestros clientes es nuestra mejor recompensa. Estas son algunas de sus experiencias con Fruti-Fruti.</p>
            
            <div class="row">
                <div class="col-md-4">
                    <div class="testimonial-card">
                        <div class="bg-amarillo rounded-circle mx-auto d-flex align-items-center justify-content-center mb-4" style="width: 80px; height: 80px;">
                            <i class="fas fa-user fa-2x text-white"></i>
                        </div>
                        <div class="text-center mb-3">
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                        </div>
                        <p class="text-center mb-4">"Los helados de Fruti-Fruti son simplemente increíbles. Se nota que usan ingredientes de primera calidad. Mi favorito es el de mango ataulfo, ¡sabe a fruta recién cortada!"</p>
                        <h5 class="text-center text-morado">María González</h5>
                        <p class="text-center text-muted small">Cliente frecuente</p>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="testimonial-card">
                        <div class="bg-naranja rounded-circle mx-auto d-flex align-items-center justify-content-center mb-4" style="width: 80px; height: 80px;">
                            <i class="fas fa-user fa-2x text-white"></i>
                        </div>
                        <div class="text-center mb-3">
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                        </div>
                        <p class="text-center mb-4">"Contraté su servicio para el cumpleaños de mi hija y fue un éxito total. El carrito de helados fue el centro de atención y todos quedaron encantados con los sabores."</p>
                        <h5 class="text-center text-morado">Carlos Ruiz</h5>
                        <p class="text-center text-muted small">Cliente de eventos</p>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="testimonial-card">
                        <div class="bg-rojo-claro rounded-circle mx-auto d-flex align-items-center justify-content-center mb-4" style="width: 80px; height: 80px;">
                            <i class="fas fa-user fa-2x text-white"></i>
                        </div>
                        <div class="text-center mb-3">
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star-half-alt text-warning"></i>
                        </div>
                        <p class="text-center mb-4">"Como nutricionista, recomiendo las paletas de fruta natural a mis clientes. Son un postre saludable y delicioso, sin azúcares añadidos ni conservantes artificiales."</p>
                        <h5 class="text-center text-morado">Ana Martínez</h5>
                        <p class="text-center text-muted small">Nutrióloga</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Galería Fruti-Fruti</h2>
            <p class="text-center lead mb-5 mx-auto" style="max-width: 800px;">Un vistazo a nuestros productos, procesos y los momentos felices que creamos.</p>
            
            <div class="row">
                <div class="col-md-4">
                    <div class="gallery-img">
                        <img src="https://images.unsplash.com/photo-1497034825429-c343d7c6a68f?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Helados variados">
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="gallery-img">
                        <img src="https://images.unsplash.com/photo-1501443762994-82bd5dace89a?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Conos de helado">
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="gallery-img">
                        <img src="https://images.unsplash.com/photo-1530281700549-e82e7bf110d6?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Paletas de fruta">
                    </div>
                </div>
                <div class="col-md-6">
                    <div class="gallery-img">
                        <img src="https://images.unsplash.com/photo-1577234286642-fc512a5f8f11?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Postres helados">
                    </div>
                </div>
                <div class="col-md-6">
                    <div class="gallery-img">
                        <img src="https://images.unsplash.com/photo-1501443762994-82bd5dace89a?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Eventos con helados">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Order Section -->
    <section id="pedidos" class="py-5 bg-amarillo">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Realiza tu Pedido</h2>
            <p class="text-center lead mb-5 mx-auto" style="max-width: 800px;">Llena el siguiente formulario para realizar tu pedido. Nos pondremos en contacto contigo para confirmar los detalles y la hora de entrega.</p>
            
            <div class="row justify-content-center">
                <div class="col-lg-10">
                    <div class="card shadow-lg">
                        <div class="card-body p-5">
                            <form>
                                <div class="row">
                                    <div class="col-md-6 mb-3">
                                        <label for="nombre" class="form-label">Nombre Completo*</label>
                                        <input type="text" class="form-control" id="nombre" required>
                                    </div>
                                    <div class="col-md-6 mb-3">
                                        <label for="telefono" class="form-label">Teléfono*</label>
                                        <input type="tel" class="form-control" id="telefono" required>
                                    </div>
                                </div>
                                <div class="mb-3">
                                    <label for="email" class="form-label">Correo Electrónico</label>
                                    <input type="email" class="form-control" id="email">
                                </div>
                                <div class="row">
                                    <div class="col-md-6 mb-3">
                                        <label for="producto" class="form-label">Producto*</label>
                                        <select class="form-select" id="producto" required>
                                            <option value="" selected disabled>Selecciona un producto</option>
                                            <optgroup label="Helados Artesanales">
                                                <option value="helado1l">Helado Artesanal (1L) - $120-$135</option>
                                                <option value="helado500ml">Helado Artesanal (500ml) - $70-$80</option>
                                                <option value="cono-sencillo">Cono sencillo - $35</option>
                                                <option value="cono-doble">Cono doble - $60</option>
                                            </optgroup>
                                            <optgroup label="Paletas de Fruta">
                                                <option value="paleta-fruta">Paleta de Fruta - $25-$32</option>
                                                <option value="pack-paletas">Pack de 6 paletas - $150</option>
                                            </optgroup>
                                            <optgroup label="Postres Helados">
                                                <option value="sundae">Sundae Fruti-Fruti - $80</option>
                                                <option value="banana">Banana Split - $95</option>
                                                <option value="copa">Copa de Helado - $110</option>
                                                <option value="tarta">Tarta Helada (6 personas) - $350</option>
                                            </optgroup>
                                            <optgroup label="Para Eventos">
                                                <option value="carrito">Carrito de Helados - $1,500</option>
                                                <option value="mesa-postres">Mesa de Postres - $2,000</option>
                                                <option value="minibar">Minibar de Helados - $3,500</option>
                                            </optgroup>
                                        </select>
                                    </div>
                                    <div class="col-md-6 mb-3">
                                        <label for="sabor" class="form-label">Sabor (para helados)</label>
                                        <select class="form-select" id="sabor">
                                            <option value="" selected disabled>Selecciona un sabor</option>
                                            <option value="vainilla">Vainilla Premium</option>
                                            <option value="chocolate">Chocolate Belga</option>
                                            <option value="fresa">Fresa Natural</option>
                                            <option value="mango">Mango Ataulfo</option>
                                            <option value="nuez">Nuez</option>
                                            <option value="cafe">Café</option>
                                            <option value="guanabana">Guanábana</option>
                                            <option value="pistache">Pistache</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="row">
                                    <div class="col-md-4 mb-3">
                                        <label for="cantidad" class="form-label">Cantidad*</label>
                                        <input type="number" class="form-control" id="cantidad" min="1" value="1" required>
                                    </div>
                                    <div class="col-md-4 mb-3">
                                        <label for="fecha" class="form-label">Fecha de entrega*</label>
                                        <input type="date" class="form-control" id="fecha" required>
                                    </div>
                                    <div class="col-md-4 mb-3">
                                        <label for="hora" class="form-label">Hora aproximada*</label>
                                        <select class="form-select" id="hora" required>
                                            <option value="" selected disabled>Selecciona hora</option>
                                            <option value="9-12">9:00 AM - 12:00 PM</option>
                                            <option value="12-3">12:00 PM - 3:00 PM</option>
                                            <option value="3-6">3:00 PM - 6:00 PM</option>
                                            <option value="6-9">6:00 PM - 9:00 PM</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="mb-3">
                                    <label for="direccion" class="form-label">Dirección de entrega (si aplica)</label>
                                    <textarea class="form-control" id="direccion" rows="2"></textarea>
                                </div>
                                <div class="mb-3">
                                    <label for="comentarios" class="form-label">Comentarios adicionales</label>
                                    <textarea class="form-control" id="comentarios" rows="3" placeholder="Alergias, preferencias especiales, detalles del evento, etc."></textarea>
                                </div>
                                <div class="mb-4 form-check">
                                    <input type="checkbox" class="form-check-input" id="newsletter">
                                    <label class="form-check-label" for="newsletter">Deseo recibir promociones y novedades por correo electrónico</label>
                                </div>
                                <div class="d-grid">
                                    <button type="submit" class="btn btn-fruti py-3">Enviar Pedido</button>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section class="py-5 bg-white">
        <div class="container">
            <h2 class="text-center text-morado mb-5 section-title">Preguntas Frecuentes</h2>
            
            <div class="row">
                <div class="col-lg-6">
                    <div class="accordion mb-4" id="faqAccordion1">
                        <div class="accordion-item">
                            <h3 class="accordion-header" id="headingOne">
                                <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#collapseOne" aria-expanded="true" aria-controls="collapseOne">
                                    ¿Qué hace especiales a los helados Fruti-Fruti?
                                </button>
                            </h3>
                            <div id="collapseOne" class="accordion-collapse collapse show" aria-labelledby="headingOne" data-bs-parent="#faqAccordion1">
                                <div class="accordion-body">
                                    Nuestros helados se distinguen por ser 100% artesanales, utilizando frutas frescas de temporada y leche de alta calidad sin conservantes ni saborizantes artificiales. Cada lote es preparado en pequeñas cantidades para garantizar frescura y calidad premium.
                                </div>
                            </div>
                        </div>
                        <div class="accordion-item">
                            <h3 class="accordion-header" id="headingTwo">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseTwo" aria-expanded="false" aria-controls="collapseTwo">
                                    ¿Tienen opciones para personas con dietas especiales?
                                </button>
                            </h3>
                            <div id="collapseTwo" class="accordion-collapse collapse" aria-labelledby="headingTwo" data-bs-parent="#faqAccordion1">
                                <div class="accordion-body">
                                    Sí, ofrecemos helados sin azúcar añadida (endulzados con stevia), opciones veganas (a base de coco o almendra) y sin lactosa. También tenemos paletas 100% fruta sin azúcar añadida.
                                </div>
                            </div>
                        </div>
                        <div class="accordion-item">
                            <h3 class="accordion-header" id="headingThree">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseThree" aria-expanded="false" aria-controls="collapseThree">
                                    ¿Cómo puedo almacenar los helados para mantener su calidad?
                                </button>
                            </h3>
                            <div id="collapseThree" class="accordion-collapse collapse" aria-labelledby="headingThree" data-bs-parent="#faqAccordion1">
                                <div class="accordion-body">
                                    Recomendamos mantener los helados a -18°C o menos en el congelador. Para evitar cristalización, guárdalos en la parte posterior del congelador (no en la puerta) y consume dentro de las 2 semanas posteriores a la compra.
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-6">
                    <div class="accordion mb-4" id="faqAccordion2">
                        <div class="accordion-item">
                            <h3 class="accordion-header" id="headingFour">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseFour" aria-expanded="true" aria-controls="collapseFour">
                                    ¿Hacen entregas a domicilio?
                                </button>
                            </h3>
                            <div id="collapseFour" class="accordion-collapse collapse" aria-labelledby="headingFour" data-bs-parent="#faqAccordion2">
                                <div class="accordion-body">
                                    Sí, realizamos entregas en Lerma y zonas aledañas con un costo adicional según la ubicación. Para eventos especiales podemos coordinar entregas en otras zonas de Campeche con 48 horas de anticipación.
                                </div>
                            </div>
                        </div>
                        <div class="accordion-item">
                            <h3 class="accordion-header" id="headingFive">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseFive" aria-expanded="false" aria-controls="collapseFive">
                                    ¿Puedo personalizar un sabor para un evento especial?
                                </button>
                            </h3>
                            <div id="collapseFive" class="accordion-collapse collapse" aria-labelledby="headingFive" data-bs-parent="#faqAccordion2">
                                <div class="accordion-body">
                                    ¡Claro que sí! Ofrecemos el servicio "Sabor a Medida" donde creamos un helado exclusivo para tu evento. Requiere mínimo 15 días de anticipación y pedido mínimo de 5 litros. Contáctanos para más detalles.
                                </div>
                            </div>
                        </div>
                        <div class="accordion-item">
                            <h3 class="accordion-header" id="headingSix">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseSix" aria-expanded="false" aria-controls="collapseSix">
                                    ¿Qué métodos de pago aceptan?
                                </button>
                            </h3>
                            <div id="collapseSix" class="accordion-collapse collapse" aria-labelledby="headingSix" data-bs-parent="#faqAccordion2">
                                <div class="accordion-body">
                                    Aceptamos efectivo, tarjetas de crédito/débito (Visa, MasterCard), transferencias bancarias y pagos a través de plataformas digitales como Mercado Pago. Para eventos grandes requerimos 50% de anticipo al realizar el pedido.
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contacto" class="py-5 bg-rojo-oscuro text-white">
        <div class="container">
            <div class="row">
                <div class="col-lg-4 mb-4 mb-lg-0">
                    <h3 class="mb-4">Fruti-Fruti</h3>
                    <p><i class="fas fa-map-marker-alt me-2"></i> Calle 8 C. 24 Col. Lázaro Cárdenas, Lerma, Campeche</p>
                    <p><i class="fas fa-phone me-2"></i> +52 345 456 7890</p>
                    <p><i class="fas fa-envelope me-2"></i> contacto@frutifruti.com</p>
                    <div class="mt-4">
                        <a href="#" class="text-white me-3"><i class="fab fa-facebook-f fa-lg"></i></a>
                        <a href="#" class="text-white me-3"><i class="fab fa-instagram fa-lg"></i></a>
                        <a href="#" class="text-white me-3"><i class="fab fa-tiktok fa-lg"></i></a>
                        <a href="#" class="text-white"><i class="fab fa-whatsapp fa-lg"></i></a>
                    </div>
                </div>
                <div class="col-lg-4 mb-4 mb-lg-0">
                    <h3 class="mb-4">Horario</h3>
                    <p>Lunes a Viernes: 10:00 AM - 8:00 PM</p>
                    <p>Sábado: 10:00 AM - 9:00 PM</p>
                    <p>Domingo: 11:00 AM - 6:00 PM</p>
                    <div class="mt-4">
                        <h5 class="mb-3">Suscríbete a nuestro newsletter</h5>
                        <form class="d-flex">
                            <input type="email" class="form-control me-2" placeholder="Tu correo">
                            <button type="submit" class="btn btn-fruti">OK</button>
                        </form>
                    </div>
                </div>
                <div class="col-lg-4">
                    <h3 class="mb-4">Ubicación</h3>
                    <div class="map-container">
                        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3820.123456789012!2d-90.987654321!3d19.123456789012345!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMTnCsDA3JzI0LjQiTiA5MMKwNTknMTkuNiJX!5e0!3m2!1ses!2smx!4v1234567890123!5m2!1ses!2smx" allowfullscreen="" loading="lazy"></iframe>
                        <div class="map-overlay"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-4">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-md-6 text-center text-md-start">
                    <p class="m-0">© 2023 Fruti-Fruti Helados Artesanales. Todos los derechos reservados.</p>
                </div>
                <div class="col-md-6 text-center text-md-end">
                    <a href="#" class="text-white me-3">Términos y Condiciones</a>
                    <a href="#" class="text-white me-3">Política de Privacidad</a>
                    <a href="#" class="text-white">Aviso Legal</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- Bootstrap 5 JS Bundle with Popper -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        // Animación al cargar la página
        document.addEventListener('DOMContentLoaded', function() {
            // Animación del hero
            setTimeout(() => {
                document.querySelector('.hero-content').classList.add('animate');
            }, 500);
            
            // Animaciones al hacer scroll
            const animateElements = document.querySelectorAll('.section-title, .product-card, .team-member, .mission-vision, .testimonial-card, .process-step, .gallery-img, .promo-banner, .flavor-selector, .flavor-option');
            
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('animate');
                        
                        // Animación especial para los pasos del proceso
                        if (entry.target.classList.contains('process-step-interactive')) {
                            setTimeout(() => {
                                entry.target.style.transition = 'all 0.8s ease';
                                entry.target.style.opacity = '1';
                                entry.target.style.transform = 'translateX(0)';
                            }, 200);
                        }
                    }
                });
            }, { threshold: 0.1 });
            
            animateElements.forEach(el => {
                observer.observe(el);
                
                // Configuración especial para los pasos del proceso
                if (el.classList.contains('process-step-interactive')) {
                    el.style.transition = 'none';
                    el.style.opacity = '0';
                }
            });
            
            // Botón para reproducir el proceso
            document.getElementById('playProcess').addEventListener('click', function() {
                const steps = document.querySelectorAll('.process-step-interactive');
                steps.forEach((step, index) => {
                    setTimeout(() => {
                        step.style.transition = 'all 0.8s ease';
                        step.style.opacity = '1';
                        step.style.transform = 'translateX(0)';
                        
                        // Destacar el paso actual
                        step.style.boxShadow = '0 10px 30px rgba(255, 87, 51, 0.3)';
                        setTimeout(() => {
                            step.style.boxShadow = '0 5px 15px rgba(0,0,0,0.1)';
                        }, 1000);
                    }, index * 500);
                });
            });
            
            // Efecto especial para los botones
            const buttons = document.querySelectorAll('.btn-fruti');
            buttons.forEach(button => {
                button.addEventListener('mouseenter', function() {
                    this.querySelector('i')?.classList.add('fa-bounce');
                });
                button.addEventListener('mouseleave', function() {
                    this.querySelector('i')?.classList.remove('fa-bounce');
                });
            });
            
            // Efecto de confeti al hacer pedido
            const orderForm = document.querySelector('#pedidos form');
            orderForm.addEventListener('submit', function(e) {
                e.preventDefault();
                
                // Simular envío exitoso
                const submitBtn = this.querySelector('button[type="submit"]');
                submitBtn.innerHTML = '<i class="fas fa-check me-2"></i> Pedido Enviado';
                submitBtn.classList.remove('btn-fruti');
                submitBtn.classList.add('btn-success');
                
                // Crear efecto de confeti
                for (let i = 0; i < 50; i++) {
                    setTimeout(() => {
                        const confetti = document.createElement('div');
                        confetti.innerHTML = '<i class="fas fa-ice-cream"></i>';
                        confetti.style.position = 'absolute';
                        confetti.style.left = Math.random() * 100 + 'vw';
                        confetti.style.top = '-50px';
                        confetti.style.color = ['#FF5733', '#FFC300', '#DAF7A6', '#C70039', '#900C3F', '#581845'][Math.floor(Math.random() * 6)];
                        confetti.style.fontSize = (Math.random() * 20 + 10) + 'px';
                        confetti.style.animation = 'fall ' + (Math.random() * 3 + 2) + 's linear forwards';
                        document.body.appendChild(confetti);
                        
                        // Eliminar después de la animación
                        setTimeout(() => {
                            confetti.remove();
                        }, 5000);
                    }, i * 100);
                }
                
                // Crear estilo para la animación de caída
                const style = document.createElement('style');
                style.innerHTML = `
                    @keyframes fall {
                        to {
                            transform: translateY(100vh) rotate(360deg);
                            opacity: 0;
                        }
                    }
                `;
                document.head.appendChild(style);
            });
        });
    </script>
</body>
</html>