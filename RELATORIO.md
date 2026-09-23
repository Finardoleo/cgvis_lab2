# Relatório - Coelinhos do Brasil

> [!CAUTION]
> - Lembre-se que você <ins>**não pode utilizar ferramentas de IA para
>   escrever este relatório**</ins>

## Dados do aluno

- **Cartão UFRGS**: <mark>'00595687'</mark>
- **Nome**: <mark>`Leonardo Greco Fin`</mark>

## Passos que eu segui para resolver o problema especificado (em formato de *"prompt"*)

> [!IMPORTANT]
> - Coloque aqui todas as informações necessárias para que alguém
>   (pessoa ou ferramenta de IA) possa reproduzir os seus passos para
>   solucionar o problema
> - Escreva em formato imperativo, como se fosse um *prompt* com as
>   instruções a serem seguidas na solução do problema
> - Seja objetivo e conciso: quanto *menos palavras* você utilizar,
>   melhor
> - Seja técnico e use terminologia adequada: assuma que quem irá ler
>   os seus passos possui conhecimento de Ciência da Computação e
>   Computação Gráfica
> - Caso você queira incluir informações "longas" (como algum *prompt*
>   grande usado com alguma ferramenta de IA), crie arquivos à parte e
>   adicione links no texto (por exemplo, crie o arquivo `PROMPTS.md`
>   e adicione um link markdown `[os prompts detalhados estão
>   aqui](PROMPTS.md)`)
> - Novamente, lembre-se que você *não pode utilizar ferramentas
>   de IA para escrever este relatório*

<mark>`

    - Aumente o valor da varíavel farplane para garantir que todo o cen´ario seja visível pela câmera ao mesmo tempo
    - Ajuste a escala do chão para acomodar corretamente o tamanho da bandeira desejada
    - Crie uma função única para desenhar um coelho e, usando a matriz de modelagem do coelho como coordenadas relativas, posicionar a boina em sua cabeça (neste contexto a boiana é uma esféra marrom, é necessário adicionar o RGB da cor marrom em shader_fragment.gisl para quando surface_type == 7 e definir em main.cpp BROWN_HAT_SURFACE = 7) 
    - Defina as dimensões do perímetro da bandeira em número de coelhos
    - Use dois loops para desenhar os lados maiores e menos do retângulo exterior
    - Calcule a posição de cada coelho em função de tempo para produzir movimento
    - Defina 4 pontos para criar um losango dentro do perímetro da bandeira
    - Crie caminhos entre esses pontos para movimentar os coelhos ao longo das arretas
    - Crie um círculo dentro do losango
    - Use o seno e cosseno para gerar as posições dos coelhos ao redor do centro 
    - Distribua os coelhos pela circunferência com um espaçamento uniforme


`</mark>

## Principais dificuldades encontradas durante o desenvolvimento (formato livre)

<mark>`
Certamente minha maior dificuldade é com a movimentação dos coelhos. Até o momento de escrita apenas fui capaz de fazer os coelhos se deslocarem em linha reta. Entretanto, não consegui de forma satisfatória arrumar a direção e sentido em que os coelhos estão virados e adicionar uma animação semelhante ao de salto. Em alguma tentativas os coelhos se movimentavam de uma forma análoga a saltar, mas o movimento era mais semelhante a um espiral avançando pelo eixo.
`</mark>

## Você acha que conseguiu resolver o problema de forma adequada?

<mark>`
Até o momento de escrita eu acredito que não consegui resolver o problema de forma adequada. Apesar de certamente ter conseguido uma base para o resto da tarefa, ainda não fui capaz de resolver os detalhes mais complexos.
`</mark>

## Se você quiser compartilhar mais alguma coisa, coloque aqui:

<mark>`
Justamente por ser a parte em que mais estava com dificuldade, tentei muita conversar com ferramentas de IA acopladas ao VsCode sobre como direcionar os coelhos da forma desejada e fazer o 'pulo'. Entretanto, possivelmente por uma questão de incapacidade de minha de expressar transformações de forma menos abstrata não consegui chegar muito longe em minhas discussões sobre a orientação dos coelhos. Porém, ao experimentar com as movimentações de 'pulo', consegui expressar de forma mais número o tipo de tranformações que desejava em qual sentido e em relação a qual eixo.
`</mark>

## Se você possui alguma sugestão para o professor sobre esta atividade, coloque aqui:

<mark>`<preencher>`</mark>
