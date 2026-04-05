<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Yuresha Portfolio</title>
  <link rel="stylesheet" href="style.css">

  <!-- AOS -->
  <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">

  <!-- Typed.js -->
  <script src="https://cdn.jsdelivr.net/npm/typed.js@2.0.12"></script>
</head>

<body>

<!-- Navbar -->
<nav>
  <h2>Yuresha</h2>
  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- Home -->
<section id="home">
  <div class="home-content">
    <h1>Hi, I'm Yuresha 👋</h1>
    <h2><span id="typing"></span></h2>
    <a href="#contact" class="btn">Hire Me</a>
  </div>
</section>

<!-- About -->
<section id="about" data-aos="fade-up">
  <h2>About Me</h2>
  <p>
    I am a passionate QA Engineer who loves testing applications and ensuring quality software.
  </p>
</section>

<!-- Skills -->
<section id="skills" data-aos="fade-up">
  <h2>Skills</h2>
  <div class="grid">
    <div class="card">JavaScript</div>
    <div class="card">Manual Testing</div>
    <div class="card">Selenium</div>
  </div>
</section>

<!-- Projects -->
<section id="projects" data-aos="fade-up">
  <h2>Projects</h2>
  <div class="grid">
    <div class="card">Web App Testing Project</div>
    <div class="card">Automation Testing Demo</div>
  </div>
</section>

<!-- Contact -->
<section id="contact" data-aos="fade-up">
  <h2>Contact</h2>
  <p>Email: your@email.com</p>
</section>

<!-- Scripts -->
<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>

<script>
  AOS.init();

  new Typed("#typing", {
    strings: ["QA Engineer", "Software Tester", "Automation Tester"],
    typeSpeed: 60,
    backSpeed: 30,
    loop: true
  });
</script>

</body>
</html>