# HD Render Core 0.5.0

[Voltar ao índice](README.md) | [HD Display Manager](HDDisplayManager.md)

**Arquivo:** `HDRenderCore.js`  
**Versão:** 0.5.0 experimental, API 1  
**Autor:** DadoCWB

## O que faz

Controla a densidade do framebuffer do renderizador, preservando as dimensões lógicas do RPG Maker MZ. Permite selecionar 1x, 2x, 3x ou 4x e ajustar a qualidade automaticamente de acordo com a capacidade do dispositivo. Também evita passes de filtros de cor neutros desnecessários, reativando o processamento quando há um efeito visual.

A densidade 1x mantém o Core ativo: não equivale a desinstalar o plugin. O Core não aumenta a escala lógica dos personagens, não altera os PNGs e não modifica a grade, as colisões ou arquivos de origem.

## Parâmetros

| Identificador | Padrão | Função |
|---|---|---|
| OptimizeColorFilters | true | Evita processamento desnecessário de filtros neutros |
| Resolution | 2 | Densidade inicial no modo manual; teto nos modos automáticos |
| Mode | manual | Manual, equilibrado (balanced) ou desempenho (performance) |
| TargetFPS | 60 | Meta de 30 a 60 FPS para o ajuste automático |
| MaxBufferMP | 8.5 | Orçamento de megapixels no modo automático; 0 desativa esse limite |
| RespectDisplay | true | Considera escala da tela e densidade de pixels do dispositivo |
| Diagnostics | false | Informações no console durante playtest |
| RuntimeKeys | true | Habilita atalhos de diagnóstico |
| PlaytestOnly | true | Limita atalhos e painel ao playtest |
| ShowPanel | false | Mostra o painel ao iniciar |

### Modos de funcionamento

- **Manual:** seleciona a densidade solicitada, sujeita aos limites do renderizador.
- **Equilibrado:** considera densidade de apresentação, orçamento, capacidade gráfica e desempenho observado.
- **Desempenho:** adapta a renderização com teto de 2x.

Na estratégia automática, três amostras baixas consecutivas permitem reduzir a densidade; quinze estáveis podem permitir aumentá-la. Um nível que já falhou por FPS não volta a ser tentado na mesma sessão automática. A alteração do modo reinicia essa avaliação. Não há garantia de atingir 60 FPS em todo hardware.

Quando o Display Manager estiver ativo, sua configuração de qualidade determina o modo e o limite utilizados pelo Core durante a apresentação. Os perfis rápidos do Display Manager 0.6.4 podem aplicar qualidade Original (1x), Automática ou Alta (2x) sem modificar a resolução lógica.

## Atalhos

| Tecla | Ação |
|---|---|
| F6 | Modo manual e alternância 1x/2x/3x/4x |
| Shift + F6 | Modo automático |
| F7 | Alternar painel de diagnóstico |
| F8 | Console nativo do playtest |

Por padrão, os atalhos e o painel são usados apenas no playtest. A seleção feita diretamente no Core durante a execução não é persistida após reiniciar. As preferências de vídeo confirmadas pelo Display Manager são armazenadas separadamente. Quando a chave geral AllowPlayerVideoSettings do Display Manager 0.6.4 está desativada, os atalhos de execução habilitados do Core são bloqueados. As chamadas explícitas da API do Core continuam disponíveis ao desenvolvedor.

## API pública

Exemplos para comandos de script e console:

```js
HDRenderCore.setResolution(2);
HDRenderCore.setMode("balanced");
HDRenderCore.setAutoLimit(2);
HDRenderCore.setHud(true);
HDRenderCore.status();
```

| Método | Finalidade |
|---|---|
| status() | Diagnóstico: versão, buffer, escala, FPS, filtros e módulos |
| setResolution(n) | Densidade manual inteira de 1 a 4 |
| cycleResolution() | Alternar densidade |
| setMode(mode) | manual, balanced ou performance |
| setAutoLimit(n) | Teto automático inteiro de 1 a 4 |
| setHud(visible) / toggleHud() | Exibição do painel |
| setFilterOptimization(enabled) | Ativar ou desativar otimização de filtros |
| setSceneFilterDensity(scene, cap) | Integração especializada com filtros de cena |
| registerModule(name, version) | Registro reservado aos módulos reconhecidos da família HD |

O contrato API 1 permite aos módulos compatíveis consultar a presença e versão do Core. O registro de módulos 0.5.0 reconhece HDCharacterRenderer, ExtendedWalkAnimation e HDTileTrial; Display Manager verifica a API independentemente. Não é necessário chamar o registro manualmente.

## Limites

Requer MZ 1.9.0 ou posterior. A correção específica de Effekseer e filtros é restrita ao MZ 1.10.0. A densidade maior não inventa detalhes que não estão na arte original; seu benefício depende dos recursos gráficos e da apresentação. Resoluções lógicas altas em 3x ou 4x aumentam substancialmente a memória e o custo de renderização.

Não há acesso à rede nem telemetria. Consulte [compatibilidade e validação](COMPATIBILIDADE.md) antes de publicar.
