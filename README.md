<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#000000">
<title>Aplicativo do Motorista</title>
<style>
  * { box-sizing: border-box; }
  body { font-family: Arial, Helvetica, sans-serif; margin: 0; background: #f4f4f9; color: #222; }
  .marca { background:#000; color:#fff; padding:18px 20px; display:flex; align-items:center; gap:12px; }
  .marca-icone { width:48px; height:48px; border-radius:14px; background:#fff; color:#000; display:grid; place-items:center; font-size:29px; font-weight:700; letter-spacing:-3px; }
  .marca-nome { font-size:25px; font-weight:700; letter-spacing:-1.5px; }
  .marca-sub { color:#bbb; font-size:12px; margin-top:2px; }
  nav { background:#333; color:white; padding:10px; display:flex; gap:5px; overflow-x:auto; }
  button.menu-btn { min-height:40px; padding:8px 12px; cursor:pointer; border:none; background:#555; color:white; border-radius:4px; font-size:12px; white-space:nowrap; }
  .tab-content { display:none; padding:20px; }
  .tab-content.active { display:block; }
  .container { background:white; padding:20px; border-radius:20px; width:100%; max-width:450px; margin:0 auto; box-shadow:0 10px 25px rgba(0,0,0,.12); }
  h2 { text-align:center; color:#333; }
  .input-group { margin-bottom:15px; }
  label { display:block; margin-bottom:5px; font-weight:bold; color:#555; }
  input, select { width:100%; padding:12px; border:1px solid #ddd; border-radius:8px; font-size:16px; }
  #mapa-container { width:100%; min-height:112px; background:#eee; margin-bottom:10px; border-radius:10px; display:flex; justify-content:space-around; align-items:center; gap:8px; border:2px dashed #6e8efb; transition:all .3s; position:relative; padding:12px 6px; }
  @keyframes pulsar-vargem { 0%{box-shadow:0 0 0 0 rgba(255,87,51,.7)} 70%{box-shadow:0 0 0 15px rgba(255,87,51,0)} 100%{box-shadow:0 0 0 0 rgba(255,87,51,0)} }
  @keyframes pulsar-dorandia { 0%{box-shadow:0 0 0 0 rgba(51,255,87,.7)} 70%{box-shadow:0 0 0 15px rgba(51,255,87,0)} 100%{box-shadow:0 0 0 0 rgba(51,255,87,0)} }
  @keyframes pulsar-pinheiral { 0%{box-shadow:0 0 0 0 rgba(51,87,255,.7)} 70%{box-shadow:0 0 0 15px rgba(51,87,255,0)} 100%{box-shadow:0 0 0 0 rgba(51,87,255,0)} }
  @keyframes pulsar-barra { 0%{box-shadow:0 0 0 0 rgba(255,51,168,.7)} 70%{box-shadow:0 0 0 15px rgba(255,51,168,0)} 100%{box-shadow:0 0 0 0 rgba(255,51,168,0)} }
  .piscando-vargem { border:3px solid #ff5733!important; background:#ffe6e1!important; animation:pulsar-vargem 1.5s infinite; }
  .piscando-dorandia { border:3px solid #33ff57!important; background:#e2ffe7!important; animation:pulsar-dorandia 1.5s infinite; }
  .piscando-pinheiral { border:3px solid #3357ff!important; background:#e0e7ff!important; animation:pulsar-pinheiral 1.5s infinite; }
  .piscando-barra { border:3px solid #ff33a8!important; background:#ffe0f1!important; animation:pulsar-barra 1.5s infinite; }
  .seta-indicador { position:absolute; top:-14px; font-size:24px; animation:pular-seta .8s infinite alternate; display:none; z-index:10; pointer-events:none; }
  @keyframes pular-seta { 0%{transform:translateY(0)} 100%{transform:translateY(-8px)} }
  .ponto { width:76px; height:76px; flex:0 0 76px; border-radius:50%; cursor:pointer; display:flex; align-items:center; justify-content:center; color:white; font-size:11px; line-height:1.15; text-align:center; font-weight:bold; position:relative; padding:6px; }
  #btnConfirmar, .btn-terminar-baixo { width:100%; min-height:48px; padding:13px; color:white; border:none; border-radius:8px; font-weight:bold; cursor:pointer; margin-bottom:10px; font-size:15px; }
  #btnConfirmar { background:#25a85a; }
  .btn-terminar-baixo { background:#dc3545; }
  .btn-terminar { padding:8px 10px; background:#dc3545; color:white; border:none; border-radius:4px; font-weight:bold; cursor:pointer; font-size:11px; }
  .tabela-wrap { overflow-x:auto; }
  table { width:100%; min-width:570px; border-collapse:collapse; margin-top:10px; background:white; }
  th, td { border:1px solid #ddd; padding:10px; text-align:left; font-size:13px; }
  th { background:#f2f2f2; }
  .aviso { max-width:450px; margin:0 auto 12px; color:#666; font-size:13px; line-height:1.45; }
  @media (max-width:420px) { .tab-content { padding:14px; } .container { padding:17px; } .ponto { width:68px;height:68px;flex-basis:68px;font-size:10px; } }
</style>
</head>
<body>
<header class="marca" aria-label="Identidade visual do aplicativo">
  <div class="marca-icone" aria-hidden="true">U</div>
  <div><div class="marca-nome">Uber</div><div class="marca-sub">Aplicativo do Motorista</div></div>
</header>
<nav aria-label="Navegação principal">
  <button class="menu-btn" type="button" onclick="showTab('solicitar')">Solicitar</button>
  <button class="menu-btn" type="button" onclick="showTab('corrida')">Rel. Corrida</button>
  <button class="menu-btn" type="button" onclick="showTab('navegacao')">Rel. Navegação</button>
</nav>
<div id="solicitar" class="tab-content active" style="display:block">
  <div class="container">
    <h2>Solicitar Corrida</h2>
    <div class="input-group"><label for="nomeCliente">👤 Seu Nome:</label><input type="text" id="nomeCliente" placeholder="Digite seu nome" autocomplete="name"></div>
    <div class="input-group"><label for="localizacaoCliente">📍 Sua Localização (Endereço):</label><input type="text" id="localizacaoCliente" placeholder="Digite onde você está"></div>
    <div id="mapa-container">
      <div id="setaIndicador" class="seta-indicador">⬇️</div>
      <div id="pontoBarra" class="ponto" style="background:#ff33a8" onclick="selecionar('Barra do Piraí / Região - R$ 50,00')">Barra do Piraí / Região</div>
      <div id="pontoVargem" class="ponto" style="background:#ff5733" onclick="selecionar('Vargem')">Vargem</div>
      <div id="pontoDorandia" class="ponto" style="background:#22b843" onclick="selecionar('Dorândia')">Dorândia</div>
      <div id="pontoPinheiral" class="ponto" style="background:#3357ff" onclick="selecionar('Pinheiral')">Pinheiral</div>
    </div>
    <p class="aviso">Toque em uma região para escolher o destino. A confirmação abre uma mensagem preparada no WhatsApp do número configurado.</p>
    <button id="btnConfirmar" type="button" onclick="processarCorrida()">Confirmar e Enviar</button>
    <button class="btn-terminar-baixo" type="button" onclick="terminarCorridaBaixo()">Terminar Corrida</button>
  </div>
</div>
<div id="corrida" class="tab-content">
  <h2>Relatório de Corrida</h2>
  <div class="tabela-wrap">
    <table id="tabelaCorrida">
      <thead><tr><th>Cliente</th><th>Destino</th><th>Valor</th><th>H. Solicitação</th><th>H. Término</th></tr></thead>
      <tbody></tbody>
    </table>
  </div>
</div>
<div id="navegacao" class="tab-content">
  <h2>Relatório de Navegação</h2>
  <div class="tabela-wrap">
    <table id="tabelaNavegacao">
      <thead><tr><th>Hora</th><th>Destino</th></tr></thead>
      <tbody></tbody>
    </table>
  </div>
</div>
<script>
  let ultimaLinhaId = null, ultimoNome = '', ultimoDestinoTexto = '', ultimoValorTexto = '', ultimaHoraSolicitacao = '';
  let regiaoSelecionada = 'Barra do Piraí / Região - R$ 50,00';
  const numeroMotorista = '5524999350830';

  function showTab(tabId) {
    document.querySelectorAll('.tab-content').forEach(tab => {
      tab.style.display = 'none';
      tab.classList.remove('active');
    });
    const tab = document.getElementById(tabId);
    if (tab) {
      tab.style.display = 'block';
      tab.classList.add('active');
    }
  }

  function pontoPara(valor) {
    const v = valor.toLowerCase();
    if (v.includes('vargem')) return ['pontoVargem', 'piscando-vargem'];
    if (v.includes('dorandia') || v.includes('dorândia')) return ['pontoDorandia', 'piscando-dorandia'];
    if (v.includes('pinheiral')) return ['pontoPinheiral', 'piscando-pinheiral'];
    return ['pontoBarra', 'piscando-barra'];
  }

  function apontarPara(valor) {
    const mapa = document.getElementById('mapa-container');
    const seta = document.getElementById('setaIndicador');
    mapa.classList.remove('piscando-vargem','piscando-dorandia','piscando-pinheiral','piscando-barra');
    const [id, classe] = pontoPara(valor);
    mapa.classList.add(classe);
    const ponto = document.getElementById(id);
    if (ponto) {
      const mr = mapa.getBoundingClientRect(), pr = ponto.getBoundingClientRect();
      const dx = (pr.left + pr.width / 2) - (mr.left + mr.width / 2);
      seta.style.left = `calc(50% + ${dx}px - 12px)`;
      seta.style.display = 'block';
    }
  }

  function selecionar(valor) {
    regiaoSelecionada = valor;
    apontarPara(valor);
  }

  function abrirWhatsApp(texto) {
    window.open(`https://wa.me/${numeroMotorista}?text=${encodeURIComponent(texto)}`, '_blank', 'noopener');
  }

  function processarCorrida() {
    const nome = document.getElementById('nomeCliente').value.trim();
    const local = document.getElementById('localizacaoCliente').value.trim();
    if (!nome || !local) {
      alert('⚠️ Preencha nome e localização!');
      return;
    }

    apontarPara(regiaoSelecionada);
    let destinoTexto = regiaoSelecionada, valorTexto = 'A combinar';
    if (regiaoSelecionada.includes(' - ')) {
      [destinoTexto, valorTexto] = regiaoSelecionada.split(' - ');
    }

    const horaSolicitacao = new Date().toLocaleTimeString();
    const idLinha = 'corrida_' + Date.now();
    ultimaLinhaId = idLinha;
    ultimoNome = nome;
    ultimoDestinoTexto = destinoTexto;
    ultimoValorTexto = valorTexto;
    ultimaHoraSolicitacao = horaSolicitacao;

    const linha = document.querySelector('#tabelaCorrida tbody').insertRow();
    linha.id = idLinha;
    [nome, destinoTexto, valorTexto, horaSolicitacao].forEach(texto => {
      const td = linha.insertCell();
      td.textContent = texto;
    });

    const fim = linha.insertCell();
    fim.className = 'celula-termino';
    const btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'btn-terminar';
    btn.textContent = 'Terminar';
    btn.addEventListener('click', () => terminarCorrida(idLinha, nome, destinoTexto, valorTexto, horaSolicitacao));
    fim.appendChild(btn);

    const navRow = document.querySelector('#tabelaNavegacao tbody').insertRow();
    navRow.insertCell().textContent = horaSolicitacao;
    navRow.insertCell().textContent = destinoTexto;

    const linkRota = `https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(local)}&destination=${encodeURIComponent(destinoTexto)}`;
    const mensagem = `*--- STATUS DA CORRIDA ---*
👤 *Cliente:* ${nome}
📍 *Local de Partida:* ${local}
🏁 *Destino:* ${destinoTexto}
💰 *Valor:* ${valorTexto}
⏱️ *Horário da Solicitação:* ${horaSolicitacao}
✅ *Status:* O motorista aceitou a corrida e já está a caminho!
🔗 *Acompanhe a rota:* ${linkRota}`;

    abrirWhatsApp(mensagem);
    alert('Corrida registrada! O mapa está piscando e a seta indica a região escolhida. Confira e envie a mensagem no WhatsApp.');
  }

  function terminarCorrida(idLinha, nome, destinoTexto, valorTexto, horaSolicitacao) {
    const horaTermino = new Date().toLocaleTimeString();
    const linha = document.getElementById(idLinha);
    if (linha) {
      const celula = linha.querySelector('.celula-termino');
      if (celula) celula.textContent = horaTermino;
    }

    const mensagem = `*--- CORRIDA FINALIZADA ---*
👤 *Cliente:* ${nome}
🏁 *Destino:* ${destinoTexto}
💰 *Valor:* ${valorTexto}
⏱️ *Horário da Solicitação:* ${horaSolicitacao}
🏁 *Horário do Término:* ${horaTermino}
✅ *Status:* Corrida concluída com sucesso!`;

    abrirWhatsApp(mensagem);
    alert('Corrida finalizada! Confira e envie a mensagem no WhatsApp.');
  }

  function terminarCorridaBaixo() {
    if (!ultimaLinhaId) {
      alert('⚠️ Nenhuma corrida ativa para terminar no momento!');
      return;
    }
    terminarCorrida(ultimaLinhaId, ultimoNome, ultimoDestinoTexto, ultimoValorTexto, ultimaHoraSolicitacao);
  }
</script>
</body>
</html>
```
