<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Universal Git Fork & Contribution Guide</title>
<style>
  body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    margin: 20px;
    background-color: #f8f9fa;
    color: #212529;
  }
  h1, h2, h3 {
    color: #003366;
  }
  table {
    border-collapse: collapse;
    width: 100%;
    margin-bottom: 20px;
  }
  table, th, td {
    border: 1px solid #dee2e6;
  }
  th, td {
    padding: 10px;
    text-align: left;
  }
  code {
    background-color: #e9ecef;
    padding: 2px 5px;
    border-radius: 3px;
    font-family: monospace;
  }
  pre {
    background-color: #e9ecef;
    padding: 10px;
    border-radius: 5px;
    overflow-x: auto;
  }
  ul, ol {
    margin-bottom: 15px;
  }
  .emoji {
    font-size: 1.2em;
  }
</style>
</head>
<body>

<h1 class="emoji">📘 Universal Git Fork & Contribution Guide (With How and Why)</h1>
<p>This guide works for <strong>any GitHub project</strong>, no matter the language or stack (Node.js, Python, ML, etc.).</p>

<h2 class="emoji">1️⃣ The Three Copies Model</h2>
<p>When contributing, think in three layers:</p>

<table>
  <tr>
    <th>Layer</th>
    <th>What it is</th>
    <th>Why it exists</th>
  </tr>
  <tr>
    <td>Original repo (upstream)</td>
    <td>Maintainer’s repository on GitHub</td>
    <td>Source of truth, you cannot push directly</td>
  </tr>
  <tr>
    <td>Your fork (origin)</td>
    <td>Your personal copy on GitHub</td>
    <td>You push changes here; safe to edit</td>
  </tr>
  <tr>
    <td>Local repository</td>
    <td>Cloned copy on your computer</td>
    <td>Where you make and test changes</td>
  </tr>
</table>

<p><strong>Flow:</strong> Original Repo → Your Fork → Local Machine</p>

<h2 class="emoji">2️⃣ One-Time Setup per Project</h2>

<h3>Step 1 — Fork on GitHub</h3>
<ul>
  <li>Go to the original repo</li>
  <li>Click <strong>Fork</strong></li>
  <li>You now have your own version: <code>github.com/your-username/project-name</code></li>
</ul>
<p><strong>Why:</strong> So you can push changes without write access to the original repo.</p>

<h3>Step 2 — Clone Your Fork Locally</h3>
<pre><code>git clone https://github.com/your-username/project-name.git
cd project-name</code></pre>
<p><strong>How it works:</strong> Git copies your fork to your machine.</p>
<p><strong>Why:</strong> You need a local workspace to edit files.</p>

<p>Check remotes:</p>
<pre><code>git remote -v</code></pre>
<p>Expected output:</p>
<pre><code>origin  https://github.com/your-username/project-name.git (fetch)
origin  https://github.com/your-username/project-name.git (push)</code></pre>
<p><strong>Note:</strong> <code>origin</code> is automatically created, points to your fork.</p>

<h3>Step 3 — Add Upstream (Original Repo)</h3>
<pre><code>git remote add upstream https://github.com/original-owner/project-name.git
git remote -v</code></pre>
<p>Expected output:</p>
<pre><code>origin   → your fork
upstream → original repository</code></pre>
<p><strong>How it works:</strong> Git now knows about the original repo in addition to your fork.</p>
<p><strong>Why:</strong> So you can fetch new changes from the source of truth.</p>

<h2 class="emoji">3️⃣ Daily Contribution Workflow</h2>

<h3>Step 1 — Sync with Upstream</h3>
<pre><code>git fetch upstream
git checkout main
git merge upstream/main</code></pre>
<p><strong>How:</strong></p>
<ul>
  <li><code>git fetch upstream</code> downloads new commits from the original repo but does not change your files.</li>
  <li><code>git merge upstream/main</code> applies those commits to your local branch.</li>
