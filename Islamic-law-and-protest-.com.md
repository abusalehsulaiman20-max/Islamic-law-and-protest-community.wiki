<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Islamic Community</title>
    <style>
        body { font-family: Arial; background:#f4f4f4; padding:20px; }
        .container { max-width:700px; margin:auto; }
        .post { background:white; padding:15px; margin-bottom:15px; border-radius:5px; }
        button {
            padding:10px;
            background:#2c7a7b;
            color:white;
            border:none;
            cursor:pointer;
        }
        button:hover { background:#205e5f; }
        img { max-width:100%; margin-top:10px; }
    </style>
</head>
<body>

<div class="container">
    <h1>Islamic Law & Justice Community</h1>

    <button onclick="goToCreate()">Create Post</button>

    <h2>Community Posts</h2>
    <div id="posts"></div>
</div>

<script>
function goToCreate() {
    window.location.href = "create.html";
}

function loadPosts() {
    let posts = JSON.parse(localStorage.getItem("posts")) || [];
    let postContainer = document.getElementById("posts");
    postContainer.innerHTML = "";

    posts.reverse().forEach(post => {
        let div = document.createElement("div");
        div.className = "post";
        div.innerHTML = "<h3>" + post.title + "</h3>" +
                        "<p>" + post.content + "</p>" +
                        (post.image ? "<img src='" + post.image + "'>" : "");
        postContainer.appendChild(div);
    });
}

loadPosts();
</script>

</body>
</html>