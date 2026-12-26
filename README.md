<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport"
        content="width=device-width, initial-scale=1">
  <title>Cleber Cabeleireiro | Barbearia Premium</title>

  <style>
    :root {
      --preto: #090909;
      --dourado: #d4af62;
      --claro: #f5eee0;
      --card: #191919;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background: var(--preto);
      color: var(--claro);
      font-family: Arial, sans-serif;
      overflow-x: hidden;
    }

    /* MENU SUPERIOR */

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(10,10,10,.94);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid #d4af6240;
    }

    nav {
      max-width: 1200px;
      margin: auto;
      padding: 16px 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 15px;
    }

    .marca {
      color: var(--dourado);
      font-weight: 800;
      font-size: 1.3rem;
      text-decoration: none;
    }

    /* BOTÕES PREMIUM */

    .btn {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      padding: 14px 24px;
      border: 1px solid #f2d995;
      border-radius: 12px;
      background: linear-gradient(
        135deg, #ffe5a0, #d4af62, #aa762c
      );
      color: #171008;
      font-weight: bold;
      text-decoration: none;
      box-shadow:
        0 5px 0 #76541f,
        0 12px 25px #0008;
      transition: transform .2s, box-shadow .2s;
    }

    .btn:hover {
      transform: translateY(-3px);
      box-shadow:
        0 8px 0 #76541f,
        0 15px 30px #d4af6233;
    }

    .btn:active {
      transform: translateY(3px);
    }

    /* BANNER PRINCIPAL */

    .hero {
      position: relative;
      isolation: isolate;
      min-height: 75vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 75px 20px;
      overflow: hidden;
      background:
        radial-gradient(
          ellipse at 50% 15%,
          #76542e 0%,
          #2c2117 32%,
          #090909 78%
        );
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      z-index: -1;
      background:
        repeating-linear-gradient(
          120deg,
          transparent 0px,
          transparent 35px,
          #ffffff05 36px,
          transparent 37px
        );
    }

    .selo {
      color: var(--dourado);
      letter-spacing: 5px;
      font-size: .8rem;
      font-weight: bold;
    }

    .hero h1 {
      margin: 25px 0 15px;
      font-size: clamp(3rem, 9vw, 7rem);
      line-height: .98;
      letter-spacing: -3px;
      color: #f5d78e;
      text-shadow:
        0 2px 0 #ac843f,
        0 5px 0 #76541f,
        0 9px 0 #392811,
        0 18px 35px #000;
    }

    .hero p {
      max-width: 550px;
      color: #e1d9cd;
      font-size: 1.1rem;
      line-height: 1.6;
      margin-bottom: 28px;
    }

    .descobrir {
      margin-top: 26px;
      color: var(--dourado);
      text-decoration: none;
    }

    /* SEÇÃO DE SERVIÇOS */

    .servicos {
      max-width: 1200px;
      margin: auto;
      padding: 65px 20px;
      scroll-margin-top: 90px;
    }

    .titulo {
      text-align: center;
      font-size: clamp(2rem, 5vw, 3rem);
      color: var(--dourado);
      margin: 0 0 12px;
    }

    .subtitulo {
      text-align: center;
      color: #bfb8ad;
      margin-bottom: 35px;
    }

    .grade {
      display: grid;
      grid-template-columns:
        repeat(auto-fit, minmax(240px, 1fr));
      gap: 24px;
    }

    /* CARDS 3D */

    .card {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      padding: 28px;
      border-radius: 22px;
      border: 1px solid #765c32;
      background: linear-gradient(
        145deg, #303030, #111111
      );
      box-shadow:
        0 15px 35px #0009,
        inset 0 1px 1px #ffffff20;
      transform-style: preserve-3d;
      transition:
        transform .22s ease,
        box-shadow .22s ease;
    }

    .card:hover {
      box-shadow:
        0 20px 45px #000,
        0 0 22px #d4af622b;
    }

    .icone {
      display: grid;
      place-items: center;
      width: 62px;
      height: 62px;
      border-radius: 16px;
      background: linear-gradient(
        145deg, #594326, #20180e
      );
      border: 1px solid #a37d3f;
      box-shadow: 0 6px 0 #0c0c0c;
      font-size: 2rem;
      transform: translateZ(20px);
    }

    .card h3 {
      font-size: 1.55rem;
      color: var(--dourado);
      margin: 22px 0 8px;
      transform: translateZ(18px);
    }

    .card p {
      color: #d0c9bf;
      line-height: 1.55;
      margin: 0 0 24px;
      flex: 1;
    }

    .card .btn {
      width: 100%;
      font-size: .95rem;
    }

    /* CHAMADA FINAL */

    .contato {
      padding: 45px 22px;
      text-align: center;
      background: linear-gradient(
        135deg, #211a11, #101010
      );
      border-top: 1px solid #d4af6240;
    }

    .contato h2 {
      color: var(--dourado);
      font-size: 2rem;
    }

    .contato p {
      color: #d0c9bf;
      line-height: 1.6;
    }

    /* WHATSAPP FLUTUANTE */

    .whatsapp {
      position: fixed;
      right: 18px;
      bottom: 18px;
      z-index: 30;
      padding: 15px 20px;
      border-radius: 50px;
      background: #1fa855;
      color: white;
      font-weight: bold;
      text-decoration: none;
      box-shadow: 0 5px 0 #126533,
                  0 10px 25px #0008;
    }

    footer {
      text-align: center;
      padding: 25px 20px 90px;
      color: #a59b8e;
      font-size: .9rem;
    }

    /* ANIMAÇÕES */

    @media (prefers-reduced-motion: no-preference) {
      .hero h1 {
        animation: entrada .9s ease both;
      }

      @keyframes entrada {
        from {
          opacity: 0;
          transform: translateY(30px) scale(.96);
        }
        to {
          opacity: 1;
          transform: translateY(0) scale(1);
        }
      }

      .card.revelar {
        opacity: 0;
        translate: 0 25px;
        transition:
          opacity .6s ease,
          translate .6s ease,
          transform .22s ease;
      }

      .card.revelar.visivel {
        opacity: 1;
        translate: 0 0;
      }
    }

    @media (max-width: 480px) {
      nav {
        padding: 12px;
      }

      .marca {
        font-size: 1rem;
      }

      nav .btn {
        padding: 10px 12px;
        font-size: .8rem;
      }

      .hero {
        min-height: 65vh;
      }

      .grade {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>

  <header>
    <nav>
      <a class="marca" href="#inicio">
        CLEBER
      </a>
      <a class="btn" href="#servicos">
        Serviços
      </a>
    </nav>
  </header>

  <main>

    <section class="hero" id="inicio">
      <span class="selo">
        BARBEARIA • IPORÁ
      </span>

      <h1>Cleber<br>Cabeleireiro</h1>

      <p>
        Seu estilo, sua identidade. Cortes modernos,
        barba alinhada e acabamento com precisão.
      </p>

      <a class="btn" data-whatsapp
         data-msg="Olá! Quero agendar um horário.">
        Agendar horário
      </a>

      <a class="descobrir" href="#servicos">
        Conhecer serviços ↓
      </a>
    </section>

    <section class="servicos" id="servicos">
      <h2 class="titulo">Nossos serviços</h2>
      <p class="subtitulo">
        Escolha o serviço e agende pelo WhatsApp.
      </p>

      <div class="grade">

        <article class="card">
          <span class="icone">✂️</span>
          <h3>Corte masculino</h3>
          <p>Corte personalizado para seu estilo.</p>
          <a class="btn" data-whatsapp
             data-msg="Olá! Quero agendar um corte.">
            Agendar corte
          </a>
        </article>

        <article class="card">
          <span class="icone">🪒</span>
          <h3>Barba</h3>
          <p>Desenho, contorno e acabamento.</p>
          <a class="btn" data-whatsapp
             data-msg="Olá! Quero agendar a barba.">
            Agendar barba
          </a>
        </article>

        <article class="card">
          <span class="icone">💈</span>
          <h3>Corte + barba</h3>
          <p>Visual completo em um atendimento.</p>
          <a class="btn" data-whatsapp
             data-msg="Olá! Quero agendar corte e barba.">
            Agendar combo
          </a>
        </article>

        <article class="card">
          <span class="icone">🎨</span>
          <h3>Pigmentação</h3>
          <p>Realce dos contornos e dos detalhes.</p>
          <a class="btn" data-whatsapp
             data-msg="Olá! Quero agendar pigmentação.">
            Agendar
          </a>
        </article>

        <article class="card">
          <span class="icone">✨</span>
          <h3>Alinhamento</h3>
          <p>Cuidado e controle do volume dos fios.</p>
          <a class="btn" data-whatsapp
             data-msg="Olá! Quero agendar alinhamento.">
            Agendar
          </a>
        </article>

      </div>
    </section>

    <section class="contato">
      <h2>Pronto para renovar o visual?</h2>
      <p>Entre em contato e consulte os horários disponíveis.</p>
      <a class="btn" data-whatsapp
         data-msg="Olá! Quais horários estão disponíveis?">
        Consultar horários
      </a>
    </section>

  </main>

  <footer>
    © Cleber Cabeleireiro • Iporá, Goiás
  </footer>

  <a class="whatsapp" data-whatsapp
     data-msg="Olá! Quero agendar um horário.">
    WhatsApp
  </a>

  <script>
    // Confira o número antes de publicar.
    const numeroWhatsApp = "5564984599854";

    document.querySelectorAll("[data-whatsapp]")
      .forEach(link => {
        const mensagem = link.dataset.msg || "Olá!";
        link.href = "https://wa.me/" + numeroWhatsApp +
          "?text=" + encodeURIComponent(mensagem);
        link.target = "_blank";
        link.rel = "noopener noreferrer";
      });

    const cards = document.querySelectorAll(".card");
    const movimento = window.matchMedia(
      "(hover: hover) and (pointer: fine) and " +
      "(prefers-reduced-motion: no-preference)"
    );

    cards.forEach(card => {
      card.addEventListener("mousemove", e => {
        if (!movimento.matches) return;

        const r = card.getBoundingClientRect();
        const x = (e.clientX - r.left) / r.width;
        const y = (e.clientY - r.top) / r.height;

        card.style.transform =
          "perspective(900px) rotateX(" +
          ((.5 - y) * 12) + "deg) rotateY(" +
          ((x - .5) * 12) + "deg) translateY(-5px)";
      });

      card.addEventListener("mouseleave", () => {
        card.style.transform = "";
      });
    });

    if ("IntersectionObserver" in window &&
        !window.matchMedia(
          "(prefers-reduced-motion: reduce)"
        ).matches) {
      const observer = new IntersectionObserver(
        entries => {
          entries.forEach(entry => {
            if (entry.isIntersecting) {
              entry.target.classList.add("visivel");
              observer.unobserve(entry.target);
            }
          });
        },
        { threshold: .08 }
      );

      cards.forEach(card => {
        card.classList.add("revelar");
        observer.observe(card);
      });
    }
  </script>

</body>
</html>
