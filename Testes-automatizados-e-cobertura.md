# Testes automatizados e cobertura de código
 
**Responsável:** Pedro Kauan
 
**Grupo:** Grupo 5
 
**Prazo:** 16/08/2026
 
---
 
## 1. Qual é o papel dos testes automatizados em um Quality Gate?
 
Um Quality Gate é um conjunto de condições de aceite que uma versão do código precisa cumprir antes de avançar no pipeline (merge, build, deploy). Os testes automatizados são a fonte primária de evidência que alimenta esse gate: são eles que geram os dados de execução (quais linhas, instruções e desvios do código rodaram) que uma ferramenta como o JaCoCo transforma em métricas de cobertura, e que o SonarQube depois compara com os limites definidos.
 
Sem testes automatizados, um Quality Gate não tem o que medir — a cobertura ficaria zerada e as condições relacionadas a "confiabilidade do código novo" não poderiam ser avaliadas de forma objetiva. Por isso, na prática, os testes cumprem três papéis dentro do gate:
 
- **Evidência objetiva:** substituem a opinião de quem revisa o código por dados de execução real.
- **Barreira automática:** a cobertura de código pelos testes é uma condição padrão de um quality gate, o que permite ao pipeline falhar automaticamente sem depender de um revisor humano lembrar de checar isso.
- **Foco no código novo:** ferramentas modernas de Quality Gate, como o SonarQube, aplicam o princípio *Clean as You Code* — a filosofia por trás disso é medir sobretudo o código alterado recentemente, e não toda a base histórica de uma vez, cobrando que a cobertura das linhas tocadas na mudança atenda ao limite combinado.
No pipeline deste projeto (`.github/workflows/ci.yml`), os testes automatizados rodam a cada push/PR para `develop` através da task agregadora `qualityGate`, que executa testes, cobertura (JaCoCo), análise estática (Detekt) e estilo (Ktlint) em sequência. O papel do JaCoCo é transformar o resultado desses testes em uma métrica objetiva que decide se o build passa ou não.
 
---
 
## 2. O que cobertura de linhas, instruções e branches mede?
 
O JaCoCo instrumenta o bytecode Java/Kotlin e registra, durante a execução dos testes, quais partes do código foram efetivamente exercitadas. Os contadores mais usados são:
 
| Contador | O que mede | Exemplo prático |
|---|---|---|
| **Instruction (instruções)** | Cada instrução de bytecode individual executada. É a métrica mais granular e menos sensível à formatação do código-fonte. | Uma linha `if (opcao !in 1..6)` gera várias instruções de bytecode (comparação, salto, etc.); cada uma é contada separadamente. |
| **Line (linhas)** | Uma linha de código-fonte é considerada coberta se pelo menos uma instrução dela foi executada. É a métrica mais intuitiva para leitura humana. | A linha `view.exibir("[ERRO] ...")` em `MenuPrincipal.kt` só fica verde se algum teste passar uma opção fora do intervalo 1–6. |
| **Branch (desvios)** | Mede se **todos os caminhos possíveis** de uma decisão (if/else, when, operadores condicionais) foram percorridos — não basta a linha ter rodado, é preciso ter rodado o `true` **e** o `false`. | Em `Nota.kt`, a validação de faixa (0 a 10) tem dois branches: quando o valor é válido e quando lança exceção. Cobrir só o caminho "válido" deixa 50% dos branches daquele `if` sem cobertura. |
 
A diferença prática entre eles é importante: um método pode ter **100% de cobertura de linha** e ainda assim ter branches não testados, porque uma mesma linha pode conter uma condição que nunca foi avaliada nos dois sentidos. É exatamente esse tipo de lacuna que a métrica de branch expõe e que a de linha esconde — por isso o SonarQube e o próprio plugin JaCoCo permitem configurar regras separadas para `INSTRUCTION`, `LINE` e `BRANCH` na verificação de cobertura.
 
