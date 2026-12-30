# PICO HD Essentials

**Renderização HD, câmera e apresentação para RPG Maker MZ.**

Desenvolvido por **DadoCWB** | [Pico Pico Creative Studio](https://picopicocs.itch.io/)

PICO HD Essentials reúne dois plugins independentes que formam a base da série PICO HD. O objetivo é oferecer mais controle sobre a qualidade visual e a experiência de jogo sem alterar a lógica dos mapas ou obrigar o desenvolvedor a abandonar os recursos tradicionais do RPG Maker.

| Plugin | Versão documentada | Responsabilidade |
|---|---|---|
| HD Render Core | 0.5.0 experimental | Densidade de renderização, desempenho e diagnóstico |
| HD Display Manager | 0.5.0 experimental | Apresentação, câmera, interface HD e ancoragem de imagens |

## Por onde começar

1. [Instalação e primeiros passos](INSTALACAO.md)
2. [Manual do HD Render Core](HDRenderCore.md)
3. [Manual do HD Display Manager](HDDisplayManager.md)
4. [Compatibilidade e validação](COMPATIBILIDADE.md)
5. [English quick start](EN.md)

## Recursos de interface

A versão 0.5.0 acrescenta perfis independentes de escala, texto e indicadores em alta definição, windowskins HD opcionais e escolha individual do tamanho dos bustos. O desenvolvedor decide quais ajustes ficam disponíveis ao jogador.

## Escolha somente os recursos de que precisa

O Core funciona sozinho. O Display Manager depende do Core, mas não precisa de nenhum outro plugin da série. Os módulos de personagens HD, tilesets HD e animações de caminhada estendidas são extensões opcionais e não integram o Essentials.

O par Essentials não substitui as artes originais por artes HD automaticamente. É possível continuar usando os personagens, tilesets, eventos e animações convencionais do MZ. A resolução interna de renderização e o tamanho da apresentação são conceitos distintos.

## Estado do desenvolvimento

Documentação das versões experimentais verificadas em 30/12/2026. O ambiente de referência é RPG Maker MZ 1.10.0, NW.js 0.48.4 e Windows. A compatibilidade com configurações diferentes não é presumida.

Esta pasta contém documentação pública. Os arquivos JavaScript, projetos de demonstração e pacotes de distribuição não estão incluídos aqui.

## Autoria e licença

Autor: DadoCWB. Os termos contidos nos plugins regem seu uso. O uso em projetos pessoais e comerciais, incluindo conteúdo adulto, é permitido pelos termos atuais; a redistribuição sem autorização do autor e o uso em projetos com conteúdo preconceituoso são proibidos. A documentação não constitui uma licença de código aberto.

Site oficial: https://picopicocs.itch.io/
