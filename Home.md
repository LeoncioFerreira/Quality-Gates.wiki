# Quality Gates em um projeto Kotlin

Trabalho prático sobre a implantação de critérios automáticos de qualidade em um sistema acadêmico Kotlin/JVM, integrando build, testes, cobertura, análise estática, estilo, revisão humana e SonarQube Cloud.

## Questão norteadora

> Como Quality Gates podem impedir a integração de alterações inadequadas sem transformar o desenvolvimento em um processo lento e burocrático?

## Objetivo

Pesquisar os fundamentos de Quality Gates, configurar ferramentas no pipeline de integração contínua e demonstrar, por meio de pull requests controladas, como uma alteração é reprovada, corrigida e posteriormente aprovada.

## Organização do trabalho

| Integrante | Tema | Página |
| --- | --- | --- |
| André Wesley | Fundamentos, CI/CD, DevOps, QA e revisão humana | [Acessar página](Fundamentos-de-Quality-Gates) |
| Leôncio Ferreira | Ferramentas, integração, SonarQube e reprodução técnica | [Ferramentas](Ferramentas-e-integracao-do-Quality-Gate) · [SonarQube e Cloud](SonarQube-e-SonarQube-Cloud) · [Reprodução](Reproducao-do-experimento) |
| Pedro Kauan | Testes automatizados e cobertura JaCoCo | [Acessar página](Testes-automatizados-e-cobertura) |
| Salomão Rodrigues | Métricas, Detekt e análise estática | [Acessar página](Metricas-e-analise-estatica) |
| Paulo Gabriel | Qualidade, segurança e SonarQube Cloud | [Acessar página](Qualidade-e-seguranca-de-software) |
| Ramona Vitória | Experimento de PR reprovada, corrigida e aprovada | [Acessar página](Experimento-PR-bloqueada-e-aprovada) |
| Equipe | Síntese, conclusões e referências consolidadas | [Conclusões](Conclusoes) · [Referências](Referencias) |

## Experimento central

O experimento é coordenado por **Ramona Vitória** e utiliza branches descartáveis para demonstrar falhas controladas de ktlint, Detekt e cobertura. Cada cenário deve registrar a execução reprovada, a correção e a posterior aprovação na mesma PR, sem integrar código intencionalmente defeituoso em `develop` ou `main`.

[Acessar a página do experimento](Experimento-PR-bloqueada-e-aprovada)

## Padrão das páginas

Cada página deve conter:

- explicação conceitual em linguagem clara;
- relação com os critérios adotados no projeto;
- resultados e evidências reais quando aplicável;
- benefícios, limitações e possíveis falsos positivos;
- referências confiáveis com títulos apresentados em português;
- conteúdo publicado exclusivamente nesta Wiki.

## Navegação

- [Fundamentos de Quality Gates](Fundamentos-de-Quality-Gates)
- [Ferramentas e integração do Quality Gate](Ferramentas-e-integracao-do-Quality-Gate)
- [SonarQube e SonarQube Cloud](SonarQube-e-SonarQube-Cloud)
- [Testes automatizados e cobertura](Testes-automatizados-e-cobertura)
- [Métricas e análise estática](Metricas-e-analise-estatica)
- [Qualidade e segurança de software](Qualidade-e-seguranca-de-software)
- [Experimento: PR bloqueada e aprovada](Experimento-PR-bloqueada-e-aprovada)
- [Reprodução do experimento](Reproducao-do-experimento)
- [Conclusões](Conclusoes)
- [Referências](Referencias)

## Repositório

[Acessar o código-fonte no GitHub](https://github.com/LeoncioFerreira/Quality-Gates)
