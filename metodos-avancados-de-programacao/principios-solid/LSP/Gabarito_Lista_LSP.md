# Gabarito — Lista de Exercícios — LSP

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

> A numeração segue a **[Lista de Exercícios - LSP](Lista_LSP.md)**. As respostas são sugestões: outras soluções podem estar corretas, desde que respeitem as 3 regras do LSP.

---
### Questão 1 - Turmas
**Autor:** Allan Guilherme

**1.** Análise das subclasses:

| Subclasse | Pré-condição | Pós-condição | Invariante | Respeita o LSP? |
|---|---|---|---|---|
| A - `TurmaExclusivaCC` | **Fortalecida** (exige matrícula “CC…”) | Mantida | Mantida | Viola a regra 1 |
| B - `TurmaComPreInscricao` | Mantida | **Enfraquecida** (o aluno não entra na turma) | Mantida | Viola a regra 2 |
| C - `TurmaComExcedente` | Enfraquecida (permitido) | Mantida | **Quebrada** (total pode passar da capacidade) | Viola a regra 3 |
| D - `TurmaComHistorico` | Mantida | Mantida (e ainda faz algo a mais) | Mantida | Respeita |

> D mostra que **nem todo override viola o LSP**: fazer algo a mais, sem mudar o que o pai garante, é permitido.

**2.** Imprime **“Vagas restantes: 2”**. Como `matricular` não aumenta o total, o `if` sempre deixa passar e os **3 candidatos** viram pedidos, mais do que as 2 vagas. A coordenação esperava “Vagas restantes: 0” e só 2 alunos aceitos. Ninguém mexeu em `Coordenacao`, e mesmo assim ela passou a funcionar errado

**3.** Porque afrouxar a pré-condição **não autoriza quebrar uma invariante**. A `Turma` garante que `total <= capacidade` sempre, mas com a `TurmaComExcedente`, uma classe cliente pode encontrar uma turma com mais alunos do que a capacidade, algo que pela `Turma` nunca deveria acontecer

**4.** Com `protected`, a subclasse acessa `alunos` diretamente e chama `alunos.add(...)` sem passar pela validação do pai. Se `alunos` fosse `private` e a filha só pudesse usar `super.matricular(...)`, ela não conseguiria ultrapassar a capacidade

**5.** Uma sugestão seria **não usar herança**, pois a regra “só alunos de Computação” é uma regra de **quem matricula** e não uma regra para toda a turma, então ela pode ficar numa classe separada que valida antes de matricular:

```java
public class MatriculaExclusivaCC {
    private final Turma turma; //composição

    public MatriculaExclusivaCC(Turma turma) {
        this.turma = turma;
    }

    public void matricular(String aluno) {
        if (!aluno.startsWith("CC"))
            throw new IllegalArgumentException("Apenas alunos de Computação");
        turma.matricular(aluno);
    }
}
```
---
### Questão 2 - Documentos somente para leitura
**Autor:** Luiz Inácio

**a)** Sim. Antes da inclusão de `editar()`, a classe `DocumentoProtegido` podia substituir `Documento` sem comprometer seu contrato, pois a única operação disponível era a consulta do conteúdo.

**b)** A saída será:

```
Conteúdo atualizado
Conteúdo original
```

A subclasse viola a **regra 2 do LSP (pós-condição)**, pois `editar()` deveria atualizar o conteúdo, mas mantém o original. Mesmo compilando e executando normalmente, o código não respeita o contrato do supertipo.

**c)** Não. A exceção também viola o contrato, pois o código cliente utiliza corretamente o método `editar()`, mas a subclasse não garante o comportamento esperado.

**d)** Uma solução seria separar a consulta da edição por meio de interfaces:

```java
public interface Documento {
    String getConteudo();
}

public interface DocumentoEditavel extends Documento {
    void editar(String novoConteudo);
}

public class DocumentoComum implements DocumentoEditavel {
    private String conteudo;

    public DocumentoComum(String conteudo) {
        this.conteudo = conteudo;
    }

    public String getConteudo() {
        return conteudo;
    }

    public void editar(String novoConteudo) {
        this.conteudo = novoConteudo;
    }
}

public class DocumentoProtegido implements Documento {
    private final String conteudo;

    public DocumentoProtegido(String conteudo) {
        this.conteudo = conteudo;
    }

    public String getConteudo() {
        return conteudo;
    }
}
```

O método `atualizar()` passa a receber apenas documentos editáveis:

