# Fundamentos de Quality Gates

**Responsável:** André Wesley  
**Prazo:** 16/08/2026

## 1. O que é um Quality Gate e qual problema ele resolve?

Um **Quality Gate** (portão de qualidade) é um ponto de decisão do processo de desenvolvimento no qual uma alteração é comparada com critérios objetivos previamente definidos. O resultado normalmente é binário: a alteração **passa** e pode seguir para a próxima etapa, ou **falha** e precisa ser corrigida antes de avançar.

O gate não é uma ferramenta específica. Ele é uma política de decisão que pode ser implementada por ferramentas de integração contínua, análise estática, testes, segurança ou pelas regras da plataforma de hospedagem do código. No SonarQube, por exemplo, um gate pode exigir que o código novo não introduza problemas, que todos os pontos críticos de segurança sejam revisados, que a cobertura do código novo seja de pelo menos 80% e que sua duplicação não ultrapasse 3%. No GitHub, verificações de status obrigatórias e aprovações de revisão podem impedir o merge de uma pull request.

O problema central que o Quality Gate resolve é impedir que uma decisão importante dependa apenas de memória, pressa ou avaliação subjetiva. Sem um gate, o pipeline pode até produzir relatórios de testes, cobertura ou segurança, mas a equipe ainda consegue ignorá-los e integrar uma alteração defeituosa. Ao transformar requisitos mínimos em condições de avanço, o gate oferece feedback rápido e repetível e reduz a chance de regressões chegarem à branch compartilhada ou à produção.

Exemplos:

- bloquear uma pull request se o projeto não compilar;
- bloquear quando qualquer teste automatizado falhar;
- exigir que não existam vulnerabilidades novas de severidade crítica;
- exigir cobertura mínima no código novo;
- exigir ao menos uma aprovação humana antes do merge;
- apenas alertar sobre uma pequena queda de cobertura, sem bloquear, enquanto a equipe calibra o limite.

## 2. Quality Gate, Quality Assurance e revisão de código

Os três conceitos se complementam, mas não são equivalentes.

| Conceito | Escopo | Quem ou o que executa | Resultado típico |
| --- | --- | --- | --- |
| **Quality Assurance (QA)** | Conjunto amplo de atividades planejadas para dar confiança de que os requisitos de qualidade serão atendidos. Inclui prevenção, definição de processos, testes, auditorias, métricas e melhoria contínua. | Toda a organização ou equipe ao longo do ciclo de vida. | Confiança e melhoria do processo e do produto. |
| **Quality Gate** | Ponto de controle dentro desse processo amplo. Compara evidências com critérios de aprovação. | Geralmente automação, regras da plataforma ou uma aprovação formal. | Passa ou falha; pode permitir ou impedir o avanço. |
| **Revisão de código** | Inspeção das mudanças por outra pessoa, com comentários, sugestões, aprovação ou solicitação de alterações. | Desenvolvedor, mantenedor ou especialista. | Avaliação contextual e feedback humano. |

Assim, **QA é a estratégia abrangente**, **o gate é o mecanismo de decisão** e **a revisão de código é uma das práticas que pode alimentar ou compor um gate**. Um gate automático identifica com consistência falhas que podem ser expressas como regras; a revisão humana avalia aspectos difíceis de automatizar, como clareza da solução, adequação ao domínio, decisões arquiteturais, legibilidade e possíveis requisitos ausentes.

A revisão humana também só bloqueia efetivamente o merge se a plataforma estiver configurada para exigir aprovação. No GitHub, um simples comentário ou uma solicitação de alterações pode ser apenas informativo se não houver ruleset ou regra de proteção de branch correspondente.

## 3. Critérios impeditivos e não impeditivos

Um critério **impeditivo** (blocking) reprova o gate e interrompe o fluxo até que a causa seja corrigida, aceita como exceção ou formalmente dispensada. Deve proteger um requisito mínimo e relevante, produzir resultado suficientemente confiável e indicar uma ação de correção.

Critérios impeditivos comuns:

