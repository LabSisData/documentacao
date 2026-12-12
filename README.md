# Documentação técnica do LSD

Laboratório de Sistemas e Dados, IFCE Campus Maranguape. Manual de referência para desenvolver, manter e entregar sistemas web, aplicativos móveis e APIs.

| Documento | Quando consultar |
|---|---|
| [Padrão geral](docs/LSD-PADRAO-GERAL-DE-SISTEMAS.md) | Requisitos comuns e critérios de aceite |
| [Novos sistemas e aplicativos](docs/NOVOS-SISTEMAS-E-APLICATIVOS.md) | Planejamento, arquitetura, estrutura de código e entrega |
| [Identidade visual](docs/IDENTIDADE-VISUAL.md) | Paleta, componentes, footer, ondas e mascotes |
| [Segurança e qualidade](docs/SEGURANCA-E-QUALIDADE.md) | Controles e testes |
| [Sistemas internos](docs/REQUISITOS-SISTEMAS-INTERNOS.md) | Requisitos de SIENA, SISGECE, Corrige Aí e equivalentes |
| [LSD-SITE](docs/sistemas/LSD-SITE.md) | Mapa do código e manutenção do portal |
| [SIENA](docs/sistemas/SIENA.md) | Mapa do código, regras de negócio e manutenção |
| [Como atualizar a documentação](docs/ATUALIZACAO-DA-DOCUMENTACAO.md) | Procedimento obrigatório, responsabilidades e critérios de entrega |
| [Manutenção e continuidade](docs/CONTINUIDADE.md) | Rotina de trabalho, revisão, documentação e passagem de conhecimento |
| [Galeria e componentes](assets/README.md) | Referências visuais e arquivos reutilizáveis |

## Imagens

A [galeria de imagens](assets/README.md#imagens) reúne marcas, fotografias, ilustrações e capturas do LSD. Para interfaces web, baixe a [logo oficial em SVG](assets/logo-lsd.svg), que pode ser redimensionada sem perder nitidez.

## Código de referência

| Sistema | Revisão consultada em 27/11/2026 |
|---|---|
| [LSD-SITE](https://github.com/LabSisData/LSD-SITE) | [505549d](https://github.com/LabSisData/LSD-SITE/commit/505549d765944e8e25129eb2bddd4048f03da405) |
| [SIENA](https://github.com/LabSisData/SIENA) | [9863802](https://github.com/LabSisData/SIENA/commit/9863802daf2efac433ab32031561cce853d80cc5) |
| [SISGECE](https://github.com/LabSisData/SISGECE) | Consultar código e manual próprio |
| Corrige Aí | Consultar código e manual próprio |

A revisão consultada identifica o código usado como referência, não a versão implantada. Antes de alterar uma funcionalidade, confira a branch atual, os testes e o contrato efetivo. A documentação deve acompanhar o código aprovado. Use dados sintéticos, preserve regras e permissões, e não publique credenciais, bases reais ou informações escolares.

## Manter este acervo

A documentação faz parte de toda entrega de código. Antes de concluir um PR, siga o [procedimento de atualização](docs/ATUALIZACAO-DA-DOCUMENTACAO.md) e use o [modelo de registro](docs/modelos/ATUALIZACAO-DOCUMENTAL.md). Atualize os manuais afetados junto com a implementação aprovada; retire do conteúdo vigente instruções que deixaram de se aplicar. A liderança aprova mudanças de padrões comuns.
