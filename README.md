# Agente de IA para QA

> Criar skills e um agente de IA para acelerar e padronizar a criação de cenários e testes automatizados do repositório QA-Testing.

## Objetivo

Elaboração de um agente de IA com skills para padronizar e acelerar a criação de testes. Cada skill é um manual em texto que ensina o agente a executar uma etapa do fluxo de testes do jeito do projeto, o resultado final sempre passa por revisão humana.

## Contexto

Este projeto foi feito pensando no repositório [QA-Testing](https://github.com/FGassi/QA-Testing), onde as skills são aplicadas. A versão em uso fica no QA-Testing, e este repositório é um retrato dela, apenas para exposição.

## Skills

| Skill | Funcionalidade |
|---|---|
| `escrever-cenarios-gherkin` | Gera cenários em Gherkin a partir de uma user story com critérios de aceitação e indica qual cenário cobre cada critério | 
| Automação de cenários | Gera o teste em Playwright e a classe POM a partir de cenários Gherkin aprovados | 

## Como funciona o fluxo

1. Você fornece a user story, os critérios de aceitação, os códigos da story e do requisito e os detalhes do que será testado (telas e campos, ou endpoint e parâmetros).
2. A skill de cenários devolve um rascunho em Gherkin, só em texto, e uma lista que mostra qual cenário cobre cada critério.
3. Você revisa e cadastra os cenários aprovados no BesTest.
4. A skill de automação (planejada) gera o teste e a classe POM a partir do Gherkin aprovado.
5. Você revisa o código antes de ele entrar no repositório.

A IA gera os rascunhos, e a revisão e a aprovação são sempre humanas.

## Adendo

As skills elaboradas seguem as convenções do projeto QA-Testing: o padrão dos cenários (título com `[UI]` ou `[API]`, tags da story e `@AQ-REQ`, estrutura Given/When/Then), o uso do BesTest e a organização do repositório. Para usá-las em outro projeto, essas regras precisam ser adaptadas.

## Resultados

Em breve: tempo, erros e retrabalho de uma story feita à mão e de outra feita com as skills.
Dados atuais: Finalização de 2 epics - 2 meses.