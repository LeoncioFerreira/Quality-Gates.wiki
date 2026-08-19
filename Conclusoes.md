# Conclusões

**Responsabilidade:** Equipe  
**Prazo:** 17/08/2026

## Síntese

Ao longo deste projeto, pesquisamos e aplicamos o conceito de **Quality Gates** em um sistema construído em Kotlin para a JVM. A questão norteadora era: *"Como Quality Gates podem impedir a integração de alterações inadequadas sem transformar o desenvolvimento em um processo lento e burocrático?"*

No início, o projeto contava apenas com um pipeline de CI simples que executava os testes unitários básicos e realizava o build. Conforme a aplicação evoluiu, percebemos que isso era insuficiente para garantir a manutenção de padrões e a cobertura das regras de negócio. 

Concluímos que a adoção progressiva de barreiras automáticas efetivamente elevou o nível do projeto. O experimento com as Pull Requests demonstrou que a integração contínua (CI), agora suportada por ferramentas como ktlint, detekt e JaCoCo, barrou formatações incorretas, violações de regras e falhas de cobertura (como simulamos ao elevar temporariamente o limite exigido de cobertura para provocar uma falha controlada). Tudo isso ocorre antes da revisão humana, **aumentando a produtividade** (já que o revisor não perde tempo checando indentação e regras triviais), a **qualidade** estrutural, a **confiabilidade** (assegurada pela cobertura mínima exigida) e a **rastreabilidade** (por meio da consolidação visual e dos relatórios de evolução no SonarQube Cloud).

## Vantagens e limitações

**Vantagens observadas:**
- **Feedback rápido na evolução do pipeline:** O desenvolvedor é alertado em minutos dentro do próprio GitHub Actions se a PR falhar nos novos critérios integrados de Qualidade.
- **Padronização:** A evolução do pipeline permitiu que todo o time passasse a seguir um único guia de estilo (KtLint) e regras arquiteturais (Detekt), que antes eram ignoradas e passavam despercebidas na revisão manual.
- **Foco na lógica de negócio:** Revisores humanos agora dedicam sua atenção ao que realmente importa: decisões arquiteturais e regras de negócio.
- **Visibilidade:** O dashboard do SonarQube Cloud facilitou imensamente a visualização do "estado de saúde" do projeto, medindo dívida técnica e cobertura que antes não tínhamos como rastrear de forma consolidada.

**Limitações, custos e manutenção:**
- **Curva de aprendizado e configuração:** Evoluir um pipeline simples para integrar múltiplas ferramentas (Gradle, GitHub Actions, JaCoCo, Detekt e SonarQube) exigiu dedicação, ajustes finos de ambiente (como alinhar versões do Java) e calibração constante das regras para não engessar o time.
- **Falsos positivos:** Ferramentas de análise estática como o Detekt não têm contexto de negócio. Constatamos que um código pode ser apontado como violação (ex: regra `FunctionOnlyReturningConstant`) quando, na verdade, é uma decisão intencional e justificada no domínio da aplicação. Nesses casos, o time precisa intervir e marcar a dívida técnica como aceitável, o que gera manutenção.
- **Cobertura não é perfeição:** Como discutido nas pesquisas, 100% de cobertura indica apenas que as linhas foram executadas, mas não garante que os cenários mais críticos foram logicamente validados através de _asserts_ eficientes. O limite foi estabelecido como métrica de risco residual para garantir o mínimo aceitável, porém a qualidade real sempre necessitará do complemento e bom senso da revisão de código humana.

## Referências

As conclusões desta página foram fundamentadas nos resultados, nas reproduções e nos conceitos descritos ao longo do próprio projeto. Para se aprofundar nos detalhes que sustentam essas análises, consulte as demais páginas da Wiki:

- [Fundamentos de Quality Gates](Fundamentos-de-Quality-Gates)
- [Ferramentas e integração do Quality Gate](Ferramentas-e-integracao-do-Quality-Gate)
- [SonarQube e SonarQube Cloud](SonarQube-e-SonarQube-Cloud)
- [Testes automatizados e cobertura](Testes-automatizados-e-cobertura)
- [Métricas e análise estática](Metricas-e-analise-estatica)
- [Qualidade e segurança de software](Qualidade-e-seguranca-de-software)
- [Experimento: PR bloqueada e aprovada](Experimento-PR-bloqueada-e-aprovada)
- [Reprodução do experimento](Reproducao-do-experimento)
