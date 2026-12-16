# Entrega 11

## Convenções

1. Para um conjunto $Y$, o *conjunto das partes* $\mathrm{Pow}(Y)$ é o conjunto de todos os subconjuntos
   de $Y$, isto é, $S \in \mathrm{Pow}(Y)$ se, e somente se, $S \subseteq Y$.
2. Um *alfabeto* é um conjunto $A$, cujos elementos chamamos de *símbolos*.
3. Uma *palavra* de tamanho $n \in \mathbb{N}$ sobre $A$ é uma função $\{1, \dots, n\} \to A$,
   escrita $a_1 \cdots a_n$.
   O *conjunto de Kleene* $\mathrm{K}(A)$ é o conjunto de todas as palavras sobre $A$, de todos os
   tamanhos, inclusive a palavra vazia ($n = 0$).

## Funções multivalentes

Uma *função multivalente* (ou *multifunção*) de $X$ em $Y$ é uma relação $R \subseteq X \times Y$
qualquer, sem exigência de totalidade nem de univalência. A cada $x \in X$ ela associa o conjunto de
valores possíveis
$$
R(x) = \{y \in Y : (x, y) \in R\} \in \mathrm{Pow}(Y),
$$
que é um conjunto pelo axioma da compreensão.
Assim como funções parciais correspondem a funções totais em $\mathrm{Maybe}(Y)$, funções multivalentes
correspondem a funções totais em $\mathrm{Pow}(Y)$.

Seja $\mathrm{Rel}(X, Y) = \mathrm{Pow}(X \times Y)$ o conjunto das relações de $X$ em $Y$ e
$\mathrm{Func}(X, \mathrm{Pow}(Y))$ o conjunto das funções totais de $X$ em $\mathrm{Pow}(Y)$.

**Proposição.** Existe uma bijeção $\mathrm{Rel}(X, Y) \cong \mathrm{Func}(X, \mathrm{Pow}(Y))$.

*Demonstração.* *Construção de $\Phi$.* Defina
$$
\Phi : \mathrm{Rel}(X, Y) \to \mathrm{Func}(X, \mathrm{Pow}(Y)), \quad \Phi(R)(x) = R(x).
$$
Pela compreensão, $\Phi(R) = \{(x, S) \in X \times \mathrm{Pow}(Y) : S = R(x)\}$ é um conjunto. Ele é
total, pois $(x, R(x)) \in \Phi(R)$ para todo $x \in X$, e univalente, pois $R(x)$ é único pelo axioma
da extensionalidade.

*Construção de $\Psi$.* Defina
$$
\Psi : \mathrm{Func}(X, \mathrm{Pow}(Y)) \to \mathrm{Rel}(X, Y), \quad \Psi(F) = \{(x, y) \in X \times Y : y \in F(x)\}.
$$
Pelo axioma da compreensão, $\Psi(F)$ é um conjunto contido em $X \times Y$, isto é, um elemento de
$\mathrm{Rel}(X, Y)$.

$\Psi(\Phi(R)) = R$. Ambos são subconjuntos de $X \times Y$. Para $(x, y) \in X \times Y$, temos
$(x, y) \in \Psi(\Phi(R))$ se, e somente se, $y \in \Phi(R)(x) = R(x)$, isto é, $(x, y) \in R$. Os dois
conjuntos têm os mesmos elementos, logo são iguais pelo axioma da extensionalidade.

$\Phi(\Psi(F)) = F$. Ambas são funções $X \to \mathrm{Pow}(Y)$. Fixe $x \in X$. Para $y \in Y$, temos
$y \in \Phi(\Psi(F))(x)$ se, e somente se, $(x, y) \in \Psi(F)$, isto é, $y \in F(x)$. Assim os
subconjuntos $\Phi(\Psi(F))(x)$ e $F(x)$ de $Y$ têm os mesmos elementos e são iguais pelo axioma da
extensionalidade.
Como isso vale para todo $x \in X$, as duas funções têm o mesmo gráfico e são iguais pelo axioma da
extensionalidade.

Logo $\Phi$ e $\Psi$ são inversas uma da outra. $\blacksquare$

Identificando cada relação com sua imagem por $\Phi$, a composição de $R : X \to \mathrm{Pow}(Y)$ com
$S : Y \to \mathrm{Pow}(Z)$ é
$$
(S \circ R)(x) = \bigcup_{y \in R(x)} S(y).
$$
De fato, $z$ pertence a essa união se, e somente se, existe $y \in Y$ com $(x, y) \in R$ e
$(y, z) \in S$, que é exatamente a composição usual de relações. A identidade é $x \mapsto \{x\}$,
correspondente à relação diagonal $\{(x, x) : x \in X\}$.

