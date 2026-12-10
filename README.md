# Cobrinha — Clone do slither.io

Clone multiplayer do slither.io rodando no navegador: servidor Node autoritativo (`server.js`) + cliente único em canvas (`index.html`), WebSocket (`ws`), 20 ticks/s.

## Como rodar

```bash
npm install
npm start
```

Depois abra `http://localhost:8080` (na rede local, use o IP da máquina para jogar do celular).

## Controles

- **PC**: mouse mira a cobra (ela persegue o cursor); WASD/setas também dirigem. Segure **espaço** ou o **botão do mouse** para boost.
- **Mobile**: arraste o dedo na tela (joystick virtual surge onde você tocou) e segure o botão ⚡ BOOST.

## O que tem

- Movimento contínuo por ângulo com curva suave (taxa de curva diminui conforme a cobra cresce), câmera que afasta conforme você cresce.
- Massa = pontos = tamanho: comer orbes (normais, médias e bônus dourados) faz crescer; boost dá velocidade 2x consumindo massa e soltando orbes atrás de você.
- Morrer (parede, corpo de outra cobra ou colisão de cabeça — a menor perde) derruba orbes com parte da sua massa; o próprio corpo é atravessável, como no slither.io; respawn imediato na mesma sala, com causa da morte, assassino e placar final.
- Cerco: enrole o próprio corpo em volta de uma cobra menor — quem bate no seu corpo morre e derruba comida dentro do laço para você comer. Bots bem maiores fazem o mesmo com você.
- Bots com IA enchem a sala (comem, fogem de paredes e de outras cobras, cercam presas muito menores) — dá para jogar sozinho.
- 16 skins (sólidas, listradas com padrão por segmento e família arco-íris animada — Espectro, Aurora, Doce, Pôr do Sol, Maré e Galáxia, duas com brilho neon), olhos que olham para onde você mira, língua, partículas de comida/boost, sons sintetizados (sem assets), minimapa com viewport e bônus, leaderboard (você destacado), grade no chão, vinheta vermelha perto da borda e recorde pessoal salvo no navegador.
- Salas por código: crie uma e compartilhe o código (botão Copiar), ou abra direto `?room=CODIGO`.

## Protocolo (resumo)

- Cliente → servidor: `{type:'angle',angle}`, `{type:'boost',on}`, `{type:'respawn'}` (+ compat legado `dir`).
- Servidor → cliente: `welcome` (id + meta + snapshot), `state` a cada tick (jogadores com `snake`, `radius`, `mass`, `boosting`, `skin`; comidas `[x,y,massa,tipo,hue]`; leaderboard), `died` (causa/assassino/pontos).

## Licença

MIT — código público para todo mundo usar, modificar e distribuir. Veja o arquivo `LICENSE`.
