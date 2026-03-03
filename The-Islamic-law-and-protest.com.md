<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Islamic Law & Protest Community</title>
<style>
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    margin: 0;
    background: #eef2f3;
}

/* Container */
.container {
    max-width: 900px;
    margin: auto;
    padding: 20px;
}

/* Header */
.header {
    text-align: center;
    margin-bottom: 30px;
}
.header h1 {
    font-size: 32px;
    color: #2c7a7b;
    margin-bottom: 10px;
}
.header p {
    font-size: 16px;
    color: #555;
}

/* Buttons */
.green-btn {create baton}\functional[new page]
    display: inline-block;
    background-color: #28a745;
    color: white;
    padding: 14px 30px;
    font-size: 18px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
    margin-bottom: 20px;
}
.green-btn:hover {
    background-color: #218838;
    transform: scale(1.05);
}

.gray-btn {
    background-color: #6c757d;
    color: white;
    padding: 12px 20px;
    font-size: 16px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.2s ease;
}
.gray-btn:hover {
    background-color: #5a6268;
    transform: scale(1.03);
}

/* Inputs */
input, textarea {
    width: 100%;
    padding: 14px;
    margin: 8px 0;
    border-radius: 8px;
    border: 1px solid #ccc;
    font-size: 16px;
}

/* Post box */
.post {
    background: white;
    padding: 18px;
    margin-top: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    word-wrap: break-word;
}
.post h3 {
    color: #2c7a7b;
    margin-bottom: 8px;
}
.post p {
    font-size: 16px;
    color: #333;
}
.post img {
    max-width: 100%;
    margin-top: 10px;
    border-radius: 8px;
}
.post .date {
    font-size: 12px;
    color: gray;
    margin-top: 10px;
    text-align: right;
}

/* Pages visibility */
#welcomePage { display: block; }
#createPage { display: none; }

/* Scrollable posts */
#posts {
    max-height: 500px;
    overflow-y: auto;
    padding-right: 5px;
}
</style>
</head>
<body>

<div class="