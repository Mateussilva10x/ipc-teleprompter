# SHURIMA — O Império Não Morreu (música final e letra nova) · Relatório técnico

## Arquivos (`renders/`)
| Arquivo | Descrição |
|---|---|
| `SHURIMA_-_O_Imperio_Nao_Morreu_-_Atlas_Sonoro_1080p.mp4` | Master em qualidade máxima: 727 MB, H.264 High CRF 18 (~21,8 Mbps). É o arquivo desta branch. |
| `SHURIMA_-_letra.srt` | Legenda separada com os tempos reais da voz (a letra animada já está no vídeo) |
| `tabela_secoes.md` | Seções musicais e seus tempos |

## Especificações (master)
- **Resolução:** 1920 × 1080, 16:9, 30 fps, 7.897 quadros.
- **Duração:** 263,23 s (4 min 23 s), igual à da música (263,232 s).
- **Vídeo:** H.264 High, yuv420p, `faststart`.
- **Áudio:** AAC LC, 48 kHz, estéreo, 320 kbps. A música (`b7609477-Shurima_-_final_final.mp3`) foi só recodificada, sem corte, loop ou alteração de velocidade. Sonoridade de −14,7 LUFS, contra −14,6 LUFS do original.
- **Sincronia:** vídeo e áudio começam em 0,000 s.

## Verificações no arquivo renderizado
- Decodifica do início ao fim sem erros.
- `blackdetect` não encontrou nenhum trecho preto, mesmo com a entrada e a saída suaves.
- Nenhuma imagem esticada.
- 27 quadros amostrados ao longo da música foram conferidos visualmente.

## Sincronização
- O áudio foi transcrito com o faster-whisper (modelo medium), já instalado em um ambiente isolado. Nada foi instalado nesta produção.
- Todas as 102 linhas foram casadas com a letra enviada, e cada palavra entra no instante em que é cantada.
- **Estrutura:** introdução instrumental de 0 a 22 s; a primeira voz entra em 22,06 s. O áudio não tem a abertura falada da versão anterior.
- **Refrãos repetidos:** o refrão 1 (77,9–97,8 s) e o refrão 2 (144,7–164,2 s) são cantados **duas vezes seguidas**, embora a letra enviada traga cada um só uma vez. A tela mostra as 4 linhas duas vezes, como é cantado.
- Os pontos duvidosos (verso 2 e verso 3, onde as linhas ficam a 1–2 s uma da outra) foram conferidos nos espectrogramas.

## Edição
- **Planos:** 108 planos, média de 2,4 s.
- **Painéis:** refrão 1 (2ª repetição), refrão 2 (1ª repetição) e refrão final (4 últimas linhas), com 6 painéis (Azir, Xerath, Nasus, Renekton, Sivir, Taliyah).
- **Outros trechos dos refrões:** panoramas em tela cheia e montagem rápida dos campeões, com ondas de choque nas batidas.
- **Bridge:** calma, em tons de areia, com Taliyah.
- **Efeitos e tipografia:** efeitos e tipografia iguais aos do Não Me Definem.
- **Cartões:** abertura do ATLAS SONORO (0,9 s) e título "SHURIMA — O Império Não Morreu" (6 s e 243 s), com a assinatura "ATLAS SONORO — Histórias que merecem ser ouvidas.".

## Reprodução
`python3 project/tempos.py project/work` e depois `./project/render_all.sh`. Precisa de Python 3 com `numpy` e `pillow`, de `ffmpeg`, e de `project/work/palavras.json`, que vem de `project/transcrever.py` (faster-whisper).

## Observações
- Não houve commits, pushes nem instalações.
- O projeto anterior, com a música e a letra antigas, continua intacto em `/home/user/clipes-atlas-sonoro/shurima/`.
