# Sandbox Gráfico Interativo para Visualização de Iluminação e Conceitos Matemáticos em Computação Gráfica

Projeto A3 da disciplina **Computação Gráfica e Realidade Virtual**, curso de Ciência da Computação (UniCuritiba).
Professor: Rubem Matimoto Koide.

> [!IMPORTANT]
> **Não use o botão "Download ZIP"**: ele não traz os arquivos da Unreal (guardados no Git LFS), e o mapa não abre. Instale o [Git](https://git-scm.com/downloads), que no Windows já inclui o Git LFS, e rode:
>
> ```
> git lfs install
> git clone https://github.com/Gabrielkeppen/Light_SandBox.git
> ```

## Integrantes

| Integrante | RA |
|---|---|
| Gabriel Thiago Casini Keppen | 172422353 |
| Felipe Silva Muchinski | 172422440 |

## Sobre o projeto

Motores gráficos usam vetores, matrizes e produtos escalares o tempo todo, mas quase sempre de forma invisível. Este sandbox, feito na Unreal Engine, mostra essa matemática enquanto ela acontece: o usuário move a luz, gira a superfície e a câmera, troca propriedades do material e vê os vetores, os valores e o resultado visual mudarem em tempo real.

![Visão geral do sandbox](docs/img/04_play_visao_geral.png)

**Vídeo de demonstração** (cerca de 1 minuto): [assista no YouTube](https://youtu.be/XhOAgWfr2Nk). O arquivo original está em [`docs/video/demonstracao_light_sandbox.mp4`](docs/video/demonstracao_light_sandbox.mp4)

## Como executar

1. Instale a **Unreal Engine 5.8** e o **Git LFS**.
2. Clone o repositório (`git lfs install` antes do clone).
3. Abra `LightSandbox/LightSandbox.uproject`. O projeto abre no mapa `SandBoxMap`.
4. Clique em **Play** e depois dentro da cena. **Esc** encerra; **Shift+F1** libera o mouse.

## Controles

| Tecla | Ação |
|---|---|
| A / D | Move a luz em um arco, como o Sol no céu |
| W / S | Aumenta ou diminui a intensidade da luz (`IL`, de 0 a 1) |
| 1 / 2 / 3 | Coeficiente difuso do material (`kd` = 0,8 / 0,5 / 0,2) |
| Z / X / C | Fosco (`ks` = 0), acetinado (`ks` = 0,3; `n` = 8), polido (`ks` = 0,6; `n` = 32) |
| Q / E | Gira a câmera em volta da placa |
| Setas ↑ / ↓ | Inclina a placa (-70° a 70°) |
| Setas ← / → | Gira a placa (-180° a 180°) |
| R | Restaura intensidade, material, câmera e placa (a posição da luz não muda) |

## O que é calculado

Todos os valores são calculados no centro da placa.

| Grandeza | Expressão |
|---|---|
| Direção da luz | `L = (PL − P) / ‖PL − P‖` |
| Ângulo de incidência | `θ = arccos(N · L)` |
| Reflexão difusa | `Id = IL × kd × máx(0, N · L)` |
| Direção refletida | `R = 2(N · L)N − L` |
| Reflexão especular (Phong) | `Is = IL × ks × máx(0, R · V)ⁿ`, zero se `N · L ≤ 0` |
| Total | `I = Id + Is` |
| Rotação da placa | `N = M × (0, 0, 1)`, a terceira coluna da matriz `M` |

Na tela aparecem os vetores `N` (verde), `L` (amarelo) e `R` (rosa), o painel com os valores e o painel da matriz.

## Estrutura do projeto

| Caminho | Conteúdo |
|---|---|
| `LightSandbox/Content/Maps/SandBoxMap` | Cena |
| `LightSandbox/Content/Blueprints/BP_LightAnalyzer` | Placa analisada: `N`, `L`, `N · L`, ângulo e setas |
| `LightSandbox/Content/Blueprints/BP_ControleLuz` | Teclado, arco da luz, câmera, material, especular e rotação da placa |
| `LightSandbox/Content/UI/WBP_PainelAnalise` | Painéis e rótulos na tela |
| `LightSandbox/Content/Materials` | Materiais da cena |
| `docs/` | Documentos, capturas, resultados de validação e roteiro |

## Validação

Com a placa inclinada 20° no ponto (0, 0, 150), cinco posições da luz foram comparadas com o cálculo teórico, em outubro e novamente em 30/11/2026. Os valores estão em [`docs/resultados.json`](docs/resultados.json).

| Caso | Posição da luz (cm) | `N · L` | `θ` | Fator difuso |
|---|---|---|---|---|
| A | (0, 0, 550) | 0,9397 | 20,0° | 94,0% |
| B | (350, −250, 400) | 0,2316 | 76,6° | 23,2% |
| C | (400, 0, 150) | −0,3420 | 110,0° | 0,0% |
| D | (−400, 0, 300) | 0,6502 | 49,4° | 65,0% |
| E | (−200, 0, 500) | 0,9856 | 9,7° | 98,6% |

Os termos difuso e especular foram conferidos em seis combinações de parâmetros, e a matriz de rotação em duas orientações.

## Limitações

- O cálculo é feito em um único ponto e usa a normal de uma superfície plana.
- A imagem é desenhada pela Unreal com um modelo próprio, com luz ambiente e atenuação por distância; o brilho na tela não equivale numericamente aos valores do painel.
- `IL`, `kd` e `ks` são valores relativos, não unidades físicas. Com `kd + ks > 1`, o total pode passar de 100%.
- A matriz exibida contém apenas a rotação, no sistema de coordenadas de mão esquerda da Unreal.

## Trabalhos futuros

- Luz direcional, como alternativa à pontual
- Translação e escala na visualização de matrizes
- Módulo de sombras
- Normais por vértice em malhas curvas

## Ferramentas

Unreal Engine 5.8 (Blueprints), Git, GitHub e Git LFS. O assistente de IA Claude Code, conectado ao editor pelo Model Context Protocol, foi usado na implementação dos Blueprints, materiais e documentos, a partir das decisões e dos testes da equipe.

## Entregas

| Entrega | Data | Status |
|---|---|---|
| Proposta inicial | 07/09/2026 | Entregue |
| Entrega parcial (documento ABNT) | 12/10/2026 | Entregue |
| Pôster | 11/2026 | Entregue |
| Avaliação A3 (relatório ABNT e apresentação na Mostra UniCuritiba) | 30/11 a 05/12/2026 | Em andamento |
