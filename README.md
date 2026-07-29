      width: 100%
      margin-top; 10px;
      }
      table{
      width: 100%;
      margin-top:20px;
      border-collapse;
      }
      table, th, td{
      border: 1px solid #ccc;
      text-align: center;
      }
      th, td{
      padding: 10px;
      }
      .delete{
      background: red;
      padding: 5px;
      color: white;
      cursor: pointer;
      border: none;
      }

  </style>
</head>
<body>
<div class="container">
<h1>Controle de Estoque</h1>

<input type="text" id="produto" placeholder="Nome do produto">
<input type="number" id="quantidade" placeholder="quantidade">

<button onclick="adicionarProduto()">Adicionar Produto</button>

<table>
<thead>
<tr>
  <th>Produto</th>
  <th>Quantidade</th>
  <th>Ação</th>
</tr>
</thead>
<tbody id="tabelaEstoque"></tbody>
</table>
<div>

<script>
  let estoque = JSON.parse(localStorage.getltem("estoque")) || [];
  
  function salvar() {
    localStorage.setItem("estoque", JSON.stringify(estoque));
  }
  function renderizar(){
    let tabela = document.getElementByld("tabelaEstoque");
    tabela.innerHTML = "";

    estoque.forEach((item, index) => {
      tabela.innerHTML +=`
        <tr>
        <td>${item.nome}</td>
                    <td>${item.quantidade}</td>
                    <td><button class="delete" onclick="remover(${index})">X</button></td>
                    </tr>
                    `;
    });
  }
  function adicionarProduto(){
    let nome = document.getElementByld("produto").value;

    if (nome === "" || quantidade ===""){
      alert("Preencha todos os campos!");
    }

    estoque.push({nome,quantidade});
    salvar();
    renderizar();
    document.getElementByld("produto").value = "";
document.getElementByld("quantidade").value ="";
  }
  function remover(index) {
    estoque.splice(index, 1);
    salvar();
  
  renderizar();
  }

  renderizar();
</script>

<body>
<html>
