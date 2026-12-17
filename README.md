
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Maragogi Viagens: passagens aéreas, hospedagens, passeios, transfers, seguro viagem e pacotes completos. Descubra o Caribe Alagoano com a gente!">
<title>Maragogi Viagens | Sua próxima viagem começa aqui</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --turquesa: #00aeb5;
  --turquesa-escuro: #008c96;
  --amarelo: #ffd43b;
  --branco: #ffffff;
  --texto: #253b43;
  --cinza: #647780;
  --fundo: #f5fbfb;
  --sombra: 0 8px 25px rgba(0,70,80,.10);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  font-family: 'Montserrat', sans-serif;
  color: var(--texto);
  background: var(--branco);
  line-height: 1.6;
}

a { text-decoration: none; color: inherit; }

button, input, select, textarea { font: inherit; }

/* CABEÇALHO */

header {
  position: sticky;
  top: 0;
  z-index: 1000;
  background: var(--branco);
  box-shadow: 0 2px 15px rgba(0,0,0,.07);
}

.navbar {
  max-width: 1200px;
  margin: auto;
  padding: 14px 22px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-icon {
  background: var(--turquesa);
  color: white;
  width: 45px;
  height: 45px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 24px;
}

.logo h2 {
  color: var(--turquesa-escuro);
  font-size: 21px;
  font-weight: 800;
  line-height: 1.1;
}

.logo small {
  font-size: 10px;
  letter-spacing: 2px;
  color: var(--cinza);
}

.nav-links {
  display: flex;
  gap: 25px;
  align-items: center;
  list-style: none;
}

.nav-links a {
  font-size: 13px;
  font-weight: 600;
  transition: .3s;
}

.nav-links a:hover { color: var(--turquesa); }

.nav-cta {
  background: var(--amarelo);
  padding: 11px 18px;
  border-radius: 25px;
  font-weight: 800 !important;
}

.menu-toggle {
  display: none;
  background: none;
  border: none;
  color: var(--turquesa-escuro);
  font-size: 28px;
  cursor: pointer;
}

/* BANNER PRINCIPAL */

.hero {
  min-height: 570px;
  background:
    linear-gradient(90deg, rgba(0,40,52,.78), rgba(0,50,60,.18)),
    url('https://images.unsplash.com/photo-1510414842594-a61c69b5ae57?auto=format&fit=crop&w=2000&q=85') center/cover;
  display: flex;
  align-items: center;
  color: white;
}

.hero-content {
  max-width: 1200px;
  width: 100%;
  margin: auto;
  padding: 60px 25px;
}

.hero-label {
  display: inline-block;
  background: var(--amarelo);
  color: #263d42;
  padding: 8px 16px;
  border-radius: 30px;
  font-size: 12px;
  font-weight: 800;
  margin-bottom: 20px;
}

.hero h1 {
  font-size: clamp(36px, 5vw, 60px);
  line-height: 1.15;
  max-width: 700px;
  margin-bottom: 20px;
  font-weight: 800;
}

.hero h1 span { color: var(--amarelo); }

.hero p {
  max-width: 580px;
  font-size: 17px;
  margin-bottom: 30px;
}

.btn {
  display: inline-block;
  border: none;
  cursor: pointer;
  padding: 15px 25px;
  border-radius: 30px;
  font-weight: 800;
  font-size: 14px;
  transition: .3s;
}

.btn-yellow {
  background: var(--amarelo);
  color: #253b43;
}

.btn-yellow:hover {
  background: white;
  transform: translateY(-3px);
}

.btn-turquoise {
  background: var(--turquesa);
  color: white;
}

.btn-turquoise:hover {
  background: var(--turquesa-escuro);
  transform: translateY(-3px);
}

/* BARRA DE BENEFÍCIOS */

.benefits {
  background: var(--turquesa);
  color: white;
}

.benefits-container {
  max-width: 1200px;
  margin: auto;
  padding: 22px;
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 20px;
  text-align: center;
}

.benefit {
  font-size: 13px;
  font-weight: 600;
}

.benefit strong {
  display: block;
  font-size: 22px;
  margin-bottom: 4px;
}

/* ESTRUTURA DAS SEÇÕES */

section { padding: 75px 22px; }

.container {
  max-width: 1200px;
  margin: auto;
}

.section-heading {
  text-align: center;
  margin-bottom: 40px;
}

.section-heading span {
  color: var(--turquesa);
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 12px;
}

.section-heading h2 {
  font-size: clamp(25px, 4vw, 36px);
  margin: 8px 0;
  color: #23434b;
}

.section-heading p {
  color: var(--cinza);
  font-size: 14px;
}

/* SORTEIO */

.giveaway { background: var(--branco); }

.giveaway-card {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 35px;
  background: var(--fundo);
  border-radius: 18px;
  padding: 25px;
  box-shadow: var(--sombra);
}

.giveaway-image {
  width: 100%;
  min-height: 320px;
  border-radius: 14px;
  overflow: hidden;
  background: #e4fafa;
}

.giveaway-image img {
  width: 100%;
  height: 100%;
  min-height: 320px;
  object-fit: cover;
  display: block;
}

.giveaway-content > span {
  color: var(--turquesa);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 2px;
}

.giveaway-content h2 {
  color: #23434b;
  font-size: clamp(25px, 4vw, 34px);
  line-height: 1.2;
  margin: 10px 0 15px;
}

.giveaway-content > p {
  color: var(--cinza);
  font-size: 14px;
  margin-bottom: 18px;
}

.giveaway-prizes {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  margin: 22px 0;
}

.prize-item {
  background: white;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
}

.prize-item strong {
  display: block;
  color: var(--turquesa-escuro);
  font-size: 23px;
}

.prize-item small {
  color: var(--cinza);
  font-size: 11px;
}

.giveaway-rules {
  margin-top: 25px;
  border-top: 1px solid #dceaea;
  padding-top: 18px;
}

.giveaway-rules summary {
  cursor: pointer;
  color: var(--turquesa-escuro);
  font-size: 14px;
  font-weight: 800;
}

.giveaway-rules-content {
  padding-top: 15px;
  color: var(--cinza);
  font-size: 12px;
}

.giveaway-rules-content h3 {
  color: #23434b;
  font-size: 14px;
  margin: 15px 0 5px;
}

.giveaway-rules-content p,
.giveaway-rules-content li {
  font-size: 12px;
  margin-bottom: 8px;
}

.giveaway-rules-content ul { padding-left: 20px; }

/* PROMOÇÕES */

.promotions { background: var(--fundo); }

.cards {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 25px;
}

.promo-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: var(--sombra);
  transition: .3s;
}

