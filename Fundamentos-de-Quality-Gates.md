# Fundamentos de Quality Gates

**Responsável:** André Wesley  
**Prazo:** 16/08/2026

## 1. O que é um Quality Gate e qual problema ele resolve?

Um **Quality Gate** (portão de qualidade) funciona como um ponto de controle dentro do processo de desenvolvimento. Antes que uma alteração avance para a próxima etapa, ela é comparada com alguns critérios de qualidade definidos pela equipe.

Na prática, o resultado costuma ser simples: a alteração **passa** pelo gate e pode continuar no fluxo ou **falha** e precisa ser corrigida antes de avançar.

É importante destacar que um Quality Gate não é uma ferramenta específica. Ele representa uma **regra de decisão**, que pode ser aplicada com a ajuda de ferramentas de integração contínua, testes automatizados, análise estática, segurança ou até mesmo pelas próprias configurações da plataforma onde o código está hospedado.

No SonarQube, por exemplo, é possível configurar um Quality Gate para verificar se o código novo introduziu problemas, se os pontos críticos de segurança foram revisados, se existe uma cobertura mínima de testes e se a quantidade de código duplicado permanece dentro do limite definido. No GitHub, verificações obrigatórias do pipeline e aprovações de revisão também podem ser configuradas para impedir o merge de uma pull request.

O principal problema que o Quality Gate busca resolver é evitar que decisões importantes sobre qualidade dependam apenas da memória, da pressa ou da avaliação subjetiva de quem está desenvolvendo.

Sem um gate, o pipeline pode gerar relatórios de testes, cobertura ou segurança, mas nada impede que esses resultados sejam ignorados e que uma alteração problemática seja integrada. Quando esses requisitos mínimos passam a ser condições para continuar o fluxo, o processo se torna mais previsível e repetível, além de permitir que problemas sejam encontrados mais cedo.

Alguns exemplos de Quality Gates são:

- bloquear uma pull request caso o projeto não compile;
- bloquear a alteração quando algum teste automatizado falhar;
- impedir a entrada de novas vulnerabilidades de severidade crítica;
- exigir uma cobertura mínima de testes no código novo;
- exigir pelo menos uma aprovação humana antes do merge;
- gerar apenas um alerta quando houver uma pequena queda de cobertura, sem bloquear a PR enquanto a equipe ainda estiver ajustando o limite.

## 2. Quality Gate, Quality Assurance e revisão de código

Apesar de estarem relacionados, **Quality Gate**, **Quality Assurance** e **revisão de código** não representam a mesma coisa.

| Conceito | Escopo | Quem ou o que executa | Resultado típico |
| --- | --- | --- | --- |
| **Quality Assurance (QA)** | Conjunto amplo de atividades planejadas para aumentar a confiança de que os requisitos de qualidade serão atendidos. Envolve prevenção, definição de processos, testes, auditorias, métricas e melhoria contínua. | A equipe ou organização durante todo o ciclo de desenvolvimento. | Maior confiança e melhoria do processo e do produto. |
| **Quality Gate** | Ponto de controle dentro desse processo. Analisa evidências e compara os resultados com critérios definidos previamente. | Normalmente automações, regras da plataforma ou alguma aprovação formal. | A alteração passa ou falha, podendo avançar ou ser bloqueada. |
| **Revisão de código** | Análise das alterações feitas por outro integrante da equipe, que pode comentar, sugerir melhorias, aprovar ou solicitar mudanças. | Desenvolvedor, mantenedor ou especialista. | Avaliação contextual e feedback humano. |

De forma resumida, podemos entender que **QA é a estratégia mais ampla de qualidade**, enquanto **o Quality Gate é um mecanismo de decisão dentro dessa estratégia**. A **revisão de código**, por sua vez, é uma das práticas que pode fornecer informações para um gate ou até fazer parte dele.

A automação é muito eficiente para encontrar problemas que conseguem ser expressos por regras, como erros de compilação, falhas de testes, vulnerabilidades conhecidas ou cobertura insuficiente.

