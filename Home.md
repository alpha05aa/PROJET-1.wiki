Welcome to the PROJET-1 wiki!
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>محرك بحث مشابه لجوجل</title>
</head>
<body>
    <div class="container">
        <h1>محرك البحث الخاص بي</h1>
        <input type="text" id="search-input" placeholder="ابحث هنا...">
        <button onclick="performSearch()">بحث</button>
        <div id="results"></div>
    </div>
    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
    background-color: #f0f0f0;
}

.container {
    text-align: center;
}

#search-input {
    width: 300px;
    padding: 10px;
    font-size: 16px;
}

button {
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
}

#results {
    margin-top: 20px;
}
function performSearch() {
    const query = document.getElementById('search-input').value;
    const resultsDiv = document.getElementById('results');
    
    // محاكاة نتائج البحث
    resultsDiv.innerHTML = `<p>نتائج البحث عن: <strong>${query}</strong></p>`;
    
    // هنا يمكنك إضافة كود لجلب البيانات من API أو قاعدة بيانات
    // مثلاً، يمكنك استخدام fetch لجلب النتائج من خادم
}
const express = require('express');
const app = express();
const port = 3000;

app.use(express.static('public'));

app.get('/search', (req, res) => {
    const query = req.query.q;
    // هنا يمكنك إضافة منطق البحث الخاص بك
    res.json({ results: [`نتيجة 1 عن ${query}`, `نتيجة 2 عن ${query}`] });
});

app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});
``
