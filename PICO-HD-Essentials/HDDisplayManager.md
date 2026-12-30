# HD Display Manager 0.4.0

[Voltar ao índice](README.md) | [HD Render Core](HDRenderCore.md)

**Arquivo:** `HDDisplayManager.js`  
**Versão:** 0.4.0 experimental  
**Requisitos:** RPG Maker MZ 1.10.0 e HDRenderCore API 1  
**Autor:** DadoCWB

## 1. Apresentação e opções de vídeo

A seção Opções > Vídeo permite selecionar modo janela ou tela cheia, tamanho de apresentação e qualidade de renderização. O Display Manager preserva a resolução lógica definida no banco de dados.

| Parâmetro | Padrão | Opções |
|---|---|---|
| DefaultQuality | auto | Automática até 2x, Original 1x ou Alta 2x |
| DefaultSize | hd | Ajustar ao monitor, HD, Full HD ou QHD |
| DefaultWorldZoom | 1.00 | 0.75 a 2.00 |
| DefaultUiScale | 1 | 0.8, 0.9, 1, 1.1, 1.25, 1.5 |
| AllowPlayerUiScale | true | Permitir ajuste da interface pelo jogador |
| UiSafeMargin | 0 | Margem segura adicional de 0 a 48 pixels lógicos |

Tamanhos de janela são solicitados em pixels CSS e limitados à área útil do monitor. Não há alteração da resolução do sistema operacional. Mudanças de janela ou tela cheia exigem confirmação em até 12 segundos para evitar configurações inacessíveis. Preferências confirmadas são salvas pelo ConfigManager. F4 alterna temporariamente a tela cheia no desktop; não grava essa escolha como preferência confirmada.

No navegador, a tela de vídeo controla somente a qualidade de renderização; o modo tela cheia depende do navegador. A exportação web ainda precisa de validação prática.

## 2. Câmera e zoom de mapa

O zoom de mundo amplia ou reduz o mapa e personagens juntos, sem mudar o tamanho lógico das células, a velocidade de caminhada ou as regras de passagem. Menus, imagens comuns de eventos e HUDs ficam independentes desse zoom.

Para configurar um mapa, insira no campo Nota:

```text
<PICOHDZoom:1.5>
```

O valor pode variar entre 0.75 e 2.00. No editor de eventos, use o comando Alterar zoom do mundo (SetWorldZoom), informando o valor e a duração de 0 a 600 quadros. Restaurar zoom do mapa (ResetWorldZoom) retorna à configuração daquele mapa.

```js
HDDisplayManager.setWorldZoom(1.5, 30);
HDDisplayManager.resetWorldZoom(30);
```

A mudança preserva o centro visível, respeita os limites do mapa e ajusta o clique de navegação às coordenadas transformadas. O zoom permanece no save durante o mapa atual e retorna ao padrão ao entrar em outro. O zoom nativo de Game_Screen permanece separado. Mapas em loop menores que o viewport mantêm a limitação do MZ quanto à repetição de sprites de evento.

## 3. Interface independente

A escala da interface pode ser ajustada de 80% a 150%, independentemente da câmera. A preferência é aplicada ao criar a próxima cena, sem destruir janelas ou interromper mensagens em andamento. O painel de vídeo permanece em 100% para permitir recuperação.

A escala efetiva pode ser menor que a solicitada conforme a cena e a área segura. Limites de referência com HDLayout:

| Cena | Escala máxima |
|---|---|
| Mapa, título, fim de jogo | 150% |
| Opções, salvar e carregar | 125% |
| Menu, itens e loja | 110% |
| Habilidades, equipamento, status, batalha e nome | 100% |

HUDs baseados em janelas adicionadas com addWindow acompanham automaticamente a camada de interface. Elementos adicionados diretamente à cena precisam de integração própria.

```js
HDDisplayManager.setUiScale(1.25);
HDDisplayManager.getUiScale();
```