- **compilação:** nenhum erro de compilação;
- **testes:** 100% dos testes obrigatórios aprovados;
- **qualidade do código novo:** nenhum bug ou problema novo acima da severidade definida;
- **segurança:** nenhuma vulnerabilidade nova crítica ou alta e todos os hotspots de segurança revisados;
- **cobertura:** cobertura do código novo igual ou superior ao limite acordado, em vez de usar somente a média de todo o projeto;
- **duplicação:** percentual de duplicação do código novo abaixo do limite;
- **revisão:** número mínimo de aprovações e ausência de solicitações de alteração pendentes;
- **integridade do fluxo:** branch atualizada, ausência de conflitos e verificações obrigatórias concluídas com sucesso.

Um critério **não impeditivo** (non-blocking) gera aviso ou informação, mas não impede a próxima etapa. É adequado para métricas ainda em calibração, dívida técnica legada, tendências de longo prazo ou achados de baixa confiança. Exemplos: aviso sobre complexidade crescente, queda pequena de cobertura, code smell de baixa severidade ou vulnerabilidade cuja ferramenta ainda produz muitos falsos positivos.

Nem toda métrica deve virar gate. Frequência de deploy, lead time e taxa de falha de mudanças, por exemplo, são métricas importantes de desempenho de entrega segundo a DORA, mas normalmente servem para orientar melhoria sistêmica. Usá-las para bloquear uma única PR pode incentivar manipulação da métrica e não representar a qualidade daquela mudança.

Uma política equilibrada começa com poucos critérios indispensáveis, aplica limites preferencialmente ao **código novo**, registra exceções com justificativa e revê os limiares com dados históricos.

## 4. Benefícios, limitações e falsos positivos

### Benefícios

- **feedback rápido:** o autor descobre problemas perto do momento em que foram introduzidos;
- **consistência:** a mesma regra é aplicada a todas as mudanças;
- **prevenção de regressões:** falhas conhecidas deixam de chegar à branch de integração;
- **transparência:** a equipe sabe por que uma PR passou ou falhou;
- **rastreabilidade:** resultados do pipeline e decisões de revisão ficam registrados;
- **qualidade incorporada ao fluxo:** testes e segurança deixam de ser uma etapa tardia e passam a acompanhar a entrega contínua;
- **redução de risco:** somente artefatos que atingem o nível mínimo seguem para integração ou implantação.

A pesquisa da DORA relaciona integração contínua, testes automatizados e feedback rápido a entregas mais estáveis e de maior qualidade. O benefício, porém, vem da combinação de práticas técnicas e culturais, e não da simples presença de uma ferramenta.

### Limitações

- um gate verifica apenas o que foi transformado em critério mensurável;
- testes incompletos podem passar mesmo quando existe um defeito não coberto;
- cobertura alta indica execução de linhas ou ramos, não necessariamente bons testes;
- limites inadequados podem bloquear mudanças válidas ou permitir mudanças ruins;
- pipelines lentos reduzem a velocidade do feedback e estimulam tentativas de contornar o processo;
- regras desatualizadas podem não refletir o risco atual do produto;
- falhas de infraestrutura, indisponibilidade de serviços e testes instáveis podem reprovar uma alteração correta;
- automação não compreende integralmente intenção de negócio, arquitetura e experiência do usuário.

### Falsos positivos e falsos negativos

Um **falso positivo** ocorre quando a ferramenta informa uma violação que, após análise contextual, não representa um defeito ou risco real. Isso pode acontecer em análise estática por falta de contexto, em scanners de dependência por uma vulnerabilidade não alcançável ou em testes instáveis que falham sem mudança funcional. Falsos positivos frequentes geram fadiga de alertas, atrasos e perda de confiança no gate.

Um **falso negativo** é o contrário: o gate aprova, mas um problema real não foi detectado. Ele pode ocorrer porque não havia teste para o cenário, porque a regra estava desativada ou porque a métrica escolhida não representava o risco.

Para reduzir esses riscos, a equipe deve:

