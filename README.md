<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Smart Study Companion</title>
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
<body>
  <header>
    <h1>📘 Smart Study Companion</h1>
    <nav>
      <ul>
        <li><a href="#upload">Upload Content</a></li>
        <li><a href="#assessment">Generate Assessment</a></li>
        <li><a href="#analytics">Performance Dashboard</a></li>
        <li><a href="#recommendations">Study Recommendations</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <!-- 📄 Document Upload Section -->
    <section id="upload">
      <h2>Upload Educational Content</h2>
      <form id="uploadForm">
        <input type="file" accept=".pdf,.txt,.docx" />
        <button type="submit">Process Document</button>
      </form>
    </section>

    <!-- 📝 Assessment Generator -->
    <section id="assessment">
      <h2>Generate Assessment</h2>
      <p>Choose question format:</p>
      <select id="questionType">
        <option value="mcq">Multiple Choice</option>
        <option value="fill">Fill in the Blanks</option>
        <option value="short">Short Answer</option>
      </select>
      <button onclick="generateAssessment()">Create Questions</button>
      <div id="assessmentOutput"></div>
    </section>

    <!-- 📊 Performance Analytics -->
    <section id="analytics">
      <h2>Performance Dashboard</h2>
      <canvas id="progressChart" width="600" height="300"></canvas>
    </section>

    <!-- 🧠 Personalized Recommendations -->
    <section id="recommendations">
      <h2>Study Recommendations</h2>
      <p>Your personalized tips will appear here based on your learning patterns.</p>
      <div id="recommendationList"></div>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 Smart Study Companion | Empowering Learners</p>
  </footer>
</body>
</html>
