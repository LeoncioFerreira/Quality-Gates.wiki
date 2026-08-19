# Experimento: PR bloqueada e aprovada

**Responsável:** Ramona Vitória

## Perguntas orientadoras

- Como demonstrar que um critério impeditivo realmente bloqueia uma pull request?
- Quais informações permitem identificar a ferramenta e a regra responsáveis pela reprovação?
- Como registrar a correção e a aprovação posterior na mesma pull request?
- Como a revisão humana complementa os checks automáticos?
- Quais cuidados evitam que falhas intencionais ou informações confidenciais sejam integradas ao projeto?

## Branches utilizadas

- `feature/experimento-ktlint`
- `feature/experimento-detekt`
- `feature/experimento-JaCoCo`

---

# Objetivo

Demonstrar que os **Quality Gates** configurados no projeto impedem a integração de uma Pull Request quando uma regra obrigatória é violada, além de comprovar a aprovação da mesma PR após a correção das falhas.

Os experimentos envolveram:

- bloqueio por **KtLint**;
- bloqueio por **Detekt**;
- bloqueio por **JaCoCo**;
- acompanhamento da análise no **SonarQube Cloud**;
- aprovação após a correção das falhas.

---

# Fluxo utilizado

Em todos os experimentos foi seguido o mesmo procedimento.

1. Criar uma branch específica para o experimento.
2. Abrir uma Pull Request para `develop`.
3. Inserir uma falha controlada.
4. Aguardar a execução do GitHub Actions.
5. Registrar a reprovação.
6. Corrigir a falha.
7. Enviar um novo commit.
8. Confirmar a aprovação dos checks.
9. Registrar o resultado no SonarQube Cloud.

---

# Experimento 1 – KtLint

## Objetivo

Comprovar que violações de formatação impedem a aprovação da Pull Request.

## Alteração realizada

Inicialmente foi criada uma Pull Request com uma pequena alteração no arquivo `arquitetura.md`, denominada **"Início do experimento"**.
<img width="1838" height="853" alt="image7" src="https://github.com/user-attachments/assets/ed341836-fe73-4c16-9868-cb64af18eda5" />
Em seguida, foram inseridas falhas de formatação em arquivos Kotlin, como:

- espaços excessivos;
- linhas em branco desnecessárias;
- indentação incorreta;
- espaços no final da linha.

**Arquivo alterado:**

- `Avaliacao.kt`

### Evidência da PR
<img width="1228" height="533" alt="image8" src="https://github.com/user-attachments/assets/58e1d316-25be-464a-820c-4dcd6055f948" />

## O que o log comprova

- **Ferramenta responsável:** `ktlint`
- **Tarefa que falhou:** `:ktlintMainSourceSetCheck`
- **Arquivos afetados:**
  - `Aluno.kt` (linhas 8 e 9)
  - `Avaliacao.kt` (linhas 7, 11, 13, 14, 15, 19, 20, 24, 25 e 26)
- **Resultado:** `BUILD FAILED` com `exit code 1`, bloqueando a Pull Request.

<img width="936" height="851" alt="image13" src="https://github.com/user-attachments/assets/cece85e2-79b9-48c2-b4a7-f0c9dd9fd1fc" />

---

## Resultado da reprovação

O pipeline falhou na tarefa:

```text
Task :ktlintMainSourceSetCheck FAILED
```

O relatório apresentou mensagens como:

- `Unnecessary long whitespace`
- `Needless blank line(s)`
- `Unexpected indentation`
- `Trailing space(s)`

O GitHub exibiu a Pull Request bloqueada pelo Quality Gate.
### Evidência do GitHub Actions

<img width="1344" height="709" alt="image9" src="https://github.com/user-attachments/assets/8d6bb44e-7797-4f92-ae23-0bdd4ee5e808" />

---

## Correção aplicada

Foram realizadas as seguintes correções:

- remoção dos espaços extras;
- ajuste da indentação;
- remoção de linhas em branco indevidas;
- padronização da formatação.

Foi utilizado o comando:

