# SIENA: manual de manutenção

Sistema Escolar de Nutrição e Administração, aplicação interna de alimentação escolar. Referência: [9863802](https://github.com/LabSisData/SIENA/commit/9863802daf2efac433ab32031561cce853d80cc5). A revisão consultada registra versão 0.2.0-rc.22 em siena/versao.py. Consulte esse arquivo na branch em uso para determinar a versão do código.

## Arquitetura

flask_app/ contém Python 3.12, Flask, Jinja, CSS/JS sem framework, SQLAlchemy, Alembic/Flask-Migrate e MySQL 8.4 em produção. SQLite é aceito localmente. Gunicorn e Compose separam aplicação e banco.

| Arquivo relativo a flask_app/siena | Responsabilidade |
|---|---|
| __init__.py, configuracao.py, web.py | App, configuração, rotas e transações HTTP |
| models.py, autenticacao.py | Dados, sessões, perfis e login |
| calculos.py, operacao.py | Cálculos e estados financeiros |
| cadastros.py, planejamento.py, gestao_cardapio.py | Cadastros, calendário, cardápio |
| pedidos.py, reservas.py | Substituições, entregas, reservas/conciliação |
| nutricao.py, importacao_cardapio.py | Base nutricional, fichas e ciclo |
| documentos.py, relatorios.py, atesto_* | Demonstrativos, atestos, PDF |
| importacao.py | Importação conciliada do legado |
| alunos.py, opcoes_alunos.py, consumo_alunos.py, fila_alunos.py | Cadastro, ficha, consumo e atendimento |
| reconhecimento_facial.py | Módulo sensível, uso condicionado à aprovação institucional |
| temas_sazonais.py, saude.py, versao.py | Tema, health e histórico |
| templates, static | Layout e interface |

Fornecedor, vínculo/contrato, empenho, item, competência e lançamento são relacionados. Calendário e cardápio são compartilhados pelo campus. Backend é fonte dos cálculos, validações e permissões. JavaScript apresenta e envia solicitações.

## Regras que não podem regredir

AF (agricultura familiar) usa quantidade, preço, saldo quantitativo e financeiro do empenho. TCZ (terceirizada) usa lanche, almoço, tarifas, mercadoria/serviço e turnos. Preserve Decimal/centavos e critérios de arredondamento. Use referencia/v479.txt e testes de paridade.

Competência: ABERTA, FECHADA, PAGA. Fechamento grava fotografia financeira. Pagamento preserva fotografia e baixa saldos aplicáveis; estorno mantém trilha e reabre conforme contrato. Alterações que invalidem fechamento devem invalidar aceite/conferência. Testar NF AF/TCZ e exclusão apenas de competências abertas. Pagamento registrado não transfere dinheiro. Não apagar históricos para corrigir saldo.

### Substituição AF

Valor original = quantidade × preço unitário. A busca minimiza a diferença absoluta entre composição e original. Tolerância inclusiva R$ 4,00. Respeitar unidade de compra, múltiplos, saldo, contrato/empenho e preços reais; fora da tolerância, identificar divergência. Revalidar preços e saldos na confirmação. Pedido, entrega, reserva, consumo e pagamento são fatos distintos. Não baixar saldo duas vezes. [SUBSTITUICAO_PEDIDOS](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/docs/SUBSTITUICAO_PEDIDOS_2026-11-11.md), [RESERVAS_E_CORTE](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/docs/RESERVAS_E_CORTE_2026-11-11.md).

### Cardápio e consumo

Ciclo de oito semanas, semana selecionada, alterações confirmadas, alimentos, fichas técnicas e composição nutricional. Não inventar nutrientes, porções ou preços. A ficha individual contém dados pessoais e de saúde: acesso administrativo e finalidade restrita. Consumo por aluno precisa de alternativa manual e controle de duplicidade, preservando histórico. Não condicionar alimentação à biometria.

## Permissões

Usuario.permite em models.py e cada rota são referência de autorização. LEITURA consulta; OPERACAO opera; FINANCEIRO paga; ADMIN administra; AJUDANTE só recebe registrar_facial na revisão consultada. Estorno depende de pode_estornar; usuário inativo não opera. Não ampliar AJUDANTE para relatórios ou cadastro geral. Biometria e dados de saúde exigem avaliação de necessidade, proporcionalidade, base legal, melhor interesse dos alunos, retenção, segurança e aprovação institucional antes do uso real. A existência do módulo no código não é homologação. Não guardar fotos ou referências reais em testes/documentação. [Segurança](../SEGURANCA-E-QUALIDADE.md).

## Identidade e Natal

static/siena.css: navy #111B34, papel #F6F4F1, dourado #FFB000, footer #1A2140, superfície branca, verde semântico #17634D, system-ui. Sidebar e fluxos operacionais permanecem. templates/base.html contém layout e onda dupla do footer. Preserve marca e créditos SIENA. [Biblioteca visual](../IDENTIDADE-VISUAL.md).

Administração > Temas sazonais. Backend grava estado_sistema.tema_natalino (migração 58fcaec34f20). GET público fornece estado visual; GET/PUT administrativo exige administrar, escrita CSRF e auditoria. Carregamento condicional em static/js/christmas e static/css/christmas. Grinch no card Acessos rápidos; não interfere em tabela, nota fiscal ou pagamento. [TEMA_NATALINO](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/docs/TEMA_NATALINO.md). Não instalar Analytics, Search Console ou sitemap interno.

## Execução e testes

Leia [flask_app/README.md](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/README.md) e os exemplos de ambiente. Python 3.12, segredo local aleatório >=32 caracteres, banco descartável.
```bash
cd flask_app
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
export SIENA_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
export SIENA_PRODUCTION=0
export SIENA_DATABASE_URL="sqlite:///$(mktemp -d)/siena.db"
flask --app siena db upgrade
flask --app siena criar-usuario
flask --app siena run --host 127.0.0.1 --port 8000
```
SQLite usa caminho absoluto (sqlite:////...). Produção exige MySQL e configuração aprovada. Nunca copiar credenciais ou dados reais. Testes: SIENA_TEST_DATABASE_URL='' python -m pytest -q, em configuração descartável. [CI](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/.github/workflows/siena-flask.yml) testa SQLite, MySQL, concorrência, migrações, dependências, JS, pacote e imagem. Testar invariantes financeiras, duplicidade, rollback transacional, relatórios, perfis, calendário e consultas. SQLite não comprova concorrência em MySQL.

A liderança mantém volumes, backups, proxy/TLS e segredos. [PRODUCAO](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/docs/PRODUCAO.md) e scripts/atualizar_site.sh após autorização. Nunca docker compose down -v em produção. Restore em banco isolado, migração controlada e rollback compatível. Verifique a execução de CI correspondente à revisão que será entregue.

## Referências operacionais

[Arquitetura](https://github.com/LabSisData/SIENA/blob/main/flask_app/docs/ARQUITETURA.md), [homologação](https://github.com/LabSisData/SIENA/blob/main/flask_app/docs/HOMOLOGACAO.md), [cardápio/nutrição](https://github.com/LabSisData/SIENA/blob/main/flask_app/docs/CARDAPIO_NUTRICAO.md), [NF AF](https://github.com/LabSisData/SIENA/blob/main/flask_app/docs/NOTA_FISCAL_AF.md), [produção](https://github.com/LabSisData/SIENA/blob/main/flask_app/docs/PRODUCAO.md).

## Mapa de manutenção por tarefa

Caminhos relativos a flask_app/siena/.

| Tarefa | Backend | Interface / cuidados |
|---|---|---|
| Cadastro e vínculo de fornecedor | cadastros.py, models.py, web.py | cadastro.html, cadastro_fluxo.html; manter vínculos e histórico |
| Competência, consumo e fechamento | calculos.py, operacao.py, models.py | competencia.html, grade_mensal.html, consumo.html; preservar Decimal, saldos e fotografia |
| Pedidos e substituições | pedidos.py, reservas.py | pedido.html, pedidos.html, pedido_reserva.html; preservar limites, conciliação e idempotência |
| Cardápio e calendário | planejamento.py, gestao_cardapio.py, nutricao.py, importacao_cardapio.py | cardapio_*.html, calendario*.html; semana vigente 1–8, exceções e feriados |
| Relatórios e notas fiscais | relatorios.py, documentos.py, atesto_*.py | relatorios*.html, nota_af.html, notas_tcz.html; conferir totais, PDF, impressão e autorização |
| Alunos e consumo individual | alunos.py, opcoes_alunos.py, consumo_alunos.py, fila_alunos.py | consumo_alunos.html, ficha_aluno.html, fila_alunos.html; minimizar dados, evitar duplicidade, acesso restrito |
| Autenticação | autenticacao.py, models.py, configuracao.py, web.py | login.html, base.html; testar cada perfil, sessão e CSRF |
| Aparência | static/siena.css, templates/base.html, _componentes.html, temas_sazonais.py | preservar layout, onda, footer, marca, Grinch sazonal, impressão e foco |
| Versão e operação | versao.py, saude.py, cli.py, migrations/ (em flask_app) | atualização de versão, health, migração e restore |

## Rotas principais

| Rota | Uso |
|---|---|
| /login, /logout | Autenticação e encerramento de sessão |
| /cadastros/<entidade> | Gestão de cadastros |
| /competencias, /competencias/<pk>/grade, /competencias/<pk>/acao | Competências e operações |
| /pedidos, /pedidos/previa, /pedidos/<pk>/entregas | Pedidos e entregas |
| /cardapio, /cardapio/semana-atual, /cardapio/publico | Consulta e semana de referência; publicação conforme classificação |
| /consumo/alunos | Consumo individual, restrito |
| /relatorios, /auditoria, /importacoes | Consulta e gestão autorizadas |
| /administracao/temas, /api/admin/tema-natalino | Administração visual |
| /health, /live | Verificações operacionais |

O método HTTP e as permissões de cada operação estão em web.py. Não converter escrita em GET nem expor informações de aluno em URLs públicas, caches ou telemetria. Recursos com dados sensíveis exigem análise institucional antes de uso.

## Entrega de uma atualização

- Abra branch, registre baseline SQLite e, para operações transacionais, MySQL descartável. Confira perfis e fixtures sintéticas.
- Alteração de cálculo: teste valor zero, arredondamento, limites, saldo insuficiente, fechamento, estorno e concorrência.
- Alteração de dados: migração Alembic revisada, upgrade em banco de teste, restauração e compatibilidade com rollback; nunca editar banco de produção manualmente.
- Alteração de interface: manter sidebar, tabelas, formulário, estado de foco, feedback, impressão, responsividade e permissões. Verificar JS assíncrono e respostas atrasadas.
- Atualize versao.py para mudança de produto aprovada, README e mapa de manutenção quando houver novo módulo, rota ou regra. Registre comandos, testes, configuração e riscos.
- CI deve passar na revisão entregue. A liderança autoriza integração e implantação; preserve volumes e segredos.

## Atualização deste manual

Em cada alteração, revise o mapa de código, as regras e os cuidados afetados. Atualize a referência da revisão somente após conferir o commit integrado. Siga o [procedimento de atualização documental](../ATUALIZACAO-DA-DOCUMENTACAO.md) e use o [modelo de registro](../modelos/ATUALIZACAO-DOCUMENTAL.md) no PR.
