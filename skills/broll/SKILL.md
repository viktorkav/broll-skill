---
name: broll
description: Use quando um roteiro de vídeo precisar de b-roll do YouTube — trailers, keynotes, demos e material oficial. Identifica os clipes a partir do roteiro, busca os uploads dos canais oficiais e baixa em alta qualidade via yt-dlp.
---

# /broll

Pipeline de b-roll para roteiros de vídeo. Dado um roteiro, analisa o conteúdo, identifica os clipes de b-roll necessários (trailers, keynotes, demos), busca os uploads **oficiais** no YouTube e baixa via yt-dlp em alta qualidade.

Argumento: `$ARGUMENTS` — caminho do roteiro (arquivo Markdown). Se não fornecido, perguntar.

**Pré-requisitos:** `yt-dlp` e `ffprobe` (vem com o ffmpeg) instalados e no PATH.

---

## Passo 1: Ler o roteiro e identificar b-roll

1. Leia o roteiro completo em `$ARGUMENTS`
2. Defina a pasta de destino dos downloads. Se o usuário não indicou, pergunte antes de baixar qualquer coisa.
3. Analise cada segmento do roteiro e identifique:
   - Jogos mencionados (nome do jogo + publisher/desenvolvedor)
   - Eventos mencionados (nome do evento + empresa/canal fonte)
   - Produtos/hardware mencionados (nome do produto + empresa)
   - Personalidades mencionadas em keynotes (nome da pessoa + empresa)
4. Pra cada item identificado, determine:
   - **Tipo**: `game` (jogo) ou `source` (evento/tech/keynote/hardware)
   - **Título**: nome do jogo, evento ou produto
   - **Subtítulo**: publisher (se game) ou `@handle` do YouTube do canal oficial (se source)
   - **Query de busca**: termos específicos pra encontrar o trailer/keynote oficial no YouTube

## Passo 2: Apresentar o plano (gate único)

Antes de baixar qualquer coisa, apresente o plano completo e espere aprovação — um gate só.

1. Monte UMA tabela com todos os clipes, na ordem de aparição no roteiro: `NN · título · subtítulo · query`
2. Apresente via texto (a lista pode ser longa) e confirme a pasta de destino no mesmo texto.
3. Pergunte uma única vez: "Plano OK? Baixo do YouTube?" (Sim / Editar / Cancelar)
4. Se o usuário quiser editar, ajuste e re-apresente só o que mudou.

## Passo 3: Download via yt-dlp (background, sem subagentes)

Dispare os downloads como **processos em background** — download é comando de shell; subagente aqui só queima tokens e latência sem ganhar nada. Até ~5 processos simultâneos; terminou um, dispara o próximo.

**Busca em 2 tempos — nunca baixar o 1º resultado às cegas** (risco de re-upload, reaction ou vídeo errado):

1. Listar candidatos (rápido, sem download; pode rodar pra todos os clipes de uma vez):
   ```bash
   yt-dlp "ytsearch5:QUERY" --flat-playlist \
     --print "%(id)s | %(channel)s | %(title)s | %(duration)s"
   ```
2. Escolher o resultado do **canal oficial** (publisher/empresa/canal do evento) com duração plausível. Nenhum candidato oficial nos 5 → refinar a query e repetir.
   - **Duração > ~15 min (keynote, VOD):** NÃO baixar inteiro — 2h de keynote em 1080p são 10+ GB pra segundos de b-roll. Definir o trecho relevante e baixar só ele com `--download-sections "*HH:MM:SS-HH:MM:SS"` (os capítulos do vídeo ajudam a localizar), ou confirmar explicitamente com o usuário antes de um download longo.
3. Baixar pela URL escolhida (em background):
   ```bash
   yt-dlp "https://www.youtube.com/watch?v=VIDEO_ID" \
     -f "bv[vcodec^=av01][height>=1080]/bv[height>=1080]" \
     --no-playlist --socket-timeout 30 --retries 3 \
     -o "PASTA_DESTINO/NN-slug-descritivo.%(ext)s"
   ```

Regras:
- **Codec preferido**: AV1 (`av01`), fallback pra melhor disponível
- **Resolução mínima**: 1080p — nada abaixo é usável
- **Sem áudio**: o seletor `bv` garante video-only (b-roll não precisa do áudio; se o seu uso precisar, troque por `bv+ba`)
- **Numeração**: `01`, `02`, ... na ordem de aparição no roteiro
- **Nome do arquivo**: `NN-slug-descritivo.EXT` (kebab-case)
- **Preferência**: conteúdo oficial de publishers e empresas (não reaction videos)

## Passo 4: Verificação final

Quando os downloads terminarem:

1. Verifique a resolução de cada arquivo com `ffprobe`:
   ```bash
   ffprobe -v error -select_streams v:0 \
     -show_entries stream=width,height,codec_name -of csv=p=0 ARQUIVO
   ```
2. Delete e rebaixe qualquer arquivo abaixo de 1080p com query alternativa (também em background)
3. Liste todos os arquivos na pasta com `ls -la`
4. Reporte a tabela final ao usuário: arquivo, resolução e tamanho

---

## Dicas de adaptação

- **Acervo local:** se você mantém um arquivo/NAS com b-roll de vídeos passados, adicione um passo antes do download que consulta seu índice e reaproveita clipes existentes em vez de re-baixar.
- **Lower-thirds:** se seus b-rolls levam lower-third de crédito (título + publisher/@handle), os campos `título` e `subtítulo` do Passo 1 já são o input pronto pra sua ferramenta de motion (Remotion, After Effects, etc.).
- **Direitos de uso:** baixar trailer/keynote pra ilustrar comentário e crítica é prática comum no YouTube, mas a responsabilidade do uso (fair use, Content ID, monetização) é sua.
