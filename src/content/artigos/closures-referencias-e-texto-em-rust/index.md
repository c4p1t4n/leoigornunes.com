---
title: 'Closures, Refs e Strings em Rust'
description: 'Ownership, borrowing, closures, Fn, FnMut e FnOnce, black_box, String e &str: os conceitos de Rust explicados do começo.'
date: 2026-12-19
tags: [tecnologia, rust, closures, ownership, borrowing]
cover: ./concept_rust.png
coverAlt: 'Desenho à mão em preto e branco: o logo do Rust ligado a uma closure que captura taxa, ao ownership de um texto e a uma referência &str para um trecho da string'
featured: true
---

Este artigo explica dois conjuntos de conceitos centrais para entender a linguagem Rust, a partir de ***ownership*** e
***borrowing***.

```
Base: ownership e borrowing
-> owner             o responsável por um valor
-> borrow            usar o valor sem virar owner

Parte 1: funções como valores
-> closure           uma função sem nome, que usa o que está em volta
-> trait             o que um tipo sabe fazer
-> Fn, FnMut, FnOnce o que uma closure pode fazer
-> genéricos         aceitar qualquer closure, com qualquer retorno

Parte 2: referências e texto
-> &                 fazer borrow de um valor
-> String e &str     quem é owner do texto, e quem só faz borrow
-> conversão         de &String para &str, e o caminho de volta
-> UTF-8             por que letras e bytes não são a mesma conta

Parte 3: o compilador
-> rustc             o que acontece entre o código e o programa
-> black_box         medir tempo sem o compilador apagar o trabalho
```

## A base: *ownership* e *borrowing*
| Conceito | Significa | Escrita |
|---|---|---|
| *owner* | a variável responsável pelo valor; quando ela deixa de existir, o valor é liberado | `let a = String::from("Ana");` |
| *move* | passar o *ownership* para outro *owner* | `let b = a;` |
| *borrow* | usar o valor sem virar *owner*, só para ler | `&a` |
| *mutable borrow* | usar sem virar *owner*, e poder alterar | `&mut a` |

Cada valor tem um *owner* só. Ao fazer *move*, o antigo *owner* deixa de possuir o valor; ao fazer *borrow*, ele continua sendo o
*owner*:
```rust
fn tamanho(texto: &String) -> usize { texto.len() }

let a = String::from("Ana");
println!("{}", tamanho(&a));   // borrow: a continua sendo o owner
let b = a;                     // move: agora o owner é b
println!("{a}");               // não compila: a já não tem o valor
```
Números, como `i32`, são copiados em vez de movidos, e os dois lados continuam valendo.

O compilador confere os *borrows* por uma regra: ao mesmo tempo, pode haver **vários `&`** ou **um só `&mut`**, nunca os dois.

## Parte 1: funções como valores

### 1. Closure
Uma closure é uma função sem nome, que pode ser guardada em uma variável ou passada para outra função. Os parâmetros ficam
entre os pipes, `| |`, como ficariam entre parênteses em uma `fn`:

| Escrita | Significa |
|---|---|
| `\|x\| x * 2` | recebe um parâmetro |
| `\|a, b\| a + b` | recebe dois |
| `\|\| 2 + 2` | não recebe nenhum |

Entre dois valores, como em `if a || b`, o mesmo símbolo é o "ou" lógico.

#### Captura
O que separa uma closure de uma `fn` é poder usar as variáveis em volta dela. Isso se chama **capturar**:
```rust
let taxa = 10;

let com_taxa = |preco| preco + taxa;                // certo
fn com_taxa_fn(preco: i32) -> i32 { preco + taxa }  // não compila: a fn não enxerga taxa
```
Por dentro, é como um `struct` com o que foi capturado, mais o código a executar:
```
com_taxa
-> dados    uma referência para taxa
-> código   preco + taxa
```

