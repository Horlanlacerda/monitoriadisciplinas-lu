# Lista de Exercícios — LSP (Princípio da Substituição de Liskov)

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

**Instruções:**
- Os códigos estão em Java
- Tente resolver cada questão antes de consultar o [gabarito](Gabarito_Lista_LSP.md)

---
 

### Questão 1  - Turmas
**Tópicos:** Pré-condição, pós-condição, invariante e composição · **Autor:** Allan Guilherme

O sistema acadêmico tem a classe `Turma`:

```java
public class TurmaCheiaException extends RuntimeException { }

public class Turma {
    protected List<String> alunos = new ArrayList<>();
    protected final int capacidade;

    //invariante: total de alunos <= capacidade
    public Turma(int capacidade) {
        this.capacidade = capacidade;
    }

    //pré-condição: a turma não está cheia
    //pós-condição: o aluno passa a fazer parte da turma (total aumenta em 1)
    public void matricular(String aluno) {
        if (alunos.size() >= capacidade)
            throw new TurmaCheiaException();
        alunos.add(aluno);
    }

    public int getTotal() { return alunos.size(); }
    public int getCapacidade() { return capacidade; }
}
```

Quatro desenvolvedores criaram subclasses:

```java
//A: só aceita alunos de Computação
public class TurmaExclusivaCC extends Turma {
    public TurmaExclusivaCC(int capacidade) { super(capacidade); }

    @Override
    public void matricular(String aluno) {
        if (!aluno.startsWith("CC"))
            throw new IllegalArgumentException("Apenas alunos de Computação");
        super.matricular(aluno);
    }
}

//B: o pedido só é confirmado depois, pela coordenação
public class TurmaComPreInscricao extends Turma {
    private List<String> pedidos = new ArrayList<>();

    public TurmaComPreInscricao(int capacidade) { super(capacidade); }

    @Override
    public void matricular(String aluno) {
        if (alunos.size() >= capacidade)
            throw new TurmaCheiaException();
        pedidos.add(aluno);
    }
}

//C: aceita até 5 alunos além da capacidade
public class TurmaComExcedente extends Turma {
    public TurmaComExcedente(int capacidade) { super(capacidade); }

    @Override
    public void matricular(String aluno) {
        if (alunos.size() >= capacidade + 5)
            throw new TurmaCheiaException();
        alunos.add(aluno);
    }
}

//D: guarda um histórico das matrículas
public class TurmaComHistorico extends Turma {
    private List<String> historico = new ArrayList<>();

    public TurmaComHistorico(int capacidade) { super(capacidade); }

    @Override
    public void matricular(String aluno) {
        super.matricular(aluno);
        historico.add("Matriculado: " + aluno);
    }
}
```

E este é um código cliente que já existia, escrito pensando em `Turma`:

```java
public class Coordenacao {
    static void preencherVagas(Turma turma, List<String> candidatos) {
        for (String aluno : candidatos) {
            if (turma.getTotal() < turma.getCapacidade()) {
                turma.matricular(aluno);
            }
        }
        System.out.println("Vagas restantes: "
            + (turma.getCapacidade() - turma.getTotal()));
    }
}
```

**Responda:**
1. Para cada subclasse (A, B, C e D): ela respeita o LSP? Se não, qual das 3 regras foi violada (pré-condição, pós-condição ou invariante)?
2. O que é impresso ao executar `preencherVagas(new TurmaComPreInscricao(2), List.of("CC01", "CC02", "CC03"))`? Era o que a coordenação esperava?
3. A `TurmaComExcedente` **afrouxa** a pré-condição, e a regra 1 permite isso. Por que, então, ela viola o LSP?
4. O atributo `alunos` é `protected`. Como isso facilitou o problema da subclasse C?
5. Proponha uma forma de atender ao requisito da `TurmaExclusivaCC` (só alunos de Computação) sem violar o LSP

---

### Questão 2 - Documentos somente para leitura
**Tópico:** Substituição comportamental, evolução de software e refatoração · **Autor:** Luiz Inacio

 Um sistema de gerenciamento de documentos possui a seguinte implementação:
```java
public class Documento {
    private String conteudo;

    public Documento(String conteudo) {
        this.conteudo = conteudo;
    }

    public String getConteudo() {
        return conteudo;
    }
}
```

