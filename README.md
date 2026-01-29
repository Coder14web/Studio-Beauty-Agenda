<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Studio Beauty</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f5f5f5; margin:0; padding:20px; }
    h1 { text-align:center; }
    .container { max-width:900px; margin:0 auto; background:#fff; padding:20px; border-radius:8px; box-shadow:0 4px 10px rgba(0,0,0,.1); }
    form { display:grid; grid-template-columns: repeat(auto-fit,minmax(180px,1fr)); gap:10px; margin-bottom:20px; }
    input, button { padding:10px; font-size:14px; }
    button { cursor:pointer; background:#111; color:#fff; border:none; border-radius:4px; }
    button:hover { opacity:.9; }
    table { width:100%; border-collapse:collapse; }
    th, td { padding:10px; border-bottom:1px solid #ddd; text-align:left; }
    th { background:#eee; }
    .delete { background:#c0392b; }
  </style>
</head>
<body>
  <div class="container">
    <h1>Agenda do Salão</h1><form id="agendaForm">
  <input type="text" id="cliente" placeholder="Nome do cliente" required />
  <input type="text" id="servico" placeholder="Serviço" required />
  <input type="date" id="data" required />
  <input type="time" id="hora" required />
  <button type="submit">Adicionar</button>
</form>

<table>
  <thead>
    <tr>
      <th>Cliente</th>
      <th>Serviço</th>
      <th>Data</th>
      <th>Hora</th>
      <th>Ação</th>
    </tr>
  </thead>
  <tbody id="lista"></tbody>
</table>

  </div>  <script>
    const form = document.getElementById('agendaForm');
    const lista = document.getElementById('lista');

    let agendamentos = JSON.parse(localStorage.getItem('agendamentos')) || [];

    function salvar() {
      localStorage.setItem('agendamentos', JSON.stringify(agendamentos));
      renderizar();
    }

    function renderizar() {
      lista.innerHTML = '';
      agendamentos.forEach((item, index) => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${item.cliente}</td>
          <td>${item.servico}</td>
          <td>${item.data}</td>
          <td>${item.hora}</td>
          <td><button class="delete" onclick="remover(${index})">Excluir</button></td>
        `;
        lista.appendChild(tr);
      });
    }

    function remover(index) {
      agendamentos.splice(index, 1);
      salvar();
    }

    form.addEventListener('submit', e => {
      e.preventDefault();
      agendamentos.push({
        cliente: cliente.value,
        servico: servico.value,
        data: data.value,
        hora: hora.value
      });
      form.reset();
      salvar();
    });

    renderizar();
  </script></body>
</html>

<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Agenda do Salão</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f5f5f5; margin:0; padding:20px; }
    h1 { text-align:center; }
    .container { max-width:900px; margin:0 auto; background:#fff; padding:20px; border-radius:8px; box-shadow:0 4px 10px rgba(0,0,0,.1); }
    form { display:grid; grid-template-columns: repeat(auto-fit,minmax(180px,1fr)); gap:10px; margin-bottom:20px; }
    input, button { padding:10px; font-size:14px; }
    button { cursor:pointer; background:#111; color:#fff; border:none; border-radius:4px; }
    button:hover { opacity:.9; }
    table { width:100%; border-collapse:collapse; }
    th, td { padding:10px; border-bottom:1px solid #ddd; text-align:left; }
    th { background:#eee; }
    .delete { background:#c0392b; }
  </style>
</head>
<body>
  <div class="container">
    <div id="adminLogin">
      <h2>Área do Dono(a)</h2>
      <input type="password" id="senhaAdmin" placeholder="Senha do dono(a)" />
      <button onclick="loginAdmin()">Entrar</button>
      <hr />
    </div><div id="adminArea" style="display:none;">
<h1>Agenda do Salão</h1>

<form id="agendaForm">
  <input type="text" id="cliente" placeholder="Nome do cliente" required />
  <input type="text" id="servico" placeholder="Serviço" required />
  <input type="date" id="data" required />
  <input type="time" id="hora" required />
  <button type="submit">Adicionar</button>
</form>

<table>
  <thead>
    <tr>
      <th>Cliente</th>
      <th>Serviço</th>
      <th>Data</th>
      <th>Hora</th>
      <th>Ação</th>
    </tr>
  </thead>
  <tbody id="lista"></tbody>
</table>

  </div>  </div>  <script>
    const form = document.getElementById('agendaForm');
    const lista = document.getElementById('lista');

    let agendamentos = JSON.parse(localStorage.getItem('agendamentos')) || [];

    function salvar() {
      localStorage.setItem('agendamentos', JSON.stringify(agendamentos));
      renderizar();

    const SENHA_ADMIN = "studiobeauty";

    function loginAdmin() {
      const senha = document.getElementById('senhaAdmin').value;
      if (senha === SENHA_ADMIN) {
        document.getElementById('adminLogin').style.display = 'none';
        document.getElementById('adminArea').style.display = 'block';
      } else {
        alert('Senha incorreta');
      }
    }
    }

    function renderizar() {
      lista.innerHTML = '';
      agendamentos.forEach((item, index) => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${item.cliente}</td>
          <td>${item.servico}</td>
          <td>${item.data}</td>
          <td>${item.hora}</td>
          <td><button class="delete" onclick="remover(${index})">Excluir</button></td>
        `;
        lista.appendChild(tr);
      });
    }

    function remover(index) {
      agendamentos.splice(index, 1);
      salvar();
    }

    form.addEventListener('submit', e => {
      e.preventDefault();
      agendamentos.push({
        cliente: cliente.value,
        servico: servico.value,
        data: data.value,
        hora: hora.value
      });
      form.reset();
      salvar();
    });

    renderizar();
  </script></body>
</html>
