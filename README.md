<IDOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Vai de Barra — Motorista particular</title>
  <meta name="description" content="Peça sua corrida em Barra do Piraí e região pelo WhatsApp. Veja o mapa e informe origem e destino.">
  <meta property="og:type" content="website">
  <meta property="og:title" content="Vai de Barra — Corridas em Barra do Piraí">
  <meta property="og:description" content="Solicite sua corrida em Barra do Piraí e região pelo WhatsApp.">
  <meta property="og:image" content="https://site.zapia.com/_z/og.png">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:image" content="https://site.zapia.com/_z/og.png">
  <link rel="manifest" href="https://site.zapia.com/yolxlxuc/manifest.webmanifest">
  <meta name="theme-color" content="#10131a">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="default">
  <meta name="apple-mobile-web-app-title" content="Vai de Barra">
  <link rel="apple-touch-icon" href="https://site.zapia.com/yolxlxuc/apple-touch-icon.png">
  <style>
    :root { color-scheme: dark; --bg: #10131a; --card: #191e28; --muted: #a6adbb; --lime: #c9f31d; --line: #2b3240; }
    * { box-sizing: border-box; }
    body { margin: 0; background: radial-gradient(ellipse at top right, #27321a 0, transparent 36%), var(--bg); color: #f7f8fa; font: 16px/1.5 system-ui, -apple-system, Segoe UI, sans-serif; }
    .wrap { max-width: 700px; margin: auto; padding: 22px 16px 40px; }
    .top { display: flex; align-items: center; gap: 12px; margin: 8px 0 26px; }
    .logo { height: 44px; width: 44px; border-radius: 14px; background: var(--lime); color: #111; font-size: 25px; font-weight: 900; display: grid; place-items: center; }
    .brand { font-weight: 800; font-size: 18px; letter-spacing: -.4px; }
    .brand small { display: block; font-size: 12px; color: var(--muted); font-weight: 500; letter-spacing: 0; }
    .pill { margin-left: auto; border: 1px solid #3b4430; border-radius: 99px; padding: 6px 10px; font-size: 12px; color: var(--lime); }
    h1 { font-size: clamp(30px, 8vw, 48px); line-height: 1.04; letter-spacing: -1.8px; margin: 0 0 12px; max-width: 560px; }
    h1 span { color: var(--lime); }
    .intro { color: var(--muted); margin: 0 0 22px; }
    .panel { background: var(--card); border: 1px solid var(--line); border-radius: 22px; padding: 19px; margin: 16px 0; }
    .panel h2 { font-size: 18px; margin: 0 0 14px; }
    .fields { display: grid; gap: 10px; }
    .field { display: flex; align-items: center; gap: 12px; background: #11151d; border: 1px solid #303746; border-radius: 14px; padding: 0 13px; min-height: 56px; }
    .dot { width: 10px; height: 10px; border-radius: 50%; background: var(--lime); flex: none; }
    .dot.end, .dot.nome { background: #f4f5f7; }
    .field input { font: inherit; color: white; background: transparent; border: 0; outline: 0; width: 100%; min-width: 0; }
    .field input::placeholder { color: #929aaa; }
    .cta { display: flex; align-items: center; justify-content: center; text-align: center; text-decoration: none; background: var(--lime); color: #111; border-radius: 14px; min-height: 54px; padding: 12px 16px; font-weight: 800; margin-top: 13px; }
    .cta:focus, .field:focus-within { outline: 2px solid white; outline-offset: 2px; }
    .hint { font-size: 13px; color: var(--muted); margin: 11px 2px 0; }
    .erro { display: none; font-size: 14px; font-weight: 700; color: #ffb3c1; background: #3a1620; border: 1px solid #7a2438; border-radius: 12px; padding: 10px 12px; margin: 12px 0 0; }
    .erro.visivel { display: block; }
    .destinos-label { font-size: 14px; font-weight: 750; margin: 16px 2px 0; }
    #mapa-container { position: relative; margin-top: 34px; padding: 16px 8px; background: #11151d; border: 2px dashed #6e8efb; border-radius: 16px; transition: border-color .3s, background-color .3s; }
    .pontos { display: flex; flex-wrap: wrap; justify-content: space-around; gap: 14px 8px; }
    .ponto { width: 96px; height: 96px; border-radius: 50%; border: 3px solid transparent; cursor: pointer; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px; color: white; font: inherit; font-size: 12px; line-height: 1.2; text-align: center; font-weight: 800; position: relative; padding: 8px; opacity: .82; }
    .ponto small { font-size: 11px; font-weight: 750; opacity: .95; }
    .ponto:focus-visible { outline: 2px solid white; outline-offset: 3px; }
    .ponto.selecionado { opacity: 1; border-color: #fff; }
    #pontoBarra { background: #ff33a8; }
    #pontoVargem { background: #ff5733; }
    #pontoDorandia { background: #33ff57; color: #06330f; }
    #pontoPinheiral { background: #3357ff; }
    .seta-indicador { position: absolute; top: -38px; left: 50%; font-size: 24px; animation: pular-seta .8s infinite alternate; display: none; z-index: 10; pointer-events: none; }
    @keyframes pular-seta { 0% { transform: translateY(0); } 100% { transform: translateY(-8px); } }
    @keyframes pulsar-cidade { 0% { box-shadow: 0 0 0 0 rgba(var(--pulse), .7); } 70% { box-shadow: 0 0 0 15px rgba(var(--pulse), 0); } 100% { box-shadow: 0 0 0 0 rgba(var(--pulse), 0); } }
    .piscando-barra { --pulse: 255, 51, 168; border-color: #ff33a8 !important; animation: pulsar-cidade 1.5s infinite; }
    .piscando-vargem { --pulse: 255, 87, 51; border-color: #ff5733 !important; animation: pulsar-cidade 1.5s infinite; }
    .piscando-dorandia { --pulse: 51, 255, 87; border-color: #33ff57 !important; animation: pulsar-cidade 1.5s infinite; }
    .piscando-pinheiral { --pulse: 51, 87, 255; border-color: #3357ff !important; animation: pulsar-cidade 1.5s infinite; }
    .ponto.selecionado.piscando-barra, .ponto.selecionado.piscando-vargem, .ponto.selecionado.piscando-dorandia, .ponto.selecionado.piscando-pinheiral { border-color: #fff !important; }
    .resumo-destino { font-size: 14px; color: var(--muted); margin: 12px 2px 0; }
    .resumo-destino strong { color: #f7f8fa; }
    .btn-terminar-baixo { display: flex; align-items: center; justify-content: center; text-align: center; text-decoration: none; width: 100%; min-height: 54px; padding: 12px 16px; background: #dc3545; color: white; border: 0; border-radius: 14px; font: inherit; font-weight: 800; cursor: pointer; margin-top: 10px; }
    .btn-terminar-baixo.inativo { background: #4a2b31; color: #c9a7ad; }
    .abas { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; }
    .aba-btn { font: inherit; font-size: 14px; font-weight: 750; cursor: pointer; border: 1px solid #303746; background: #11151d; color: var(--muted); border-radius: 99px; padding: 8px 14px; }
    .aba-btn.ativa { background: var(--lime); border-color: var(--lime); color: #111; }
    .rel-vazio { color: var(--muted); font-size: 14px; margin: 0; }
    .rel-lista { display: grid; gap: 10px; }
    .rel-item { background: #11151d; border: 1px solid var(--line); border-radius: 14px; padding: 13px; font-size: 14px; color: var(--muted); overflow-wrap: anywhere; }
    .rel-item strong { color: #f7f8fa; }
    .rel-item .linha { display: block; }
    .btn-terminar { font: inherit; font-size: 13px; font-weight: 800; cursor: pointer; margin-top: 9px; padding: 8px 12px; background: #dc3545; color: white; border: 0; border-radius: 8px; }
    .map { height: 310px; width: 100%; border: 0; border-radius: 16px; background: #202633; display: block; }
    .map-wrap { position: relative; overflow: hidden; border-radius: 16px; border: 2px solid transparent; }
    .tracker { position: absolute; left: 50%; top: 52%; transform: translate(-50%, -50%); z-index: 2; display: grid; justify-items: center; gap: 5px; pointer-events: none; }
    .tracker-icon { width: 48px; height: 48px; border-radius: 50%; display: grid; place-items: center; background: var(--lime); color: #111; font-size: 24px; border: 3px solid #fff; box-shadow: 0 0 0 0 rgba(201, 243, 29, .75); animation: tracker-pulse 1.5s infinite; }
    .tracker-label { background: #10131aee; border: 1px solid var(--lime); border-radius: 99px; color: #fff; font-size: 12px; font-weight: 750; padding: 5px 9px; white-space: nowrap; }
    @keyframes tracker-pulse { 0% { box-shadow: 0 0 0 0 rgba(201, 243, 29, .75); opacity: 1; } 70% { box-shadow: 0 0 0 16px rgba(201, 243, 29, 0); opacity: .72; } 100% { box-shadow: 0 0 0 0 rgba(201, 243, 29, 0); opacity: 1; } }
    @media (prefers-reduced-motion: reduce) { .tracker-icon, .seta-indicador, .piscando-barra, .piscando-vargem, .piscando-dorandia, .piscando-pinheiral { animation: none; } }
    .contact { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
    .contact p { margin: 0; color: var(--muted); }
    .contact strong { color: white; display: block; }
    .contact a { color: var(--lime); font-weight: 750; text-decoration: none; white-space: nowrap; }
    .steps { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
    .step { background: #11151d; border: 1px solid var(--line); padding: 13px; border-radius: 14px; font-size: 13px; color: var(--muted); }
    .step b { color: #f7f8fa; display: block; font-size: 14px; margin-bottom: 4px; }
    .n { color: var(--lime); font-size: 12px; font-weight: 800; }
    .fine { font-size: 12px; color: #8991a0; text-align: center; margin-top: 20px; }
    @media (max-width: 480px) { .steps { grid-template-columns: 1fr; } .step { display: flex; gap: 10px; align-items: center; } .step b { margin: 0; } .contact { align-items: flex-start; flex-direction: column; } .map { height: 280px; } .ponto { width: 88px; height: 88px; } }
    .cartao-foto { display: block; width: 100%; height: auto; border-radius: 22px; margin: 0 0 16px; }
  </style>
</head>
<body>
  <main class="wrap">
    <header class="top" data-zid="brand">
      <div class="logo" aria-hidden="true">↗</div>
      <div class="brand">VAI DE BARRA<small>Corridas em Barra do Piraí e região</small></div>
      <span class="pill">● Atendimento local</span>
    </header>
    <section data-zid="hero">
      <h1>Sua próxima corrida, <span>sem complicação.</span></h1>
      <p class="intro">Informe seu nome, de onde você sai e escolha o destino no mapa. O pedido será enviado direto pelo WhatsApp.</p>
    </section>
    <img class="cartao -foto" src="cartao-ano-novo.jpg" alt="Cartão de Ano Novo: agenda aberta 31/12 e 01/01, Barra e Região, Dorândia, Vargem Alegre e Pinheiral, preço a combinar com o motorista, chama no WhatsApp">
    <section class="panel" id="painelSolicitar" data-zid="ride-request">
      <h2>Para onde vamos?</h2>
      <div class="fields">
        <label class="field"><span class="dot nome" aria-hidden="true"></span><input id="nomeCliente" type="text" placeholder="Seu nome" aria-label="Seu nome" autocomplete="name"></label>
        <label class="field"><span class="dot" aria-hidden="true"></span><input id="localizacaoCliente" type="text" placeholder="Sua localização (endereço de embarque)" aria-label="Sua localização, endereço de embarque" autocomplete="street-address"></label>
      </div>
      <p class="destinos-label" id="destinosLabel">Escolha o destino no mapa:</p>
      <div id="mapa-container" role="group" aria-labelledby="destinosLabel">
        <div id="setaIndicador" class="seta-indicador" aria-hidden="true">⬇️</div>
        <div class="pontos">
          <button type="button" id="pontoBarra" class="ponto" data-destino="barra" aria-pressed="false"><span>Barra do Piraí / Região</span><small>R$ 50,00</small></button>
          <button type="button" id="pontoVargem" class="ponto" data-destino="vargem" aria-pressed="false"><span>Vargem Alegre</span><small>A combinar</small></button>
          <button type="button" id="pontoDorandia" class="ponto" data-destino="dorandia" aria-pressed="false"><span>Dorândia</span><small>A combinar</small></button>
          <button type="button" id="pontoPinheiral" class="ponto" data-destino="pinheiral" aria-pressed="false"><span>Pinheiral</span><small>A combinar</small></button>
        </div>
      </div>
      <p class="resumo-destino" id="resumoDestino" aria-live="polite"></p>
      <div class="fields" style="margin-top:12px">
        <label class="field"><span class="dot end" aria-hidden="true"></span><input id="destino" type="text" placeholder="Seu destino" aria-label="Destino" value="Barra do Piraí / Região"></label>
      </div>
      <a class="cta" id="pedir" href="https://wa.me/5524999350830" target="_blank" rel="noopener">Confirmar e enviar pelo WhatsApp&nbsp; →</a>
      <a class="btn-terminar-baixo inativo" id="btnTerminarBaixo" href="https://wa.me/5524999350830" target="_blank" rel="noopener">Terminar Corrida</a>
      <p class="erro" id="erroPedido" role="alert"></p>
      <p class="hint">Ao confirmar, o WhatsApp abre direto no número +55 (24) 99935-0830, com a mensagem da corrida pronta para você revisar e enviar.</p>
    </section>
    <section class="panel" data-zid="map">
      <h2>Atendimento na região</h2>
      <div class="map-wrap" id="mapaWrap">
        <iframe class="map" id="mapa-real" title="Mapa de Barra do Piraí e região" loading="lazy" src="https://www.google.com/maps?q=Barra%20do%20Pira%C3%AD%2C%20RJ&output=embed" referrerpolicy="no-referrer-when-downgrade" allowfullscreen></iframe>
        <div class="tracker" aria-label="Marcador ilustrativo, não representa a localização real do motorista"><span class="tracker-icon" aria-hidden="true">🚗</span><span class="tracker-label">🚗 Marcador ilustrativo</span></div>
      </div>
    </section>
    <section class="panel" data-zid="reports">
      <h2>Relatórios</h2>
      <div class="abas" role="tablist" aria-label="Relatórios">
        <button type="button" class="aba-btn ativa" id="abaCorrida" role="tab" aria-selected="true" aria-controls="relCorrida">Rel. Corrida</button>
        <button type="button" class="aba-btn" id="abaNavegacao" role="tab" aria-selected="false" aria-controls="relNavegacao">Rel. Navegação</button>
      </div>
      <div id="relCorrida" role="tabpanel" aria-labelledby="abaCorrida">
        <p class="rel-vazio" id="relCorridaVazio">Nenhuma corrida solicitada ainda nesta página.</p>
        <div class="rel-lista" id="listaCorrida"></div>
      </div>
      <div id="relNavegacao" role="tabpanel" aria-labelledby="abaNavegacao" hidden>
        <p class="rel-vazio" id="relNavegacaoVazio">Nenhuma navegação registrada ainda nesta página.</p>
        <div class="rel-lista" id="listaNavegacao"></div>
      </div>
    </section>
    <section class="panel" data-zid="how-it-works">
      <h2>Como funciona</h2>
      <div class="steps">
        <div class="step"><span class="n">01</span><b>Informe o trajeto</b><span>Digite seu nome, sua localização e escolha o destino.</span></div>
        <div class="step"><span class="n">02</span><b>Envie o pedido</b><span>Confira a mensagem no WhatsApp.</span></div>
        <div class="step"><span class="n">03</span><b>Combine a corrida</b><span>Confirme disponibilidade e preço.</span></div>
      </div>
    </section>
    <section class="panel contact" data-zid="contact">
      <div><strong>Precisa falar direto?</strong><p>Atendimento pelo WhatsApp</p></div>
      <a href="https://wa.me/5524999350830" target="_blank" rel="noopener">+55 (24) 99935-0830&nbsp; ↗</a>
    </section>
    <p class="fine">Serviço independente. Este app não é afiliado à Uber. A corrida, o preço e a disponibilidade são combinados diretamente pelo WhatsApp.</p>
    <noscript><p class="fine">Os campos de trajeto precisam de JavaScript; você ainda pode chamar pelo WhatsApp no botão de contato.</p></noscript>
  </main>
  <script>
    (function () {
      var numeroMotorista = '5524999350830';
      var destinos = {
        barra: { texto: 'Barra do Piraí / Região', valor: 'R$ 12,00 ou 15,00', classe: 'piscando-barra', pontoId: 'pontoBarra', mapaQuery: 'Barra do Piraí, RJ' },
        vargem: { texto: 'Vargem Alegre', valor: 'A combinar', classe: 'piscando-vargem', pontoId: 'pontoVargem', mapaQuery: 'Vargem Alegre, Barra do Piraí, RJ' },
        dorandia: { texto: 'Dorândia', valor: 'A combinar', classe: 'piscando-dorandia', pontoId: 'pontoDorandia', mapaQuery: 'Dorândia, Barra do Piraí, RJ' },
        pinheiral: { texto: 'Pinheiral', valor: 'A combinar', classe: 'piscando-pinheiral', pontoId: 'pontoPinheiral', mapaQuery: 'Pinheiral, RJ' }
      };
      var classesPulso = ['piscando-barra', 'piscando-vargem', 'piscando-dorandia', 'piscando-pinheiral'];
      var nomeInput = document.getElementById('nomeCliente');
      var localInput = document.getElementById('localizacaoCliente');
      var destinoInput = document.getElementById('destino');
      var painel = document.getElementById('painelSolicitar');
      var mapaContainer = document.getElementById('mapa-container');
      var mapaWrap = document.getElementById('mapaWrap');
      var mapaReal = document.getElementById('mapa-real');
      var seta = document.getElementById('setaIndicador');
      var resumo = document.getElementById('resumoDestino');
      var linkPedir = document.getElementById('pedir');
      var linkTerminar = document.getElementById('btnTerminarBaixo');
      var erro = document.getElementById('erroPedido');
      var selecionado = 'barra';
      var corridas = [];
      var ultimaCorrida = null;
      function mostrarErro(mensagem) { erro.textContent = mensagem; erro.classList.add('visivel'); }
      function limparErro() { erro.textContent = ''; erro.classList.remove('visivel'); }
      function posicionarSeta() {
        var alvo = document.getElementById(destinos[selecionado].pontoId);
        if (!alvo) return;
        var mapaRect = mapaContainer.getBoundingClientRect();
        var pontoRect = alvo.getBoundingClientRect();
        var deslocamentoX = (pontoRect.left + pontoRect.width / 2) - (mapaRect.left + mapaRect.width / 2);
        seta.style.left = 'calc(50% + ' + deslocamentoX + 'px - 12px)';
        seta.style.display = 'block';
      }
      function selecionar(chave) {
        selecionado = chave;
        var destino = destinos[chave];
        [painel, mapaContainer, mapaWrap].forEach(function (el) {
          classesPulso.forEach(function (c) { el.classList.remove(c); });
          el.classList.add(destino.classe);
        });
        Object.keys(destinos).forEach(function (k) {
          var ponto = document.getElementById(destinos[k].pontoId);
          var ativo = k === chave;
          ponto.classList.toggle('selecionado', ativo);
          classesPulso.forEach(function (c) { ponto.classList.remove(c); });
          if (ativo) ponto.classList.add(destinos[k].classe);
          ponto.setAttribute('aria-pressed', ativo ? 'true' : 'false');
        });
        destinoInput.value = destino.texto;
        resumo.textContent = '';
        resumo.appendChild(document.createTextNode('Destino: '));
        var forte = document.createElement('strong');
        forte.textContent = destino.texto;
        resumo.appendChild(forte);
        resumo.appendChild(document.createTextNode(' · Valor: ' + destino.valor));
        mapaReal.src = 'https://www.google.com/maps?q=' + encodeURIComponent(destino.mapaQuery) + '&output=embed';
        posicionarSeta();
      }
      Object.keys(destinos).forEach(function (chave) {
        document.getElementById(destinos[chave].pontoId).addEventListener('click', function () { selecionar(chave); });
      });
      window.addEventListener('resize', posicionarSeta);
      function destinoAtual() {
        var digitado = destinoInput.value.trim();
        if (digitado && digitado !== destinos[selecionado].texto) return { texto: digitado, valor: 'A combinar' };
        return { texto: destinos[selecionado].texto, valor: destinos[selecionado].valor };
      }
      function linhaRelatorio(rotulo, valor) {
        var span = document.createEle
