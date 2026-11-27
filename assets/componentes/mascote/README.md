# Mascote escondido — LSD / SIENA / SISGECE

Extraído do catálogo original de projetos do LSD-SITE (base `20e25a3934c065b3a1b382612802db28e78ad6ce`). O HTML inclui os três SVGs originais (cabeça, onda, luvas). O JavaScript de acompanhamento do mouse foi copiado integralmente de `src/js/mascote-interno.js`. O CSS contém as regras originais das ondas internas, com valores de cor locais e adaptação mobile, para uso isolado nos sistemas irmãos.

## Instalação

1. Copie `mascote.css` e `mascote.js` para a pasta de assets estáticos do sistema.
2. Inclua o conteúdo de `mascote.html` entre a seção superior e a seguinte. Não coloque dentro de uma região com overflow oculto que recorte o capacete.
3. Carregue os arquivos no layout compartilhado (ajuste as URLs à arquitetura Flask/Django/React do sistema):

```html
<link rel="stylesheet" href="/static/css/mascote.css">
<script src="/static/js/mascote.js" defer></script>
```

4. Ajuste exclusivamente os tokens de cor `--lsd-navy` e `--lsd-paper` à cor das duas seções. A posição horizontal é `--lsd-robo-x` (valor percentual); tamanho `--lsd-robo-size`. Declare os valores em CSS específico carregado após mascote.css. Preserve o viewBox 1200 × 120 da onda e a geometria dos SVGs.
5. Se renderizar mais de uma instância na mesma página, atribua um prefixo único a todos os IDs de SVG e às referências correspondentes (`url(#...)` e `href="#..."`). O controlador suporta múltiplas instâncias. Para renderização dinâmica, dispare o evento `lsd:projeto-rendered` após a inserção.

Camadas: cabeça (z-index 1), onda (2), luvas (3). A onda esconde a parte inferior da cabeça. A posição vertical é recalculada a partir da curva e os olhos acompanham o mouse por coordenadas SVG. Em telas sem mouse ou com movimento reduzido, o olhar volta à posição de repouso. O componente é decorativo, não intercepta eventos e não carrega bibliotecas ou recursos externos.

## Validação no sistema de destino

Verifique o alinhamento das mãos e da onda, a aparência desktop/mobile, o movimento reduzido e o console. O pacote contém o mascote original, sem tema de Natal, e não altera o backend nem o layout dos sistemas de destino. A instalação no SIENA/SISGECE deve ser homologada separadamente.

## Referência

- `projetos.html` — SVGs originais
- `src/css/identidade-interna.css` — regras originais
- `src/js/mascote-interno.js` — controlador original
