# Projeto Final — Agente de Voz e Texto no Telegram com n8n

Projeto final do curso **Agentes Autônomos (Agentic AI)** da FIAP, desenvolvido por Patrícia Oliveira.

## Objetivo

Criar um agente de IA no **n8n** integrado ao **Telegram**, capaz de receber mensagens de **texto e de voz**, entender o conteúdo, gerar uma resposta com um modelo de linguagem e devolver a resposta no mesmo formato: texto para texto, áudio para áudio.

## Arquitetura do fluxo

1. **Telegram Trigger** — escuta as mensagens que chegam ao bot no Telegram.
2. **Switch (regras)** — separa a mensagem conforme o tipo: texto ou áudio.
3. **Caminho do texto** — a mensagem vai direto para o agente.
4. **Caminho do áudio** — o nó **Get a file** baixa o arquivo de voz e o nó **Transcribe a recording** (OpenAI) transcreve o áudio para texto.
5. **AI Agent** — agente com **OpenAI Chat Model**, que recebe o texto (digitado ou transcrito), interpreta e gera a resposta.
6. **Switch de saída** — decide o formato da resposta.
7. **Send a text message** — envia a resposta em texto pelo Telegram.
8. **Generate audio + Send an audio file** — gera o áudio da resposta (text-to-speech) e envia como mensagem de voz pelo Telegram.

## Tecnologias

- n8n (automação low-code de workflows)
- Telegram Bot API
- OpenAI Chat Model (modelo de linguagem)
- OpenAI Transcribe (áudio para texto)
- OpenAI Generate Audio (texto para áudio)

## Documentação completa

A explicação detalhada de cada etapa do fluxo está em [`fluxo.md`](fluxo.md) e na [documentação do curso no Notion](https://elderly-lake-63e.notion.site/Curso-FIAP-de-Agentes-de-IA-4357e4dfc6f1813d9e5fe4610f3293d3), com as imagens do workflow.

## Segurança

Nenhuma credencial fica neste repositório. O token do bot do Telegram e a chave da OpenAI ficam guardados nas credenciais do n8n, nunca no código ou na documentação.
