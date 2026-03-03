<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Create Post</title>

<style>
body {
    font-family: Arial;
    background: #eef2f3;
    padding: 20px;
}

.container {
    max-width: 800px;
    margin: auto;
}

input, textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0;
    border-radius: 5px;
    border: 1px solid #ccc;
}

.green-btn {
    background: #28a745;
    color: white;
    padding: 12px 20px;
    border: none;
    cursor: pointer;
    font-size: 16px;
    border-radius: 5px;
}

.green-btn:hover {
    background: #218838;
}

.back-btn {
    background: gray;
    color: white;
    padding: 12px 20px;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}
</style>
</head>

<body>

<div class="container">
    <h1>Create Post</h1>

    <input type="text" id="title" placeholder="Post Title">
    <textarea id="content" rows="5" placeholder="Write your message..."></textarea>
    <input type="text" id="image" placeholder="Image URL (optional)">

    <button class="green-btn" onclick="savePost()">Post</button>
    <button class="back-btn" onclick="goHome()">Back</button>
</div>

<script>
function savePost() {
    let title = document.getElementById("title").value.trim();
    let content = document.getElementById("content").value.trim();
    let image = document.getElementById("image").value.trim();

    if(title === "" || content === "") {
        alert("Title and message required.");
        return;
    }

    let posts = JSON.parse(localStorage.getItem("posts")) || [];

    posts.push({
        title: title,
        content: content,
        image: image,
        date: new Date().toLocaleString()
    });

    localStorage.setItem("posts", JSON.stringify(posts));

    window.location.href = "index.html";
}

function goHome() {
    window.location.href = "index.html";
}
</script>

</body>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Create Post</title>

<style>
body {
    font-family: Arial;
    background: #eef2f3;
    padding: 20px;
}

.container {
    max-width: 800px;
    margin: auto;
}

input, textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0;
    border-radius: 5px;
    border: 1px solid #ccc;
}

.green-btn {
    background: #28a745;
    color: white;
    padding: 12px 20px;
    border: none;
    cursor: pointer;
    font-size: 16px;
    border-radius: 5px;
}

.green-btn:hover {
    background: #218838;
}

.back-btn {
    background: gray;
    color: white;
    padding: 12px 20px;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}
</style>
</head>

<body>

<div class="container">
    <h1>Create Post</h1>

    <input type="text" id="title" placeholder="Post Title">
    <textarea id="content" rows="5" placeholder="Write your message..."></textarea>
    <input type="text" id="image" placeholder="Image URL (optional)">

    <button class="green-btn" onclick="savePost()">Post</button>
    <button class="back-btn" onclick="goHome()">Back</button>
</div>

<script>
function savePost() {
    let title = document.getElementById("title").value.trim();
    let content = document.getElementById("content").value.trim();
    let image = document.getElementById("image").value.trim();

    if(title === "" || content === "") {
        alert("Title and message required.");
        return;
    }

    let posts = JSON.parse(localStorage.getItem("posts")) || [];

    posts.push({
        title: title,
        content: content,
        image: image,
        date: new Date().toLocaleString()
    });

    localStorage.setItem("posts", JSON.stringify(posts));

    window.location.href = "index.html";
}

function goHome() {
    window.location.href = "index.html";
}
</script>

</body>
</html>