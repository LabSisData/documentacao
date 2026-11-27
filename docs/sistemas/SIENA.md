# SIENA: manual de manutenção

Sistema Escolar de Nutrição e Administração, aplicação interna de alimentação escolar. Referência: [b5629de](https://github.com/LabSisData/SIENA/commit/b5629de0fa3c82ce593282b20804b826e78a9c22). Consulte siena/versao.py para histórico; o README antigo não identifica a versão implantada.

## Arquitetura

flask_app/ contém Python 3.12, Flask, Jinja, CSS/JS sem framework, SQLAlchemy, Alembic/Flask-Migrate e MySQL 8.4 em produção. SQLite é aceito localmente. Gunicorn e Compose separam aplicação e banco. Não restaurar o Django legado.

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
| alunos.py, consumo_alunos.py, fila_alunos.py | Cadastro, ficha, consumo e atendimento |
| reconhecimento_facial.py | Módulo sensível, uso condicionado à aprovação institucional |
| temas_sazonais.py, saude.py, versao.py | Tema, health e histórico |
| templates, static | Layout e interface |

Fornecedor, vínculo/contrato, empenho, item, competência e lançamento são relacionados. Calendário e cardápio são compartilhados pelo campus. Backend é fonte dos cálculos, validações e permissões. JavaScript apresenta e envia solicitações.

## Regras que não podem regredir

AF (agricultura familiar) usa quantidade, preço, saldo quantitativo e financeiro do empenho. TCZ (terceirizada) usa lanche, almoço, tarifas, mercadoria/serviço e turnos. Preserve Decimal/centavos e critérios de arredondamento. Use referencia/v479.txt e testes de paridade.

Competência: ABERTA, FECHADA, PAGA. Fechamento grava fotografia financeira. Pagamento preserva fotografia e baixa saldos aplicáveis; estorno mantém trilha e reabre conforme contrato. Alterações que invalidem fechamento devem invalidar aceite/conferência. Testar NF AF/TCZ e exclusão apenas de competências abertas. Pagamento registrado não transfere dinheiro. Não apagar históricos para corrigir saldo.

### Substituição AF

Valor original = quantidade × preço unitário. A busca minimiza a diferença absoluta entre composição e original. Tolerância inclusiva R$ 4,00. Respeitar unidade de compra, múltiplos, saldo, contrato/empenho e preços reais; fora da tolerância, identificar divergência. Revalidar preços e saldos na confirmação. Pedido, entrega, reserva, consumo e pagamento são fatos distintos. Não baixar saldo duas vezes. [SUBSTITUICAO_PEDIDOS](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/SUBSTITUICAO_PEDIDOS_2026-11-11.md), [RESERVAS_E_CORTE](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/RESERVAS_E_CORTE_2026-11-11.md).

### Cardápio e consumo

Ciclo de oito semanas, semana selecionada, alterações confirmadas, alimentos, fichas técnicas e composição nutricional. Não inventar nutrientes, porções ou preços. A ficha individual contém dados pessoais e de saúde: acesso administrativo e finalidade restrita. Consumo por aluno precisa de alternativa manual e controle de duplicidade, preservando histórico. Não condicionar alimentação à biometria.

## Permissões

Usuario.permite em models.py e cada rota são referência de autorização. LEITURA consulta; OPERACAO opera; FINANCEIRO paga; ADMIN administra; AJUDANTE só recebe registrar_facial na revisão consultada. Estorno depende de pode_estornar; usuário inativo não opera. Não ampliar AJUDANTE para relatórios ou cadastro geral. Biometria e dados de saúde exigem avaliação de necessidade, proporcionalidade, base legal, melhor interesse dos alunos, retenção, segurança e aprovação institucional antes do uso real. A existência do módulo no código não é homologação. Não guardar fotos ou referências reais em testes/documentação. [Segurança](../SEGURANCA-E-QUALIDADE.md).

## Identidade e Natal

static/siena.css: navy #111B34, papel #F6F4F1, dourado #FFB000, footer #1A2140, superfície branca, verde semântico #17634D, system-ui. Sidebar e fluxos operacionais permanecem. templates/base.html contém layout e onda dupla do footer. Preserve marca e créditos SIENA. [Biblioteca visual](../IDENTIDADE-VISUAL.md).

Administração > Temas sazonais. Backend grava estado_sistema.tema_natalino (migração 58fcaec34f20). GET público fornece estado visual; GET/PUT administrativo exige administrar, escrita CSRF e auditoria. Carregamento condicional em static/js/christmas e static/css/christmas. Grinch no card Acessos rápidos; não interfere em tabela, nota fiscal ou pagamento. [TEMA_NATALINO](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/TEMA_NATALINO.md). Não instalar Analytics, Search Console ou sitemap interno.

## Execução e testes

Leia [flask_app/README.md](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/README.md) e os exemplos de ambiente. Python 3.12, segredo local aleatório >=32 caracteres, banco descartável.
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
SQLite usa caminho absoluto (sqlite:////...). Produção exige MySQL e configuração aprovada. Nunca copiar credenciais ou dados reais. Testes: SIENA_TEST_DATABASE_URL='' python -m pytest -q, em configuração descartável. [CI](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/.github/workflows/siena-flask.yml) testa SQLite, MySQL, concorrência, migrações, dependências, JS, pacote e imagem. Testar invariantes financeiras, duplicidade, rollback transacional, relatórios, perfis, calendário e consultas. SQLite não comprova concorrência em MySQL.

A liderança mantém volumes, backups, proxy/TLS e segredos. [PRODUCAO](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/PRODUCAO.md) e scripts/atualizar_site.sh após autorização. Nunca docker compose down -v em produção. Restore em banco isolado, migração controlada e rollback compatível. CI recente tinha falha e nova execução em andamento durante consulta; não declarar homologação integral.

## Referências

[Arquitetura](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/ARQUITETURA.md), [auditoria](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/AUDITORIA.md), [homologação](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/HOMOLOGACAO.md), [início novo](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/GUIA_CLIENTE_INICIO_NOVO.md), [cardápio/nutrição](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/CARDAPIO_NUTRICAO.md), [NF AF](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/NOTA_FISCAL_AF.md), [fila por matrícula/QR](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/FILA_ALUNOS.md), [relatório institucional](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/RELATORIO_PADRAO_INSTITUCIONAL_LSD.md), [UX](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/REVISAO_UX_FLUXOS_2026-11-20.md), [auditoria de uso real](https://github.com/LabSisData/SIENA/blob/b5629de0fa3c82ce593282b20804b826e78a9c22/flask_app/docs/AUDITORIA_USO_REAL_2026-11-11.md). Documentação de biometria é restrita à avaliação técnica autorizada no repositório de código. Relatórios datados são evidência histórica, não aprovação da versão atual.
