# Roteiro da apresentação — Sandbox Gráfico Interativo

Tempo estimado: 5 a 7 minutos, mais perguntas. Ajuste à duração que a Mostra definir.

## Antes de começar (checklist)

- [ ] Notebook/PC ligado na tomada, outros programas fechados
- [ ] Abrir `LightSandbox/LightSandbox.uproject` com antecedência (a primeira abertura demora)
- [ ] Se a Unreal perguntar se quer salvar ao fechar, e você não mudou nada de propósito, escolher **não salvar**
- [ ] Dar **Play**, clicar dentro da cena e apertar **R**
- [ ] Testar o teclado (layout e tecla A/D) no computador que será usado
- [ ] Ter este repositório, o relatório em PDF e capturas (`docs/img`) como reserva

## 1. Abertura (30 s)

> "Todo jogo e todo filme em 3D faz milhões de contas de vetores para decidir o quão claro cada ponto deve ficar. Normalmente isso é invisível. Nosso sandbox mostra essas contas acontecendo."

## 2. A cena (30 s) — sem apertar nada

Apontar: a placa, o Sol (luz pontual) no arco, as setas **N** (verde), **L** (amarela) e **R** (rosa), o painel de valores e o painel da matriz.

## 3. O ângulo da luz (1 min 30 s) — teclas A / D

1. Mover a luz até o alto: o fator se aproxima de 100%.
2. Levar até o começo do arco (**A** até parar): `N · L` fica negativo e a difusa vai a **0%**.

> "O produto escalar entre N e L é o cosseno do ângulo entre eles. Luz de frente, cosseno perto de 1. Luz por trás, cosseno negativo, e a função máximo zera."

## 4. Intensidade e material (1 min) — W / S e 1, 2, 3

1. **S** e **W**: a luz enfraquece e volta.
2. **1**, **2**, **3**: o material escurece.

> "O ângulo é o mesmo; o que mudou foi a força da luz e quanto a superfície devolve: Id = IL × kd × máx(0, N · L)."

3. Apertar **R**.

## 5. Reflexão especular (1 min 30 s) — C e Q / E

1. Apertar **C** (polido).
2. Girar a câmera com **Q** (ou **E**) até a seta **R** apontar para a tela (ela fica curtinha) e o brilho aparecer.
3. Mostrar `R · V` chegando perto de 1 e `Is` subindo.
4. Apontar que `Id` **não mudou** enquanto a câmera girava.

> "A difusa não depende de quem olha. A especular depende: ela é o brilho que aparece quando o reflexo vem na direção do observador."

5. **X** (acetinado) e **Z** (fosco) para comparar; depois **R**.

**Antes do dia:** ache uma posição de luz e câmera em que o brilho aparece bem e memorize o caminho.

## 6. Transformação e matriz (1 min) — setas do teclado

1. **↑ / ↓** para inclinar, **← / →** para girar.
2. Mostrar que a **terceira coluna da matriz** é sempre igual a `N` no painel.

> "As colunas da matriz de rotação são os eixos da placa. O eixo 'para cima' é a normal. Girar a placa muda N, e por isso muda toda a iluminação."

3. **R** para voltar.

## 7. Encerramento (30 s)

> "Validamos os valores contra o cálculo teórico. Como próximos passos: luz direcional, sombras e as demais transformações."

## Perguntas prováveis

**A distância da luz não importa?**
No cálculo mostrado, não: usamos só a direção. A imagem da Unreal considera a distância, mas no arco ela é constante.

**Por que o brilho na tela não é igual à porcentagem?**
A Unreal usa um modelo de materiais mais complexo, tem luz ambiente e ajusta a imagem. O painel mostra o modelo teórico (Lambert e Phong); a imagem é ilustrativa.

**Por que o total pode passar de 100%?**
Porque somamos Id e Is com coeficientes escolhidos livremente. Para conservar energia, deveria valer `kd + ks ≤ 1`.

**Onde o cálculo é feito?**
No centro da placa, uma superfície plana, em Blueprint, a cada quadro.

**O que é R e como foi calculado?**
É a direção refletida: `R = 2(N · L)N − L`, o mesmo que girar L em 180° em torno de N.

**Como validaram?**
Cinco posições de luz comparadas até a sexta casa decimal, seis combinações para difusa e especular e duas orientações para a matriz.

**Usaram inteligência artificial?**
Sim, o Claude Code, conectado à Unreal. Nós definimos o que fazer e testamos; ele implementou Blueprints e materiais, fez verificações numéricas e apoiou a documentação.

> Estudem os Blueprints `BP_LightAnalyzer`, `BP_ControleLuz` e `WBP_PainelAnalise` antes da apresentação: o professor pode pedir para abrir e explicar.

## Sobre o pôster

O pôster entregue é de uma versão anterior e cita como "próximas etapas" itens que já estão prontos. Vale dizer: "desde o pôster, avançamos e já implementamos a interface, o controle da luz, a especular e a rotação".

## Divisão sugerida

| Parte | Quem |
|---|---|
| 1, 2 e 3 | Gabriel |
| 4 e 5 | Felipe |
| 6 e 7 | Os dois |