Já a revisão humana consegue perceber questões mais difíceis de automatizar, como clareza da solução, legibilidade, decisões de arquitetura, adequação ao domínio do problema e até requisitos que podem ter sido esquecidos.

Também é importante lembrar que uma revisão humana só bloqueia de fato o merge quando a plataforma está configurada para exigir essa aprovação. No GitHub, por exemplo, comentários ou solicitações de alteração podem ser apenas informativos caso não exista uma regra de proteção de branch ou um ruleset exigindo a aprovação.

## 3. Critérios impeditivos e não impeditivos

Nem toda métrica observada pelo projeto precisa impedir uma entrega. Por isso, os critérios de um Quality Gate podem ser divididos entre **impeditivos** e **não impeditivos**.

Um critério **impeditivo (blocking)** faz o gate falhar e interrompe o fluxo até que o problema seja corrigido ou que exista uma exceção formalmente aceita.

Esse tipo de critério deve estar relacionado a algo realmente importante para o projeto e, de preferência, produzir um resultado confiável e deixar claro o que precisa ser corrigido.

Alguns critérios impeditivos comuns são:

- **compilação:** nenhum erro de compilação;
- **testes:** 100% dos testes considerados obrigatórios devem passar;
- **qualidade do código novo:** nenhum bug ou problema novo acima da severidade definida pela equipe;
- **segurança:** nenhuma vulnerabilidade nova considerada crítica ou alta e revisão dos hotspots de segurança;
- **cobertura:** cobertura do código novo igual ou superior ao limite definido pelo projeto, evitando olhar apenas para a média de todo o código;
- **duplicação:** percentual de código duplicado abaixo do limite estabelecido;
- **revisão:** quantidade mínima de aprovações e ausência de solicitações de mudança ainda pendentes;
- **integridade do fluxo:** branch atualizada, sem conflitos e com todas as verificações obrigatórias concluídas com sucesso.

Já um critério **não impeditivo (non-blocking)** gera um aviso ou fornece alguma informação para a equipe, mas não impede que a alteração continue no fluxo.

Esse tipo de verificação é útil principalmente quando uma métrica ainda está sendo calibrada, quando existe dívida técnica acumulada no projeto ou quando determinada ferramenta ainda apresenta resultados com baixa confiança.

Alguns exemplos seriam um aviso de aumento de complexidade, uma pequena redução na cobertura, um *code smell* de baixa severidade ou uma vulnerabilidade detectada por uma ferramenta que ainda apresenta muitos falsos positivos.

Também é importante evitar transformar qualquer métrica em um gate. Métricas como frequência de deploy, lead time e taxa de falha de mudanças, por exemplo, são bastante úteis para avaliar o desempenho do processo de entrega, como mostrado pela DORA, mas não necessariamente representam a qualidade de uma PR específica.

Tentar utilizá-las diretamente como condição para bloquear uma pull request pode inclusive incentivar a equipe a otimizar a métrica em vez de resolver o problema real.

Por isso, uma política de Quality Gates equilibrada tende a começar com poucos critérios realmente importantes, aplicar limites principalmente sobre o **código novo**, registrar exceções quando forem necessárias e ajustar os limites conforme o projeto acumula dados e experiência.

## 4. Benefícios, limitações e falsos positivos

### Benefícios

A adoção de Quality Gates pode trazer vários benefícios para o fluxo de desenvolvimento:

- **feedback rápido:** o desenvolvedor consegue descobrir problemas próximo do momento em que foram introduzidos;
- **consistência:** os mesmos critérios são aplicados a todas as alterações;
- **prevenção de regressões:** erros já conhecidos têm menos chance de chegar à branch de integração;
- **transparência:** fica mais fácil entender por que uma pull request passou ou falhou;
- **rastreabilidade:** resultados dos pipelines e decisões tomadas durante as revisões ficam registrados;
- **qualidade incorporada ao processo:** testes e segurança deixam de aparecer apenas no final do desenvolvimento e passam a acompanhar continuamente as entregas;
- **redução de risco:** apenas alterações que atingem os requisitos mínimos definidos pelo projeto seguem para integração ou implantação.

