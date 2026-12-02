# Análise do projeto base (FIAP X)

Fonte: `~/Downloads/projeto-fiapx` (link do Google Drive citado no enunciado). API única em
Go 1.21 + Gin, com Dockerfile.

## O que ele faz

| Rota | Comportamento |
|---|---|
| `GET /` | Página HTML com formulário de upload |
| `POST /upload` | Recebe o vídeo (multipart, campo `video`), salva em `uploads/`, processa **no mesmo request** e responde com o resultado |
| `GET /download/:filename` | Devolve o zip de `outputs/` |
| `GET /api/status` | Lista todos os zips em `outputs/` |

Processamento: `ffmpeg -i <video> -vf fps=1 -y temp/<ts>/frame_%04d.png`, zip Deflate em
`outputs/frames_<timestamp>.zip`. Formatos aceitos pela extensão: mp4, avi, mov, mkv, wmv, flv,
webm (a mensagem de erro cita só os quatro primeiros).

## Comportamento mantido no FrameFrog

- 1 frame por segundo, PNG, entregue num `.zip`.
- Vídeo original removido após processar com sucesso.

## Problemas que o FrameFrog corrige

| Problema no base | Correção no FrameFrog |
|---|---|
| Processamento síncrono no request (timeout, um vídeo trava o servidor) | Fila SNS/SQS + workers escaláveis |
| Sem autenticação | Keycloak + Lambda authorizer + validação nos serviços |
| `/api/status` lista os arquivos de todos | Listagem filtrada pelo dono |
| `/download/:filename` sem checagem de dono e sujeito a path traversal | Download por ID, só do dono, por URL pré-assinada |
| CORS `*` | CORS restrito a `app.framefrog.com.br` |
| Erro do FFmpeg devolvido inteiro ao cliente | Mensagem genérica ao usuário; detalhe só nos logs |
| Validação só pela extensão | Validação pelo conteúdo com `ffprobe` |
| Arquivos no disco local do container | S3 com criptografia e lifecycle |
| Nome do zip por timestamp (colisão entre requests simultâneos) | Chave determinística por ID do vídeo |
| Dockerfile com `go run`, root, sem multi-stage | Imagens multi-stage, usuário não-root, scan e assinatura |
| Sem testes, CI/CD, observabilidade | Ver `DECISOES-IDEACAO.md` §9–§12 |
