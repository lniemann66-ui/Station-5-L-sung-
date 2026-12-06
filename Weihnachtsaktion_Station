<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>NEOLAiA-Weihnachtsquiz – Vision und Mission</title>
  <style>
    :root {
      color-scheme: light;
      --nacht: #0d2620;
      --tanne: #173b31;
      --tanne-hell: #2b5a4a;
      --beere: #8b233e;
      --gold: #f6d386;
      --gold-dunkel: #b89b60;
      --papier: #fbf5e8;
      --schnee: #ffffff;
      --text: #232c28;
      --linie: #e2d5bc;
      --fokus: #1262aa;
      --lebkuchen: #c98a4b;
      --lebkuchen-dunkel: #8a5428;
    }

    * { box-sizing: border-box; }
    [hidden] { display: none !important; }

    body {
      margin: 0;
      background: var(--papier);
      color: var(--text);
      font: 1rem / 1.65 system-ui, sans-serif;
      overflow-x: hidden;
    }

    a { color: var(--tanne); }

    :focus-visible {
      outline: 3px solid var(--fokus);
      outline-offset: 4px;
    }

    h1, h2, h3, h4 {
      font-family: Georgia, serif;
      line-height: 1.15;
    }

    .nur-vorlesen {
      position: absolute;
      width: 1px;
      height: 1px;
      overflow: hidden;
      clip: rect(0 0 0 0);
    }

    .rahmen {
      width: min(70rem, calc(100% - 2rem));
      margin-inline: auto;
    }

    /* ---------- Willkommensfenster ---------- */
    .willkommen {
      width: min(40rem, calc(100% - 1.5rem));
      max-height: calc(100vh - 2rem);
      padding: 0;
      border: 3px solid var(--gold);
      border-radius: 1.4rem;
      background: linear-gradient(180deg, #fff8e6, #f6ecd2);
      color: var(--text);
      box-shadow: 0 1rem 3rem #000a;
      overflow: hidden;
    }

    .willkommen::backdrop {
      background: #0d2620cc;
      backdrop-filter: blur(3px);
    }

    .willkommen[open] {
      animation: fenster-auf 600ms cubic-bezier(.2, 1.4, .4, 1);
    }

    @keyframes fenster-auf {
      from { transform: scale(0.6) rotate(-4deg); opacity: 0; }
      to   { transform: scale(1) rotate(0); opacity: 1; }
    }

    .willkommen-kopf {
      padding: 1.2rem 1.4rem 0.8rem;
      background: linear-gradient(160deg, var(--nacht), var(--tanne));
      color: var(--papier);
      text-align: center;
    }

    .willkommen-kopf h2 {
      margin: 0.3rem 0 0;
      color: var(--gold);
      font-size: 1.7rem;
    }

    .willkommen-body {
      padding: 1.1rem 1.5rem 1.4rem;
      max-height: calc(100vh - 16rem);
      overflow-y: auto;
    }

    .willkommen-body ul { padding-left: 1.2rem; }
    .willkommen-body li + li { margin-top: 0.55rem; }

    .regel-titel {
      font-weight: 800;
      color: var(--beere);
    }

    .willkommen-knopf {
      display: block;
      width: 100%;
      margin-top: 1rem;
      font-size: 1.1rem;
    }

    /* ---------- Kopfbereich ---------- */
    .kopf {
      position: relative;
      overflow: hidden;
      padding: clamp(3.2rem, 8vw, 5rem) 0 5.5rem;
      background:
        radial-gradient(ellipse at top, #2b5a4a 0%, transparent 60%),
        linear-gradient(160deg, var(--nacht), var(--tanne));
      color: var(--papier);
      text-align: center;
    }

    .schnee, #sterne {
      position: absolute;
      inset: 0;
      pointer-events: none;
    }

    .flocke {
      position: absolute;
      top: -2rem;
      left: var(--x);
      width: var(--groesse);
      height: var(--groesse);
      border-radius: 50%;
      background: #ffffffcc;
      opacity: var(--deckkraft);
      animation: fallen var(--dauer) linear var(--verzoegerung) infinite;
    }

    @keyframes fallen {
      to { transform: translate3d(var(--seitlich), 110vh, 0); }
    }

    .funkelstern {
      position: absolute;
      color: var(--gold);
      font-size: var(--groesse);
      pointer-events: none;
      animation: funkeln var(--dauer) ease-in-out var(--verzoegerung) infinite;
    }

    @keyframes funkeln {
      0%, 100% { opacity: 0.2; transform: scale(0.7) rotate(0deg); }
      50%      { opacity: 1;   transform: scale(1.15) rotate(25deg); }
    }

    /* Sternschnuppe, zieht regelmäßig über den Kopf */
    .sternschnuppe {
      position: absolute;
      top: 8%;
      left: -12rem;
      width: 9rem;
      height: 2px;
      background: linear-gradient(90deg, transparent, #ffffff, var(--gold));
      border-radius: 2px;
      pointer-events: none;
      opacity: 0;
      animation: schnuppe 9s linear 2s infinite;
    }

    @keyframes schnuppe {
      0%   { opacity: 0; transform: translate(0, 0) rotate(18deg); }
      4%   { opacity: 1; }
      12%  { opacity: 0; transform: translate(130vw, 34vh) rotate(18deg); }
      100% { opacity: 0; transform: translate(130vw, 34vh) rotate(18deg); }
    }

    /* Lichterkette mit blinkenden Lampen */
    .lichterkette {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      display: flex;
      justify-content: space-around;
      margin: 0;
      padding: 0.6rem 1rem 0;
      list-style: none;
      z-index: 2;
    }

    .lichterkette::before {
      content: "";
      position: absolute;
      top: 0.2rem;
      left: 0;
      right: 0;
      height: 2px;
      background: #3a3a3a88;
    }

    .licht {
      position: relative;
      width: 0.85rem;
      height: 1.2rem;
      margin-top: 0.5rem;
      border-radius: 50% 50% 45% 45%;
      background: var(--farbe);
      box-shadow: 0 0 0.9rem var(--farbe);
      animation: blinken 1.8s ease-in-out var(--verzoegerung) infinite alternate;
    }

    @keyframes blinken {
      from { opacity: 0.3; filter: brightness(0.7); }
      to   { opacity: 1;   filter: brightness(1.25); }
    }

    /* Schaukelnde Christbaumkugeln */
    .kugeln {
      display: flex;
      justify-content: center;
      gap: 1.1rem;
      margin-top: 1.6rem;
    }

    .kugel {
      position: relative;
      width: 1.5rem;
      height: 1.5rem;
      margin-top: 0.7rem;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #ffffff, var(--farbe) 45%, #0005 100%);
      box-shadow: 0 0 0.8rem var(--farbe);
      transform-origin: top center;
      animation: schaukeln 3.2s ease-in-out var(--verzoegerung) infinite alternate;
    }

    .kugel::before {
      content: "";
      position: absolute;
      top: -0.7rem;
      left: 50%;
      width: 1px;
      height: 0.7rem;
      background: #ffffff88;
    }

    @keyframes schaukeln {
      from { transform: rotate(-9deg); }
      to   { transform: rotate(9deg); }
    }

    /* Adventskranz mit flackernden Kerzen */
    .kranz {
      display: block;
      width: min(13rem, 60%);
      height: auto;
      margin: 1.2rem auto 0;
    }

    .flamme {
      transform-origin: center bottom;
      animation: flackern 0.9s ease-in-out infinite alternate;
    }
    .flamme:nth-of-type(2) { animation-delay: -0.3s; }
    .flamme:nth-of-type(3) { animation-delay: -0.6s; }
    .flamme:nth-of-type(4) { animation-delay: -0.15s; }

    @keyframes flackern {
      from { transform: scale(0.85, 1.05); opacity: 0.85; }
      to   { transform: scale(1.1, 0.95); opacity: 1; }
    }

    /* Schneerand unten */
    .schneerand {
      position: absolute;
      left: 0;
      bottom: -1px;
      width: 100%;
      height: 3.2rem;
      pointer-events: none;
    }

    .kopf .rahmen { position: relative; z-index: 1; }

    .girlande {
      display: block;
      width: min(26rem, 92%);
      height: auto;
      margin: 0 auto -0.5rem;
    }

    .rubrik {
      margin: 0.8rem 0 0;
      color: var(--gold);
      font-size: 0.82rem;
      font-weight: 800;
      letter-spacing: 0.16em;
      text-transform: uppercase;
    }

    .kopf h1 {
      margin: 0.5rem 0 1rem;
      font-size: clamp(2.2rem, 6.5vw, 4.3rem);
      font-weight: 500;
      overflow-wrap: anywhere;
      background: linear-gradient(90deg, var(--gold), #ffffff, var(--gold), #ffffff);
      background-size: 300% 100%;
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      animation: glanz 6s linear infinite;
    }

    @keyframes glanz {
      from { background-position: 0% 50%; }
      to   { background-position: 300% 50%; }
    }

    .einladung {
      max-width: 40rem;
      margin: 0 auto;
      font-size: 1.08rem;
    }

    .knopf-hell {
      margin-top: 1.2rem;
      background: var(--gold);
      border-color: var(--gold);
      color: var(--nacht);
    }

    .knopf-hell:hover:not(:disabled) { background: #f0c567; }

    .zuckerstange {
      height: 0.6rem;
      background: repeating-linear-gradient(
        -45deg, var(--beere) 0 12px, var(--schnee) 12px 24px
      );
    }

    /* ---------- Weihnachtsmann im Schlitten ---------- */
    .schlitten {
      position: fixed;
      z-index: 10;
      top: 12%;
      left: 0;
      width: min(26rem, 60vw);
      pointer-events: none;
      opacity: 0;
      transform: translateX(calc(100vw + 40rem));
    }

    .schlitten.fahren {
      animation: schlittenfahrt 7s linear both;
    }

    @keyframes schlittenfahrt {
      0%   { opacity: 0; transform: translateX(calc(100vw + 40rem)) translateY(0); }
      5%   { opacity: 1; }
      50%  { transform: translateX(50vw) translateY(-2.5rem); }
      95%  { opacity: 1; }
      100% { opacity: 0; transform: translateX(-40rem) translateY(-5rem); }
    }

    .rentier-bein {
      transform-origin: top center;
      animation: hufe 0.5s ease-in-out infinite alternate;
    }
    .rentier-bein:nth-child(2) { animation-delay: 0.25s; }

    @keyframes hufe {
      from { transform: rotate(-12deg); }
      to   { transform: rotate(12deg); }
    }

    /* ---------- Konfetti, Glitzer, Lebkuchenregen ---------- */
    .konfetti {
      position: fixed;
      z-index: 20;
      width: 0.6rem;
      height: 0.9rem;
      border-radius: 2px;
      pointer-events: none;
      animation: konfetti-flug 1.5s ease-out forwards;
    }

    @keyframes konfetti-flug {
      from { transform: translate(0, 0) rotate(0deg); opacity: 1; }
      to   { transform: translate(var(--dx), var(--dy)) rotate(var(--drehung)); opacity: 0; }
    }

    .glitzer {
      position: fixed;
      z-index: 15;
      width: 0.5rem;
      height: 0.5rem;
      border-radius: 50%;
      background: var(--gold);
      box-shadow: 0 0 0.6rem var(--gold);
      pointer-events: none;
      animation: glitzer-weg 0.8s ease-out forwards;
    }

    @keyframes glitzer-weg {
      to { transform: translate(-50%, -50%) scale(0); opacity: 0; }
    }

    .mini-leb {
      position: fixed;
      top: -4rem;
      z-index: 15;
      width: 2.2rem;
      height: 2.9rem;
      left: var(--x);
      pointer-events: none;
      animation: leb-fall var(--dauer) linear var(--verzoegerung) forwards;
    }

    @keyframes leb-fall {
      from { transform: translateY(0) rotate(0deg); }
      to   { transform: translateY(110vh) rotate(var(--drehung)); }
    }

    /* ---------- Fortschritt ---------- */
    main { padding-block: 2.25rem 3.5rem; }

    .fortschrittsbox {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      padding: 1.1rem 1.4rem;
      border: 2px dashed var(--gold-dunkel);
      border-radius: 1.2rem;
      background: #fff8e6;
    }

    .fortschrittsbox p { margin: 0; font-weight: 700; }

    .leiste {
      flex: 1 1 14rem;
      height: 0.9rem;
      overflow: hidden;
      border-radius: 999px;
      background: #eadfc8;
    }

    .leiste span {
      display: block;
      width: var(--anteil, 0%);
      height: 100%;
      background: linear-gradient(90deg, var(--beere), #c9485f, var(--gold));
      transition: width 500ms ease;
    }

    /* ---------- Türchen ---------- */
    .tuerchen-gitter {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(100%, 19rem), 1fr));
      gap: 1.4rem;
      margin-block: 1.75rem 2.25rem;
    }

    .tuerchen {
      position: relative;
      border-radius: 1.1rem;
      background: var(--schnee);
      box-shadow: 0 0.35rem 1rem #2a1f1a1f;
      overflow: hidden;
    }

    .tuerchen[open] { box-shadow: 0 0.35rem 1.4rem #2a1f1a33; }

    .tuerchen summary {
      position: relative;
      display: block;
      cursor: pointer;
      list-style: none;
      border-radius: 1.1rem;
    }

    .tuerchen summary::-webkit-details-marker { display: none; }

    .tuer-vorn {
      position: relative;
      display: flex;
      flex-direction: column;
      min-height: 15rem;
      padding: 1.1rem 1.2rem 1.2rem;
      background: var(--tanne);
      color: var(--papier);
      overflow: hidden;
      transition: background 300ms ease, transform 300ms ease;
    }

    .tuerchen summary:hover .tuer-vorn { transform: translateY(-3px); }
    .tuerchen:nth-child(even) .tuer-vorn { background: var(--beere); }
    .tuerchen[open] .tuer-vorn { background: var(--tanne-hell); }

    .tuer-vorn::before {
      content: "";
      position: absolute;
      inset: 0.55rem;
      border: 2px solid #edcc8488;
      border-radius: 0.9rem;
      pointer-events: none;
    }

    .tuer-vorn::after {
      content: "";
      position: absolute;
      top: -0.6rem;
      left: -5%;
      width: 110%;
      height: 1.4rem;
      border-radius: 50% 50% 0 0;
      background: #ffffffe6;
      box-shadow: inset 0 -0.3rem 0 #ffffff;
      pointer-events: none;
    }

    .tuer-nummer {
      position: relative;
      font-family: Georgia, serif;
      font-size: 3.4rem;
      line-height: 1;
      color: var(--gold);
    }

    .tuer-stern {
      position: absolute;
      top: 0.9rem;
      right: 1rem;
      color: var(--gold);
      font-size: 1.6rem;
      transition: transform 400ms ease;
    }

    .tuerchen[open] .tuer-stern { transform: rotate(180deg) scale(1.2); }

    .tuer-ort {
      position: relative;
      margin: auto 0 0.2rem;
      color: var(--gold);
      font-size: 0.82rem;
      font-weight: 800;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .tuer-name {
      position: relative;
      margin: 0.2rem 0 0;
      font-size: 1.35rem;
      overflow-wrap: anywhere;
    }

    .tuer-hinweis {
      position: relative;
      margin: 0.8rem 0 0;
      font-size: 0.9rem;
      font-weight: 700;
    }

    .tuer-hinweis::after { content: " ✦"; color: var(--gold); }
    .tuerchen[open] .tuer-hinweis::after { content: " ✦ Zuklappen"; }

    .tuer-inhalt {
      padding: 1.15rem 1.3rem 1.35rem;
      border-top: 4px solid var(--gold);
      background: #fffdf6;
    }

    .tuer-inhalt p:last-child { margin-bottom: 0; }

    .ort-zusatz {
      margin: 0 0 0.6rem;
      color: var(--beere);
      font-weight: 800;
    }

    .tuer-entdeckung {
      margin-top: 0.9rem;
      padding: 0.7rem 0.9rem;
      border-radius: 0.7rem;
      background: #f6ecd2;
      font-size: 0.95rem;
    }

    .tuer-entdeckung strong { color: var(--tanne); }

    .uni-link {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      margin-top: 0.9rem;
      padding: 0.4rem 0.85rem;
      border: 2px solid var(--tanne);
      border-radius: 999px;
      color: var(--tanne);
      font-size: 0.92rem;
      font-weight: 750;
      text-decoration: none;
    }

    .uni-link:hover { background: var(--tanne); color: var(--gold); }

    /* ---------- NEOLAiA-Link ---------- */
    .netz-karte {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1.2rem;
      margin-bottom: 2.25rem;
      padding: clamp(1.1rem, 4vw, 1.8rem);
      border-radius: 1.2rem;
      background: linear-gradient(135deg, var(--tanne), var(--nacht));
      color: var(--papier);
      box-shadow: 0 0.35rem 1.2rem #2a1f1a33;
    }

    .netz-karte h2 {
      margin: 0 0 0.4rem;
      font-size: 1.6rem;
      color: var(--gold);
    }

    .netz-karte p { margin: 0; max-width: 36rem; }

    .link-knopf {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      min-height: 2.75rem;
      padding: 0.7rem 1.25rem;
      border-radius: 0.6rem;
      background: var(--gold);
      color: var(--nacht);
      font-weight: 800;
      text-decoration: none;
      white-space: nowrap;
    }

    .link-knopf:hover { background: #f0c567; }
    .link-knopf:focus-visible { outline-color: var(--gold); }

    /* ---------- Aufruf & Quiz ---------- */
    .aufruf {
      padding: clamp(1.25rem, 4vw, 2.25rem);
      border: 2px solid var(--gold-dunkel);
      border-radius: 1.2rem;
      background: linear-gradient(180deg, #fff8e6, #f6ecd2);
      text-align: center;
    }

    .aufruf h2, .auswertung h2, #quiz-titel { margin: 0 0 0.6rem; }
    .aufruf p { margin: 0.4rem auto; max-width: 42rem; }

    button {
      min-height: 2.75rem;
      padding: 0.65rem 1.2rem;
      border: 2px solid var(--beere);
      border-radius: 0.6rem;
      background: var(--beere);
      color: var(--schnee);
      font: inherit;
      font-weight: 750;
      cursor: pointer;
    }

    button:hover:not(:disabled) { background: #68182d; }

    button:disabled {
      border-color: #b9a88e;
      background: #d8cbb2;
      color: #5d5244;
      cursor: not-allowed;
    }

    .sekundaer {
      background: var(--schnee);
      color: var(--beere);
    }

    .sekundaer:hover:not(:disabled) { background: #fcebf0; }

    .hinweis-klein {
      font-size: 0.92rem;
      color: #5d5244;
    }

    #quiz { max-width: 50rem; margin-inline: auto; }

    .fortschritt { margin: 1rem 0; font-weight: 750; }

    fieldset {
      min-inline-size: 0;
      margin: 0 0 1rem;
      padding: 0.7rem 1rem 1rem;
      border: 1px solid var(--linie);
      border-radius: 0.85rem;
      background: var(--schnee);
    }

    legend {
      max-inline-size: 100%;
      padding-inline: 0.45rem;
      color: var(--tanne);
      font-weight: 800;
    }

    .antwort {
      display: flex;
      align-items: baseline;
      gap: 0.6rem;
      padding: 0.45rem 0.35rem;
      border-radius: 0.4rem;
      cursor: pointer;
    }

    .antwort:hover { background: #f4eddd; }
    .antwort input { flex-shrink: 0; accent-color: var(--beere); }

    .aktionen {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .auswertung {
      margin-top: 1.5rem;
      padding: clamp(1rem, 4vw, 2rem);
      border: 2px solid var(--gold-dunkel);
      border-radius: 1.2rem;
      background: #fff8e6;
    }

    .auswertung li + li { margin-top: 0.75rem; }
    .richtig { color: var(--tanne); }
    .falsch { color: var(--beere); }

    .ergebnis-sterne {
      color: var(--gold-dunkel);
      font-size: 1.8rem;
      letter-spacing: 0.3rem;
    }

    /* ---------- Geheimes Symbol ---------- */
    .lebkuchen-buehne {
      margin-top: 2rem;
      padding: clamp(1.25rem, 4vw, 2rem);
      border-radius: 1.2rem;
      background:
        radial-gradient(circle at 50% 30%, #fff3cf 0%, transparent 60%),
        linear-gradient(160deg, #fff8e6, #f1dfb8);
      border: 2px solid var(--lebkuchen-dunkel);
      text-align: center;
    }

    .lebkuchen-buehne h3 {
      margin: 0 0 0.5rem;
      color: var(--beere);
      font-size: 1.5rem;
    }

    .lebkuchen-figur {
      display: block;
      width: 9rem;
      height: auto;
      margin: 0.5rem auto;
      filter: drop-shadow(0 0.4rem 0.6rem #5a330e55);
      animation: huepfen 2.4s ease-in-out infinite;
    }

    @keyframes huepfen {
      0%, 100% { transform: translateY(0) rotate(-3deg); }
      50%      { transform: translateY(-0.7rem) rotate(3deg); }
    }

    .lebkuchen-buehne p { max-width: 40rem; margin: 0.5rem auto; }

    .lebkuchen-merke {
      display: inline-block;
      margin-top: 0.4rem;
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      background: var(--tanne);
      color: var(--gold);
      font-weight: 800;
    }

    .einloesung {
      margin-top: 0.8rem;
      padding: 0.8rem 1rem;
      border-radius: 0.8rem;
      background: var(--tanne);
      color: var(--papier);
    }

    .einloesung strong { color: var(--gold); }

    .einloesung a {
      color: var(--gold);
      font-weight: 750;
      overflow-wrap: anywhere;
    }

    /* ---------- Nächste Stationen ---------- */
    .naechste-station {
      margin-top: 2rem;
      padding-top: 1.5rem;
      border-top: 2px dashed var(--gold-dunkel);
    }

    .naechste-station h3 {
      margin: 0 0 0.4rem;
      color: var(--tanne);
      font-size: 1.45rem;
    }

    .weg-gitter {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
      gap: 1rem;
      margin-top: 1rem;
    }

    .weg {
      padding: 1.1rem 1.2rem;
      border-radius: 1rem;
      background: var(--tanne);
      color: var(--papier);
      box-shadow: 0 0.3rem 0.9rem #2a1f1a26;
    }

    .weg:nth-child(2) { background: var(--beere); }

    .weg h4 {
      margin: 0 0 0.4rem;
      color: var(--gold);
      font-size: 1.2rem;
    }

    .weg p { margin: 0; }

    .weg .qr-hinweis {
      margin-top: 0.6rem;
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--gold);
    }

    footer {
      padding-block: 1.3rem;
      border-top: 0.25rem solid var(--gold);
      background: var(--nacht);
      color: var(--papier);
      font-size: 0.92rem;
    }

    footer p { margin: 0.2rem 0; }
    footer a { color: var(--gold); }

    @media (prefers-reduced-motion: reduce) {
      .flocke, .schlitten, .rentier-bein, .sternschnuppe,
      .funkelstern, .konfetti, .licht, .glitzer, .mini-leb,
      .lebkuchen-figur, .kugel, .flamme {
        display: none;
        animation: none;
      }
      .willkommen[open] { animation: none; }
      .kopf h1 { animation: none; }
      .tuer-stern, .leiste span, .tuer-vorn { transition: none; }
    }
  </style>
</head>
<body>
  <!-- Gemeinsame Vorlage für das Lebkuchenmännchen -->
  <svg width="0" height="0" style="position:absolute" aria-hidden="true" focusable="false">
    <symbol id="lebkuchen" viewBox="0 0 120 160">
      <g fill="#c98a4b" stroke="#8a5428" stroke-width="3" stroke-linejoin="round">
        <path d="M60 6 C74 6 80 16 80 26 C80 36 72 42 60 42 C48 42 40 36 40 26 C40 16 46 6 60 6 Z"/>
        <path d="M40 48 Q18 60 16 86 Q16 96 26 94 Q34 92 36 80 Q40 68 50 64 Z"/>
        <path d="M80 48 Q102 60 104 86 Q104 96 94 94 Q86 92 84 80 Q80 68 70 64 Z"/>
        <path d="M46 84 Q60 92 74 84 L80 146 Q80 154 70 154 Q64 154 62 146 L60 118 L58 146 Q56 154 50 154 Q40 154 40 146 Z"/>
      </g>
      <g fill="#fffaf0">
        <circle cx="60" cy="74" r="3.5"/>
        <circle cx="60" cy="92" r="3.5"/>
        <circle cx="60" cy="108" r="3.5"/>
        <circle cx="31" cy="90" r="2.5"/>
        <circle cx="89" cy="90" r="2.5"/>
      </g>
      <path d="M44 33 Q60 40 76 33" fill="none" stroke="#fffaf0" stroke-width="3.5" stroke-linecap="round"/>
      <circle cx="51" cy="22" r="3.2" fill="#3b2415"/>
      <circle cx="69" cy="22" r="3.2" fill="#3b2415"/>
      <path d="M52 30 Q60 37 68 30" fill="none" stroke="#fffaf0" stroke-width="2.6" stroke-linecap="round"/>
      <path d="M48 8 Q60 -2 72 8 L72 12 L48 12 Z" fill="#c81e3a" stroke="#7a1528" stroke-width="2"/>
      <circle cx="60" cy="8" r="3" fill="#fffaf0"/>
    </symbol>
  </svg>

  <!-- Weihnachtsmann im Schlitten: läuft einmal beim Öffnen von rechts nach links durchs Bild -->
  <div class="schlitten" id="schlitten" aria-hidden="true">
    <svg viewBox="0 0 320 150" width="100%">
      <g fill="#7a4a2b">
        <ellipse cx="60" cy="72" rx="20" ry="11"/>
        <ellipse cx="90" cy="68" rx="20" ry="11"/>
        <circle cx="40" cy="58" r="8"/>
        <path d="M30 40 l-6 -12 M30 40 l4 -12" stroke="#7a4a2b" stroke-width="2.2" fill="none"/>
      </g>
      <g fill="#7a4a2b">
        <rect class="rentier-bein" x="48" y="78" width="3" height="16"/>
        <rect class="rentier-bein" x="60" y="78" width="3" height="16"/>
        <rect class="rentier-bein" x="78" y="76" width="3" height="16"/>
        <rect class="rentier-bein" x="90" y="76" width="3" height="16"/>
      </g>
      <circle cx="37" cy="56" r="2.2" fill="#c81e3a"/>
      <path d="M120 80 Q150 100 210 98 L230 60 L250 60 Q248 96 232 110 L120 110 Z" fill="#b1243f"/>
      <path d="M116 118 Q180 132 250 118" fill="none" stroke="#f6d386" stroke-width="5" stroke-linecap="round"/>
      <rect x="150" y="60" width="26" height="20" fill="#f6d386" rx="3"/>
      <circle cx="170" cy="40" r="15" fill="#f5c9a2"/>
      <path d="M154 36 Q170 6 186 36 Z" fill="#c81e3a"/>
      <circle cx="170" cy="8" r="5" fill="#fffaf0"/>
      <path d="M155 42 Q170 58 185 42 Q186 50 170 52 Q154 50 155 42 Z" fill="#fffaf0"/>
      <rect x="150" y="54" width="40" height="30" rx="10" fill="#c81e3a"/>
      <path d="M212 78 Q230 60 244 78 L246 96 L210 96 Z" fill="#8b233e"/>
      <path d="M220 66 L236 66" stroke="#f6d386" stroke-width="3"/>
    </svg>
  </div>

  <!-- Willkommensfenster mit den Regeln -->
  <dialog class="willkommen" id="willkommen" aria-labelledby="willkommen-titel">
    <div class="willkommen-kopf">
      <h2 id="willkommen-titel">Willkommen beim NEOLAiA Quiz 🎁</h2>
    </div>
    <div class="willkommen-body">
      <p>
        Willkommen beim NEOLAiA Quiz der Students Advisory Group der Uni Bielefeld.
        Schön, dass du dabei bist!
      </p>
      <p class="regel-titel">So funktioniert das Quiz:</p>
      <ul>
        <li>
          Das Quiz führt dich zu den <strong>drei Stationen</strong>, die auf dem Campus der Universität Bielefeld verteilt sind.
        </li>
        <li>
          <strong>Station 1:</strong> Visionen und Mission von NEOLAiA findest du an der Pinnwand vor der Mensa.
        </li>
        <li>
          <strong>Station 2:</strong> Alle NEOLAiA-Angebote für Studis findest du an der Pinnwand vor dem Haupteingang.
        </li>
        <li>
          <strong>Station 3:</strong> An der Pinnwand am Westend, in der Nähe vom Schwimmbad, stellen sich die Partneruniversitäten vor.
        </li>
        <li>
          Öffne alle Türchen und beantworte das Quiz. Danach erhältst du ein <strong>geheimes Symbol</strong>. Merke es dir gut.
        </li>
        <li>
          Schicke abschließend eine E-Mail an <strong>neolaia-students@uni-bielefeld.de</strong> und nenne darin dein geheimes Symbol. Dann wartet eine kleine Weihnachtsüberraschung auf dich.
        </li>
      </ul>
      <button type="button" class="knopf-hell willkommen-knopf" id="willkommen-start">
        Los geht’s, Weihnachtsquiz starten
      </button>
    </div>
  </dialog>

  <header class="kopf">
    <div class="schnee" id="schnee" aria-hidden="true"></div>
    <div id="sterne" aria-hidden="true"></div>
    <div class="sternschnuppe" aria-hidden="true"></div>
    <ol class="lichterkette" aria-hidden="true" id="lichter"></ol>

    <div class="rahmen">
      <svg class="girlande" viewBox="0 0 440 78" aria-hidden="true" focusable="false">
        <path d="M3 7 Q220 89 437 7" fill="none" stroke="#c8ab68" stroke-width="1.5"/>
        <g fill="#f6d386">
          <circle cx="55" cy="24" r="4"/>
          <circle cx="136" cy="39" r="4"/>
          <circle cx="220" cy="48" r="5"/>
          <circle cx="304" cy="39" r="4"/>
          <circle cx="385" cy="24" r="4"/>
        </g>
        <g fill="#e9a3ad">
          <circle cx="94" cy="33" r="3"/>
          <circle cx="177" cy="45" r="3"/>
          <circle cx="263" cy="45" r="3"/>
          <circle cx="346" cy="33" r="3"/>
        </g>
      </svg>

      <div class="kugeln" aria-hidden="true">
        <span class="kugel" style="--farbe:#c81e3a; --verzoegerung:-0.4s"></span>
        <span class="kugel" style="--farbe:#f6d386; --verzoegerung:-1.2s"></span>
        <span class="kugel" style="--farbe:#6ec6ff; --verzoegerung:-0.8s"></span>
        <span class="kugel" style="--farbe:#7bd389; --verzoegerung:-2s"></span>
        <span class="kugel" style="--farbe:#e9a3ad; --verzoegerung:-1.6s"></span>
        <span class="kugel" style="--farbe:#f6d386; --verzoegerung:-0.2s"></span>
        <span class="kugel" style="--farbe:#c81e3a; --verzoegerung:-1.0s"></span>
      </div>

      <p class="rubrik">NEOLAiA · Weihnachtsquiz · Station 1 von 3</p>
      <h1>Eine Allianz mit Visionen</h1>
      <p class="einladung">
        Sechs Türchen erzählen, wohin NEOLAiA bis 2030 will und wie die Allianz
        dorthin kommt. Öffne alle Türchen. Danach wartet das Quiz und am Ende
        dein geheimes Symbol.
      </p>

      <svg class="kranz" viewBox="0 0 200 110" role="img" aria-label="Adventskranz mit vier Kerzen">
        <ellipse cx="100" cy="70" rx="80" ry="36" fill="none" stroke="#2f6b3d" stroke-width="18"/>
        <ellipse cx="100" cy="70" rx="80" ry="36" fill="none" stroke="#7bd389" stroke-width="2" stroke-dasharray="4 10"/>
        <g fill="#f6d386">
          <rect x="56" y="18" width="8" height="22" rx="2" fill="#fffaf0"/>
          <rect x="84" y="18" width="8" height="22" rx="2" fill="#fffaf0"/>
          <rect x="112" y="18" width="8" height="22" rx="2" fill="#fffaf0"/>
          <rect x="136" y="18" width="8" height="22" rx="2" fill="#fffaf0"/>
        </g>
        <ellipse class="flamme" cx="60" cy="13" rx="4" ry="7" fill="#f6a23a"/>
        <ellipse class="flamme" cx="88" cy="13" rx="4" ry="7" fill="#f6a23a"/>
        <ellipse class="flamme" cx="116" cy="13" rx="4" ry="7" fill="#f6a23a"/>
        <ellipse class="flamme" cx="140" cy="13" rx="4" ry="7" fill="#f6a23a"/>
        <circle cx="46" cy="66" r="5" fill="#c81e3a"/>
        <circle cx="154" cy="66" r="5" fill="#c81e3a"/>
        <circle cx="100" cy="100" r="5" fill="#c81e3a"/>
      </svg>

      <button type="button" class="knopf-hell" id="schlitten-knopf">Schlitten noch einmal starten</button>
    </div>

    <svg class="schneerand" viewBox="0 0 1440 60" preserveAspectRatio="none" aria-hidden="true" focusable="false">
      <path d="M0 40 Q180 10 360 35 T720 30 T1080 35 T1440 25 V60 H0Z" fill="#fbf5e8"/>
    </svg>
  </header>
  <div class="zuckerstange" aria-hidden="true"></div>

  <main class="rahmen">
    <section id="reise" aria-labelledby="reise-titel">
      <h2 id="reise-titel" tabindex="-1" class="nur-vorlesen">Teil 1 · Vision und Ziele</h2>

      <div class="fortschrittsbox">
        <p id="zaehler">Du hast 0 von 6 Türchen geöffnet.</p>
        <div class="leiste" aria-hidden="true"><span id="leiste"></span></div>
      </div>

      <div class="tuerchen-gitter" id="tuerchen-gitter"></div>

      <section class="netz-karte" aria-labelledby="netz-titel">
        <div>
          <h2 id="netz-titel">Die ganze Allianz auf der Website</h2>
          <p>
            Auf der NEOLAiA-Website findest du Vision, Mission und alle
            Mitgliedsinstitutionen. Dort kannst du weiterstöbern.
          </p>
        </div>
        <a class="link-knopf"
           href="https://neolaiacampus.eu/vision-and-mission/"
           target="_blank"
           rel="noopener noreferrer">
          Zur NEOLAiA-Website <span aria-hidden="true">↗</span>
          <span class="nur-vorlesen">(öffnet in einem neuen Tab)</span>
        </a>
      </section>

      <div class="aufruf">
        <h2>Bereit für das Weihnachtsquiz?</h2>
        <p>Sechs Fragen, jeweils eine richtige Antwort. Pro Treffer gibt es einen Stern.</p>
        <p class="hinweis-klein" id="freischalt-hinweis">
          Öffne zuerst alle sechs Türchen. Dann wird das Quiz freigeschaltet.
        </p>
        <button id="start" type="button" hidden disabled>Quiz wird freigeschaltet …</button>
        <noscript>
          <p>Für die Türchen und das Quiz muss JavaScript aktiviert sein.</p>
        </noscript>
      </div>
    </section>

    <section id="quiz" aria-labelledby="quiz-titel" hidden>
      <h2 id="quiz-titel" tabindex="-1">Teil 2 · Das Weihnachtsquiz</h2>
      <p>
        Wähle bei jeder Frage eine Antwort. Du kannst jederzeit zu den
        Türchen zurückkehren, ohne deine Antworten zu verlieren.
      </p>
      <p class="fortschritt" id="fortschritt">0 von 6 Fragen beantwortet</p>

      <form id="quiz-formular">
        <div id="fragen"></div>
        <div class="aktionen">
          <button type="submit">Quiz auswerten</button>
          <button class="sekundaer" id="zurueck" type="button">Zurück zu den Türchen</button>
        </div>
      </form>

      <section class="auswertung" id="auswertung" aria-labelledby="ergebnis-titel" hidden>
        <h2 id="ergebnis-titel" tabindex="-1"></h2>
        <p class="ergebnis-sterne" id="ergebnis-sterne" aria-hidden="true"></p>
        <p id="ergebnis-text"></p>
        <ol id="loesungen"></ol>
        <button class="sekundaer" id="neustart" type="button">Quiz neu beginnen</button>

        <section class="lebkuchen-buehne" aria-labelledby="leb-titel">
          <h3 id="leb-titel">Dein geheimes Symbol 🎄</h3>
          <svg class="lebkuchen-figur" viewBox="0 0 120 160" role="img" aria-label="Lebkuchenmännchen als geheimes Symbol">
            <use href="#lebkuchen"/>
          </svg>
          <p>
            Merke dir dieses Lebkuchenmännchen gut. Es ist dein geheimes Symbol
            für Station 1.
          </p>
          <span class="lebkuchen-merke">🍪 Symbol gesichert</span>
          <div class="einloesung">
            <strong>Einlösen:</strong> Schicke abschließend eine E-Mail an
            <a href="mailto:neolaia-students@uni-bielefeld.de?subject=Mein%20geheimes%20Symbol">neolaia-students@uni-bielefeld.de</a>
            und nenne darin dein geheimes Symbol. Dann wartet deine kleine
            Weihnachtsüberraschung auf dich.
          </div>
        </section>

        <section class="naechste-station" aria-labelledby="station-titel">
          <h3 id="station-titel">Die Reise geht weiter ✦</h3>
          <p>
            Dies ist eine Station einer mehrteiligen Weihnachtsreihe. Die
            verbleibenden Stationen 2 und 3 findest du hier:
          </p>
          <div class="weg-gitter">
            <article class="weg">
              <h4>Station 2: Pinnwand vor dem Haupteingang</h4>
              <p>
                Hier findest du einen QR-Code. Dahinter erfährst du alles über
                die NEOLAiA-Angebote für Studierende.
              </p>
              <p class="qr-hinweis">📌 QR-Code: Angebote für Studierende</p>
            </article>
            <article class="weg">
              <h4>Station 3: Pinnwand am Westend</h4>
              <p>
                Hier findest du einen QR-Code. Dahinter stellen sich die
                Partneruniversitäten vor.
              </p>
              <p class="qr-hinweis">📌 QR-Code: Partneruniversitäten</p>
            </article>
          </div>
        </section>
      </section>
    </section>
  </main>

  <footer>
    <div class="rahmen">
      <p>Frohe Weihnachten und viel Freude beim Entdecken der NEOLAiA-Allianz!</p>
      <p>
        Grundlage dieser Station: Vision und Mission der
        <a href="https://neolaiacampus.eu/vision-and-mission/" target="_blank" rel="noopener noreferrer">NEOLAiA-Allianz</a>.
      </p>
    </div>
  </footer>

  <script>
    // ---------- Inhalte der Türchen (Zusammenfassung des PDF) ----------
    const tuerDaten = [
      {
        ort: "Vision bis 2030",
        name: "Eine starke europäische Universität",
        zusatz: "Das Zukunftsbild der Allianz",
        absaetze: [
          "Bis 2030 sieht sich NEOLAiA als starke, eng verknüpfte europäische Universität, die für europäische Werte und hochwertige Bildung für alle Mitgliedsregionen steht.",
          "Die Allianz will eine offene, inklusive Umgebung sein, in der Gemeinschaften gemeinsam globale Herausforderungen angehen, etwa bei der globalen Gesundheit."
        ],
        entdeckung: "Digitalisierung und persönlicher Kontakt sollen hier zusammengehen."
      },
      {
        ort: "Mission · Ziel 1",
        name: "Regionale Vernetzung",
        zusatz: "Mobilität gegen Populismus",
        absaetze: [
          "Ziel 1 setzt auf Internationalisierung und akademischen Austausch, um einer weltoffenen Haltung gegen nationalistische und populistische Spannungen den Weg zu bereiten.",
          "Dafür entstehen neue Mobilitäts- und Multikulturprogramme, die über klassische Austauschprogramme hinausgehen."
        ],
        entdeckung: "Austausch soll nicht nur einzelne Personen erreichen, sondern ganze Regionen verbinden."
      },
      {
        ort: "Mission · Ziel 2",
        name: "Inklusion und Interkulturalität",
        zusatz: "Gleiche Chancen für alle",
        absaetze: [
          "Ziel 2 will Barrieren für unterrepräsentierte Gruppen abbauen. Dafür sollen gemeinsame Standards für Diversität und Inklusion (D&amp;I) sowie für plurilinguale Bildung entstehen.",
          "Auch Weiterbildung, Zertifizierung und offene Veranstaltungen sind vorgesehen, damit die Vielfalt in den Regionen als Gewinn sichtbar wird."
        ],
        entdeckung: "Vielfalt wird hier als Beitrag zur wirtschaftlichen und sozialen Entwicklung verstanden."
      },
      {
        ort: "Mission · Ziel 3",
        name: "Forschung mit regionaler Wirkung",
        zusatz: "Wissen, das in der Region ankommt",
        absaetze: [
          "Ziel 3 verbindet vorhandene regionale Stärken mit Wissenstransfer und offener Wissenschaft. Forschung soll echte Wirkung in der Regionalentwicklung entfalten.",
          "Gemessen werden soll die Zahl qualitativ hochwertiger, begutachteter Publikationen, die Vielfalt konkreter Lösungen in der Region und die Fähigkeit zum Wissenstransfer in die Gesellschaft."
        ],
        entdeckung: "Forschung soll nicht im Labor bleiben, sondern der Region dienen."
      },
      {
        ort: "Mission · Ziel 4",
        name: "Ideen werden Unternehmen",
        zusatz: "Gründergeist abseits der Metropolen",
        absaetze: [
          "Ziel 4 stärkt unternehmerische Ausbildung, Produktideen, Gründungsunterstützung und Inkubation. Universitäten verbinden dabei Lehre, Forschung und wirtschaftliche Entwicklung.",
          "Neue Bildungsinfrastrukturen sollen Ideen bis in die Produktion bringen, vor allem in Regionen abseits der großen Städte."
        ],
        entdeckung: "Aus einer Idee in einem Seminarraum kann ein Start-up in der eigenen Region werden."
      },
      {
        ort: "Mission · Ziel 5",
        name: "Ein europäischer Lernraum",
        zusatz: "Gemeinsam studieren über Grenzen",
        absaetze: [
          "Ziel 5 erweitert gemeinsame Lehr- und Lernprogramme, um gemeinsame Herausforderungen anzugehen. Dafür sind einheitliche Standards in Lehre und Lernen vorgesehen.",
          "Die Zahl der Doppel- und Mehrfachstudiengänge soll steigen, im Sinne eines „europäischen Lernraums“, der regionale und vielfältige Sichtweisen einbezieht."
        ],
        entdeckung: "Ein Studium kann hier gleich mehrere Länder und Perspektiven verbinden."
      }
    ];

    // ---------- Quizfragen ----------
    const quizDaten = [
      {
        frage: "Was beschreibt die Vision der Allianz für das Jahr 2030?",
        optionen: [
          "Eine starke, eng verknüpfte europäische Universität mit hoher Bildungsqualität",
          "Eine Hochschule, die nur noch Onlinekurse anbietet",
          "Einen Verbund ohne gemeinsame Werte"
        ],
        richtig: 0,
        erklaerung: "Die Vision beschreibt eine stark integrierte europäische Universität, die europäische Werte und hochwertige Bildung für alle Mitgliedsregionen verkörpert."
      },
      {
        frage: "Womit will Ziel 1 dem Populismus begegnen?",
        optionen: [
          "Mit strengeren Zugangsregeln für Austauschprogramme",
          "Mit Innovation in der akademischen Mobilität",
          "Mit der Abschaffung internationaler Kooperationen"
        ],
        richtig: 1,
        erklaerung: "Ziel 1 setzt auf Innovation in der akademischen Mobilität und auf eine weltoffene Haltung gegen nationalistische Spannungen."
      },
      {
        frage: "Was soll nach Ziel 2 Teilnahmebarrieren abbauen?",
        optionen: [
          "Gemeinsame Standards für Inklusion und Interkulturalität",
          "Höhere Studiengebühren für alle Studierenden",
          "Zusätzliche Pflichtprüfungen am Anfang des Studiums"
        ],
        richtig: 0,
        erklaerung: "Ziel 2 will mit gemeinsamen Standards gegen Barrieren für unterrepräsentierte Gruppen vorgehen."
      },
      {
        frage: "Welche Wirkung soll Forschung nach Ziel 3 in der Region haben?",
        optionen: [
          "Sie soll in der Regionalentwicklung konkrete Lösungen und Wissenstransfer hervorbringen",
          "Sie soll künftig ausschließlich in Großstädten stattfinden",
          "Sie soll ohne Veröffentlichungen auskommen"
        ],
        richtig: 0,
        erklaerung: "Ziel 3 will die Forschung mit realer Wirkung in der Regionalentwicklung stärken und offene Wissenschaft fördern."
      },
      {
        frage: "Was gehört zu Ziel 4?",
        optionen: [
          "Gründungsunterstützung und Inkubation, auch in nicht-metropolitanen Regionen",
          "Die Schließung von Standorten in ländlichen Gebieten",
          "Ausschließlich Sprachkurse ohne fachlichen Bezug"
        ],
        richtig: 0,
        erklaerung: "Ziel 4 stärkt unternehmerische Ausbildung, Produktideen, Start-up-Unterstützung und Inkubation, besonders in Regionen abseits der Metropolen."
      },
      {
        frage: "Was meint der „europäische Lernraum“ in Ziel 5?",
        optionen: [
          "Gemeinsame Lehrprogramme mit Doppel- und Mehrfachabschlüssen über Grenzen hinweg",
          "Ein Verbot von Studienaufenthalten im Ausland",
          "Einheitliche Abschlüsse ohne Rücksicht auf regionale Sichtweisen"
        ],
        richtig: 0,
        erklaerung: "Ziel 5 will gemeinsame Lehr- und Lernprogramme ausbauen und die Zahl der Doppel- und Mehrfachstudiengänge erhöhen."
      }
    ];

    const reise = document.getElementById("reise");
    const quiz = document.getElementById("quiz");
    const start = document.getElementById("start");
    const quizTitel = document.getElementById("quiz-titel");
    const formular = document.getElementById("quiz-formular");
    const fragen = document.getElementById("fragen");
    const fortschritt = document.getElementById("fortschritt");
    const auswertung = document.getElementById("auswertung");
    const ergebnisTitel = document.getElementById("ergebnis-titel");
    const ergebnisText = document.getElementById("ergebnis-text");
    const ergebnisSterne = document.getElementById("ergebnis-sterne");
    const loesungen = document.getElementById("loesungen");
    const zaehler = document.getElementById("zaehler");
    const leiste = document.getElementById("leiste");
    const freischaltHinweis = document.getElementById("freischalt-hinweis");
    const gitter = document.getElementById("tuerchen-gitter");
    const schlitten = document.getElementById("schlitten");
    const schlittenKnopf = document.getElementById("schlitten-knopf");
    const willkommen = document.getElementById("willkommen");
    const willkommenStart = document.getElementById("willkommen-start");

    const bewegungReduziert = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    const farben = ["#f6d386", "#8b233e", "#c9485f", "#ffffff", "#7bd389", "#6ec6ff"];
    const SVG_NS = "http://www.w3.org/2000/svg";

    // ---------- Türchen erzeugen ----------
    tuerDaten.forEach((t, index) => {
      const details = document.createElement("details");
      details.className = "tuerchen";
      const nummer = String(index + 1).padStart(2, "0");
      details.innerHTML = `
        <summary>
          <div class="tuer-vorn">
            <span class="tuer-stern" aria-hidden="true">★</span>
            <span class="tuer-nummer" aria-hidden="true">${nummer}</span>
            <p class="tuer-ort">${t.ort}</p>
            <h3 class="tuer-name">${t.name}</h3>
            <p class="tuer-hinweis">Tür öffnen</p>
          </div>
        </summary>
        <div class="tuer-inhalt">
          <p class="ort-zusatz">${t.zusatz}</p>
          ${t.absaetze.map((a) => `<p>${a}</p>`).join("")}
          <p class="tuer-entdeckung"><strong>Entdeckung:</strong> ${t.entdeckung}</p>
          <a class="uni-link" href="https://neolaiacampus.eu/vision-and-mission/" target="_blank" rel="noopener noreferrer">
            Mehr auf der NEOLAiA-Website <span aria-hidden="true">↗</span>
            <span class="nur-vorlesen">(öffnet in einem neuen Tab)</span>
          </a>
        </div>`;
      gitter.append(details);
    });

    const tuerchen = document.querySelectorAll(".tuerchen");

    // ---------- Schnee, Sterne, Lichter ----------
    const schneeBox = document.getElementById("schnee");
    for (let i = 0; i < 40; i++) {
      const flocke = document.createElement("span");
      flocke.className = "flocke";
      flocke.style.setProperty("--x", `${Math.random() * 100}%`);
      flocke.style.setProperty("--groesse", `${3 + Math.random() * 6}px`);
      flocke.style.setProperty("--deckkraft", String(0.4 + Math.random() * 0.6));
      flocke.style.setProperty("--dauer", `${8 + Math.random() * 12}s`);
      flocke.style.setProperty("--verzoegerung", `${-Math.random() * 15}s`);
      flocke.style.setProperty("--seitlich", `${Math.random() * 60 - 30}px`);
      schneeBox.append(flocke);
    }

    const sternBox = document.getElementById("sterne");
    for (let i = 0; i < 18; i++) {
      const stern = document.createElement("span");
      stern.className = "funkelstern";
      stern.textContent = i % 3 === 0 ? "✦" : "✧";
      stern.style.left = `${Math.random() * 100}%`;
      stern.style.top = `${Math.random() * 70}%`;
      stern.style.setProperty("--groesse", `${0.7 + Math.random() * 1.1}rem`);
      stern.style.setProperty("--dauer", `${2 + Math.random() * 3}s`);
      stern.style.setProperty("--verzoegerung", `${-Math.random() * 4}s`);
      sternBox.append(stern);
    }

    const lichterBox = document.getElementById("lichter");
    for (let i = 0; i < 16; i++) {
      const licht = document.createElement("li");
      licht.className = "licht";
      licht.style.setProperty("--farbe", farben[i % 4]);
      licht.style.setProperty("--verzoegerung", `${-(i * 0.37) % 1.8}s`);
      lichterBox.append(licht);
    }

    // ---------- Konfetti ----------
    function konfettiAusloesen(element) {
      if (bewegungReduziert) return;
      const rect = element.getBoundingClientRect();
      const startX = rect.left + rect.width / 2;
      const startY = rect.top + rect.height / 3;
      for (let i = 0; i < 26; i++) {
        const teil = document.createElement("span");
        teil.className = "konfetti";
        teil.style.left = `${startX}px`;
        teil.style.top = `${startY}px`;
        teil.style.background = farben[i % farben.length];
        teil.style.setProperty("--dx", `${Math.random() * 360 - 180}px`);
        teil.style.setProperty("--dy", `${Math.random() * -260 + 40}px`);
        teil.style.setProperty("--drehung", `${Math.random() * 720 - 360}deg`);
        document.body.append(teil);
        setTimeout(() => teil.remove(), 1600);
      }
    }

    // ---------- Fallende Lebkuchenmännchen nach dem Quiz ----------
    function lebkuchenRegen() {
      if (bewegungReduziert) return;
      for (let i = 0; i < 14; i++) {
        const figur = document.createElementNS(SVG_NS, "svg");
        figur.setAttribute("viewBox", "0 0 120 160");
        figur.setAttribute("class", "mini-leb");
        figur.setAttribute("aria-hidden", "true");
        figur.style.setProperty("--x", `${Math.random() * 96}vw`);
        figur.style.setProperty("--dauer", `${4 + Math.random() * 3}s`);
        figur.style.setProperty("--verzoegerung", `${Math.random() * 1.5}s`);
        figur.style.setProperty("--drehung", `${Math.random() * 540 - 270}deg`);
        const use = document.createElementNS(SVG_NS, "use");
        use.setAttribute("href", "#lebkuchen");
        figur.append(use);
        document.body.append(figur);
        setTimeout(() => figur.remove(), 9000);
      }
    }

    // ---------- Glitzerspur mit der Maus ----------
    if (!bewegungReduziert && window.matchMedia("(pointer: fine)").matches) {
      let letzte = 0;
      document.addEventListener("pointermove", (e) => {
        const jetzt = Date.now();
        if (jetzt - letzte < 60) return;
        letzte = jetzt;
        const punkt = document.createElement("span");
        punkt.className = "glitzer";
        punkt.style.left = `${e.clientX}px`;
        punkt.style.top = `${e.clientY}px`;
        document.body.append(punkt);
        setTimeout(() => punkt.remove(), 800);
      });
    }

    // ---------- Quiz-Bausteine ----------
    quizDaten.forEach((eintrag, index) => {
      const gruppe = document.createElement("fieldset");
      const titel = document.createElement("legend");
      titel.textContent = `${index + 1}. ${eintrag.frage}`;
      gruppe.append(titel);

      eintrag.optionen.forEach((option, nummer) => {
        const label = document.createElement("label");
        const radio = document.createElement("input");
        radio.type = "radio";
        radio.name = `frage-${index}`;
        radio.value = String(nummer);
        radio.required = true;
        label.className = "antwort";
        label.append(radio, document.createTextNode(option));
        gruppe.append(label);
      });

      fragen.append(gruppe);
    });

    function fortschrittAktualisieren() {
      const anzahl = formular.querySelectorAll('input[type="radio"]:checked').length;
      fortschritt.textContent = `${anzahl} von ${quizDaten.length} Fragen beantwortet`;
    }

    // ---------- Türchen-Fortschritt und Freischaltung ----------
    const geoeffnet = new Set();

    function tuerchenFortschrittAktualisieren() {
      const anzahl = geoeffnet.size;
      const gesamt = tuerchen.length;
      zaehler.textContent = anzahl === gesamt
        ? "Alle sechs Türchen sind geöffnet. Das Quiz wartet auf dich!"
        : `Du hast ${anzahl} von ${gesamt} Türchen geöffnet.`;
      leiste.style.setProperty("--anteil", `${(anzahl / gesamt) * 100}%`);

      if (anzahl === gesamt) {
        start.disabled = false;
        start.textContent = "Weihnachtsquiz starten";
        freischaltHinweis.textContent = "Super, du hast alle Türchen entdeckt!";
      }
    }

    tuerchen.forEach((tuer, index) => {
      tuer.addEventListener("toggle", () => {
        if (tuer.open && !geoeffnet.has(index)) {
          geoeffnet.add(index);
          konfettiAusloesen(tuer.querySelector(".tuer-vorn"));
        }
        tuerchenFortschrittAktualisieren();
      });
    });

    // ---------- Willkommensfenster ----------
    function willkommenOeffnen() {
      if (typeof willkommen.showModal === "function") {
        willkommen.showModal();
      } else {
        willkommen.setAttribute("open", "");
      }
    }

    willkommenStart.addEventListener("click", () => {
      willkommen.close();
      konfettiAusloesen(willkommenStart);
    });

    // ---------- Schlitten ----------
    function schlittenStarten() {
      if (bewegungReduziert) return;
      schlitten.classList.remove("fahren");
      void schlitten.offsetWidth;
      schlitten.classList.add("fahren");
    }
    schlittenStarten();
    schlittenKnopf.addEventListener("click", schlittenStarten);

    // ---------- Navigation ----------
    start.hidden = false;

    start.addEventListener("click", () => {
      reise.hidden = true;
      quiz.hidden = false;
      quizTitel.focus();
    });

    document.getElementById("zurueck").addEventListener("click", () => {
      quiz.hidden = true;
      reise.hidden = false;
      document.getElementById("reise-titel").focus();
    });

    formular.addEventListener("change", () => {
      fortschrittAktualisieren();
      auswertung.hidden = true;
    });

    formular.addEventListener("submit", (ereignis) => {
      ereignis.preventDefault();
      const antworten = new FormData(formular);
      let punkte = 0;
      loesungen.replaceChildren();

      quizDaten.forEach((eintrag, index) => {
        const antwort = Number(antworten.get(`frage-${index}`));
        const treffer = antwort === eintrag.richtig;
        if (treffer) punkte += 1;

        const zeile = document.createElement("li");
        const bewertung = document.createElement("strong");
        bewertung.className = treffer ? "richtig" : "falsch";
        bewertung.textContent = treffer ? "Richtig: " : "Nicht richtig: ";

        const text = treffer
          ? `${eintrag.frage} ${eintrag.erklaerung}`
          : `${eintrag.frage} Deine Antwort: ${eintrag.optionen[antwort]}. ` +
            `Richtige Antwort: ${eintrag.optionen[eintrag.richtig]}. ${eintrag.erklaerung}`;

        zeile.append(bewertung, document.createTextNode(text));
        loesungen.append(zeile);
      });

      ergebnisSterne.textContent = "★".repeat(punkte) + "☆".repeat(quizDaten.length - punkte);
      ergebnisTitel.textContent = `${punkte} von ${quizDaten.length} Sternen`;
      ergebnisText.textContent = punkte === quizDaten.length
        ? "Perfekt! Du kennst Vision und Ziele der Allianz. Dein geheimes Symbol wartet schon."
        : "Schau dir die Erklärungen an. Dein geheimes Symbol bekommst du trotzdem.";

      auswertung.hidden = false;
      ergebnisTitel.focus();
      konfettiAusloesen(ergebnisTitel);
      lebkuchenRegen();
    });

    document.getElementById("neustart").addEventListener("click", () => {
      formular.reset();
      fortschrittAktualisieren();
      auswertung.hidden = true;
      quizTitel.focus();
    });

    fortschrittAktualisieren();
    tuerchenFortschrittAktualisieren();

    // Willkommensfenster beim Öffnen der Seite
    willkommenOeffnen();
  </script>
</body>
</html>