Os estudos da DORA relacionam práticas como integração contínua, testes automatizados e ciclos rápidos de feedback com melhores resultados de entrega de software. Porém, esses benefícios não aparecem apenas por instalar uma ferramenta. Eles dependem da combinação entre processos, automação e práticas adotadas pela própria equipe.

### Limitações

Quality Gates também possuem limitações.

Entre as principais estão:

- um gate só consegue verificar aquilo que foi transformado em um critério mensurável;
- uma suíte de testes incompleta pode passar mesmo que ainda exista um defeito no sistema;
- uma cobertura alta significa que determinada quantidade de linhas ou ramos foi executada, mas não garante que os testes tenham boa qualidade;
- limites definidos de forma inadequada podem bloquear alterações corretas ou permitir alterações problemáticas;
- pipelines muito demorados aumentam o tempo de feedback e podem fazer a equipe procurar maneiras de contornar o processo;
- regras antigas podem deixar de representar os riscos atuais do projeto;
- falhas de infraestrutura, serviços indisponíveis ou testes instáveis podem fazer uma alteração correta ser reprovada;
- a automação não consegue compreender completamente questões como intenção de negócio, arquitetura ou experiência do usuário.

### Falsos positivos e falsos negativos

Um **falso positivo** acontece quando uma ferramenta aponta um problema, mas, depois de analisar o contexto, percebe-se que aquilo não representa um defeito ou risco real.

Isso pode acontecer, por exemplo, quando uma análise estática não possui contexto suficiente para interpretar o código, quando um scanner de dependências identifica uma vulnerabilidade que não pode ser alcançada pela aplicação ou quando um teste instável falha sem que tenha ocorrido uma mudança funcional.

Quando isso acontece com muita frequência, surge a chamada **fadiga de alertas**: a equipe começa a perder confiança nas verificações e pode passar a ignorar até alertas realmente importantes.

O **falso negativo** representa a situação contrária. O gate aprova uma alteração, mas um problema real não foi identificado.

Isso pode acontecer porque não existia um teste para determinado cenário, porque alguma regra estava desativada ou simplesmente porque a métrica escolhida não representava corretamente aquele risco.

Para diminuir esses problemas, algumas práticas podem ser adotadas:

- aplicar critérios mais rigorosos principalmente em problemas de alta severidade e alta confiança;
- revisar manualmente resultados que dependam muito do contexto;
- manter testes determinísticos, rápidos e isolados;
- permitir exceções justificadas, temporárias, auditáveis e com um responsável definido;
- acompanhar a quantidade de falsos positivos e ajustar as regras quando necessário;
- combinar automação com revisão humana e testes exploratórios;
- priorizar critérios aplicados ao código novo, evitando que toda a evolução do projeto seja bloqueada por dívida técnica antiga.

## 5. Relação com CI/CD e DevOps

Os Quality Gates estão diretamente relacionados às práticas de **CI/CD e DevOps**.

A **Integração Contínua (CI)** busca integrar alterações com frequência e fornecer feedback automático utilizando processos como compilação e testes.

Dentro desse fluxo, a CI é responsável por **executar as verificações**, enquanto o Quality Gate utiliza os resultados dessas verificações para decidir se a alteração está ou não dentro do padrão de qualidade definido pelo projeto.

Ou seja, o pipeline pode informar que três testes falharam. O gate é a regra que determina que, se algum teste obrigatório falhar, aquela alteração não pode ser integrada.

Na **Entrega Contínua ou Implantação Contínua (CD)**, os gates também podem aparecer entre diferentes ambientes.

Um artefato pode, por exemplo, passar pela compilação e pelos testes, mas ainda precisar cumprir testes de aceitação, verificações de segurança, critérios de observabilidade ou uma aprovação manual antes de ser enviado para homologação ou produção.