## 4. Imagens, bustos e HUDs

Use o comando nativo **Mostrar Imagem** e, em seguida, **Ancorar imagem existente** (SetPictureAnchor). Escolha o ID da imagem já exibida. As coordenadas X/Y nativas passam a representar deslocamentos relativos à âncora.

### Configuração de uma âncora

| Opção | Valores ou comportamento |
|---|---|
| Space | screen (tela), safe (área segura), message (janela de mensagem), dialogueFree (espaço livre do diálogo) |
| Anchor | topLeft, top, topRight, left, center, right, bottomLeft, bottom, bottomRight |
| Pivot | same (mesmo ponto), native (origem original) ou um dos nove pontos |
| Layer | below (atrás das janelas) ou above (acima) |
| FollowUi | Acompanha a escala efetiva da UI |
| Fit | none ou contain (redução proporcional para caber) |
| MaxWidth / MaxHeight | 1 a 100% da área de ajuste |
| Clamp | Mantém a imagem dentro da área, quando couber |
| DialogueOnly | Oculta a imagem fora do diálogo visível |
| BlockMapTouch | Impede que o toque sobre a imagem mova o jogador |

### Exemplo: busto de diálogo

1. Exiba um busto usando Mostrar Imagem, ID 10, X/Y em 0.
2. Ancore a imagem com Space = dialogueFree, Anchor = bottomLeft, Pivot = same, Layer = below, Fit = contain, FollowUi = true, MaxWidth = 45, MaxHeight = 100, Clamp = true.
3. Mostre a mensagem. O plugin procura a região livre acima ou abaixo da caixa, reservando o espaço do nome.
4. Apague a imagem ao terminar a cena.

A imagem mantém o funcionamento nativo de movimento, rotação, opacidade e tonalidade. Mostrar uma nova imagem com o mesmo ID ou apagar a imagem remove a âncora. Remover âncora (ClearPictureAnchor) devolve a interpretação nativa de X/Y.

Imagens ancoradas não recebem a transformação de zoom, tremor, flash ou brilho do spriteset, mas continuam respondendo às transições de cena e à tonalidade da própria imagem. Imagens não ancoradas continuam nativas. A configuração da âncora é preservada no save.

### Exemplo: HUD de canto

```js
// Depois de exibir a imagem 20 com o comando Mostrar Imagem.
HDDisplayManager.setPictureAnchor(20, {
  space: "safe",
  anchor: "topRight",
  pivot: "same",
  layer: "above",
  followUi: true,
  clamp: true,
  blockMapTouch: true
});
```

## 5. API para integração

| Método | Finalidade |
|---|---|
| status() | Diagnóstico da apresentação, mundo, interface e âncoras |
| getWorldZoom(), setWorldZoom(value, duration), resetWorldZoom(duration) | Controle da câmera |
| worldToView(x,y) | Converter posição do mundo antes do zoom nativo |
| getUiScale(), setUiScale(scale) | Preferência de escala da interface |
| uiToScreen(x,y), screenToUi(x,y) | Converter coordenadas de interface e tela |
| setPictureAnchor(id, options), clearPictureAnchor(id) | Configurar e remover âncoras de imagens |
| getPictureAnchor(id), getPictureLayout(id) | Consultar configuração e layout da imagem |
| registerHudSprite(sprite, options) | Registrar Sprite com bitmap como HUD local à cena |
| setHudAnchor(sprite, options) | Atualizar âncora do HUD |
| unregisterHudSprite(sprite) | Remover registro e restaurar transformação anterior |

A API de HUD aceita também x, y, scaleX, scaleY e order. O plugin que cria o HUD é responsável por recriá-lo ao entrar em nova cena. A remoção do registro não destrói o sprite.

Não combine com plugins que reposicionem as mesmas imagens, janelas ou câmera sem verificar o resultado. O Display Manager não é uma API de alteração da resolução lógica em runtime.
