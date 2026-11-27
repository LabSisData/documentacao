# Continuidade do conhecimento

## Entrada de novo membro

1. Solicite acesso ao repositório correto. Leia README, manual específico, identidade e segurança. Confirme responsável e escopo.
2. Clone a branch principal. Registre commit, stack, versão e comandos. Configure banco descartável; não peça credenciais de produção.
3. Execute testes antes de alterar código. Registre falhas existentes. Explore fluxos com dados sintéticos, perfis e regras de negócio.
4. Abra branch; defina tarefa, arquivos, critérios de aceite, riscos e rollback. Faça mudanças pequenas e reversíveis.
5. Revise diff, testes e capturas antes/depois. Envie PR conforme autorização.
6. Atualize README e manual quando mudar contrato, regra ou operação. Atualize padrão comum quando a decisão vale para todo o LSD.

## Registro de decisão

Crie docs/decisoes/AAAA-MM-DD-assunto.md no repositório do projeto. Registre problema, decisão aprovada, alternativas rejeitadas, arquivos/rotas, impacto em segurança/dados, migração/compatibilidade, testes e resultados, rollback, pendências, responsável e commit/PR. Não guardar chat integral, dados privados ou logs não sanitizados.

## Checklist

- [ ] Escopo, branch e diff verificados; contratos preservados.
- [ ] Testes de unidade, integração, segurança e regressão conforme risco.
- [ ] Desktop/mobile, teclado e estados verificados; capturas sintéticas.
- [ ] Migração e rollback documentados; sem operação destrutiva não aprovada.
- [ ] Manual e comandos atualizados, riscos conhecidos e CI verificados.
- [ ] Nenhum dado pessoal, segredo ou banco real entrou no Git.
- [ ] Publicação e implantação autorizadas separadamente.

## Evidências visuais

Registre data, commit, viewport, rota, tema e origem (captura real, homologação sintética, protótipo). Recorte a barra de endereço e desktop; não exponha contas, alunos, matrículas, notas, finanças, fotos privadas ou cookies. Use dados inventados. Guarde PNG/WebP legível e SVGs de componentes no acervo central, com descrição. Não arquivar evidência biométrica real.

## Governança

O acervo central descreve padrões comuns. O repositório de código é fonte de verdade para regras e contratos. Não apague evidências antigas: marque data, revisão e status. Proposta rejeitada não volta a ser requisito sem nova aprovação. O membro deve conseguir desenvolver sem acessar produção nem depender de conversas privadas.
