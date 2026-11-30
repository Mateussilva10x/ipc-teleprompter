# O REI DO ESGOTO (Rexpeita o Rato) — ATLAS SONORO · Relatório do clipe

## Entregáveis (`saida/`)
| Arquivo | Conteúdo |
|---|---|
| `O_REI_DO_ESGOTO_-_Atlas_Sonoro_1080p_master.mp4` | Master: 1920×1080, 30 fps, H.264 High (CRF 18), AAC 320 kbps / 48 kHz |
| `O_REI_DO_ESGOTO_-_Atlas_Sonoro_1080p.mp4` | Versão menor para download/envio, mesma resolução |
| `O_REI_DO_ESGOTO_-_letra.srt` | Legenda separada (83 linhas) |
| `tabela_secoes.md` | Tempos das seções e de cada linha, com o visual de cada trecho |

Projeto em `projeto/`:
- `render.py` contém as cenas deste clipe.
- `motor_base.py` reúne partículas, névoa, tipografia e batidas, reaproveitados do clipe NÃO ME DEFINEM.
- `tempos.py` gera a letra sincronizada.
- `render_all.sh` faz a renderização paralela.

## Arquivos utilizados
- **Áudio:** `Rexpeita_o_Rato_-_V6.mp3`, copiado para `fonte/musica.mp3`. Tem 195,984 s, MP3 48 kHz estéreo, e foi usado inteiro, sem cortes nem mudança de velocidade.
- **Imagem:** a splash art do Twitch enviada (1215×717), copiada para `fonte/twitch.webp`. É a única imagem do clipe; nenhuma outra arte ou personagem foi adicionado.
- **Letra:** a enviada na mensagem, usada sem alterações. As indicações entre colchetes ([Intro], [Chorus] etc.) não aparecem na tela.

## Estrutura (extraída do áudio)
- **Andamento:** cerca de 142 BPM, com batida de ≈0,423 s.
- **Seções:** fronteiras encontradas pela matriz de auto-similaridade, pelas quedas da bateria e pelo início e fim da voz nos espectrogramas.

A tabela completa está em `tabela_secoes.md`.

## Decisões de edição
- **Uma única arte:** a variedade vem de uma câmera virtual percorrendo regiões diferentes da splash:
  - o sorriso;
  - o olho com tapa-olho;
  - a moeda lançada pelo polegar;
  - a pilha de ouro;
  - a mão com anéis;
  - a besta;
  - as sombras de ratos ao fundo;
  - a grade de luz do bueiro.

  Nos refrões, a mesma arte aparece em 4 ou 5 painéis com recortes diferentes, separados por divisões de energia verdes ou douradas.
- **Atmosfera de esgoto:**
  - névoa tóxica verde;
  - gotas pingando;
  - bolhas subindo;
  - feixes de luz descendo do bueiro;
  - olho vermelho brilhando;
  - moedas de ouro caindo e girando.
- **Batida:** socos de zoom, tremor, estrobos e ondas de choque seguem as batidas reais do grave.
- **Ponte (homenagem):** a ponte muda de tom para sépia dourado nostálgico, com vazamentos de luz, grão de filme e câmera lenta. A cor volta em "Todo mundo sabe o que tem que gritar!".
- **Preparação e gritos da torcida:**
  - **Preparação:** o zoom cresce até o sorriso, com luzes de torcida e estrobos que aumentam. A imagem escurece no corte da batida antes do grito.
  - **Gritos:** "REXPEITA O RATO!" aparece gigante na tela, com um corte para um detalhe diferente a cada grito e chuva de moedas.
- **Final:** o sussurro aparece no bueiro escuro, seguido do título "O REI DO ESGOTO", de "REXPEITA O RATO" e da assinatura "ATLAS SONORO — Histórias que merecem ser ouvidas.".
- **Tipografia:** a mesma família do clipe anterior (Inter Display). As palavras-chave aparecem em verde nos versos, em dourado na torcida e no refrão final, e em âmbar na ponte.

## Sincronização da letra (versão corrigida)
Na primeira versão as frases foram distribuídas pela estrutura estimada no espectrograma, e várias apareciam antes da voz. A estimativa tinha tomado o trecho instrumental de 13 a 20 s como parte do verso 1, o que adiantou as seções seguintes.

Na versão atual a sincronização foi refeita assim:
1. O áudio foi transcrito com o faster-whisper (modelo medium), que dá o tempo de cada palavra cantada. Foi instalado com autorização, num ambiente isolado.
2. O início de cada frase passou a ser o tempo da primeira palavra cantada. Os trechos ambíguos foram conferidos no espectrograma: a risada inicial, os gritos da torcida e o encerramento.
3. Cada frase só aparece quando a voz começa e sai antes da frase seguinte.

Os tempos estão em `INICIOS`, no arquivo `projeto/tempos.py`. Para ajustar uma linha, altere o valor, rode `python3 projeto/tempos.py trabalho` e depois `projeto/render_all.sh`.
