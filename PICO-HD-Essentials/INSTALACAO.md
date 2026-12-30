# Instalação e primeiros passos

[Voltar ao índice](README.md)

## Requisitos e ordem de carregamento

- RPG Maker MZ 1.10.0 para usar os dois plugins. O Core isolado exige MZ 1.9.0 ou superior, mas a validação de referência foi feita na 1.10.0.
- HDRenderCore.js versão 0.5.0.
- HDDisplayManager.js versão 0.4.0, caso queira câmera e apresentação.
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
| Zoom do mundo | 1.00 |
| Escala da interface | 100% |

Reinicie o playtest após alterar parâmetros no editor. Em Opções > Vídeo, verifique o tamanho da janela, a qualidade e a escala da interface. Teste mapas, mensagens, escolhas, menus, batalha e entrada por mouse ou gamepad antes de distribuir o jogo.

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