O relatório real gerado neste projeto (ver Seção 6) confirma essa diferença na prática: o pacote `controller` tem 78% de cobertura de instrução, mas apenas 41% de cobertura de branch — um número de linha "aceitável" escondendo decisões praticamente não testadas.
 
---
 
## 3. Por que 100% de cobertura não garante testes de qualidade?
 
Cobertura mede **execução**, não **verificação**. Um teste pode passar por uma linha de código sem checar se o resultado produzido por ela está correto — nesse caso, o JaCoCo marca a linha como coberta, mas o teste não pegaria um bug ali.
 
Alguns exemplos concretos usando o próprio projeto analisado:
 
- Em `CalculadoraDeMedia.kt`, um teste que chama `calcularMedia()` e ignora o valor retornado (sem `assertEquals`) cobre 100% da linha, mas não garante que a fórmula da média está certa.
- Em `AlunoRepositoryEmMemoria.kt`, cobrir o método `salvar()` sem testar o caso de um `id` duplicado deixa uma regra de negócio implícita sem verificação, mesmo com a linha "coberta" tecnicamente (se o `if` de duplicidade nem existir, a cobertura de linha bate 100% e a regra continua ausente).
- 100% de cobertura também não pega problemas de **design** ou de **requisitos mal implementados**: se `RelatorioAcademicoService` calcular a situação acadêmica com o limite errado (ex: aprovação a partir de 6 em vez de 7, conforme `docs/arquitetura.md`), um teste que apenas chama o serviço e não confere o valor exato de corte não vai detectar o erro, mesmo cobrindo a linha inteira.
Por isso a documentação de mercado trata cobertura como uma métrica de **risco residual**, não de **qualidade**: ela mostra o que definitivamente **não foi verificado** (cobertura baixa = risco alto), mas cobertura alta não é prova de que o que foi executado foi verificado corretamente. Um Quality Gate bem desenhado combina cobertura com outras condições — como número de bugs novos, code smells e issues de confiabilidade — precisamente porque nenhuma métrica isolada garante qualidade sozinha. Neste projeto, isso é reforçado pela própria configuração do CI: o `qualityGate` não depende só do JaCoCo, mas também do Detekt (code smells / más práticas) e do Ktlint (estilo), combinando três fontes de evidência diferentes.
 
---
 
## 4. Como definir um limite útil sem incentivar testes artificiais?
 
Um limite de cobertura muito alto e aplicado de forma cega tende a gerar o efeito oposto ao desejado: testes "vazios" (sem `assert`), testes que só instanciam objetos para inflar o número, ou exclusão informal de trechos difíceis de testar. Algumas práticas ajudam a evitar isso:
 
1. **Focar em código novo, não no legado inteiro.** É essa a lógica do gate "Sonar way" do SonarQube: as condições focam quase inteiramente em código novo — código adicionado ou alterado desde uma baseline definida — em vez de exigir a correção de toda a base legada de uma vez. Isso evita a pressão de "inflar" cobertura em módulos antigos só para bater um número global.
2. **Usar um fator de tolerância para mudanças pequenas.** O próprio SonarQube ignora, por padrão, condições de cobertura em alterações muito pequenas: as condições de cobertura são ignoradas até que o número de novas linhas a cobrir seja de pelo menos 20. Isso evita que um ajuste de uma linha reprove o pipeline por causa de uma métrica estatisticamente pouco significativa.
3. **Diferenciar o tipo de contador.** Exigir 100% em `LINE` é mais fácil de "gamear" do que exigir uma cobertura razoável (70–80%) em `BRANCH`, porque o branch força a passagem pelos dois lados de uma decisão — é uma medida mais difícil de simular com testes triviais.
4. **Combinar cobertura com revisão de qualidade do teste**, e não só sua existência — por exemplo, mutation testing (fora do escopo do JaCoCo, mas complementar) checa se os testes realmente falham quando o código é alterado propositalmente.
5. **Definir o limite com a equipe, com base no histórico real do projeto**, e não copiar um número "padrão de mercado". Um limite realista costuma ficar entre 70–85% de instrução/linha e 60–75% de branch para código de aplicação — valores acima disso normalmente significam caminhos triviais (getters, data classes) sendo contados junto com regras de negócio.
Neste projeto, os `data class` e `value class` em `model/` (como `Aluno`, `Nota`, `Disciplina`) concentram uma quantidade grande de código gerado automaticamente pelo Kotlin (`equals`, `hashCode`, `toString`, `copy`), que tende a inflar artificialmente a cobertura sem representar risco real — outro motivo para preferir métricas por regra de negócio em vez de um único número global.
 