#### Em Python e Elixir
A ideia existe nas duas linguagens, e a escrita é parecida. No Python é o `lambda`; no Elixir, a função anônima `fn`:
```python
taxa = 10
com_taxa = lambda preco: preco + taxa            # Python
com_taxa(100)                                    # 110
```
```elixir
taxa = 10
com_taxa = fn preco -> preco + taxa end          # Elixir
com_taxa.(100)                                   # 110: a chamada leva um ponto
Enum.map([50, 120], com_taxa)                    # [60, 130]
```
```rust
let taxa = 10;
let com_taxa = |preco| preco + taxa;             // Rust
com_taxa(100);                                   // 110
```

A diferença aparece quando mudam os parâmetros e o tamanho do corpo. Nos três casos, `taxa` continua valendo 10, e a função a
enxerga mesmo sendo de fora.

No **Python**, o `lambda` aceita uma expressão só. Para várias linhas, usa-se `def`:
```python
dobro = lambda x: x * 2              # um parâmetro
soma = lambda a, b: a + b            # dois
quatro = lambda: 2 + 2               # nenhum

def total(preco):                    # várias linhas: já não é lambda
    com_taxa = preco + taxa
    return com_taxa * 2

dobro(5), soma(1, 2), quatro(), total(100)        # (10, 3, 4, 220)
```

No **Elixir**, o `fn` aceita várias linhas, até o `end`:
```elixir
dobro = fn x -> x * 2 end            # um parâmetro
soma = fn a, b -> a + b end          # dois
quatro = fn -> 2 + 2 end             # nenhum

total = fn preco ->                  # várias linhas
  com_taxa = preco + taxa
  com_taxa * 2
end

{dobro.(5), soma.(1, 2), quatro.(), total.(100)}  # {10, 3, 4, 220}
```

No **Rust**, várias linhas vão entre `{ }`, e a última expressão é o retorno:
```rust
let dobro = |x| x * 2;               // um parâmetro
let soma = |a, b| a + b;             // dois
let quatro = || 2 + 2;               // nenhum

let total = |preco| {                // várias linhas
    let com_taxa = preco + taxa;
    com_taxa * 2
};

(dobro(5), soma(1, 2), quatro(), total(100));     // (10, 3, 4, 220)
```

#### Uma closure só roda quando é chamada
```rust
let conta = || 2 + 2;    // nada foi calculado ainda
let total = conta();     // agora sim: 4
```
Por isso dá para entregar um trabalho a outra função, e ela decide quando executar, e quantas vezes.

### 2. `Fn`, `FnMut` e `FnOnce`
#### Cada closure tem um tipo próprio
Todo valor em Rust tem um tipo, e você normalmente consegue escrever o nome dele:
```rust
let idade: i32 = 30;
let nome: String = String::from("Ana");
```
Agora tente com closures:
```rust
let a: ??? = || 2 + 2;
let b: ??? = || 3 + 3;
```
As duas também têm um tipo, mas é um **tipo anônimo**, criado pelo compilador. E os dois são sempre diferentes entre si: cada
closure escrita no código ganha o seu, mesmo que o texto delas seja idêntico.

#### A trait no lugar do nome
Como não dá para escrever esse tipo, pede-se pela capacidade, que é uma **trait**:

| | Responde | Exemplos |
|---|---|---|
| tipo | o que o valor **é** | `i32`, `String` |
| trait | o que o valor **sabe fazer** | `Clone`, `FnMut` |

