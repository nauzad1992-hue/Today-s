
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Today's Delivery – Essen bestellen</title>

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #101512;
      color: #fff;
    }

    header {
      padding: 22px 8%;
      background: #090e0b;
      border-bottom: 1px solid #263b30;
    }

    header h1 {
      color: #39d982;
      margin: 0;
    }

    .hero {
      text-align: center;
      padding: 65px 20px 40px;
    }

    .hero h2 { font-size: 38px; }

    .hero p { color: #b7c8be; }

    .search {
      margin: 25px auto;
      max-width: 550px;
      display: flex;
      gap: 10px;
    }

    input {
      flex: 1;
      min-width: 0;
      padding: 15px;
      border-radius: 8px;
      border: 1px solid #34483c;
      font-size: 16px;
    }

    button {
      background: #39d982;
      color: #07140c;
      border: 0;
      border-radius: 8px;
      padding: 14px 20px;
      font-weight: bold;
      cursor: pointer;
    }

    button:disabled {
      opacity: 0.6;
      cursor: wait;
    }

    .restaurants {
      max-width: 1000px;
      margin: auto;
      padding: 20px;
    }

    .restaurant {
      max-width: 460px;
      margin-bottom: 25px;
      overflow: hidden;
      background: #18221c;
      border: 1px solid #2b4033;
      border-radius: 14px;
    }

    .restaurant img {
      width: 100%;
      height: 220px;
      object-fit: cover;
      display: block;
    }

    .restaurant-content { padding: 20px; }

    .restaurant p { color: #b7c8be; }

    .restaurant button { width: 100%; }

    .speisekarte {
      padding: 10px 20px 20px;
    }

    .speisekarte h3 {
      color: #39d982;
      margin-top: 20px;
    }

    .speise {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 0;
      border-bottom: 1px solid #34483c;
    }

    .preis {
      color: #39d982;
      white-space: nowrap;
    }

    .info {
      text-align: center;
      padding: 40px 20px;
      color: #b7c8be;
    }

    footer {
      text-align: center;
      padding: 22px;
      color: #84958b;
      border-top: 1px solid #263b30;
    }

    @media (max-width: 600px) {
      .hero h2 { font-size: 30px; }
      .search { flex-direction: column; }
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
        <input id="suche" type="text"
          placeholder="Stadt oder Restaurant eingeben">
        <button onclick="restaurantSuchen()">Suchen</button>
      </div>
    </section>

    <section class="restaurants">
      <h2>Restaurants entdecken</h2>
      <div id="restaurantListe">Restaurants werden geladen ...</div>
    </section>

    <section class="info">
      <h3>Willkommen bei Today's Delivery</h3>
      <p>Bestelle direkt bei deinen Lieblingsrestaurants.</p>
    </section>
  </main>

  <footer>© 2026 Today's Delivery</footer>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

  <script>
    const SUPABASE_URL =
      'https://jixaweqwpftandbqtpxf.supabase.co';

    const SUPABASE_KEY =
      'sb_publishable_th-B1pPaF8_ppzeTIfAUqA_YqsbjJ4Z';

    const db = window.supabase.createClient(
      SUPABASE_URL,
      SUPABASE_KEY
    );

    const liste = document.getElementById('restaurantListe');

    async function restaurantsLaden() {
      const { data, error } = await db
        .from('restaurants')
        .select('id, name, adresse')
        .eq('aktiv', true);

      if (error) {
        console.error(error);
        liste.textContent =
          'Restaurants konnten nicht geladen werden.';
        return;
      }

      liste.innerHTML = '';

      if (!data || data.length === 0) {
        liste.textContent = 'Keine Restaurants gefunden.';
        return;
      }

      data.forEach(restaurant => {
        const karte = document.createElement('article');
        karte.className = 'restaurant';

        const bild = document.createElement('img');
        bild.src =
          'https://images.unsplash.com/photo-1529006557810-274b9b2fc783?w=900';
        bild.alt = 'Restaurant Essen';

        const inhalt = document.createElement('div');
        inhalt.className = 'restaurant-content';

        const name = document.createElement('h3');
        name.textContent = restaurant.name;

        const adresse = document.createElement('p');
        adresse.textContent = restaurant.adresse || '';

        const button = document.createElement('button');
        button.textContent = 'Restaurant ansehen';

        const speisekarte = document.createElement('div');
        speisekarte.className = 'speisekarte';

        button.addEventListener('click', async () => {
          if (speisekarte.childElementCount > 0) {
            speisekarte.replaceChildren();
            return;
          }

          button.disabled = true;
          button.textContent = 'Speisekarte wird geladen ...';

          const { data: artikel, error: menueFehler } = await db
            .from('speisekarten')
            .select('artikelname, preis, kategorie, beschreibung, preis_ab')
            .eq('restaurant_id', restaurant.id)
            .eq('verfuegbar', true)
            .order('kategorie')
            .order('artikelname');

          button.disabled = false;
          button.textContent = 'Speisekarte schließen';

          if (menueFehler) {
            console.error(menueFehler);
            speisekarte.textContent =
              'Die Speisekarte konnte nicht geladen werden.';
            return;
          }

          if (!artikel || artikel.length === 0) {
            speisekarte.textContent =
              'Keine Speiseartikel gefunden.';
            return;
          }

          let aktuelleKategorie = '';

          artikel.forEach(item => {
            const kategorie = item.kategorie || 'Weitere Gerichte';

            if (kategorie !== aktuelleKategorie) {
              const titel = document.createElement('h3');
              titel.textContent = kategorie;
              speisekarte.appendChild(titel);
              aktuelleKategorie = kategorie;
            }

            const zeile = document.createElement('div');
            zeile.className = 'speise';

            const artikelname = document.createElement('span');
            artikelname.textContent = item.artikelname;

            const preis = document.createElement('span');
            preis.className = 'preis';
            preis.textContent =
              (item.preis_ab ? 'ab ' : '') +
              Number(item.preis).toFixed(2).replace('.', ',') +
              ' €';

            zeile.appendChild(artikelname);
            zeile.appendChild(preis);
            speisekarte.appendChild(zeile);
          });
        });

        inhalt.appendChild(name);
        inhalt.appendChild(adresse);
        inhalt.appendChild(button);

        karte.appendChild(bild);
        karte.appendChild(inhalt);
        karte.appendChild(speisekarte);

        liste.appendChild(karte);
      });
    }

    function restaurantSuchen() {
      const suchtext = document
        .getElementById('suche')
        .value.toLowerCase().trim();

      document.querySelectorAll('.restaurant').forEach(karte => {
        karte.style.display =
          karte.textContent.toLowerCase().includes(suchtext)
            ? 'block'
            : 'none';
      });
    }

    restaurantsLaden();
  </script>
</body>
</html>