## Modelos computacionais não-determinísticos

Uma *configuração* é o estado completo de uma máquina em um instante da execução, isto é, tudo o que
é preciso saber para continuá-la. Uma configuração é *final* quando a execução termina nela, e *de
aceitação* quando, além disso, seu estado é um dos estados de aceitação da máquina.

Um modelo é *determinístico* quando cada configuração tem no máximo um sucessor, isto é, a transição é
uma função, possivelmente parcial. Ele é *não-determinístico* quando a transição é uma
função multivalente: uma configuração pode ter zero, um ou vários sucessores.

1. *Autômato finito não-determinístico* (AFN). É formado por um conjunto finito $Q$ de *estados*, um
   alfabeto $A$, um estado inicial $q_0 \in Q$, um conjunto $F \subseteq Q$ de estados de aceitação e
   uma transição $\delta : Q \times A \to \mathrm{Pow}(Q)$. Uma configuração é um par formado pelo
   estado atual e pelo trecho da palavra que falta ler. Ao fim da palavra não sobra nada a ler, e a
   configuração final se identifica com o estado. Lendo uma palavra
   $a_1 \cdots a_n \in \mathrm{K}(A)$, os estados alcançáveis a partir de $q_0$ são obtidos compondo
   as multifunções $\delta(-, a_i)$ pela fórmula acima, isto é, formam o conjunto
   $(\delta(-, a_n) \circ \cdots \circ \delta(-, a_1))(q_0)$. Para a palavra vazia a composição é a
   identidade e o conjunto é $\{q_0\}$. A palavra é aceita se esse conjunto intersecta $F$.
2. *Máquina de Turing não-determinística.* Uma configuração é formada pelo estado, pelo conteúdo da
   fita e pela posição da cabeça. A transição associa a cada par (estado, símbolo lido) um
   conjunto de ações possíveis. A execução deixa de ser uma sequência e passa a ser uma árvore de
   ramos, e a entrada é aceita se *algum* ramo para em estado de aceitação.

Em ambos os casos, o comportamento do modelo é uma multifunção de $\mathrm{K}(A)$ no conjunto $C$ das
configurações finais (estados, no AFN, e configurações de parada, na máquina de Turing), isto é, uma
função total $\mathrm{K}(A) \to \mathrm{Pow}(C)$. A aceitação é a pergunta existencial "esse conjunto
contém uma configuração de aceitação?".

## Determinização

Um *autômato finito determinístico* (AFD) tem os mesmos dados, com transição $\delta : Q \times A \to Q$.
A proposição e a fórmula da composição dão um jeito de eliminar o não-determinismo:
trocar o espaço de estados $Q$ por $\mathrm{Pow}(Q)$ e usar a transição determinística
$$
\hat\delta(S, a) = \bigcup_{q \in S} \delta(q, a),
$$
com estado inicial $\{q_0\}$ e estados de aceitação os $S \subseteq Q$ tais que $S \cap F \neq \varnothing$.
Por indução no tamanho da palavra, o estado do AFD depois de ler $w$ é exatamente o conjunto de estados
que o AFN alcança lendo $w$: para $w$ vazia ambos são $\{q_0\}$, e o passo $wa$ é a fórmula da
composição aplicada a $\delta(-, a)$. Logo os dois aceitam as mesmas palavras. Essa é a *construção
dos subconjuntos*, que transforma um AFN em um AFD com até $2^{|Q|}$ estados.

Para máquinas de Turing a ideia é a mesma: uma máquina determinística percorre a árvore de execução em
largura e simula a não-determinística. A busca em largura é necessária porque um ramo pode não parar,
e uma busca em profundidade ficaria presa nele. Logo o que é computável continua o mesmo com ou sem
não-determinismo. O custo pode mudar: a simulação conhecida gasta tempo exponencial, e saber se isso é
evitável é a questão P versus NP.

## Observação

Trocar $\mathrm{Pow}(Y)$ por outros conjuntos de "resultados" dá outros modelos. Com $\mathrm{Maybe}(Y)$
obtemos computação determinística que pode falhar ou não terminar, e com distribuições de probabilidade
sobre $Y$ obtemos modelos probabilísticos, como cadeias de Markov e máquinas de Turing probabilísticas.
Com $\mathrm{Pow}(Y)$ o modelo registra só quais resultados são possíveis, sem atribuir probabilidade a
eles.
