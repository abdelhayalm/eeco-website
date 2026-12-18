# Histórico de alterações

Datas em `America/Sao_Paulo` (UTC−03:00). Os números abaixo são versões do Sites; os commits GitHub têm sequência independente.

## Revisão de design — 18/12/2026 (branch `eeco-review-fixes`, ainda não publicada no Sites)

- Textos: títulos de duas frases-slogan trocados por frases diretas; removida a linha "Innovative Solutions for Eco Based Businesses" (agora fatos: Egito, Brasil e os quatro projetos); menos eyebrows. EN/PT/AR.
- Hero: o sol da eeco abre uma vez ao aparecer, no lugar do átomo com elétrons em loop.
- "What we do": fotos de trabalho real (oficina no Acre, Regenera Brasília, Recycla) no lugar das formas abstratas.
- Fundos escuros unificados em `--ink`; texto secundário mais escuro e legível; nenhum texto abaixo de 12px.
- Removidos a seta ↗ decorativa e o `backdrop-filter`; lagarta, casulo e borboleta fazem o movimento duas vezes ao entrar na tela, não sem parar.
- Celular: botões EN / PT / ع no cabeçalho no lugar do select nativo.
- Desempenho: `build.py` grava imagens e fontes acima de 6 KB em `assets/site/` em vez de base64; `index.html` caiu de 1,38 MB para cerca de 200 KB. Fontes Quicksand com preload.
- `scripts/verify_release.py` continua comparando com o manifesto v28 e por isso acusa divergência; o manifesto desta revisão está em `docs/releases/review-2026-12-18-sha256.txt`.

## Versão 28 — 13/11/2026, 09:01:00

- Removidos os controles “Impressão e personalização” e “Arte” do formulário e os campos correspondentes no pedido WhatsApp.
- Incluída uma nota antes do botão para discutir impressão, personalização e arte na reunião, em EN/PT/AR e no fallback HTML.
- Substituído o vídeo pelo arquivo final e adicionada a capa fornecida por Hapi.
- Novos nomes de mídia evitam reutilizar o arquivo antigo pelo cache.
- Preservados os controles do vídeo, diálogos, Carmen e Recycla.
- Implantação `succeeded`; origem Sites `e7e2a779d4d292e3df2a4f2c77a8a63b6926782d`.

## Versão 27 — 13/11/2026, 07:55:17

- Lockup original eeco materiais e diálogo com vídeo/formulário lado a lado; empilhados em telas estreitas.
- Solicitação de reprodução com som, controles nativos, alternativa de reprodução, pausa ao ocultar e reinício ao fechar.
- Implantação `succeeded`; origem Sites `8bda317d6b14e08360935e5fe4d07b6357eeb24c`.
- GitHub anterior à sincronização: [`56bc3a8`](https://github.com/abdelhayalm/eeco-website/commit/56bc3a8eaf826f23fa3bdf6eb569dee1cc35a59e), 13/11/2026 às 07:57:02.

## Histórico anterior preservado no GitHub

| Data e hora local | Commit | Alteração |
| --- | --- | --- |
| 12/11/2026 23:04:28 | `2b83320` | Recycla Android assinado 0.5.0, PT/EN |
| 12/11/2026 22:55:03 | `86610a5` | Convite de contato centralizado e textos mais curtos |
| 12/11/2026 22:40:31 | `d7a23ad` | Diálogos de serviços simplificados |
| 12/11/2026 22:28:14 | `7f69a99` | Movimento contínuo de lagarta, casulo e borboleta |
| 12/11/2026 18:16:30 | `4f018d2` | Entradas suaves e movimento interativo leve |
| 12/11/2026 13:46:48 | `dc38c26` | Galeria Carmen multilíngue |
| 12/11/2026 12:52:09 | `b65b207` | Vitrine Recycla e página Android |

Detalhes em `git log`. Não se presume correspondência numérica entre commits antigos e versões do Sites.

## Atualização documental — 13/11/2026

Sincronização GitHub com a v28; documentação principal em português; ficha de origem/implantação; procedimentos de atualização e recuperação; manifesto SHA-256 e verificador. Não cria uma nova versão visual nem altera a audiência.