- aplicar gates mais rigorosos aos achados de alta severidade e alta confiança;
- revisar manualmente achados ambíguos;
- manter testes determinísticos, rápidos e isolados;
- permitir exceções justificadas, temporárias, auditáveis e com responsável;
- acompanhar a taxa de falsos positivos e recalibrar regras e limites;
- combinar automação com revisão humana e testes exploratórios;
- preferir condições sobre código novo para não paralisar a evolução por causa de dívida legada.

## 5. Relação com CI/CD e DevOps

**Integração Contínua (CI)** é a prática de integrar mudanças com frequência e obter feedback automático por build e testes. O Quality Gate usa as evidências produzidas pela CI para tomar a decisão de aceitar ou rejeitar uma mudança. A CI executa as verificações; o gate interpreta os resultados segundo a política do projeto.

Na **Entrega ou Implantação Contínua (CD)**, gates também podem existir entre ambientes. Testes de aceitação, verificação de segurança, observabilidade, aprovação manual ou regras de proteção do ambiente podem controlar se um artefato já validado será promovido para homologação ou produção.

Em **DevOps**, Quality Gates concretizam a responsabilidade compartilhada por qualidade, segurança e operação. Desenvolvimento, testes e operações definem juntos quais riscos precisam bloquear o fluxo. O objetivo não é criar burocracia, mas automatizar feedback e manter o software em estado potencialmente entregável. Gates excessivos, lentos ou sem relação com risco contrariam esse objetivo; por isso, o processo deve ser continuamente medido e aperfeiçoado.

Fluxo simplificado:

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

O repositório é uma aplicação Kotlin/JVM e possui um workflow GitHub Actions em `.github/workflows/ci.yml`. Em pushes e pull requests direcionados a `develop`, o job **Pipeline CI** usa Ubuntu, configura o JDK 17 e executa:

```bash
./gradlew clean test build --no-daemon
```

Os critérios atualmente observáveis são:

| Critério do projeto | Natureza atual | Por que pode bloquear uma PR |
| --- | --- | --- |
| **Compilação com Kotlin/JVM e JDK 17** | Automático no job `build`. | Código que não compila não gera um artefato utilizável; o Gradle encerra com erro e o check do GitHub Actions falha. |
| **Testes automatizados** | Automático pelas tarefas `test` e `build`. | Uma asserção com falha ou erro de execução faz a tarefa falhar, indicando regressão ou comportamento diferente do esperado. |
| **Build completo** | Automático pela tarefa `build`. | Valida o ciclo de montagem e as verificações ligadas ao lifecycle do Gradle; uma tarefa obrigatória malsucedida resulta em build sem sucesso. |
| **Execução limpa** | Automático por `clean`. | Elimina a dependência de artefatos antigos e aumenta a confiança de que o resultado pode ser reproduzido em um ambiente novo. |
| **Conclusão em até 10 minutos** | Automático pelo `timeout-minutes: 10`. | Evita jobs indefinidamente presos e limita o tempo de feedback; exceder o limite encerra o job como falha. |
| **Revisão de outro integrante** | Regra de processo descrita no `README.md` e em `CONTRIBUTING.md`. | A revisão encontra problemas contextuais que build e testes não detectam. Ela só se torna bloqueio técnico se `develop` exigir aprovações por proteção de branch ou ruleset. |
| **PR direcionada a `develop` e sem envio direto às branches compartilhadas** | Regra de fluxo documentada. | Preserva o ponto de integração e garante a execução do workflow no evento `pull_request` para `develop`; sua imposição técnica também depende das regras da branch. |

Portanto, é importante distinguir **verificação executada** de **bloqueio de merge configurado**. O workflow produz um status de sucesso ou falha. Para garantir que uma PR não seja integrada quando o job falhar, `develop` deve ter uma regra que exija o status **Pipeline CI**. Da mesma forma, a orientação de aguardar revisão somente é um gate obrigatório quando a branch exige o número mínimo de aprovações. Na consulta realizada em 16/08/2026, a API pública do repositório não apresentou ruleset aplicável a `develop`; logo, esses controles estão documentados, mas sua imposição automática ainda precisa ser configurada.

