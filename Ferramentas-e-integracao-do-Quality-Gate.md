# Ferramentas e integração do Quality Gate

**Responsável:** Leôncio Ferreira  
**Prazo:** 16/08/2026

## Visão geral

O projeto combina verificações locais, integração contínua e análise remota. Nenhuma ferramenta isolada comprova qualidade; cada uma cobre riscos diferentes e todas alimentam a decisão de permitir ou bloquear uma mudança.

```text
push/PR para develop
        ↓
GitHub Actions — JDK 17 e Gradle Wrapper
        ↓
qualityGate
 ├── build e testes
 ├── JaCoCo ≥ 70%
 ├── Detekt
 └── ktlint
        ↓
relatórios como artifacts
        ↓
SonarQube Cloud + Quality Gate remoto
```

## GitHub Actions

O workflow `.github/workflows/ci.yml` executa em pushes e pull requests direcionados a `develop`. O job **Quality Gate** usa JDK 17 e executa:

```bash
./gradlew clean qualityGate --continue --no-daemon
```

`--continue` não transforma falhas em sucesso. Ele permite coletar mais resultados antes de o Gradle retornar a reprovação.

Os relatórios são publicados como artifacts com `if: always()`. O Sonar é executado somente quando `SONAR_TOKEN`, `SONAR_PROJECT_KEY` e `SONAR_ORGANIZATION` estão disponíveis.

## JaCoCo

O JaCoCo instrumenta as classes durante os testes e produz métricas de execução. O projeto gera HTML para leitura humana e XML para o SonarQube Cloud.

O critério impeditivo atual é cobertura global de linhas igual ou superior a 70%:

```kotlin
counter = "LINE"
value = "COVEREDRATIO"
minimum = "0.70".toBigDecimal()
```

Cobertura não mede a qualidade das asserções nem garante que todos os requisitos foram testados. O limite funciona como sinal mínimo, não como prova de ausência de defeitos.

## Detekt

O Detekt realiza análise estática do código Kotlin e identifica ocorrências como números mágicos, exceções genéricas, funções complexas e problemas de manutenção.

O arquivo `config/detekt/baseline.xml` registra problemas preexistentes. Ele permite adoção incremental: ocorrências conhecidas permanecem como dívida, enquanto novas ocorrências reprovam o gate.

O baseline não deve ser regenerado automaticamente quando uma PR falha. Alterá-lo exige revisão, justificativa e rastreabilidade, pois pode esconder regressões.

## ktlint

O ktlint verifica regras objetivas de estilo Kotlin. O comando de validação é:

```bash
./gradlew ktlintCheck
```

O comando `ktlintFormat` corrige automaticamente parte das ocorrências. O arquivo `config/ktlint/baseline.xml` preserva a adoção incremental do código existente.

Detekt e ktlint podem se sobrepor em algumas regras de estilo. Neste projeto, ambos são mantidos porque o ktlint é especializado em formatação, enquanto o Detekt cobre também problemas de design e manutenção.

## SonarQube Cloud

Para a justificativa da escolha entre o servidor self-managed e o serviço hospedado, consulte [SonarQube e SonarQube Cloud](SonarQube-e-SonarQube-Cloud). A página também documenta o login pelo GitHub, a importação do repositório, o plano Free e a configuração segura das chaves.

O scanner Gradle envia fontes, testes e o XML do JaCoCo para `https://sonarcloud.io`. O parâmetro `sonar.qualitygate.wait=true` faz o scanner aguardar o resultado remoto e reprovar a etapa quando o Quality Gate falha.

Configuração no GitHub:

| Tipo | Nome | Finalidade |
| --- | --- | --- |
| Secret | `SONAR_TOKEN` | Autentica a análise; nunca deve ser exposto. |
| Variable | `SONAR_PROJECT_KEY` | Identifica o projeto no Sonar. |
| Variable | `SONAR_ORGANIZATION` | Identifica a organização no Sonar. |

O Quality Gate padrão do Sonar concentra-se no código novo. Condições de cobertura e duplicação podem ser ignoradas quando a alteração possui menos de 20 linhas relevantes, evitando resultados desproporcionais em mudanças muito pequenas.

## Tarefas Gradle

| Tarefa | Responsabilidade |
| --- | --- |
| `test` | Executa os testes automatizados. |
| `jacocoTestReport` | Gera relatórios HTML e XML. |
| `jacocoTestCoverageVerification` | Aplica o mínimo de 70%. |
| `detekt` | Executa análise estática Kotlin. |
| `ktlintCheck` | Verifica formatação e estilo. |
| `sonar` | Envia a análise ao SonarQube Cloud. |
| `qualityGate` | Agrega build e verificações locais. |

## Critérios impeditivos e informativos

| Resultado | Tratamento atual |
| --- | --- |
| Erro de compilação | Impeditivo |
| Teste reprovado | Impeditivo |
| Cobertura global abaixo de 70% | Impeditivo |
| Nova violação Detekt fora do baseline | Impeditivo |
| Nova violação ktlint fora do baseline | Impeditivo |
| Quality Gate remoto reprovado | Impeditivo no job; requer status check obrigatório para impedir tecnicamente o merge |
| Relatórios HTML/XML/SARIF | Informativos e auditáveis |
| Problema já registrado em baseline | Não impeditivo, mas permanece como dívida técnica |

## Limitações e manutenção

- Baselines podem esconder dívida se forem ampliados sem revisão.
- Testes instáveis podem reprovar código correto.
- Cobertura global pode mascarar código novo sem testes; o Sonar complementa com métricas de código novo.
- Análises estáticas podem produzir falsos positivos e precisam de avaliação contextual.
- Secrets expirados interrompem a análise remota.
- Sem ruleset em `develop`, um check vermelho pode não impedir tecnicamente o merge.
- A atualização de plugins deve ser feita isoladamente e validada pelo gate completo.

## Referências

- [Portal de Plugins do Gradle — Detekt](https://plugins.gradle.org/plugin/io.gitlab.arturbosch.detekt)
- [Portal de Plugins do Gradle — ktlint](https://plugins.gradle.org/plugin/org.jlleitschuh.gradle.ktlint)
- [Portal de Plugins do Gradle — SonarQube](https://plugins.gradle.org/plugin/org.sonarqube)
- [Manual do Gradle — Plugin JaCoCo](https://docs.gradle.org/current/userguide/jacoco_plugin.html)
- [SonarSource — Entendendo os Quality Gates](https://docs.sonarsource.com/sonarqube-cloud/standards/managing-quality-gates/introduction-to-quality-gates)
- [SonarSource — Parâmetros de análise](https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/analysis-parameters/parameters-not-settable-in-ui)
- [GitHub Docs — Integração contínua](https://docs.github.com/en/actions/get-started/continuous-integration)
- [GitHub Docs — Uso de secrets no GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