O limite real adotado pela equipe neste projeto foi **70% de cobertura de linha** (ver Seção 6.1), um valor dentro da faixa recomendada de mercado (70–85%) e compatível com o resultado real medido (78%), o que indica que o limite foi calibrado com folga suficiente para não travar o pipeline por variações pequenas, mas ainda exige evidência real de teste.
 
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
 
**Importante:** na configuração real hoje aplicada em `develop` (ver Seção 6.1), essas exclusões **ainda não foram implementadas tecnicamente** — a regra de cobertura roda sobre o projeto inteiro, sem `excludes`. O projeto passa no limite de 70% mesmo assim porque o peso de `interop`/`Main.kt` (34 linhas de 362) não é grande o suficiente para derrubar a média abaixo do limite — mas isso é sorte de proporção, não uma exclusão deliberada. Fica como recomendação desta pesquisa: aplicar os `excludes` listados acima no `build.gradle.kts`, tornando o número de cobertura mais honesto e menos dependente da proporção atual do projeto.
 
---
 
## 6. Experimento: relatório de cobertura e cenário controlado de reprovação
 
### 6.1 Configuração real aplicada no repositório
 
O JaCoCo já está configurado no `build.gradle.kts` da branch `develop`, junto com Detekt (análise estática) e Ktlint (estilo de código), integrados a uma task agregadora `qualityGate`:
 
```kotlin
jacoco {
    toolVersion = "0.8.14"
}
 
tasks.named<JacocoReport>("jacocoTestReport") {
    dependsOn(tasks.test)
    reports {
        xml.required.set(true)
        html.required.set(true)
        csv.required.set(false)
    }
}
 
tasks.named<JacocoCoverageVerification>("jacocoTestCoverageVerification") {
    dependsOn(tasks.named("jacocoTestReport"))
    violationRules {
        rule {
            limit {
                counter = "LINE"
                value = "COVEREDRATIO"
                minimum = "0.70".toBigDecimal()
            }
        }
    }
}
 
tasks.named("check") {
    dependsOn(
        tasks.named("jacocoTestCoverageVerification"),
        tasks.named("detekt"),
        tasks.named("ktlintCheck"),
    )
}
```
 
A configuração real usa **uma única regra**, de cobertura de `LINE`, com mínimo de **70%**, sem exclusões via `excludes` (ver observação na Seção 5).
 
Comando usado para gerar o relatório real:
 
```bash
./gradlew clean test jacocoTestReport jacocoTestCoverageVerification
```
 
Relatório HTML gerado em `build/reports/jacoco/test/html/index.html`, XML em `build/reports/jacoco/test/jacocoTestReport.xml`.
 
### 6.2 Dados reais do relatório JaCoCo
 
Execução realizada localmente (JDK 17), com o repositório sincronizado com a `develop`:
 
| Pacote | Cobertura Instruções | Cobertura Branches | Linhas perdidas / total |
|---|---|---|---|
| `sistema.alunos` (raiz / `Main.kt`) | 0% | n/a | 23 / 23 |
| `interop` | 0% | n/a | 11 / 11 |
| `view` | 75% | 57% | 31 / 146 |
| `controller` | 78% | 41% | 11 / 57 |
| `repository` | 91% | n/a | 1 / 12 |
| `model` | 97% | 100% | 0 / 40 |
| `service` | 98% | 90% | 0 / 73 |
| **Total** | **80%** | **72%** | **77 / 362 (≈78% cobertas)** |
 
