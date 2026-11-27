# Continuidade do conhecimento

A atualização documental é parte obrigatória da entrega. Siga o [procedimento de atualização da documentação](ATUALIZACAO-DA-DOCUMENTACAO.md) e o [modelo de registro no PR](modelos/ATUALIZACAO-DOCUMENTAL.md).

## Entrada de novo membro

1. Solicite acesso ao repositório correto. Leia README, manual específico, identidade e segurança. Confirme responsável e escopo.
2. Clone a branch principal. Registre commit, stack, versão e comandos. Configure banco descartável; não peça credenciais de produção.
3. Execute testes antes de alterar código. Registre falhas atuais e identifique seu impacto. Explore fluxos com dados sintéticos, perfis e regras de negócio.
4. Abra branch; defina tarefa, arquivos, critérios de aceite, riscos e rollback. Faça mudanças pequenas e reversíveis.
5. Revise diff, testes e capturas antes/depois. Envie PR conforme autorização.
6. Atualize README e manual quando mudar contrato, regra ou operação. Atualize padrão comum quando a decisão vale para todo o LSD.

## Registro de decisão

Crie docs/decisoes/AAAA-MM-DD-assunto.md no repositório do projeto. Registre problema, decisão aprovada, arquivos/rotas, impacto em segurança/dados, migração/compatibilidade, testes e resultados, rollback, pendências, responsável e commit/PR. Não guardar chat integral, dados privados ou logs não sanitizados.

## Checklist

- [ ] Escopo, branch e diff verificados; contratos preservados.
- [ ] Testes de unidade, integração, segurança e regressão conforme risco.
- [ ] Desktop/mobile, teclado e estados verificados; capturas sintéticas.
- [ ] Migração e rollback documentados; sem operação destrutiva não aprovada.
- [ ] Manual e comandos atualizados, riscos conhecidos e CI verificados; PR central relacionado quando necessário.
- [ ] Nenhum dado pessoal, segredo ou banco real entrou no Git.
- [ ] Publicação e implantação autorizadas separadamente.

## Evidências visuais

Registre data, commit, viewport, rota, tema e origem (captura real, homologação sintética, protótipo). Recorte a barra de endereço e desktop; não exponha contas, alunos, matrículas, notas, finanças, fotos privadas ou cookies. Use dados inventados. Guarde PNG/WebP legível e SVGs de componentes no acervo central, com descrição. Não arquivar evidência biométrica real.

## Governança

O acervo central descreve padrões comuns. O repositório de código é fonte de verdade para regras e contratos. Mantenha os guias ativos alinhados ao código vigente. Remova do texto atual instruções e propostas que deixaram de se aplicar; o Git mantém o histórico. O membro deve conseguir desenvolver sem acessar produção nem depender de conversas privadas.

## O que atualizar na documentação junto ao código

| Mudança | Atualização necessária |
|---|---|
| Nova tela, rota ou endpoint | Mapa do sistema, método, autorização, entrada/saída, estados e testes |
| Modelo de dados ou cálculo | Modelo, invariantes, migração, compatibilidade, casos de teste e rollback |
| Configuração ou dependência | .env.example sem valores reais, instruções de instalação, lock e auditoria |
| Interface, tema ou assets | Tokens, arquivos de referência, exemplos desktop/mobile, acessibilidade |
| Integração externa | Finalidade, contrato, tratamento de falha, segurança, dados transmitidos e responsável |
| Versão/entrega | Versão, commit, escopo, comandos, evidências e riscos ainda vigentes |

O README deve ensinar a executar e testar o projeto do zero. O manual específico deve explicar o caminho do código e as regras que precisam continuar funcionando. O acervo central contém apenas instruções e exemplos que se aplicam ao sistema; decisões anteriores permanecem no Git, não no guia de trabalho.