Dentro da cultura **DevOps**, os Quality Gates ajudam a transformar a qualidade, segurança e operação em responsabilidades compartilhadas.

Desenvolvimento, testes e operações podem definir juntos quais riscos são graves o suficiente para interromper uma entrega.

A intenção não deve ser aumentar a burocracia, mas garantir feedback rápido e manter o software em uma condição segura para entrega. Por isso, gates muito lentos, numerosos ou sem relação clara com os riscos do projeto acabam indo contra esse objetivo e precisam ser constantemente avaliados e ajustados.

Um fluxo simplificado pode ser representado da seguinte forma:

```text
commit/PR
   ↓
pipeline de CI (compilação, testes, análises)
   ↓
Quality Gate ── falhou → feedback e correção
   ↓ passou
revisão/aprovação humana
   ↓
merge e etapas de CD
```

## 6. Aplicação ao experimento deste projeto

No projeto analisado, o repositório utiliza **Kotlin/JVM** e possui um workflow do GitHub Actions localizado em `.github/workflows/ci.yml`.

Em pushes e pull requests direcionados à branch `develop`, o job chamado **Pipeline CI** utiliza Ubuntu, configura o **JDK 17** e executa o seguinte comando:

```bash
./gradlew clean test build --no-daemon
```

A partir desse pipeline e das regras documentadas pelo projeto, é possível identificar os seguintes critérios:

| Critério do projeto | Natureza atual | Por que pode bloquear uma PR |
| --- | --- | --- |
| **Compilação com Kotlin/JVM e JDK 17** | Automático no job `build`. | Um código que não compila não consegue gerar um artefato utilizável. Nesse caso, o Gradle termina a execução com erro e o check do GitHub Actions falha. |
| **Testes automatizados** | Automático pelas tarefas `test` e `build`. | Caso uma asserção falhe ou ocorra algum erro durante os testes, a tarefa também falha. Isso pode indicar uma regressão ou comportamento diferente do esperado. |
| **Build completo** | Automático pela tarefa `build`. | O `build` valida o ciclo de montagem e as verificações ligadas ao lifecycle do Gradle. Se alguma tarefa obrigatória falhar, o build não é concluído com sucesso. |
| **Execução limpa** | Automático por `clean`. | Remove artefatos produzidos anteriormente e ajuda a garantir que o resultado não depende de arquivos de builds antigos, aumentando a confiança na reprodutibilidade. |
| **Conclusão em até 10 minutos** | Automático pelo `timeout-minutes: 10`. | Impede que um job fique preso indefinidamente e limita o tempo de feedback. Caso ultrapasse esse limite, a execução é encerrada como falha. |
| **Revisão de outro integrante** | Regra de processo descrita no `README.md` e em `CONTRIBUTING.md`. | A revisão pode identificar problemas de contexto que os testes e o build não conseguem detectar. Porém, ela só funciona como bloqueio técnico quando `develop` exige aprovações por proteção de branch ou ruleset. |
| **PR direcionada a `develop` e sem envio direto às branches compartilhadas** | Regra de fluxo documentada. | Mantém `develop` como ponto controlado de integração e garante que o workflow seja executado no evento `pull_request` direcionado a essa branch. A imposição técnica dessa regra também depende da configuração da branch. |

Um ponto importante no experimento é diferenciar uma **verificação executada** de um **bloqueio de merge realmente configurado**.

O GitHub Actions consegue executar o pipeline e produzir um resultado de sucesso ou falha. Porém, para garantir que uma PR não seja integrada quando esse pipeline falhar, a branch `develop` precisa possuir uma regra exigindo que o status **Pipeline CI** seja aprovado antes do merge.

O mesmo vale para a revisão de código. Embora o projeto possa orientar que toda PR seja revisada, essa revisão só se torna um Quality Gate obrigatório quando a configuração da branch exige uma quantidade mínima de aprovações.

