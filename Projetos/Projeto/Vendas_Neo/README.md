# Vendas Neo — guia de aplicação

Relatório: **Relatorio de Vendas.pbix** · Página 1 (1920 × 1080). Só o design foi alterado: consultas, medidas e campos de cada visual estão intactos.

## Conteúdo
- `tema/VendasNeo.json` — tema (paleta, fontes e formatação padrão de cartões, gráfico de área, tabela e segmentador)
- `fundo/fundo_pagina1.png` — papel de fundo 1920 × 1080 (também em `.svg`, editável)
- `definicao/Report/definition/pages/5c303eae4146a096da4d/page.json` — cor da página
- `definicao/.../visuals/<id>/visual.json` — um arquivo por visual (17)

## Como aplicar
1. **Tema:** Exibição → Temas → Procurar temas → `VendasNeo.json`.
2. **Fundo:** Página 1 → Formatar página → Tela de fundo → Imagem → `fundo_pagina1.png`, ajuste **Ajustar**, transparência **0%**.
3. **Visuais (um por um):** no Power BI Desktop, Arquivo → Salvar como → **Projeto do Power BI (.pbip)**. Feche o Desktop e substitua cada `visual.json` (e o `page.json`) na pasta `<nome>.Report/definition/pages/5c303eae4146a096da4d/`. Reabra o `.pbip`. A pasta `definicao` já segue essa estrutura.
   Se preferir manual, use a tabela abaixo para posição e tamanho e a paleta para as cores.
4. **Segmentador:** Formatar → Configurações do segmentador → Estilo = **Lado a lado** (horizontal).

## Posição de cada visual
| Visual | Tipo | ID | x, y | largura × altura |
|---|---|---|---|---|
| Total Vendido | Cartão | `b2f22dff1fcf59b4b5ac` | 466, 120 | 189 × 128 |
| Custo Total | Cartão | `275d1c99ed08a2a1c461` | 771, 120 | 189 × 128 |
| Lucro Total | Cartão | `d55d59bdfe9a4b51ca78` | 1076, 120 | 189 × 128 |
| Margem de Lucro (%) | Cartão | `fa200c32f29965153fb8` | 1382, 120 | 189 × 128 |
| Número de Vendas Realizadas | Cartão | `e4020134ca2a817b2084` | 1687, 120 | 189 × 128 |
| Total Metas | Cartão | `8faef9a66e9235756184` | 466, 268 | 189 × 128 |
| Meta Atingida (%) | Cartão | `06a13760acd627609ebc` | 771, 268 | 189 × 128 |
| Receita Máxima | Cartão | `d20292d889b93e026f64` | 1076, 268 | 189 × 128 |
| Receita Média | Cartão | `9bfe6c1a1ee82f09e0ae` | 1382, 268 | 189 × 128 |
| Receita Mínima | Cartão | `589dd37b0402d6f15cf8` | 1687, 268 | 189 × 128 |
| Lucro Ano Anterior | Cartão | `dceb651b61a1d8b348c7` | 116, 120 | 234 × 128 |
| Acumulado Ano Vigente | Cartão | `db80b8f8cbc7770ba73b` | 116, 268 | 234 × 128 |
| Acumulado Ano Anterior | Cartão | `13bd00d4dd98ed402dfb` | 116, 416 | 234 × 128 |
| Taxa de Crescimento Anual (%) | Cartão | `81182967f0aed8935147` | 116, 564 | 234 × 128 |
| Mês × Acumulado Ano Vigente × Ano Anterior | Tabela | `96b327d3d2a1ba8b8eb7` | 44, 780 | 306 × 256 |
| Acumulado Ano Vigente por Mês | Gráfico de área | `acda2e296992f8075a41` | 398, 492 | 1474 × 544 |
| Ano (d_Calendário) | Segmentador | `c35c220b309065821cf8` | 1470, 30 | 410 × 44 |

## Paleta
Fundo `#0A0F1C` · painel `#121B2F` · borda `#22304D` · texto `#F1F5FB` · texto secundário `#8FA3BF`
Acentos: turquesa `#2DD4BF` · índigo `#818CF8` · âmbar `#FBBF24` · rosa `#FB7185` · azul `#38BDF8` · verde `#34D399` · violeta `#A78BFA`

## Observações
- Os painéis, ícones e títulos das seções estão desenhados no fundo; os visuais ficam transparentes por cima. Se mover um visual, mova também o painel (edite o `.svg`).
- A página "Modelagem" não foi alterada (só recebe as cores do tema).
- Fonte: Segoe UI (padrão do Power BI). O PNG usa Inter só para a renderização.
