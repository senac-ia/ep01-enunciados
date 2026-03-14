# EP: Sokoban Ponderado

Nesta variação do exercício-programa, o objetivo principal é a otimização do transporte. O custo total da solução será a soma ponderada dos deslocamentos das caixas pelos pesos respectivos.

Sugestão: inspire-se no Braço Robótico https://colab.research.google.com/drive/1iv-hd6m09fm93gd66TTfs--hmghr-OAL#scrollTo=QazH6hAnWf0B

## 1. Definições e Elementos do Grid

O ambiente é um grid N x M com os seguintes componentes:

- **Agente (🙎):** Move-se pelo grid.
- **Espaço Vazio (⚪️):** Caminho livre.
- **Barreira (🧱):** Obstáculo intransponível.
- **Alvo (🟢):** Posição final onde uma caixa deve ser entregue.
- **Caixas (1️⃣ a 9️⃣):** Objetos com pesos diferenciados.

## 2. Regras de Movimentação e Cálculo de Custo

A métrica de desempenho dos algoritmos **Dijkstra, Ganacioso** e **A*** será baseada na seguinte regra de custo de transição:

1. **Movimento do Agente Vazio:**
    - Quando o agente se move de um espaço para um espaço adjacente sem carregar uma caixa, o custo é **1**.
2. **Movimento de Transporte (Agente segurando Caixa):**
    - Quando o agente se desloca uma casa segurando uma caixa para um espaço adjacenter, o custo da transição é **1 + peso da caixa**.

---

## 3. Exemplo de Processamento (I/O)

O software deverá ler um arquivo `entrada.txt` e gerar um arquivo `saida.txt` com a configuração final.

**Entrada (`entrada.txt`):**

`🙎 ⚪️ ⚪️ ⚪️ ⚪️
🟢 🧱 🧱 1️⃣  8️⃣
⚪️ ⚪️ 🧱 ⚪️ ⚪️
⚪️ ⚪️ 🧱 ⚪️ ⚪️
⚪️ 🟢 ⚪️ ⚪️ ⚪️`

O arquivo de entrada pode ter N x M espaços.

- Não há limite máximo de `🟢`
- Sempre há uma caixa para cada `🟢`

**Saída Esperada (`saida.txt`):**

Deve ter a saída a execução para os seguintes algoritmos:

1. Dijkstra - no arquivo: **`dijkstra.txt`**
2. Ganancioso - no arquivo **`ganancioso.txt`**
3. A* - no arquivo **`a_estrela.txt`**

Assim, deve gerar 3 arquivos de saída (**`dijkstra.txt`, `ganancioso.txt`, `a_estrela.txt`**) Todos deve ter o seguinte formato:

```
Estado final
⚪️ ⚪️ ⚪️ ⚪️ ⚪️
1️⃣ 🧱 🧱 ⚪️ ⚪️
🙎 ⚪️ 🧱 ⚪️ ⚪️
⚪️ ⚪️ 🧱 ⚪️ ⚪️
⚪️ 8️⃣ ⚪️ ⚪️ ⚪️
Movimentos
➡️➡️⬆️⬇️
Quantidades de movimentos
2355
```

*Neste exemplo, a solução ótima levará a caixa **1️⃣** para o alvo mais distante e a caixa **8️⃣** para o alvo mais próximo, minimizando o custo total.*

---

### Instruções para Execução:

1. O programa deve ser invocado via linha de comando: `python solucao.py entrada.txt`.
2. O algoritmo deve imprimir o custo total (soma de todos os $W$ deslocados).
3. Deve ser gerar os arquivos **`dijkstra.txt`, `ganancioso.txt`, `a_estrela.txt`** com a posição final das caixas nos alvos `🟢` , movimentos e quantidade de movimentos

---

## Estudos de caso

Fazer um estudo comparativo de quanto o problema cresce quando usamos grids de tamanho:

- 8 x 8
- 16 x 16
- 24 x 24
- 64 x 64

Rode o mesmo grid na mesma configuraçãpo para cada caso mostre o crescimento.

## Entrega

Deve seguir as regras definidos no arquivo de [AVALIAÇÃO](../avaliacao.md)
