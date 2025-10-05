<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <title>Logowanie z Paintem</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #eef;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding-top: 50px;
    }
    .login-box {
      background-color: white;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.2);
      text-align: center;
    }
    input, select {
      margin: 10px;
      padding: 10px;
      width: 200px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      padding: 10px 20px;
      margin: 5px;
      background-color: #4CAF50;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    #paintArea {
      display: none;
      margin-top: 30px;
      text-align: center;
    }
    canvas {
      border: 2px solid #333;
      background-color: white;
      cursor: crosshair;
    }
    .tools {
      margin-bottom: 10px;
    }
  </style>
</head>
<body>
  <div class="login-box" id="loginBox">
    <h2>Zaloguj się</h2>
    <input type="text" id="username" placeholder="Nazwa użytkownika"><br>
    <input type="password" id="password" placeholder="Hasło"><br>
    <button onclick="login()">Zaloguj</button>
    <div id="message"></div>
  </div>

  <div id="paintArea">
    <h2>😄 Witamy w Paint!</h2>
    <div class="tools">
      <label for="color">Kolor:</label>
      <select id="color">
        <option value="#000000">Czarny</option>
        <option value="#ff0000">Czerwony</option>
        <option value="#00ff00">Zielony</option>
        <option value="#0000ff">Niebieski</option>
        <option value="#ffff00">Żółty</option>
      </select>
      <button onclick="toggleEraser()">Gumka</button>
      <button onclick="clearCanvas()">Wyczyść</button>
      <button onclick="logout()">Wyloguj się</button>
    </div>
    <canvas id="canvas" width="600" height="400"></canvas>
  </div>

  <script>
    const accounts = {
      mikloszyn: "1234",
      kolaga123: "4321"
    };

    function login() {
      const user = document.getElementById("username").value;
      const pass = document.getElementById("password").value;
      const message = document.getElementById("message");

      if (accounts[user] === pass) {
        document.getElementById("loginBox").style.display = "none";
        document.getElementById("paintArea").style.display = "block";
      } else {
        message.innerHTML = "Nieprawidłowa nazwa lub hasło.";
      }
    }

    function logout() {
      document.getElementById("paintArea").style.display = "none";
      document.getElementById("loginBox").style.display = "block";
      document.getElementById("username").value = "";
      document.getElementById("password").value = "";
      document.getElementById("message").innerHTML = "";
      clearCanvas();
    }

    const canvas = document.getElementById("canvas");
    const ctx = canvas.getContext("2d");
    let painting = false;
    let eraser = false;

    canvas.addEventListener("mousedown", () => painting = true);
    canvas.addEventListener("mouseup", () => painting = false);
    canvas.addEventListener("mouseleave", () => painting = false);
    canvas.addEventListener("mousemove", draw);

    function draw(e) {
      if (!painting) return;
      const rect = canvas.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      ctx.fillStyle = eraser ? "#ffffff" : document.getElementById("color").value;
      ctx.beginPath();
      ctx.arc(x, y, 5, 0, Math.PI * 2);
      ctx.fill();
    }

    function toggleEraser() {
      eraser = !eraser;
    }

    function clearCanvas() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
    }
  </script>
</body>
</html>
