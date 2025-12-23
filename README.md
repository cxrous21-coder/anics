<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Question</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #ffe6f0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .main {
      background: white;
      padding: 30px;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }

    .btn button {
      padding: 10px 20px;
      margin: 10px;
      font-size: 16px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }

    #yesBtn {
      background-color: #ff4d88;
      color: white;
    }

    #noBtn {
      background-color: #ccc;
    }
  </style>
</head>
<body>

  <div class="main">
    <div class="con">
      <p id="txt">Pwede ba manligaw? 💖</p>

      <div class="btn">
        <button id="yesBtn">YES</button>
        <button id="noBtn">NO</button>
      </div>
    </div>
  </div>

  <script src="main.js"></script>
</body>
</html>
