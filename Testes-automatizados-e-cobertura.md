# Testes automatizados e cobertura de código

**Responsável:** Pedro Kauan

**Grupo:** Grupo 5

**Prazo:** 16/08/2026
 
---
 
## 1. Qual é o papel dos testes automatizados em um Quality Gate?
 
Um Quality Gate é um conjunto de condições de aceite que uma versão do código precisa cumprir antes de avançar no pipeline (merge, build, deploy). Os testes automatizados são a fonte primária de evidência que alimenta esse gate: são eles que geram os dados de execução (quais linhas, instruções e desvios do código rodaram) que uma ferramenta como o JaCoCo transforma em métricas de cobertura, e que o SonarQube depois compara com os limites definidos.
 
Sem testes automatizados, um Quality Gate não tem o que medir — a cobertura ficaria zerada e as condições relacionadas a "confiabilidade do código novo" não poderiam ser avaliadas de forma objetiva. Por isso, na prática, os testes cumprem três papéis dentro do gate:
 
- **Evidência objetiva:** substituem a opinião de quem revisa o código por dados de execução real.
- **Barreira automática:** como <cite index="11-1">a cobertura de código pelos testes é uma condição padrão de um quality gate</cite>, o pipeline pode falhar automaticamente sem depender de um revisor humano lembrar de checar isso.
- **Foco no código novo:** ferramentas modernas de Quality Gate, como o SonarQube, aplicam o princípio *Clean as You Code* — a filosofia por trás disso é medir sobretudo o código alterado recentemente, e não toda a base histórica de uma vez, cobrando que a cobertura das linhas tocadas na mudança atenda ao limite combinado.
No pipeline deste projeto (`.github/workflows`), os testes automatizados (`./gradlew test`) já rodam a cada push/PR para `develop`; o papel do JaCoCo e do SonarQube é dar um passo além, transformando o resultado desses testes em uma métrica que decide se o build passa ou não.
 
---
 
## 2. O que cobertura de linhas, instruções e branches mede?
 
O JaCoCo instrumenta o bytecode Java/Kotlin e registra, durante a execução dos testes, quais partes do código foram efetivamente exercitadas. Os contadores mais usados são:
 
| Contador | O que mede | Exemplo prático |
|---|---|---|
| **Instruction (instruções)** | Cada instrução de bytecode individual executada. É a métrica mais granular e menos sensível à formatação do código-fonte. | Uma linha `if (opcao !in 1..6)` gera várias instruções de bytecode (comparação, salto, etc.); cada uma é contada separadamente. |
| **Line (linhas)** | Uma linha de código-fonte é considerada coberta se pelo menos uma instrução dela foi executada. É a métrica mais intuitiva para leitura humana. | A linha `view.exibir("[ERRO] ...")` em `MenuPrincipal.kt` só fica verde se algum teste passar uma opção fora do intervalo 1–6. |
| **Branch (desvios)** | Mede se **todos os caminhos possíveis** de uma decisão (if/else, when, operadores condicionais) foram percorridos — não basta a linha ter rodado, é preciso ter rodado o `true` **e** o `false`. | Em `Nota.kt`, a validação de faixa (0 a 10) tem dois branches: quando o valor é válido e quando lança exceção. Cobrir só o caminho "válido" deixa 50% dos branches daquele `if` sem cobertura. |
 
A diferença prática entre eles é importante: um método pode ter **100% de cobertura de linha** e ainda assim ter branches não testados, porque uma mesma linha pode conter uma condição que nunca foi avaliada nos dois sentidos. É exatamente esse tipo de lacuna que a métrica de branch expõe e que a de linha esconde — por isso o SonarQube e o próprio plugin JaCoCo permitem configurar regras separadas para `INSTRUCTION`, `LINE` e `BRANCH` na verificação de cobertura.
 
---
 
## 3. Por que 100% de cobertura não garante testes de qualidade?
 
Cobertura mede **execução**, não **verificação**. Um teste pode passar por uma linha de código sem checar se o resultado produzido por ela está correto — nesse caso, o JaCoCo marca a linha como coberta, mas o teste não pegaria um bug ali.
 
Alguns exemplos concretos usando o próprio projeto analisado:
 