É como a condição de uma função na matemática. A raiz quadrada, nos reais, é definida assim:
```
f(x) = √x,   para todo x ≥ 0
```
Ela não lista os números que aceita. Diz a **condição**, `x ≥ 0`, e serve para qualquer número que a cumpra. A trait faz o mesmo
com tipos:
A condição é conferida no **tipo** de `work`, e não no valor. `Fn()` quer dizer "pode ser chamado sem argumentos, sem
devolver nada":
```rust
fn executa(work: impl Fn()) { work(); }   // para todo tipo que cumpra Fn()
fn diz_oi() { println!("oi"); }

executa(diz_oi);                 // cumpre: fn sem parâmetros
executa(|| println!("olá"));     // cumpre: closure sem parâmetros
executa(5);                      // não compila: um i32 não pode ser chamado
executa(|x: i32| {});            // não compila: pede um argumento
```
Na raiz quadrada, `x ≥ 0` separa um conjunto de **números**. Aqui, `Fn()` separa um conjunto de **tipos**: todos os que passam
na condição, como o de `diz_oi` e o de cada closure sem parâmetros. `i32` e `String` ficam de fora.

Então a trait é a **condição**, e não um tipo nem uma classe. Quem a cumpre são os tipos, e dizer que um tipo "implementa a
trait" é dizer que ele cumpre a condição. Isso importa porque cada closure tem um tipo sem nome: não dá para escrever "aceito o
tipo tal", só "aceito qualquer tipo que saiba fazer isto".

#### Outras traits
As traits das closures são só três entre muitas. Algumas da biblioteca padrão:

| Trait | O que o tipo sabe fazer | Exemplo |
|---|---|---|
| `Debug` | ser mostrado com `{:?}` | `println!("{lista:?}")` |
| `Clone` | criar uma cópia de si | `nome.clone()` |
| `PartialEq` | ser comparado com `==` | `a == b` |
| `Iterator` | entregar um item por vez | `for x in lista.iter()` |
| `Drop` | rodar um código ao ser liberado | fechar um arquivo |

Algumas o compilador implementa sozinho, com `derive`. E você pode criar as suas:
```rust
#[derive(Debug, Clone, PartialEq)]     // três traits prontas
struct Pessoa { nome: String }

trait Saudacao {                       // uma trait nova
    fn ola(&self) -> String;
}

impl Saudacao for Pessoa {             // Pessoa passa a saber cumprimentar
    fn ola(&self) -> String { format!("Olá, {}", self.nome) }
}

fn cumprimenta(alguem: &impl Saudacao) { println!("{}", alguem.ola()); }

cumprimenta(&Pessoa { nome: String::from("Ana") });   // Olá, Ana
```
```
-> Saudacao                   a condição: saber executar ola()
-> Pessoa                     um tipo que cumpre a condição
-> impl Saudacao for Pessoa   onde se declara que ele cumpre
```
Há uma diferença em relação à matemática. O 4 cumpre `x ≥ 0` só por ser o que é, mas em Rust não basta o tipo ter um método com
o mesmo nome: ele só entra no conjunto quando existe o `impl Saudacao for ...`. Nas closures você não vê esse `impl`, porque o
compilador o escreve sozinho.

Também dá para formar um tipo a partir de uma trait, com `dyn`. `dyn Fn()` é o tipo "algum valor que cumpre `Fn()`", e permite
guardar closures diferentes na mesma lista:
```rust
let acoes: Vec<Box<dyn Fn()>> = vec![Box::new(diz_oi), Box::new(|| println!("olá"))];
for acao in &acoes { acao(); }   // oi, olá
```

#### As três traits das closures
Estas o compilador implementa sozinho, em closures e em funções comuns. Cada uma diz o que a closure faz com o que capturou:

| Trait | O que faz com o capturado | Quantas chamadas | Exemplo |
|---|---|---|---|
| `Fn` | só lê | várias | `\|x\| x + taxa` |
| `FnMut` | lê e altera | várias | `\|x\| total += x` |
| `FnOnce` | pode consumir | só uma é garantida | `\|\| nome`, que entrega a `String` capturada |

O compilador olha o que a closure faz e dá as traits certas. Elas funcionam como as categorias da carteira de motorista: quem tem
a D também pode dirigir o que a C e a B permitem, mas não o contrário.

