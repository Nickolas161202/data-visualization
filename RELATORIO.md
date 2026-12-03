# Relatório

> [!CAUTION]
>
> - Você <ins>**não**</ins> **pode utilizar ferramentas de IA para escrever este relatório**.

## Identificação

- **Nome**: <mark>`Nickolas Xisto Machado`</mark>
- **Cartão UFRGS:** <mark>`00341038`</mark>

## Dados utilizados

> [!IMPORTANT]
>
> - Os dados utilizados devem ser informados como **links** para as fontes originais.
> - Se houver mais de um conjunto de dados, liste todos separadamente.
> - Para cada conjunto de dados, inclua também uma **descrição curta** explicando os dados.

1. **Dataset 1**: <mark>`https://data-explorer.oecd.org/vis?lc=en&df[ds]=DisseminateFinalDMZ&df[id]=DSD_NAMAIN10%40DF_TABLE1_EXPENDITURE_HCPC&df[ag]=OECD.SDD.NAD&df[vs]=2.0&dq=A.AUS%2BAUT%2BBEL%2BCAN%2BCHL%2BCOL%2BCRI%2BCZE%2BDNK%2BEST%2BFIN%2BFRA%2BDEU%2BGRC%2BHUN%2BISL%2BIRL%2BISR%2BITA%2BJPN%2BKOR%2BLVA%2BLTU%2BLUX%2BMEX%2BNLD%2BNZL%2BNOR%2BPOL%2BPRT%2BSVK%2BSVN%2BESP%2BSWE%2BCHE%2BTUR%2BGBR%2BUSA...P41_POP%2BB1GQ_POP.......&lom=LASTNPERIODS&lo=10&to[TIME_PERIOD]=false&vw=ov
`</mark>
    * **Descrição curta**: <mark>`GDP e AIC Per capita para países da OECD. GDP é uma medida de crescimento do país equivalente ao PIB. AIC per capita é quanto um habitante gasta. Ambos os valores normalizados pelo poder de compra em dólar`</mark>
2. **Dataset 2**: <mark>`https://data-explorer.oecd.org/vis?pg=0&bp=true&snb=42&df[ds]=dsDisseminateFinalDMZ&df[id]=DSD_HW%40DF_AVG_ANN_HRS_WKD&df[ag]=OECD.ELS.SAE&df[vs]=1.0&dq=AUS%2BAUT%2BBEL%2BCAN%2BCHL%2BCOL%2BCRI%2BCZE%2BDNK%2BEST%2BFIN%2BFRA%2BDEU%2BGRC%2BHUN%2BISL%2BIRL%2BISR%2BITA%2BJPN%2BKOR%2BLVA%2BLTU%2BLUX%2BMEX%2BNLD%2BNZL%2BNOR%2BPOL%2BPRT%2BSVK%2BSVN%2BESP%2BSWE%2BCHE%2BTUR%2BGBR%2BUSA%2BOECD......A.._T....&to[TIME_PERIOD]=false&pd=2010,&isAvailabilityDisabled=false&page=0&tm=annual%20working%20hours
`</mark>
    * **Descrição curta**: <mark>`Horas anuais trabalhadas per capita. Considera tanto trabalhos de tempo integral quanto trabalhos de meio período.`</mark>
3. **Dataset 3**: <mark>`https://data-explorer.oecd.org/vis?fs[0]=Topic,0%7CEmployment%23JOB%23&pg=20&fc=Topic&bp=true&snb=68&df[ds]=dsDisseminateFinalDMZ&df[id]=DSD_LFS%40DF_IALFS_EMP_WAP_Q&df[ag]=OECD.SDD.TPS&df[vs]=1.0&dq=.EMP_WAP.._Z.Y._T.Y_GE15..A&to[TIME_PERIOD]=false&pd=2024`</mark>
    * **Descrição curta**: <mark>Taxa de empregabilidade dos países da OECD de empregados maiores de 15 anos</mark>

## Código-fonte da visualização

> [!IMPORTANT]
>
> - Indique abaixo onde está, dentro deste repositório, o código-fonte usado para gerar a visualização.

