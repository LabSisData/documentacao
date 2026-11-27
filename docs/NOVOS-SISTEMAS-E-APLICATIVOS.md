# Desenvolvimento de novos sistemas e aplicativos do LSD

Este padrão se aplica a sites públicos, sistemas web internos, aplicativos móveis (nativos ou multiplataforma), PWA e APIs. Os requisitos marcados como obrigatórios devem ser atendidos quando aplicáveis à tecnologia. Não impor uma única linguagem ou framework a todos os produtos.

## 1. Antes de iniciar

| Decisão | Entrega |
|---|---|
| Finalidade e usuários | Problema, público, fluxos principais, papéis, critérios de aceite |
| Dados e riscos | Campos coletados, classificação, finalidade, retenção, autorização, dependências externas |
| Arquitetura | Stack e versões suportadas, componentes, fronteiras de confiança, armazenamento e contratos |
| Experiência | Fluxo de navegação, estados, responsividade, acessibilidade, identidade LSD |
| Operação | Ambiente local, testes, configuração, migração, backup/restore, rollback e responsável |

Obter aprovação de escopo e arquitetura antes de criar dependências de infraestrutura ou integrações institucionais. Dados reais não são necessários para construir o produto.

## 2. Organização de código

Estrutura proposta para projetos novos; adaptar nomes à stack. Não reorganizar repositório existente só para seguir este exemplo.

```text
projeto/
  README.md              # finalidade, instalação, testes e links
  docs/                  # arquitetura, dados, API, segurança, manutenção
  src/                   # código de aplicação
    presentation/        # telas, componentes, navegação e tema
    application/         # casos de uso e orquestração
    domain/              # regras de negócio e modelos
    infrastructure/      # banco, rede e integrações
  migrations/            # evolução versionada do banco, se houver
  tests/                 # unidade, integração, segurança, regressão
  assets/                # marca e recursos licenciados
  .env.example           # nomes de variáveis; valores de exemplo não secretos
  .gitignore
  .github/workflows/     # CI
```

Separe responsabilidades conforme complexidade real. Regras de negócio ficam em funções/serviços testáveis; frontend não decide permissão ou resultado financeiro. Persistência com queries parametrizadas, transações e migrações. APIs documentadas com método, rota, autenticação, schemas, códigos HTTP, erros e exemplos sintéticos. Alterações de contrato exigem compatibilidade ou versão nova. Fixe dependências via lock quando a stack permitir. Evite dependências sem manutenção.

## 3. Requisitos transversais

| Área | Obrigatório | Recomendado |
|---|---|---|
| Identidade | Paleta institucional, logo própria, hierarquia, contraste e estados | Ondas, mascote e temas quando úteis |
| Acessibilidade | Teclado na web, foco, rótulos, ampliação, movimento reduzido, erros compreensíveis | Auditoria WCAG 2.2 AA, leitor de tela e testes de usabilidade |
| Segurança | Backend autoriza por perfil/objeto; valida entradas; sessões seguras; segredos fora do Git; limites; proteção de dados | 2FA em contas privilegiadas, revisão independente |
| Dados | Integridade, migrações, backup/restauração quando persistentes, logs sanitizados | Teste de falha, concorrência e carga |
| Testes | Unidade, integração, regressão, segurança, CI | E2E em navegador/dispositivos |
| Manutenção | README, configuração exemplo, mapa de código, contratos, testes e rollback | ADRs para decisões relevantes, health/readiness |
| Desempenho | Otimizar recursos, consultas e inicialização; medir fluxos relevantes | Lighthouse >=90 na web; LCP <=2,5s, INP <=200ms, CLS <=0,1 quando mensuráveis |

Consultar [identidade](IDENTIDADE-VISUAL.md), [segurança](SEGURANCA-E-QUALIDADE.md) e [padrão geral](LSD-PADRAO-GERAL-DE-SISTEMAS.md).

## 4. Requisitos específicos por plataforma

### Sites e sistemas web

Layouts responsivos, HTML semântico, formularios com validação de servidor, feedback, título individual, favicon PNG 96×96, identificação LSD/IFCE, status HTTP coerentes, cache seguro, CSP e demais headers. Tratar falhas de rede e prevenir envio duplicado. Área interna: autenticação, noindex, sem sitemap/Analytics/GTM. Página pública elegível: canonical, metadados, OG, schema, sitemap e robots coerentes; integrações Google ficam com a liderança. Não expor dados privados para SEO.

### Aplicativos móveis e PWA

- Obrigatório: identidade visual e ícone de instalação adequados à plataforma, navegação previsível, área segura, suporte a texto ampliado, estados de carregamento, erro, ausência de rede e recuperação. Testar Android/iOS conforme plataformas suportadas.
- Obrigatório: HTTPS com validação de certificado; autorização no servidor; armazenar credenciais somente em Keychain/Keystore ou mecanismo seguro equivalente. Não incluir chaves privilegiadas no APK/IPA ou bundle JS.
- Obrigatório: solicitar apenas permissões necessárias no contexto da função; explicar finalidade, tratar recusa e oferecer alternativa quando possível. Não coletar localização, câmera, contatos ou dados sensíveis por conveniência. Notificações não devem exibir dados escolares/privados sem autorização.
- Obrigatório: definir comportamento offline, expiração de sessão, logout e remoção de cache sensível; sincronização com prevenção de duplicatas e política explícita de conflitos quando existente. PWA: service worker não deve guardar respostas privadas inadvertidamente; testar atualização de cache.
- Recomendado: manifest e ícones adaptáveis para PWA instalável, deep links validados, testes em aparelhos reais e redes instáveis, medição de inicialização/fluidez e consumo de bateria. Não adotar offline, push ou câmera se não houver necessidade.
- Entrega: documentar SDK, build de debug, testes, versões de sistema suportadas, permissões, assinatura e distribuição. A liderança mantém certificados/chaves de assinatura e controla publicação em loja ou distribuição institucional.

### APIs e serviços

Definir OpenAPI ou contrato equivalente, versionamento, autenticação, autorização de escopos e objetos, validação, limites, idempotência onde necessário, respostas e erros consistentes. Segregar chaves de serviço e ambientes. Medir latência p95, erros e carga conforme o objetivo; health/readiness sem expor detalhes sensíveis. Sem SEO ou tags de rastreamento nos endpoints.

## 5. Aceite e entrega

O projeto deve instalar e executar a partir de um checkout limpo com dados sintéticos. CI executa testes, lint/sintaxe e auditoria de dependências. Demonstrar fluxos principais, permissões negativas, recuperação de falhas e acessibilidade. Para persistência, testar migração e restore isolado. Documentar APIs, variáveis, estrutura, versão, riscos e rollback. Não liberar com falha crítica, vazamento, perda de dados ou autorização quebrada.

O desenvolvedor entrega código e evidências; a liderança/TI integra DNS, proxy, certificados, segredos, serviços externos, publicação e operação. Consulte [continuidade](CONTINUIDADE.md) para o checklist de atualização.

Inclua o novo sistema no índice central e crie seu manual em docs/sistemas/. A partir da primeira entrega, siga o [procedimento obrigatório de atualização documental](ATUALIZACAO-DA-DOCUMENTACAO.md) e use o [modelo de PR](modelos/ATUALIZACAO-DOCUMENTAL.md).
