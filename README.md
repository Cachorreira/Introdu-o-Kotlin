Introdução ao Kotlin

O Kotlin é uma linguagem moderna, criada pela JetBrains, muito utilizada principalmente no desenvolvimento Android, mas também em aplicações backend, desktop e multiplataforma.

Uma das grandes vantagens do Kotlin é conseguir fazer a mesma coisa que Java com menos código e uma sintaxe mais simples.

1. Sintaxe básica

Um programa Kotlin pode ser extremamente simples.

fun main() {
    println("Olá, mundo!")
}

Aqui temos:

fun → palavra-chave usada para declarar uma função.
main() → função principal do programa.
println() → imprime algo no console.
{ } → delimitam o bloco de código.

No Java, seria:

public class Main {
    public static void main(String[] args) {
        System.out.println("Olá, mundo!");
    }
}

Perceba como Kotlin reduz bastante a quantidade de código.

1.1 Variáveis

Existem duas formas principais de declarar variáveis:

val

É uma variável que não pode ser reatribuída.

val nome = "Kaique"

Depois disso:

nome = "João"

❌ Erro.

Pense no val como algo próximo de uma variável final em Java.

var

Pode ser alterada:

var idade = 19

idade = 20

✅ Permitido.

Uma boa prática em Kotlin é utilizar val sempre que possível e var somente quando realmente precisar alterar o valor.

2. Tipos de dados

Kotlin possui vários tipos básicos.

Tipo	Exemplo
Int	19
Long	100000L
Double	10.5
Float	10.5f
Boolean	true / false
Char	'A'
String	"Kotlin"

Exemplo:

val idade: Int = 19
val altura: Double = 1.75
val nome: String = "Kaique"
val estudante: Boolean = true
val inicial: Char = 'K'

Porém, Kotlin geralmente consegue descobrir o tipo automaticamente.

val idade = 19
val nome = "Kaique"
val altura = 1.75

Isso é chamado de inferência de tipo.

3. Strings

Strings são muito fáceis de trabalhar em Kotlin.

val nome = "Kaique"
println("Olá, $nome!")

Resultado:

Olá, Kaique!

Você também pode colocar expressões:

val idade = 19

println("Ano que vem terei ${idade + 1} anos")

Resultado:

Ano que vem terei 20 anos

Isso é chamado de String Template.

4. Operadores

Os operadores básicos são parecidos com Java.

val a = 10
val b = 5

println(a + b)
println(a - b)
println(a * b)
println(a / b)
println(a % b)

Comparações:

a == b
a != b
a > b
a < b
a >= b
a <= b

Operadores lógicos:

&&   // E
||   // OU
!    // NÃO

Exemplo:

val idade = 19

if (idade >= 18 && idade < 60) {
    println("Adulto")
}
5. Estruturas condicionais
if
val idade = 19

if (idade >= 18) {
    println("Maior de idade")
} else {
    println("Menor de idade")
}

Uma coisa interessante é que if pode retornar um valor.

val idade = 19

val resultado = if (idade >= 18) {
    "Maior"
} else {
    "Menor"
}

println(resultado)
6. when

O when é muito utilizado em Kotlin e pode ser comparado ao switch do Java.

val nota = 8

when (nota) {
    10 -> println("Excelente")
    8 -> println("Muito bom")
    6 -> println("Regular")
    else -> println("Reprovado")
}

Também pode retornar valores:

val nota = 8

val resultado = when {
    nota >= 9 -> "Excelente"
    nota >= 7 -> "Bom"
    nota >= 5 -> "Regular"
    else -> "Reprovado"
}

println(resultado)
7. Laços de repetição
for
for (i in 1..5) {
    println(i)
}

Resultado:

1
2
3
4
5

Você também pode usar:

for (i in 0 until 5) {
    println(i)
}

Resultado:

0
1
2
3
4
while
var contador = 0

while (contador < 5) {
    println(contador)
    contador++
}
8. Funções

Agora chegamos a uma das partes mais importantes.

Em Kotlin, usamos fun para criar funções.

fun saudacao() {
    println("Olá!")
}

Para chamar:

saudacao()
Função com parâmetros
fun saudacao(nome: String) {
    println("Olá, $nome!")
}

Chamando:

saudacao("Kaique")

Resultado:

Olá, Kaique!
9. Funções com retorno

Podemos especificar o tipo que a função retorna:

fun somar(a: Int, b: Int): Int {
    return a + b
}

Uso:

val resultado = somar(10, 20)

println(resultado)

Resultado:

30

A estrutura é:

fun nome(parametro: Tipo): TipoRetorno {
    // código
}
10. Funções simplificadas

Kotlin permite escrever:

fun somar(a: Int, b: Int): Int {
    return a + b
}

Como:

fun somar(a: Int, b: Int) = a + b

Isso é chamado de expression body.

Outro exemplo:

fun dobro(numero: Int) = numero * 2
