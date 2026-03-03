Welcome to the Islamic-law-and-protest-community wiki!
<!DOCTYPE html>
<html>
<head>
    <title>Islamic Community Platform</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            padding: 20px;
        }
        h1 {
            text-align: center;
        }
        .post-form {
            background: white;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 5px;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin: 5px 0;
        }
        button {
            padding: 10px;
            background-color: #2c7a7b;
            color: white;
            border: none;
            cursor: pointer;
        }
        .post {
            background: white;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 5px;
        }
        img {
            max-width: 100%;
            margin-top: 10px;
        }
    </style>
</head>
<body>

<h1>Islamic Law & Justice Community</h1>

<div class="post-form">
    <h3>Create a Post</h3>
    <input type="text" id="title" placeholder="Post Title">
    <textarea id="content" rows="4" placeholder="Write your message here..."></textarea>
    <input type="text" id="image" placeholder="Image URL (optional)">
    <button onclick="addPost()">Post</button>
</div>

<div id="posts"></div>

<script>
    function addPost() {
        let title = document.getElementById("title").value;
        let content = document.getElementById("content").value;
        let image = document.getElementById("image").value;

        if (title === "" || content === "") {
            alert("Title and content are required.");
            return;
        }

        let postDiv = document.createElement("div");
        postDiv.className = "post";

        postDiv.innerHTML = "<h3>" + title + "</h3>" +
                            "<p>" + content + "</p>";

        if (image !== "") {
            postDiv.innerHTML += "<img src='" + image + "'>";
        }

        document.getElementById("posts").prepend(postDiv);

        document.getElementById("title").value = "";
        document.getElementById("content").value = "";
        document.getElementById("image").value = "";
    }
</script>

</body>
</html> (message) #unlimited  {articles and messages}] #[post messages]\unlimited /new page_# {message bar}~ can message\ read/(write) _ post\ message/chat _new page/