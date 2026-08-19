# Qualidade e segurança de software

**Responsável:** Paulo Gabriel  
**Prazo:** 17/08/2026

Este documento explora os conceitos de qualidade e segurança no contexto da análise contínua de código. O objetivo é diferenciar os tipos de falhas detectadas, detalhar como elas impactam o ciclo de vida do desenvolvimento de software e analisar como essas métricas se comportam na prática durante a execução do nosso pipeline.

Embora existam diversas ferramentas de validação (como o Detekt e o ktlint já configurados localmente no projeto), o foco aqui será entender como a ferramenta de agregação **SonarQube Cloud** interpreta, centraliza e reage a essas métricas.

---

## 1. Os Três Pilares da Análise: Reliability, Security e Maintainability

No contexto de análise estática e contínua, ferramentas como o SonarQube classificam a saúde do código-fonte baseando-se em três pilares fundamentais. Cada pilar foca em uma característica essencial para garantir que o software seja maduro, seguro e sustentável a longo prazo:

*   **Reliability (Confiabilidade):** Mede se o software funcionará como o esperado em nível de código, sem apresentar quebras, exceções não tratadas ou comportamentos imprevisíveis. Um código com alta confiabilidade é aquele que não possui falhas estruturais ou lógicas óbvias, como referências nulas (*NullPointerExceptions*), loops infinitos, divisões por zero ou uso incorreto de estruturas de dados. A confiabilidade garante que a aplicação não vai parar de funcionar abruptamente na mão do usuário.
*   **Security (Segurança):** Avalia a capacidade do software de proteger dados confidenciais e resistir a agentes maliciosos. A análise foca em procurar portas abertas no código para ataques cibernéticos conhecidos, como injeção de dependências inseguras, *Cross-Site Scripting* (XSS) ou Injeção de SQL. Na prática de DevOps moderno (DevSecOps), a segurança deixou de ser uma etapa final e passou a ser contínua.
*   **Maintainability (Manutenibilidade):** Mensura o quão fácil é para a equipe (ou para novos desenvolvedores que entrarem no projeto) compreender, alterar e estender o código no futuro. Uma baixa manutenibilidade indica alta **Dívida Técnica** (*Technical Debt*), que é geralmente causada por *Code Smells* (códigos que cheiram mal). Exemplos incluem funções muito longas, variáveis mal nomeadas, código excessivamente complexo ou trechos inteiros duplicados. A longo prazo, a baixa manutenibilidade torna o desenvolvimento mais lento e caro.

---

## 2. Diferenciando Bugs, Vulnerabilidades e Security Hotspots

É muito comum na área de Qualidade de Software (QA) chamar qualquer defeito de sistema de "bug" (por exemplo, um botão na tela que não está clicando). Porém, dentro das ferramentas de análise estática, esses termos possuem definições rigorosas e separam os problemas em categorias distintas:

### Bugs (Erros de Análise Estática)
*   **O que é:** Um trecho de código que está nitidamente incorreto do ponto de vista de programação e tem altíssima probabilidade de falhar em tempo de execução.
*   **Pilar relacionado:** *Reliability*.
*   **Exemplo prático:** Tentar acessar o índice 10 de um array que só possui 5 elementos, ou instanciar uma variável sem nunca utilizá-la em um cálculo onde ela seria essencial. O impacto é imediato na estabilidade do sistema.

### Vulnerabilidades (Vulnerabilities)
*   **O que é:** Uma brecha de segurança comprovada que já está pronta para ser explorada por um atacante. A ferramenta analisou o fluxo de dados e tem certeza absoluta de que o código é inseguro. Requer correção imediata.
*   **Pilar relacionado:** *Security*.
*   **Exemplo prático:** Usar uma senha do banco de dados fixada no código (*hardcoded*) ou concatenar variáveis vindas do usuário diretamente em uma consulta ao banco sem nenhum tipo de sanitização prévia.

### Security Hotspots (Pontos de Atenção de Segurança)
*   **O que é:** Trechos de código sensíveis à segurança, mas que **não são necessariamente um risco**. Diferente de uma vulnerabilidade (que é uma falha certa), o *hotspot* precisa da interpretação humana e do contexto do negócio. A ferramenta apenas levanta uma bandeira vermelha dizendo: *"Atenção, desenvolvedor: esse recurso pode ser perigoso, revise e confirme se está seguro para o nosso contexto específico"*.
*   **Pilar relacionado:** *Security*.
*   **Exemplo prático:** O uso de uma função que gera números aleatórios. Se for usada para sortear a ordem de uma lista de alunos, é totalmente segura. Mas se for usada para gerar um *token* de autenticação ou *hash* de senha, pode ser uma falha grave (pois números pseudo-aleatórios podem ser adivinhados). O SonarQube Cloud aponta o Hotspot e o revisor da *Pull Request* decide se aprova ou bloqueia.

