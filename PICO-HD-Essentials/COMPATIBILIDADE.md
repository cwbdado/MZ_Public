# Compatibilidade e validação

[Voltar ao índice](README.md)

## Versões e ambiente

Consolidação realizada em 30/12/2026, com HD Render Core 0.5.0 e HD Display Manager 0.4.0. Ambiente: RPG Maker MZ 1.10.0, NW.js 0.48.4, Windows, monitor de 1366 × 768 com DPR 1.

O conjunto foi validado com e sem os módulos opcionais HDCharacterRenderer 0.6.0, ExtendedWalkAnimation 1.1.0 e HDTileTrial 1.0.0 RC3, assim como com os plugins oficiais de layout HD. O Essentials também foi testado sem os módulos opcionais e sem os plugins oficiais de layout. Sem Core, o Display Manager recusa a inicialização e o jogo nativo continua.

## Verificações históricas da versão 0.4.0

| Suíte | Aprovadas |
|---|---:|
| Integração HD | 67 |
| Base sem Display | 15 |
| Full HD lógico | 14 |
| Somente Core e Display | 8 |
| Sem Core | 3 |
| Câmera | 76 |
| Interface | 177 |
| Apresentação | 14 |
| MZ HD nativo e gamepad simulado | 13 |
| Total da consolidação | 387 |
| Âncoras e HUD, rodada anterior da mesma versão | 89 |
| **Total acumulado da versão** | **476** |

Inclui regressão de renderização, câmera, mapas em loop, passagem, sombras, animações, Effekseer, escalas de interface, menus, escolhas, batalha, salvamento, entrada tátil e restauração de configurações de vídeo. A primeira execução da integração precisou de corrigir o contexto do interpretador no teste de tamanho de personagem; após a correção do teste, 67 verificações passaram sem alteração nos plugins.

## Verificações das versões seguintes

| Versão/etapa | Verificações específicas aprovadas |
|---|---:|
| 0.4.1: política adaptativa/fixa dos bustos | 37 |
| 0.5.0: perfis, texto HD, windowskins e controles do jogador | 53 |
| Laboratório 0.5.0: estações interativas | 35 distintas |

As verificações de 0.4.1 compararam a escala de arte fixa e adaptativa em 100% e 150% de interface, incluindo substituição individual, valores inválidos, serialização e imagens não narrativas. A suíte ampla adicional excedeu o prazo de inicialização; não foi contabilizada.

Na 0.5.0, 33 verificações de perfis, renderização e menus, 12 de skins ausentes, dimensões inválidas e formato 4x, e 8 de modo nativo, bloqueio das opções e batalha passaram com apenas o Essentials ativo. A primeira rodada de 30 e a repetição com configuração de teste persistida não são contadas novamente. A repetição final utilizou preferências de teste limpas.

O laboratório foi complementado com estações de texto 1x/2x/4x, comparação de skins, perfis independentes, bustos fixos/adaptativos, posições de mensagem, escolhas, entrada numérica, diagnóstico, restauração e fuga pelo comando nativo. Os 35 testes distintos dessas estações são separados dos testes do plugin; falhas iniciais do roteiro automatizado foram corrigidas e os passos restantes validados.

Os 476 testes de 0.4.0 não são atribuídos às versões seguintes. Ainda não há uma regressão ampla completa da 0.5.0 nem um benchmark geral de desempenho das novas janelas HD.

## Desempenho (versão 0.4.0)

Cenário de estresse com mapa de 160 × 120 tiles, 19.200 células e 120 eventos, atlas HD opcional ativo e rolagem controlada. Os números abaixo são medições daquele cenário, não garantias de FPS.

| Configuração | Densidade | Buffer | FPS |
|---|---:|---|---:|
| HD lógico, sem Display Manager | 2x | 2560 × 1440 | 57,84 |
| HD lógico, com Display Manager | 2x | 2560 × 1440 | 59,79 |
| Full HD lógico, com Display Manager | 2x | 3840 × 2160 | 30,51 |

Cada cenário teve 90 amostras, descartando 15 quadros iniciais. Os casos comparáveis 1x/2x foram repetidos duas vezes. Na comparação em HD lógico 2x, o tempo mediano de CPU foi aproximadamente 5 ms em ambos os casos. Não foi observada regressão relevante do Display Manager, mas também não é possível concluir que ele acelere o renderizador. O valor Full HD lógico inclui maior região visível do mapa e não representa a apresentação física de um layout 1280 × 720 em 1920 × 1080.

## Limites e verificações pendentes

- Apresentação física em monitores Full HD, QHD e 4K.
- Controle físico de gamepad. O teste realizado utilizou entrada simulada.
- Exportações web e outros sistemas operacionais.
- Plugins de terceiros, incluindo sistemas próprios de câmera, HUD e janelas.
- Configurações e hardware não cobertos pelo laboratório.

## Como relatar um problema

Ao reportar uma incompatibilidade nos [Issues do repositório](https://github.com/cwbdado/MZ_Public/issues), informe:

1. Versões do MZ, NW.js e dos plugins HD.
2. Ordem dos plugins e lista de extensões relevantes.
3. Resolução lógica, área da interface, modo de qualidade e zoom.
4. Passos para reproduzir, resultado esperado e resultado observado.
5. Saída de HDRenderCore.status() e HDDisplayManager.status(), quando disponíveis.

Não publique projetos privados, assets de terceiros, chaves ou informações pessoais. Compartilhe uma reprodução mínima, quando possível.
