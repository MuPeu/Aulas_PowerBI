# Vendas Verde — pacote de design · versão 3

## Conteúdo
- `tema/VendasVerde.json` — **tema único** para todas as páginas (cartões, segmentador, linhas, barras, rosca, área, mapa, tabela, matriz)
- `fundo/fundo_relatorio_vendas.png` — papel de fundo do **relatório atual** (o do seu `.pbix`), agora em verde
- `definicao/Report/definition/pages/5c303eae4146a096da4d/` — `page.json` e um `visual.json` por visual (17) do relatório atual, já recoloridos
- `fundo/fundo_verde.png` — template **Visão geral** (sem gráficos)
- `fundo/fundo_ano_vs_ano.png` — template **Ano vs Ano** (sem gráficos e sem botões de navegação)
- Todos os fundos também em `.svg` (editáveis)

## Como aplicar
1. **Tema:** Exibição → Temas → Procurar temas → `VendasVerde.json`. Reimporte, pois o arquivo mudou.
2. **Fundo (em cada página):** Formatar página → Tela de fundo → Imagem, ajuste **Ajustar**, transparência **0%**.
3. **Relatório atual, visuais um por um:** Arquivo → Salvar como → **Projeto do Power BI (.pbip)**. Feche o Desktop, substitua cada `visual.json` e o `page.json` em `<nome>.Report/definition/pages/5c303eae4146a096da4d/` e reabra. O segmentador de Ano deve ficar em Estilo = Lado a lado.
4. **Templates:** crie cada visual e cole x, y, largura e altura em Formatar → Geral → Propriedades → Tamanho e posição.

## A. Relatório atual — `fundo_relatorio_vendas.png`
| Visual | Tipo | x, y | largura × altura |
|---|---|---|---|
| Total Vendido | Cartão | 466, 120 | 189 × 128 |
| Custo Total | Cartão | 771, 120 | 189 × 128 |
| Lucro Total | Cartão | 1076, 120 | 189 × 128 |
| Margem de Lucro (%) | Cartão | 1382, 120 | 189 × 128 |
| Número de Vendas Realizadas | Cartão | 1687, 120 | 189 × 128 |
| Total Metas | Cartão | 466, 268 | 189 × 128 |
| Meta Atingida (%) | Cartão | 771, 268 | 189 × 128 |
| Receita Máxima | Cartão | 1076, 268 | 189 × 128 |
| Receita Média | Cartão | 1382, 268 | 189 × 128 |
| Receita Mínima | Cartão | 1687, 268 | 189 × 128 |
| Lucro Ano Anterior | Cartão | 116, 120 | 234 × 128 |
| Acumulado Ano Vigente | Cartão | 116, 268 | 234 × 128 |
| Acumulado Ano Anterior | Cartão | 116, 416 | 234 × 128 |
| Taxa de Crescimento Anual (%) | Cartão | 116, 564 | 234 × 128 |
| Mês × Acumulado Ano Vigente × Ano Anterior | Tabela | 44, 796 | 306 × 240 |
| Acumulado Ano Vigente por Mês | Gráfico de área | 398, 500 | 1474 × 536 |
| Ano (d_Calendário) | Segmentador | 1470, 30 | 410 × 44 |

Valores dos cartões: 28 pt no trilho esquerdo e 24 pt nos cartões principais, para não cortar o número.

## B. Template Visão geral — `fundo_verde.png`
| Visual | Tipo sugerido | x, y | largura × altura |
|---|---|---|---|
| Última atualização | Cartão ou caixa de texto (data) | 1736, 38 | 136 × 28 |
| Total Vendido | Cartão (só o valor; desligar rótulo de categoria) | 48, 212 | 268 × 109 |
| Vendas Efetuadas | Cartão (só o valor; desligar rótulo de categoria) | 48, 449 | 268 × 109 |
| Total Lucro | Cartão (só o valor; desligar rótulo de categoria) | 48, 686 | 268 × 109 |
| Margem de Lucro | Cartão (só o valor; desligar rótulo de categoria) | 48, 923 | 268 × 109 |
| Segmentador Ano | Segmentador em lista suspensa (sem cabeçalho) | 416, 158 | 293 × 36 |
| Segmentador País | Segmentador em lista suspensa (sem cabeçalho) | 805, 158 | 293 × 36 |
| Segmentador Fabricante | Segmentador em lista suspensa (sem cabeçalho) | 1194, 158 | 293 × 36 |
| Segmentador Segmento | Segmentador em lista suspensa (sem cabeçalho) | 1583, 158 | 293 × 36 |
| Total Vendido por País | Gráfico de rosca | 366, 308 | 324 × 322 |
| Total Vendido por Fabricante | Gráfico de rosca | 738, 308 | 324 × 322 |
| Total Vendido por Categoria | Gráfico de rosca | 1110, 308 | 324 × 322 |
| Top 10 produtos | Gráfico de barras horizontais (Top N = 10) | 1482, 308 | 392 × 322 |
| Total Vendido por Ano | Gráfico de área | 366, 748 | 732 × 286 |
| Mapa | Mapa de bolhas | 1146, 748 | 728 × 286 |

