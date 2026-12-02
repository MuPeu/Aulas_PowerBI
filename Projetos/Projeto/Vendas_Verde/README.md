# Vendas Verde — template (sem gráficos)

Página de 1920 × 1080 com títulos, ícones, painéis e espaços reservados. Os gráficos entram por cima, nas posições abaixo.

## Conteúdo
- `fundo/fundo_verde.png` — papel de fundo 1920 × 1080 (também em `.svg`, editável)
- `tema/VendasVerde.json` — tema verde (paleta, fontes e formatação padrão de cartão, segmentador, rosca, barras, área, mapa e tabela)

## Como aplicar
1. **Tema:** Exibição → Temas → Procurar temas → `VendasVerde.json`.
2. **Fundo:** Formatar página → Tela de fundo → Imagem → `fundo_verde.png`, ajuste **Ajustar**, transparência **0%**.
3. **Visuais:** crie cada visual, cole x, y, largura e altura em Formatar → Geral → Propriedades → Tamanho e posição (tabela abaixo). O tema já deixa fundo, borda e cabeçalho desligados, porque os painéis estão no fundo.
4. **Cartões KPI:** os títulos já estão no fundo, então deixe o rótulo de categoria desligado (o tema faz isso).
5. **Segmentadores:** Estilo = Lista suspensa, cabeçalho desligado.

## Posição de cada visual
| Visual | Tipo sugerido | x, y | largura × altura |
|---|---|---|---|
| Última atualização | Cartão ou caixa de texto (data) | 1778, 38 | 98 × 28 |
| Total Vendido | Cartão (só o valor; desligar rótulo de categoria) | 48, 212 | 268 × 109 |
| Vendas Efetuadas | Cartão (só o valor; desligar rótulo de categoria) | 48, 449 | 268 × 109 |
| Total Lucro | Cartão (só o valor; desligar rótulo de categoria) | 48, 686 | 268 × 109 |
| Margem de Lucro | Cartão (só o valor; desligar rótulo de categoria) | 48, 923 | 268 × 109 |
| Segmentador Ano | Segmentador em lista suspensa (sem cabeçalho) | 416, 158 | 293 × 36 |
| Segmentador País | Segmentador em lista suspensa (sem cabeçalho) | 805, 158 | 293 × 36 |
| Segmentador Fabricante | Segmentador em lista suspensa (sem cabeçalho) | 1194, 158 | 293 × 36 |
| Segmentador Seguimento | Segmentador em lista suspensa (sem cabeçalho) | 1583, 158 | 293 × 36 |
| Total Vendido por País | Gráfico de rosca | 366, 308 | 324 × 322 |
| Total Vendido por Fabricante | Gráfico de rosca | 738, 308 | 324 × 322 |
| Total Vendido por Categoria | Gráfico de rosca | 1110, 308 | 324 × 322 |
| Top 10 produtos | Gráfico de barras horizontais (Top N = 10) | 1482, 308 | 392 × 322 |
| Total Vendido por Ano | Gráfico de área | 366, 748 | 732 × 286 |
| Mapa | Mapa de bolhas | 1146, 748 | 728 × 286 |

## Paleta
Fundo `#06120D` · painel `#0E1F18` · borda `#1D3A2D` · texto `#F0FBF5` · texto secundário `#8DB5A0`
Verdes: esmeralda `#10B981` · menta `#6EE7B7` · limão `#A3E635` · jade `#34D399` · verde-água `#14B8A6` · folha `#4ADE80` · pinheiro `#059669` · chartreuse `#BEF264`
Semânticas: bom `#4ADE80` · atenção `#FACC15` · ruim `#F87171`

## Observações
- Se mover um visual, mova também o painel dele (edite o `.svg`).
- Fonte: Segoe UI (padrão do Power BI). O PNG usa Inter só na renderização.
- Os nomes dos campos (Ano, País, Fabricante, Seguimento) seguem a imagem de referência; ajuste para as colunas do seu modelo.
