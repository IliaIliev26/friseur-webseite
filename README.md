<div class="section" id="contact">
  <h2>Kontakt & Öffnungszeiten</h2>
  <p><strong>Adresse:</strong> Musterstraße 12, 54290 Trier</p>
  <p><strong>Telefon:</strong> 0651 123456</p>
  <p><strong>Öffnungszeiten:</strong></p>
  <ul>
    <li>Mo–Fr: 09:00 – 18:00 Uhr</li>
    <li>Sa: 10:00 – 15:00 Uhr</li>
  </ul>

  <!-- Terminbuchungsformular -->
  <h3>Termin buchen</h3>
  <form action="https://formspree.io/f/maypznze" method="POST">
    <label for="name">Ihr Name:</label><br>
    <input type="text" id="name" name="name" required><br><br>

    <label for="email">E-Mail:</label><br>
    <input type="email" id="email" name="_replyto" required><br><br>

    <label for="date">Wunschtermin:</label><br>
    <input type="date" id="date" name="date" required><br><br>

    <label for="service">Gewünschte Leistung:</label><br>
    <select id="service" name="service" required>
      <option>Herrenhaarschnitt</option>
      <option>Damenhaarschnitt</option>
      <option>Färben & Strähnen</option>
      <option>Bartpflege</option>
      <option>Waschen, Schneiden, Föhnen</option>
    </select><br><br>

    <label for="message">Nachricht / Wünsche:</label><br>
    <textarea id="message" name="message" rows="4"></textarea><br><br>

    <button class="btn" type="submit">Termin abschicken</button>
  </form>
</div>