```java
public static void atualizar(DocumentoEditavel documento) {
    documento.editar("Conteúdo atualizado");
    System.out.println(documento.getConteudo());
}
```

Assim, ambos os documentos podem ser consultados, mas apenas os editáveis podem ser alterados, preservando o LSP.

---

### Questão 3 - O LSP na própria API do Java
**Autor:** João Victor

**1.** Resultado de cada chamada:

| Lista | Como foi criada | `add` funciona? |
|---|---|---|
| `a` | `new ArrayList<>(...)` | Sim, a lista ganha o rodapé |
| `b` | `Arrays.asList(...)` | **Não**, lança `UnsupportedOperationException` (tamanho fixo) |
| `c` | `List.of(...)` | **Não**, lança `UnsupportedOperationException` (imutável) |
| `d` | `Collections.unmodifiableList(...)` | **Não**, lança `UnsupportedOperationException` (visão somente leitura) |

> O compilador não ajuda: para ele, as 4 são `List<String>` e todas têm o método `add`. O erro só aparece **em tempo de execução**, e só para algumas implementações. Esse é exatamente o tipo de surpresa que o LSP tenta evitar.

**2.** Não. Com `set`:
- `b` (`Arrays.asList`) **funciona**: a lista tem tamanho fixo, mas seus elementos podem ser trocados (ela é uma "visão" sobre um array)
- `c` (`List.of`) **continua lançando** `UnsupportedOperationException`: a lista é totalmente imutável

Isso revela que "lista que não aceita `add`" não é uma coisa só: existem listas **imutáveis**, listas de **tamanho fixo** e **visões somente leitura**, cada uma com um subconjunto diferente de operações que funcionam. Todas se escondem atrás da mesma interface `List`, e o cliente não tem como saber qual está recebendo.

**3.** Tecnicamente, como a exceção está documentada, as implementações não "mentem" sobre o contrato de `List`. Mas o preço disso é que o contrato de `List` ficou **fraco demais**: a pós-condição de `add` virou "o elemento é adicionado **ou** uma exceção é lançada". Quem escreveu `adicionarRodape` não pode confiar que `add` funciona, e a única forma de se proteger seria tratar a exceção ou verificar o tipo concreto da lista, justamente o que o LSP diz que o cliente **não deveria precisar fazer**.

Ou seja: a violação não desapareceu, ela foi "empurrada" para dentro da documentação. Na prática, o efeito para o cliente é o mesmo da `TurmaComPreInscricao` da Questão 1: ele chama um método esperando um resultado e não o obtém.

**4.** **Nenhuma** das 4 chamadas compilaria. As 4 variáveis foram declaradas como `List<String>`, e o compilador não aceita passar uma `List` onde se exige um `ArrayList`, nem mesmo `a`, que por baixo **é** um `ArrayList` (seria preciso um cast).

- **Vantagem:** o erro sai do tempo de execução e vai para o **tempo de compilação**. Ninguém consegue mais passar uma lista imutável por engano.
- **Desvantagens:**
  - o método fica **rígido**: rejeita também listas que aceitariam `add` sem problema, como `LinkedList`;
  - obriga quem chama a depender de uma **classe concreta**, indo contra a ideia de "programar para a interface";
  - quem tem uma `List` em mãos precisa fazer cast ou cópia antes de chamar o método.

O problema de fundo continua: a API padrão do Java **não tem** uma interface que signifique "lista que aceita `add`". As opções acabam sendo um tipo genérico demais (`List`, que não garante `add`) ou específico demais (`ArrayList`). A saída mais limpa é o método passar a exigir **só o que realmente usa** (item 5).

> Curiosidade: o Kotlin, que roda na JVM, separa `List` (somente leitura) de `MutableList`. Lá, esse "meio-termo" existe e o problema seria resolvido pelo próprio tipo do parâmetro.

**5.** Uma solução é **não modificar a lista recebida**: o método cria uma cópia própria (que ele sabe que aceita `add`) e a devolve:

```java
public class Relatorio {
    static List<String> comRodape(List<String> linhas) {
        List<String> resultado = new ArrayList<>(linhas); //cópia que aceita add
        resultado.add("--- Fim do relatório ---");
        return resultado;
    }
}
```

Agora o método funciona com `a`, `b`, `c` e `d` sem lançar exceção, porque só usa da lista recebida o que **toda** `List` garante: ler os elementos. Quem chama passa a usar o retorno, por exemplo: `a = Relatorio.comRodape(a);`.

---

