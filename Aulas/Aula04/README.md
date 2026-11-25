<h1>Anotações da Aula 04 - 19/11/2026</h1>
<p>Continuação do <a href="../../Projeto/">Projeto</a></p>
<p>Início do projeto <a href="../../Projeto_IA/">Projeto_IA</a></p>
<hr>
<h3><a href="../../Projeto/">Projeto</a></h3>
<p>Criação de um calendário auto-incremental.</p>
<p>Código do calendário</p>
<pre>
    <code class="m">
    let
        //Data Mínima
        DataMin = List.Min(f_Vendas[Data]),
        AnoMin = Date.Year(DataMin),
        DataInicial = #date(AnoMin, 1, 1),
        //
        //Data Máxima
        DataMax = List.Max(f_Vendas[Data]),
        AnoMax = Date.Year(DataMax),
        DataFinal = #date(AnoMax, 12, 31),
        //
        //Duração em Dias = (DataMax-DataMin)+1
        Duracao = Duration.Days(DataFinal-DataInicial)+1,
        //
        Fonte = List.Dates(DataInicial, Duracao, #duration(1, 0, 0, 0)),
        #"Convertido para Tabela" = Table.FromList(Fonte, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
        #"Colunas Renomeadas" = Table.RenameColumns(#"Convertido para Tabela",{{"Column1", "Data"}}),
        #"Tipo Alterado" = Table.TransformColumnTypes(#"Colunas Renomeadas",{{"Data", type date}})
    in
        #"Tipo Alterado"
    </code>
</pre>