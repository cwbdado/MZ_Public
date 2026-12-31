# PICO HD Essentials

**Renderização HD, câmera e apresentação para RPG Maker MZ.**

Desenvolvido por **DadoCWB** | [Pico Pico Creative Studio](https://picopicocs.itch.io/)

PICO HD Essentials reúne dois plugins independentes que formam a base da série PICO HD. O objetivo é oferecer mais controle sobre a qualidade visual e a experiência de jogo sem alterar a lógica dos mapas ou obrigar o desenvolvedor a abandonar os recursos tradicionais do RPG Maker.

| Plugin | Versão documentada | Responsabilidade |
|---|---|---|
| HD Render Core | 0.5.0 experimental | Densidade de renderização, desempenho e diagnóstico |
| HD Display Manager | 0.6.4 experimental | Apresentação, câmera, composição da interface, perfis rápidos e âncoras |

## Por onde começar

1. [Instalação e primeiros passos](INSTALACAO.md)
2. [Manual do HD Render Core](HDRenderCore.md)
3. [Manual do HD Display Manager](HDDisplayManager.md)
4. [Compatibilidade e validação](COMPATIBILIDADE.md)
5. [English quick start](EN.md)

## Principais recursos

- Renderização de 1x a 4x pelo Core, com ajuste automático e otimização de filtros neutros.
- Zoom do mundo independente da interface, preservando a grade e as regras de passagem.
- Texto e indicadores em alta definição, windowskins HD opcionais e âncoras para imagens, bustos e HUDs.
- Três perfis de layout: Original, HD e Personalizado, com controle da disposição de diálogos, menus, título e batalha.
- Cinco perfis rápidos de vídeo para facilitar a escolha do jogador, com escala solicitada e efetivamente aplicada.
- Controle completo pelo desenvolvedor: liberação de ajustes individuais ou bloqueio de toda a seção Vídeo, com modo inicial de tela cheia opcional.

A alteração do tamanho da janela ou do modo de exibição é confirmada antes de ser salva. Na ausência de confirmação, a configuração anterior é restaurada em 12 segundos, inclusive se a janela perder o foco.

## Escolha somente os recursos de que precisa

O Core funciona sozinho. O Display Manager depende do Core, mas não precisa de nenhum outro plugin da série. Os módulos de personagens HD, tilesets HD e animações de caminhada estendidas são extensões opcionais e não integram o Essentials.

O par Essentials não substitui as artes originais por artes HD automaticamente. É possível continuar usando os personagens, tilesets, eventos e animações convencionais do MZ. A resolução interna de renderização e o tamanho da apresentação são conceitos distintos.

## Estado do desenvolvimento

Documentação do Core 0.5.0 e Display Manager 0.6.4, versões experimentais verificadas em 30/12/2026. O ambiente de referência é RPG Maker MZ 1.10.0, NW.js 0.48.4 e Windows.

Os testes incluem resoluções lógicas HD, Full HD, 4:3 e compacta, restauração de vídeo, persistência de preferências, limites de composição e proteção das configurações do desenvolvedor. Consulte [os resultados e as limitações](COMPATIBILIDADE.md). Ainda não se trata de uma versão final nem de uma certificação em todos os dispositivos.

Esta pasta contém documentação pública. Os arquivos JavaScript, projetos de demonstração e pacotes de distribuição não estão incluídos aqui.

## Autoria e licença

Autor: DadoCWB. Os termos contidos nos plugins regem seu uso. O uso em projetos pessoais e comerciais, incluindo conteúdo adulto, é permitido pelos termos atuais; a redistribuição sem autorização do autor e o uso em projetos com conteúdo preconceituoso são proibidos. A documentação não constitui uma licença de código aberto.

Site oficial: https://picopicocs.itch.io/