```bash
./gradlew ktlintFormat
```
<img width="1047" height="629" alt="image6" src="https://github.com/user-attachments/assets/cabdcdc1-0bd4-4946-86db-0da7e2f27b9b" />

Após o novo commit:

```text
fix: remove espaço extra em Avaliacao.kt
```

o pipeline apresentou:

```text
BUILD SUCCESSFUL
```

### Evidência da aprovação

<img width="1248" height="508" alt="image11" src="https://github.com/user-attachments/assets/321d68d6-e65b-4fa9-906c-fd528e488b97" />

---

# Experimento 2 – Detekt

## Objetivo

Demonstrar que regras de análise estática impedem a integração da Pull Request.

## Alteração realizada

Foi criado um arquivo experimental contendo uma implementação propositalmente inadequada.

```kotlin
class DetektExperimento {
    fun exemplo(): Int = 999
}
```

Essa implementação viola a regra:

- `FunctionOnlyReturningConstant`

### Evidência da alteração

<img width="1512" height="329" alt="image" src="https://github.com/user-attachments/assets/8986b46d-9d0b-49b5-81b6-06d7aeb0b86e" />


---

## Resultado da reprovação

O pipeline falhou em:

```text
Task :detekt FAILED
```

O relatório indicou as regras violadas:

- `FunctionOnlyReturningConstant`
- `NewLineAtEndOfFile`

### Evidência do log

<img width="1354" height="788" alt="image2" src="https://github.com/user-attachments/assets/9d01fb2b-0264-4e4a-9c2c-b3c83b91de1b" />


---

## Correção aplicada

Após registrar a evidência da reprovação:

- o arquivo experimental foi removido;
- o projeto voltou ao estado original.

Resultado:

```text
BUILD SUCCESSFUL
```

### Evidência da aprovação

<img width="936" height="851" alt="image13" src="https://github.com/user-attachments/assets/9010ec92-33b6-448f-bd9d-165095897fd9" />

---

# Experimento 3 – JaCoCo

## Objetivo

Comprovar que o limite mínimo de cobertura de testes impede a aprovação da Pull Request.

## Primeira tentativa

Inicialmente foi tentado reduzir a cobertura desabilitando testes.

Apesar da redução, a cobertura permaneceu suficiente e o Quality Gate continuou aprovado.

### Evidência

<img width="810" height="265" alt="image12" src="https://github.com/user-attachments/assets/b8f311dd-ec24-4a70-84c1-6e4efcfdf8ff" />

---

## Estratégia utilizada

Para garantir uma reprovação controlada, foi alterado temporariamente o limite mínimo de cobertura configurado no projeto.

---

## Alteração realizada

O limite foi modificado de:

- **70%**

para:

- **80%**

Essa alteração fez com que a cobertura atual do projeto ficasse abaixo do novo limite exigido.

---

## Resultado da reprovação

O pipeline apresentou:

```text
Task :jacocoTestCoverageVerification FAILED
```

A Pull Request permaneceu bloqueada.

### Evidência do erro

<img width="1299" height="745" alt="image10" src="https://github.com/user-attachments/assets/3f026ab5-c7ca-499c-b710-6cd929be6137" />

---

## Correção aplicada

Após registrar a evidência:

- o limite voltou ao valor original de **70%**.

Resultado:

```text
BUILD SUCCESSFUL
```

### Evidência da aprovação

<img width="916" height="868" alt="image14" src="https://github.com/user-attachments/assets/1d4ccd60-aca2-4949-a439-1b226c159878" />

---

# SonarQube Cloud

Após a execução dos experimentos foi acompanhada a análise automática realizada pelo SonarQube Cloud.

A análise apresentou:

- **Quality Gate Passed**
- **0 New Issues**
- **0 Security Hotspots**
- **0% Duplication on New Code**

Essa etapa comprova que a análise externa de qualidade foi executada corretamente na Pull Request.

### Evidência

<img width="872" height="384" alt="image3" src="https://github.com/user-attachments/assets/63b38a18-a214-40dc-ac1f-d2b68c1a9df3" />