| Carteira | Closure | Serve onde pedem |
|---|---|---|
| D | `Fn` | `Fn`, `FnMut` e `FnOnce` |
| C | `FnMut` | `FnMut` e `FnOnce` |
| B | `FnOnce` | só `FnOnce` |

Em conjuntos: `Fn ⊂ FnMut ⊂ FnOnce`. Por isso, quem escreve a função pede o mínimo de que precisa, para aceitar mais closures.

Cada trait corresponde a um dos conceitos da base:
```
-> Fn       a closure usa o que capturou como um borrow
-> FnMut    como um mutable borrow
-> FnOnce   como owner: pode entregar o valor
```

#### Exemplos de cada uma
**`Fn`, só lê.** A função chama quantas vezes quiser, e nada muda do lado de fora:
```rust
fn aplica(conta: impl Fn(i32) -> i32) {
    println!("{} {}", conta(10), conta(20));
}

fn dobro(x: i32) -> i32 { x * 2 }

let taxa = 5;
aplica(|x| x + taxa);   // 15 25
aplica(|x| x * x);      // 100 400: não captura nada
aplica(dobro);          // 20 40: uma fn comum também serve
```

**`FnMut`, altera.** Cada chamada muda algo que está fora da closure:
```rust
fn repete(mut acao: impl FnMut()) {
    for _ in 0..3 {
        acao();
    }
}

let mut total = 0;
repete(|| total += 10);
println!("{total}");            // 30

let mut lista = Vec::new();
repete(|| lista.push("oi"));
println!("{lista:?}");          // ["oi", "oi", "oi"]
```

**`FnOnce`, consome.** A closure entrega o valor capturado, e não sobra nada para uma segunda chamada:
```rust
fn recebe(entrega: impl FnOnce() -> String) -> String {
    entrega()
}

let nome = String::from("Ana");
let recebido = recebe(|| nome);
println!("{recebido}");         // Ana
println!("{nome}");             // não compila: nome já foi entregue
```

**Quando a trait não serve.** `aplica` pede `Fn`, e esta closure altera `total`:
```rust
let mut total = 0;
aplica(|x| { total += x; total });   // não compila: ela é FnMut, e não Fn
```

#### Na biblioteca padrão
A trait pedida por uma função diz como a closure será usada:

| Função | Pede | Porque |
|---|---|---|
| `iter().map(...)`, `iter().any(...)` | `FnMut` | chama uma vez para cada item |
| `vec.retain(...)` | `FnMut` | pergunta, item por item, se ele fica |
| `option.unwrap_or_else(...)` | `FnOnce` | chama no máximo uma vez, se não houver valor |
| `thread::spawn(...)` | `FnOnce` | a thread roda a closure uma vez |

Todas em um programa só:
```rust
use std::thread;

fn main() {
    let precos = vec![50, 120, 300];
    let taxa = 10;

    // map: um valor novo para cada item; a closure faz borrow de taxa
    let com_taxa: Vec<i32> = precos.iter().map(|p| p + taxa).collect();
    println!("{com_taxa:?}");                 // [60, 130, 310]

    // any: algum item atende? para no primeiro que atender
    let tem_caro = precos.iter().any(|&p| p > 200);
    println!("{tem_caro}");                   // true

    // retain: altera o próprio vetor; a closure também altera removidos
    let mut carrinho = precos.clone();
    let mut removidos = 0;
    carrinho.retain(|&p| {
        let fica = p < 200;
        if !fica {
            removidos += 1;
        }
        fica
    });
    println!("{carrinho:?} {removidos}");     // [50, 120] 1

    // unwrap_or_else: a closure só roda se não houver valor, e entrega padrao
    let cupom: Option<String> = None;
    let padrao = String::from("SEM-CUPOM");
    let codigo = cupom.unwrap_or_else(|| padrao);
    println!("{codigo}");                     // SEM-CUPOM

    // spawn: o move faz a thread virar owner de precos
    let t = thread::spawn(move || println!("{} preços", precos.len()));
    t.join().unwrap();                        // 3 preços
}
```

