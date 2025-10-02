<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Conecta Vidas</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Tela inicial -->
  <div class="tela-inicial">
    <h1>Conecta Vidas</h1>
    <button id="btn-voluntario">Quero ajudar</button>
    <button id="btn-aprendiz">Quero aprender</button>
  </div>

  <!-- Tela de cadastro/login -->
  <div class="tela-cadastro" style="display:none;">
    <h2>Cadastro / Login</h2>
    <input type="email" placeholder="E-mail" id="email">
    <input type="password" placeholder="Senha" id="senha">
    <button id="btn-entrar">Entrar</button>
    <button id="btn-google">Entrar com Google</button>
  </div>

  <!-- Fluxo do voluntário -->
  <div class="tela-voluntario" style="display:none;">
    <h2>Questionário</h2>
    <div id="questionario"></div>
    <h2>Agenda de atividades</h2>
    <div id="agenda"></div>
  </div>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  background-color: #f2f2f2;
  text-align: center;
  margin: 0;
  padding: 0;
}

.tela-inicial, .tela-cadastro, .tela-voluntario {
  padding: 50px 20px;
}

button {
  display: block;
  margin: 15px auto;
  padding: 15px 30px;
  font-size: 18px;
  border: none;
  border-radius: 10px;
  background-color: #4CAF50; /* Cor principal da sua logo */
  color: white;
  cursor: pointer;
  transition: background 0.3s;
}

button:hover {
  background-color: #45a049;
}

input {
  display: block;
  margin: 10px auto;
  padding: 10px;
  font-size: 16px;
  width: 80%;
  max-width: 300px;
}

video {
  margin-top: 15px;
  border: 2px solid #4CAF50;
  border-radius: 10px;
}
// Seleção de elementos
const btnVoluntario = document.getElementById('btn-voluntario');
const btnAprendiz = document.getElementById('btn-aprendiz');
const telaInicial = document.querySelector('.tela-inicial');
const telaCadastro = document.querySelector('.tela-cadastro');
const telaVoluntario = document.querySelector('.tela-voluntario');
const questionario = document.getElementById('questionario');
const agenda = document.getElementById('agenda');

// Mostrar tela de cadastro após escolher tipo
btnVoluntario.addEventListener('click', () => {
  telaInicial.style.display = 'none';
  telaCadastro.style.display = 'block';
});
btnAprendiz.addEventListener('click', () => {
  telaInicial.style.display = 'none';
  telaCadastro.style.display = 'block';
});

// Entrar → mostra fluxo do voluntário
document.getElementById('btn-entrar').addEventListener('click', () => {
  telaCadastro.style.display = 'none';
  telaVoluntario.style.display = 'block';
  carregarQuestionario();
  carregarAgenda();
});

// Função para exibir questionário de exemplo
function carregarQuestionario() {
  questionario.innerHTML = `
    <p>Qual área você tem interesse?</p>
    <label><input type="checkbox"> Educação</label><br>
    <label><input type="checkbox"> Cultura</label><br>
    <label><input type="checkbox"> Saúde</label><br>
    <p>Qual horário você pode ajudar?</p>
    <label><input type="checkbox"> Manhã</label><br>
    <label><input type="checkbox"> Tarde</label><br>
    <label><input type="checkbox"> Noite</label>
  `;
}

// Função para exibir agenda com videoaula de exemplo
function carregarAgenda() {
  agenda.innerHTML = `
    <h3>Aula de Exemplo</h3>
    <p><strong>Nome:</strong> Introdução à Programação</p>
    <p><strong>Dia:</strong> Segunda-feira</p>
    <p><strong>Horário:</strong> 14:00 - 15:30</p>

    <!-- Player de vídeo -->
    <video width="320" height="240" controls>
      <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
      Seu navegador não suporta o elemento de vídeo.
    </video>

    <br><button>Inscrever-se</button>
  `;

  const btnInscrever = agenda.querySelector('button');
  btnInscrever.addEventListener('click', () => {
    alert('Você se inscreveu na aula de Introdução à Programação! 🎉');
  });
}