---

## 3. Como a Severidade e o Impacto Influenciam o Quality Gate

Como bem definido na página [Fundamentos de Quality Gates], um gate é um ponto de controle com critérios impeditivos e não impeditivos. Quando aplicamos esse conceito dentro do SonarQube Cloud, o Quality Gate funciona como um **painel de regras exatas**. A ferramenta avalia se o código atinge limites mínimos estabelecidos, aprovando ou bloqueando a entrega com base na **Severidade** e no **Impacto** das ocorrências (tradicionalmente classificadas de *Info* a *Blocker*).

Esses critérios direcionam a aprovação do código de duas formas fundamentais:

*   **Critérios de Bloqueio (Quality Gate Failed):** Se a regra métrica estabelecida for rompida, o gate falha. Por exemplo, o padrão pode exigir que não exista nenhuma vulnerabilidade nova, ou que a cobertura de testes seja rigorosamente maior que 70%. Se um Bug crítico for detectado em uma *Pull Request*, o status da análise muda para **Failed**. No nosso pipeline, isso aciona uma falha no *check* do GitHub Actions, impedindo tecnicamente o *Merge*.
*   **Clean as You Code (Limpe enquanto codifica):** A estratégia moderna de qualidade de software foca quase inteiramente no **código novo**. Em vez de tentar consertar toda a dívida técnica de um projeto antigo de uma só vez (o que paralisaria o desenvolvimento), o gate exige que o desenvolvedor entregue um código impecável *apenas nas linhas que ele alterou hoje*. O rigor é máximo para a *Pull Request* atual: o desenvolvedor não pode introduzir novos *bugs*, deve testar o código novo que criou, mas não será bloqueado por um *code smell* que já existia em um arquivo há dois anos.

---

## 4. Experimento: Analisando Resultados Reais do Painel

Para validar na prática o comportamento desses conceitos, analisamos uma *Pull Request* experimental (realizada pela integrante Ramona) focada no *Detekt*, simulando falhas intencionais para observar a reação do Quality Gate.

Os estados possíveis de uma PR avaliada são:
*   **Passed (Aprovado):** Todas as métricas exigidas para o código novo foram atingidas. 
*   **Failed (Reprovado):** Alguma métrica impeditiva falhou. A correção deve ser feita na mesma *branch*.
*   **Not Computed (Não Calculado):** Ocorre quando a integração quebra por motivos técnicos (ex: `SONAR_TOKEN` expirado).

### Análise Prática da Pull Request

Ao avaliar o painel do SonarQube Cloud e os *status checks* do GitHub para esta PR, observamos claramente o ciclo de vida do "Clean as You Code":

1. **A Interceptação da Falha (Estado *Failed*):**
A introdução intencional de um código fora dos padrões (commit `test: provoca falha do detekt`) resultou na reprovação imediata da integração contínua. O Quality Gate assumiu o estado **Failed** e bloqueou tecnicamente a possibilidade de *Merge*. Isso prova que o critério de segurança e qualidade estabelecido (barrar violações da ferramenta de análise estática) funciona ativamente para impedir que novas dívidas técnicas ou vulnerabilidades avancem.

![Histórico de Commits e Bloqueio]
<img width="679" height="517" alt="telapullresquest" src="https://github.com/user-attachments/assets/d738dc0c-f939-4939-bc0b-499ba009ea11" />


2. **A Correção, Separação de Ruídos e Aprovação (Estado *Passed*):**
Após o bloqueio, a desenvolvedora atuou na mesma *branch* com o commit `fix: remove violação do Detekt`. O pipeline rodou novamente.
O bot do **SonarQube Cloud** analisou as linhas alteradas e retornou o status final **Quality Gate passed**. 

O relatório confirmou **"0 New issues"** e **"0 Security Hotspots"**. Isso atesta que:
* Não foram introduzidos novos **Bugs** (garantindo a *Reliability* do código novo).
* Não foram abertas **Vulnerabilidades** (garantindo a *Security*).
* Não foi gerado "ruído" desnecessário, pois o Quality Gate ignorou a dívida técnica antiga já mapeada no *baseline* do projeto, focando estritamente em garantir a qualidade da modificação atual.


