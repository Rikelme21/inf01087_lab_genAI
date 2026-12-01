# Relatório sobre o Uso Consciente de Assistentes de IA 

## Sobre a ferramenta de IA usada:
- Gemini
- 01/12/2026
- versão paga Plus

  ## Explicação Conceitual:
  Eu pedi para a IA me explicar sobre Algoritmos na Computação, no prompt inicial ele me explicou o básico sobre o que é um algoritmo, os 5 pilares de um algoritmo válido, um exemplo prático com busca de um número e uma comparação de Algoritmo e Programa.
  No segundo exemplo, eu pedi para ele me falar sobre algoritmo com mais detalhes, como se estivesse conversando com um estudande que está acabando a graduação em Ciência da Computação. Com esse prompt ele me deu uma resposta mais profunda, falou sobre a Teoria da Computabilidade, os Limites da Computação, Complexidade e Eficiência Assintótica, até falou sobre Lógica em computação, tudo isso com muito detalhes em todos os tópicos

  ## Gereção de Código:
  Mandei esse prompt para a ia "Faça um pequeno programa sobre busca e ordenaçao de numeros"
  O codigo gerado foi esse:
  #include <stdio.h>

#define TAMANHO 8

/* Ordena um vetor de inteiros em ordem crescente (Complexidade: O(n^2)) */
void bubbleSort(int vetor[], int n) {
    int i, j, temp;
    int trocou;

    for (i = 0; i < n - 1; i++) {
        trocou = 0; /* Flag para encerrar cedo se o vetor ja estiver ordenado */

        for (j = 0; j < n - 1 - i; j++) {
            if (vetor[j] > vetor[j + 1]) {
                /* Troca os elementos adjacentes */
                temp = vetor[j];
                vetor[j] = vetor[j + 1];
                vetor[j + 1] = temp;
                trocou = 1;
            }
        }

        if (trocou == 0) {
            break;
        }
    }
}

/* Busca um alvo em um vetor ORDENADO dividindo o espaco pela metade (Complexidade: O(log n)) */
int buscaBinaria(int vetor[], int n, int alvo) {
    int inicio = 0;
    int fim = n - 1;
    int meio;

    while (inicio <= fim) {
        meio = inicio + (fim - inicio) / 2; /* Evita overflow em vetores gigantes */

        if (vetor[meio] == alvo) {
            return meio; /* Retorna o indice onde o numero foi encontrado */
        }

        if (vetor[meio] < alvo) {
            inicio = meio + 1; /* Descarta a metade esquerda */
        } else {
            fim = meio - 1;    /* Descarta a metade direita */
        }
    }

    return -1; /* Retorna -1 caso o elemento nao exista no vetor */
}

/* Funcao auxiliar para exibir os elementos do vetor */
void imprimirVetor(int vetor[], int n) {
    int i;
    printf("[ ");
    for (i = 0; i < n; i++) {
        printf("%d ", vetor[i]);
    }
    printf("]\n");
}

int main() {
    int numeros[TAMANHO] = {42, 15, 8, 99, 23, 4, 67, 31};
    int alvo, indiceEncontrado;

    printf("Vetor original: ");
    imprimirVetor(numeros, TAMANHO);

    /* Passo 1: Ordenar antes de aplicar a busca binaria */
    bubbleSort(numeros, TAMANHO);

    printf("Vetor ordenado: ");
    imprimirVetor(numeros, TAMANHO);

    /* Passo 2: Ler o numero desejado e executar a busca */
    printf("\nDigite o numero que deseja buscar: ");
    scanf("%d", &alvo);

    indiceEncontrado = buscaBinaria(numeros, TAMANHO, alvo);

    if (indiceEncontrado != -1) {
        printf("Sucesso: O numero %d esta na posicao (indice) %d do vetor ordenado.\n", alvo, indiceEncontrado);
    } else {
        printf("Aviso: O numero %d nao foi encontrado no vetor.\n", alvo);
    }

    return 0;
}

Nesse codigo ele pega um vetor que nao está ordenado, ordena ele, lê o numero que vai fazer a busca e depois vai a busca binaria
Eu achei um bom código, ele usa o BubbleSort para sempre descartar metade da lista que nao estiver perto do valor desejado, é um codigo bem simples e eficiente

