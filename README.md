# broll-skill

> **Arquivado.** A skill `broll` continua na [coleção de skills](https://github.com/viktorkav/skills/tree/main/skills/broll), que faz parte da [base de IA do ViktorKav](https://github.com/viktorkav/ia). Este repositório fica só para consulta.

Skill de [Claude Code](https://claude.com/claude-code) pra buscar e baixar b-roll do YouTube a partir de um roteiro de vídeo.

Dado um roteiro em Markdown, a skill:

1. **Analisa o roteiro** e identifica os clipes de b-roll necessários (trailers de jogos, keynotes, demos de produto), com título, fonte oficial e query de busca
2. **Apresenta o plano** numa tabela e espera sua aprovação antes de baixar qualquer coisa
3. **Busca em 2 tempos** no YouTube: primeiro lista 5 candidatos por query, depois escolhe o upload do **canal oficial** (nunca baixa o 1º resultado às cegas — evita re-upload, reaction ou vídeo errado)
4. **Baixa via yt-dlp** em background: AV1 quando disponível, mínimo 1080p, video-only, nomeado em ordem de aparição no roteiro (`01-slug.mp4`, `02-slug.mp4`, ...)
5. **Verifica com ffprobe** e rebaixa automaticamente o que vier abaixo de 1080p

Keynotes e VODs longos não são baixados inteiros — a skill recorta só o trecho relevante com `--download-sections`.

## Instalação

Requisitos: [yt-dlp](https://github.com/yt-dlp/yt-dlp) e [ffmpeg](https://ffmpeg.org/) no PATH.

```bash
# macOS
brew install yt-dlp ffmpeg
```

Copie a skill pro seu diretório de skills do Claude Code:

```bash
git clone https://github.com/viktorkav/broll-skill.git
mkdir -p ~/.claude/skills
cp -r broll-skill/skills/broll ~/.claude/skills/broll
```

Pronto — numa sessão do Claude Code, chame:

```
/broll caminho/do/roteiro.md
```

## Formato de roteiro

A skill não exige formato específico — ela lê o Markdown e identifica jogos, eventos, produtos e keynotes mencionados. Quanto mais claro o roteiro nomear as coisas ("o trailer de X", "o keynote da Y"), melhor a identificação.

## Adaptação

O final do `SKILL.md` traz dicas pra adaptar ao seu fluxo: integrar um acervo local de clipes, gerar lower-thirds de crédito a partir dos metadados, etc. Edite o arquivo à vontade — skill é texto.

## Licença

MIT

---

Extraída do fluxo de produção do canal [ViktorKav](https://www.youtube.com/@VKav).