Para representar documentos protegidos contra alterações, um desenvolvedor criou a seguinte subclasse:
```java
public class DocumentoProtegido extends Documento {

    public DocumentoProtegido(String conteudo) {
        super(conteudo);
    }
}
```

Inicialmente, o sistema permitia apenas a consulta do conteúdo dos documentos. Entretanto, surgiu um novo requisito: permitir a edição de documentos comuns.

Para atender a esse requisito, o desenvolvedor adicionou à classe Documento o seguinte método:
```java
// Pós-condição: o conteúdo do documento
// deve ser igual ao novo conteúdo informado.
public void editar(String novoConteudo) {
    this.conteudo = novoConteudo;
}
```

Como documentos protegidos não podem ser alterados, o desenvolvedor sobrescreveu o método na subclasse:
```java
@Override
public void editar(String novoConteudo) {
    // Documentos protegidos não podem ser editados.
}
```

Considere agora o seguinte código cliente:
```java
public class Editor {

    public static void atualizar(Documento documento) {
        documento.editar("Conteúdo atualizado");
        System.out.println(documento.getConteudo());
    }

    public static void main(String[] args) {
        atualizar(new Documento("Conteúdo original"));
        atualizar(new DocumentoProtegido("Conteúdo original"));
    }
}
```

**Responda:**
1. Antes da inclusão do método `editar()`, a relação de herança entre `Documento` e `DocumentoProtegido` respeitava o LSP? Justifique.
2. Qual será a saída do método `main()`? Identifique qual contrato comportamental deixou de ser respeitado após a evolução do sistema.
3. Caso o desenvolvedor substituísse a implementação vazia de `editar()` por uma `UnsupportedOperationException`, o problema relacionado ao LSP seria resolvido? Justifique.
4. Proponha uma nova modelagem, apresentando o código das classes e/ou interfaces necessárias, de modo que documentos comuns possam ser editados, documentos protegidos permaneçam somente para leitura e o princípio da substituição de Liskov seja respeitado. 
---
 
### Questão 3 - O LSP na própria API do Java
**Tópicos:** Pós-condição, contratos fracos e coleções do Java · **Autor:** João Victor

Um sistema de notas tem um método utilitário que adiciona um rodapé ao final de um relatório. Ele recebe uma `List`, a interface mais genérica, para funcionar com "qualquer lista":

```java
public class Relatorio {
    //pós-condição esperada: a lista passa a terminar com a linha de rodapé
    static void adicionarRodape(List<String> linhas) {
        linhas.add("--- Fim do relatório ---");
    }
}
```

Em diferentes partes do sistema, o método é chamado com listas criadas de formas diferentes:

```java
List<String> a = new ArrayList<>(List.of("Neymar: 9.0", "Maradona: 7.5"));
List<String> b = Arrays.asList("Pelé: 8.0", "Arrascaeta: 6.5");
List<String> c = List.of("Ronaldinho: 10.0", "Mauro Shampoo: 5.0");
List<String> d = Collections.unmodifiableList(a);

Relatorio.adicionarRodape(a);
Relatorio.adicionarRodape(b);
Relatorio.adicionarRodape(c);
Relatorio.adicionarRodape(d);
```

Todas as 4 variáveis são do tipo `List<String>` e o código **compila sem nenhum erro ou aviso**.

**Responda:**
1. Considerando cada chamada de forma independente, o que acontece em cada uma delas (`a`, `b`, `c` e `d`)? Alguma lança exceção? Qual?
2. Se, em vez de `add`, o método fizesse `linhas.set(0, "Cabeçalho")`, o resultado para `b` e `c` seria o mesmo? O que isso revela sobre a diferença entre `Arrays.asList(...)` e `List.of(...)`?
3. A documentação oficial de `List.add` diz que ele é uma *"optional operation"* e que pode lançar `UnsupportedOperationException`. Isso significa que **não há** violação do LSP? Discuta, pensando no ponto de vista de quem escreveu `adicionarRodape`
4. Um colega sugeriu trocar o parâmetro de `List<String>` para `ArrayList<String>`, "para garantir que o `add` funcione". Com essa mudança, quais das 4 chamadas continuariam compilando? Essa troca resolve o problema? Quais são as vantagens e desvantagens dela?
5. Reescreva `adicionarRodape` para que ele funcione corretamente com **qualquer** `List` recebida, sem surpresas para quem chama
 
---
 

