# SonarQube e SonarQube Cloud

**Responsável pela página:** Leôncio Ferreira  
**Escopo:** escolha da plataforma e integração do Quality Gate

## O que é SonarQube?

SonarQube é uma plataforma de análise contínua de código. Ela inspeciona bugs, vulnerabilidades, code smells, cobertura e duplicação e consolida os resultados em um **Quality Gate**.

O SonarQube Community Build é a opção self-managed (hospedada e administrada pela própria equipe), com distribuição comunitária de código aberto. Nesse modelo, a equipe instala o servidor, mantém banco e Elasticsearch, atualiza a plataforma e expõe a aplicação para os desenvolvedores. A documentação oficial deve ser consultada antes de cada instalação, pois requisitos e nomes de versões mudam.

Uma execução local para experimentar o servidor pode ser feita com a imagem oficial:

```bash
docker run -d --name sonarqube \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  -p 9000:9000 sonarqube:latest
```

O comando é apenas para laboratório. Em um ambiente compartilhado é necessário seguir os requisitos oficiais de Java, banco de dados, armazenamento, autenticação, atualização e backup.

## Por que escolhemos o SonarQube Cloud?

SonarQube Cloud é o serviço hospedado (SaaS) da SonarSource. O servidor fica sob responsabilidade do provedor; a equipe apenas conecta o GitHub, escolhe o repositório e configura a análise. Isso reduz a manutenção para este projeto acadêmico e permite que o resultado do Quality Gate apareça na pull request.

O plano Free é suficiente para o repositório público deste projeto: ele permite analisar repositórios públicos sem custo. Projetos privados exigem verificar o plano vigente. Organizações de código aberto também devem conferir a elegibilidade do plano OSS na página oficial de assinaturas.

A escolha não significa que o Community Build seja pior. Ele é uma alternativa válida quando precisamos de controle sobre a infraestrutura, análise sem enviar o código para um serviço externo ou customizações de servidor. O Cloud foi escolhido aqui pela simplicidade operacional e pela integração direta com GitHub Actions.

## Como o Sonar se encaixa nas outras ferramentas

O SonarQube não substitui as verificações existentes. Ele recebe parte dos resultados e acrescenta análise de qualidade e segurança:

| Etapa do pipeline | Ferramenta | Papel no gate |
| --- | --- | --- |
| Compilação e execução | Gradle e JDK 17 | Confirma que o projeto compila e que o build pode ser reproduzido. |
| Testes automatizados | JUnit/Gradle | Detecta regressões funcionais. Uma falha é impeditiva. |
| Cobertura | JaCoCo | Gera HTML/XML e exige cobertura global mínima de 70%. O XML alimenta o Sonar. |
| Análise estática Kotlin | Detekt | Detecta problemas de design, complexidade e manutenção; o baseline controla a dívida existente. |
| Formatação | ktlint | Verifica o padrão de estilo Kotlin; ocorrências novas reprovam a validação. |
| Análise contínua | SonarQube Cloud | Consolida bugs, vulnerabilidades, hotspots, code smells, cobertura e duplicação, além do Quality Gate remoto. |
| Revisão | GitHub Pull Request | Avalia contexto, requisitos e falsos positivos que nenhuma ferramenta decide sozinha. |

O comando `./gradlew clean qualityGate --continue --no-daemon` executa as verificações locais e publica os relatórios como artifacts. A análise Sonar é uma etapa complementar do workflow e aguarda o gate remoto. A página [Ferramentas e integração do Quality Gate](Ferramentas-e-integracao-do-Quality-Gate) detalha cada plugin, seus critérios impeditivos e suas limitações.

## Como configurar no GitHub

1. Acesse o SonarQube Cloud e entre com **Log in with GitHub**.
2. Conecte a organização ou a conta pessoal do GitHub.
3. Use **Analyze new project**, importe `LeoncioFerreira/Quality-Gates` e escolha a análise baseada em CI.
4. Gere um token no SonarQube Cloud e salve-o no GitHub como secret `SONAR_TOKEN`.
5. Cadastre como variáveis do repositório ou da organização `SONAR_PROJECT_KEY` e `SONAR_ORGANIZATION`.
6. No workflow, execute o scanner Gradle depois dos testes e da geração do XML do JaCoCo.
7. Ative o status check do Sonar como obrigatório nas regras de proteção da branch quando a equipe quiser bloquear tecnicamente o merge.

Neste repositório, o workflow usa análise via Gradle e espera o resultado remoto com `sonar.qualitygate.wait=true`. Nenhum valor de token deve ser publicado na Wiki, em commits ou em logs.

## O que observar no resultado

O comentário do SonarQube Cloud na pull request pode indicar Quality Gate aprovado, reprovado ou não calculado. Também apresenta indicadores como novas issues, security hotspots, cobertura e duplicação em código novo.

“Quality Gate not computed” não é aprovação: significa que a análise ainda não produziu um resultado utilizável, normalmente por configuração incompleta, projeto não importado, token inválido ou ausência de análise compatível. Nesse caso, deve-se abrir os detalhes da análise e corrigir a integração antes de considerar a PR concluída.

O Sonar complementa, mas não substitui, os gates locais do Gradle, os testes e a revisão humana. Um resultado aprovado também não prova ausência de defeitos; regras podem gerar falsos positivos e precisam de avaliação contextual.

## SonarQube Community Build x SonarQube Cloud

| Aspecto | Community Build | SonarQube Cloud |
| --- | --- | --- |
| Hospedagem | Servidor administrado pela equipe | SaaS administrado pela SonarSource |
| Operação | Instalação, atualizações e backups próprios | Login, projeto e integração com CI |
| Controle | Maior controle de rede e infraestrutura | Menor manutenção operacional |
| Custo | Software comunitário; infraestrutura é responsabilidade da equipe | Plano Free para repositórios públicos; demais casos dependem do plano |
| Escolha neste projeto | Alternativa para laboratório ou ambiente controlado | Opção adotada para o pipeline do projeto |

## 1. Vídeos complementares sobre SonarQube

Os vídeos ajudam a visualizar os conceitos e dão uma base inicial. O vídeo de conteinerização está defasado em alguns pontos (imagens, requisitos e telas podem mudar), por isso a configuração atual deve sempre ser conferida na documentação oficial:

- **Conteinerização do SonarQube:** [Como executar o SonarQube em contêiner (YouTube)](https://youtu.be/9FI3fv0yUMM?si=Gblcz8pFrPFZerSP)
- **Conceitos do SonarQube:** [Explicação sobre SonarQube (YouTube)](https://youtu.be/HSFHgti6nXg?si=G9rSieguIL69u4TW)

Use os vídeos para compreender a ideia geral e as referências oficiais abaixo para nomes atuais, requisitos, integração com GitHub e planos do SonarQube Cloud.

## Referências oficiais

- [SonarQube Community Build — documentação](https://docs.sonarsource.com/sonarqube-community-build)
- [Instalação do SonarQube Community Build](https://docs.sonarsource.com/sonarqube-community-build/server-installation/introduction)
- [SonarQube Cloud — primeiros passos com GitHub](https://docs.sonarsource.com/sonarqube-cloud/getting-started/github)
- [SonarQube Cloud — integração com GitHub](https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/administering-your-projects/devops-platform-integration/github)
- [SonarQube Cloud — criação de projeto](https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/administering-your-projects/setting-up-project)
- [SonarQube Cloud — planos de assinatura](https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/managing-subscription/subscription-plans)
- [SonarQube Cloud — Quality Gates](https://docs.sonarsource.com/sonarqube-cloud/standards/managing-quality-gates/introduction-to-quality-gates)
