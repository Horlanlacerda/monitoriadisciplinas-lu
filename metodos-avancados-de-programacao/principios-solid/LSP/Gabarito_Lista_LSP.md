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

### Questão 2 - [título]
**Autor:** [ ]

<!-- resposta -->

---

### Questão 3 - [título]
**Autor:** [ ]

<!-- resposta -->

---