---

# Revisão humana

Além dos checks automáticos, a Pull Request permaneceu disponível para revisão humana.

Essa etapa demonstra que:

- os Quality Gates validam automaticamente requisitos técnicos;
- a revisão humana continua necessária para avaliar aspectos como:
  - lógica de negócio;
  - legibilidade;
  - impacto arquitetural;
  - decisões de implementação.

<img width="1817" height="280" alt="image4" src="https://github.com/user-attachments/assets/01628f73-12fb-4a41-8966-051b78f8c7e0" />


---

# Diferença entre os mecanismos

| Mecanismo | Finalidade |
|-----------|------------|
| **KtLint** | Padronizar a formatação do código |
| **Detekt** | Detectar más práticas e problemas de qualidade |
| **JaCoCo** | Garantir cobertura mínima de testes |
| **SonarQube Cloud** | Consolidar métricas e análise contínua da PR |
| **Revisão humana** | Avaliar aspectos não verificáveis automaticamente |

---

# Benefícios observados

Durante os experimentos foi possível observar que:

- Pull Requests com falhas são bloqueadas automaticamente.
- O pipeline informa exatamente qual ferramenta causou a reprovação.
- Os relatórios facilitam a identificação da linha e da regra violada.
- Após a correção, os checks são reexecutados automaticamente.
- O SonarQube Cloud fornece uma visão consolidada da qualidade da Pull Request.

---

# Limitações encontradas

Algumas dificuldades surgiram durante a execução dos experimentos.

## Java no Codespaces

O ambiente estava utilizando:

- Java 11

Enquanto o projeto exigia:

- Java 17

Foi necessário configurar o ambiente antes das verificações locais.

## Regras rígidas do KtLint

O projeto utiliza regras específicas de formatação, incluindo:

- quebra de linha em chamadas encadeadas;
- obrigatoriedade de nova linha ao final do arquivo;
- proibição de imports com wildcard.

Essas regras geraram diversas reprovações até que o formato esperado fosse reproduzido corretamente.

## JaCoCo

Reduzir apenas alguns testes não foi suficiente para provocar a reprovação.

A solução utilizada foi aumentar temporariamente o limite mínimo de cobertura de **70% para 80%**, produzindo um cenário controlado de falha.

---

# Cuidados adotados

Durante todos os experimentos foram seguidas as recomendações da Wiki.

- Não houve merge de falhas intencionais em `develop`.
- Os experimentos foram realizados em branches próprias.
- As Pull Requests experimentais serviram apenas para demonstrar os bloqueios.
- Nenhuma configuração permanente das ferramentas foi desativada.
- Nenhum token ou informação sensível foi exposto nas evidências.

---

# Evidências registradas

Cada experimento gerou evidências contendo:

- Pull Requests experimentais;
- logs do GitHub Actions;
- mensagens de erro do KtLint;
- mensagens de erro do Detekt;
- falha do `jacocoTestCoverageVerification`;
- aprovação posterior da mesma Pull Request;
- análise do SonarQube Cloud com **Quality Gate Passed**.

---

# Conclusão

Os experimentos demonstraram que os Quality Gates configurados no projeto funcionam como barreiras efetivas para impedir a integração de código que não atende aos critérios mínimos de qualidade.

Cada ferramenta atuou em uma responsabilidade distinta:

- o **KtLint** garantiu a consistência da formatação;
- o **Detekt** identificou problemas de qualidade estática;
- o **JaCoCo** assegurou o cumprimento da cobertura mínima de testes, sendo necessário elevar temporariamente o limite de **70% para 80%** para produzir uma reprovação controlada;
- o **SonarQube Cloud** consolidou a análise da Pull Request e confirmou sua aprovação após as correções.

Os experimentos também evidenciaram que a combinação entre verificações automáticas e revisão humana torna o processo de integração mais seguro e confiável, permitindo identificar problemas antes que sejam incorporados ao fluxo principal de desenvolvimento.