As mesmas operações em Python e Elixir, com `f` sendo a função passada:

| Rust | Python | Elixir |
|---|---|---|
| `iter().map(f)` | `[f(x) for x in xs]` | `Enum.map(xs, f)` |
| `iter().any(f)` | `any(f(x) for x in xs)` | `Enum.any?(xs, f)` |
| `vec.retain(f)` | `[x for x in xs if f(x)]` | `Enum.filter(xs, f)` |
| `option.unwrap_or_else(f)` | `x if x is not None else f()` | `x \|\| f.()` |
| `thread::spawn(f)` | `threading.Thread(target=f).start()` | `Task.async(f)` |

Duas diferenças aparecem. O `retain` altera o vetor, enquanto a versão em Python e a do Elixir criam uma lista nova. E nenhuma
das duas linguagens separa `Fn`, `FnMut` e `FnOnce`: em Python a função altera o que quiser, e no Elixir os dados são imutáveis,
então não há o que alterar. Em Rust, a assinatura avisa o que a closure pode fazer, e o compilador confere.

### 3. Genéricos: aceitar qualquer closure
Esta função mede o tempo médio de um trabalho qualquer:
```rust
fn measure<T>(mut work: impl FnMut() -> T) -> f64 {
    let start = Instant::now();
    for _ in 0..REPETITIONS {
        black_box(work());
    }
    start.elapsed().as_nanos() as f64 / f64::from(REPETITIONS)
}
```

| Parte | Significa |
|---|---|
| `<T>` | um tipo qualquer, que o compilador descobre em cada chamada |
| `work` | o parâmetro, que aqui é uma função, e não um dado |
| `impl FnMut() -> T` | qualquer tipo que possa ser chamado várias vezes, sem argumentos, e devolva um `T` |
| `mut` | permite chamar `work`, porque um `FnMut` pode alterar o que capturou |
| `-> f64` | o que `measure` devolve: a média, em nanossegundos |

Há duas setas, uma de cada função:
```rust
fn measure<T>(mut work: impl FnMut() -> T) -> f64
//                                   ^^^^     ^^^^^^
//                          work devolve T    measure devolve f64
```
#### De onde vem o `T`
`T` não é uma classe nem um tipo que já existe. É um **espaço em branco**, que o compilador preenche em cada chamada, olhando o
que a closure devolve:
```rust
measure(|| 2 + 2);                  // work devolve i32     -> T = i32
measure(|| String::from("oi"));     // work devolve String  -> T = String
measure(|| 1.5 * 2.0);              // work devolve f64     -> T = f64
```
No primeiro caso, `2 + 2` é uma conta com inteiros, e um inteiro sem tipo escrito é um `i32` em Rust. Por isso `T = i32`. Nos três
casos, `measure` continua devolvendo `f64`.