.promo-card:hover { transform: translateY(-7px); }

.promo-image {
  height: 220px;
  position: relative;
  overflow: hidden;
}

.promo-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .4s;
}

.promo-card:hover img { transform: scale(1.06); }

.promo-tag {
  position: absolute;
  top: 15px;
  left: 15px;
  background: var(--amarelo);
  padding: 7px 13px;
  font-size: 11px;
  font-weight: 800;
  border-radius: 20px;
}

.promo-info { padding: 22px; }

.promo-info h3 {
  font-size: 19px;
  margin-bottom: 8px;
}

.promo-info p {
  font-size: 13px;
  color: var(--cinza);
  margin-bottom: 15px;
}

.promo-price {
  font-size: 12px;
  color: var(--cinza);
}

.promo-price strong {
  display: block;
  color: var(--turquesa-escuro);
  font-size: 25px;
  margin: 4px 0 15px;
}

.promo-info .btn {
  width: 100%;
  text-align: center;
}

/* SERVIÇOS */

.services-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 22px;
}

.service-card {
  padding: 30px 25px;
  border: 1px solid #e4f1f1;
  border-radius: 15px;
  text-align: center;
  transition: .3s;
}

.service-card:hover {
  box-shadow: var(--sombra);
  border-color: var(--turquesa);
  transform: translateY(-5px);
}

.service-icon {
  width: 65px;
  height: 65px;
  margin: 0 auto 18px;
  background: #e4fafa;
  color: var(--turquesa-escuro);
  display: grid;
  place-items: center;
  font-size: 30px;
  border-radius: 50%;
}

.service-card h3 {
  font-size: 17px;
  margin-bottom: 10px;
}

.service-card p {
  color: var(--cinza);
  font-size: 13px;
}

/* DESTINOS */

.destinations { background: var(--fundo); }

.destination-grid {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 18px;
}

.destination {
  height: 280px;
  border-radius: 15px;
  overflow: hidden;
  position: relative;
  color: white;
  box-shadow: var(--sombra);
}

.destination img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .4s;
}

.destination:hover img { transform: scale(1.08); }

.destination::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(transparent 30%,rgba(0,0,0,.75));
}

.destination h3 {
  position: absolute;
  bottom: 20px;
  left: 18px;
  z-index: 2;
  font-size: 20px;
}

/* PARCELAMENTO */