Na consulta realizada em **16/08/2026**, a API pública do repositório não apresentou um ruleset aplicável à branch `develop`. Dessa forma, esses controles estão documentados como parte do processo, mas sua imposição automática ainda precisa ser configurada.

Como evolução do experimento, outros critérios podem ser adicionados aos poucos, como **análise estática, cobertura de testes e verificações de segurança**.

O ideal é primeiro medir a situação atual do projeto e definir uma linha de base antes de transformar essas métricas em critérios impeditivos.

Uma estratégia inicial seria manter **compilação e testes sempre como critérios impeditivos**, enquanto cobertura e análise estática começariam apenas como informações ou alertas.

Depois que essas ferramentas e seus limites estiverem mais estáveis, o gate poderia evoluir para bloquear, por exemplo:

- novos problemas críticos;
- hotspots de segurança ainda não revisados;
- cobertura do código novo abaixo do limite definido.

Dessa forma, o Quality Gate cresce junto com o projeto sem criar bloqueios excessivos logo no início.

## Referências

As referências abaixo foram utilizadas para fundamentar os conceitos apresentados e priorizam documentação oficial e fontes reconhecidas na área:

1. [SonarSource — Quality Gates](https://docs.sonarsource.com/sonarqube-server/2025.1/instance-administration/analysis-functions/quality-gates)  
   Documentação oficial sobre funcionamento dos Quality Gates, condições de aprovação e aplicação de critérios sobre código novo.

2. [SonarSource — Clean as You Code](https://docs.sonarsource.com/sonarqube-server/10.8/instance-administration/analysis-functions/quality-gates)  
   Apresenta a abordagem de aplicar critérios de qualidade principalmente ao código novo, incluindo problemas, segurança, cobertura e duplicação.

3. [GitHub Docs — About pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)  
   Explica o funcionamento das revisões de pull requests, aprovações e solicitações de alterações.

4. [GitHub Docs — About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)  
   Documenta como branches protegidas podem exigir revisões, verificações de status e outras condições antes do merge.

5. [GitHub Docs — Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)  
   Descreve as regras disponíveis em rulesets, incluindo a exigência de verificações de CI antes da integração.

6. [GitHub Docs — Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)  
   Explica o comportamento e algumas limitações das verificações de status obrigatórias.

7. [GitHub Docs — Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)  
   Referência sobre ambientes, aprovações e regras de proteção que podem atuar como gates durante processos de implantação.

8. [DORA — Continuous Integration](https://dora.dev/capabilities/continuous-integration/)  
   Discute integração frequente, automação, pequenos lotes de mudanças e ciclos rápidos de feedback.

9. [DORA — Continuous Delivery](https://dora.dev/capabilities/continuous-delivery/)  
   Apresenta os princípios de entrega contínua e da capacidade de disponibilizar mudanças de maneira rápida, segura e sustentável.

10. [DORA — Test Automation](https://dora.dev/capabilities/test-automation/)  
    Aborda a importância de testes automatizados rápidos e confiáveis executados continuamente no pipeline.

11. [DORA — Software Delivery Performance Metrics](https://dora.dev/guides/dora-metrics/)  
    Apresenta métricas utilizadas para avaliar velocidade e estabilidade do processo de entrega de software.

12. [ISTQB — Standard Glossary of Terms Used in Software Testing, versão 3.3](https://api.glossary.istqb.org/storage/help/R0uz58NqLzUz48LVUuyGSF76NFj4LHQazSs0GlNS.pdf)  
    Utilizado como referência para conceitos relacionados a Quality Assurance, testes e qualidade de software.

13. [Gradle User Manual — Organizing Tasks](https://docs.gradle.org/current/userguide/organizing_tasks.html)  
    Documentação sobre tarefas de lifecycle do Gradle, incluindo `build`, `assemble` e `check`.

14. [Gradle User Manual — Command-Line Interface](https://docs.gradle.org/current/userguide/command_line_interface.html)  
    Complementa a documentação sobre a execução das tarefas e dependências utilizadas durante o processo de build.