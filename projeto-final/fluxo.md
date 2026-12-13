# Explicação do fluxo — Agente de Voz e Texto no Telegram (n8n)

## Visão geral

O workflow transforma um bot do Telegram em um agente conversacional multimodal: ele aceita texto e voz, processa com IA e responde no mesmo canal e formato da entrada. É a aplicação prática dos conceitos do curso: agente com modelo de linguagem, ferramentas, memória e orquestração de fluxo — aqui montados de forma visual e low-code no n8n.

## Etapa por etapa

### 1. Telegram Trigger
Nó de gatilho que fica escutando o bot. A cada mensagem nova (texto ou voz), o workflow é disparado com os dados da mensagem: remetente, chat, conteúdo e, no caso de voz, o identificador do arquivo de áudio.

### 2. Switch de entrada (texto ou áudio)
Nó de decisão por regras. Ele verifica o tipo da mensagem:
- Se for **texto**, segue pelo caminho direto.
- Se for **áudio**, segue pelo caminho de transcrição.

Essa separação é o coração do fluxo multimodal: cada formato recebe o tratamento adequado antes de chegar ao agente.

### 3. Get a file + Transcribe a recording
No caminho do áudio, primeiro o nó **Get a file** baixa o arquivo de voz do Telegram. Depois, o nó **Transcribe a recording** da OpenAI converte a fala em texto. A partir daí, a mensagem de voz vira texto e entra no agente igual a uma mensagem digitada.

### 4. AI Agent com OpenAI Chat Model
O agente recebe o texto final, interpreta a intenção e gera a resposta usando o modelo de chat da OpenAI conectado ao nó. É aqui que mora a "inteligência" do projeto: instruções do agente, contexto da conversa e geração da resposta.

### 5. Switch de saída (responder em texto ou áudio)
Depois da resposta gerada, um segundo Switch decide o formato de devolução, espelhando o formato de entrada:
- Entrou texto → responde texto.
- Entrou áudio → responde áudio.

### 6. Send a text message
Envia a resposta escrita de volta para o mesmo chat do Telegram.

### 7. Generate audio + Send an audio file
No caminho do áudio, o nó **Generate audio** da OpenAI transforma a resposta escrita em fala (text-to-speech) e o nó **Send an audio file** envia esse áudio como mensagem de voz no Telegram, fechando o ciclo voz → texto → IA → voz.

## Conceitos do curso aplicados

- **Agente com LLM** (Aulas 1 e 5): modelo configurado com instruções, gerando respostas.
- **Orquestração de fluxo** (Aula 2): caminho com decisões e ramificações, como um grafo de estados.
- **Ferramentas** (Aulas 3 e 5): transcrição e geração de áudio como capacidades externas do agente.
- **Delegação entre etapas** (Aula 4): cada nó com uma responsabilidade única, colaborando no fluxo.
- **Automação low-code com n8n** (Projeto final): integração de serviços reais — Telegram e OpenAI — sem escrever um backend inteiro.

## Segurança

- Token do bot e chave da OpenAI ficam nas **credenciais do n8n**, fora do workflow exportado e fora deste repositório.
- Nenhum dado sensível é gravado na documentação.
- O bot responde apenas no chat de quem enviou a mensagem.

## Possíveis evoluções

- Adicionar memória de conversa ao agente para manter contexto entre mensagens.
- Conectar ferramentas (busca, planilhas, agenda) ao AI Agent.
- Tratamento de erros e mensagens de fallback quando a transcrição falhar.
