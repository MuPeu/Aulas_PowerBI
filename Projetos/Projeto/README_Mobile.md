# Atualização do projeto — página Mobile

## O que foi alterado

Foi criada a página **Mobile** no projeto Power BI, em formato vertical (360 × 1960), com rolagem vertical por meio da opção **Ajustar à largura**.

A página reutiliza os campos, medidas e visuais já existentes no relatório:

- **Indicadores:** Total Vendido, Vendas Realizadas, Lucro Total e Margem de Lucro.
- **Filtros:** Ano, País, Fabricante e Segmento.
- **Gráficos:** Total Vendido por Ano, País, Fabricante e Categoria, além de Vendas por Produto.
- **Identidade visual:** fundo escuro e painéis verdes, seguindo o tema Vendas Verde já presente no projeto.

As páginas existentes e o modelo semântico foram mantidos. Os filtros da página Mobile atuam nos visuais dessa página; não foi configurada sincronização de segmentadores com as outras páginas.

## Como abrir

1. Extraia a pasta `Projeto`.
2. Abra **`Relatorio de Vendas.pbip`** no Power BI Desktop.
3. Selecione a página **Mobile** na navegação de páginas.
4. Confira a disposição e, se necessário, ajuste a visualização para **Ajustar à largura**.

## Observação sobre o arquivo PBIX

O arquivo `Relatorio de Vendas.pbix` incluído neste pacote é a cópia original recebida e **não contém as alterações da página Mobile**. As alterações foram feitas na estrutura do projeto **PBIP**. Para gerar um PBIX atualizado, abra o PBIP no Power BI Desktop e use **Salvar como** para criar um novo `.pbix`.

## Validação

Os arquivos JSON da definição do relatório foram verificados quanto à validade sintática e os novos visuais foram construídos a partir de visuais já existentes no próprio relatório. A renderização final deve ser conferida no Power BI Desktop, pois esse ambiente não executa o mecanismo de renderização do Power BI.
