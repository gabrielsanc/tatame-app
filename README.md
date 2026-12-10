# Tatame da Academia

Videoteca de jiu-jitsu para os alunos da academia. As técnicas ficam em vídeo, organizadas por posição e por faixa/grau.

## O que o app faz

- **10 posições:** em pé, guarda fechada, guarda aberta, meia-guarda, cem quilos, joelho na barriga, montada, costas, tartaruga e fundamentos. As posições que pontuam mostram a pontuação da IBJJF.
- **Filtro por faixa:** branca, azul, roxa, marrom e preta. Ao tocar em uma faixa, abrem os graus dela (lisa, 1º, 2º e 3º grau).
- **Busca** pelo nome da técnica.
- **Modo instrutor:** quem pode editar o app envia vídeos (MP4/WebM, até 32 MB), escolhendo posição, tipo, faixa e detalhes. Também pode remover vídeos e mudar o nome da academia.
- **Alunos** só assistem.

## Onde ele roda hoje

O app está publicado como artifact no claude.ai. O envio e o armazenamento dos vídeos usam recursos do próprio claude.ai:

- `assets`: guarda os arquivos de vídeo.
- `artifact`: o app salva a lista de vídeos dentro da própria página.

Por isso, se você abrir o `index.html` fora do claude.ai (localmente ou no GitHub Pages), a interface funciona normalmente, mas o botão de enviar vídeos não aparece e não há vídeos para assistir.

## Próximos passos possíveis

Para rodar como site independente, troque o armazenamento por uma destas opções:

- vídeos no YouTube como "não listado", exibidos dentro do app;
- arquivos no Cloudflare R2.

## Estrutura

- `index.html`: o app inteiro (HTML, CSS e JavaScript em um arquivo só, sem dependências).
- A lista de vídeos fica no bloco `<script id="data" type="application/json">`.