- Em `CalculadoraDeMedia.kt`, um teste que chama `calcularMedia()` e ignora o valor retornado (sem `assertEquals`) cobre 100% da linha, mas não garante que a fórmula da média está certa.
- Em `AlunoRepositoryEmMemoria.kt`, cobrir o método `salvar()` sem testar o caso de um `id` duplicado deixa uma regra de negócio implícita sem verificação, mesmo com a linha "coberta" tecnicamente (se o `if` de duplicidade nem existir, a cobertura de linha bate 100% e a regra continua ausente).
- 100% de cobertura também não pega problemas de **design** ou de **requisitos mal implementados**: se `RelatorioAcademicoService` calcular a situação acadêmica com o limite errado (ex: aprovação a partir de 6 em vez de 7, conforme `docs/arquitetura.md`), um teste que apenas chama o serviço e não confere o valor exato de corte não vai detectar o erro, mesmo cobrindo a linha inteira.
Por isso a documentação de mercado trata cobertura como uma métrica de **risco residual**, não de **qualidade**: ela mostra o que definitivamente **não foi verificado** (cobertura baixa = risco alto), mas cobertura alta não é prova de que o que foi executado foi verificado corretamente. Um Quality Gate bem desenhado combina cobertura com outras condições — como número de bugs novos, code smells e issues de confiabilidade — precisamente porque nenhuma métrica isolada garante qualidade sozinha.
 
---
 
## 4. Como definir um limite útil sem incentivar testes artificiais?
 
Um limite de cobertura muito alto e aplicado de forma cega tende a gerar o efeito oposto ao desejado: testes "vazios" (sem `assert`), testes que só instanciam objetos para inflar o número, ou exclusão informal de trechos difíceis de testar. Algumas práticas ajudam a evitar isso:
 
1. **Focar em código novo, não no legado inteiro.** É essa a lógica do gate "Sonar way" do SonarQube: <cite index="17-1">as condições focam quase inteiramente em código novo — código adicionado ou alterado desde uma baseline definida — em vez de exigir a correção de toda a base legada de uma vez</cite>. Isso evita a pressão de "inflar" cobertura em módulos antigos só para bater um número global.
2. **Usar um fator de tolerância para mudanças pequenas.** O próprio SonarQube ignora, por padrão, condições de cobertura em alterações muito pequenas: <cite index="9-1">as condições de cobertura são ignoradas até que o número de novas linhas a cobrir seja de pelo menos 20</cite>. Isso evita que um ajuste de uma linha reprove o pipeline por causa de uma métrica estatisticamente pouco significativa.
3. **Diferenciar o tipo de contador.** Exigir 100% em `LINE` é mais fácil de "gamear" do que exigir uma cobertura razoável (70–80%) em `BRANCH`, porque o branch força a passagem pelos dois lados de uma decisão — é uma medida mais difícil de simular com testes triviais.
4. **Combinar cobertura com revisão de qualidade do teste**, e não só sua existência — por exemplo, mutation testing (fora do escopo do JaCoCo, mas complementar) checa se os testes realmente falham quando o código é alterado propositalmente.
5. **Definir o limite com a equipe, com base no histórico real do projeto**, e não copiar um número "padrão de mercado". Um limite realista costuma ficar entre 70–85% de instrução/linha e 60–75% de branch para código de aplicação — string acima disso normalmente signfica caminhos triviais (getters, data classes) sendo contados junto com regras de negócio.
Neste projeto, os `data class` e `value class` em `model/` (como `Aluno`, `Nota`, `Disciplina`) concentram uma quantidade grande de código gerado automaticamente pelo Kotlin (`equals`, `hashCode`, `toString`, `copy`), que tende a inflar artificialmente a cobertura sem representar risco real — outro motivo para preferir métricas por regra de negócio em vez de um único número global.
 
---
 
## 5. Quais partes do projeto podem ser excluídas e como justificar isso?
 
Nem todo código deveria contar igual dentro de um Quality Gate. Critérios comuns de exclusão, aplicados ao projeto analisado:
 
| Trecho | Justificativa para excluir/relaxar cobertura |
|---|---|
| `interop/GeradorDeMensagemJava.java` e `interop/ExemploInteropKotlin.kt` | São exemplos didáticos de interoperabilidade Kotlin↔Java, sem regra de negócio do sistema acadêmico. Testá-los não reduz risco real do produto. |
| `Main.kt` (função `main`) | É apenas composição de dependências (wiring) — instancia repositórios, serviços e o menu. Testar `main()` diretamente normalmente exige mockar `System.in`/`System.out` inteiros para pouco ganho; a lógica que importa já está coberta nos testes unitários de cada peça. |
| Código gerado por `data class`/`value class` (`equals`, `hashCode`, `toString`, `copy`) em `model/` | É gerado automaticamente pelo compilador Kotlin. Cobri-lo mede o compilador, não a lógica escrita pela equipe. |
| Getters/setters triviais e classes puramente de transporte de dados (ex: `RelatorioAcademicoService` DTOs internos) | Não contêm decisão; cobertura ali não indica risco. |
| Branch de sistema operacional em `ConsoleView.kt` (`os.name`, decidindo entre `cls`/`clear` para limpar o terminal) | Depende do SO onde o teste roda; cobrir os dois branches exigiria rodar o CI em Windows e Linux simultaneamente, o que é desproporcional ao risco (é só uma chamada de utilidade visual). |
 
