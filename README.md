# Claude Skills

Skills reutilizáveis para Claude e agentes de IA. Cada skill é um método nomeado, escrito em um arquivo `SKILL.md`, para usar em qualquer projeto: copie a pasta da skill para o seu projeto ou cole o conteúdo no prompt do agente.

## Skills

### video-3d-realista
Para vídeo, jogo, tour 3D, produto ou personagem quando o pedido é "deixa mais realista".
Arquivo: [`skills/video-3d-realista/SKILL.md`](skills/video-3d-realista/SKILL.md)

### cena-3d-realista
Para ambiente, interior, exterior, produto ou tour 3D com escala honesta.
Arquivo: [`skills/cena-3d-realista/SKILL.md`](skills/cena-3d-realista/SKILL.md)

## A ideia central

"Deixa mais realista" não diz o que falta. O método é **nomear a técnica**, aplicar **uma por vez** como interruptor liga/desliga **na mesma câmera** e comparar antes/depois. Assim você vê o que cada técnica fez e desliga o que piorou ou pesou.

Ordem de trabalho: **escala e câmera travadas → superfície → luz → atmosfera → câmera → color grade**. Still aprovado antes de vídeo.

## As 12 técnicas

| # | Técnica | O que resolve |
|---|---------|---------------|
| 1 | Procedural noise | Superfície lisa demais, com cara de papel |
| 2 | Normal maps | Falta de relevo: veio, junta, trama |
| 3 | Roughness map | Tudo brilhando igual, sem material de verdade |
| 4 | Ambient occlusion | Falta de sombra de contato nos cantos |
| 5 | HDRI sky | Luz e reflexo sem ambiente real |
| 6 | Soft shadows | Sombra dura ou flutuando |
| 7 | Planar reflection | Piso, vidro e água sem refletir |
| 8 | Subsurface scattering | Pele, folha e cortina sem luz atravessando |
| 9 | Particles | Ar morto, sem poeira, vapor ou vida |
| 10 | Volumetric light | Feixe de luz invisível |
| 11 | Motion blur | Câmera deslizando dura no vídeo |
| 12 | Color grade | Cor e exposição inconsistentes entre cenas |

## Exemplos

Cena com HDRI, sombras macias, luz volumétrica, partículas e color grade:

![Exemplo de cena realista](examples/exemplo-cena-realista.jpg)

Antes (cor lisa, sem luz) e depois (técnicas nomeadas aplicadas):

![Antes e depois](examples/exemplo-antes-depois.jpg)

## Como usar

Frase pronta para colar no agente:

> Use a skill video-3d-realista. Escala e câmera travadas primeiro, vista de conferência, depois aplique as 12 técnicas nomeadas, uma por vez, como interruptor liga/desliga na mesma câmera. Still aprovado antes de vídeo.

## Regras de honestidade

- Realismo visual nunca corrige proporção errada.
- Nunca chamar de fotorrealista o que é 3D em código com textura melhor.
- Dizer o nível real da entrega: modelo em escala, render com PBR ou imagem de referência.