.payment {
  background: linear-gradient(110deg,#008f99,#00b9bb);
  color: white;
  text-align: center;
}

.payment h2 {
  font-size: clamp(28px,4vw,38px);
  margin-bottom: 12px;
}

.payment p { font-size: 15px; }

.payment-highlight {
  color: var(--amarelo);
  font-size: clamp(35px,5vw,55px);
  font-weight: 800;
  margin: 15px 0;
}

.payment .btn { margin-top: 22px; }

/* DIFERENCIAIS */

.differentials {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 50px;
}

.differentials img {
  width: 100%;
  border-radius: 18px;
  max-height: 420px;
  object-fit: cover;
}

.differentials h2 {
  font-size: 32px;
  margin-bottom: 15px;
}

.differentials p {
  color: var(--cinza);
  font-size: 14px;
  margin-bottom: 20px;
}

.differential-item {
  display: flex;
  gap: 12px;
  margin: 18px 0;
  align-items: center;
  font-size: 14px;
  font-weight: 600;
}

.check {
  color: var(--turquesa);
  font-size: 22px;
}

/* FORMULÁRIO */

.contact { background: var(--fundo); }

.contact-grid {
  display: grid;
  grid-template-columns: .9fr 1.1fr;
  gap: 40px;
  align-items: start;
}

.contact-info {
  background: var(--turquesa);
  color: white;
  padding: 35px;
  border-radius: 16px;
}

.contact-info h2 {
  font-size: 27px;
  margin-bottom: 15px;
}

.contact-info p {
  font-size: 14px;
  margin-bottom: 25px;
}

.contact-detail {
  margin: 20px 0;
  font-size: 14px;
}

.contact-form {
  background: white;
  padding: 32px;
  border-radius: 16px;
  box-shadow: var(--sombra);
}

.contact-form h3 {
  margin-bottom: 20px;
  font-size: 22px;
}

.form-group { margin-bottom: 16px; }

.form-group label {
  display: block;
  font-size: 12px;
  font-weight: 700;
  margin-bottom: 7px;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 13px;
  border: 1px solid #dce7e7;
  border-radius: 8px;
  outline: none;
  font-size: 13px;
  background: #fff;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  border-color: var(--turquesa);
}

.form-group textarea {
  resize: vertical;
  min-height: 90px;
}

.contact-form button { width: 100%; }

/* GUIA GRATUITO */

.free-guide {
  background: linear-gradient(110deg,#008f99,#00b9bb);
  color: white;
  text-align: center;
}

.free-guide-content {
  max-width: 800px;
  margin: auto;
}

.free-guide-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.free-guide h2 {
  font-size: clamp(27px,4vw,38px);
  margin-bottom: 12px;
}

.free-guide p {
  font-size: 14px;
  max-width: 650px;
  margin: 0 auto 25px;
}

.free-guide-note {
  display: block;
  margin-top: 14px;
  font-size: 11px;
  opacity: .9;
}

/* RODAPÉ */

footer {
  background: #163d45;
  color: white;
  padding: 50px 22px 20px;
}

.footer-grid {
  max-width: 1200px;
  margin: auto;
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 40px;
}

footer h3 {
  margin-bottom: 15px;
  color: var(--amarelo);
}

footer p, footer a {
  font-size: 13px;
  color: #d1e1e2;
}

footer ul { list-style: none; }

footer li { margin-bottom: 9px; }

.footer-bottom {
  max-width: 1200px;
  margin: 35px auto 0;
  border-top: 1px solid #41636a;
  padding-top: 18px;
  text-align: center;
  font-size: 11px;
  color: #b8cece;
}

/* WHATSAPP FLUTUANTE */

.whatsapp-float {
  position: fixed;
  right: 22px;
  bottom: 22px;
  z-index: 2000;
  width: 60px;
  height: 60px;
  background: #25D366;
  color: white;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 30px;
  box-shadow: 0 5px 20px rgba(0,0,0,.2);
  transition: .3s;
}

.whatsapp-float:hover { transform: scale(1.1); }

.whatsapp-float svg {
  width: 32px;
  height: 32px;
  fill: white;
}

/* RESPONSIVIDADE */

@media(max-width:900px) {
  .nav-links { gap: 13px; }

  .nav-links a { font-size: 11px; }

  .destination-grid { grid-template-columns: repeat(2,1fr); }

  .cards { grid-template-columns: repeat(2,1fr); }
}

@media(max-width:700px) {
  .menu-toggle { display: block; }

  .nav-links {
    display: none;
    position: absolute;
    top: 72px;
    left: 0;
    width: 100%;
    background: white;
    padding: 20px;
    flex-direction: column;
    align-items: stretch;
    gap: 18px;
    box-shadow: var(--sombra);
  }

  .nav-links.active { display: flex; }

  .nav-links a {
    display: block;
    font-size: 14px;
  }

  .hero {
    min-height: 510px;
    background-position: center;
  }

  .hero-content { padding: 50px 22px; }

  .hero p { font-size: 14px; }

  .benefits-container { grid-template-columns: repeat(2,1fr); }

  .cards, .services-grid { grid-template-columns: 1fr; }

  .destination-grid { grid-template-columns: repeat(2,1fr); }

  .destination { height: 220px; }

  .differentials, .contact-grid { grid-template-columns: 1fr; }

  .differentials h2 { font-size: 27px; }

  .footer-grid {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .giveaway-card {
    grid-template-columns: 1fr;
    padding: 18px;
    gap: 22px;
  }

  .giveaway-image,
  .giveaway-image img {
    min-height: 230px;
  }

  .giveaway-prizes { grid-template-columns: 1fr 1fr; }

  section { padding: 55px 18px; }
}

@media(max-width:380px) {
  .destination-grid { grid-template-columns: 1fr; }
}
</style>
</head>

<body>

<!-- CABEÇALHO -->
<header>
  <nav class="navbar">
    <a href="#inicio" class="logo">
      <div class="logo-icon">✈</div>
      <div>
        <h2>Maragogi</h2>
        <small>VIAGENS</small>
      </div>
    </a>

    <button class="menu-toggle" id="menuToggle" aria-label="Abrir menu">☰</button>

    <ul class="nav-links" id="navLinks">
      <li><a href="#inicio">Início</a></li>
      <li><a href="#pacotes">Promoções</a></li>
      <li><a href="#produtos">Serviços</a></li>
      <li><a href="#destinos">Destinos</a></li>
      <li><a href="#contato" class="nav-cta">Solicitar orçamento</a></li>
    </ul>
  </nav>
</header>

<main>

<!-- BANNER -->
<section class="hero" id="inicio">
  <div class="hero-content">
    <span class="hero-label">✦ SUA PRÓXIMA VIAGEM COMEÇA AQUI</span>
    <h1>Alagoas espera por você. <span>Vamos viajar?</span></h1>
    <p>
      Encontre passagens aéreas, hospedagens, passeios, transfers, seguro viagem e pacotes
      completos com condições especiais para realizar sua próxima viagem.
    </p>
    <a href="#contato" class="btn btn-yellow">ENCONTRE SUA PRÓXIMA VIAGEM →</a>
  </div>
</section>

<!-- BENEFÍCIOS -->
<div class="benefits">
  <div class="benefits-container">
    <div class="benefit">
      <strong>✈</strong>
      Passagens aéreas
    </div>
    <div class="benefit">
      <strong>🏨</strong>
      Hospedagens
    </div>
    <div class="benefit">
      <strong>🌴</strong>
      Passeios e experiências
    </div>
    <div class="benefit">
      <strong>💳</strong>
      Até 10x sem juros*
    </div>
  </div>
</div>

<!-- SORTEIO -->
<section class="giveaway" id="sorteio">
  <div class="container">

    <div class="section-heading">
      <span>UMA SURPRESA ESPECIAL</span>
      <h2>Viajar pode ficar ainda melhor!</h2>
      <p>Participe da nossa campanha e concorra a créditos para sua próxima viagem.</p>
    </div>

    <div class="giveaway-card">

      <div class="giveaway-image">
        <!-- Coloque a imagem oficial do sorteio na pasta images -->
        <img
          src="images/sorteio-maragogi.jpg"
          alt="Campanha de sorteio da Maragogi Viagens"
        >
      </div>

      <div class="giveaway-content">
        <span>MARAGOGI VIAGENS PRESENTEIA VOCÊ</span>

        <h2>R$ 10 mil em créditos para viajar!</h2>

        <p>
          Serão 10 ganhadores, cada um recebendo R$ 1.000 em créditos
          para utilizar na compra de um pacote de viagem com a
          Maragogi Viagens, conforme as condições do regulamento.
        </p>

        <div class="giveaway-prizes">
          <div class="prize-item">
            <strong>10</strong>
            <small>Ganhadores</small>
          </div>

          <div class="prize-item">
            <strong>R$ 1.000</strong>
            <small>Em créditos por ganhador</small>
          </div>
        </div>

        <a href="#regulamento" class="btn btn-yellow">
          CONFERIR REGULAMENTO ↓
        </a>

        <details class="giveaway-rules" id="regulamento">
          <summary>Leia o regulamento completo da campanha</summary>

          <div class="giveaway-rules-content">

            <h3>1. Organizadora</h3>
            <p>
              A campanha é promovida pela Maragogi Viagens.
              Os canais oficiais de comunicação serão os perfis
              e meios de contato divulgados pela agência.
            </p>

            <h3>2. Premiação</h3>
            <p>
              Serão disponibilizados R$ 10.000 em créditos de viagem,
              distribuídos entre 10 ganhadores, com crédito individual
              de R$ 1.000 para cada contemplado.
            </p>

            <h3>3. Como participar</h3>
            <p>
              <strong>[INSERIR AQUI AS REGRAS EXATAS DE PARTICIPAÇÃO]</strong>.
              Descrever as ações necessárias, os canais oficiais e
              eventuais requisitos para validar a participação.
            </p>

            <h3>4. Período da campanha</h3>
            <p>
              Início: <strong>[PREENCHER DATA]</strong>.<br>
              Encerramento: <strong>[PREENCHER DATA E HORÁRIO]</strong>.<br>
              Divulgação dos resultados: <strong>[PREENCHER DATA]</strong>.
            </p>

            <h3>5. Utilização dos créditos</h3>
            <ul>
              <li>Cada ganhador receberá R$ 1.000 em créditos.</li>
              <li>Os créditos serão destinados à compra de um pacote de viagem com a agência.</li>
              <li>Aplicação sujeita às condições, disponibilidade e regras comerciais informadas no regulamento.</li>
              <li>Validade dos créditos: <strong>[PREENCHER PRAZO]</strong>.</li>
              <li>Regras sobre utilização parcial, transferência e eventual diferença de valores: <strong>[PREENCHER]</strong>.</li>
            </ul>

            <h3>6. Apuração e divulgação</h3>
            <p>
              A forma de apuração, validação dos participantes e divulgação
              dos ganhadores deverá seguir o procedimento oficialmente
              aprovado para a campanha.
            </p>

            <h3>7. Contato com os ganhadores</h3>
            <p>
              Os ganhadores serão contatados pelos canais oficiais da
              Maragogi Viagens, conforme os dados e procedimentos
              previstos no regulamento.
            </p>

            <h3>8. Disposições gerais</h3>
            <p>
              A participação implica ciência e aceitação das condições
              estabelecidas no regulamento oficial da campanha.
              Dúvidas poderão ser encaminhadas pelos canais de atendimento
              da Maragogi Viagens.
            </p>

            <p>
              <strong>
                Regulamento sujeito à aprovação e às exigências legais
                aplicáveis à modalidade da campanha.
              </strong>
            </p>

          </div>
        </details>

      </div>
    </div>
  </div>
</section>

<!-- PROMOÇÕES -->
<section class="promotions" id="promocoes">
  <div class="container">
    <div class="section-heading">
      <span>OFERTAS ESPECIAIS</span>
      <h2>Viaje mais pagando menos!</h2>
      <p>Confira algumas inspirações para sua próxima viagem.</p>
    </div>

    <div class="cards">

      <article class="promo-card">
        <div class="promo-image">
          <img src="https://images.unsplash.com/photo-1519046904884-53103b34b206?auto=format&fit=crop&w=800&q=80" alt="Praia tropical">
          <span class="promo-tag">DESTINO EM DESTAQUE</span>
        </div>
        <div class="promo-info">
          <h3>Maragogi – AL</h3>
          <p>Conheça as piscinas naturais, praias paradisíacas e o mar azul do Caribe Alagoano.</p>
          <div class="promo-price">Consulte condições e disponibilidade</div>
          <a href="#contato" class="btn btn-turquoise">CONSULTAR PACOTE</a>
        </div>
      </article>

      <article class="promo-card">
        <div class="promo-image">
          <img src="https://images.unsplash.com/photo-1548013146-72479768bada?auto=format&fit=crop&w=800&q=80" alt="Viagem para cidade histórica">
          <span class="promo-tag">VIAGEM NACIONAL</span>
        </div>
        <div class="promo-info">
          <h3>Rio de Janeiro – RJ</h3>
          <p>Descubra paisagens incríveis, praias famosas e experiências inesquecíveis.</p>
          <div class="promo-price">Consulte condições e disponibilidade</div>
          <a href="#contato" class="btn btn-turquoise">CONSULTAR PACOTE</a>
        </div>
      </article>

      <article class="promo-card">
        <div class="promo-image">
          <img src="https://images.unsplash.com/photo-1530789253388-582c481c54b0?auto=format&fit=crop&w=800&q=80" alt="Destino internacional">
          <span class="promo-tag">INTERNACIONAL</span>
        </div>
        <div class="promo-info">
          <h3>Caribe</h3>
          <p>Águas cristalinas, resorts e destinos perfeitos para descansar e aproveitar.</p>
          <div class="promo-price">Consulte condições e disponibilidade</div>
          <a href="#contato" class="btn btn-turquoise">CONSULTAR PACOTE</a>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- SERVIÇOS -->
<section id="servicos">
  <div class="container">
    <div class="section-heading">
      <span>NOSSOS SERVIÇOS</span>
      <h2>Tudo para sua viagem em um só lugar</h2>
      <p>Planejamos cada detalhe para você viajar com tranquilidade.</p>
    </div>

    <div class="services-grid">

      <div class="service-card">
        <div class="service-icon">✈️</div>
        <h3>Passagens aéreas</h3>
        <p>Pesquisamos opções de voos nacionais e internacionais para encontrar alternativas adequadas à sua viagem.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🏨</div>
        <h3>Hospedagens</h3>
        <p>Hotéis, pousadas, resorts e outras opções de hospedagem para diferentes estilos de viajantes.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🌴</div>
        <h3>Passeios turísticos</h3>
        <p>Experiências, excursões, passeios de barco e atrações para aproveitar cada destino.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🚐</div>
        <h3>Transfers</h3>
        <p>Transporte entre aeroportos, hotéis e destinos turísticos com praticidade.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🧳</div>
        <h3>Pacotes completos</h3>
        <p>Combine passagens, hospedagens, transfers e passeios em uma única experiência.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🤝</div>
        <h3>Atendimento personalizado</h3>
        <p>Suporte para planejar sua viagem de acordo com suas necessidades e preferências.</p>
      </div>

    </div>
  </div>
</section>

<!-- DESTINOS -->
<section class="destinations" id="destinos">
  <div class="container">
    <div class="section-heading">
      <span>INSPIRAÇÃO PARA VIAJAR</span>
      <h2>Destinos que merecem estar no seu roteiro</h2>
      <p>Do paraíso tropical à aventura internacional.</p>
    </div>

    <div class="destination-grid">

      <div class="destination">
        <img src="https://images.unsplash.com/photo-1500375592092-40eb2168fd21?auto=format&fit=crop&w=700&q=80" alt="Maragogi">
        <h3>Maragogi – AL</h3>
      </div>

      <div class="destination">
        <img src="https://images.unsplash.com/photo-1516307365426-bea591f05011?auto=format&fit=crop&w=700&q=80" alt="Fernando de Noronha">
        <h3>Fernando de Noronha</h3>
      </div>

      <div class="destination">
        <img src="https://images.unsplash.com/photo-1514282401047-d79a71a590e8?auto=format&fit=crop&w=700&q=80" alt="Maldivas">
        <h3>Maldivas</h3>
      </div>

      <div class="destination">
        <img src="https://images.unsplash.com/photo-1518509562904-e7ef99cdcc86?auto=format&fit=crop&w=700&q=80" alt="Praia tropical">
        <h3>Caribe</h3>
      </div>

    </div>

    <div style="text-align:center;margin-top:35px">
      <a href="#contato" class="btn btn-turquoise">QUERO CONHECER OS DESTINOS</a>
    </div>
  </div>
</section>

<!-- PARCELAMENTO -->
<section class="payment">
  <div class="container">
    <h2>Sua viagem dos sonhos cabe no seu bolso!</h2>
    <p>Facilitamos o planejamento da sua próxima aventura.</p>
    <div class="payment-highlight">ATÉ 10X SEM JUROS*</div>
    <p>Parcele seus pacotes de viagem no cartão de crédito, conforme as condições da oferta.</p>
    <a href="#contato" class="btn btn-yellow">SOLICITE SEU ORÇAMENTO</a>
    <p style="font-size:11px;margin-top:15px">*Condições sujeitas ao produto, valor, disponibilidade e regras de pagamento.</p>
  </div>
</section>

<!-- DIFERENCIAIS -->
<section>
  <div class="container differentials">
    <div>
      <img src="https://images.unsplash.com/photo-1530789253388-582c481c54b0?auto=format&fit=crop&w=1000&q=85" alt="Viajantes conhecendo um destino">
    </div>

    <div>
      <span style="color:var(--turquesa);font-size:12px;font-weight:800;letter-spacing:2px">POR QUE VIAJAR CONOSCO?</span>
      <h2>Mais do que viagens, criamos experiências!</h2>
      <p>
        Na Maragogi Viagens, acreditamos que cada viagem é uma oportunidade
        de viver histórias inesquecíveis. Nossa proposta é facilitar seu
        planejamento e ajudar você a encontrar a melhor experiência.
      </p>

      <div class="differential-item">
        <span class="check">✓</span>
        Atendimento personalizado
      </div>

      <div class="differential-item">
        <span class="check">✓</span>
        Opções de viagens nacionais e internacionais
      </div>

      <div class="differential-item">
        <span class="check">✓</span>
        Soluções completas para sua viagem
      </div>

      <div class="differential-item">
        <span class="check">✓</span>
        Facilidade nas condições de pagamento
      </div>

      <a href="#contato" class="btn btn-turquoise" style="margin-top:15px">FALE COM NOSSA EQUIPE</a>
    </div>
  </div>
</section>

<!-- CONTATO E FORMULÁRIO -->
<section class="contact" id="contato">
  <div class="container">
    <div class="section-heading">
      <span>VAMOS PLANEJAR?</span>
      <h2>Comece a organizar sua próxima viagem!</h2>
      <p>Preencha o formulário e nossa equipe receberá sua solicitação pelo WhatsApp.</p>
    </div>

    <div class="contact-grid">

      <div class="contact-info">
        <h2>Seu próximo destino está mais perto do que você imagina!</h2>
        <p>
          Conte com a Maragogi Viagens para encontrar opções
          de passagens, hospedagens, passeios e pacotes completos.
        </p>

        <div class="contact-detail">
          <strong>📱 WhatsApp</strong><br>
          Atendimento direto com nossa equipe.
        </div>

        <div class="contact-detail">
          <strong>✈️ Destinos</strong><br>
          Viagens nacionais e internacionais.
        </div>

        <div class="contact-detail">
          <strong>💳 Pagamento</strong><br>
          Condições especiais de parcelamento.
        </div>
      </div>

      <form class="contact-form" id="whatsappForm">
        <h3>Solicite seu orçamento</h3>

        <div class="form-group">
          <label for="nome">Nome completo</label>
          <input type="text" id="nome" placeholder="Digite seu nome" required>
        </div>

        <div class="form-group">
          <label for="telefone">Seu telefone</label>
          <input type="tel" id="telefone" placeholder="(00) 00000-0000" required>
        </div>

        <div class="form-group">
          <label for="servico">O que você procura?</label>
          <select id="servico" required>
            <option value="">Selecione uma opção</option>
            <option>Passagens aéreas</option>
            <option>Hospedagem</option>
            <option>Passeios turísticos</option>
            <option>Transfer</option>
            <option>Pacote completo</option>
            <option>Outro serviço</option>
          </select>
        </div>

        <div class="form-group">
          <label for="destino">Destino desejado</label>
          <input type="text" id="destino" placeholder="Ex.: Maragogi, Maceió, Orlando...">
        </div>

        <div class="form-group">
          <label for="data">Data ou período da viagem</label>
          <input type="text" id="data" placeholder="Ex.: Janeiro de 2027">
        </div>

        <div class="form-group">
          <label for="viajantes">Quantidade de viajantes</label>
          <select id="viajantes">
            <option value="">Selecione</option>
            <option>1 pessoa</option>
            <option>2 pessoas</option>
            <option>3 pessoas</option>
            <option>4 pessoas</option>
            <option>5 ou mais pessoas</option>
          </select>
        </div>

        <div class="form-group">
          <label for="mensagem">Informações adicionais</label>
          <textarea id="mensagem" placeholder="Conte um pouco mais sobre sua viagem..."></textarea>
        </div>

        <button type="submit" class="btn btn-turquoise">
          ENVIAR SOLICITAÇÃO PELO WHATSAPP →
        </button>

        <p style="font-size:10px;color:#777;margin-top:12px;text-align:center">
          Ao enviar, você será direcionado ao WhatsApp para conversar com nossa equipe.
        </p>
      </form>

    </div>
  </div>
</section>

<!-- GUIA GRATUITO DE VIAGEM -->
<section class="free-guide" id="guia-gratuito">
  <div class="container free-guide-content">

    <div class="free-guide-icon">📖</div>

    <h2>Seu próximo destino começa com um bom planejamento!</h2>

    <p>
      Preparamos um guia gratuito para ajudar você a organizar sua próxima
      viagem. Confira dicas importantes, planejamento, organização da mala
      e muito mais!
    </p>

    <!-- Coloque o PDF na pasta arquivos com este nome -->
    <a
      href="arquivos/guia-de-viagem.pdf"
      class="btn btn-yellow"
      download
    >
      ⬇ BAIXAR MEU GUIA GRATUITO
    </a>

    <small class="free-guide-note">
      Material gratuito da Maragogi Viagens.
    </small>

  </div>
</section>

</main>

<!-- RODAPÉ -->
<footer>
  <div class="footer-grid">

    <div>
      <h3>✈ Maragogi Viagens</h3>
      <p>
        Descubra o Caribe Alagoano com a gente!
        Encontre sua próxima viagem e viva experiências inesquecíveis
        com a nossa agência.
      </p>
    </div>

    <div>
      <h3>Navegação</h3>
      <ul>
        <li><a href="#inicio">Início</a></li>
        <li><a href="#pacotes">Promoções</a></li>
        <li><a href="#produtos">Serviços</a></li>
        <li><a href="#destinos">Destinos</a></li>
        <li><a href="#contato">Contato</a></li>
      </ul>
    </div>

    <div>
      <h3>Atendimento</h3>
      <ul>
        <li><a href="#contato">Solicitar orçamento</a></li>
        <li><a href="#" id="footerWhatsapp">WhatsApp</a></li>
        <li><a href="#" id="footerInstagram" target="_blank" rel="noopener">Instagram</a></li>
      </ul>
    </div>

  </div>

  <div class="footer-bottom">
    © <span id="year"></span> Maragogi Viagens. Todos os direitos reservados.
    <br>Viaje, descubra e viva novas experiências!
  </div>
</footer>

<!-- BOTÃO FLUTUANTE WHATSAPP -->
<a href="#" class="whatsapp-float" id="whatsappFloat" aria-label="Fale conosco pelo WhatsApp">
  <svg viewBox="0 0 32 32" aria-hidden="true">
    <path d="M16 .5C7.4.5.5 7.4.5 16c0 2.7.7 5.3 2 7.6L.4 31.5l8.1-2.1c2.3 1.3 4.9 2 7.5 2 8.6 0 15.5-6.9 15.5-15.5S24.6.5 16 .5zm0 28.2c-2.4 0-4.7-.7-6.7-2l-.5-.3-4.8 1.3 1.3-4.7-.3-.5C3.7 16 6.8 6 16 6c5.5 0 10 4.5 10 10s-4.5 12.7-10 12.7zm5.5-9.5c-.3-.2-1.8-.9-2.1-1s-.5-.2-.7.2-.8 1-1 1.2-.4.2-.7.1c-.3-.2-1.3-.5-2.5-1.5-.9-.8-1.5-1.8-1.7-2.1-.2-.3 0-.5.1-.6l.5-.6c.2-.2.2-.3.3-.5s0-.4 0-.6-.7-1.7-1-2.3c-.3-.6-.5-.5-.7-.5h-.6c-.2 0-.5.1-.8.4s-1 1-1 2.5 1 2.9 1.2 3.1c.2.2 2 3.2 4.9 4.5.7.3 1.3.5 1.7.6.7.2 1.4.2 1.9.1.6-.1 1.8-.7 2.1-1.4.3-.7.3-1.3.2-1.4-.1-.1-.3-.2-.6-.4z"/>
  </svg>
</a>

<script>
/* =================================
   CONFIGURAÇÕES DA AGÊNCIA
================================= */

// Substitua pelo WhatsApp oficial da agência.
// Formato: código do país + DDD + número, somente números.
const WHATSAPP = "5582999714635";

// Instagram oficial da agência.
const INSTAGRAM = "https://www.instagram.com/maragogi.viagens/";

// Mensagem padrão.
const MENSAGEM_PADRAO =
  "Olá! Conheci a Maragogi Viagens pelo site e gostaria de informações sobre viagens.";


/* =================================
   FUNÇÃO WHATSAPP
================================= */

function abrirWhatsApp(mensagem) {
  if (!/^55\d{10,11}$/.test(WHATSAPP)) {
    alert("Configure o número de WhatsApp da agência no código antes de utilizar o atendimento.");
    return;
  }

  const url = "https://wa.me/" + WHATSAPP +
    "?text=" + encodeURIComponent(mensagem);

  window.open(url, "_blank", "noopener,noreferrer");
}


/* =================================
   FORMULÁRIO DE ATENDIMENTO
================================= */

document.getElementById("whatsappForm").addEventListener("submit", function(e) {
  e.preventDefault();

  const nome = document.getElementById("nome").value.trim();
  const telefone = document.getElementById("telefone").value.trim();
  const servico = document.getElementById("servico").value;
  const destino = document.getElementById("destino").value.trim();
  const data = document.getElementById("data").value.trim();
  const viajantes = document.getElementById("viajantes").value;
  const mensagem = document.getElementById("mensagem").value.trim();

  if (!nome || !telefone || !servico) {
    alert("Preencha os campos obrigatórios.");
    return;
  }

  const texto =
`Olá, Maragogi Viagens! Gostaria de solicitar um orçamento.

*Nome:* ${nome}
*Telefone:* ${telefone}
*Serviço desejado:* ${servico}
*Destino:* ${destino || "Não informado"}
*Data da viagem:* ${data || "Não informada"}
*Quantidade de viajantes:* ${viajantes || "Não informado"}

*Informações adicionais:*
${mensagem || "Nenhuma informação adicional."}

Aguardo o atendimento!`;

  abrirWhatsApp(texto);
});


/* =================================
   BOTÕES DE WHATSAPP
================================= */

document.getElementById("whatsappFloat").addEventListener("click", function(e) {
  e.preventDefault();
  abrirWhatsApp(MENSAGEM_PADRAO);
});

document.getElementById("footerWhatsapp").addEventListener("click", function(e) {
  e.preventDefault();
  abrirWhatsApp(MENSAGEM_PADRAO);
});


/* =================================
   MENU MOBILE
================================= */

const menuToggle = document.getElementById("menuToggle");
const navLinks = document.getElementById("navLinks");

menuToggle.addEventListener("click", function() {
  navLinks.classList.toggle("active");
  menuToggle.textContent =
    navLinks.classList.contains("active") ? "✕" : "☰";
});

document.querySelectorAll(".nav-links a").forEach(link => {
  link.addEventListener("click", function() {
    navLinks.classList.remove("active");
    menuToggle.textContent = "☰";
  });
});


/* =================================
   RODAPÉ DINÂMICO E REDES SOCIAIS
================================= */

document.getElementById("year").textContent = new Date().getFullYear();

document.getElementById("footerInstagram").href = INSTAGRAM;
</script>

</body>
</html>