O experimento pode evoluir gradualmente com análise estática, cobertura e segurança. Os limites devem ser definidos depois de medir a linha de base, dando preferência ao código novo. Um conjunto inicial razoável seria: compilação e testes sempre impeditivos; cobertura e análise estática inicialmente informativas; depois, quando estabilizadas, ausência de novos problemas críticos, revisão de hotspots e cobertura mínima do código novo como impeditivos.

## 7. Parte da apresentação — roteiro resumido

**Slide 1 — Conceito e problema**

Quality Gate é um ponto de decisão baseado em critérios objetivos. Ele transforma resultados de testes e análises em uma regra de avanço e evita que erros conhecidos sejam integrados por pressa ou inconsistência.

**Slide 2 — Conceitos complementares**

QA é a estratégia ampla de garantia da qualidade; revisão de código é a análise humana da mudança; Quality Gate é a decisão de passa/falha que pode usar tanto verificações automáticas quanto aprovações humanas.

**Slide 3 — Blocking e non-blocking**

Compilação quebrada, teste com falha e vulnerabilidade crítica são bons candidatos a bloqueio. Tendências, dívida legada e alertas ainda não calibrados devem começar como informativos.

**Slide 4 — Benefícios e limites**

Gates entregam feedback rápido, consistência e rastreabilidade. Não substituem bons testes nem julgamento humano e podem produzir falsos positivos, por isso precisam de revisão e calibração contínuas.

**Slide 5 — Nosso experimento**

O GitHub Actions executa uma build limpa, testes e build completo com JDK 17 nas PRs para `develop`. A próxima etapa de governança é tornar o status do pipeline e a aprovação humana regras obrigatórias da branch e, depois, adicionar métricas de código novo.

## Referências

Todas as fontes abaixo foram efetivamente utilizadas na elaboração desta página:

1. [SonarSource — Understanding quality gates](https://docs.sonarsource.com/sonarqube/latest/user-guide/quality-gates/): conceito, condições de gate, foco em código novo, cobertura, duplicação e hotspots de segurança.
2. [GitHub Docs — About pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews): finalidade da revisão, tipos de decisão e condição para uma solicitação de mudanças bloquear o merge.
3. [GitHub Docs — Managing and standardizing pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/managing-and-standardizing-pull-requests): proteção de branches, aprovações e verificações de status obrigatórias.
4. [GitHub Docs — Troubleshooting required status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks): funcionamento e limitações de checks obrigatórios.
5. [GitHub Docs — Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments): gates de implantação, revisores obrigatórios e regras de proteção de ambientes.
6. [DORA — Continuous integration](https://dora.dev/capabilities/continuous-integration/): integração frequente, builds e testes automáticos, feedback rápido e estabilidade.
7. [DORA — Continuous delivery](https://dora.dev/capabilities/continuous-delivery/): entrega segura, sustentável e com qualidade incorporada ao ciclo de vida.
8. [DORA — Test automation](https://dora.dev/capabilities/test-automation/): testes contínuos, rápidos e confiáveis no pipeline.
9. [DORA — Software delivery performance metrics](https://dora.dev/guides/dora-metrics/): distinção entre métricas de desempenho do fluxo e critérios adequados a uma mudança individual.
10. [ISTQB — Standard Glossary of Terms Used in Software Testing, versão 3.3](https://api.glossary.istqb.org/storage/help/R0uz58NqLzUz48LVUuyGSF76NFj4LHQazSs0GlNS.pdf): definição de Quality Assurance e conceitos de qualidade.
11. [Gradle User Manual — Organizing Tasks](https://docs.gradle.org/current/userguide/organizing_tasks.html): tarefas de lifecycle `build` e `check` e sua relação com testes e verificações de qualidade.
12. [Gradle User Manual — Base Plugin](https://docs.gradle.org/current/userguide/base_plugin.html): papel das tarefas `clean`, `check` e `assemble` no ciclo de build.
