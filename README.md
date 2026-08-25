<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu blog tech</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <h1>Meu blog tech</h1>
        <p>Vou compartilhar conhecimentos sobre tecnologia e programação</p>
    </header>

    <main class="container">
        <!-- Card 1 -->
        <article class="card">
            <div class="icon">📖</div>
            <h2>Meu primeiro post</h2>
            <p class="author">Por: André Dutra</p>
            <p class="text">Boas-vindas ao meu novo blog! Aqui vou compartilhar dicas de programação e curiosidades da área de tecnologia.</p>
            <div class="reactions">
                <button class="reaction-btn" onclick="addReaction(this)">❤️ <span>0</span></button>
                <button class="reaction-btn" onclick="addReaction(this)">🔥 <span>0</span></button>
            </div>
        </article>

        <!-- Card 2 -->
        <article class="card">
            <div class="icon">🌐</div>
            <h2>A quantidade de dados no mundo é surreal</h2>
            <p class="author">Por: André Dutra</p>
            <p class="text">Estima-se que 90% de todos os dados existentes no mundo hoje foram gerados apenas nos últimos dois anos. Vivemos em uma verdadeira explosão de informação que não para de acelerar.</p>
            <p class="source">Fonte: Jornal Opção</p>
            <div class="reactions">
                <button class="reaction-btn" onclick="addReaction(this)">❤️ <span>0</span></button>
                <button class="reaction-btn" onclick="addReaction(this)">🔥 <span>0</span></button>
            </div>
        </article>

        <!-- Card 3 -->
        <article class="card">
            <div class="icon">📦</div>
            <h2>O primeiro mouse não era de plástico</h2>
            <p class="author">Por: André Dutra</p>
            <p class="text">Antes do design ergonômico e das luzes RGB, o primeiro mouse do mundo foi construído em madeira! Criado por Douglas Engelbart em 1964, ele tinha o formato de uma caixa quadrada e apenas um botão.</p>
            <p class="source">Fonte: TecMundo</p>
            <div class="reactions">
                <button class="reaction-btn" onclick="addReaction(this)">❤️ <span>0</span></button>
                <button class="reaction-btn" onclick="addReaction(this)">🔥 <span>0</span></button>
            </div>
        </article>
    </main>

    <script src="script.js"></script>
</body>
</html>
