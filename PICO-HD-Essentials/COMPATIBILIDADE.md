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

Os 476 testes de 0.4.0 não são atribuídos às versões seguintes. As verificações abaixo foram realizadas em rodadas posteriores, geralmente com apenas Core e Display Manager ativos, e não constituem uma única suíte de regressão da versão final.

| Versão/etapa | Resultado |
|---|---:|
| 0.6.0: perfis Original, HD e Personalizado, 1280 × 720 e 816 × 624; compatibilidade oficial e estação interativa | 178/178 |
| 0.6.0: auditoria de cenas, operações, controles e limites | 554/557 |
| 0.6.1: formação lateral e limites extremos | 83/83 |
| 0.6.2: painel contextual, restauração sem foco e carga | 51/51 |
| 0.6.3: perfis rápidos, persistência, ajustes protegidos e ocultação do seletor | 100/100 |
| 0.6.4: bloqueio geral, opções liberadas e tela cheia inicial definida pelo desenvolvedor | 51/51 |

A auditoria de 0.6.0 incluiu três resoluções lógicas (1280 × 720, 1920 × 1080 e 1024 × 768), extremos em 816 × 624, operações de salvamento, itens, habilidades, equipamentos, formação, loja, seleção de alvos, retorno de batalha, opções e entrada simulada por controle. Os três desvios referem-se à mesma extrapolação de seis pixels da janela nativa de seleção de aliados no perfil Original, reproduzida sem plugins. A auditoria revelou ainda compressão de atores em configurações laterais extremas, corrigida em 0.6.1. O posicionamento em Full HD lógico foi validado nos dois perfis adaptativos; o retorno completo ao mapa foi repetido em HD, compacto e perfil HD em Full HD, não em Personalizado Full HD nessa rodada.

Em 0.6.2, o painel contextual foi testado em HD e compacto. A entrada real em tela cheia e a reversão foram testadas na janela HD, no monitor físico disponível. O temporizador de recuperação foi validado também com a cena inativa. Em 0.6.3, verificou-se o efeito dos perfis sobre qualidade, rasterização e escala, a persistência em arquivo e ao reabrir o processo, e o respeito às opções bloqueadas, inclusive a ocultação opcional do seletor. Em 0.6.4, os três cenários testados partiram de preferências antigas conflitantes: bloqueado, liberado e bloqueado com tela cheia inicial. Foram confirmados a proteção dos atalhos habilitados de vídeo, o acesso às opções nativas, o funcionamento dos comandos do desenvolvedor e a consistência da renderização.

Os números referem-se a verificações específicas em ambiente de teste. As primeiras tentativas de roteiros com problemas de inicialização, foco ou procedimento não são somadas às rodadas finais. Ainda é necessária uma rodada ampla de regressão da combinação 0.6.4 com outros plugins.

## Desempenho (versão 0.4.0)

Cenário de estresse com mapa de 160 × 120 tiles, 19.200 células e 120 eventos, atlas HD opcional ativo e rolagem controlada. Os números abaixo são medições daquele cenário, não garantias de FPS.

| Configuração | Densidade | Buffer | FPS |
|---|---:|---|---:|
| HD lógico, sem Display Manager | 2x | 2560 × 1440 | 57,84 |
| HD lógico, com Display Manager | 2x | 2560 × 1440 | 59,79 |
| Full HD lógico, com Display Manager | 2x | 3840 × 2160 | 30,51 |

Cada cenário teve 90 amostras, descartando 15 quadros iniciais. Os casos comparáveis 1x/2x foram repetidos duas vezes. Na comparação em HD lógico 2x, o tempo mediano de CPU foi aproximadamente 5 ms em ambos os casos. Não foi observada regressão relevante do Display Manager, mas também não é possível concluir que ele acelere o renderizador. O valor Full HD lógico inclui maior região visível do mapa e não representa a apresentação física de um layout 1280 × 720 em 1920 × 1080.

## Desempenho (versão 0.6.2)

Nova medição no Core 0.5.0 com apenas Essentials ativo, mapa sintético de 160 × 120 tiles (19.200 células), 120 eventos e movimento de câmera. Mediana de seis amostras do contador FPS do MZ, com um segundo por amostra após aquecimento de 1,8 s. As dimensões de buffer são internas.

| Resolução lógica | Modo | Buffer efetivo | FPS mediano |
|---|---|---|---:|
| 1280 × 720 | 1x | 1280 × 720 | 59,5 |
| 1280 × 720 | 2x | 2560 × 1440 | 60,0 |
| 1280 × 720 | Automático (1x efetivo) | 1280 × 720 | 57,5 |
| 1920 × 1080 | 1x | 1920 × 1080 | 35,0 |
| 1920 × 1080 | 2x | 3840 × 2160 | 27,0 |
| 1920 × 1080 | Automático (1x efetivo) | 1920 × 1080 | 32,5 |

O framebuffer permaneceu consistente nos testes. A renderização de 2x em Full HD lógico teve diferença entre contadores de ticks e atualizações da cena, portanto os números de FPS são indicativos e não um ensaio de GPU controlado. O monitor físico usado era 1366 × 768. Neste cenário, 1280 × 720 lógico em 2x apresentou melhor equilíbrio. Não há garantia de atingir esses resultados em outro hardware. Esta medição não é um benchmark novo de 0.6.4.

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