No meu segundo prompt eu pedi isso:
faça esse mesmo código agora em python, faça como voce sendo um programador junior que acabou de sair da faculdade e começou em uma bigtech e coloque comentarios no codigo explicando o que cada função faz.
O codigo gerado foi esse:
"""Módulo de demonstração de ordenação e busca binária.

Este script implementa o algoritmo Bubble Sort otimizado e a Busca Binária
iterativa seguindo as diretrizes internas de tipagem e documentação.
"""

from typing import List


def bubble_sort(lista: List[int]) -> None:
    """Ordena uma lista de inteiros in-place em ordem crescente.

    Complexidade de tempo: O(n^2) no pior caso e O(n) no melhor caso.
    Complexidade de espaço: O(1), pois altera a própria lista recebida.

    Args:
        lista: Lista de números inteiros desordenados.
    """
    n = len(lista)

    # Percorre toda a lista n - 1 vezes
    for i in range(n - 1):
        # Flag de otimização: se passarmos pela lista inteira sem fazer
        # nenhuma troca, significa que ela já está ordenada e podemos parar.
        trocou = False

        # A cada iteração externa 'i', os 'i' maiores elementos já foram
        # empurrados para o final, então não precisamos compará-los de novo.
        for j in range(n - 1 - i):
            if lista[j] > lista[j + 1]:
                # Em Python, não precisamos de variável 'temp' auxiliar!
                # Fazemos o swap (troca) direto usando desempacotamento de tupla.
                lista[j], lista[j + 1] = lista[j + 1], lista[j]
                trocou = True

        if not trocou:
            break


def busca_binaria(lista_ordenada: List[int], alvo: int) -> int:
    """Busca um elemento em uma lista previamente ordenada usando divisão e conquista.

    Complexidade de tempo: O(log n).
    Complexidade de espaço: O(1) (versão iterativa para evitar estouro de pilha).

    Args:
        lista_ordenada: Lista de inteiros obrigatoriamente em ordem crescente.
        alvo: O número inteiro que estamos procurando.

    Returns:
        O índice do elemento encontrado ou -1 caso ele não exista na lista.
    """
    inicio = 0
    fim = len(lista_ordenada) - 1

    while inicio <= fim:
        # Usamos '//' para garantir divisão inteira (sem casas decimais).
        # Mesmo que Python suporte inteiros gigantes sem overflow, manter
        # 'inicio + (fim - inicio) // 2' é uma boa prática herdada de C/Java.
        meio = inicio + (fim - inicio) // 2

        if lista_ordenada[meio] == alvo:
            return meio  # Encontramos o alvo! Retorna a posição dele.

        if lista_ordenada[meio] < alvo:
            # Se o valor do meio é menor que o alvo, descartamos toda a
            # metade esquerda (incluindo o meio).
            inicio = meio + 1
        else:
            # Se o valor do meio é maior que o alvo, descartamos toda a
            # metade direita (incluindo o meio).
            fim = meio - 1

    return -1  # Retorno padrão quando o elemento não está presente


def main() -> None:
    """Função principal que orquestra a ordenação e a entrada do usuário."""
    numeros: List[int] = [42, 15, 8, 99, 23, 4, 67, 31]

    print(f"Lista original: {numeros}")

    # Passo 1: Ordenar antes de buscar (pré-condição da busca binária)
    bubble_sort(numeros)
    print(f"Lista ordenada: {numeros}")

    # Passo 2: Capturar a entrada do usuário com tratamento básico de erro
    try:
        entrada = input("\nDigite o número que deseja buscar: ")
        alvo = int(entrada)
    except ValueError:
        print("Erro: Por favor, digite apenas um número inteiro válido.")
        return

    # Passo 3: Executar a busca e exibir o resultado
    indice_encontrado = busca_binaria(numeros, alvo)

    if indice_encontrado != -1:
        print(f"Sucesso: O número {alvo} está no índice {indice_encontrado} da lista ordenada.")
    else:
        print(f"Aviso: O número {alvo} não foi encontrado na lista.")


# Garante que main() só rode se este arquivo for executado diretamente,
# e não quando for importado por outro script ou suite de testes (como pytest).
if __name__ == "__main__":
    main()

Eu nunca programei em python entao nao entendi muito bem o codigo novo que a ia fez, entao nao consigo verificar se ele funciona ou nao, o primeiro codigo pelo o que eu analisei ele esta certo sem nenhum erro.

