<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Richard Bonetti | Ofertas Selecionadas</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1d4ed8;
      --card-border: #3b82f6;
      --accent: #22c55e;
      --accent-hover: #16a34a;
      --neon-green: #39ff14;
      --text: #ffffff;
      --muted: #dbeafe;
      --badge: #0f172a;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 40px; }

    header {
      background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
      border-bottom: 1px solid #334155;
      padding: 24px 16px;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    header h1 { font-size: 1.6rem; letter-spacing: 0.5px; color: #fff; }
    header h1 span { color: var(--accent); }
    header p { color: #94a3b8; font-size: 0.9rem; margin-top: 4px; }

    .controls {
      max-width: 1100px;
      margin: 20px auto 10px;
      padding: 0 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .search-box {
      width: 100%;
      padding: 12px 16px;
      border-radius: 10px;
      border: 1px solid #334155;
      background: #1e293b;
      color: #fff;
      font-size: 1rem;
      outline: none;
    }
    .search-box:focus { border-color: var(--accent); }

    .categories {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 4px;
    }
    .cat-btn {
      background: #1e293b;
      color: #94a3b8;
      border: 1px solid #334155;
      padding: 7px 14px;
      border-radius: 20px;
      cursor: pointer;
      white-space: nowrap;
      font-size: 0.85rem;
      transition: 0.2s;
    }
    .cat-btn.active, .cat-btn:hover {
      background: var(--accent);
      color: #052e16;
      font-weight: 700;
      border-color: var(--accent);
    }

    .pix-box {
      max-width: 1100px;
      margin: 14px auto 6px;
      padding: 0 16px;
    }
    .pix-card {
      background: #1e293b;
      border: 1px solid #334155;
      border-left: 4px solid var(--accent);
      border-radius: 12px;
      padding: 14px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }
    .pix-info h2 {
      font-size: 0.98rem;
      color: #ffffff;
      margin-bottom: 3px;
    }
    .pix-info p {
      font-size: 0.85rem;
      color: #cbd5e1;
    }
    .pix-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }
    .pix-key-display {
      background: #0f172a;
      border: 1px solid #475569;
      color: #e2e8f0;
      padding: 8px 12px;
      border-radius: 8px;
      font-size: 0.82rem;
      font-family: monospace;
      user-select: all;
      word-break: break-all;
    }
    .pix-copy-btn {
      background: #2563eb;
      color: #ffffff;
      border: none;
      padding: 9px 14px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.84rem;
      cursor: pointer;
      transition: background 0.2s;
    }
    .pix-copy-btn:hover {
      background: #1d4ed8;
    }
    .pix-copy-btn.copied {
      background: var(--accent);
      color: #052e16;
    }

    .grid {
      max-width: 1100px;
      margin: 16px auto;
      padding: 0 16px;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      position: relative;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .card:hover {
      transform: translateY(-4px);
      box-shadow: 0 10px 24px rgba(29, 78, 216, 0.35);
    }

    .badge {
      position: absolute;
      top: 10px;
      left: 10px;
      background: var(--badge);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 6px;
      text-transform: uppercase;
      z-index: 2;
    }

    .card-img-link {
      display: block;
      background: #fff;
    }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      display: block;
    }

    .card-body {
      background: var(--card);
      color: #ffffff;
      padding: 14px;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
      justify-content: space-between;
      gap: 10px;
    }

    .card-cat {
      font-size: 0.75rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }
    .card-title-link {
      text-decoration: none;
      color: #ffffff;
    }
    .card-title {
      font-size: 1rem;
      font-weight: 600;
      line-height: 1.3;
      color: #ffffff;
      margin-top: 2px;
    }
    .card-price {
      font-size: 1.4rem;
      font-weight: 800;
      color: #ffffff;
    }

    @keyframes piscarContornoNeon {
      0%, 100% {
        border-color: var(--neon-green);
        box-shadow:
          0 0 8px var(--neon-green),
          0 0 18px rgba(57, 255, 20, 0.75),
          inset 0 0 6px rgba(57, 255, 20, 0.45);
      }
      50% {
        border-color: rgba(57, 255, 20, 0.25);
        box-shadow:
          0 0 2px rgba(57, 255, 20, 0.2),
          0 0 4px rgba(57, 255, 20, 0.15);
      }
    }

    .buy-btn {
      display: block;
      text-align: center;
      background: var(--accent);
      color: #052e16;
      font-weight: 800;
      text-decoration: none;
      padding: 12px;
      border-radius: 8px;
      border: 2px solid var(--neon-green);
      animation: piscarContornoNeon 1.2s infinite ease-in-out;
      transition: background 0.2s, color 0.2s, transform 0.2s;
      text-transform: uppercase;
      font-size: 0.9rem;
      letter-spacing: 0.3px;
    }
    .buy-btn:hover {
      background: var(--accent-hover);
      color: #fff;
      transform: scale(1.02);
    }

    .status { text-align: center; color: #94a3b8; padding: 40px 16px; grid-column: 1 / -1; }
  </style>
</head>
<body>

  <header>
    <h1>RICHARD <span>BONETTI</span></h1>
    <p>Achados, Promoções e Ofertas Selecionadas</p>
  </header>

  <div class="controls">
    <input type="text" id="searchInput" class="search-box" placeholder="Buscar produto na vitrine...">
    <div class="categories" id="categoryBar"></div>
  </div>

  <section class="pix-box" aria-label="Apoio via Pix">
    <div class="pix-card">
      <div class="pix-info">
        <h2>Não vai comprar agora? Apoie com um Pix a partir de R$ 1,00</h2>
        <p id="pixSubtitle">Contribuição mínima sugerida: <strong>R$ 1,00</strong> — ajuda a manter a vitrine no ar.</p>
      </div>
      <div class="pix-actions">
        <span class="pix-key-display" id="pixKeyText">f2987e83-c6b3-4c53-a1eb-9d31dbcf7518</span>
        <button type="button" class="pix-copy-btn" id="copyPixBtn" onclick="copiarChavePix()">
          Copiar Chave Pix
        </button>
      </div>
    </div>
  </section>

  <main class="grid" id="productGrid">
    <div class="status">Carregando ofertas...</div>
  </main>

  <script>
    // =========================================================================
    // CONFIGURAÇÕES DO SITE
    // =========================================================================
    const SHEET_CSV_URL = "https://docs.google.com/spreadsheets/d/1UycqySAUWLJzPO2_PtRhhlbzH6LI8UBYPHzKgBbryNI/export?format=csv";
    const CHAVE_PIX = "f2987e83-c6b3-4c53-a1eb-9d31dbcf7518";
    const NOME_RECEBEDOR = "Richard Bonetti";

    document.getElementById("pixKeyText").textContent = CHAVE_PIX;
    if (NOME_RECEBEDOR) {
      document.getElementById("pixSubtitle").innerHTML =
        `Contribuição mínima sugerida: <strong>R$ 1,00</strong> para <strong>${NOME_RECEBEDOR}</strong> — ajuda a manter a vitrine no ar.`;
    }

    async function copiarChavePix() {
      const btn = document.getElementById("copyPixBtn");
      try {
        await navigator.clipboard.writeText(CHAVE_PIX);
      } catch {
        const temp = document.createElement("textarea");
        temp.value = CHAVE_PIX;
        document.body.appendChild(temp);
        temp.select();
        document.execCommand("copy");
        document.body.removeChild(temp);
      }
      btn.textContent = "Chave Copiada!";
      btn.classList.add("copied");
      setTimeout(() => {
        btn.textContent = "Copiar Chave Pix";
        btn.classList.remove("copied");
      }, 2000);
    }

    let todosProdutos = [];
    let categoriaAtual = "Todas";

    function parseCSV(text) {
      const lines = text.trim().split(/\r?\n/);
      const headers = lines[0].split(",").map(h => h.replace(/^"|"$/g, "").trim());
      return lines.slice(1).map(line => {
        const values = [];
        let current = "", inQuotes = false;
        for (let char of line) {
          if (char === '"') { inQuotes = !inQuotes; }
          else if (char === ',' && !inQuotes) { values.push(current.trim()); current = ""; }
          else { current += char; }
        }
        values.push(current.trim());
        const obj = {};
        headers.forEach((h, i) => obj[h] = (values[i] || "").replace(/^"|"$/g, ""));
        return obj;
      });
    }

    async function carregarVitrine() {
      const grid = document.getElementById("productGrid");
      try {
        const response = await fetch(SHEET_CSV_URL + "&t=" + Date.now());
        if (!response.ok) throw new Error("Falha ao acessar planilha");
        const csvText = await response.text();
        const dados = parseCSV(csvText);

        todosProdutos = dados.filter(item => item.Ativo && item.Ativo.toUpperCase() === "SIM");

        montarCategorias();
        renderizarProdutos();
      } catch (erro) {
        grid.innerHTML = `<div class="status">Não foi possível carregar a planilha. Abra a planilha, toque em Compartilhar e mude o acesso para "Qualquer pessoa com o link".</div>`;
      }
    }

    function montarCategorias() {
      const bar = document.getElementById("categoryBar");
      const categorias = ["Todas", ...new Set(todosProdutos.map(p => p.Categoria).filter(Boolean))];
      bar.innerHTML = categorias.map(cat => `
        <button class="cat-btn ${cat === categoriaAtual ? 'active' : ''}" onclick="filtrarCategoria('${cat}')">
          ${cat}
        </button>
      `).join("");
    }

    function filtrarCategoria(cat) {
      categoriaAtual = cat;
      montarCategorias();
      renderizarProdutos();
    }

    function renderizarProdutos() {
      const grid = document.getElementById("productGrid");
      const termo = document.getElementById("searchInput").value.toLowerCase();

      const filtrados = todosProdutos.filter(p => {
        const bateCat = categoriaAtual === "Todas" || p.Categoria === categoriaAtual;
        const bateBusca = (p.Titulo || "").toLowerCase().includes(termo) || (p.Categoria || "").toLowerCase().includes(termo);
        return bateCat && bateBusca;
      });

      if (filtrados.length === 0) {
        grid.innerHTML = `<div class="status">Nenhuma oferta encontrada no momento.</div>`;
        return;
      }

      grid.innerHTML = filtrados.map(p => `
        <article class="card">
          ${p.Destaque ? `<span class="badge">${p.Destaque}</span>` : ""}
          <a href="${p.LinkAfiliado}" target="_blank" rel="noopener noreferrer" class="card-img-link">
            <img src="${p.Imagem || 'https://via.placeholder.com/300x200?text=Sem+Imagem'}" alt="${p.Titulo}" loading="lazy">
          </a>
          <div class="card-body">
            <div>
              <div class="card-cat">${p.Categoria || 'Oferta'}</div>
              <a href="${p.LinkAfiliado}" target="_blank" rel="noopener noreferrer" class="card-title-link">
                <h2 class="card-title">${p.Titulo}</h2>
              </a>
            </div>
            <div>
              <div class="card-price">${p.Preco}</div>
            </div>
            <a href="${p.LinkAfiliado}" target="_blank" rel="noopener noreferrer" class="buy-btn">
              Comprar Agora
            </a>
          </div>
        </article>
      `).join("");
    }

    document.getElementById("searchInput").addEventListener("input", renderizarProdutos);
    carregarVitrine();
  </script>
</body>
</html>
