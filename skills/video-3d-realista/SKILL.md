---
name: video-3d-realista
description: Deixa vídeo, jogo, tour ou cena 3D realista nomeando a técnica que falta — as 12 técnicas (procedural noise, normal maps, roughness, ambient occlusion, HDRI, soft shadows, planar reflection, subsurface scattering, particles, volumetric light, motion blur, color grade), uma por vez, com escala e câmera travadas.
---

# Vídeo 3D Realista

Use quando o pedido for "deixa mais realista" em vídeo, jogo, tour 3D, cena de produto, ambiente ou personagem. "Mais realista" não diz o que falta: nomeie a técnica, aplique uma por vez como interruptor liga/desliga na mesma câmera e compare antes/depois. Assim dá para ver o que cada técnica fez e desligar o que piorou ou pesou.

## Ordem obrigatória

1. **Escala e câmera antes de beleza.** Trave medidas reais da cena (metros), posição da câmera e lente. Gere uma vista de conferência. Realismo visual nunca corrige proporção errada.
2. **Geometria honesta.** Espessuras, vãos e objetos em tamanho real. Nada esticar a cena para caber o efeito.
3. **Uma técnica por vez**, nesta ordem: superfície → luz → atmosfera → câmera. Depois de cada uma, compare na mesma câmera.

## As 12 técnicas nomeadas

4. **Procedural noise** — quebra superfície lisa de papel: variação sutil em parede, pedra, concreto, pele, tecido, terreno. Ruído em escala real, amplitude baixa. Junto: instanciamento procedural para o repetido (plantas, telhas, ripas, multidão) com variação leve de rotação/cor/escala.
5. **Normal maps** — relevo sem geometria: veio da madeira, junta do piso, trama do tecido, poros, frisos. Intensidade contida; normal forte vira plástico amassado.
6. **Roughness map** — quem brilha e quem não: metal e piso polido refletem, tecido e parede fosca não. PBR completo = cor + roughness + normal, textura em escala real.
7. **Ambient occlusion** — sombra de contato onde a luz não chega: cantos, embaixo de objetos, dobras. Raio curto; AO exagerado suja a cena.
8. **HDRI sky** — luz e reflexos vindos de um céu/ambiente real, coerentes com a hora da cena. Não pode mudar a cor do material a ponto de mentir.
9. **Soft shadows** — sombra macia e com direção, contato no chão. Nada de sombra flutuando ou dura sem motivo.
10. **Planar reflection** — piso polido, água, vidro e metal refletem o ambiente. A rugosidade manda: superfície fosca não vira espelho.
11. **Subsurface scattering (SSS)** — luz atravessando material translúcido: pele, orelha, folha, cortina, cera, mármore fino. Uso pontual; objeto sólido não tem SSS.
12. **Particles** — vida no ar, com parcimônia: poeira no feixe de sol, vapor, fumaça, folhas, respingo. Partícula demais vira efeito de jogo barato; em still, quase nunca.
13. **Volumetric light + bloom contido** — feixe de luz visível e brilho só de fonte real. Bloom baixo; cena não é letreiro.
14. **Motion blur** — só em vídeo, para a câmera não deslizar dura. Em still e vista de conferência: desligado, porque borrão esconde detalhe.
15. **Color grade** — ACES tone mapping, exposição e balanço de branco consistentes entre cenas, saturação contida. Mesmo grade em todas as vistas para parecer o mesmo lugar.

## Entrega e conferência

16. Still aprovado antes de vídeo. Cada entrega diz: o que é modelo em escala, o que é referência e quais técnicas estão ligadas.
17. Performance: texturas comprimidas, instancing nos repetidos, LOD quando precisar; precisa rodar no aparelho de destino.
18. Nunca chamar de fotorrealista o que é 3D em código com textura melhor. Dizer o nível real da entrega.

## Frase pronta

"Use a skill video-3d-realista. Escala e câmera travadas primeiro, vista de conferência, depois aplique as 12 técnicas nomeadas, uma por vez, como interruptor liga/desliga na mesma câmera. Still aprovado antes de vídeo."
