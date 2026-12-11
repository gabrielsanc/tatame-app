# Tatame da Academia

Videoteca de jiu-jitsu para os alunos da academia. As técnicas ficam em vídeo, organizadas por posição e por faixa/grau.

**Site:** https://gabrielsanc.github.io/tatame-app/

## O que o app faz

- **10 posições:** em pé, guarda fechada, guarda aberta, meia-guarda, cem quilos, joelho na barriga, montada, costas, tartaruga e fundamentos. As posições que pontuam mostram a pontuação da IBJJF.
- **Filtro por faixa:** branca, azul, roxa, marrom e preta. Ao tocar em uma faixa, abrem os graus dela. Segue o sistema de graduação da IBJJF: branca, azul, roxa e marrom com até 4 graus (todas as faixas têm também a opção "Teste"), e preta com até 6 graus. Cada faixa mostra a idade mínima e o tempo mínimo da IBJJF.
- **Busca** pelo nome da técnica.
- **Vídeos do YouTube** (não listados) tocam dentro do app, então o aluno não precisa receber link nenhum.
- **Instalável:** no Android, abra o site no Chrome, toque no menu ⋮ e escolha "Adicionar à tela inicial".

## Como adicionar um vídeo

1. Suba o vídeo no YouTube com a visibilidade **Não listado**.
2. Aqui no GitHub, abra o arquivo `videos.json` e clique no lápis (Editar).
3. Adicione um bloco dentro de `"videos": [ ... ]`, separando os blocos por vírgula:

```json
{
  "academia": "Nossa Academia",
  "videos": [
    {
      "titulo": "Armlock da guarda fechada",
      "posicao": "guarda-fechada",
      "faixa": "branca-1",
      "tipo": "Finalização",
      "descricao": "Controle a manga, gire o quadril e aperte os joelhos.",
      "youtube": "https://youtu.be/CODIGO_DO_VIDEO"
    }
  ]
}
```

4. Clique em **Commit changes**. Em cerca de 1 minuto, o vídeo aparece no site.

### Valores aceitos

| Campo | Valores |
|---|---|
| `posicao` | `em-pe`, `guarda-fechada`, `guarda-aberta`, `meia-guarda`, `cem-quilos`, `joelho-barriga`, `montada`, `costas`, `tartaruga`, `fundamentos` |
| `faixa` | `branca`, `azul`, `roxa`, `marrom`, `preta` (faixa lisa); com grau: `branca-1` … `branca-4`, `azul-1` … `azul-4`, `roxa-1` … `roxa-4`, `marrom-1` … `marrom-4`, `preta-1` … `preta-6`; teste de cada faixa: `branca-teste`, `azul-teste`, `roxa-teste`, `marrom-teste`, `preta-teste` |
| `tipo` | `Finalização`, `Raspagem`, `Passagem de guarda`, `Saída / defesa`, `Transição`, `Queda`, `Pegada / controle`, `Drill` |
| `youtube` | o link do vídeo (youtu.be, youtube.com/watch ou shorts) |
| `descricao` | opcional |

Para mudar o nome da academia, altere `"academia"` no mesmo arquivo.

## Arquivos

- `index.html`: o app (HTML, CSS e JavaScript em um arquivo só).
- `videos.json`: a lista de vídeos.
- `manifest.webmanifest` e `icon.svg`: permitem instalar o site como app no celular.
- `artifact/tatame-claude.html`: a versão que roda no claude.ai, com envio de vídeos pelo próprio app.

## Observação

Vídeos "não listados" não aparecem em buscas do YouTube, mas quem tiver o link consegue assistir e repassar.
