<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>คณะสีฟ้า ไพลินดิว่ะะ</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #ffe6f0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 10px 20px rgba(0,0,0,0.15);
    }

    h1 {
      color: #4386eb;
    }

    img {
      width: 260px;
      margin: 20px 0;
    }

    button {
      padding: 10px 20px;
      font-size: 18px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      margin: 10px;
    }

    .yes-button {
      background: #1ea0eb;
      color: white;
    }

    .no-button {
      background: #bfc4d4;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>อยากเก็บขวดใส่คณะสีเรารึป่าวววว</h1>
    <img src="โลโก้คณะสี.jfif" alt="bear">
    <br>
    <button class="yes-button" onclick="handleYesClick()">เก็บบ</button>
    <button class="no-button" onclick="handleNoClick()">ไม่เก็บ</button>
  </div>

  <script>
    let messageIndex = 0;
    const messages = [
      "ไม่เก็บจริงหรออ",
      "คิดดีๆเส้",
      "เก็บเถอะน้าาา",
      "เพื่อคณะสีเราา",
      "พี่ไหว้แล้วน้องงงง"
    ];

    function handleNoClick() {
      const noButton = document.querySelector('.no-button');
      const yesButton = document.querySelector('.Yes-button');

      noButton.textContent = messages[messageIndex];
      messageIndex = (messageIndex + 1) % messages.length;

      const currentSize = parseFloat(
        window.getComputedStyle(yesButton).fontSize
      );
      yesButton.style.fontSize = (currentSize * 1.3) + "px";
    }

    function handleYesClick() {
      document.body.innerHTML = `
        <div style="
          display:flex;
          justify-content:center;
          align-items:center;
          height:100vh;
          font-family:Arial;
          background:#ffe6f0;
        ">
          <h1 style="color:#ff4d88;">
            น่ารักกที่สุดเลยช่วยกันเก็บเยอะๆๆน้าาา
          </h1>
        </div>
      `;
    }
  </script>

</body>
</html>
