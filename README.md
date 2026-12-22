# -<html>
  <!-- ✏️ Αλλάζεις ό,τι θέλεις ανάμεσα στα tags. Τα χρώματα μπαίνουν με όνομα ή με # -->
  <title>Παγωτά Μπρρρ!</title>
  <body style="font-family:sans-serif; background-color:lavenderblush; color:purple">

    <!-- HEADER: λογότυπο και μενού -->
    <header style="background-color:mediumvioletred; color:white; border:8px solid mediumvioletred; text-align:center; font-size:20px">
      <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f366.svg" height="50px" id="start"/>
      <b><font color="white">Παγωτά Μπρρρ!</font></b> |
      <a href="#gevseis" style="color:white">Γεύσεις</a> |
      <a href="#times" style="color:white">Τιμές</a> |
      <a href="#erotiseis" style="color:white">Ερωτήσεις</a> |
      <a href="#ki-alla" style="color:white">Κι άλλα</a>
    </header>

    <!-- MAIN: οι κύριες πληροφορίες -->
    <main>
      <h1 style="text-align:center; font-size:50px; font-family:cursive; background-color:plum; color:purple; border:20px solid plum">Παγωτό και τον χειμώνα!<br/>
        <!-- ✏️ Το τοπίο: εικόνες στη σειρά, κάθε μία με άλλο width -->
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f353.svg" width="100px"/>
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f366.svg" width="130px"/>
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f36b.svg" width="90px"/>
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f368.svg" width="190px"/>
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f34c.svg" width="110px"/>
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f366.svg" width="130px"/>
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f352.svg" width="100px"/>
      </h1>
      <p style="text-align:center; font-size:20px"><i>Έχουμε γεύσεις που δεν τόλμησε κανείς άλλος.</i></p>
      <p style="text-align:center"><a href="#gevseis" style="background-color:indigo; color:white; border:12px solid indigo; font-size:20px">Δες τις γεύσεις</a></p>

      <h2 id="gevseis" style="font-size:40px; font-family:cursive; background-color:mediumvioletred; color:white; border:8px solid mediumvioletred">Οι γεύσεις μας</h2>
      <!-- Κάθε κελί έχει μια εικόνα, μια μικρή επικεφαλίδα και λίγα λόγια -->
      <table style="font-size:20px; text-align:center">
        <tr>
          <td style="background-color:white; color:purple; border:15px solid white">
            <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f353.svg" width="120px"/>
            <h3>Φράουλα</h3>
            Η κλασική. Δεν θύμωσε ποτέ κανείς.
          </td>
          <td style="background-color:pink; color:purple; border:15px solid pink">
            <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f9c0.svg" width="120px"/>
            <h3>Τυρί με μέλι</h3>
            Μην κάνεις γκριμάτσα. Δοκίμασε πρώτα.
          </td>
          <td style="background-color:white; color:purple; border:15px solid white">
            <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f36b.svg" width="120px"/>
            <h3>Τριπλή σοκολάτα</h3>
            Η τρίτη είναι κρυμμένη στον πάτο.
          </td>
        </tr>
      </table>

      <h2 id="times" style="font-size:40px; font-family:cursive; background-color:mediumvioletred; color:white; border:8px solid mediumvioletred">Τιμές</h2>
      <!-- tr = γραμμή, td = κελί. colspan: φαρδύ κελί. rowspan: ψηλό κελί (όσες οι γραμμές από κάτω) -->
      <table style="border-collapse:collapse; text-align:center; font-size:20px; background-color:white; color:purple">
        <tr style="border:2px solid plum">
          <td colspan="4" style="font-size:40px">Τιμοκατάλογος</td>
        </tr>
        <tr style="border:2px solid plum; background-color:mediumvioletred; color:white">
          <td rowspan="4" style="border:2px solid plum; background-color:white"><img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f366.svg" width="200px"/></td>
          <td style="border:2px solid plum"><b>Μέγεθος</b></td>
          <td style="border:2px solid plum"><b>Μπάλες</b></td>
          <td style="border:2px solid plum"><b>Τιμή</b></td>
        </tr>
        <tr style="border:2px solid plum">
          <td style="border:2px solid plum">Μικρό</td>
          <td style="border:2px solid plum">1</td>
          <td style="border:2px solid plum">2 €</td>
        </tr>
        <tr style="border:2px solid plum">
          <td style="border:2px solid plum">Μεγάλο</td>
          <td style="border:2px solid plum">3</td>
          <td style="border:2px solid plum">5 €</td>
        </tr>
        <tr style="border:2px solid plum">
          <td style="border:2px solid plum">Πύργος</td>
          <td style="border:2px solid plum">10</td>
          <td style="border:2px solid plum">12 € και θάρρος</td>
        </tr>
      </table>

      <h2 id="erotiseis" style="font-size:40px; font-family:cursive; background-color:mediumvioletred; color:white; border:8px solid mediumvioletred">Μας ρωτούν συχνά</h2>
      <p style="font-size:20px; background-color:white; color:purple; border:15px solid white">
        <b>Τι κάνω αν λιώνει;</b><br/>
        <i>Τρως πιο γρήγορα.</i>
      </p>
      <p style="font-size:20px; background-color:pink; color:purple; border:15px solid pink">
        <b>Έχετε παγωτό σκόρδο;</b><br/>
        <i>Είχαμε. Το ζήτησε μόνο ένας, και ήταν ο μάγειρας.</i>
      </p>

      <h2 id="ki-alla" style="font-size:40px; font-family:cursive; background-color:mediumvioletred; color:white; border:8px solid mediumvioletred">Θέλεις κι άλλα;</h2>
      <!-- Η εικόνα και τα λόγια είναι link σε άλλο site -->
      <p style="text-align:center; font-size:20px">
        <a href="https://el.wikipedia.org/wiki/Παγωτό"><img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f368.svg" width="120px"/></a><br/>
        <a href="https://el.wikipedia.org/wiki/Παγωτό" style="color:indigo">Το παγωτό στη Βικιπαίδεια</a>
      </p>
    </main>

    <!-- FOOTER: στοιχεία επικοινωνίας, όλα φανταστικά. Ποτέ δική σου διεύθυνση, τηλέφωνο, επώνυμο ή σχολείο -->
    <footer style="background-color:mediumvioletred; color:white; text-align:center; border:8px solid mediumvioletred">
      <h3>Επικοινωνία</h3>
      <p style="font-size:20px">
        Διεύθυνση: Πλανήτης Φαντασία 7<br/>
        Τηλέφωνο: 000-1234
      </p>
      <p style="font-size:20px">Στην πλατεία, εκεί που κολλάνε τα παπούτσια από τα σιρόπια.</p>
      <p style="font-size:20px">
        Εικόνες: Twemoji (CC BY 4.0)
      </p>
      <a href="#start" style="color:white; font-size:20px">
        <img src="https://cdn.jsdelivr.net/gh/jdecked/twemoji@15.1.0/assets/svg/1f366.svg" width="40px" style="opacity:0.5"/><br/>
        Πήγαινε πάνω
      </a>
    </footer>

  </body>
</html>
