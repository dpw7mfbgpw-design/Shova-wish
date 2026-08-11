#<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shova ke Wish</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #ff9a9e, #fecfef, #fec3a6);
      font-family: 'Arial', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      text-align: center;
    }
    .card {
      background: white;
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      animation: pop 1s ease;
    }
    h1 {
      color: #e91e63;
      font-size: 40px;
      margin-bottom: 10px;
    }
    p {
      color: #555;
      font-size: 20px;
    }
    .btn {
      margin-top: 20px;
      padding: 12px 25px;
      background: #e91e63;
      color: white;
      border: none;
      border-radius: 10px;
      font-size: 18px;
      cursor: pointer;
    }
    .btn:hover {
      background: #c2185b;
    }
    @keyframes pop {
      0% {transform: scale(0.5); opacity: 0;}
      100% {transform: scale(1); opacity: 1;}
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>🎉 শুভেচ্ছা শোভা 🎉</h1>
    <p>তোমার দিনটা অনেক সুন্দর হোক 💖<br>
    অনেক ভালোবাসা আর হাসি দিয়ে ভরে উঠুক তোমার জীবন 🥰</p>
    <button class="btn" onclick="alert('Shova, I miss you!')">আরেকটা সারপ্রাইজ</button>
  </div>
</body>
</html>