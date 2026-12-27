---
name: cena-3d-realista
description: Deixa ambiente, interior, exterior ou produto em 3D realista sem mentir escala — medidas e câmera travadas primeiro, depois as 12 técnicas nomeadas (noise, normal, roughness, AO, HDRI, sombras, reflexo, SSS, partículas, volumetria, motion blur, grading), uma por vez.
---

# Cena 3D Realista

Use para ambiente, interior, exterior, produto ou tour 3D quando o pedido for "realista" ou "showroom". Realismo visual nunca corrige proporção errada.

## Ordem obrigatória

1. **Escala antes de beleza.** Trave as medidas reais da cena e dos objetos, gere uma vista de conferência e confira. Sem isso, imagem bonita é só referência.
2. **Geometria honesta.** Espessuras, vãos e móveis/objetos em tamanho real. Nada esticar a cena para caber o efeito.
3. **Câmera travada.** A vista bonita parte da mesma câmera da conferência. Lente 24–35 mm em ambiente interno.

## As 12 técnicas nomeadas

Aplique uma por vez, como interruptor liga/desliga na mesma câmera, nesta ordem: superfície → luz → atmosfera → câmera.

4. **Procedural noise** — quebra superfície lisa: parede, concreto, pedra, madeira, grama. Escala real, amplitude baixa. Instanciamento procedural para o repetido, com variação leve.
5. **Normal maps** — relevo sem geometria: veio da madeira, junta do piso, trama do tecido.
6. **Roughness map** — quem brilha e quem não. PBR completo = cor + roughness + normal.
7. **Ambient occlusion** — sombra de contato em cantos e embaixo de objetos, raio curto.
8. **HDRI sky** — luz e reflexos de um céu real, coerentes com a hora da cena.
9. **Soft shadows** — sombra macia, com direção e contato.
10. **Planar reflection** — piso polido, bancada, vidro e água refletem; a rugosidade manda.
11. **Subsurface scattering** — luz atravessando cortina, folha, luminária, mármore fino. Uso pontual.
12. **Particles** — poeira no feixe de sol, vapor, folhas. Com parcimônia; em still, quase nunca.
13. **Volumetric light + bloom contido** — feixe de luz e brilho só de fonte real.
14. **Motion blur** — só em vídeo/tour animado. Em still: desligado.
15. **Color grade** — ACES, exposição e branco consistentes entre vistas.

## Entrega

16. Still aprovado antes de vídeo/tour.
17. Dizer o nível real: modelo em escala, render com PBR ou imagem de referência. Nunca chamar de fotorrealista o que é 3D em código com textura melhor.
18. Performance: texturas comprimidas, instancing, LOD; precisa rodar no aparelho de destino.
