**O Que São os Vetores?**

Um vetor é uma estrutura que pode armazenar vários dados dentro de um mesmo nome, como se fosse um conjunto de variáveis do mesmo tipo, que possuem o mesmo nome, e que podem ser acessadas através de um índice.

Normalmente, se faz a declaração de uma variável da seguinte forma:

`int a;`

Num vetor, a declaração será feita da seguinte forma:

`int v[];`

Pense que você deseja fazer um algoritmo que calcule sua média. Ao invés de criar 3 variáveis e somá-las, você pode criar um vetor de 3 posições e somar o valor de cada um dos campos.

Ao invés disso...

    float a;
    float b;
    float c;

Teríamos isso...

`float V[3];`

**Como insiro valores em um vetor?**

Da mesma forma em que você faria em uma variável normal. Entretanto, você pode usar uma estrutura de repetição.

    int i = 0;
    float nota[3];
    while(i<3){
	    printf("Digite a nota: ");
	    scanf("%f", &nota[i]);
    }

[Clica aqui pra ver um PowerPoint sobre Vetores!](https://www.dropbox.com/s/iqxoop9p6iusn9z/Aula%2003%20-%20Vetores%20em%20C.pdf?dl=0)