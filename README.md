<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Organização Financeira</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #0f172a;
    color: #fff;
    padding: 20px;
  }
  h1 { text-align: center; }
  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
  }
  th, td {
    border: 1px solid #334155;
    padding: 8px;
    text-align: center;
  }
  th { background: #1e293b; }
  input, select {
    width: 100%;
    padding: 5px;
    background: #020617;
    color: #fff;
    border: 1px solid #334155;
  }
  button {
    padding: 8px;
    background: #22c55e;
    border: none;
    cursor: pointer;
  }
  .resumo {
    margin-top: 20px;
    background: #020617;
    padding: 15px;
  }
  .meta {
    background: #1e293b;
    height: 20px;
    margin-top: 5px;
  }
  .progresso {
    background: #22c55e;
    height: 100%;
    width: 0%;
  }
</style>
</head>
<body>

<h1>💰 Organização Financeira</h1>

<table id="tabela">
  <tr>
    <th>Descrição</th>
    <th>Categoria</th>
    <th>Valor (R$)</th>
    <th>Ação</th>
  </tr>
</table>

<button onclick="adicionarLinha()">➕ Adicionar</button>

<div class="resumo">
  <p><strong>Saldo Total:</strong> R$ <span id="saldo">0</span></p>

  <p><strong>Meta:</strong></p>
  <input type="number" id="meta" oninput="salvarTudo()">

  <div class="meta">
    <div class="progresso" id="progresso"></div>
  </div>
  <p id="percentual">0%</p>
</div>

<script>
function salvarTudo() {
  const linhas = [];
  document.querySelectorAll("#tabela tr").forEach((tr, i) => {
    if (i === 0) return;
    const inputs = tr.querySelectorAll("input, select");
    linhas.push({
      descricao: inputs[0].value,
      categoria: inputs[1].value,
      valor: inputs[2].value
    });
  });

  localStorage.setItem("dadosFinanceiros", JSON.stringify(linhas));
  localStorage.setItem("metaFinanceira", document.getElementById("meta").value);
  calcular();
}

function carregarTudo() {
  const dados = JSON.parse(localStorage.getItem("dadosFinanceiros") || "[]");
  const meta = localStorage.getItem("metaFinanceira") || 5000;
  document.getElementById("meta").value = meta;

  dados.forEach(d => {
    adicionarLinha(d.descricao, d.categoria, d.valor);
  });

  calcular();
}

function adicionarLinha(desc = "", cat = "Outros", val = "") {
  const tabela = document.getElementById("tabela");
  const linha = tabela.insertRow();

  linha.innerHTML = `
    <td><input value="${desc}" oninput="salvarTudo()"></td>
    <td>
      <select onchange="salvarTudo()">
        <option ${cat=="Receita"?"selected":""}>Receita</option>
        <option ${cat=="Moradia"?"selected":""}>Moradia</option>
        <option ${cat=="Alimentação"?"selected":""}>Alimentação</option>
        <option ${cat=="Lazer"?"selected":""}>Lazer</option>
        <option ${cat=="Outros"?"selected":""}>Outros</option>
      </select>
    </td>
    <td><input type="number" value="${val}" oninput="salvarTudo()"></td>
    <td><button onclick="remover(this)">❌</button></td>
  `;
}

function remover(btn) {
  btn.parentElement.parentElement.remove();
  salvarTudo();
}

function calcular() {
  let total = 0;
  document.querySelectorAll("table input[type='number']").forEach(campo => {
    total += Number(campo.value || 0);
  });

  document.getElementById("saldo").innerText = total.toFixed(2);

  const meta = Number(document.getElementById("meta").value || 1);
  const progresso = Math.min((total / meta) * 100, 100);

  document.getElementById("progresso").style.width = progresso + "%";
  document.getElementById("percentual").innerText = progresso.toFixed(1) + "%";
}

carregarTudo();
</script>

</body>
</html>
