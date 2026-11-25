<!DOCTYPE html>
<html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
    <body>
        <header>
            <h1>Aulas de Power BI e Análise de Dados</h1>
            <p>Repositório de anotações e roteiros de estudo sobre o Microsoft Power BI, desde a preparação do ambiente até a criação e publicação de relatórios.</p>
        </header>
        <main>
            <section>
                <h2>Sobre o Power BI</h2>
                <p>O <strong>Microsoft Power BI</strong> é uma ferramenta de análise e visualização de dados. Com ele, é possível conectar diferentes fontes de informação, tratar e organizar os dados, criar modelos, desenvolver cálculos e apresentar os resultados por meio de relatórios interativos.</p>
                <p>Este repositório reúne materiais práticos que acompanham as principais etapas desse processo, utilizando o Power BI Desktop, o Power Query, as linguagens M e DAX e o Power BI Serviço.</p>
            </section>
            <section>
                <h2>Objetivo dos materiais</h2>
                <p>Os roteiros têm como objetivo apresentar, de forma progressiva, os recursos utilizados na construção de um relatório de análise de vendas. As atividades passam pela conexão com arquivos, preparação dos dados, criação de relacionamentos, elaboração de medidas e desenvolvimento da apresentação visual.</p>
            </section>
            <section>
                <h2>Conteúdo dos roteiros</h2>
                <ol>
                    <li>
                        <h3>Instalação do Power BI Desktop</h3>
                        <p>Apresenta duas formas de instalar o Power BI Desktop: por meio do download disponibilizado pela Microsoft ou pela Microsoft Store.</p>
                        <p><a href="./Extra/Roteiros/00-Instalação Power BI.pdf"><code>00-Instalação Power BI.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Configurações iniciais</h3>
                        <p>Reúne configurações do aplicativo relacionadas à detecção automática de colunas e cabeçalhos, aos tipos de dados, à exibição de mapas e ao separador de argumentos utilizado nas fórmulas DAX.</p>
                        <p><a href="./Extra/Roteiros/01-Configurações Iniciais.pdf"><code>01-Configurações Iniciais.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Extração de dados</h3>
                        <p>Mostra como preparar os arquivos do projeto e conectar fontes de dados ao Power BI. O roteiro trabalha com arquivos CSV, pastas com arquivos e planilhas Excel, além da inserção manual de dados. Também apresenta a interface do Power Query e sua função no processo de ETL (extração, transformação e carregamento).</p>
                        <p><a href="./Extra/Roteiros/02-Extrair Dados.pdf"><code>02-Extrair Dados.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Transformação e tratamento de dados</h3>
                        <p>Apresenta operações realizadas no Power Query, como remover linhas, transpor dados, promover cabeçalhos, ajustar tipos de dados, preencher valores, substituir informações, criar colunas e combinar consultas. Também aborda a organização das consultas em tabelas fato e dimensão.</p>
                        <p><a href="./Extra/Roteiros/03-Tranformar Dados.pdf"><code>03-Tranformar Dados.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Criação da tabela de calendário</h3>
                        <p>Ensina a criar a tabela <code>d_Calendario</code> com a linguagem M. O calendário é construído de forma dinâmica, considerando a menor e a maior data da tabela de vendas. O roteiro também inclui a criação de colunas de ano, mês e nome do mês.</p>
                        <p><a href="./Extra/Roteiros/04-Tabela d_Calendário.pdf"><code>04-Tabela d_Calendário.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Modelagem de dados</h3>
                        <p>Explica a organização do modelo de dados e a criação de relacionamentos entre tabelas fato e dimensão. Também apresenta a tabela de anos utilizada para relacionar as informações de metas e calendário.</p>
                        <p><a href="./Extra/Roteiros/05-Modelar Dados.pdf"><code>05-Modelar Dados.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Medidas DAX</h3>
                        <p>Apresenta a criação e a organização de medidas em uma tabela específica. Entre os cálculos trabalhados estão total vendido, quantidade de vendas, custo, lucro, margem de lucro, metas, lucro do ano anterior, YTD (acumulado no ano) e YoY (taxa de crescimento em relação ao ano anterior).</p>
                        <p><a href="./Extra/Roteiros/06-Medidas DAX.pdf"><code>06-Medidas DAX.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Criação de templates</h3>
                        <p>Aborda a criação e a utilização de templates no Power BI, incluindo modelos <code>.pbit</code>, imagens de fundo, temas personalizados e arquivos JSON. Também apresenta o template voltado à visualização em dispositivos móveis.</p>
                        <p><a href="./Extra/Roteiros/07-Criar Templates.pdf"><code>07-Criar Templates.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Criação de relatórios</h3>
                        <p>Orientações para montar dashboards de vendas e análises de ano a ano. O roteiro trabalha com cartões, gráficos, filtros, segmentações, indicadores, imagens, botões e organização das páginas, além de apresentar uma versão do relatório para dispositivos móveis.</p>
                        <p><a href="./Extra/Roteiros/08-Criar Relatório.pdf"><code>08-Criar Relatório.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Implementação do modo escuro</h3>
                        <p>Mostra como criar uma opção para alternar entre os modos claro e escuro do relatório. A atividade utiliza a tabela <code>tb_DarkMode</code>, um botão Toggle e medidas DAX para aplicar cores de fundo e de fonte por meio de formatação condicional.</p>
                        <p><a href="./Extra/Roteiros/09-Modo Dark.pdf"><code>09-Modo Dark.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Publicação no Power BI Serviço</h3>
                        <p>Apresenta o processo de acesso ao Power BI Serviço, publicação de relatórios a partir do Power BI Desktop, consulta dos itens publicados no espaço de trabalho e gerenciamento do código de acesso ao relatório.</p>
                        <p><a href="./Extra/Roteiros/10-PBI Publicação.pdf"><code>10-PBI Publicação.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Configuração das fontes de dados</h3>
                        <p>Explica como corrigir os caminhos das fontes quando os arquivos do projeto são movidos para outra pasta ou computador. Após ajustar as conexões, o roteiro orienta a atualizar as consultas.</p>
                        <p><a href="./Extra/Roteiros/11-Configuração da fonte de dados.pdf"><code>11-Configuração da fonte de dados.pdf</code></a></p>
                    </li>
                    <li>
                        <h3>Data e hora da atualização do relatório</h3>
                        <p>Ensina a criar uma consulta com a expressão <code>DateTime.LocalNow()</code> e exibir o resultado em um cartão, permitindo informar a data e o horário da última atualização do relatório.</p>
                        <p><a href="./Extra/Roteiros/12-Data de Atualização do seu relatório.pdf"><code>12-Data de Atualização do seu relatório.pdf</code></a></p>
                    </li>
                </ol>
            </section>
            <section>
                <h2>Ferramentas e recursos utilizados</h2>
                <ul>
                    <li><strong>Power BI Desktop:</strong> criação de modelos, medidas e relatórios.</li>
                    <li><strong>Power Query:</strong> conexão, extração, transformação e carregamento de dados.</li>
                    <li><strong>Linguagem M:</strong> criação e edição de consultas no Power Query.</li>
                    <li><strong>DAX (Data Analysis Expressions):</strong> criação de medidas e cálculos para análise dos dados.</li>
                    <li><strong>Microsoft Excel e arquivos CSV:</strong> fontes de dados utilizadas nas atividades.</li>
                    <li><strong>Arquivos JSON:</strong> configuração e importação de temas personalizados.</li>
                    <li><strong>Power BI Serviço:</strong> publicação e gerenciamento de relatórios.</li>
                </ul>
            </section>
            <section>
                <h2>Fluxo de trabalho</h2>
                <p>De maneira geral, as atividades seguem esta sequência:</p>
                <ol>
                    <li>Instalar e configurar o Power BI Desktop.</li>
                    <li>Conectar e extrair os dados das fontes disponíveis.</li>
                    <li>Tratar e transformar os dados no Power Query.</li>
                    <li>Criar tabelas auxiliares e estruturar o modelo de dados.</li>
                    <li>Estabelecer os relacionamentos entre as tabelas.</li>
                    <li>Desenvolver medidas e cálculos utilizando DAX.</li>
                    <li>Construir e personalizar os relatórios e dashboards.</li>
                    <li>Publicar o relatório e configurar sua atualização.</li>
                </ol>
            </section>
            <section>
                <h2>Observação</h2>
                <p>Os documentos deste repositório são roteiros de estudo e prática. Algumas opções e telas do Power BI podem apresentar diferenças conforme a versão do aplicativo utilizada.</p>
            </section>
        </main>
        <footer>
            <p>Materiais de estudo sobre Power BI e análise de dados.</p>
        </footer>
    </body>
</html>
