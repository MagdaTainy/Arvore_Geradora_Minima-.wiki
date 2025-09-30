O código desenvolvido implementa e visualiza dois algoritmos clássicos para encontrar a Árvore Geradora Mínima (AGM) de um grafo: Kruskal e Prim. Ele permite que o usuário insira um grafo manualmente ou gere um grafo aleatório.

## Resumo dos principais componentes:

### Função DSU (Disjoint Set Union): Uma estrutura de dados usada pelo algoritmo de Kruskal para gerenciar eficientemente conjuntos de vértices e detectar ciclos.
### Função desenhar_passo: Uma função para visualizar o estado atual da construção da AGM a cada passo, salvando a saída como uma imagem PNG.
### Função kruskal_animado: Implementa o algoritmo de Kruskal com visualização passo a passo. Ele ordena as arestas por peso e usa o DSU para adicionar arestas que não formam um ciclo.
### Função prim_animado: Implementa o algoritmo de Prim com visualização passo a passo. Ele usa um min-heap para selecionar a próxima aresta a ser adicionada à AGM.
### Função gerar_grafo_aleatorio: Cria um grafo aleatório com um número especificado de vértices e densidade.
### Bloco principal (if _name_ == "_main_":): Esta é a parte principal do programa que interage com o usuário. Ele solicita ao usuário que escolha entre a geração manual ou automática do grafo, selecione qual algoritmo executar primeiro e defina o atraso da animação. Em seguida, executa os algoritmos escolhidos, imprime os resultados e indica onde as imagens de visualização são salvas.

Portanto, o código fornece uma ferramenta interativa para entender como os algoritmos de Kruskal e Prim funcionam, demonstrando visualmente sua execução passo a passo.
