<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
<title>BizCore Enterprise | Assinatura M-PESA</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  }

  body {
    background: radial-gradient(ellipse at 30% 10%, #0a0f1e, #020617);
    color: #eef2ff;
    padding-bottom: 2rem;
    min-height: 100vh;
  }

  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: #1e293b; border-radius: 10px; }
  ::-webkit-scrollbar-thumb { background: #3b82f6; border-radius: 10px; }

  /* Header profissional */
  .header-pro {
    background: rgba(2, 8, 23, 0.85);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid rgba(59,130,246,0.5);
    padding: 1rem 2rem;
    position: sticky;
    top: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
  }
  .logo-area {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 1.6rem;
    font-weight: 800;
  }
  .logo-area i { background: linear-gradient(135deg,#60a5fa,#2563eb); -webkit-background-clip: text; background-clip: text; color: transparent; }
  .badges span {
    background: #1e293b;
    padding: 6px 12px;
    border-radius: 40px;
    font-size: 0.7rem;
    font-weight: 500;
    margin-left: 8px;
    border: 1px solid #334155;
  }
  .subscription-status {
    background: #0f172a;
    padding: 5px 12px;
    border-radius: 40px;
    font-size: 0.75rem;
    border: 1px solid #22c55e;
    color: #bbf7d0;
  }

  /* Paywall - Tela de cobrança M-PESA */
  .paywall-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(2, 6, 23, 0.95);
    backdrop-filter: blur(12px);
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  .paywall-card {
    background: #0f172a;
    border-radius: 48px;
    padding: 2rem;
    max-width: 500px;
    width: 100%;
    text-align: center;
    border: 1px solid #3b82f6;
    box-shadow: 0 25px 40px rgba(0,0,0,0.5);
    animation: fadeUp 0.3s ease;
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .paywall-card i { font-size: 3rem; color: #22c55e; margin-bottom: 1rem; }
  .paywall-card h2 { font-size: 1.8rem; margin-bottom: 1rem; }
  .mpesa-number {
    background: #020617;
    padding: 15px;
    border-radius: 60px;
    font-size: 1.6rem;
    font-weight: bold;
    letter-spacing: 2px;
    margin: 20px 0;
    border: 1px dashed #3b82f6;
  }
  .price-tag { font-size: 2rem; font-weight: 800; color: #facc15; margin: 10px 0; }
  .btn-pay {
    background: linear-gradient(95deg, #22c55e, #16a34a);
    border: none;
    padding: 14px 28px;
    border-radius: 60px;
    font-weight: bold;
    font-size: 1rem;
    margin-top: 15px;
    width: 100%;
    cursor: pointer;
    color: white;
  }
  .btn-pay:hover { transform: scale(1.02); background: #15803d; }
  .small-note { font-size: 0.7rem; opacity: 0.7; margin-top: 20px; }

  /* dashboard principal (escondido até assinatura) */
  .dashboard-container {
    display: none;
  }
  .dashboard-container.visible {
    display: block;
  }

  .container-dashboard {
    max-width: 1600px;
    margin: 2rem auto;
    padding: 0 24px;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: 28px;
  }

  .card-modern {
    background: rgba(15, 23, 42, 0.7);
    backdrop-filter: blur(8px);
    border-radius: 32px;
    padding: 1.6rem;
    border: 1px solid rgba(71,85,105,0.5);
    transition: all 0.25s ease;
    box-shadow: 0 20px 30px -12px rgba(0,0,0,0.4);
    display: flex;
    flex-direction: column;
  }
  .card-modern:hover { transform: translateY(-4px); border-color: #3b82f680; background: rgba(30,41,59,0.8); }
  .card-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 16px;
    border-bottom: 2px solid #2563eb30;
    padding-bottom: 12px;
  }
  .card-header i { font-size: 1.8rem; }
  .card-header h2 { font-size: 1.5rem; font-weight: 600; letter-spacing: -0.3px; }
  .input-group { margin-top: 12px; display: flex; flex-direction: column; gap: 10px; }
  input, select, textarea {
    width: 100%;
    padding: 12px 16px;
    background: #0f172a;
    border: 1px solid #334155;
    border-radius: 24px;
    color: white;
    font-size: 0.9rem;
    outline: none;
    transition: 0.2s;
  }
  input:focus, select:focus { border-color: #3b82f6; box-shadow: 0 0 0 2px #3b82f640; }
  .btn {
    background: linear-gradient(95deg, #2563eb, #1e40af);
    border: none;
    padding: 10px 18px;
    border-radius: 40px;
    color: white;
    font-weight: 600;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    transition: 0.2s;
    width: fit-content;
  }
  .btn-sm { padding: 6px 14px; font-size: 0.8rem; }
  .btn:hover { transform: scale(1.02); background: #3b82f6; box-shadow: 0 5px 12px #2563eb50; }
  .result-area {
    margin-top: 16px;
    background: #0f172a80;
    border-radius: 20px;
    padding: 14px;
    max-height: 200px;
    overflow-y: auto;
    font-size: 0.85rem;
  }
  .list-item {
    background: #111827;
    padding: 10px 12px;
    border-radius: 16px;
    margin-bottom: 8px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-left: 3px solid #3b82f6;
  }
  .delete-icon { color: #f87171; cursor: pointer; background: none; border: none; font-size: 1rem; padding: 4px 8px; border-radius: 20px; }
  .delete-icon:hover { background: #ef444420; }
  .badge-status { font-size: 0.7rem; background: #2563eb; border-radius: 20px; padding: 2px 8px; }

  footer { text-align: center; padding: 2rem; opacity: 0.6; font-size: 0.8rem; border-top: 1px solid #1e293b; margin-top: 1rem; }
  .toast-msg { position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%); background: #0f172aee; backdrop-filter: blur(12px); padding: 10px 24px; border-radius: 60px; z-index: 1100; border: 1px solid #3b82f6; font-size: 0.85rem; }
  .btn-renew {
    background: #334155;
    margin-left: 10px;
  }
  .btn-renew:hover { background: #475569; }
  @media (max-width: 760px) { .container-dashboard { gap: 16px; } .card-modern { padding: 1.2rem; } }
</style>
</head>
<body>

<div class="header-pro">
  <div class="logo-area">
    <i class="fa-solid fa-chart-simple"></i> 
    <span>BizCore<span style="font-weight:300"> | </span>Enterprise</span>
  </div>
  <div class="badges">
    <span><i class="fa-regular fa-building"></i> Gestão 360°</span>
    <span><i class="fa-solid fa-robot"></i> IA Pro</span>
    <span><i class="fa-solid fa-truck-fast"></i> Logística</span>
  </div>
  <div id="assinaturaHeader" class="subscription-status"></div>
</div>

<!-- Dashboard principal (bloqueado até pagamento) -->
<div id="dashboardMain" class="dashboard-container">
  <div class="container-dashboard">
    <!-- 1. FINANÇAS + ORÇAMENTOS -->
    <div class="card-modern">
      <div class="card-header"><i class="fa-solid fa-wallet" style="color:#4ade80;"></i><h2>Finanças & Orçamentos</h2></div>
      <div class="input-group">
        <input type="number" id="receitaTotal" placeholder="💰 Receita total (MT)">
        <input type="number" id="despesaTotal" placeholder="📉 Despesa total (MT)">
        <input type="number" id="orcamentoMeta" placeholder="🎯 Meta de lucro mensal (MT)">
        <button class="btn" onclick="calcularPerformance()"><i class="fa-solid fa-chart-line"></i> Análise Financeira</button>
        <div class="result-area" id="financaResult">📊 Nenhum dado inserido ainda.</div>
      </div>
    </div>

    <!-- 2. CLIENTES + CRM -->
    <div class="card-modern">
      <div class="card-header"><i class="fa-solid fa-users" style="color:#a78bfa;"></i><h2>CRM · Clientes</h2></div>
      <div class="input-group">
        <input type="text" id="nomeCliente" placeholder="Nome completo">
        <input type="text" id="contatoCliente" placeholder="Telefone / Email">
        <select id="statusCliente"><option value="Potencial">Potencial</option><option value="Ativo">Ativo</option><option value="Fidelizado">Fidelizado</option></select>
        <button class="btn" onclick="adicionarClienteCRM()"><i class="fa-regular fa-floppy-disk"></i> Cadastrar Cliente</button>
        <div class="result-area" id="listaClientesCRM"><em>📇 Nenhum cliente cadastrado</em></div>
      </div>
    </div>

    <!-- 3. FUNCIONÁRIOS / EQUIPE -->
    <div class="card-modern">
      <div class="card-header"><i class="fa-solid fa-user-tie" style="color:#facc15;"></i><h2>Equipe & Funcionários</h2></div>
      <div class="input-group">
        <input type="text" id="nomeFunc" placeholder="Nome do colaborador">
        <input type="text" id="cargoFunc" placeholder="Cargo (ex: Vendas, Logística)">
        <input type="text" id="contatoFunc" placeholder="Contato">
        <button class="btn" onclick="adicionarFuncionario()"><i class="fa-regular fa-id-card"></i> Registrar Funcionário</button>
        <div class="result-area" id="listaFuncionarios">👥 Nenhum membro na equipe.</div>
      </div>
    </div>

    <!-- 4. MARKETING + CAMPANHAS -->
    <div class="card-modern">
      <div class="card-header"><i class="fa-solid fa-megaphone" style="color:#fb923c;"></i><h2>Marketing Digital</h2></div>
      <div class="input-group">
        <input type="text" id="campanhaNome" placeholder="Nome da campanha">
        <input type="number" id="orcamentoCampanha" placeholder="Orçamento (MT)">
        <select id="tipoCampanha"><option value="Redes Sociais">Redes Sociais</option><option value="Google Ads">Google Ads</option><option value="E-mail Marketing">E-mail Marketing</option></select>
        <button class="btn" onclick="lancarCampanhaMarketing()"><i class="fa-regular fa-calendar-plus"></i> Lançar Campanha</button>
        <div class="result-area" id="marketingList">📢 Nenhuma campanha criada ainda.</div>
      </div>
    </div>

    <!-- 5. LOGÍSTICA + ESTOQUE -->
    <div class="card-modern">
      <div class="card-header"><i class="fa-solid fa-truck" style="color:#34d399;"></i><h2>Logística & Estoque</h2></div>
      <div class="input-group">
        <input type="text" id="produtoNome" placeholder="Produto / Material">
        <input type="number" id="quantidadeEstoque" placeholder="Quantidade em estoque">
        <input type="text" id="fornecedor" placeholder="Fornecedor">
        <button class="btn" onclick="adicionarProdutoLogistica()"><i class="fa-solid fa-boxes-stacked"></i> Registrar Produto</button>
        <div class="result-area" id="listaProdutos">📦 Nenhum item no inventário.</div>
      </div>
    </div>

    <!-- 6. TAREFAS E ORGANIZAÇÃO -->
    <div class="card-modern">
      <div class="card-header"><i class="fa-solid fa-list-check" style="color:#f87171;"></i><h2>Gestão de Tarefas</h2></div>
      <div class="input-group">
        <input type="text" id="tarefaDesc" placeholder="Descrição da tarefa">
        <select id="prioridadeTarefa"><option value="Alta">🔴 Alta prioridade</option><option value="Média">🟠 Média</option><option value="Baixa">🟢 Baixa</option></select>
        <button class="btn" onclick="adicionarTarefaGestao()"><i class="fa-solid fa-plus"></i> Adicionar Tarefa</button>
        <div class="result-area" id="listaTarefasGestao">✅ Nenhuma tarefa pendente.</div>
      </div>
    </div>
  </div>
  <footer>
    <i class="fa-regular fa-chart-line"></i> BizCore Enterprise — Solução completa | Dados salvos localmente
  </footer>
</div>

<!-- Paywall M-PESA (bloqueio) -->
<div id="paywallScreen" class="paywall-overlay">
  <div class="paywall-card">
    <i class="fa-brands fa-m-pesa"></i>
    <h2>Assinatura Mensal</h2>
    <p>Acesse o sistema completo de gestão empresarial com IA, CRM, logística e RH.</p>
    <div class="price-tag">20 MT/mês</div>
    <p>📲 <strong>Pagamento via M-PESA</strong></p>
    <div class="mpesa-number">
      <i class="fa-solid fa-mobile-alt"></i> 840 622 531
    </div>
    <p>1. Transfira <strong>20 MT</strong> para o número acima via M-PESA.<br>
    2. Após a transferência, clique em "Confirmar Pagamento".</p>
    <button id="confirmPaymentBtn" class="btn-pay"><i class="fa-regular fa-circle-check"></i> Confirmar Pagamento (Acesso 30 dias)</button>
    <div class="small-note">
      <i class="fa-regular fa-clock"></i> O acesso será liberado imediatamente por 30 dias. 
      Após expirar, renove com novo pagamento.
    </div>
  </div>
</div>

<script>
  // ---------- SISTEMA DE ASSINATURA MENSAL (M-PESA 20 MT) ----------
  const TAXA_MENSAL = 20;
  const NUMERO_MPESA = "840622531";
  const STORAGE_SUB = "bizcore_subscription";
  
  // Verifica assinatura atual
  function isSubscriptionValid() {
    const subData = localStorage.getItem(STORAGE_SUB);
    if (!subData) return false;
    try {
      const { expiresAt } = JSON.parse(subData);
      const now = Date.now();
      return expiresAt && expiresAt > now;
    } catch(e) { return false; }
  }
  
  // Ativa assinatura por 30 dias
  function activateSubscription() {
    const expiresAt = Date.now() + (30 * 24 * 60 * 60 * 1000);
    localStorage.setItem(STORAGE_SUB, JSON.stringify({ expiresAt, activatedAt: Date.now() }));
    updateUIBasedOnSubscription();
    showToast("✅ Assinatura ativada! Acesso liberado por 30 dias.", false);
  }
  
  // Verifica e atualiza interface (mostra paywall ou dashboard)
  function updateUIBasedOnSubscription() {
    const isValid = isSubscriptionValid();
    const dashboard = document.getElementById('dashboardMain');
    const paywall = document.getElementById('paywallScreen');
    const headerStatus = document.getElementById('assinaturaHeader');
    
    if (isValid) {
      if (dashboard) dashboard.classList.add('visible');
      if (paywall) paywall.style.display = 'none';
      // mostrar status e dias restantes
      const subData = JSON.parse(localStorage.getItem(STORAGE_SUB));
      const remainingDays = Math.ceil((subData.expiresAt - Date.now()) / (1000 * 60 * 60 * 24));
      headerStatus.innerHTML = `<i class="fa-regular fa-gem"></i> Assinatura ativa · ${remainingDays} dias restantes 
        <button class="btn-sm btn-renew" id="renewBtn" style="margin-left:8px; background:#1e293b; border:1px solid #22c55e;"><i class="fa-solid fa-rotate"></i> Renovar</button>`;
      const renewBtn = document.getElementById('renewBtn');
      if (renewBtn) renewBtn.onclick = () => showPaywallForRenew();
    } else {
      if (dashboard) dashboard.classList.remove('visible');
      if (paywall) paywall.style.display = 'flex';
      headerStatus.innerHTML = `<i class="fa-regular fa-circle-exclamation"></i> Assinatura expirada · Acesso bloqueado 
        <button class="btn-sm btn-renew" id="forcePayBtn" style="margin-left:8px;"><i class="fa-solid fa-money-bill-wave"></i> Pagar Agora</button>`;
      const forceBtn = document.getElementById('forcePayBtn');
      if (forceBtn) forceBtn.onclick = () => showPaywallForRenew();
    }
  }
  
  function showPaywallForRenew() {
    const paywall = document.getElementById('paywallScreen');
    if (paywall) paywall.style.display = 'flex';
  }
  
  // Função chamada ao clicar em "Confirmar Pagamento"
  function setupPaymentButton() {
    const confirmBtn = document.getElementById('confirmPaymentBtn');
    if (confirmBtn) {
      confirmBtn.addEventListener('click', function() {
        // Simula que o pagamento foi feito manualmente para o número.
        // Em produção, aqui poderia integrar API M-PESA, mas por simulação apenas ativamos assinatura.
        // Exibe mensagem de confirmação e ativa acesso.
        showToast("📱 Lembre-se: transfira exatamente 20 MT para 840622531 via M-PESA antes de continuar. Acesso simulado ativado.", false);
        activateSubscription();
        updateUIBasedOnSubscription();
      });
    }
  }
  
  // Função para renovar manualmente (exibe paywall já)
  function checkAndWarnExpiry() {
    if (!isSubscriptionValid()) {
      updateUIBasedOnSubscription();
    } else {
      // se válido mas próximo de vencer (avisar quando faltar 3 dias)
      const subData = JSON.parse(localStorage.getItem(STORAGE_SUB));
      const remaining = subData.expiresAt - Date.now();
      const daysLeft = Math.ceil(remaining / (1000*3600*24));
      if (daysLeft <= 3 && daysLeft > 0) {
        showToast(`⚠️ Sua assinatura expira em ${daysLeft} dias. Renove por apenas 20 MT via M-PESA (840622531)`, false);
      }
    }
  }
  
  // ========== LÓGICA NEGÓCIOS (CRM, finanças, etc) - MESMA DO ORIGINAL ==========
  let clientesCRM = [];
  let funcionarios = [];
  let campanhasMarketing = [];
  let produtosLogistica = [];
  let tarefasGestao = [];

  function loadAllData() {
    if(localStorage.getItem('biz_enterprise_clientes')) clientesCRM = JSON.parse(localStorage.getItem('biz_enterprise_clientes'));
    else clientesCRM = [{nome:"TechSolutions Lda", contato:"+258 84 000 1111", status:"Ativo"}];
    if(localStorage.getItem('biz_enterprise_funcionarios')) funcionarios = JSON.parse(localStorage.getItem('biz_enterprise_funcionarios'));
    else funcionarios = [{nome:"Maria Oliveira", cargo:"Gestora de Marketing", contato:"maria@bizcore.com"}];
    if(localStorage.getItem('biz_enterprise_campanhas')) campanhasMarketing = JSON.parse(localStorage.getItem('biz_enterprise_campanhas'));
    else campanhasMarketing = [{nome:"Black Friday Boost", orcamento:25000, tipo:"Redes Sociais"}];
    if(localStorage.getItem('biz_enterprise_produtos')) produtosLogistica = JSON.parse(localStorage.getItem('biz_enterprise_produtos'));
    else produtosLogistica = [{produto:"Notebook Dell", quantidade:12, fornecedor:"InfoTech"}];
    if(localStorage.getItem('biz_enterprise_tarefas')) tarefasGestao = JSON.parse(localStorage.getItem('biz_enterprise_tarefas'));
    else tarefasGestao = [{descricao:"Planejar Reunião de Vendas", prioridade:"Alta"}];
    
    renderClientesCRM();
    renderFuncionarios();
    renderCampanhas();
    renderProdutos();
    renderTarefasGestao();
  }

  function saveAll() {
    localStorage.setItem('biz_enterprise_clientes', JSON.stringify(clientesCRM));
    localStorage.setItem('biz_enterprise_funcionarios', JSON.stringify(funcionarios));
    localStorage.setItem('biz_enterprise_campanhas', JSON.stringify(campanhasMarketing));
    localStorage.setItem('biz_enterprise_produtos', JSON.stringify(produtosLogistica));
    localStorage.setItem('biz_enterprise_tarefas', JSON.stringify(tarefasGestao));
  }

  function showToast(msg, isErr=false){
    let t = document.querySelector('.toast-msg');
    if(t) t.remove();
    let div = document.createElement('div');
    div.className = 'toast-msg';
    div.innerHTML = `<i class="fa-regular ${isErr ? 'fa-circle-exclamation' : 'fa-bell'}"></i> ${msg}`;
    document.body.appendChild(div);
    setTimeout(()=>{ div.style.opacity='0'; setTimeout(()=>div.remove(),300);}, 2500);
  }
  function escapeHtml(str){ if(!str) return ''; return str.replace(/[&<>]/g, function(m){if(m==='&') return '&amp;'; if(m==='<') return '&lt;'; if(m==='>') return '&gt;'; return m;});}

  window.calcularPerformance = function(){
    let receita = parseFloat(document.getElementById('receitaTotal').value) || 0;
    let despesa = parseFloat(document.getElementById('despesaTotal').value) || 0;
    let meta = parseFloat(document.getElementById('orcamentoMeta').value) || 0;
    let lucro = receita - despesa;
    let margem = receita > 0 ? ((lucro/receita)*100).toFixed(1) : 0;
    let metaStatus = (meta > 0 && lucro >= meta) ? "🏆 Meta de lucro ALCANÇADA!" : (meta>0 ? `⚠️ Faltam ${(meta-lucro).toFixed(2)} MT para meta` : "Sem meta definida");
    let resultadoHTML = `<strong><i class="fa-solid fa-chart-pie"></i> Resumo</strong><br>Receita: ${receita.toFixed(2)} MT | Despesa: ${despesa.toFixed(2)} MT<br><span style="color:${lucro>=0 ? '#4ade80' : '#f87171'}">💰 Lucro Líquido: ${lucro.toFixed(2)} MT</span><br>Margem: ${margem}%<br>${metaStatus}<br>${lucro<0 ? '<small>📉 Dica: corte custos operacionais e renegocie fornecedores.</small>' : '<small>✅ Fluxo positivo, considere reinvestir 20% em marketing.</small>'}`;
    document.getElementById('financaResult').innerHTML = resultadoHTML;
    showToast(`Lucro calculado: ${lucro.toFixed(2)} MT`);
  };

  window.adicionarClienteCRM = function(){
    let nome = document.getElementById('nomeCliente').value.trim();
    let contato = document.getElementById('contatoCliente').value.trim();
    let status = document.getElementById('statusCliente').value;
    if(!nome){ showToast("Digite o nome do cliente",true); return; }
    clientesCRM.push({nome, contato: contato || "não informado", status});
    saveAll();
    renderClientesCRM();
    document.getElementById('nomeCliente').value = ''; document.getElementById('contatoCliente').value = '';
    showToast(`Cliente ${nome} adicionado ao CRM`);
  };
  function renderClientesCRM(){
    let div = document.getElementById('listaClientesCRM');
    if(!clientesCRM.length){ div.innerHTML = "<em>📇 Nenhum cliente cadastrado</em>"; return; }
    div.innerHTML = clientesCRM.map((c,i)=>`<div class="list-item"><div><i class="fa-regular fa-user"></i> <strong>${escapeHtml(c.nome)}</strong><br><small>📞 ${escapeHtml(c.contato)} | ${c.status}</small></div><button class="delete-icon" data-type="cliente" data-idx="${i}"><i class="fa-regular fa-trash-can"></i></button></div>`).join('');
    attachDeleteEvents();
  }
  window.adicionarFuncionario = function(){
    let nome = document.getElementById('nomeFunc').value.trim();
    let cargo = document.getElementById('cargoFunc').value.trim();
    let contato = document.getElementById('contatoFunc').value.trim();
    if(!nome){ showToast("Nome do funcionário obrigatório",true); return;}
    funcionarios.push({nome, cargo: cargo || "Operacional", contato: contato || "---"});
    saveAll(); renderFuncionarios();
    document.getElementById('nomeFunc').value = ''; document.getElementById('cargoFunc').value = ''; document.getElementById('contatoFunc').value = '';
    showToast(`Funcionário ${nome} registrado`);
  };
  function renderFuncionarios(){
    let div = document.getElementById('listaFuncionarios');
    if(!funcionarios.length){ div.innerHTML = "👥 Nenhum membro na equipe."; return; }
    div.innerHTML = funcionarios.map((f,i)=>`<div class="list-item"><div><i class="fa-regular fa-id-badge"></i> <strong>${escapeHtml(f.nome)}</strong><br><small>${escapeHtml(f.cargo)} | 📞 ${escapeHtml(f.contato)}</small></div><button class="delete-icon" data-type="func" data-idx="${i}"><i class="fa-regular fa-trash-can"></i></button></div>`).join('');
    attachDeleteEvents();
  }
  window.lancarCampanhaMarketing = function(){
    let nome = document.getElementById('campanhaNome').value.trim();
    let orcamento = parseFloat(document.getElementById('orcamentoCampanha').value);
    let tipo = document.getElementById('tipoCampanha').value;
    if(!nome){ showToast("Nome da campanha necessário",true); return; }
    if(isNaN(orcamento)) orcamento = 0;
    campanhasMarketing.push({nome, orcamento, tipo});
    saveAll(); renderCampanhas();
    document.getElementById('campanhaNome').value = ''; document.getElementById('orcamentoCampanha').value = '';
    showToast(`Campanha "${nome}" ativada com orçamento ${orcamento} MT`);
  };
  function renderCampanhas(){
    let div = document.getElementById('marketingList');
    if(!campanhasMarketing.length){ div.innerHTML = "📢 Nenhuma campanha criada."; return; }
    div.innerHTML = campanhasMarketing.map((c,i)=>`<div class="list-item"><div><i class="fa-regular fa-bullhorn"></i> <strong>${escapeHtml(c.nome)}</strong><br><small>💰 ${c.orcamento} MT | ${c.tipo}</small></div><button class="delete-icon" data-type="campanha" data-idx="${i}"><i class="fa-regular fa-trash-can"></i></button></div>`).join('');
    attachDeleteEvents();
  }
  window.adicionarProdutoLogistica = function(){
    let produto = document.getElementById('produtoNome').value.trim();
    let quantidade = parseInt(document.getElementById('quantidadeEstoque').value);
    let fornecedor = document.getElementById('fornecedor').value.trim();
    if(!produto){ showToast("Nome do produto obrigatório",true); return; }
    if(isNaN(quantidade)) quantidade = 0;
    produtosLogistica.push({produto, quantidade, fornecedor: fornecedor || "Não especificado"});
    saveAll(); renderProdutos();
    document.getElementById('produtoNome').value = ''; document.getElementById('quantidadeEstoque').value = ''; document.getElementById('fornecedor').value = '';
    showToast(`Produto ${produto} adicionado ao estoque`);
  };
  function renderProdutos(){
    let div = document.getElementById('listaProdutos');
    if(!produtosLogistica.length){ div.innerHTML = "📦 Nenhum item no inventário."; return; }
    div.innerHTML = produtosLogistica.map((p,i)=>`<div class="list-item"><div><i class="fa-solid fa-cube"></i> <strong>${escapeHtml(p.produto)}</strong><br><small>📦 Estoque: ${p.quantidade} un | 🏭 ${escapeHtml(p.fornecedor)}</small></div><button class="delete-icon" data-type="produto" data-idx="${i}"><i class="fa-regular fa-trash-can"></i></button></div>`).join('');
    attachDeleteEvents();
  }
  window.adicionarTarefaGestao = function(){
    let desc = document.getElementById('tarefaDesc').value.trim();
    let prioridade = document.getElementById('prioridadeTarefa').value;
    if(!desc){ showToast("Descreva a tarefa",true); return; }
    tarefasGestao.push({descricao: desc, prioridade});
    saveAll(); renderTarefasGestao();
    document.getElementById('tarefaDesc').value = '';
    showToast(`Tarefa "${desc}" adicionada com prioridade ${prioridade}`);
  };
  function renderTarefasGestao(){
    let div = document.getElementById('listaTarefasGestao');
    if(!tarefasGestao.length){ div.innerHTML = "✅ Nenhuma tarefa pendente."; return; }
    div.innerHTML = tarefasGestao.map((t,i)=>`<div class="list-item"><div><i class="fa-regular fa-clock"></i> <strong>${escapeHtml(t.descricao)}</strong><br><span class="badge-status">${t.prioridade}</span></div><button class="delete-icon" data-type="tarefa" data-idx="${i}"><i class="fa-regular fa-trash-can"></i></button></div>`).join('');
    attachDeleteEvents();
  }
  function attachDeleteEvents(){
    document.querySelectorAll('.delete-icon').forEach(btn=>{
      btn.removeEventListener('click', handleDelete);
      btn.addEventListener('click', handleDelete);
    });
  }
  function handleDelete(e){
    let btn = e.currentTarget;
    let type = btn.getAttribute('data-type');
    let idx = parseInt(btn.getAttribute('data-idx'));
    if(isNaN(idx)) return;
    switch(type){
      case 'cliente': clientesCRM.splice(idx,1); renderClientesCRM(); break;
      case 'func': funcionarios.splice(idx,1); renderFuncionarios(); break;
      case 'campanha': campanhasMarketing.splice(idx,1); renderCampanhas(); break;
      case 'produto': produtosLogistica.splice(idx,1); renderProdutos(); break;
      case 'tarefa': tarefasGestao.splice(idx,1); renderTarefasGestao(); break;
    }
    saveAll();
    showToast("Item removido permanentemente");
  }

  // Inicialização completa
  window.addEventListener('load', () => {
    setupPaymentButton();
    loadAllData();
    updateUIBasedOnSubscription();
    setInterval(() => {
      checkAndWarnExpiry();
      updateUIBasedOnSubscription();
    }, 3600000); // a cada hora verifica expiração
    // Dica estratégica no console
    const dicaEstrategica = () => {
      let dicasLog = ["📈 Otimize logística com roteirização inteligente", "🤖 Automação de marketing cresce vendas em 35%", "🏅 Treine funcionários com gamificação", "📦 Estoque enxuto reduz custos em até 25%"];
      console.log("%c BizCore Dica: "+ dicasLog[Math.floor(Math.random()*dicasLog.length)], "color: #3b82f6; font-size: 14px");
    };
    dicaEstrategica();
    setInterval(dicaEstrategica, 45000);
  });
</script>
</body>
</html>
