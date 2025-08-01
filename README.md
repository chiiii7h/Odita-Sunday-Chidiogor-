# Odita-Sunday-Chidiogor-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Your Portfolio</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <nav>
    <ul>
      <li><a href="#about">About Me</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
  <header>
    <h1>Odita-Sunday Chidiogor</h1>
    <p>Welcome to my portfolio website!</p>
  </header>
  <section id="about">
    <h2>About Me</h2>
    <p>Write a short introduction about yourself here.</p>
  </section>
  <section id="projects">
    <h2>Projects</h2>
    <div class="project-list">
      <div class="project-item">
        <h3>Project Title 1</h3>
        <p>Short project description.</p>
      </div>
      <div class="project-item">
        <h3>Project Title 2</h3>
        <p>Short project description.</p>
      </div>
      <!-- Add more projects as needed -->
    </div>
  </section>
  <section id="skills">
    <h2>Skills</h2>
    <ul class="skills-list">
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
      <!-- Add more skills as needed -->
    </ul>
  </section>
  <section id="contact">
    <h2>Contact</h2>
    <form id="contact-form">
      <label for="name">Name:</label>
      <input type="text" id="name" name="name" required>
      <label for="email">Email:</label>
      <input type="email" id="email" name="email" required>
      <label for="message">Message:</label>
      <textarea id="message" name="message" required></textarea>
      <button type="submit">Send</button>
    </form>
    <div id="form-message"></div>
  </section>
  <footer>
    <p>&copy; 2025 Your Name. All rights reserved.</p>
  </footer>
  <script src="script.js"></script>
</body>
</html>
