
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Today's Delivery</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #101714;
      color: white;
    }
    header {
      padding: 25px 8%;
      background: #080d0b;
      border-bottom: 1px solid #263b30;
    }
    header h1 { color: #35d07f; margin: 0; }
    .hero {
      text-align: center;
      padding: 90px 20px;
    }
    .hero h2 { font-size: 42px; margin-bottom: 15px; }
    .hero p { color: #b7c8be; font-size: 18px; }
    .search {
      margin: 30px auto;
      max-width: 500px;
      display: flex;
      gap: 10px;
    }
    input {
      flex: 1;
      padding: 15px;
      border-radius: 8px;
      border: 0;
      font-size: 16px;
    }
    button {
      background: #35d07f;
      color: #07140c;
      border: 0;
      border-radius: 8px;
      padding: 15px 22px;
      font-weight: bold;
      cursor: pointer;
    }
    .info {
      text-align: center;
      padding: 25px;
      color: #b7c8be;
    }
  </style>
</head>
<body>
  <header>
    <h1>Today's Delivery</h1>
  </header>

  <main>
    <section class="hero">
      <h2>Dein Essen. Deine Wahl.</h2>
      <p>Entdecke Restaurants in deiner Nähe.</p>
      <div class="search">
        <input type="text" placeholder="Deine Stadt oder Postleitzahl">
        <button onclick="alert('Die Restaurantsuche kommt bald!')">
          Suchen
        </button>
      </div>
    </section>

    <section class="info">
      <h3>Willkommen bei Today's Delivery</h3>
      <p>Bestelle direkt bei deinen Lieblingsrestaurants.</p>
    </section>
  </main>
</body>
</html>
