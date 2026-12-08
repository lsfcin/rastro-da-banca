# rastro-da-banca
> Exemplo dos artefatos tec, flx e exp de AI4Good: faster-whisper adaptado a pedidos de feira, fluxograma e pilotos.
> goal: none
> spec: none

Repositório didático público ([3-tecnologia-base.md](../../academy/teaching/classes/ai4good/artefatos/3-tecnologia-base.md); folhas `artefatos/{tec,flx,exp}/excelente.md`).
A história dos commits é o conteúdo (exemplo oficial → alteração mínima → `arquitetura.md` → `experimentos.md` e pilotos). Nunca reescreva o histórico; veja [README.md](README.md).

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`resultados/`](resultados/CONTEXT.md) | As tabelas que os pilotos imprimem (e1.md, e2.md), cada pedido de cada condição (e1-pedidos.tsv, e2-pedidos.tsv) e as respostas guardadas do DeepSeek (respostas.tsv), que deixam os dois rodarem de novo sem a API. |

| File | API | Description |
|------|-----|-------------|
| `README.md` | — | rastro da banca |
| `arquitetura.md` | — | rastro da banca · fluxograma e arquitetura |
| `avaliar.py` | `wer`, `itens_do_pedido`, `julgar`, `avaliar` | o experimento 1 (bancada técnica): roda cada condição sobre os áudios do piloto e mede pedido exato, erro sinalizado ("?") e erro silencioso, acerto por item, WER e tempo, com intervalo de 95% por bootstrap. |
| `dados.py` | `ler_banca`, `ler_itens`, `ler_gabarito` | lê a lista da banca e o gabarito dos pedidos, as duas tabelas que os experimentos usam. |
| `experimentos.md` | — | rastro da banca · desenho dos experimentos |
| `gerar_audios.py` | `voz_do_pedido`, `gerar` | os áudios do piloto: cada fala do gabarito em voz sintética (Piper, 4 vozes pt_BR), com o burburinho de outras falas por baixo, em três níveis de ruído; saem em .ogg (opus), como o WhatsApp manda. |
| `medir_no_celular.py` | `medir` | a medida que o tec e o flx deixaram em aberto: o whisper rodando no celular, pelo whisper.cpp, sobre os 30 áudios do E1 a 10 dB, com as mesmas regras e o mesmo julgamento do avaliar.py; mede pedido exato, erro sem aviso, tempo / áudio… |
| `nuvem.py` | `instrucoes`, `responder` | um modelo de linguagem na nuvem (DeepSeek V4.1 Flash, pelo OpenRouter) respondendo num formato json fixo: a persona do E2 e o pipeline alternativo do E1. cada resposta fica guardada, e a rodada seguinte não chama a rede. |
| `regras.py` | `normalizar`, `hora_de_buscar`, `nos_nomes_da_banca`, `extrair_pedido` | os passos 4 a 6 do fluxograma, sem IA: acha cada produto na lista da banca (fora dela vira "?"), a quantidade e a unidade por uma tabela de palavras, e a hora de buscar por uma tabela de expressões. |
| `requirements.txt` | — | a única dependência do exemplo, na versão em que ele foi rodado. |
| `simular_feirante.py` | `condicao_a`, `condicao_b`, `simular` | o piloto simulado do experimento 2: uma persona de IA (DeepSeek V4.1 Flash, pelo OpenRouter) faz o papel da dona Cida nas duas condições, A (ouve e anota, como hoje) e B (confere a tela do app no passo 7 e só ouve se quiser), em 4 execuções… |
| `transcrever.py` | `carregar_modelo`, `extrair_pedido`, `transcrever` | o exemplo oficial do faster-whisper (README do projeto, seção "Usage", licença MIT), com a entrada e a saída trocadas para a feira: entra o áudio de um pedido mandado à banca, sai o pedido (produto, quantidade, hora de buscar), tirado da… |
<!-- routing:end -->
