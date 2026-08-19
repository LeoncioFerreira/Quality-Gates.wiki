# Métricas e Análise Estática

Este documento consolida os conceitos e achados de qualidade de código do nosso projeto de Gerenciamento de Alunos, visando garantir a manutenibilidade e a escalabilidade do software através do monitoramento de métricas e análise estática.

## 1. Definições Fundamentais

### O que é Qualidade de Código?

Para manter um software saudável ao longo do tempo, precisamos monitorar sua estrutura internamente. Para isso, utilizamos três conceitos centrais:

* **Análise Estática:** É o processo de avaliar o código-fonte sem executá-lo. Ferramentas de análise inspecionam a sintaxe e a estrutura em busca de vulnerabilidades, possíveis bugs e desvios de padrões de formatação definidos pela equipe.
* **Code Smells (Maus Cheiros):** São sintomas no código que indicam problemas estruturais ou de design. Eles não são necessariamente bugs que impedem o funcionamento do sistema, mas falhas que dificultam a manutenção futura (ex: métodos excessivamente longos ou classes com múltiplas responsabilidades).
* **Dívida Técnica:** É uma metáfora para o custo futuro gerado ao escolher uma solução fácil e rápida no presente em vez de uma abordagem robusta e bem desenhada. Assim como uma dívida financeira, o "juros" é pago na forma de esforço extra ao tentar alterar ou evoluir o código no futuro.

---

## 2. Complexidade e Duplicação

### Complexidade Ciclomática

Mede o número de caminhos independentes que a execução do código pode seguir.

* **O Problema:** Quanto maior o número de estruturas de controle (`if`, `else`, `when`, `for`, `while`), maior a complexidade, tornando o método mais difícil de testar e compreender.
* **Exemplo Prático:** Uma função de validação de notas que contém dezenas de `if/else` aninhados para verificar formatação, valores nulos e limites numéricos possui alta complexidade ciclomática. O ideal é quebrar essas validações em funções menores e coesas.

### Duplicação de Código

Ocorre quando o mesmo trecho de lógica ou regra de negócio existe em múltiplos lugares do projeto.

* **O Problema:** Viola o princípio DRY (*Don't Repeat Yourself*). Se uma regra de negócio mudar, o desenvolvedor precisará caçar e alterar o código em vários arquivos.
* **Exemplo Prático:** Escrever a mesma fórmula aritmética para calcular médias separadamente dentro de `RelatorioAcademicoService` e `EstatisticaTurmaService`, em vez de encapsular a regra em uma função de extensão ou em uma classe de domínio única.

---

## 3. Severidade, Falsos Positivos e Decisões de Projeto

A análise estática classifica os achados em níveis de severidade para guiar o esforço de correção da equipe. No entanto, as ferramentas não possuem o contexto do negócio, o que exige análise humana.

| Nível de Severidade | Descrição | Ação Recomendada |
| --- | --- | --- |
| **Blocker / Critical** | Vulnerabilidades graves de segurança ou bugs evidentes que quebram a aplicação. | Correção imediata exigida antes de aprovar e integrar a *Pull Request*. |
| **Major / Minor** | Code smells, complexidade elevada ou falta de padronização arquitetural. | Correção planejada ou refatoração durante o ciclo normal de desenvolvimento. |
| **Info** | Sugestões de melhoria ou avisos sobre boas práticas específicas da linguagem. | Opcional, dependendo do tempo hábil e das convenções da equipe. |

### Falsos Positivos e Decisões de Projeto

Frequentemente, a ferramenta aponta um *code smell* que, no contexto específico do projeto, é uma decisão arquitetural intencional. Por exemplo, uma classe de mapeamento de banco de dados pode naturalmente exceder o limite recomendado de linhas devido à quantidade de campos da tabela. Nesses cenários, a equipe deve marcar o achado como "Falso Positivo" ou "Won't Fix" na ferramenta de qualidade, documentando a decisão de aceitar essa dívida técnica.

---

## 4. Análise de Achados Reais e Refatoração

Durante o desenvolvimento do nosso sistema, identificamos um *code smell* clássico de processamento redundante na implementação original da classe `CalculadoraDeMedia`. A função `determinarSituacao()` chamava o método `calcularMedia()` repetidas vezes para avaliar as condições dentro da estrutura `when`.

Isso gerava um processamento desnecessário (duplicação de execução) e dificultava a leitura. Para corrigir, aplicamos a técnica de refatoração *Extract Variable*.

### Antes da Correção (Com Code Smell)

```kotlin
override fun determinarSituacao(): SituacaoAcademica =
    when {
        calcularMedia() >= MEDIA_APROVACAO -> SituacaoAcademica.APROVADO
        calcularMedia() >= MEDIA_RECUPERACAO -> SituacaoAcademica.RECUPERACAO
        else -> SituacaoAcademica.REPROVADO
    }

```

### Depois da Correção (Refatorado)

Armazenamos o resultado da chamada em uma constante local (`mediaAtual`), executando o cálculo apenas uma vez e reutilizando o valor para as comparações lógicas.

```kotlin
override fun determinarSituacao(): SituacaoAcademica {
    val mediaAtual = calcularMedia()
    return when {
        mediaAtual >= MEDIA_APROVACAO -> SituacaoAcademica.APROVADO
        mediaAtual >= MEDIA_RECUPERACAO -> SituacaoAcademica.RECUPERACAO
        else -> SituacaoAcademica.REPROVADO
    }
}

```

---

## 5. Objetivos Centrais de Quality Gates (Resumo)

1. **Padronização:** Garantir que toda a equipe escreva código de forma legível e previsível.
2. **Prevenção de Bugs:** Identificar falhas lógicas e estruturais antes do código entrar em produção.
3. **Redução de Custo:** Pagar a dívida técnica cedo, evitando que refatorações futuras paralisem o desenvolvimento.
4. **Automação:** Tirar o peso da revisão humana em Pull Requests para focar apenas em regras de negócio.

---

## 6. Fontes e Referências

* **Fowler, Martin.** *CodeSmell*. Disponível em: [https://martinfowler.com/bliki/CodeSmell.html](https://martinfowler.com/bliki/CodeSmell.html)
* **SonarQube Documentation.** *Code Quality and Security Concepts*. Disponível em: [https://docs.sonarsource.com/sonarqube/latest/user-guide/concepts/](https://www.google.com/search?q=https://docs.sonarsource.com/sonarqube/latest/user-guide/concepts/)
* **Refactoring.Guru.** *Code Smells e Técnicas de Refatoração*. Disponível em: [https://refactoring.guru/refactoring/smells](https://refactoring.guru/refactoring/smells)