A forma correta de excluir esses trechos **não é ignorá-los silenciosamente**, e sim declarar a exclusão de forma explícita e documentada — no `build.gradle.kts` (bloco `jacocoTestCoverageVerification`, usando `excludes`) e/ou no SonarQube (propriedade `sonar.coverage.exclusions`). Isso mantém o número de cobertura honesto: ele passa a refletir apenas o código que a equipe decidiu que *deveria* ser testado, e a decisão fica registrada e revisável — em vez de um número inflado por trechos que nunca precisariam de teste.
 
---
 
## 6. Experimento: relatório de cobertura e cenário controlado de reprovação
 
### 6.1 Configuração necessária (ainda não aplicada ao repositório)
 
O `build.gradle.kts` do repositório `Quality-Gates-main` hoje tem apenas os plugins Kotlin/JVM e `application`, sem JaCoCo configurado — a própria documentação do projeto (`README.md`) registra que "as ferramentas completas de Quality Gates serão adicionadas posteriormente no repositório do trabalho de Gerência de Configuração". Ou seja, atualmente não existe relatório de cobertura para analisar; o trecho abaixo é a configuração que **precisaria ser adicionada** a esse arquivo para o experimento se tornar possível — é uma proposta ilustrativa para esta pesquisa, não uma alteração já feita no projeto:
 
```kotlin
plugins {
    kotlin("jvm") version "2.3.21"
    application
    jacoco
}
 
jacoco {
    toolVersion = "0.8.12"
}
 
tasks.test {
    useJUnitPlatform()
    finalizedBy(tasks.jacocoTestReport)
}
 
tasks.jacocoTestReport {
    dependsOn(tasks.test)
    reports {
        xml.required.set(true)
        html.required.set(true)
    }
}
 
tasks.jacocoTestCoverageVerification {
    dependsOn(tasks.jacocoTestReport)
    violationRules {
        rule {
            limit { counter = "INSTRUCTION"; value = "COVEREDRATIO"; minimum = "0.80".toBigDecimal() }
        }
        rule {
            limit { counter = "BRANCH"; value = "COVEREDRATIO"; minimum = "0.70".toBigDecimal() }
        }
        rule {
            element = "CLASS"
            excludes = listOf("sistema.alunos.interop.*", "sistema.alunos.MainKt")
            limit { counter = "LINE"; value = "COVEREDRATIO"; minimum = "0.80".toBigDecimal() }
        }
    }
}
 
tasks.check {
    dependsOn(tasks.jacocoTestCoverageVerification)
}
```
 
Essa configuração segue o padrão documentado pelo próprio plugin: <cite index="6-1">se o plugin Java também está aplicado ao projeto, uma nova tarefa chamada `jacocoTestReport` é criada, gerando por padrão um relatório HTML</cite>, e <cite index="2-1">o plugin permite definir regras para forçar cobertura de código — se qualquer regra definida falhar, a verificação falha</cite>. Vale notar que, por padrão, `jacocoTestCoverageVerification` não é chamada por `./gradlew check` — por isso adicionamos explicitamente `tasks.check { dependsOn(...) }`.
 
Se essa configuração for adicionada ao `build.gradle.kts`, o comando abaixo passa a gerar o relatório real (precisa ser rodado na máquina de alguém do grupo ou no runner do GitHub Actions — o ambiente usado para esta pesquisa não tinha acesso ao Maven Central/Gradle Services):
 
```bash
./gradlew clean test jacocoTestReport jacocoTestCoverageVerification
```
 
O relatório HTML fica em `build/reports/jacoco/test/html/index.html`, e o XML (consumido pelo SonarQube) em `build/reports/jacoco/test/jacocoTestReport.xml`.
 
### 6.2 Lacunas identificadas por inspeção manual do código e dos testes
 
