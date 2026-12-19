---
title: 'Closures, referências e texto em Rust'
description: 'Ownership, borrowing, closures, Fn, FnMut e FnOnce, black_box, String e &str: os conceitos de Rust explicados do começo, com exemplos e um contraste com o lambda do Python.'
date: 2026-12-19
tags: [tecnologia, rust, closures, ownership, borrowing]
---

Este artigo explica dois grupos de conceitos que aparecem juntos em quase todo código Rust. Os dois partem da mesma base:
***ownership*** (quem é o dono de um valor) e ***borrowing*** (o empréstimo dele).

```
Base: dono e empréstimo
-> owner             quem é o dono do valor
-> borrow            usar o valor sem virar dono

Parte 1: funções como valores
-> closure           uma função sem nome, que usa o que está em volta
-> Fn, FnMut, FnOnce o que uma closure pode fazer
-> genéricos         aceitar qualquer closure, com qualquer retorno
-> black_box         medir tempo sem o compilador apagar o trabalho

Parte 2: referências e texto
-> &                 emprestar um valor
-> String e &str     quem é dono do texto, e quem só olha
-> conversão         quando &String vira &str
-> UTF-8             por que letras e bytes não são a mesma conta
```

## A base: *ownership* e *borrowing*
| Conceito | Em português | Significa | Escrita |
|---|---|---|---|
| *owner* | dono | a variável responsável pelo valor; quando ela deixa de existir, o valor é liberado | `let a = String::from("Ana");` |
| *move* | mover | passar a posse para outro dono | `let b = a;` |
| *borrow* | empréstimo | usar o valor sem virar dono, só para ler | `&a` |
| *mutable borrow* | empréstimo mutável | usar sem virar dono, e poder alterar | `&mut a` |

Cada valor tem um dono só. Ao mover, o antigo dono deixa de valer; ao emprestar, ele continua:
```rust
fn tamanho(texto: &String) -> usize { texto.len() }

let a = String::from("Ana");
println!("{}", tamanho(&a));   // borrow: a continua sendo a dona
let b = a;                     // move: agora a dona é b
println!("{a}");               // não compila: a já não tem o valor
```
Números, como `i32`, são copiados em vez de movidos, e os dois lados continuam valendo.

O compilador confere os empréstimos por uma regra: ao mesmo tempo, pode haver **vários `&`** ou **um só `&mut`**, nunca os dois.

Esses nomes voltam no artigo inteiro:
```
-> Fn       a closure usa o que capturou como um borrow
-> FnMut    como um mutable borrow
-> FnOnce   como dona: pode entregar o valor
-> String   é dona do texto
-> &str     é um borrow do texto
```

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

#### Em Python: `lambda`
A ideia é a mesma, e a escrita é parecida:
```python
taxa = 10
com_taxa = lambda preco: preco + taxa    # Python
```
```rust
let taxa = 10;
let com_taxa = |preco| preco + taxa;     // Rust
```

| | `lambda` em Python | closure em Rust |
|---|---|---|
| parâmetros | entre `lambda` e `:` | entre os pipes |
| sem parâmetros | `lambda: 2 + 2` | `\|\| 2 + 2` |
| corpo | uma expressão só; para mais, usa-se `def` | uma expressão, ou várias linhas entre `{ }` |
| usa as variáveis de fora | sim | sim |
| tipos | conferidos com o programa rodando | conferidos na compilação |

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
```rust
fn executa(work: impl Fn()) { work(); }   // para todo tipo que implemente Fn()
```

| Na matemática | Em Rust |
|---|---|
| `x` | `work` |
| a condição `x ≥ 0` | a trait `Fn()` |
| o conjunto dos números que a cumprem | o conjunto dos tipos que implementam a trait |
| `√(-1)` não está definida nos reais | passar um `i32` não compila |

#### As três traits das closures
Cada uma diz o que a closure faz com o que capturou:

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

