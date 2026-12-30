# HD Display Manager 0.5.0

[Voltar ao índice](README.md) | [HD Render Core](HDRenderCore.md)

**Arquivo:** `HDDisplayManager.js`  
**Versão:** 0.5.0 experimental  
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
| DefaultDialogueUiScale / DefaultMenuUiScale / DefaultOtherUiScale | inherit | Escala de diálogos/mapa, menus e título/batalha |
| AllowPlayerDialogueScale / AllowPlayerMenuScale / AllowPlayerOtherScale | false | Liberar o ajuste individual pelo jogador |
| DefaultUiRasterDensity | 1 | Definição do texto e conteúdo: 1x, 2x ou 4x |
| AllowPlayerUiRasterDensity | false | Liberar ajuste de definição do texto |
| HdWindowskin | vazio | Arquivo opcional em img/system |
| HdWindowskinDensity | 2 | Skin 2x (384 × 384) ou 4x (768 × 768) |
| DefaultPortraitSizing | adaptive | Adaptativo ou fixo para bustos narrativos |

Tamanhos de janela são solicitados em pixels CSS e limitados à área útil do monitor. Não há alteração da resolução do sistema operacional. Mudanças de janela ou tela cheia exigem confirmação em até 12 segundos para evitar configurações inacessíveis. Preferências confirmadas são salvas pelo ConfigManager. F4 alterna temporariamente a tela cheia no desktop; não grava essa escolha como preferência confirmada.

No navegador, o modo tela cheia e o tamanho da janela dependem do navegador. A tela de vídeo oferece a qualidade de renderização e os controles de interface permitidos pelo desenvolvedor. A exportação web ainda precisa de validação prática.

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

### Perfis independentes (0.5.0)

Cada perfil oferece Herdar ou 80%, 90%, 100%, 110%, 125% e 150%. Herdar usa a escala geral. O perfil de diálogo também governa as outras janelas do mapa; em batalha, as mensagens acompanham o perfil de batalha. Os limites da tabela anterior continuam válidos para a escala efetiva.

Configurações de exemplo: diálogos 100%, menus 110% e título/batalha herdados. O desenvolvedor pode bloquear ajustes individuais; opções bloqueadas não aparecem ao jogador e o padrão definido no plugin prevalece sobre preferências antigas. As alterações se aplicam na criação da próxima cena.

```js
HDDisplayManager.setUiProfileScale("dialogue", 1.5);
HDDisplayManager.setUiProfileScale("menu", 1.1);
HDDisplayManager.setUiProfileScale("other", "inherit");
HDDisplayManager.setUiRasterDensity(2);
```

### Texto em alta definição

A densidade do conteúdo é independente das escalas e da resolução interna do Core. O plugin rasteriza textos, nomes, indicadores e timer nativos em bitmaps de maior definição. As dimensões lógicas, fontes, margens e regras de interação permanecem as mesmas. A densidade é limitada à capacidade de textura e a um orçamento de quatro megapixels por bitmap de conteúdo, podendo ser reduzida automaticamente. Artes e ícones rasterizados não ganham detalhes inexistentes; sprites personalizados exigem integração própria.

Em 150% de interface, um conteúdo lógico de 824 × 152 px foi validado com canvas 3296 × 608 px em 4x. O tamanho lógico continua igual com definição 1x. Para diagnosticar, consulte HDDisplayManager.status().uiQuality.

### Windowskin HD personalizada

1. Crie uma arte HD mantendo as posições lógicas do template 192 × 192 do MZ: moldura, fundo, cursor, setas, pausa e paleta.
2. Exporte em 384 × 384 para 2x ou 768 × 768 para 4x.
3. Coloque o PNG em img/system e selecione o arquivo em Windowskin HD opcional.
4. Selecione a densidade correspondente e reinicie o playtest.

O arquivo Window.png permanece intacto. A skin HD válida fornece a sua paleta de texto. Quando o arquivo está ausente ou suas dimensões estão incorretas, o plugin retorna à skin original. Deixe o parâmetro vazio para usar o comportamento nativo.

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
| PortraitSizing | default, adaptive ou fixed; somente imagens no espaço livre do diálogo |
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

### Modos de tamanho dos bustos (0.4.1)

O parâmetro Tamanho dos bustos (DefaultPortraitSizing) define o padrão, adaptativo ou fixo. No comando Ancorar imagem existente, Tamanho do busto (PortraitSizing) permite herdar ou substituir a política global por imagem.

- Adaptativo: respeita o ajuste proporcional e o espaço livre do diálogo.
- Fixo: conserva a escala nativa do evento mesmo quando a interface muda. Não força o ajuste proporcional; com Clamp, utiliza a área segura completa. O busto pode aparecer atrás da caixa de texto. Use a camada below para manter o texto na frente.

Eventos e saves antigos sem a opção herdam a configuração do plugin. Imagens comuns e HUDs não são afetados.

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
| getUiScale(), setUiScale(scale) | Preferência geral de escala |
| getUiProfileScale(profile), setUiProfileScale(profile, value) | Perfil dialogue, menu ou other; escala ou inherit |
| getUiRasterDensity(), setUiRasterDensity(value) | Definição desejada do texto: 1, 2 ou 4 |
| uiToScreen(x,y), screenToUi(x,y) | Converter coordenadas de interface e tela |
| setPictureAnchor(id, options), clearPictureAnchor(id) | Configurar e remover âncoras de imagens |
| getPictureAnchor(id), getPictureLayout(id) | Consultar configuração e layout da imagem |
| registerHudSprite(sprite, options) | Registrar Sprite com bitmap como HUD local à cena |
| setHudAnchor(sprite, options) | Atualizar âncora do HUD |
| unregisterHudSprite(sprite) | Remover registro e restaurar transformação anterior |

A API de HUD aceita também x, y, scaleX, scaleY e order. O plugin que cria o HUD é responsável por recriá-lo ao entrar em nova cena. A remoção do registro não destrói o sprite.

Não combine com plugins que reposicionem as mesmas imagens, janelas ou câmera sem verificar o resultado. O Display Manager não é uma API de alteração da resolução lógica em runtime.
