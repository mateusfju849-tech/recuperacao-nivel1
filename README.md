# recuperacao-nivel1
Minha página pessoal em HTML
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Página pessoal de Mateus Santana.">
  <title>Mateus Santana | Página pessoal</title>
  <style>
    :root {
      --bg: #f3f5f9;
      --surface: #ffffff;
      --text: #202638;
      --muted: #5e687c;
      --accent: #2457a7;
      --accent-soft: #e8effb;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
      color: var(--text);
      background: var(--bg);
    }
    header {
      padding: 52px 20px 42px;
      text-align: center;
      color: white;
      background: linear-gradient(135deg, #172b4d, #2457a7);
    }
    header h1 { margin: 0; font-size: clamp(2rem, 6vw, 3rem); }
    header p { margin: 8px 0 0; color: #e5edff; }
    main { width: min(900px, calc(100% - 32px)); margin: 28px auto; }
    section {
      margin: 18px 0;
      padding: 26px;
      border-radius: 16px;
      background: var(--surface);
      box-shadow: 0 5px 22px rgba(24, 42, 74, .07);
    }
    h2 { margin-top: 0; color: var(--accent); }
    .about {
      display: flex;
      align-items: center;
      gap: 22px;
    }
    .profile {
      width: 116px;
      height: 116px;
      flex: 0 0 116px;
      border-radius: 50%;
      background: var(--accent-soft);
    }
    ul { padding-left: 22px; }
    li { margin: 7px 0; }
    a { color: var(--accent); font-weight: bold; }
    .github-link {
      display: inline-block;
      margin-top: 4px;
      padding: 10px 16px;
      border-radius: 9px;
      color: white;
      background: var(--accent);
      text-decoration: none;
    }
    footer { padding: 20px; text-align: center; color: var(--muted); }
    @media (max-width: 560px) {
      .about { flex-direction: column; text-align: center; }
      section { padding: 21px; }
    }
  </style>
</head>
<body>
  <header>
    <h1>Mateus Santana</h1>
    <p>Bem-vindo à minha página pessoal!</p>
  </header>

  <main>
    <section class="about">
      <img class="profile"
           src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'%3E%3Crect width='120' height='120' rx='60' fill='%23e8effb'/%3E%3Ccircle cx='60' cy='43' r='22' fill='%232457a7'/%3E%3Cpath d='M18 112c4-27 20-41 42-41s38 14 42 41' fill='%232457a7'/%3E%3C/svg%3E"
           alt="Ilustração de perfil de Mateus Santana">
      <div>
        <h2>Sobre mim</h2>
        <p>Meu nome é Mateus Santana. Tenho interesse em Recursos Humanos e estou em constante aprendizado. Gosto de aprender coisas novas, trabalhar em equipe e desenvolver minhas habilidades. Também estou conhecendo a área de tecnologia e aprendendo a criar páginas para a internet.</p>
      </div>
    </section>

    <section>
      <h2>Minhas habilidades</h2>
      <ul>
        <li>Comunicação e trabalho em equipe.</li>
        <li>Organização e atenção aos detalhes.</li>
        <li>Noções de Recrutamento e Seleção.</li>
        <li>Conhecimentos básicos de Excel.</li>
        <li>Aprendizado inicial de HTML.</li>
      </ul>
    </section>

    <section>
      <h2>Meus objetivos</h2>
      <p>Meu objetivo é continuar estudando, ampliar meus conhecimentos em tecnologia e Recursos Humanos e conquistar novas oportunidades para crescer pessoal e profissionalmente.</p>
    </section>

    <section>
      <h2>Meu GitHub</h2>
      <p>Conheça meu perfil e meus projetos:</p>
      <!-- IMPORTANTE: troque SEU-USUARIO pelo seu nome de usuário real do GitHub. -->
      <a class="github-link" href="https://github.com/SEU-USUARIO" target="_blank" rel="noopener noreferrer">Acessar meu GitHub</a>
    </section>
  </main>

  <footer>
    <p>© 2026 Mateus Santana — Página criada para atividade de HTML.</p>
  </footer>
</body>
</html>