Na biblioteca do Rust, a trait pedida diz como a closure será usada:

| Função | Pede | Porque |
|---|---|---|
| `iter().map(...)`, `iter().any(...)` | `FnMut` | chama uma vez para cada item |
| `vec.retain(...)` | `FnMut` | pergunta, item por item, se ele fica |
| `option.unwrap_or_else(...)` | `FnOnce` | chama no máximo uma vez, se não houver valor |
| `thread::spawn(...)` | `FnOnce` | a thread roda a closure uma vez |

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
Em `measure(|| 2 + 2)`, o `T` é `i32`, e `measure` continua devolvendo `f64`.

#### Entregar a função, e não o resultado
```rust
measure(monta_texto());     // não compila: roda monta_texto antes e entrega o resultado dela
measure(|| monta_texto());  // certo: entrega a função, e measure a chama
```

### 4. `black_box`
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
compilador não enxerga o que há dentro.

A soma de 1.000 números, medida das duas formas:

| | Tempo médio | O que foi medido |
|---|---|---|
| sem `black_box` | 0,00 ns | nada: a soma foi apagada |
| com `black_box` | cerca de 350 ns | a soma |

É por isso que `measure` chama `black_box(work())`. Fora de medições, ele não é necessário: ali se quer que o compilador otimize.

## Parte 2: referências e texto

### 5. Referência: o `&`
`&x` empresta `x` (*borrow*): passa o **endereço** dele, e não o conteúdo. É um ponteiro com garantias, conferidas na compilação:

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
Algumas referências levam mais que o endereço. São os *fat pointers*, ponteiros gordos:

| Referência | O que leva | Tamanho (64 bits) |
|---|---|---|
| `&i32`, `&String` | endereço | 8 bytes |
| `&str`, `&[u8]`, `&Path` | endereço e tamanho | 16 bytes |

As da segunda linha apontam para uma sequência, e só o endereço não diz onde ela termina.

### 6. `String`, `str` e `&str`
| Tipo | O que é | É dono do texto? |
|---|---|---|
| `String` | texto na *heap*, que pode crescer | sim |
| `str` | as letras em si, em algum lugar da memória | não se aplica |
| `&str` | onde o texto começa e quantos bytes tem | não, só olha |

Um `str` pode ter qualquer tamanho, e o compilador precisa saber o tamanho de cada parâmetro. Por isso ele não é passado
direto, e o que se usa é o `&str`, que tem sempre 16 bytes.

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

### 7. De `&String` para `&str`
São tipos diferentes, mas o Rust converte o primeiro no segundo quando é preciso. Isso se chama *deref coercion*:
```rust
let text = String::from("main");

let a: &str = &text;                // certo: &String vira &str
let b: &str = text;                 // não compila: esperava &str, recebeu String
let c: String = "main";             // não compila: esperava String, recebeu &str
let d: String = "main".to_string(); // certo: cria uma String nova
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

### 8. Letras e bytes: UTF-8
O texto é guardado em UTF-8, em que cada caractere ocupa de 1 a 4 bytes. Por isso há duas contagens:
```rust
"ação".len();            // 6 bytes
"ação".chars().count();  // 4 caracteres
```
Percorrer com `chars()` decodifica os bytes, um caractere por vez. É o único ponto deste artigo em que ler o texto exige
decodificar: seguir uma referência não exige.

## Confusões comuns
| Parece que | Na verdade |
|---|---|
| `T` é quem usa a função | em `measure`, é o tipo que `work` devolve |
| `FnMut` é um tipo | é uma trait: uma capacidade |
| closure é só uma função anônima | ela também captura o que está em volta |
| `&String` e `&str` são o mesmo tipo | são dois, e o Rust converte o primeiro no segundo |
| `&str` é um texto compactado | ele não contém o texto, só diz onde está e até onde vai |
| ler uma referência exige decodificar | basta seguir o endereço, e o compilador faz isso |
