# Reprodução do experimento

**Responsável:** Leôncio Ferreira  
**Prazo:** 17/08/2026

## Pré-requisitos

- Git instalado e acesso de escrita ao repositório;
- JDK 17;
- Gradle Wrapper do próprio projeto;
- conta GitHub autorizada a abrir PRs;
- projeto importado no SonarQube Cloud;
- `SONAR_TOKEN` cadastrado como repository secret;
- `SONAR_PROJECT_KEY` e `SONAR_ORGANIZATION` cadastrados como repository variables.

Os valores secretos não devem aparecer em comandos, capturas de tela ou commits.

## Fluxo seguro

```text
develop atualizada
      ↓
branch experiment/*
      ↓
falha controlada → execução local reprovada
      ↓
PR para develop → CI reprovada → evidências
      ↓
correção na mesma branch
      ↓
CI e Sonar aprovados → evidências
      ↓
fechar PR sem merge
```

## Execução local

### Gate completo

```bash
./gradlew clean qualityGate --continue --no-daemon
```

O parâmetro `--continue` permite que as outras verificações executem mesmo quando uma delas falha. O processo ainda retorna código diferente de zero e o job permanece reprovado.

### Ferramentas isoladas

```bash
./gradlew test
./gradlew jacocoTestReport
./gradlew jacocoTestCoverageVerification
./gradlew detekt
./gradlew ktlintCheck
```

Para corrigir automaticamente apenas problemas de formatação suportados pelo ktlint:

```bash
./gradlew ktlintFormat
```

Revise o diff após formatar; não faça commit automático sem conferir as mudanças.

## Onde encontrar relatórios locais

| Resultado | Caminho |
| --- | --- |
| Testes | `build/reports/tests/test/index.html` |
| Cobertura JaCoCo | `build/reports/jacoco/test/html/index.html` |
| XML enviado ao Sonar | `build/reports/jacoco/test/jacocoTestReport.xml` |
| Detekt HTML | `build/reports/detekt/detekt.html` |
| Detekt SARIF/XML | `build/reports/detekt/` |
| ktlint | `build/reports/ktlint/` |

## Abrir a PR experimental

```bash
git push -u origin experiment/NOME-DO-CENARIO
```

No GitHub:

1. selecione `develop` como base;
2. selecione a branch `experiment/*` como origem;
3. use um título que identifique a ferramenta;
4. marque claramente a PR como experimento e informe que não deve ser mesclada;
5. aguarde o check `CI - Quality Gates / Quality Gate`.

## Onde encontrar relatórios no GitHub

1. Abra a PR e selecione **Checks**.
2. Abra **CI - Quality Gates** e depois o job **Quality Gate**.
3. Expanda a etapa que falhou para ler a mensagem completa.
4. Na página da execução, faça download dos artefatos:

   - `relatorios-testes`;
   - `relatorio-jacoco`;
   - `relatorios-analise-estatica`.

Os passos de upload usam `if: always()`, portanto os relatórios disponíveis são publicados mesmo quando o gate reprova. Uma ferramenta que não chegou a gerar arquivo pode produzir apenas um aviso de artefato ausente.

## Onde encontrar o SonarQube Cloud

Na conversa da PR, abra o comentário do bot ou o link **See analysis details on SonarQube Cloud**. O painel separa:

- novos issues;
- Security Hotspots;
- cobertura no código novo;
- duplicação no código novo;
- resultado final do Quality Gate.

Interpretação dos estados:

| Estado | Significado |
| --- | --- |
| `Quality Gate passed` | Todas as condições aplicáveis foram atendidas. |
| `Quality Gate failed` | Pelo menos uma condição aplicável foi violada. |
| `Quality Gate not computed` | Houve integração, mas não uma análise válida/suficiente para calcular o gate. |
| Check `neutral` | O GitHub não considera o resultado uma aprovação nem uma reprovação. |

## Diagnóstico rápido

| Sintoma | Verificação |
| --- | --- |
| `SONAR_TOKEN` ausente | Conferir **Settings → Secrets and variables → Actions → Secrets**. |
| Projeto não encontrado | Conferir `SONAR_PROJECT_KEY` e `SONAR_ORGANIZATION` nas Variables. |
| Cobertura ausente no Sonar | Confirmar que `jacocoTestReport.xml` foi gerado antes de `sonar`. |
| Detekt reprova dívida antiga | Conferir se `config/detekt/baseline.xml` existe e não foi removido. |
| ktlint reprova muitos arquivos antigos | Conferir `config/ktlint/baseline.xml`; não regenerar sem revisão. |
| Pipeline não inicia | Confirmar que a PR tem `develop` como base. |
| Apenas Sonar aparece | Confirmar que o workflow novo existe na branch da PR e em `develop`. |

## Correção e nova execução

Corrija somente a causa planejada, execute a ferramenta isolada e depois o gate completo:

```bash
./gradlew clean qualityGate --continue --no-daemon
git add CAMINHOS_REVISADOS
git commit -m "fix: corrige falha controlada do quality gate"
git push
```

O push atualiza a mesma PR e dispara uma nova execução. Preserve os links das execuções reprovada e aprovada; não use **Re-run all jobs** como substituto da correção, exceto quando a causa comprovada for instabilidade de infraestrutura.

## Encerramento

Depois de registrar as evidências:

1. feche a PR sem merge;
2. exclua a branch remota experimental;
3. retorne para `develop`;
4. confirme que nenhuma falha intencional foi integrada.

## Referências

- [GitHub Docs — Sobre pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub Docs — Armazenar e compartilhar dados com artefatos](https://docs.github.com/en/actions/tutorials/store-and-share-data)
- [SonarSource — Solução de problemas de análise](https://docs.sonarsource.com/sonarqube-cloud/appendices/troubleshooting)
- [Gradle — Interface de linha de comando](https://docs.gradle.org/current/userguide/command_line_interface.html)
