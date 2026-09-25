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

    - Aumente o valor da variável farplane para  que todo o cenário seja visível pela câmera ao mesmo tempo;
    - Ajuste a escala do chão para acomodar o tamanho de bandeira desejado;
    - Crie uma função única para desenhar um coelho com ua boina, usando a matriz de modelagem do próprio coelho como referência para posicionar a boina, a boina nesse contexto é uma esfera marrom, então adicione a cor marrom em shader_fragment.glsl para surface_type == 7 e defina BROWN_HAT_SURFACE = 7 na mai;
    - Defina as dimensões do perímetro da bandeira em número de coelhos, para esse trabalho usei o video de referência e contei 8 coelhos de comprimento e 6 de largura.
    - Desenhe o retângulo externo da bandeira com dois loops principais, um para os lados menores e outro para os maiores, posicionando os coelhos ao longo das bordas.
    - Defina quatro pontos para formar o losango interno e calcule as posições dos coelhos ao longo de cada aresta do polígono, mantendo a mesma velocidade de movimentação em todos os trechos. Novamente defina o lado do losango em número de coelhos, seguindo o video de referência eu defini 4 coelhos por lado.
    - Crie o círculo interno usando funções trigonométricas e distribua os coelhos ao longo da circunferência com espaçamento uniforme. Usando o video de referência defini 8 coelhos para servir como círculo.
    - Calcule a posição de TODOS coelho em função do tempo com fmod e uma velocidade global, garantindo que todos os grupos se movam sincronizados.
    - Determine para cada gurpo de coelhos o vetor de deslocamento do próximo ponto do caminho e calcule o ângulo correspondente com atan2(dz, dx).
    - Aplique a rotação do corpo do coelho em torno do eixo Y antes de desenhá-lo.
    - Aplique uma elevação vertical em y usando seno para simular um salto inclinando o coelho.

    


`</mark>

## Principais dificuldades encontradas durante o desenvolvimento (formato livre)

<mark>`
Certamente minha maior dificuldade é com a movimentação dos coelhos. Até o momento de escrita apenas fui capaz de fazer os coelhos se deslocarem em linha reta. Entretanto, não consegui de forma satisfatória arrumar a direção e sentido em que os coelhos estão virados e não estou satisfeito com a animação de salto dos coelhos.
`</mark>

## Você acha que conseguiu resolver o problema de forma adequada?

<mark>`
Até o momento de escrita eu acredito que não consegui resolver o problema de forma adequada. Apesar de certamente ter conseguido uma base para o resto da tarefa, meu trabalho é grosseiro e precisa ser refinado para ficar da forma que eu gostaria.
`</mark>

## Se você quiser compartilhar mais alguma coisa, coloque aqui:

<mark>`
Justamente por ser a parte em que mais estava com dificuldade, tentei muita conversar com ferramentas de IA acopladas ao VsCode sobre como direcionar os coelhos da forma desejada e fazer o 'pulo'. Entretanto, possivelmente por uma questão de incapacidade de minha de expressar transformações de forma menos abstrata não consegui chegar muito longe em minhas discussões sobre a orientação dos coelhos. Porém, ao experimentar com as movimentações de 'pulo', consegui expressar de forma mais número o tipo de tranformações que desejava em qual sentido e em relação a qual eixo.
`</mark>

## Se você possui alguma sugestão para o professor sobre esta atividade, coloque aqui:

<mark>`<preencher>`</mark>
