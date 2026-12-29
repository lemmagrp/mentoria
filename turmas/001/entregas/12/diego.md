# Entrega 12

As noções de objeto e classe do [glossário](https://lemmagrp.com/defs/) concordam, em linhas gerais, com as da
programação orientada a objetos (POO) sobre o que é construir um objeto válido. Elas divergem quanto à base, ao
papel dos invariantes, à identidade, ao estado, ao pertencimento, aos métodos, à herança e aos morfismos.

## As definições

Um *objeto* é uma entidade $X = b :: t :: p$ (lê-se "$b$ dotado de $t$ e de $p$"), em que $b$ é a *base*,
$t$ é a tupla de *atributos* e $p$ é a tupla de *propriedades*.

Uma *classe* é determinada por três dados:

1. uma coleção $B$ de bases admissíveis,
2. uma *assinatura* $\mathrm{Sig}$, que a cada $b \in B$ associa a coleção $\mathrm{Sig}[b]$ das tuplas de
   atributos admissíveis, todas de um mesmo tamanho $m$,
3. uma tupla $\mathrm{Ax}$ de predicados sobre os pares $(b, t)$ com $b \in B$ e $t \in \mathrm{Sig}[b]$,
   chamados de *invariantes*.

Seu *construtor* é a função $f(b, t) = b :: t :: \mathrm{Ax}$, definida exatamente nos pares que satisfazem
todos os invariantes. A classe é o objeto $\mathrm{Cls} = f :: (B, \mathrm{Sig}, \mathrm{Ax}) :: \mathrm{null}$,
em que $\mathrm{null}$ é a tupla vazia. Suas *instâncias* são os valores de $f$, e
$\mathrm{Inst}(\mathrm{Cls})$ denota a coleção delas. Assim, em toda instância, $p$ é a própria tupla
$\mathrm{Ax}$, cujos predicados são verdadeiros em $(b, t)$. Para um objeto qualquer, a definição só pede que $p$
seja uma tupla.

## Um exemplo

Na classe $\mathrm{Conta}$, a base é o número da conta, com $B = \mathbb{N}$, que inclui o zero. Os atributos
são o saldo e o limite, com $\mathrm{Sig}[n] = \mathbb{Z} \times \mathbb{N}$. O único invariante é
$\text{saldo} + \text{limite} \geq 0$. Em Scala 3:

```scala
case class Conta private (numero: BigInt, saldo: BigInt, limite: BigInt)

object Conta {
  def apply(n: BigInt, s: BigInt, l: BigInt): Option[Conta] =
    Option.when(n >= 0 && l >= 0 && s + l >= 0)(new Conta(n, s, l))
}
```

O `private` obriga o código comum a criar contas por `apply`, que valida. As duas primeiras condições existem
porque `BigInt` representa $\mathbb{Z}$, e número e limite são naturais. A terceira é o invariante. O construtor é
uma função parcial, e o `Option`, que é o $\mathrm{Maybe}$ da Entrega 10, permite escrevê-la como função total.

## O que coincide

| Glossário | POO |
|---|---|
| base $b$ e atributos $t$ | campos |
| bases admissíveis $B$ e assinatura $\mathrm{Sig}$ | declaração dos campos e de seus tipos |
| invariantes $\mathrm{Ax}$ | invariantes de classe |
| construtor $f$ | construtor que valida seus argumentos |
| $X \in \mathrm{Inst}(\mathrm{Cls})$ | `X` é instância de `Cls` |

A classe também é um objeto. Como sua base é o construtor, e um objeto cuja base é uma função pode ser aplicado
como ela, $\mathrm{Cls}(b, t)$ é a instância $b :: t :: \mathrm{Ax}$. Em Scala, a classe não é um valor, e esse
papel cabe ao seu *companion object*: `Conta(n, s, l)` aplica o objeto `Conta` por meio do método `apply`. A
instância vem dentro de um `Option[Conta]` porque a construção pode falhar.

Os métodos aparecem de duas formas. Se cada instância traz a sua própria operação, como a multiplicação de um
grupo, a operação é um atributo, e a classe corresponde a uma interface. Uma função definida para todo grupo usa a
multiplicação da instância que recebe, o que corresponde ao polimorfismo. Se uma só regra serve a todas as
instâncias, como o saque, a operação é uma função, possivelmente parcial, que recebe a instância.

## O que difere

**Base.** Em POO, `numero` é um campo como os outros. No glossário, a base é separada dos atributos, e a assinatura
pode depender dela. Em $\mathrm{Conta}$ essa dependência não aparece, pois $\mathrm{Sig}[n]$ é a mesma para todo
$n$. Já na classe dos grupos, a base é um conjunto $G$ de um universo fixado, e a multiplicação é uma função
$G \times G \to G$, cujo tipo muda com $G$. O análogo mais comum é uma classe genérica, como `Grupo[G]`, mas
`Grupo[G]` é um tipo diferente para cada `G`, enquanto a classe dos grupos é uma só e $G$ varia dentro dela. Em
Scala, um membro de tipo chega mais perto. Com `trait Grupo { type G; def mult(x: G, y: G): G }`, há um só tipo
`Grupo`, e cada instância traz o seu `G`. Mas `G` é um membro como os outros, sem o destaque da base.

**Propriedades.** O objeto da POO costuma guardar só os dados, e o invariante fica implícito no construtor e nos
métodos. No glossário, $p$ faz parte do objeto. Além disso, $\mathrm{Ax}$ pode conter qualquer predicado, enquanto
um construtor só consegue testar os que um algoritmo decide. A associatividade de uma operação sobre um
conjunto infinito, por exemplo, em geral não pode ser testada caso a caso, e nos programas costuma virar
documentação ou teste por amostragem.

**Identidade e estado.** Dois objetos são iguais quando têm a mesma base, os mesmos atributos e as mesmas
propriedades. Em POO, dois `new` com os mesmos argumentos criam, em geral, objetos distintos, cada um com
sua referência e com um estado que pode mudar. Uma `case class` se aproxima do glossário nos dois pontos: seus
campos são imutáveis por padrão e `==` os compara por valor. As referências, porém, continuam distintas.

Em POO, o construtor cria a instância durante a execução. No glossário, $\mathrm{Inst}(\mathrm{Cls})$ já contém
todas as instâncias possíveis, e aplicar $f$ determina uma delas. Como um objeto do glossário não muda, um saque é
uma função parcial
$$
\mathrm{sacar} : \mathrm{Inst}(\mathrm{Conta}) \times \mathbb{N} \to \mathrm{Inst}(\mathrm{Conta}), \quad
\mathrm{sacar}(n :: (s, l) :: \mathrm{Ax},\, v) = n :: (s - v, l) :: \mathrm{Ax},
$$
definida quando $s - v + l \geq 0$. Essa condição é o invariante do resultado, que por isso pertence a
$\mathrm{Inst}(\mathrm{Conta})$. Se $v > 0$, o resultado é outro objeto, e só dizemos que se trata da mesma conta
porque, neste exemplo, escolhemos a base como identificador.

A classe não garante que esse identificador seja único: $1 :: (10, 0) :: \mathrm{Ax}$ e
$1 :: (20, 0) :: \mathrm{Ax}$ são ambas instâncias. Um invariante fala de um só par $(b, t)$, e não haver duas
contas com o mesmo número é uma condição sobre uma coleção de instâncias. Em POO ocorre o mesmo, e a condição
costuma ficar a cargo da parte do programa que guarda as contas.

**Pertencimento.** Pela definição de $\mathrm{Inst}(\mathrm{Cls})$, ser instância é ser um dos valores de $f$, isto
é, ter a forma $b :: t :: \mathrm{Ax}$, com exatamente os invariantes da classe, todos verdadeiros em $(b, t)$. O
glossário também estipula que, para toda coleção $X$, $z :: a \in X$ se, e somente se, $z \in X$. Não adotamos
essa regra aqui porque, aplicada a $\mathrm{Inst}(\mathrm{Cls})$, ela faria o pertencimento depender só da base.

Duas classes com os mesmos $B$, $\mathrm{Sig}$ e $\mathrm{Ax}$ são a mesma classe, ao passo que em Scala duas
classes com nomes diferentes são tipos diferentes, ainda que tenham o mesmo conteúdo. Em compensação, como
$\mathrm{Ax}$ faz parte da instância, basta listar invariantes distintos em outra ordem para obter instâncias
diferentes. O mesmo ocorre ao repetir um invariante ou ao separar $P \land Q$ em $P$ e $Q$, embora os pares
admitidos sejam os mesmos.

**Métodos.** Em POO, $\mathrm{sacar}$ seria um método e faria parte da classe. No glossário a função fica de fora, pois
a classe é determinada só por $B$, $\mathrm{Sig}$ e $\mathrm{Ax}$.

**Herança.** Acrescentar a $\mathrm{Conta}$ o invariante $\text{limite} = 0$ dá uma especialização
$\mathrm{ContaSemLimite}$. Suas instâncias carregam uma propriedade a mais e, por isso, não são instâncias de
$\mathrm{Conta}$. Para passar de uma classe à outra há uma função injetiva
$\mathrm{Inst}(\mathrm{ContaSemLimite}) \to \mathrm{Inst}(\mathrm{Conta})$, o *reduto*, que esquece essa
propriedade. Se a especialização também acrescentasse atributos, como um titular, seria preciso ainda trocar os
invariantes pelos de $\mathrm{Conta}$, pois os da especialização seriam predicados sobre outros pares, e a função
em geral não seria injetiva. Em POO a conversão é desnecessária: pela subtipagem, a instância da subclasse já é
instância da superclasse.

Compor uma função sobre $\mathrm{Inst}(\mathrm{Conta})$ com o reduto equivale a herdar um método, mas o resultado,
no caso do saque, é uma instância de $\mathrm{Conta}$. Como o saque mantém $\text{limite} = 0$, esse resultado ainda
provém de $\mathrm{ContaSemLimite}$. Com uma função que aumenta o limite isso deixa de valer, e em POO com estado
mutável um método herdado assim violaria o invariante da subclasse.

A sobrescrita, em que a subclasse troca a implementação, não tem análogo quando a operação é uma função fora da
classe. Quando a operação é um atributo, cada instância traz a sua, e o efeito é parecido. Também não há análogo
para o encapsulamento, já que todos os atributos são visíveis.

**Morfismos.** O glossário define também morfismos entre objetos, com uma parte sobre as bases e outra sobre os
atributos. A definição geral não exige que essas partes preservem as operações, e essa condição é acrescentada em
cada caso. Num morfismo de grupos, a parte sobre as bases é uma função $h : G \to H$, e a condição é
$h(xy) = h(x)h(y)$. A POO não tem uma noção correspondente na linguagem. Num programa podemos escrever $h$, mas a
linguagem em geral não verifica essa igualdade, que, como a associatividade, acaba em documentação ou teste.

## Conclusão

O que mais se aproxima da classe do glossário é uma classe imutável, com igualdade por valor e construtor validado,
como a `case class` acima. Mesmo assim, no glossário a base é destacada, os invariantes fazem parte do objeto, o
pertencimento não depende do nome da classe e uma instância da especialização precisa ser convertida em instância
da classe original. Os morfismos não têm correspondente na linguagem. Referências, mutação e visibilidade só existem
do lado da POO, e dizem respeito à execução e à organização dos programas.