- **Arquivo principal**: <mark>`src\labfcg.py`</mark>
- **Arquivos complementares (se houver)**: <mark>`<preencher>`</mark>

## Imagem da visualização gerada

> [!IMPORTANT]
>
> - Insira aqui uma imagem da visualização criada por você. Troque `imagem-da-visualizacao.png` pelo caminho correto do arquivo no repositório. 
> - Se você criou alguma visualização interativa, então descreva aqui como acessá-la. Por exemplo, se for uma página HTML, coloque o link, ou se for uma visualização 3D, descreva como compilar e executar o código. 

<mark>`<preencher abaixo>`</mark>

![Visualização resultante](src\scatter.png)

## Descrição da visualização

### Legenda (*caption*)

> [!IMPORTANT]
>
> - Escreva um texto curto explicando como interpretar a visualização. Descreva os elementos visuais, eixos, cores, símbolos ou interações relevantes.
> - Este texto seria a legenda (*caption*) que acompanharia a figura em uma publicação, por exemplo.

<mark>`O gráfico mostra a comparação de poder de compra(AIC), horas anuais trabalhadas e poder de compra por GDP (PIB) para países da OECD em 2024. Quanto mais à esquerda, menos horas trabalhadas, quanto mais acima, maior o poder de compra per capita. Em relação às cores, quanto mais clara a cor, maior a fração de PIB per capita e AIC per capita.  `</mark>


![Visualização resultante](src\table.png)

## Descrição da visualização

### Legenda (*caption*)

> [!IMPORTANT]
>
> - Escreva um texto curto explicando como interpretar a visualização. Descreva os elementos visuais, eixos, cores, símbolos ou interações relevantes.
> - Este texto seria a legenda (*caption*) que acompanharia a figura em uma publicação, por exemplo.

<mark>`A tabela contém vários indicadores relacionando GDP, AIC e horas trabalhadas. no eixo x (abaixo da tabela) estão os nomes de cada indicador, no eixo y (no lado esquerdo) estão as siglas de cada indicador. As cores atribuídas estão relacionadas à média individual da cada indicador, quanto mais vermelha a célula, mais acima da média o valor do indicador está. Logo quanto mais azul, mais abaixo, e quanto mais clara, mais próxima da média.`</mark>
### Conclusão demonstrada pela visualização

> [!IMPORTANT]
>
> - Escreva uma conclusão curta sobre os dados com base na visualização.
> - Explique qual insight, padrão ou tendência pode ser observado.

<mark>`O objetivo desta investigação é observar o quanto do PIB  do país retorna como consumo individual efetivo  (AIC) para os países da OECD. Através do gráfico, pode-se visualizar que países que trabalham menos apresentam um maior consumo, apresentando um AIC/GDP acima da média, indicando que uma parcela menor do GDP é investida ou se torna saldo positivo, com exceção da Noruega e Dinamarca. já no quadrante superior direito, temos dois casos de exceção onde trabalhar mais significa consumir mais, especialmente o caso do Estados Unidos, que possui o maior AIC, e maior e um alto AIC/GDP, podendo indicar alto retorno do GDP à população. No quadrante inferior esquerdo temos países com horas próximas da média e AIC baixo, o que sugere que a diferença vem da produtividade, enquanto o quadrante inferior direito reflete os países com maiores horas trabalhadas, mas com AIC piores que países de outros quadrantes. Outro  ponto a se verificar, é que países  que trabalham mais não necessariamente possuem um consumo individual per capita maior, sendo o Chile o exemplo principal, com maior quantidade de horas trabalhadas, e menor AIC per capita.
A tabela complementa os dados mostrados nos gráficos, onde podemos verificar que as horas chilenas per capita valem menos que as horas norueguesas.


Observações: 
(I) A Irlanda(IRL) é um caso atípico, seu GDP per capita é inflacionado por multinacionais. Fonte: https://www.economicsonline.co.uk/global_economics/why-is-irelands-gdp-per-capita-so-high.html/
 `</mark>
