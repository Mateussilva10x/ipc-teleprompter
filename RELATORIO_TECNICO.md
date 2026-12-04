# SHURIMA — O Império Não Morreu · Relatório técnico

> Nesta branch o vídeo é a versão de 186 MB (5 Mbps), pensada para download. O master de 775 MB e o projeto completo ficam só no ambiente de produção.

## Arquivos finais (`renders/`)
| Arquivo | Descrição |
|---|---|
| `SHURIMA_-_O_Imperio_Nao_Morreu_-_Atlas_Sonoro_1080p.mp4` | Master: 775 MB, vídeo H.264 High CRF 18 (~21,8 Mbps) |
| `SHURIMA_-_O_Imperio_Nao_Morreu_-_1080p_envio.mp4` | Mesma edição e resolução, recodificada a 5 Mbps (186 MB) para envio e download |
| `SHURIMA_-_letra.srt` | Legenda separada, com os tempos reais da voz (a letra animada já está no vídeo) |
| `tabela_secoes.md` | Seções musicais e seus tempos |
| `verificacao_quadros.png` | 25 quadros extraídos do MP4 final |

## Especificações do vídeo (master)
- **Resolução:** 1920 × 1080, proporção 16:9.
- **Quadros:** 30 fps, 8.413 quadros.
- **Duração:** 280,43 s (4 min 40 s). O áudio original dura 280,44 s.
- **Vídeo:** H.264 High, yuv420p, GOP de 60 quadros, `faststart`.
- **Áudio:** AAC LC, 48 kHz, estéreo, 320 kbps. A música original (MP3) foi só recodificada, sem corte, loop, mudança de velocidade ou outra faixa.
- **Sonoridade:** −14,9 LUFS, igual à do arquivo original.
- **Sincronia:** vídeo e áudio começam em 0,000 s.

## Verificações no arquivo renderizado
- O arquivo decodifica do início ao fim sem erros.
- Nenhum trecho preto: `blackdetect` não encontrou nada, mesmo com a entrada e a saída suaves.
- Nenhuma imagem esticada. Todas são ampliadas na proporção original, e a câmera só recorta.
- 25 quadros amostrados ao longo da música foram conferidos visualmente.
- **Corrigido durante a produção:**
  1. Um cartão de título que se sobrepunha à última frase do hook.
  2. Dissolves que embaralhavam duas artes diferentes.
  3. Um dissolve entre enquadramentos da mesma arte, que duplicava a imagem.
  4. Frases que se sobrepunham na troca de linha.
  5. Cenas do Azir com luz estourada.

## Sincronização com a música
- O áudio foi transcrito com o faster-whisper (modelo medium), que já estava instalado em um ambiente isolado de uma tarefa anterior. Nada foi instalado nesta produção.
- **Letra:** todas as 100 linhas foram casadas com o texto original, e a entrada de cada palavra segue o instante em que ela é cantada.
- **Estrutura:** a introdução instrumental dura 8,8 s e a primeira voz entra em 8,78 s. As seções vão do verso 1 ao hook final, e os tempos estão em `tabela_secoes.md`.
- **Batidas:** os cortes secos e os impactos usam as batidas do grave detectadas no áudio. A grade rítmica não é regular, então cada corte é ajustado à batida mais próxima, dentro de 0,13 s.

## Edição e animação
- **Planos:** 126 planos, com média de 2,2 s. Os cortes de cada verso acompanham as linhas da letra e os personagens citados.
- **Movimento de câmera:** aproximação, afastamento e panorâmicas horizontais e verticais, sempre sem deformar a arte.
- **Refrões:**
  - **Refrão 1:** panoramas e Azir, seguidos de 6 painéis (Azir, Xerath, Nasus, Renekton, Sivir, Taliyah) com divisões de energia.
  - **Refrão 2:** os painéis primeiro, com enquadramento mais fechado, depois cortes individuais.
  - **Refrão final:** montagem rápida dos campeões e depois os 6 painéis com partículas convergindo para o centro.
- **Efeitos:** partículas de areia, brilho no Disco Solar e feixes de luz, com ondas de choque dourada nos impactos fortes.
- **Letra animada:** versos pequenos na parte de baixo, pré-refrões e refrões grandes no centro, com entrada palavra por palavra. As palavras-chave aparecem em dourado.
- **Cartões:** abertura do ATLAS SONORO, título "SHURIMA — O Império Não Morreu" (aos 4,7 s e aos 268 s), com assinatura "ATLAS SONORO — Histórias que merecem ser ouvidas.".
- **Tipografia:** Inter Display, como no Não Me Definem.

## Reprodução
Dentro de `/home/user/clipes-atlas-sonoro/shurima/`:
```bash
python3 project/tempos.py project/work     # alinha a letra aos tempos da voz (precisa de work/palavras.json)
./project/render_all.sh                     # renderiza em 4 blocos paralelos e junta com o áudio
```
Precisa de Python 3 com `numpy` e `pillow`, e de `ffmpeg`. O arquivo `work/palavras.json` vem de `project/transcrever.py`, que usa o faster-whisper.

## Observações
- O HyperFrames não estava instalado nem pôde ser baixado sem autorização. A edição usa os scripts Python próprios, o mesmo fluxo dos clipes anteriores, com FFmpeg.
- Não houve commits, pushes, instalações nem uso de serviços pagos.
