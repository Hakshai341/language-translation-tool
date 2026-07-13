<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Language Translation Tool</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
<h2>🌍 Language Translation Tool</h2>

<textarea id="inputText" placeholder="Enter text"></textarea>

<div class="row">
<select id="sourceLang">
<option value="en">English</option>
<option value="ta">Tamil</option>
<option value="hi">Hindi</option>
<option value="fr">French</option>
</select>

<select id="targetLang">
<option value="ta">Tamil</option>
<option value="en">English</option>
<option value="hi">Hindi</option>
<option value="fr">French</option>
</select>
</div>

<button onclick="translateText()">Translate</button>

<h3>Translated Text</h3>
<textarea id="outputText" readonly></textarea>

<button onclick="copyText()">Copy</button>

</div>

<script src="script.js"></script>

</body>
</html>