O `black_box` que aparece dentro de `measure` é explicado na [Parte 3](#parte-3-o-compilador).

#### Preciso sempre de uma closure?
Não. Para **chamar** uma função de dentro de outra, basta chamar. A closure só entra quando a função vai **entregar** um trabalho
para outra executar, e uma `fn` sozinha não dá conta:
```rust
let texto = monta_texto();       // só chamar: não precisa de closure
measure(monta_texto);            // entregar uma fn sem parâmetros: o nome, sem ()
measure(|| monta_texto());       // mesmo efeito, com closure
measure(|| soma(&numeros));      // a fn recebe argumento: aqui precisa da closure
measure(monta_texto());          // não compila: entrega uma String, e não uma função
```

| Situação | Escrita |
|---|---|
| quero o resultado agora | `monta_texto()` |
| quero entregar uma `fn` sem parâmetros | `monta_texto` |
| quero entregar um trabalho com argumentos ou variáveis de fora | `\|\| soma(&numeros)` |

## Parte 2: referências e texto

### 4. Referência: o `&`
`&x` faz *borrow* de `x`: passa o **endereço** dele, e não o conteúdo. É um ponteiro com garantias, conferidas na compilação:

| | Ponteiro em C | Referência em Rust |
|---|---|---|
| pode ser nulo | sim | não; para "pode não ter", usa-se `Option<&T>` |
| pode apontar para algo já liberado | sim | não: o código não compila |
| pode alterar o valor | em geral, sim | só com `&mut` |

O `&` aparece em dois lugares:
```rust
fn mostra(texto: &String) { ... }   // no tipo: "recebo uma referência"
mostra(&nome);                      // no valor: "crie uma referência para nome"
```
Usar o valor apontado não exige nenhuma conversão. O compilador sabe o que há naquele endereço, e com o ponto ele segue a
referência sozinho: `texto.len()` funciona como se `texto` fosse a própria `String`.

#### Referências com tamanho
Algumas referências levam mais que o endereço. São os *fat pointers*:

| Referência | O que leva | Tamanho (64 bits) |
|---|---|---|
| `&i32`, `&String` | endereço | 8 bytes |
| `&str`, `&[u8]`, `&Path` | endereço e tamanho | 16 bytes |

As da segunda linha apontam para uma sequência, e só o endereço não diz onde ela termina.

### 5. `String`, `str` e `&str`
| Tipo | O que é | É *owner* do texto? |
|---|---|---|
| `String` | texto na *heap*, que pode crescer | sim |
| `str` | as letras em si, em algum lugar da memória | não se aplica |
| `&str` | onde o texto começa e quantos bytes tem | não, só faz *borrow* |

Um `str` pode ter qualquer tamanho, e o compilador precisa saber o tamanho de cada parâmetro. Por isso ele não é passado
direto, e o que se usa é o `&str`, que tem sempre 16 bytes.

Na linguagem da base:
```
-> String   é owner do texto
-> &str     é um borrow do texto
```

#### `&String` e `&str` na memória
```
 &String             String                                     heap
 endereço ─────────▶ ponteiro | tamanho 4 | capacidade 4 ─────▶ m a i n
                                                                ▲
 &str                                                           │
 endereço | tamanho 4 ──────────────────────────────────────────┘
```

| | `&String` | `&str` |
|---|---|---|
| aponta para | a `String` | as letras |
| aceita texto fixo, como `"main"` | não | sim |
| pode ser só um pedaço do texto | não | sim: `&text[0..2]` é `"ma"` |

### 6. Conversão de tipos: `&String` para `&str`
São tipos diferentes, e há uma ordem entre eles:
```
String      owner do texto
   │  &          você escreve: é um borrow
   ▼
&String
   │             automático: deref coercion
   ▼
&str        borrow das letras
```
O Rust converte `&String` em `&str` sozinho quando é preciso. Isso se chama *deref coercion*:
```rust
let text = String::from("main");

let a: &str = &text;                // certo: &String vira &str
let b: &str = text;                 // não compila: esperava &str, recebeu String
let c: String = "main";             // não compila: esperava String, recebeu &str
let d: String = "main".to_string(); // certo: cria uma String nova
```

#### O caminho de volta
De `&str` para `&String` não há conversão automática. Uma `&String` aponta para uma `String`, com ponteiro, tamanho e
capacidade, e atrás de um `&str` há apenas as letras. O jeito é criar uma `String` nova, o que copia o texto:
```rust
fn guarda(nome: &String) { println!("{nome}"); }

let parte: &str = "main";

guarda(parte);                      // não compila: esperava &String, recebeu &str
guarda(&parte.to_string());         // certo: cria uma String e faz borrow dela

let a: String = parte.to_owned();   // quatro formas de criar a String
let b: String = String::from(parte);
let c: String = parte.into();
let d: String = parte.to_string();
```
```
-> &String para &str   automático, e não copia as letras
-> &str para String    explícito, e copia as letras para um lugar novo
```

#### Qual usar
| A função | Usa |
|---|---|
| só lê o texto | `&str`, que aceita tanto `"main"` quanto `&text` |
| guarda o texto, ou devolve um novo | `String` |

### 7. Letras e bytes: UTF-8
O texto é guardado em UTF-8, em que cada caractere ocupa de 1 a 4 bytes. Por isso há duas contagens:
```rust
"ação".len();            // 6 bytes
"ação".chars().count();  // 4 caracteres
```
Percorrer com `chars()` decodifica os bytes, um caractere por vez. É o único ponto deste artigo em que ler o texto exige
decodificar: seguir uma referência não exige.

## Parte 3: o compilador

### 8. Como o `rustc` trabalha
O `rustc` é o compilador do Rust, chamado pelo `cargo build`. Entre o código que você escreve e o programa que roda, há algumas
etapas:
```
código .rs
-> leitura          confere a escrita e monta a estrutura do programa
-> tipos            descobre os tipos que você não escreveu, como o T
-> borrow checker   confere as regras de ownership e borrowing
-> genéricos        cria uma versão da função para cada T usado
-> otimização       o LLVM reorganiza e apaga o que não faz falta
-> código de máquina
```
Os "não compila" deste artigo são barrados antes da otimização, nas etapas de leitura, tipos e *borrow checker*. Para ir mais
fundo, há o [guia de desenvolvimento do rustc](https://rustc-dev-guide.rust-lang.org/overview.html) (em inglês).

A penúltima etapa, a otimização, explica o `black_box`.

### 9. `black_box`
O `black_box` impede o compilador de apagar um código que você quer medir.

#### O compilador apaga o que não serve para nada
Com otimização ligada (`--release`), ele procura trabalho que pode ser jogado fora:
```rust
fn main() {
    let x = 2 + 2;      // ninguém usa o x depois
    println!("oi");
}
```
```
-> ele vê          ninguém usa o x
-> ele conclui     sem a conta, o programa continua mostrando "oi"
-> ele apaga       a conta não existe no programa final
```
Quase sempre isso é bom: é menos trabalho para o mesmo resultado.

#### Por que isso atrapalha quem mede tempo
```rust
let start = Instant::now();
soma(&numeros);                  // ninguém usa o resultado
let tempo = start.elapsed();
```
O compilador faz o mesmo raciocínio e apaga a soma. Sobra isto:
```rust
let start = Instant::now();
let tempo = start.elapsed();
```
O cronômetro marca perto de 0 ns. Parece que a soma é muito rápida, mas ela nem rodou. É como cronometrar alguém correndo até a
esquina, e a pessoa nem sair do lugar, porque ninguém ia olhar se ela chegou.

#### O que o `black_box` muda
```rust
let start = Instant::now();
black_box(soma(&numeros));
let tempo = start.elapsed();
```
```
-> ele vê          o resultado vai para o black_box
-> ele não sabe    o que acontece lá dentro
-> ele conclui     alguém pode estar usando o resultado: não dá para apagar
```
A soma roda, e o tempo é o dela. Com o valor, o `black_box` não faz nada: recebe e devolve igual. Daí o nome, "caixa preta": o
compilador não enxerga o que há dentro. A documentação de
[`std::hint::black_box`](https://doc.rust-lang.org/std/hint/fn.black_box.html) avisa que isso é feito na base do melhor
esforço: serve para medições, e não é uma garantia.

A soma de 1.000 números, medida das duas formas:

| | Tempo médio | O que foi medido |
|---|---|---|
| sem `black_box` | 0,00 ns | nada: a soma foi apagada |
| com `black_box` | cerca de 350 ns | a soma |

É por isso que `measure` chama `black_box(work())`. Fora de medições, ele não é necessário: ali se quer que o compilador otimize.