Como o JaCoCo ainda não está configurado no projeto e o ambiente usado para esta pesquisa não tinha acesso ao Maven Central/Gradle Services para rodar o build, foi feita uma auditoria manual — comparando cada classe de `src/main` com o respectivo arquivo de teste em `src/test` — para estimar onde a cobertura real tende a ficar baixa quando o `jacocoTestReport` for de fato gerado:
 
- **`interop/` (Java + Kotlin) — 0% de cobertura.** Não existe nenhum arquivo de teste para `GeradorDeMensagemJava` nem para `ExemploInteropKotlin`. São os candidatos naturais à exclusão explícita descrita na Seção 5.
- **`Main.kt` — 0% de cobertura.** Não há teste de integração que chame a função `main()`; é esperado, dado que ela apenas monta as dependências (ver Seção 5).
- **`ConsoleView.kt` (134 linhas) — branch de SO parcialmente coberto.** O método de limpar tela decide entre `cls` (Windows) e `clear` (Unix) usando `System.getProperty("os.name")`. Rodando o CI em uma única plataforma, apenas um dos dois branches é exercitado — o outro fica sempre como não coberto.
- **Demais classes de `model/`, `repository/`, `service/`, `controller/` e `view/ConsoleInput/MenuPrincipal`** têm arquivos de teste dedicados e razoavelmente completos (incluindo casos de erro, como `assertFailsWith`), then a cobertura de instrução/linha nessas classes tende a ficar alta.
### 6.3 Cenário controlado de reprovação do Quality Gate
 
Para atender ao pedido do experimento ("produzir um cenário em que o limite seja reprovado"), a regra 3 do bloco `jacocoTestCoverageVerification` acima foi desenhada propositalmente para isso: ela **não exclui** `interop/` e `MainKt` da build, mas se a exclusão for temporariamente removida — ou seja, se alguém rodar:
 
```kotlin
tasks.jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit { counter = "LINE"; value = "COVEREDRATIO"; minimum = "0.80".toBigDecimal() }
            // sem "excludes" -> interop/ e Main.kt entram na conta
        }
    }
}
```
 
o build **falha** de forma controlada, porque `interop/GeradorDeMensagemJava.java`, `interop/ExemploInteropKotlin.kt` e `Main.kt` somam 0% de cobertura e arrastam a média da classe/pacote para baixo do limite de 80%. Esse é exatamente o comportamento descrito na documentação oficial do Gradle: <cite index="7-1">qualquer violação das regras declaradas resulta automaticamente em uma build reprovada quando a tarefa `check` é executada</cite>.
 
Esse experimento ilustra dois pontos da pesquisa ao mesmo tempo:
 
1. **Por que a exclusão precisa ser justificada (Seção 5) e não só aplicada:** sem a exclusão documentada, o gate reprova por um motivo que não tem relação com risco real do sistema (código de exemplo/wiring, não regra de negócio).
2. **Como um limite mal calibrado pode gerar ruído:** um threshold único de 80% aplicado ao projeto inteiro, sem separar "código de exemplo" de "código de produção", pune o projeto por algo que não deveria contar — reforçando a Seção 4, sobre a importância de definir limites por contexto, não um número global aplicado cegamente.
---
 
## 7. Referências
 
- Gradle. **The JaCoCo Plugin** — documentação oficial. `https://docs.gradle.org/current/userguide/jacoco_plugin.html`
- Gradle. **JacocoCoverageVerification (Gradle DSL)**. `https://docs.gradle.org/current/dsl/org.gradle.testing.jacoco.tasks.JacocoCoverageVerification.html`
- reflectoring.io. **Definitive Guide to the JaCoCo Gradle Plugin**. `https://reflectoring.io/jacoco/`
- SonarSource. **Understanding quality gates | SonarQube Server**. `https://docs.sonarsource.com/sonarqube-server/quality-standards-administration/managing-quality-gates/introduction-to-quality-gates`
- SonarSource. **Quality gates | SonarQube Server 10.8**. `https://docs.sonarsource.com/sonarqube-server/10.8/instance-administration/analysis-functions/quality-gates`
- SonarSource. **Quality standards | SonarQube Server** (fator de tolerância / fudge factor). `https://docs.sonarsource.com/sonarqube-server/instance-administration/analysis-functions/quality-standards`
- QASkills.sh. **SonarQube Quality Gates for Testing & Coverage (2026)**. `https://qaskills.sh/blog/sonarqube-quality-gates-testing-guide-2026`
---