</ul>
<p><strong>Why:</strong> Keeps your fork and local copy up-to-date before starting new work.</p>

<h3>Step 2 — Create a Feature Branch</h3>
<pre><code>git checkout -b feature-branch-name</code></pre>
<p><strong>How:</strong> Creates a separate branch for your changes.</p>
<p><strong>Why:</strong> Never work directly on main; makes PRs clean and easy to review.</p>

<h3>Step 3 — Make Changes</h3>
<p>Edit, add files, or remove things.</p>

<h3>Step 4 — Stage and Commit</h3>
<pre><code>git add .
git commit -m "Clear descriptive message"</code></pre>
<p><strong>How:</strong> <code>git add .</code> stages all changes; <code>git commit -m</code> saves them as a snapshot.</p>
<p><strong>Why:</strong> Git tracks snapshots, not just file changes.</p>

<h3>Step 5 — Push to Your Fork</h3>
<pre><code>git push origin feature-branch-name</code></pre>
<p><strong>How:</strong> Uploads your branch to your GitHub fork.</p>
<p><strong>Why:</strong> Only your fork accepts pushes; original repo is read-only.</p>

<h3>Step 6 — Open Pull Request (PR)</h3>
<ul>
  <li>Go to your fork on GitHub.</li>
  <li>Click <strong>Compare & Pull Request</strong>.</li>
  <li>Set:
    <ul>
      <li>base: original-owner/project-name main</li>
      <li>compare: your-username/project-name feature-branch-name</li>
    </ul>
  </li>
</ul>
<p><strong>How:</strong> GitHub compares branches and allows maintainers to review your changes.</p>
<p><strong>Why:</strong> PR is how you propose changes to the original repo.</p>

<h2 class="emoji">4️⃣ Updating Your Fork Later</h2>
<pre><code>git fetch upstream
git checkout main
git merge upstream/main
git push origin main</code></pre>
<p>Keeps your fork and local repository in sync with upstream.</p>

<h2 class="emoji">5️⃣ Key Concepts</h2>
<table>
  <tr>
    <th>Concept</th>
    <th>Explanation</th>
  </tr>
  <tr>
    <td>origin</td>
    <td>Your fork; where you push</td>
  </tr>
  <tr>
    <td>upstream</td>
    <td>Original repo; where you pull updates</td>
  </tr>
  <tr>
    <td>fetch</td>
    <td>Downloads commits from remote but doesn’t change files</td>
  </tr>
  <tr>
    <td>merge</td>
    <td>Applies commits into your branch</td>
  </tr>
  <tr>
    <td>branch</td>
    <td>Separate line of development to keep main clean</td>
  </tr>
  <tr>
    <td>PR</td>
    <td>Pull Request; request to merge your branch into upstream</td>
  </tr>
</table>

<h2 class="emoji">6️⃣ Common Errors</h2>
<h3>Refusing to merge unrelated histories</h3>
<p><strong>Cause:</strong> You tried merging two different projects.</p>
<p><strong>Fix:</strong> Ensure your <code>upstream</code> matches the same project as your <code>origin</code>.</p>

<h3>Permission denied</h3>
<p><strong>Cause:</strong> Pushing directly to original repo.</p>
<p><strong>Fix:</strong> Push to your fork, then open PR.</p>

<h2 class="emoji">7️⃣ Professional Tips</h2>
<ul>
  <li>One feature = one branch</li>
  <li>Keep commit messages concise and descriptive</li>
  <li>Pull upstream updates before starting work</li>
  <li>Use <code>git pull upstream main</code> as shorthand for fetch + merge</li>
  <li>Never force push to main</li>
</ul>

<h2 class="emoji">✅ Mental Model</h2>
<p>Pull from upstream → merge → work on feature branch → commit → push to origin → open PR → merge upstream</p>

<p>This single workflow works for <strong>any GitHub project</strong>, from Node.js apps to machine learning repositories.</p>

</body>
</html>