Isso confirma, com dado real, o que uma inspeção manual prévia já indicava: `interop/` e `Main.kt` ficam em 0% de cobertura, `view` e `controller` são os pontos de maior risco residual (branches em 57% e 41%, bem abaixo do restante do projeto), e `model`/`service` estão bem cobertos graças aos testes unitários dedicados.
 
Com o limite real configurado (`minimum = 0.70` sobre `LINE`), o build passa: `BUILD SUCCESSFUL`, pois 78% de cobertura de linha está acima dos 70% exigidos.
 
### 6.3 Cenário controlado de reprovação (executado e comprovado)
 
Para produzir a reprovação exigida pelo experimento, o valor de `minimum` foi temporariamente elevado de `0.70` para `0.98` (edição feita apenas localmente, nunca commitada), forçando o gate a exigir uma cobertura de linha praticamente impossível de bater com os testes atuais:
 
```kotlin
limit {
    counter = "LINE"
    value = "COVEREDRATIO"
    minimum = "0.98".toBigDecimal()
}
```
 
Executando `./gradlew clean test jacocoTestReport jacocoTestCoverageVerification` com esse valor, o build falhou como esperado:
 
```
> Task :jacocoTestCoverageVerification FAILED
[ant:jacocoReport] Rule violated for bundle Quality-Gates: lines covered ratio is 0.78, but expected minimum is 0.98
 
FAILURE: Build failed with an exception.
* What went wrong:
Execution failed for task ':jacocoTestCoverageVerification'.
> A failure occurred while executing org.gradle.internal.jacoco.JacocoCoverageAction
   > Rule violated for bundle Quality-Gates: lines covered ratio is 0.78, but expected minimum is 0.98
 
BUILD FAILED
```
 
Esse resultado confirma, com evidência real, o comportamento documentado oficialmente pelo Gradle: qualquer violação das regras declaradas resulta automaticamente em uma build reprovada quando a tarefa `check` é executada. Após a captura dessa evidência, o valor de `minimum` foi revertido para `0.70` e o build voltou a passar (`BUILD SUCCESSFUL`), confirmando que a reprovação foi causada exclusivamente pelo limite artificial elevado, e não por um problema real no projeto.
 
Esse experimento reforça o ponto da Seção 4: um limite de 98% aplicado ao total do projeto — sem separar código de exemplo/wiring (`interop`, `Main.kt`, hoje ainda sem exclusão configurada) do código de regra de negócio — reprovaria o build por um motivo desproporcional ao risco real do sistema.
 
---
 
## 7. Referências
 
- Gradle. **The JaCoCo Plugin** — documentação oficial. `https://docs.gradle.org/current/userguide/jacoco_plugin.html`
- Gradle. **JacocoCoverageVerification (Gradle DSL)**. `https://docs.gradle.org/current/dsl/org.gradle.testing.jacoco.tasks.JacocoCoverageVerification.html`
- reflectoring.io. **Definitive Guide to the JaCoCo Gradle Plugin**. `https://reflectoring.io/jacoco/`
- SonarSource. **Understanding quality gates | SonarQube Server**. `https://docs.sonarsource.com/sonarqube-server/quality-standards-administration/managing-quality-gates/introduction-to-quality-gates`
- SonarSource. **Quality gates | SonarQube Server 10.8**. `https://docs.sonarsource.com/sonarqube-server/10.8/instance-administration/analysis-functions/quality-gates`
- SonarSource. **Quality standards | SonarQube Server** (fator de tolerância / fudge factor). `https://docs.sonarsource.com/sonarqube-server/instance-administration/analysis-functions/quality-standards`
- QASkills.sh. **SonarQube Quality Gates for Testing & Coverage (2026)**. `https://qaskills.sh/blog/sonarqube-quality-gates-testing-guide-2026`
 