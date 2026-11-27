# Como manter a documentação atualizada

Este procedimento vale para todos os sistemas web, aplicativos móveis e APIs do LSD. A atualização documental faz parte da entrega de código, inclusive quando a implementação é feita com agentes de IA. O objetivo é permitir que outro membro compreenda e mantenha o sistema sem depender do autor da mudança.

## 1. Responsabilidades

| Responsável | Atribuição |
|---|---|
| Autor da alteração | Inspecionar o código, atualizar os documentos afetados, executar testes e registrar evidências. |
| Responsável técnico do sistema | Revisar a correspondência entre código e documentação, regras de negócio e pendências. |
| Liderança do LSD | Aprovar alterações de padrões comuns, autorizar integrações institucionais, publicação e implantação. |
| Agente de IA | Seguir este procedimento, consultar as fontes reais, propor mudanças documentais e declarar o que não conseguiu verificar. Não publicar sem autorização. |

A saída de um membro não deve impedir a manutenção. Cada projeto precisa ter um responsável técnico identificado pelo laboratório, sem depender de uma conta pessoal para guardar o conhecimento.

## 2. Onde registrar cada informação

| Local | Conteúdo |
|---|---|
| README.md do projeto | Finalidade, stack, execução local, testes, configuração de exemplo e links para manuais. |
| docs/ do projeto | Contratos detalhados, módulos, modelos, migrações, regras de negócio, integrações e manutenção. |
| docs/sistemas/<SISTEMA>.md deste repositório | Mapa vigente do código, funções principais, cuidados e referência da revisão consultada. |
| docs/LSD-PADRAO-GERAL-DE-SISTEMAS.md | Requisitos transversais aprovados, aplicáveis a mais de um projeto. |
| docs/IDENTIDADE-VISUAL.md e assets/ | Identidade vigente, recursos reutilizáveis e exemplos reais ou sintéticos identificados. |
| docs/SEGURANCA-E-QUALIDADE.md | Controles transversais e critérios de teste; detalhes específicos ficam no manual do sistema. |
| docs/NOVOS-SISTEMAS-E-APLICATIVOS.md | Requisitos comuns para produtos novos. |
| PR, Git e registro de decisão no projeto | Justificativa, revisão, testes, autor e evidências da mudança. |

O código aprovado é a fonte de verdade para o comportamento implementado. O padrão central define requisitos; não implica que todos os projetos já os cumpram. Use links para detalhes específicos em vez de copiar longos trechos entre repositórios. Não atualizar todos os arquivos indiscriminadamente: revise somente os afetados e seus links.

## 3. Quando atualizar

- Em todo PR de código, verificar impacto documental. Se não houver mudança de contrato, procedimento, regra ou interface documentada, registrar a justificativa no PR.
- Antes de liberar nova versão, conferir README, manual específico, dependências, configuração, testes, migrações e instruções de recuperação aplicáveis.
- Ao adicionar um projeto, criar seu manual e incluí-lo no índice central. Identificar tecnologia, responsável, finalidade, público e regras de segurança.
- Ao mudar padrão visual, segurança, arquitetura institucional ou processo de entrega, atualizar a referência comum após aprovação.
- Ao transferir responsabilidade, revisar instruções de execução e manutenção com o novo membro.
- Mensalmente, como rotina recomendada, o responsável técnico verifica links, comandos, revisão de referência, componentes e requisitos ainda aplicáveis. Corrigir divergências identificadas; não alterar datas sem revisão real.

## 4. Fluxo para cada alteração

### Antes de desenvolver

1. Consulte o README, o manual específico e os padrões do LSD. Confirme o escopo e a branch autorizada.
2. No repositório de código, confira o estado do checkout e anote a revisão de referência:

```bash
git status --short
git branch --show-current
git rev-parse HEAD
```

3. Identifique quais módulos, dados, rotas, telas, permissões, configurações ou comandos serão afetados. Leia os documentos correspondentes.
4. Use ambiente de desenvolvimento com dados sintéticos. Não copie segredos, volumes ou bancos de produção.

### Durante o desenvolvimento

5. Atualize as instruções diretamente nos arquivos vigentes do projeto. Use nomes de funções, arquivos e contratos que existam no código.
6. Se a alteração modificar o mapa central, a interface de referência ou requisitos comuns, prepare também a alteração no repositório documentacao, vinculada ao mesmo trabalho.
7. Execute os testes pertinentes. Diferencie teste aprovado, falha, teste não executado e validação operacional pendente. Não invente resultados.
8. Em alterações visuais, produza exemplos de desktop e mobile sem dados reais. Inclua rota, viewport, tema e revisão de origem; remova imagens substituídas do guia ativo.

### Revisão e publicação

