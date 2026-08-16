# Experimento: PR bloqueada e aprovada

**Responsável:** Ramona Vitória
**Prazo:** 17/08/2026

## Perguntas orientadoras

- Como demonstrar que um critério impeditivo realmente bloqueia uma pull request?
- Quais informações permitem identificar a ferramenta e a regra responsáveis pela reprovação?
- Como registrar a correção e a aprovação posterior na mesma pull request?
- Como a revisão humana complementa os checks automáticos?
- Quais cuidados evitam que falhas intencionais ou informações confidenciais sejam integradas ao projeto?

## Experimentos

- organizar um cenário controlado de reprovação pelo ktlint;
- organizar um cenário controlado de reprovação pelo Detekt;
- organizar um cenário controlado de reprovação por cobertura JaCoCo;
- acompanhar os resultados correspondentes no SonarQube Cloud;
- registrar uma revisão humana em pelo menos uma PR experimental;
- corrigir cada falha e demonstrar a aprovação posterior.

## Evidências

Registrar links e capturas legíveis das pull requests, commits, execuções reprovadas, mensagens de erro, correções, novas execuções aprovadas e resultados do SonarQube Cloud.

## Análise

Explicar a causa de cada reprovação, a correção aplicada, a diferença entre critérios automáticos e revisão humana, os benefícios observados, as limitações e os possíveis falsos positivos.

## Cuidados

- Não integrar falhas intencionais em `develop` ou `main`.
- Não expor tokens, secrets ou informações pessoais nas evidências.
- Não regenerar baselines nem desativar regras apenas para obter aprovação.
- Fechar sem merge as PRs criadas exclusivamente para demonstrar falhas.

## Referências

Incluir documentação oficial das ferramentas e fontes técnicas confiáveis efetivamente utilizadas.
