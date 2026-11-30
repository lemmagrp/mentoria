# Entrega 10

## Convenções
Escrevemos $\mathrm{Bool} = \{\mathsf{V}, \mathsf{F}\}$ e trabalhamos, salvo menção em contrário, sem assumir o terceiro
excluído. Adotamos as definições abaixo.

1. Uma relação $R \subseteq X \times Y$ é *univalente* se $(x, y_0) \in R$ e $(x, y_1) \in R$ implicam
   $y_0 = y_1$.

   *Observação.* Sem a univalência, $f(x)$ não fica bem definido para funções parciais. A condição dual,
   com $x_0 = x_1$ no lugar de $y_0 = y_1$, é a injetividade.
2. Uma *função característica* de $S \subseteq X$ é uma $\chi : X \to \mathrm{Bool}$ tal que
   $\chi(x) = \mathsf{V}$ se, e somente se, $x \in S$.

   *Observação.* A implicação $x \in S \Rightarrow \chi(x) = \mathsf{V}$, sozinha, é insuficiente, pois a
   função constante $\mathsf{V}$ a satisfaz para todo $S$. Sem a recíproca, a unicidade e a equivalência
   com o terceiro excluído falham.

## Unicidade da função característica
**Proposição.** Se $\chi$ e $\chi'$ são funções características de $S \subseteq X$, então $\chi = \chi'$.

*Demonstração.* Basta mostrar que $\chi(x) = \chi'(x)$ para todo $x \in X$. Fixe $x \in X$.
Como $\mathrm{Bool}$ possui exatamente dois elementos, $\chi(x) = \mathsf{V}$ ou $\chi(x) = \mathsf{F}$.

- Se $\chi(x) = \mathsf{V}$, então $x \in S$, pois $\chi$ é característica. Sendo $\chi'$ também característica, $\chi'(x) = \mathsf{V}$.
- Se $\chi(x) = \mathsf{F}$, então $\chi(x) \neq \mathsf{V}$, e portanto $x \notin S$. Por outro lado,
  $x \notin S$ implica $\chi'(x) \neq \mathsf{V}$, e portanto $\chi'(x) = \mathsf{F}$.

Em ambos os casos $\chi(x) = \chi'(x)$. $\blacksquare$

Escrevemos então $\mathrm{char}[S]$ para a única função característica, quando existe.

## O terceiro excluído e a dupla negação
Dizemos que vale o princípio do terceiro excluído (PTE) se $P \lor \neg P$ para toda proposição $P$.

Na aula, o princípio é formulado como $\neg\neg P \Rightarrow P$, a eliminação da dupla negação (EDN). Lembramos
que $\neg P$ abrevia $P \Rightarrow \bot$, de modo que uma prova de $\neg Q$ consiste em deduzir $\bot$ da hipótese $Q$.

**Lema.** Para toda proposição $P$, vale $\neg\neg(P \lor \neg P)$, sem uso do PTE.

*Demonstração.* Suponha $h : \neg(P \lor \neg P)$. Mostraremos $\bot$.

1. Primeiro, $\neg P$. De fato, supondo $P$, temos $P \lor \neg P$, e $h$ dá $\bot$.
2. Do passo anterior e da injeção à direita, $P \lor \neg P$, e $h$ dá $\bot$. $\blacksquare$

**Proposição.** Vale o PTE se, e somente se, vale a EDN.

*Demonstração.* $(\Rightarrow)$ Suponha o PTE. Seja $P$ com $\neg\neg P$. Pelo PTE, $P \lor \neg P$.

- Se $P$, nada há a provar.
- Se $\neg P$, então $\neg\neg P$ aplicada a $\neg P$ dá $\bot$, e de $\bot$ segue $P$.

$(\Leftarrow)$ Suponha a EDN e seja $P$ uma proposição. Pelo lema, $\neg\neg(P \lor \neg P)$. Aplicando a EDN à
proposição $Q = P \lor \neg P$, obtemos $P \lor \neg P$. $\blacksquare$

## Conjuntos clássicos e o terceiro excluído
Um subconjunto $S \subseteq X$ é *decidível* se admite uma função característica, e $X$ é *clássico*
se todo $S \subseteq X$ é decidível.

**Proposição.** Todo conjunto é clássico se, e somente se, vale o PTE.

*Demonstração.* $(\Rightarrow)$ Suponha que todo conjunto é clássico e seja $P$ uma proposição. Tome
$X = \{\ast\}$ e $S = \{x \in X : P\}$, de modo que $\ast \in S$ se, e somente se, $P$. Sendo $X$ clássico,
$S$ tem uma função característica $\chi$, e $\chi(\ast) = \mathsf{V}$ ou $\chi(\ast) = \mathsf{F}$.

- Se $\chi(\ast) = \mathsf{V}$, então $\ast \in S$, isto é, $P$.
- Se $\chi(\ast) = \mathsf{F}$, então $\ast \notin S$, isto é, $\neg P$.

Em ambos os casos, $P \lor \neg P$.