9. Revise o diff documental: nomes de arquivos e rotas, comandos, links, requisitos, versão, permissões e informação sensível.
10. Abra PR de código com a documentação local atualizada. Quando necessário, abra PR relacionado no repositório documentacao. Inclua links recíprocos entre os PRs ou identifique os commits correspondentes.
11. Após aprovação e integração do código, confirme o commit efetivo da branch principal. Ajuste o manual central e sua revisão de referência para refletir somente o código integrado; não descreva funcionalidade ainda pendente como existente.
12. O responsável técnico confere os dois repositórios e aprova a conclusão. Publicação do acervo e implantação em produção são ações distintas e precisam de autorização conforme o fluxo do laboratório.

## 5. Como editar o acervo central

Clone o repositório privado com acesso autorizado e crie uma branch exclusiva. Execute em uma pasta de trabalho adequada, sem sobrescrever checkout existente:

```bash
git clone https://github.com/LabSisData/documentacao.git
cd documentacao
git switch main
git pull --ff-only
git switch -c docs/nome-do-sistema-assunto
```

Edite os Markdown e recursos necessários. Antes de registrar a mudança:

```bash
git status --short
git diff --check
git diff
```

Selecione os arquivos revisados explicitamente com git add, confira git diff --cached e faça um commit descritivo, por exemplo: docs(siena): atualizar mapa de módulos de cardápio. Envie a branch e abra PR somente quando autorizado. Não force push nem sobrescreva mudanças de outros membros. Se main avançar durante o trabalho, reconcilie o conteúdo e revise novamente antes de integrar.

## 6. Conteúdo obrigatório da atualização

| Tipo de mudança | Informação que precisa acompanhar o código |
|---|---|
| Nova funcionalidade | Finalidade, fluxo, arquivos, regras, permissões, casos de erro e testes. |
| Rota ou API | Método, caminho, autenticação, autorização por objeto, entrada, saída, status e compatibilidade. |
| Banco ou cálculo | Modelos, invariantes, precisão, migração, integridade, restore e rollback. |
| Interface | Tokens, componentes, comportamento responsivo, acessibilidade, exemplos e arquivos de origem. |
| Dependência/configuração | Versão, motivo, configuração de exemplo sem valores reais, instalação, auditoria e impacto. |
| Segurança/privacidade | Controle, finalidade, dados tratados, acesso, testes negativos e limites conhecidos. |
| Integração externa | Contrato, responsável, dados transmitidos, limites, falha, recuperação e autorização. |
| Aplicativo móvel/PWA | Plataformas, SDK, build, permissões, armazenamento, offline, atualização, testes em dispositivos. |
| Remoção de recurso | Remover instruções, imagens e referências que não se aplicam; revisar links e consumidores. |

## 7. Redação e limpeza

Escreva em português claro, no modo de instrução técnica, com comandos completos e explicação dos efeitos. Use Markdown e caminhos relativos para arquivos do mesmo repositório. A skill Humanizer pode auxiliar na revisão de linguagem, quando disponível, sem alterar fatos, código ou requisitos.

Não acumule relatórios de progresso, ideias descartadas, versões de layout substituídas ou métricas antigas nos manuais vigentes. Substitua o conteúdo que deixou de se aplicar; o Git preserva o histórico. Registros de auditoria e evidências que precisam ser retidos permanecem nos locais próprios do projeto, sem virar instruções atuais. Não reescreva evidências de testes anteriores.

Não inclua senhas, tokens, chaves, arquivos .env reais, backups, imagens de alunos, biometria, registros financeiros privados ou dados de saúde. Verifique também capturas, logs, metadados de imagens e exemplos. Se houver dúvida sobre a divulgação de um arquivo, não o publique até revisão.

## 8. Versão e rastreabilidade

Cada manual específico registra a data da revisão e o commit de código efetivamente consultado. Atualize essa referência somente após conferir o código. Não confundir versão do código, revisão da documentação e versão em produção. Para mudanças transversais aprovadas, atualize a versão e data do padrão geral.

Use o [modelo de atualização documental](modelos/ATUALIZACAO-DOCUMENTAL.md) como checklist no PR. Se a documentação central não puder ser atualizada por falta de permissão ou conflito, registre os arquivos afetados, motivo e responsável pela pendência. Não declare a entrega integralmente concluída.

## 9. Critérios para concluir

- [ ] Documentos afetados foram revisados ou a ausência de impacto foi justificada.
- [ ] O manual descreve apenas comportamento vigente e requisitos aprovados, distinguindo pendências.
- [ ] Caminhos, links, comandos, versões e referências de código conferem.
- [ ] Testes e limitações foram registrados com evidências reais.
- [ ] Exemplos não contêm dados pessoais ou credenciais.
- [ ] O PR central, quando necessário, está vinculado ao PR do projeto.
- [ ] A revisão de referência corresponde ao código integrado.
- [ ] O responsável técnico aprovou a atualização documental.
- [ ] Publicação e implantação seguiram as autorizações do laboratório.

Leituras complementares: [continuidade](CONTINUIDADE.md), [padrão geral](LSD-PADRAO-GERAL-DE-SISTEMAS.md), [novos projetos](NOVOS-SISTEMAS-E-APLICATIVOS.md), [identidade visual](IDENTIDADE-VISUAL.md) e [segurança](SEGURANCA-E-QUALIDADE.md).
