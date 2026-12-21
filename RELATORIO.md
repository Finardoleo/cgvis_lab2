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

        **** O resto das instruções se referem ao que foi feito para a revisão do lab.

    - Agora, modifique o ângulo para que leve em conta que a frente do coelho é o −X do modelo, para isso gire o modelo em torno do eixo y. O vetor de deslocamento do trecho onde o coelho está deriva o ângulo e então use a função atan2 para terminar de calcular a direção. Por causa do -X, o sinal de dx entra invertido. A rotação em Y deve ser aplicada antes da inclinação.
    - Realize o 'pulo'. Altura e inclinação ficam sincronizadas. Para isso use uma função seno onde o argumento é a fase do salto vezes pi. A ordem das transformações é T * Ry * Rz. Rz inclina o coelho para tras e Ry gira ele para a direção do movimento e então vai para a posição do chão T. A inclinação tem de ser em torno do eixo local z. A cabeça deve subir durante a inclinação, ou seja, o ângulo deve ser negativo.
    - Agora modifique a posição para ela seja derivada do comprimento do arco, com velocidade linear constante (velocidade é a mesma para todos os coelhos). Ao chegar perto dos vértices, o modelo do coelho deve ir girando aos poucos do ângulo do segmento atual para o do próximo, ou seja, interpole os ângulos (somente acontece em uma determinada janela de distância do vértice). O giro deve seguir o caminho angular mais curto. O movimento tem de ser no sentido horário. Os coelhos devem ser distribuídos de forma uniforme pelos seus respectivos perímetros, cada um com um deslocamento dado por total * b / count.


`</mark>

## Principais dificuldades encontradas durante o desenvolvimento (formato livre)

<mark>`
Certamente minha maior dificuldade é com a movimentação dos coelhos. Até o momento de escrita apenas fui capaz de fazer os coelhos se deslocarem em linha reta. Entretanto, não consegui de forma satisfatória arrumar a direção e sentido em que os coelhos estão virados e não estou satisfeito com a animação de salto dos coelhos.


Segunda parte:


Ainda afirmo que minha maior dificuldade foi com a movimentação does coelhos. Entretanto, ao enfrentar o mesmo problema com calma, mais estudo e utilizando outras ferramentas, consegui com um pouco de esforço melhorar o que já existia, apesar de demandar muitas alterações visto que a versão original estava ainda longe do que deveria ser. 

`</mark>

## Você acha que conseguiu resolver o problema de forma adequada?

<mark>`
Até o momento de escrita eu acredito que não consegui resolver o problema de forma adequada. Apesar de certamente ter conseguido uma base para o resto da tarefa, meu trabalho é grosseiro e precisa ser refinado para ficar da forma que eu gostaria.


Segunda parte:


Acredito que ao abordar o problema novamente consegui resolver de uma forma satisfatória. Revisando a última versão, ficou evidente que o projeto ainda estava inacabado, mas a base já estava feita e, portanto, foi possível enfocar os esforços naquilo que precisa melhorar.
`</mark>

## Se você quiser compartilhar mais alguma coisa, coloque aqui:

<mark>`
Justamente por ser a parte em que mais estava com dificuldade, tentei muita conversar com ferramentas de IA acopladas ao VsCode sobre como direcionar os coelhos da forma desejada e fazer o 'pulo'. Entretanto, possivelmente por uma questão de incapacidade de minha de expressar transformações de forma menos abstrata não consegui chegar muito longe em minhas discussões sobre a orientação dos coelhos. Porém, ao experimentar com as movimentações de 'pulo', consegui expressar de forma mais número o tipo de tranformações que desejava em qual sentido e em relação a qual eixo.
`</mark>

## Se você possui alguma sugestão para o professor sobre esta atividade, coloque aqui:

<mark>`<preencher>`</mark>