<img width="689" height="598" alt="respostapullrequest" src="https://github.com/user-attachments/assets/d77974e9-97eb-45ec-9a58-fd7c0dfb4dea" />


### O Papel da Revisão Humana
Como critério adicional de qualidade, a automação foi complementada com uma revisão formal (*Code Review*), onde confirmamos que a ferramenta agiu corretamente barrando a falha inicial e que a correção posterior estava adequada ao contexto da aplicação.

---

## 5. Limitações, Falsos Positivos e Custo de Manutenção

Nenhuma ferramenta de análise estática deve ser vista como a "dona da verdade absoluta". A adoção de *Quality Gates* automatizados traz enormes benefícios, mas exige gerenciamento humano contínuo e pragmático.

### Falsos Positivos e Ruídos
O maior desafio das análises automáticas é o "falso positivo": a ferramenta aponta um problema baseando-se apenas na sintaxe do arquivo, ignorando que o contexto ou a arquitetura do projeto tornam aquele código totalmente seguro ou necessário.
*   **Impacto:** Se o *pipeline* barrar a PR por um falso positivo, o desenvolvedor sofre interrupções. Ele precisa acessar ativamente o painel do SonarQube Cloud, justificar a ocorrência marcando-a como "Resolvida (Falso Positivo)" e aguardar o reprocessamento. Quando existem muitos ruídos, a equipe entra em "fadiga de alertas" e perde a confiança no Quality Gate.

### Limitações de Escopo (Lógica de Negócio)
A análise estática garante que o código está escrito seguindo boas práticas, **mas ela não compreende as regras de negócios da instituição**. 
O Quality Gate do SonarQube pode resultar em **Passed** com 100% de sucesso, mas o sistema pode estar calculando a média das notas de um aluno de forma matematicamente incorreta ou aprovando um aluno que deveria estar reprovado. Por isso, um *Quality Gate* sintático nunca substitui a escrita de **testes automatizados de domínio** e a fundamental **revisão humana (*Code Review*)**.

### Custos de Manutenção e Governança
Manter todo esse ecossistema rodando continuamente gera obrigações e custos para a equipe:
1.  **Governança das Exceções:** Ao ignorar regras ou atualizar listas de *baseline* de dívida técnica (no Detekt ou Sonar), a equipe precisa ter cuidado para não transformar isso em um hábito perigoso de "esconder problemas reais debaixo do tapete" apenas para forçar o gate a passar.
2.  **Segurança e Rotatividade:** Os *secrets* usados para integração (como o `SONAR_TOKEN`) expiram ou podem vazar. É necessário rotacioná-los periodicamente.
3.  **Tempo de Pipeline:** Cada ferramenta adicionada ao *Quality Gate* aumenta o tempo que a PR leva para ser processada. O desenvolvedor precisa esperar rodar os testes, compilar, passar pelo JaCoCo, Detekt, ktlint, enviar os relatórios e receber a resposta final do SonarQube. Se o processo demorar demais (feedback lento), a produtividade despenca.

---

## 6. Referências Utilizadas

As referências abaixo foram utilizadas para fundamentar os conceitos de métricas de qualidade apresentados neste documento e priorizam documentação oficial e blogs técnicos consolidados na área:

1. [SonarSource Blog: How Clean as You Code works](https://www.sonarsource.com/blog/clean-as-you-code/)  
   Explicação didática da filosofia Clean as You Code, demonstrando como equipes podem manter a qualidade sem precisar reescrever sistemas inteiros.

2. [SonarSource Guide: What are Security Hotspots?](https://www.sonarsource.com/knowledge/security-hotspots/)  
   Detalha o funcionamento da funcionalidade de Security Hotspots, diferenciando claramente o conceito de Hotspot versus Vulnerabilidade.

3. [SonarQube Docs: Understanding Issues](https://docs.sonarsource.com/sonarqube-server/latest/user-guide/issues/)  
   Documentação da taxonomia oficial da plataforma para classificação em Bugs, Vulnerabilidades e Code Smells.

4. [SonarQube Docs: Quality Gates](https://docs.sonarsource.com/sonarqube-server/latest/user-guide/quality-gates/)  
   Manual sobre a configuração e aprovação de Quality Gates baseados em condições rígidas.
