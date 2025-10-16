
---

# HTML (para página de projeto)

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Adivinhe o Número — Projeto</title>
  <meta name="description" content="Adivinhe o Número: jogo simples em JavaScript onde o jogador tenta adivinhar um número aleatório com o menor número de tentativas." />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main>
    <header>
      <h1>Adivinhe o Número 🎯</h1>
      <p class="subtitle">Um jogo simples em HTML, CSS e JavaScript — perfeito para aprender lógica e DOM.</p>
    </header>

    <section id="overview" aria-labelledby="overview-title">
      <h2 id="overview-title">Visão geral</h2>
      <p>
        O jogo gera um número secreto e o jogador tenta adivinhá-lo. A cada palpite, o jogo informa se o número é maior ou menor.
        O objetivo é acertar com o menor número de tentativas.
      </p>
    </section>

    <section id="features" aria-labelledby="features-title">
      <h2 id="features-title">Funcionalidades</h2>
      <ul>
        <li>Geração aleatória do número secreto (ex: 1–100)</li>
        <li>Feedback imediato: "Muito alto", "Muito baixo", "Acertou!"</li>
        <li>Contador de tentativas</li>
        <li>Botão para reiniciar o jogo</li>
        <li>Níveis de dificuldade (opcional)</li>
      </ul>
    </section>

    <section id="how-to-play" aria-labelledby="how-to-play-title">
      <h2 id="how-to-play-title">Como jogar</h2>
      <ol>
        <li>Abra <code>index.html</code> no navegador.</li>
        <li>Digite um número no campo de palpite e confirme.</li>
        <li>Receba a dica e continue até acertar.</li>
      </ol>
    </section>

    <section id="run" aria-labelledby="run-title">
      <h2 id="run-title">Como executar</h2>
      <pre><code>git clone https://github.com/seu-usuario/adivinhe-o-numero.git
cd adivinhe-o-numero
# Abra index.html no navegador</code></pre>
      <p>Para desenvolvimento, recomenda-se usar o <em>Live Server</em> do VSCode para recarregar automaticamente.</p>
    </section>

    <section id="improvements" aria-labelledby="improvements-title">
      <h2 id="improvements-title">Possíveis melhorias</h2>
      <p>Salvar recordes no <code>localStorage</code>, adicionar efeitos sonoros, modos adicionais e acessibilidade aprimorada.</p>
    </section>

    <footer>
      <p>Autor: <strong>Seu Nome</strong> — <a href="mailto:contato@exemplo.com">contato@exemplo.com</a></p>
      <p>Licença: MIT</p>
    </footer>
  </main>
  <script src="app.js"></script>
</body>
</html>

