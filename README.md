<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>PHINVAN DESIGNER — Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="styles.css" />
</head>
<body>
    <!-- ===== HEADER ===== -->
    <header class="header">
        <div class="logo">PHINVAN DESIGNER</div>
        <nav class="nav">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#services">Services</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- ===== HERO ===== -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Creative Digital & Brand Designer</h1>
            <p>I’m Phinvan, a UX & brand designer from Dodoma — specializing in graphics design and web design.</p>
            <a href="#contact" class="btn-primary">Hire Me</a>
        </div>
    </section>

    <!-- ===== ABOUT ===== -->
    <section id="about" class="about">
        <h2>About Me</h2>
        <p class="short-bio">Professional UX, brand & graphics designer based in Dodoma.</p>
        <p class="long-bio">
            I am a passionate and detail‑oriented digital designer with experience in branding, user interface design, and visual communication. My work focuses on creating meaningful digital experiences, elevating brand identity, and helping businesses communicate their value with clarity and creativity. With a strong background in graphic design and modern web aesthetics, I combine strategy, clean design principles, and user‑centered thinking to build visual systems that connect emotionally and function beautifully.
        </p>
    </section>

    <!-- ===== SERVICES ===== -->
    <section id="services" class="services">
        <h2>Services</h2>
        <div class="service-grid">
            <div class="service-card">Brand Identity Design</div>
            <div class="service-card">UX/UI Design</div>
            <div class="service-card">Graphics Design</div>
            <div class="service-card">Web Design</div>
        </div>
    </section>

    <!-- ===== PROJECTS WITH UPLOAD AREA ===== -->
    <section id="projects" class="projects">
        <h2>Selected Projects</h2>
        <p>Upload your project thumbnails or case study images below.</p>

        <!-- UPLOAD AREA -->
        <div class="upload-box">
            <label>Upload Project Image:</label>
            <input type="file" id="projectUpload" accept="image/*" />
        </div>

        <!-- PROJECT DISPLAY -->
        <div id="projectGallery" class="project-gallery"></div>
    </section>

    <!-- ===== CONTACT ===== -->
    <section id="contact" class="contact">
        <h2>Contact</h2>
        <p>Email: phinvandesigner@gmail.com</p>
        <p>Phone: +255 697 074 061</p>
        <a href="https://linktr.ee/phinvandesigner" target="_blank">All Social Links</a><br>
        <a href="https://wa.me/255697074061" class="btn-primary" target="_blank">WhatsApp Me</a>
    </section>

    <script src="script.js"></script>
</body>
</html>
