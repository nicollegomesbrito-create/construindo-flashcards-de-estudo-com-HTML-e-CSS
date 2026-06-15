# construindo-flashcards-de-estudo-com-HTML-e-CSS<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Meu Linktree - Tudo em Um</title>
  
  <style>
    /* ==============================================
       1. O RESET UNIVERSAL (A base de tudo!)
       ============================================== */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    /* ==============================================
       2. ESTILO DA PÁGINA (FUNDO)
       ============================================== */
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #0f172a; /* Azul escuro moderno */
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh; /* Faz a página ocupar a altura inteira da tela */
    }

    /* ==============================================
       3. O CARD PRINCIPAL (A caixa maior)
       ============================================== */
    .card {
      background-color: #1e293b; /* Fundo do card ligeiramente mais claro */
      width: 100%;
      max-width: 350px; /* Largura máxima da caixa */
      padding: 30px; /* Recheio interno para desencostar do conteúdo */
      border-radius: 16px; /* Borda arredondada */
      text-align: center;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
    }

    /* ==============================================
       4. ELEMENTOS DO PERFIL
       ============================================== */
    .avatar {
      width: 90px;
      height: 90px;
      border-radius: 50%; /* Faz a imagem ficar redonda */
      border: 3px solid #38bdf8; /* Moldura azul clara */
      margin-bottom: 15px; /* Margem externa para empurrar o texto de baixo */
    }

    h1 {
      font-size: 22px;
      margin-bottom: 5px;
    }

    h2 {
      font-size: 14px;
      color: #94a3b8; /* Texto secundário cinza */
      font-weight: 400;
      margin-bottom: 25px; /* Empurra os botões para baixo */
    }

    /* ==============================================
       5. OS BOTÕES DE LINKS
       ============================================== */
    .links-container {
      display: flex;
      flex-direction: column;
      gap: 12px; /* Cria um espaçamento automático e igual entre as caixas */
    }

    .link-btn {
      display: block;
      background-color: #334155;
      color: #f8fafc;
      text-decoration: none; /* Remove o sublinhado padrão de links */
      font-weight: 600;
      
      /* Graças ao border-box, esse padding de 14px não vai fazer o botão 
         estourar para fora do card, ele cresce apenas para dentro! */
      padding: 14px; 
      
      border-radius: 8px;
      transition: background 0.2s, transform 0.2s;
    }

    /* Efeito visual quando passa o mouse por cima do botão */
    .link-btn:hover {
      background-color: #38bdf8;
      color: #0f172a;
      transform: translateY(-2px); /* Dá um leve efeito de flutuar */
    }
  </style>
</head>
<body>

  <main class="card">
    <img class="avatar" src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=150" alt="Foto de Perfil">
    
    <h1>Seu Nome</h1>
    <h2>Desenvolvedor Front-End</h2>
    
    <div class="links-container">
      <a href="#" class="link-btn">GitHub</a>
      <a href="#" class="link-btn">LinkedIn</a>
      <a href="#" class="link-btn">Meu Portfólio</a>
    </div>
  </main>

</body>
</html>