## C. Template Ano vs Ano — `fundo_ano_vs_ano.png`
| Visual | Tipo sugerido | x, y | largura × altura |
|---|---|---|---|
| Última atualização | Cartão ou caixa de texto (data) | 1736, 38 | 136 × 28 |
| Lucro Ano Atual | Cartão (só o valor; rótulo de categoria desligado) | 48, 212 | 268 × 109 |
| Lucro Ano Anterior | Cartão (só o valor; rótulo de categoria desligado) | 48, 449 | 268 × 109 |
| Margem de Lucro | Cartão (só o valor; rótulo de categoria desligado) | 48, 686 | 268 × 109 |
| Atingimento da Meta | Cartão (só o valor; rótulo de categoria desligado) | 48, 923 | 268 × 109 |
| Segmentador Ano | Segmentador em blocos (lado a lado), sem cabeçalho | 416, 158 | 444 × 36 |
| Segmentador País | Segmentador em lista suspensa (sem cabeçalho) | 956, 158 | 243 × 36 |
| Segmentador Fabricante | Segmentador em lista suspensa (sem cabeçalho) | 1295, 158 | 243 × 36 |
| Segmentador Segmento | Segmentador em lista suspensa (sem cabeçalho) | 1633, 158 | 243 × 36 |
| Lucro Total | Gráfico de linhas (legenda desligada) | 366, 308 | 908 × 304 |
| Lucro Acumulado | Gráfico de linhas (legenda desligada) | 366, 730 | 908 × 304 |
| Matriz de categorias | Matriz (Categoria › Subcategoria; Lucro, Lucro LY, YoY %) | 1322, 308 | 552 × 684 |

### Configuração dos visuais do Ano vs Ano
- **Gráficos de linhas:** legenda desligada (já está desenhada no painel). *Ano atual* em linha cheia `#10B981`; *Ano anterior* tracejada `#6EE7B7`. Rótulos de dados desligados ou só no último ponto.
- **Lucro Acumulado:** eixo Y começando em 0.
- **Matriz:** hierarquia Categoria › Subcategoria; no YoY %, Formatação condicional → Ícones (círculo verde = crescimento, triângulo amarelo = estável, losango vermelho = queda).
- **Ano:** Estilo = Lado a lado, cabeçalho desligado, seleção única.

## Ajustes manuais (o tema não alcança)
- **Rosca:** desligar o total no centro (ou reduzir a fonte) para não aparecer "$…".
- **Gráficos de área:** eixo Y começando em 0.
- **Top 10:** painel Filtros → Superior N = 10.
- **Mapa:** Formatar → Configurações do mapa → Estilo → Escuro.
- **Listas suspensas:** contorno mais discreto (`#2A5240`).

## Paleta
Fundo `#05100B` · painel `#112A1F` · borda `#2A5240` · texto `#F4FFF8` · secundário `#A9CDB9`
Verdes: esmeralda `#10B981` · menta `#6EE7B7` · limão `#A3E635` · jade `#34D399` · verde-água `#14B8A6` · folha `#4ADE80` · pinheiro `#059669` · chartreuse `#BEF264` · suave `#86EFAC`
Semânticas: bom `#4ADE80` · atenção `#FACC15` · ruim `#F87171`

## Observações
- Se mover um visual, mova também o painel dele (edite o `.svg`).
- A página "Modelagem" do relatório atual não foi alterada; ela só recebe as cores do tema.
- Fonte: Segoe UI (padrão do Power BI). O PNG usa Inter só na renderização.
