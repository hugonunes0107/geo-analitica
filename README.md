# Geometria Analítica e Cálculo Vetorial — do eixo ao espaço

Material didático interativo, em uma única página HTML, que constrói a geometria analítica passo a passo: da **reta orientada** ao **espaço cartesiano R³**, passando por distâncias em Rⁿ, **vetores** e suas **operações**. Pensado para uso em sala de aula (projetor): tipografia grande, alto contraste e navegação por teclado.

## Como usar

- **Online (recomendado):** acesse o link do GitHub Pages (veja [Publicação](#publicação-no-github-pages-e-uso-offline)). Na primeira visita a página é guardada no aparelho e passa a abrir sem internet.
- **Arquivo local:** baixe o repositório e abra o `index.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

Não há instalação, build nem dependências externas.

## Estrutura didática

A página é organizada em 8 etapas, cada uma numa aba, com enunciado à esquerda e uma figura interativa (canvas) à direita, acompanhada de controles e de um painel de informações.

| Etapa | Tema | Conteúdo |
|---|---|---|
| 1 | Reta orientada | Sentido, origem e segmentos orientados |
| 2 | Reta numérica (1D) | Unidade, coordenada de um ponto, distância d(A, B) em 1D |
| 3 | Plano cartesiano (2D) | Coordenadas, quadrantes, distância entre pontos |
| 4 | Espaço cartesiano R³ | Octantes, projeções, distância em 3D com câmera 3D |
| 5 | Pontos e distâncias em Rⁿ | Fórmula geral d(A, B) = √(Σ (bᵢ − aᵢ)²), com tabela interativa |
| 6 | Vetores | Componentes, módulo e versor |
| 7 | Operações com vetores | Soma, subtração, multiplicação por escalar, produto escalar, produto vetorial e produto misto |
| 8 | Síntese | Mapa mental clicável de tudo o que foi construído, com opção de imprimir/exportar para PDF |

Várias etapas trazem um **passo a passo** (fórmula → substituição → resultado) que pode ser avançado e recuado pelo próprio painel.

## Interação

- **Arrastar pontos** (A, B, P…) diretamente no canvas.
- **Sliders e campos numéricos** para alterar coordenadas, escalares e unidades.
- **Câmera 3D** nas etapas com figuras tridimensionais: arrastar para girar, roda do mouse para zoom e botões de visões prontas.
- **Botões ↺ Resetar** para voltar aos valores iniciais de cada etapa.

### Atalhos de teclado

| Tecla | Ação |
|---|---|
| `←` / `→` | Etapa anterior / próxima |
| `1` … `8` | Ir direto para a etapa |
| `N` | Próximo passo do passo a passo |
| `R` | Resetar a etapa atual |

### Link direto para uma etapa

Acrescente `#etapaN` à URL para abrir diretamente numa etapa (N de 1 a 8), por exemplo `index.html#etapa7`.

## Impressão e PDF

Na etapa 8, o botão **Imprimir / exportar PDF** abre a caixa de impressão do navegador com estilos próprios (os controles são ocultados). Escolha "Salvar como PDF" como destino.

## Publicação no GitHub Pages e uso offline

### 1. Enviar para o GitHub

Na pasta do projeto (com `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `.nojekyll` e este `README.md`):

```bash
git init
git add .
git commit -m "Geometria analítica interativa"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/geometria-analitica.git
git push -u origin main
```

Crie antes o repositório vazio `geometria-analitica` (público) em github.com/new. Também é possível enviar os arquivos pela interface web, em **Add file → Upload files**, mantendo a pasta `icons/`.

### 2. Ativar o GitHub Pages

No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.

Em cerca de um minuto o site fica disponível em:

```
https://SEU-USUARIO.github.io/geometria-analitica/
```

### 3. Usar offline em qualquer lugar

1. Abra o link **uma vez com internet**. O service worker (`sw.js`) guarda todos os arquivos no aparelho.
2. A partir daí a página abre sem conexão, pelo mesmo link.
3. Para ter um ícone próprio, instale como aplicativo:
   - **Chrome/Edge (computador):** ícone de instalar na barra de endereço, ou menu → *Instalar Geometria Analítica*.
   - **Android (Chrome):** menu ⋮ → *Instalar app* / *Adicionar à tela inicial*.
   - **iPhone/iPad (Safari):** botão Compartilhar → *Adicionar à Tela de Início*.

Para levar a uma sala sem internet, abra a página uma vez no notebook que será usado e confirme que ela carrega com o Wi-Fi desligado antes da aula.

### Atualizar depois de editar

Ao alterar o `index.html`, aumente `VERSAO` no início do `sw.js` (por exemplo, `'v2'`) antes do `git push`. Com internet, o aparelho baixa a versão nova na próxima visita; sem internet, continua usando a última guardada.

## Detalhes técnicos

- Página única: HTML + CSS + JavaScript puro, sem bibliotecas. Os demais arquivos (`manifest.webmanifest`, `sw.js`, `icons/`) só cuidam da instalação e do uso offline (PWA).
- Gráficos desenhados em `<canvas>` 2D; a projeção 3D e a câmera são implementadas no próprio código.
- Cada etapa é um objeto (`AbaReta`, `AbaNum`, `AbaPlano`, `AbaEspaco`, `AbaGen`, `AbaVet`, `AbaOp`, `AbaSint`) com os métodos `init()` e `render()`, registrados na lista `TABS` e inicializados em `main()`.
- Os canvases se ajustam sozinhos ao tamanho da tela a cada quadro de animação.
- O layout é responsivo e passa para uma coluna em telas estreitas.

## Histórico de correções

- **Inicialização interrompida e canvases em branco:** na etapa 7, o seletor `$$('#enun7 .sec')` capturava também os botões `.btn.sec.exbtn`, que não contêm `.stepshost`. Isso gerava um `TypeError` em `init()` e abortava o carregamento de todas as abas. O seletor foi restringido para `.sec[data-sec]`, tanto na inicialização quanto na troca de seção.

## Observações para quem for editar

- A classe `sec` é usada tanto nas seções da etapa 7 (`<div class="sec" data-sec="…">`) quanto no estilo de botão secundário (`.btn.sec`). Ao selecionar elementos por essa classe no JavaScript, use sempre `.sec[data-sec]` para não pegar botões.
- Um erro numa aba dentro de `init()` impede a inicialização das seguintes. Se os canvases ficarem em branco, abra o console do navegador (F12) para ver a mensagem.
