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

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: var(--bg);
      color: var(--text);
    }

    header {
      background: linear-gradient(180deg, #1e3a8a 0%, #172554 100%);
      border-bottom: 1px solid #3b82f6;
      padding: 24px 16px;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    header h1 {
      margin: 0 0 8px;
      font-size: 1.6rem;
    }

    header h1 span {
      color: var(--neon-green);
    }

    header p {
      margin: 0;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .controls {
      max-width: 1100px;
      margin: 20px auto 10px;
      padding: 0 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
    }

    .controls input,
    .controls select {
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid var(--card-border);
      background: #1e293b;
      color: var(--text);
      font-size: 0.95rem;
    }

    .grid {
      max-width: 1100px;
      margin: 16px auto 32px;
      padding: 0 16px;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 12px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 8px;
      background: #0f172a;
    }

    .badge {
      display: inline-block;
      background: var(--badge);
      color: var(--neon-green);
      font-size: 0.75rem;
      font-weight: bold;
      padding: 4px 8px;
      border-radius: 6px;
      width: fit-content;
    }

    .title {
      margin: 0;
      font-size: 1.05rem;
      line-height: 1.35;
    }

    .price {
      font-size: 1.25rem;
      font-weight: bold;
      color: #ffffff;
    }

    .btn-cta {
      display: block;
      text-align: center;
      text-decoration: none;
      background: var(--accent);
      color: #052e16;
      font-weight: bold;
      padding: 12px;
      border-radius: 8px;
      border: 2px solid var(--neon-green);
      box-shadow: 0 0 10px rgba(57, 255, 20, 0.55);
      animation: pulseNeon 1.8s infinite;
    }

    .btn-cta:hover {
      background: var(--accent-hover);
      color: #ffffff;
    }

    @keyframes pulseNeon {
      0%, 100% {
        box-shadow: 0 0 8px rgba(57, 255, 20, 0.45);
      }
      50% {
        box-shadow: 0 0 18px rgba(57, 255, 20, 0.95);
      }
    }

    .pix-box {
      max-width: 760px;
      margin: 0 auto 40px;
      padding: 20px 16px;
      background: #172554;
      border: 1px solid #3b82f6;
      border-radius: 12px;
      text-align: center;
    }

    .pix-box h2 {
      margin: 0 0 8px;
      font-size: 1.2rem;
    }

    .pix-key {
      display: inline-block;
      margin: 8px 0 14px;
      padding: 8px 12px;
      background: #0f172a;
      border-radius: 8px;
      font-family: monospace;
      word-break: break-all;
      color: var(--neon-green);
    }

    .btn-pix {
      background: #2563eb;
      color: #ffffff;
      border: 1px solid var(--neon-green);
      padding: 10px 16px;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;
    }

    .status {
      text-align: center;
      color: var(--muted);
      grid-column: 1 / -1;
      padding: 24px 12px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Vitrine de Ofertas <span>| Richard Bonetti</span></h1>
    <p>Seleção de produtos e oportunidades atualizadas</p>
  </header>

  <div class="controls">
    <input type="text" id="searchInput" placeholder="Buscar produto...">
    <select id="categoryFilter">
      <option value="">Todas as categorias</option>
    </select>
  </div>

  <main class="grid" id="productsGrid">
    <div class="status" id="statusMessage">Carregando ofertas...</div>
  </main>

  <section class="pix-box">
    <h2>Apoie o projeto via Pix</h2>
    <div>Titular: Richard Bonetti</div>
    <div class="pix-key" id="pixKeyText">f2987e83-c6b3-4c53-a1eb-9d31dbcf7518</div>
    <br>
    <button type="button" class="btn-pix" id="copyPixBtn">Copiar chave Pix</button>
    <div id="pixFeedback" style="margin-top:8px;color:#39ff14;font-size:0.9rem;"></div>
  </section>
  <script>
    // Cole entre as aspas a URL CSV publicada da sua planilha Google Sheets
    const SHEET_CSV_URL = "";

    const grid = document.getElementById("productsGrid");
    const statusMessage = document.getElementById("statusMessage");
    const searchInput = document.getElementById("searchInput");
    const categoryFilter = document.getElementById("categoryFilter");
    const copyPixBtn = document.getElementById("copyPixBtn");
    const pixKeyText = document.getElementById("pixKeyText");
    const pixFeedback = document.getElementById("pixFeedback");

    let allProducts = [];

    copyPixBtn.addEventListener("click", async () => {
      const key = pixKeyText.textContent.trim();
      try {
        await navigator.clipboard.writeText(key);
        pixFeedback.textContent = "Chave Pix copiada com sucesso!";
      } catch {
        const temp = document.createElement("textarea");
        temp.value = key;
        document.body.appendChild(temp);
        temp.select();
        document.execCommand("copy");
        document.body.removeChild(temp);
        pixFeedback.textContent = "Chave Pix copiada!";
      }
    });

    function parseCSVLine(line) {
      const result = [];
      let current = "";
      let inQuotes = false;

      for (let i = 0; i < line.length; i++) {
        const char = line[i];
        const next = line[i + 1];

        if (char === '"' && inQuotes && next === '"') {
          current += '"';
          i++;
        } else if (char === '"') {
          inQuotes = !inQuotes;
        } else if (char === "," && !inQuotes) {
          result.push(current.trim());
          current = "";
        } else {
          current += char;
        }
      }
      result.push(current.trim());
      return result;
    }

    function csvToProducts(csvText) {
      const lines = csvText.split(/\r?\n/).filter(l => l.trim() !== "");
      if (lines.length < 2) return [];

      const headers = parseCSVLine(lines[0]).map(h => h.toLowerCase());
      const idx = (name) => headers.indexOf(name);

      return lines.slice(1).map(line => {
        const cols = parseCSVLine(line);
        return {
          nome: cols[idx("nome")] || cols[idx("titulo")] || cols[idx("produto")] || "Oferta",
          preco: cols[idx("preco")] || cols[idx("valor")] || "",
          imagem: cols[idx("imagem")] || cols[idx("foto")] || "",
          link: cols[idx("link")] || cols[idx("url")] || "#",
          categoria: cols[idx("categoria")] || "Geral",
          ativo: (cols[idx("ativo")] || "SIM").toUpperCase()
        };
      }).filter(item => item.ativo === "SIM");
    }

    function populateCategories(items) {
      const categories = [...new Set(items.map(i => i.categoria).filter(Boolean))];
      categoryFilter.innerHTML = '<option value="">Todas as categorias</option>';
      categories.forEach(cat => {
        const opt = document.createElement("option");
        opt.value = cat;
        opt.textContent = cat;
        categoryFilter.appendChild(opt);
      });
    }

    function renderProducts() {
      const query = searchInput.value.toLowerCase().trim();
      const selectedCat = categoryFilter.value;

      const filtered = allProducts.filter(item => {
        const matchesText = !query ||
          item.nome.toLowerCase().includes(query) ||
          item.categoria.toLowerCase().includes(query);
        const matchesCat = !selectedCat || item.categoria === selectedCat;
        return matchesText && matchesCat;
      });

      grid.innerHTML = "";

      if (!filtered.length) {
        grid.innerHTML = '<div class="status">Nenhuma oferta encontrada no momento.</div>';
        return;
      }

      filtered.forEach(item => {
        const card = document.createElement("article");
        card.className = "card";

        const imgHtml = item.imagem
          ? `<img src="${item.imagem}" alt="${item.nome}" loading="lazy">`
          : "";

        card.innerHTML = `
          <div>
            ${imgHtml}
            <div class="badge">${item.categoria}</div>
            <h3 class="title">${item.nome}</h3>
          </div>
          <div>
            ${item.preco ? `<div class="price">${item.preco}</div>` : ""}
            <a class="btn-cta" href="${item.link}" target="_blank" rel="noopener noreferrer">Ver oferta</a>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    async function loadSheet() {
      if (!SHEET_CSV_URL) {
        statusMessage.textContent = "Configure a URL CSV da sua planilha Google Sheets no código.";
        return;
      }

      try {
        const response = await fetch(SHEET_CSV_URL);
        if (!response.ok) throw new Error("Falha ao acessar planilha");
        const csvText = await response.text();
        allProducts = csvToProducts(csvText);
        populateCategories(allProducts);
        renderProducts();
      } catch (err) {
        statusMessage.textContent = "Não foi possível carregar os produtos da planilha agora.";
      }
    }

    searchInput.addEventListener("input", renderProducts);
    categoryFilter.addEventListener("change", renderProducts);

    loadSheet();
  </script>
</body>
</html>
