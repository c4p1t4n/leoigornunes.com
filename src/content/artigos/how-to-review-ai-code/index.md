---
title: "AI Writes, You Review: o taste por trás de um bom código"
description: "Dos princípios do Clean Code à arquitetura de código: o que eles ensinam sobre code review."
date: 2026-12-20
tags: ["tecnologia", "clean-code", "best-practices", "code-review", "livros"]
draft: false
---

> **Nota do autor**
>
> Antes de começar o artigo, vou contar sobre a sua motivação. Eu estava criando uma ferramenta em Rust que processa mensagens de market data da bolsa de valores, de forma AI first. Não escrevi uma única linha de código até iniciar a revisão.
>
> Quando fui revisar, o código funcionava, mas a arquitetura e a organização do projeto estavam péssimas. Foi então que, depois de alguns anos, peguei novamente o Clean Code do Uncle Bob e revisitei alguns conceitos, e foi aí que tive a ideia deste artigo. O próprio Kent Beck fala sobre isso; se quiser um artigo provavelmente muito melhor que o meu, fica aqui a referência, [Party of One for Code Review](https://open.substack.com/pub/tidyfirst/p/party-of-one-for-code-review). Antes de tudo, este artigo serve como notas do meu próprio aprendizado.

## Intro

AI já escreve código de qualidade, e não existe mais discussão sobre essa capacidade. Programadores muito melhores que eu já têm consenso sobre isso ([Linus Torvalds, Linux is not anti AI](https://www.phoronix.com/news/Linux-Is-Not-Anti-AI)). Mas um ponto muito discutido na AI era é o “taste” (["Taste" is the new 10x](https://dev.to/adioof/taste-is-the-new-10x-senior-devs-who-cant-curate-ai-output-are-cooked-48ld)).

Quando tudo é gerado por AI e a média do código gerado é padronizada (para melhor, de forma geral), o “taste”, ou a habilidade de ter opinião própria, é ABSURDAMENTE relevante, porque a AI é confiante e pode errar com confiança. Saber filtrar o AI slop e conseguir produzir com qualidade real, usando a AI como ferramenta e não como uma muleta que substitui o pensamento crítico e as decisões importantes, é um diferencial nos dias atuais.

Usei o livro em questão para formar opinião sobre código quando eu ainda nem trabalhava com code bases grandes o suficiente para formar a minha forma de escrever, e ele foi importante para moldar essa opinião. Existem pontos com os quais não concordo 100%, e isso é bom.

Ter o senso de olhar e pensar “bem, não é assim que eu gostaria que meu código estivesse estruturado” é importante para formar o senso crítico, o tal do “taste”, e para crescer tecnicamente. Ainda assim, existe uma diferença entre não gostar de uma implementação e identificar um problema real nela, e é importante conseguir justificar a sua opinião, mostrando quando uma decisão prejudica a legibilidade, a manutenção ou o comportamento do sistema.

## Meaningful Names

Uma das dificuldades mais recorrentes na programação sempre foi escrever bons nomes para variáveis, funções etc.

Por exemplo, ao lidar com números era sempre confuso qual nome real dar a uma variável. Um exemplo plausível para quem está começando na faculdade e fazendo seus primeiros algoritmos é um programa que calcula a média das notas:

```python
num1 = float(input("Digite o primeiro número: "))
num2 = float(input("Digite o segundo número: "))
num3 = float(input("Digite o terceiro número: "))
num4 = (num1 + num2 + num3) / 3

if num4 >= 6:
    print("Aprovado")
else:
    print("Reprovado")
```

```rust
let num1: f64 = 7.5;
let num2: f64 = 5.0;
let num3: f64 = 8.0;
let num4 = (num1 + num2 + num3) / 3.0;

if num4 >= 6.0 {
    println!("Aprovado");
} else {
    println!("Reprovado");
}
```

O programa funciona, mas quanto maior a complexidade, mais difícil e complicado fica entender, imagine isso multiplicado por um time inteiro.

Ao olhar o `if`, não é possível saber o que exatamente está sendo verificado, e o programa fica confuso.

Com a aplicação do conceito de meaningful names, cada variável tem seu contexto próprio e fica mais claro para quem lê:

```python
NOTA_MINIMA_APROVACAO = 6

nota_prova1 = float(input("Nota da prova 1: "))
nota_prova2 = float(input("Nota da prova 2: "))
nota_trabalho = float(input("Nota do trabalho: "))

media_final = (nota_prova1 + nota_prova2 + nota_trabalho) / 3

if media_final >= NOTA_MINIMA_APROVACAO:
    print("Aprovado")
else:
    print("Reprovado")
```

```rust
const NOTA_MINIMA_APROVACAO: f64 = 6.0;

let nota_prova1: f64 = 7.5;
let nota_prova2: f64 = 5.0;
let nota_trabalho: f64 = 8.0;

let media_final = (nota_prova1 + nota_prova2 + nota_trabalho) / 3.0;

if media_final >= NOTA_MINIMA_APROVACAO {
    println!("Aprovado");
} else {
    println!("Reprovado");
}
```

Uma função que soma dois números é simples de ler, desde que se esteja olhando para ela. Mas se ela se chamar `x`, nos lugares onde é chamada e o corpo dela não está visível, não é possível saber qual é a responsabilidade dela no código:

```rust
fn x(a: i32, b: i32) -> i32 { a + b }

let total = x(preco, taxa);     // x faz o quê?
```

```python
def x(a, b):
    return a + b

total = x(preco, taxa)          # x faz o quê?
```

Com um nome que diz o que a função faz, a chamada se explica sozinha:

```rust
fn add(a: i32, b: i32) -> i32 { a + b }

let total = add(preco, taxa);
```

```python
def add(a, b):
    return a + b

total = add(preco, taxa)
```

Por isso, um nome deve responder três perguntas:

- Por que isso existe
- O que isso faz
- Como isso é usado

```python
d = 30
l = [o for o in ops if o.s == 2]
```

```rust
let d = 30;
let l: Vec<_> = ops.iter().filter(|o| o.s == 2).collect();
```

Não é possível identificar pelo nome o que é `d`, é possível presumir diferentes contextos, como dias, dólar, desconto etc. E o número `2`? Sem o contexto, somente a pessoa no momento em que escreveu consegue entender, e após algum tempo ela se esquece também. Quantas vezes já aconteceu de voltar a um código de três meses atrás e não conseguir entender o próprio código hahaha

```python
PRAZO_LIQUIDACAO_EM_DIAS = 30
operacoes_liquidadas = [op for op in operacoes if op.status == Status.LIQUIDADA]
```

```rust
const PRAZO_LIQUIDACAO_EM_DIAS: u32 = 30;
let operacoes_liquidadas: Vec<_> = operacoes
    .iter()
    .filter(|op| op.status == Status::Liquidada)
    .collect();
```

Vale ressaltar também a consistência da code base. Se o padrão adotado é utilizar `buscar` para pegar dados, não se deveria introduzir um novo termo para uma ação já consolidada, como `get` ou `fetch`, pois eles iriam duplicar um significado que já existe no código.

## Functions

O livro define algumas regras para functions:

- Devem ser small
- Devem fazer apenas uma coisa
- Devem ficar em um único level of abstraction
- Devem ter poucos arguments, sendo zero o ideal
- Não devem ter side effects escondidos

Um exemplo de uma function que faz tudo, bem parecida com o que eu já escrevi em muito projeto.

```python
def processar(ordem, flag):
    if not ordem.quantidade or ordem.quantidade <= 0:
        raise ValueError("inválida")
    preco = ordem.preco * 1.002 if flag else ordem.preco
    db.execute("INSERT INTO ordens VALUES (?, ?)", (ordem.id, preco))
    email.enviar(ordem.cliente, "Ordem recebida")
```

```rust
fn processar(ordem: &Ordem, flag: bool) -> Result<(), Erro> {
    if ordem.quantidade <= 0 {
        return Err(Erro::QuantidadeInvalida);
    }
    let preco = if flag { ordem.preco * 1.002 } else { ordem.preco };
    db.execute("INSERT INTO ordens VALUES ($1, $2)", &[&ordem.id, &preco])?;
    email.enviar(&ordem.cliente, "Ordem recebida")?;
    Ok(())
}
```

Ela valida, precifica, salva no banco e envia e-mail, tudo junto. E o `flag` entrega o problema, porque um flag argument significa que a function faz uma coisa quando é `true` e outra quando é `false`, ou seja, são duas functions disfarçadas de uma. Olhando só a chamada, `processar(ordem, True)`, não dá nem para saber o que esse `True` muda.

Separando:

```python
def registrar_ordem(ordem):
    validar(ordem)
    preco = precificar(ordem)
    salvar(ordem, preco)
    notificar_cliente(ordem)
```

```rust
fn registrar_ordem(ordem: &Ordem) -> Result<(), Erro> {
    validar(ordem)?;
    let preco = precificar(ordem);
    salvar(ordem, preco)?;
    notificar_cliente(ordem)
}
```

Dessa forma a função fica mais clara para quem lê, já que cada linha diz o que acontece sem precisar entender como acontece.

O nome da função deve revelar a sua intenção. Quando isso acontece, a chamada vira a própria forma de documentação, e quem lê entende o que está acontecendo sem precisar abrir a implementação. Por isso, uma função com nome maior é preferível a uma menor sem significado.

```python
# verifica se a ordem pode ser enviada para a bolsa
def check(o):
    return o.quantidade > 0 and o.preco > 0 and not o.cancelada


if check(ordem):
    send(ordem)
```

```rust
// verifica se a ordem pode ser enviada para a bolsa
fn check(o: &Ordem) -> bool {
    o.quantidade > 0 && o.preco > 0.0 && !o.cancelada
}

if check(&ordem) {
    send(&ordem);
}
```

```python
def can_send_to_exchange(ordem):
    return ordem.quantidade > 0 and ordem.preco > 0 and not ordem.cancelada


if can_send_to_exchange(ordem):
    send(ordem)
```

```rust
fn can_send_to_exchange(ordem: &Ordem) -> bool {
    ordem.quantidade > 0 && ordem.preco > 0.0 && !ordem.cancelada
}

if can_send_to_exchange(&ordem) {
    send(&ordem);
}
```

## Top-down: The Stepdown Rule

O Uncle Bob chama de *stepdown rule* a ideia de que o código deve ser lido top-down, como um texto, com cada function seguida pelas functions que ela chama, sempre um degrau abaixo.

```python
def registrar_ordem(ordem):
    validar(ordem)
    salvar(ordem, precificar(ordem))


def validar(ordem):
    exigir_quantidade_positiva(ordem)
    exigir_ativo_negociavel(ordem.ativo)


def exigir_quantidade_positiva(ordem):
    if ordem.quantidade <= 0:
        raise QuantidadeInvalida(ordem.id)
```

```rust
fn registrar_ordem(ordem: &Ordem) -> Result<(), Erro> {
    validar(ordem)?;
    salvar(ordem, precificar(ordem))
}

fn validar(ordem: &Ordem) -> Result<(), Erro> {
    exigir_quantidade_positiva(ordem)?;
    exigir_ativo_negociavel(&ordem.ativo)
}

fn exigir_quantidade_positiva(ordem: &Ordem) -> Result<(), Erro> {
    if ordem.quantidade <= 0 {
        return Err(Erro::QuantidadeInvalida(ordem.id));
    }
    Ok(())
}
```

Por analogia, é como o sumário de um livro. Primeiro você vê os capítulos, e só se quiser desce para as seções. Quem abre o arquivo entende o fluxo inteiro na primeira function, e o detalhe fica disponível para quem precisar dele.

## Comments

Para o livro, um comentário quase sempre é a admissão de que o código não conseguiu se explicar sozinho.

```python
# verifica se o cliente pode operar derivativos
if cliente.perfil == 3 and cliente.suitability and not cliente.bloqueado:
    ...
```

```rust
// verifica se o cliente pode operar derivativos
if cliente.perfil == 3 && cliente.suitability && !cliente.bloqueado {
    // ...
}
```

Aqui o comentário explica algo que poderia ser explicado pelo próprio código. Basta transformar a condição em um nome:

```python
if cliente.pode_operar_derivativos():
    ...
```

```rust
if cliente.pode_operar_derivativos() {
    // ...
}
```

Mas nem todo comentário é ruim. O que vale é o que explica o porquê, aquilo que o código não tem como dizer sozinho:

```python
# Regra do contrato: o valor é truncado em 2 casas, e não arredondado.
valor = truncar(preco * quantidade, 2)
```

```rust
// Regra do contrato: o valor é truncado em 2 casas, e não arredondado.
let valor = truncar(preco * quantidade, 2);
```

Sem esse comentário, quem lê pode achar que o `truncar` é um bug e trocar por um arredondamento.

Já os que não valem são o comentário que repete o código, o código comentado “para não perder” e o histórico de alterações no topo do arquivo. Para os dois últimos, o git já existe.

## Code Smells

O último capítulo do livro é um catálogo de smells, sinais de que algo está errado. É aquele sentimento de que algo está estranho. Você só ainda não sabe o quê, mas sabe que precisa olhar.

Alguns dos que mais aparecem:

- Duplication: a mesma lógica em dois lugares
- Long function: precisa rolar a tela para ler
- Too many arguments: quatro, cinco, seis parâmetros
- Flag arguments: `processar(ordem, True)`
- Dead code: function que ninguém chama
- Magic numbers: `if status == 2`
- Negative conditionals: `if not nao_esta_invalido`
- Abstração sem uso: interface e factory para uma implementação só

Esse último merece um exemplo, porque é um dos que mais aparecem em código gerado por AI, o overengineering para algo simples.

```python
from abc import ABC, abstractmethod


class CalculadoraDeTaxa(ABC):
    @abstractmethod
    def calcular(self, preco): ...


class CalculadoraDeTaxaPadrao(CalculadoraDeTaxa):
    def calcular(self, preco):
        return preco * 1.1


class FabricaDeCalculadoraDeTaxa:
    def criar(self) -> CalculadoraDeTaxa:
        return CalculadoraDeTaxaPadrao()
```

```rust
trait CalculadoraDeTaxa {
    fn calcular(&self, preco: f64) -> f64;
}

struct CalculadoraDeTaxaPadrao;

impl CalculadoraDeTaxa for CalculadoraDeTaxaPadrao {
    fn calcular(&self, preco: f64) -> f64 {
        preco * 1.1
    }
}

struct FabricaDeCalculadoraDeTaxa;

impl FabricaDeCalculadoraDeTaxa {
    fn criar(&self) -> Box<dyn CalculadoraDeTaxa> {
        Box::new(CalculadoraDeTaxaPadrao)
    }
}
```

Tudo isso para fazer `preco * 1.1`. Cada peça segue um pattern conhecido, mas o conjunto deixa o código muito mais complexo do que deveria ser.

## Arquitetura de código

Até aqui, falei principalmente sobre como avaliar pequenas partes de uma code base, como nomes, funções, comentários e abstrações. Mas existe outro nível de decisão que também faz diferença na hora de revisar código, que é como as responsabilidades estão organizadas no projeto e quais partes podem depender de quais outras.

Essa é uma parte que está fora do Clean Code, mas foi a que me fez buscar ajustar tudo. Quando fui revisar, o meu projeto estava todo junto dentro de uma pasta `main`, e não era claro para mim o que fazia parte do quê. O Uncle Bob tem o *Clean Architecture*, que confesso que nunca li. Mas não é preciso ser nenhum gênio para entender as principais arquiteturas de código que existem, os conceitos são relativamente simples. A arquitetura organiza o projeto como um todo, onde cada coisa fica e quem pode depender de quem. Não existe uma certa, existem padrões que se encaixam melhor de acordo com o projeto e a preferência do time.

Esses conceitos não são necessariamente alternativas entre si. Alguns organizam a estrutura da aplicação, outros definem como as dependências devem funcionar e outros orientam a modelagem do domínio. Inclusive, é possível combinar mais de um no mesmo projeto. Alguns dos mais conhecidos, resumidos:

### MVC (Model, View, Controller)

Separa os dados e regras (model), o que é mostrado (view) e quem recebe a requisição e liga os dois (controller). É o padrão de muitos frameworks web, como Rails e Django.

```
app/
├── models/        # dados e regras: Ordem, Cliente
├── views/         # o que é mostrado: páginas, respostas JSON
└── controllers/   # recebe a requisição e liga model e view
```

Referência: [MVC Design Pattern, GeeksforGeeks](https://www.geeksforgeeks.org/mvc-design-pattern/)

### Hexagonal (Ports and Adapters)

O domínio fica no centro e não conhece nada de fora. Ele define *ports*, que são interfaces do que precisa, e a infraestrutura (banco, API, websocket da bolsa) entra como *adapters* que implementam essas interfaces.

```
src/
├── domain/      # regras de negócio: ordem, book, cotação
├── ports/       # o que o domínio precisa, sem saber de onde vem
├── adapters/    # implementações: websocket da bolsa, banco, fila
└── main.rs      # liga tudo
```

Só vale um cuidado, o mesmo dos code smells. Uma interface só se paga quando existe uma fronteira real, como a bolsa, o banco ou o teste. Criar port para tudo vira abstração sem uso.

Referência: [Hexagonal Architecture, GeeksforGeeks](https://www.geeksforgeeks.org/system-design/hexagonal-architecture-system-design/)

### Clean Architecture

A do Uncle Bob, bem parecida com a hexagonal. O projeto é dividido em camadas, e a regra principal é que as dependências sempre apontam para dentro, em direção às regras de negócio. O banco ou o framework web podem depender do domínio, mas o domínio nunca depende deles.

```
src/
├── entities/             # regras de negócio centrais: Ordem, Book
├── use_cases/            # o que o sistema faz: registrar ordem, atualizar book
├── interface_adapters/   # controllers, presenters e gateways
└── frameworks/           # banco, web, websocket da bolsa
```

Referência: [Complete Guide to Clean Architecture, GeeksforGeeks](https://www.geeksforgeeks.org/system-design/complete-guide-to-clean-architecture/)

### DDD (Domain-Driven Design)

O DDD não é uma estrutura de pastas, é uma forma de modelar o código a partir do negócio. As regras principais:

- **Ubiquitous language:** o código usa a mesma linguagem que o negócio usa. Se a mesa fala em "boleta", o código não chama isso de `transaction`. Conversa direto com a parte de meaningful names.
- **Bounded context:** cada parte do sistema tem seu próprio modelo e seu próprio vocabulário. "Ordem" no contexto de execução pode não ser a mesma coisa que "ordem" no contexto de risco, e tudo bem.
- **Entity:** um objeto com identidade própria, que continua sendo o mesmo mesmo quando seus dados mudam, como uma ordem com seu id.
- **Value object:** um objeto definido só pelos seus valores e imutável, como um preço ou uma quantidade.
- **Aggregate:** um grupo de objetos tratado como uma unidade, com uma raiz que garante que as regras sejam respeitadas. Quem está de fora só mexe no grupo pela raiz.
- **Repository:** o ponto de acesso para buscar e salvar aggregates, escondendo de onde os dados vêm.

Referência: [Domain-Driven Design (DDD), GeeksforGeeks](https://www.geeksforgeeks.org/system-design/domain-driven-design-ddd/)

## Conclusão

Na prática, todos os conceitos apresentados aqui são coisas que a AI faz muito bem, se for direcionada para isso. No meu caso, o problema foi não ter feito esse direcionamento no início do projeto.

De qualquer forma, não é porque a AI sabe fazer que você não deveria entender. Tudo isso é importante para a formação do “taste”. E, se você for estudante, eu realmente acredito que vale escrever código na mão, invertendo o papel que os programadores mais experientes costumam ter com a AI. Você escreve, e a AI revisa e tira as suas dúvidas.

Não use a AI como muleta. Desenvolva o seu taste.

## Notas do autor

- Este texto é uma leitura do livro aplicada ao meu dia a dia e serve, antes de tudo, como nota do meu próprio aprendizado.
- Nem tudo do livro foi comentado aqui. Partes como testes e error handling ficaram de fora por eu ainda não ter propriedade suficiente nesses assuntos para escrever sobre eles.
- Os exemplos foram escritos em Rust e Python.
- O artigo foi escrito com o uso de AI como ferramenta de auxílio na geração de exemplos, na correção ortográfica e na reescrita para melhor entendimento.
