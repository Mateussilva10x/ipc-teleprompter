# SE EU PUDESSE VOLTAR — Relatório técnico

> **v2:** rostos sempre enquadrados, um plano calmo por estrofe (zoom lento), sem glitch/eco/tremor, legenda karaokê inferior em todas as seções. A v1 está em `renders/v1/`.


## Arquivos (`renders/`)
| Arquivo | Descrição |
|---|---|
| `SE_EU_PUDESSE_VOLTAR_-_Atlas_Sonoro_1080p.mp4` | Master: 643 MB, H.264 High CRF 18 |
| `SE_EU_PUDESSE_VOLTAR_-_1080p_envio.mp4` | Mesma edição recodificada a 5 Mbps (147 MB), para envio e download |
| `SE_EU_PUDESSE_VOLTAR_-_letra.srt` | Legenda separada, com os tempos reais da voz (a letra animada já está no vídeo) |
| `verificacao_quadros.png` | 33 quadros extraídos do MP4 final |

## Especificações (master)
- **Resolução:** 1920 × 1080, 16:9, 30 fps, 6.625 quadros.
- **Duração:** 220,83 s (3 min 41 s), igual à da música (220,824 s).
- **Vídeo:** H.264 High, yuv420p, `faststart`.
- **Áudio:** AAC LC, 48 kHz, estéreo, 320 kbps. A música (`SE_EU_PUDESSE_VOLTAR_Remastered.mp3`) foi só recodificada, sem corte, loop ou alteração de velocidade. Sonoridade de −15,9 LUFS, contra −15,8 LUFS do original.
- **Sincronia:** vídeo e áudio começam em 0,000 s.

## Verificações no arquivo renderizado
- Decodifica do início ao fim sem erros.
- `blackdetect` não encontrou trechos pretos.
- Nenhuma imagem esticada.
- 33 quadros amostrados ao longo da música foram conferidos.

## Sincronização
- O áudio foi transcrito com o faster-whisper (modelo medium), já instalado em ambiente isolado. Nada foi instalado nesta produção.
- Todas as 80 linhas da letra foram casadas com o texto enviado, e cada palavra entra no instante em que é cantada.
- A introdução instrumental dura 11 s, e a primeira voz entra aos 11,2 s.
- O refrão é cantado uma vez em cada repetição, como na letra enviada.
- Os trechos com nota longa ("Se eu pudesse escolher…" e "Eu vou fazer acontecer!") mantêm a palavra segurada na tela pelo tempo em que ela é sustentada.

## Estrutura e personagens
| Trecho | Tempo | Personagem / visual |
|---|---|---|
| Introdução | 0:00 – 0:11 | Vislumbres dos 5 personagens e título |
| Verso 1 | 0:11 – 0:41 | **Ekko** |
| Pré-refrão | 0:41 – 0:50 | Os 5 rostos em cortes cada vez mais rápidos |
| Refrão 1 | 0:50 – 1:10 | 5 painéis verticais |
| Verso 2 | 1:10 – 1:26 | **Riven** |
| Verso 2 | 1:26 – 1:45 | **Vi** |
| Refrão 2 | 1:45 – 2:05 | Painéis e cortes individuais em tela cheia |
| Verso 3 | 2:05 – 2:21 | **Lucian** |
| Verso 3 | 2:21 – 2:41 | **Jinx** (cortes mais rápidos) |
| Bridge | 2:41 – 2:53 | Rostos em tom contemplativo, que se acende no final |
| Refrão final | 2:53 – 3:13 | 5 painéis convergindo para o centro |
| Hook final | 3:13 – 3:31 | Relógio do Ekko, rostos e painéis |
| Título final | 3:31 – 3:41 | "SE EU PUDESSE VOLTAR" e a assinatura do ATLAS SONORO |

## Edição e efeitos
- **Ekko:** brilho ciano e verde, eco temporal que aparece nas batidas e efeito de "rebobinar".
- **Riven:** vento azul e plumas brancas.
- **Vi:** faíscas e brilho azul nas manoplas.
- **Lucian:** névoa roxa, feixes de luz saindo do livro e brasas.
- **Jinx:** fumaça roxa, brasas e lampiões que tremulam.
- **Batidas:** ondas de choque e socos de zoom seguem as batidas reais do grave, com tipografia e cartões iguais aos do Não Me Definem.

## Limites das imagens
- As artes da **Riven (731×419)** e da **Jinx (721×425)** são pequenas e ficam mais suaves nos enquadramentos fechados. Por isso o zoom delas é limitado.
- Na arte do **Ekko** foram cortadas as molduras pretas e a assinatura do artista, e na da **Riven**, a assinatura; só nas cópias usadas pelo vídeo. Os arquivos em `assets/` não foram alterados.
- Foram só 5 artes para 3:41 de clipe, então cada uma aparece em vários enquadramentos.

## Reprodução
`python3 project/tempos.py project/work` e depois `./project/render_all.sh`. Precisa de Python 3 com `numpy` e `pillow`, de `ffmpeg` e do arquivo `project/work/palavras.json`, gerado por `project/transcrever.py` (faster-whisper).
