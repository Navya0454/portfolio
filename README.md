<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Portfolio</title>

  <style>
    /* Reset */
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
    }

    body{
      font-family:Arial, sans-serif;
      line-height:1.6;
      background:#f4f4f9;
      color:#333;
    }

    .container{
      width:90%;
      max-width:1100px;
      margin:auto;
    }

    /* Header */
    header{
      background:#4f46e5;
      color:white;
      padding:25px 0;
      text-align:center;
    }

    header h1{
      font-size:2.5rem;
    }

    header p{
      margin:8px 0 15px;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:0 12px;
      font-weight:bold;
    }

    nav a:hover{
      text-decoration:underline;
    }

    /* Sections */
    .section{
      padding:50px 0;
    }

    .section h2{
      margin-bottom:20px;
      color:#4f46e5;
      text-align:center;
    }

    /* Cards */
    .card{
      background:white;
      padding:20px;
      margin:15px 0;
      border-radius:10px;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
    }

    .card h3{
      margin-bottom:10px;
    }

    /* Projects */
    .project-grid{
      display:grid;
      grid-template-columns:repeat(auto-fit, minmax(250px,1fr));
      gap:20px;
    }

    /* Contact */
    #contact p{
      text-align:center;
      margin:10px 0;
    }

    /* Footer */
    footer{
      background:#222;
      color:white;
      text-align:center;
      padding:15px 0;
      margin-top:30px;
    }

    /* Responsive */
    @media (max-width:768px){
      header h1{
        font-size:2rem;
      }

      nav{
        display:flex;
        flex-direction:column;
        gap:10px;
      }
    }
  </style>
</head>

<body>

  <!-- Header -->
  <header>
    <div class="container">
      <h1>Navya</h1>
      <p>Web Developer | CSE Student</p>

      <nav>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <!-- About -->
  <section id="about" class="section">
    <div class="container">
      <h2>About Me</h2>
      <p>
        Hello! I am Navya, a 3rd-year Computer Science Engineering student.
        I am passionate about web development and enjoy building responsive
        websites and real-world projects using HTML, CSS, JavaScript, and Python.
      </p>
    </div>
  </section>

  <!-- Education -->
  <section id="education" class="section">
    <div class="container">
      <h2>Education</h2>

      <div class="card">
        <h3>B.Tech in Computer Science Engineering</h3>
        <p><strong>College:</strong> XYZ Engineering College</p>
        <p><strong>Year:</strong> 2024 – 2028</p>
      </div>

      <div class="card">
        <h3>Intermediate (MPC)</h3>
        <p><strong>College:</strong> ABC Junior College</p>
        <p><strong>Year:</strong> 2022 – 2024</p>
      </div>
    </div>
  </section>

  <!-- Projects -->
  <section id="projects" class="section">
    <div class="container">
      <h2>Projects</h2>

      <div class="project-grid">
        <div class="card">
          <h3>FlexiWork</h3>
          <p>A gig marketplace website for temporary jobs using HTML, CSS, JavaScript, and Bootstrap.</p>
        </div>

        <div class="card">
          <h3>Smart Line Stick</h3>
          <p>An IoT-based smart navigation stick with mobile integration for visually impaired users.</p>
        </div>

        <div class="card">
          <h3>Portfolio Website</h3>
          <p>A responsive personal portfolio website created using HTML and CSS.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="section">
    <div class="container">
      <h2>Contact</h2>
      <p><strong>Email:</strong> navya@example.com</p>
      <p><strong>Phone:</strong> +91 98765 43210</p>
      <p><strong>LinkedIn:</strong> linkedin.com/in/navya</p>
      <p><strong>GitHub:</strong> github.com/navya</p>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2026 Navya | All Rights Reserved</p>
  </footer>

</body>
</html>
