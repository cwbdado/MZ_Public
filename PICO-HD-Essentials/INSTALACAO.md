# Instalação e primeiros passos

[Voltar ao índice](README.md)

## Requisitos e ordem de carregamento

- RPG Maker MZ 1.10.0 para usar os dois plugins. O Core isolado exige MZ 1.9.0 ou superior, mas a validação de referência foi feita na 1.10.0.
- HDRenderCore.js versão 0.5.0.
- HDDisplayManager.js versão 0.6.4, caso queira câmera, apresentação e composição da interface.
- Uma cópia de segurança do projeto antes de instalar plugins experimentais.

Copie os arquivos obtidos na distribuição autorizada para a pasta `js/plugins` do seu projeto. No Gerenciador de Plugins, mantenha os nomes originais dos arquivos e ative na seguinte ordem:

```text
Plugins oficiais de layout, quando utilizados
HDRenderCore
Módulos PICO HD opcionais, quando utilizados
HDDisplayManager
```

O conjunto oficial ActorPictures, AltMenuScreen, AltSaveScreen, OptionEx e HDLayout foi testado. Se utilizados, OptionEx e HDLayout devem preceder Display Manager. Não é necessário instalá-los apenas para usar o Essentials.

## Configuração recomendada

Para um novo projeto, o modelo Básico + Layout HD do MZ 1.10.0 é uma boa referência.

| Configuração | Valor inicial recomendado |
|---|---|
| Resolução lógica da tela | 1280 × 720 |
| Área da interface | 1280 × 720 |
| Grade | 48 × 48 |
| Densidade inicial do Core | 2x |
| Filtros neutros otimizados | Ativado |
| Qualidade inicial do Display Manager | Automática |
| Tamanho inicial da janela | HD |
| Iniciar em tela cheia (DefaultFullscreen) | false |
| Perfil de layout (LayoutPreset) | Original para preservar o projeto, HD para a composição adaptativa |
| Permitir configurações de vídeo pelo jogador | true se desejar oferecer ajustes |
| Perfis rápidos de vídeo | true se desejar os presets |
| Zoom do mundo | 1.00 |
| Escala da interface | 100% |
| Perfis de diálogo, menu e outras cenas | Herdar inicialmente |
| Definição do texto | 2x para testar; 1x para compatibilidade nativa |
| Windowskin HD | Opcional; mantenha vazia se não possui uma arte HD |

Reinicie o playtest após alterar parâmetros no editor. Se os controles estiverem liberados, abra Opções > Vídeo. A primeira opção, **Perfis rápidos**, oferece Desempenho, Equilibrado, Alta definição, Leitura confortável e Personalizado. As escolhas atuam nas opções autorizadas, sem alterar o modo ou tamanho da janela nem o perfil de layout.

Teste mapas, mensagens, escolhas, menus, batalha e entrada por mouse ou gamepad antes de distribuir o jogo. A recomendação inicial de 1280 × 720 lógico não exige uma tela física nessa resolução. No hardware de referência, o mapa de carga em 1280 × 720 e densidade 2x manteve cerca de 60 FPS; Full HD lógico em 2x foi significativamente mais custoso.

## Interface HD em poucos passos

1. No Display Manager, configure a escala geral e os perfis de diálogos/mapa, menus e título/batalha.
2. Escolha 1x, 2x ou 4x em Definição do texto. Essa qualidade é independente do tamanho da janela.
3. Para uma skin HD, coloque uma arte 384 × 384 (2x) ou 768 × 768 (4x) em `img/system`. Selecione o arquivo e a densidade nos parâmetros do plugin. A grade lógica deve continuar 192 × 192.
4. Configure o perfil de layout: Original mantém a disposição nativa, HD reorganiza os elementos e Personalizado usa os parâmetros de composição do desenvolvedor.
5. Habilite somente os ajustes que você deseja disponibilizar ao jogador. O painel mostra a escala solicitada e a efetivamente aplicada em diferentes cenas.

### Quando o desenvolvedor não quer expor as opções de vídeo

Defina `AllowPlayerVideoSettings = false` (Permitir configurações de vídeo pelo jogador), no Display Manager. Configure os parâmetros iniciais de qualidade, tamanho da janela, tela cheia, layout, escala e definição de texto. A seção Vídeo ficará oculta; as opções nativas de som e jogabilidade continuarão disponíveis.

O bloqueio não permite que preferências antigas substituam os padrões do projeto. Os comandos de evento e as APIs explícitas do desenvolvedor continuam disponíveis. Para oferecer apenas alguns ajustes, deixe a chave geral em true e utilize as permissões individuais e o parâmetro de perfis rápidos.

## Três resoluções diferentes

| Conceito | Exemplo | Efeito |
|---|---|---|
| Resolução lógica | 1280 × 720 | Define o espaço de composição, interface e área visível do mapa |
| Framebuffer interno | 2560 × 1440 em 2x | Controla a quantidade de pixels internos que serão renderizados |
| Apresentação | 1920 × 1080 em monitor Full HD | Escala a composição lógica para a tela, quando o dispositivo permite |

Um projeto lógico 1280 × 720 apresentado em Full HD mantém sua composição. Já alterar a resolução lógica para 1920 × 1080 aumenta a região visível e pode elevar significativamente a carga gráfica. O Core 0.5.0 oferece densidades inteiras, de 1x a 4x. Densidade interna de 1,5x não faz parte desta versão.

## Verificação no playtest

Abra o console do playtest com F8 e consulte:

```js
HDRenderCore.status()
HDDisplayManager.status()
```

A propriedade `consistent` do Core indica a consistência entre dimensões lógicas, buffer e canvas. Compare a mesma cena com densidade 1x e 2x, mantendo os demais fatores fixos.

Para usar apenas o Core, desative o Display Manager e reinicie o jogo. Para voltar ao fluxo inteiramente nativo, desative também os módulos dependentes antes de desativar o Core. Não é necessário editar mapas para alternar entre essas configurações. Valide sempre a compatibilidade de saves em uma cópia.
