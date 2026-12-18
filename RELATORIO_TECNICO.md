# DEMACIA: O PESO DA JUSTIÇA — relatório técnico

- **Vídeo:** 1920x1080, 30 fps, 7357 quadros, 245,23 s, H.264 (CRF 18). Áudio original em AAC 320 kbps, sem cortes nem mudança de velocidade.
- **Verificação:** decodificação completa sem erro, nenhum quadro preto (blackdetect), volume −15,6 LUFS (igual ao MP3 original), 25 quadros conferidos visualmente.
- **Sincronia:** tempos de cada palavra com faster-whisper (medium) alinhados à letra enviada (76 de 76 linhas). Entrada da voz (22,5 s) e fins do refrão final e do hook conferidos no espectrograma.
- **Roteiro:** introdução orquestral com a cidade, o título e os rostos. Verso 1 na cidade de Demacia. Cada verso seguinte fica no seu personagem (Garen, Jarvan IV, Lux, Sylas, Kayle e Morgana), com o rosto enquadrado e zoom lento. Refrões e hook em seis painéis verticais com a letra grande, palavra por palavra. O final repete o título com a assinatura ATLAS SONORO.
- **Legenda:** karaokê na parte de baixo nos versos e letra grande centralizada nos refrões e no hook.
- **Limitações:** as artes têm de 1215 a 1280 px de largura, então os closes ficam um pouco suaves. Kayle e Morgana vêm da mesma arte. O vídeo não foi assistido com som.
- **Arquivos:** originais em `assets/` (não alterados), scripts em `project/`, saídas em `renders/`.

## Versão 4K (artes ampliadas por IA)
- **Artes:** as 6 imagens foram ampliadas 4x com Real-ESRGAN (modelo RealESRGAN_x4plus, via spandrel e PyTorch CPU, instalados com autorização num ambiente isolado). Os arquivos estão em `assets/images_hq/`, e os originais em `assets/images/` continuam intactos.
- **Renderização:** 4K nativo (3840x2160), com o motor em escala 2x (`TP_4K=1 TP_HQ=1 project/render_all_4k.sh`). Layout, tempos e efeitos são os mesmos da versão 1080p.
- **Arquivo:** `renders/DEMACIA_-_O_Peso_da_Justica_-_Atlas_Sonoro_4K.mp4`, 2,45 GB, 7357 quadros, 245,23 s, H.264 CRF 18 e áudio AAC 320 kbps.
- **Verificação:** decodificação completa sem erro, nenhum quadro preto, volume −15,6 LUFS (igual ao original). A comparação está em `renders/comparacao_1080p_x_4K.png`.
