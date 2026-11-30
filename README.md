# dark-channels

Pipeline para criar e operar canais dark (sem rosto) no YouTube: pesquisa de nicho com dados, roteiro com Claude, narração, montagem, upload agendado e acompanhamento de métricas.

Plano completo: [Plano: Canais Dark no YouTube](https://claude.ai/artifact/EAZdozNa1D1ibvQu5zNXRB)

## Status

| Etapa | Módulo | Status |
| --- | --- | --- |
| Pesquisa de outliers | `dark_channels/research.py` | pronto |
| Roteiro com Claude | `dark_channels/script.py` | pronto |
| Upload agendado | `dark_channels/upload.py` | pronto |
| Narração (Piper local; VoiceStudio opcional) | `dark_channels/voice.py` | pronto |
| Visuais + montagem (FFmpeg) | `dark_channels/render.py` | pronto |
| Legendas dinâmicas | `dark_channels/subtitles.py` | pronto |
| Cortes verticais 9:16 | `dark_channels/shorts.py` | pronto |
| Thumbnail | `dark_channels/thumbnail.py` | a fazer |
| Métricas e relatório semanal | `dark_channels/analytics.py` | a fazer |

## Estrutura

```
channels/<canal>/config.yaml   # nicho, idioma, voz, cadência
channels/<canal>/prompts/      # prompts do canal
dark_channels/                 # código do pipeline
queue/<canal>/                 # roteiros aguardando sua aprovação
data/                          # saídas de pesquisa e métricas (não versionado)
```

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # preencha as chaves
```

Chaves necessárias (no `.env` local ou em *Settings → Secrets* do GitHub):

- `ANTHROPIC_API_KEY`: [console.anthropic.com](https://console.anthropic.com)
  (só para `script.py`; a narração **não** usa chave paga)
- `YOUTUBE_API_KEY`: Google Cloud → APIs → YouTube Data API v3 → Credenciais → Chave de API (usada só na pesquisa)
- `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, `YOUTUBE_REFRESH_TOKEN`: OAuth do canal, para upload (gere o refresh token com `python -m dark_channels.youtube_auth`)

## Uso

```bash
# 1. Achar outliers (vídeos que performaram muito acima do tamanho do canal)
python -m dark_channels.research --keywords "história do brasil" "mistérios reais" --days 90

# 2. Gerar um roteiro para a fila de aprovação
python -m dark_channels.script --channel exemplo --topic "O mistério do voo 914"

# 3. Aprovar: mude "status: pending" para "status: approved" no arquivo em queue/exemplo/

# 4. Narrar o roteiro aprovado (Piper local, custo US$ 0)
python -m dark_channels.voice --channel exemplo --script queue/exemplo/<arquivo>.json

# 5. Montar o vídeo longo (precisa do manifesto de mídias, com licenças)
python -m dark_channels.render --narracao data/exemplo/<roteiro>/narracao/manifesto.json \
    --midias data/exemplo/<roteiro>/midias.json --saida data/exemplo/<roteiro>/video.mp4

# 6. Queimar a legenda no vídeo longo
python -m dark_channels.subtitles --narracao data/exemplo/<roteiro>/narracao/manifesto.json \
    --queimar data/exemplo/<roteiro>/video.mp4 --saida data/exemplo/<roteiro>/video-legendado.mp4

# 7. Gerar os Shorts verticais que o roteiro pediu
python -m dark_channels.shorts --roteiro queue/exemplo/<arquivo>.json \
    --narracao data/exemplo/<roteiro>/narracao/manifesto.json \
    --video data/exemplo/<roteiro>/video.mp4 --pasta data/exemplo/<roteiro>/shorts

# 8. Enviar um vídeo pronto, agendado
python -m dark_channels.upload --channel exemplo --video out/video.mp4 --script queue/exemplo/<arquivo>.json --publish-at 2026-11-20T18:00:00-03:00
```

## Narração local (sem chave, sem custo)

Motor padrão: **[Piper](https://github.com/OHF-Voice/piper1-gpl)** com voz
treinada em português do Brasil. Roda na CPU, sem servidor e sem GPU, a cerca
de 6 a 8 vezes o tempo real. Não usamos ElevenLabs.

### Instalar o Piper (uma vez, fora deste repositório)

O motor do Piper é **GPL-3.0**. Ele fica num ambiente Python próprio e o
`voice.py` o chama como programa separado; **não** o adicione ao
`requirements.txt`, não o importe e não copie arquivos dele para cá. A GPL
cobre o programa, não o áudio que ele gera. Um teste quebra se alguém
importar o piper dentro de `dark_channels/`.

Windows (PowerShell):

```powershell
$P = "$env:LOCALAPPDATA\piper-tts"
python -m venv "$P\.venv"
& "$P\.venv\Scripts\python.exe" -m pip install "piper-tts==1.8.0"
New-Item -ItemType Directory -Force "$P\vozes" | Out-Null
foreach ($v in "cadu","jeff") { foreach ($f in "pt_BR-$v-medium.onnx","pt_BR-$v-medium.onnx.json") {
  Invoke-WebRequest "https://huggingface.co/rhasspy/piper-voices/resolve/main/pt/pt_BR/$v/medium/$f" -OutFile "$P\vozes\$f" } }
```

Linux/macOS: o mesmo em `~/.local/share/piper-tts`, com `.venv/bin/python`.
Ocupa cerca de 306 MB: 185 MB de ambiente e 60 MB por voz. Para instalar em
outro lugar, defina `PIPER_HOME` (ou `PIPER_PYTHON` e `PIPER_VOICES_DIR`).

SHA-256 conferidos em 30/11/2026:
`pt_BR-cadu-medium.onnx` `d5a662e3…282499de`,
`pt_BR-jeff-medium.onnx` `82ddcdb0…3bce94e1`.

### Vozes liberadas

Só `pt_BR-cadu-medium` e `pt_BR-jeff-medium`. A lista é fechada
(`VOZES_PIPER_LIBERADAS`, em `voice.py`) porque cada voz do Piper tem licença
própria, herdada dos dados de treino, e muitas são não comerciais. Os
[MODEL_CARD](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR)
de cadu e jeff (lidos em 30/11/2026) declaram dataset **CC0**, com fine-tune
da voz-base `nl_BE-rdh-medium`, também CC0 e treinada do zero: nenhum elo da
cadeia exige atribuição. **Não use `pt_BR-faber`**: ela descende da base
Hi-Fi TTS (CC BY 4.0) e exige atribuição. Para liberar outra voz, leia o
MODEL_CARD dela e o da voz-base antes de pôr o nome na lista.

O Piper sorteia variação a cada geração: duas narrações do mesmo texto não
saem idênticas byte a byte. Não tem problema, porque a duração de cada cena é
sempre medida no arquivo gerado.

### Alternativa: VoiceStudio

O [VoiceStudio](https://github.com/debpalash/VoiceStudio) roda na máquina e
expõe um endpoint compatível com a API da OpenAI em `POST /v1/audio/speech`.
Para usá-lo, ponha `engine: supertonic3` (e `name: M1`, por exemplo) no
`config.yaml` do canal e abra o aplicativo uma vez para ele subir o backend;
o `voice.py` o encontra sozinho. Em 30/11/2026 o Supertonic-3 deixou de ser o
padrão porque a pronúncia soou como português de Portugal.

O `voice.py` gera **um arquivo por cena** e um manifesto `manifesto.json` com a
duração medida de cada uma. Esse manifesto é o que sincroniza visuais, legendas
e cortes verticais — nenhum passo seguinte precisa adivinhar tempo.

GPU com menos de 16 GB de VRAM (caso da RTX 3060): se algum motor falhar com
`CUDA out of memory` ou `Triton compilation failed` na primeira geração, ligue
**Configurações → Desempenho → Desativar torch.compile**, ou exporte
`TORCH_COMPILE_DISABLE=1` antes de abrir o aplicativo.

### Escreva o roteiro com acentuação correta

O texto vai direto para o motor de voz, então a ortografia é a pronúncia.
Testado em 20/11/2026: `explicacao oficial`, sem cedilha e sem til, sai falado
como "Explicacal Oficial" e ainda faz o motor repetir o trecho no fim do
áudio. Com `explicação oficial` a mesma frase sai correta. Vale para todo
acento, inclusive em nomes próprios.

### Licença do motor de voz

O motor **não** pode ser um de `MOTORES_NAO_COMERCIAIS` (`voice.py`). O padrão
do próprio VoiceStudio, `omnivoice` (`k2-fsa/OmniVoice`), é CC-BY-NC e não
serve para canal monetizado — a narração é recusada antes de sair qualquer
requisição, mesmo que o `config.yaml` do canal não traga o campo `engine`.
O padrão do nosso código é o `piper` com voz liberada; o `supertonic3`
(MIT + OpenRAIL-M) continua aceito como opção.

## Mídia e licenças

O `render.py` **recusa** qualquer mídia sem `source` e `license` declarados, e
só aceita as fontes da lista de `FONTES_ACEITAS` (mídia própria, gerada
localmente, Pexels, Pixabay, biblioteca de áudio do YouTube, ou outra licença
registrada). Formato do `midias.json`:

```json
[
  {"path": "data/.../fundo-1.png", "source": "pexels",
   "license": "Pexels License", "credit": "Fulano",
   "url": "https://www.pexels.com/photo/...", "scene": 0}
]
```

**Várias mídias por cena:** todas as que apontam para a mesma `scene` entram,
na ordem do arquivo, repartindo o tempo da cena em planos iguais (a soma dos
frames é exata, então a sincronia com a narração não muda). Cada imagem fixa
ganha um zoom lento que dura o plano inteiro. Conte com **uma mídia a cada
6 s de narração**: uma cena de 35 s pede 6. O `render.py` lista no relatório
as cenas com plano acima de 6 s e quantas mídias elas pediriam.

## Regras para não perder a monetização

- Roteiro original por vídeo, sempre aprovado por um humano antes de publicar.
- Nada de clipes de terceiros. Só mídia própria, gerada ou com licença registrada.
- Todo upload marca `containsSyntheticMedia` (selo de IA do YouTube).
- Volume moderado: nada de dezenas de vídeos quase iguais por dia.