$(\Leftarrow)$ Suponha o PTE e seja $S \subseteq X$. Defina
$$
\chi(x) = \begin{cases} \mathsf{V} & \text{se } x \in S, \\ \mathsf{F} & \text{se } x \notin S. \end{cases}
$$
Pelo PTE, todo $x$ satisfaz uma das condições, logo $\chi$ é total. Nenhum $x$ satisfaz ambas, pois
$x \in S$ e $x \notin S$ juntos são contraditórios, logo $\chi$ é univalente. Se $x \in S$, então
$\chi(x) = \mathsf{V}$ pela definição. Reciprocamente, se $\chi(x) = \mathsf{V}$, então $x$ não satisfaz a
segunda condição, cujo valor é $\mathsf{F}$, e portanto $x \in S$. Assim $\chi$ é característica. $\blacksquare$

## Independência da escolha do ponto
Para $0 \notin Y$, pomos $\mathrm{Maybe}(Y, 0) = Y \cup \{0\}$. Todo elemento de $\mathrm{Maybe}(Y, 0)$
pertence a $Y$ ou é igual a $0$, e não ambos, pois $0 \notin Y$. Um tal $0$ sempre existe. Seja
$0 = \{z \in Y : z \notin z\}$ e suponha $0 \in Y$. Então $0 \in 0 \iff 0 \notin 0$, uma contradição.
Logo $0 \notin Y$.

**Proposição.** Se $0, 1 \notin Y$, então $\mathrm{Maybe}(Y, 0) \cong \mathrm{Maybe}(Y, 1)$.

*Demonstração.* Defina
$$
\varphi : \mathrm{Maybe}(Y, 0) \to \mathrm{Maybe}(Y, 1), \quad \varphi(y) = y, \ \varphi(0) = 1,
$$
$$
\psi : \mathrm{Maybe}(Y, 1) \to \mathrm{Maybe}(Y, 0), \quad \psi(y) = y, \ \psi(1) = 0,
$$
para $y \in Y$. Então $\psi(\varphi(y)) = \psi(y) = y$ e $\psi(\varphi(0)) = \psi(1) = 0$, logo
$\psi \circ \varphi = \mathrm{id}$. Analogamente, $\varphi(\psi(y)) = y$ e $\varphi(\psi(1)) = \varphi(0) = 1$,
logo $\varphi \circ \psi = \mathrm{id}$. $\blacksquare$

Isso justifica a notação $\mathrm{Maybe}(Y)$, que omite o ponto adicional.

## Funções parciais como funções totais
Denotamos por $\mathrm{PFunc}(X, Y)$ o conjunto das relações univalentes $f \subseteq X \times Y$, com
domínio efetivo $\mathrm{Eff}(f) = \{x \in X : (x, y) \in f \text{ para algum } y \in Y\}$. Para
$x \in \mathrm{Eff}(f)$, o $y$ é único pela univalência, e o denotamos por $f(x)$.

**Proposição** (PTE). $\mathrm{PFunc}(X, Y) \cong \mathrm{Func}(X, \mathrm{Maybe}(Y))$.

*Demonstração.* *Construção de $\Phi$.* Dada $f \in \mathrm{PFunc}(X, Y)$, defina $\Phi(f) : X \to \mathrm{Maybe}(Y)$ por
$$
\Phi(f)(x) = \begin{cases} f(x) & \text{se } x \in \mathrm{Eff}(f), \\ 0 & \text{se } x \notin \mathrm{Eff}(f). \end{cases}
$$
Pelo PTE, todo $x$ satisfaz exatamente uma das condições, logo $\Phi(f)$ é uma função total.

*Construção de $\Psi$.* Dada $F : X \to \mathrm{Maybe}(Y)$, defina
$$
\Psi(F) = \{(x, y) \in X \times Y : F(x) = y\}.
$$
Ela é univalente, pois $F(x) = y_0$ e $F(x) = y_1$ implicam $y_0 = y_1$. Em particular, se $F(x) = 0$,
não existe $y \in Y$ com $(x, y) \in \Psi(F)$, pois $0 \notin Y$.

$\Psi(\Phi(f)) = f$. Para $(x, y) \in X \times Y$, temos $(x, y) \in \Psi(\Phi(f))$ se, e somente se,
$\Phi(f)(x) = y$. Sendo $y \neq 0$, isso ocorre se, e somente se, $x \in \mathrm{Eff}(f)$ e $f(x) = y$,
isto é, $(x, y) \in f$.

$\Phi(\Psi(F)) = F$. Fixe $x \in X$. Então $F(x) \in Y$ ou $F(x) = 0$.

- Se $F(x) = y \in Y$, então $(x, y) \in \Psi(F)$. Segue que $x \in \mathrm{Eff}(\Psi(F))$ com $\Psi(F)(x) = y$, e
  $\Phi(\Psi(F))(x) = y = F(x)$.
- Se $F(x) = 0$, então nenhum par $(x, y)$ pertence a $\Psi(F)$. Daí $x \notin \mathrm{Eff}(\Psi(F))$, e
  $\Phi(\Psi(F))(x) = 0 = F(x)$.

Portanto $\Phi$ e $\Psi$ são inversas uma da outra. $\blacksquare$
