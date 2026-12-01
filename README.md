# cartoon-audio-short

Skill para Qoder que produz um curta de desenho animado vertical (1080x1920, 30 fps) a partir de
ideia, roteiro e locução do usuário, em português do Brasil.

O fluxo completo está em [SKILL.md](SKILL.md): 10 ideias → roteiro → locução gravada → vídeo final
com música e efeitos sintetizados mixados 12 dB abaixo da voz (com portão de inteligibilidade por
faixa de frequência).

## Conteúdo

- `SKILL.md` — o playbook da skill (regras, etapas, armadilhas medidas).
- `kit/engine/` — motor de render: mundo 3D pintado + cards cartoon 2D em three.js no Chromium headless (sem GPU).
- `kit/example/soldier/` — exemplo pronto ("The Soldier Who Never Left"): plano de planos e tabela de cues de áudio.
- `kit/tools/` — `setup.sh`, `timing.py`, `render.mjs`, `sheet.py`, `mix.py`, `finish.sh`.
- `kit/vendor/` — dependências embutidas: three.js r160 e a biblioteca Pen `toon.ts`.

## Requisitos

Node 22.6+, Python 3 com numpy + Pillow, ffmpeg e Playwright com Chromium.

## Crédito

Construído sobre [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) (MIT),
de onde vêm `toon.ts`, os valores de visual e as regras de legibilidade. three.js (MIT) usado na versão r160.
