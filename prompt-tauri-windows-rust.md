# Nota de Voz — versão Windows 11 (Tauri + Rust)

## Contexto
Recriar em Tauri 2.x + Rust um app existente em Flutter (Android) chamado "Nota
de Voz": grava a voz do usuário, envia o áudio para a API do Gemini (Google AI
Studio) e recebe de volta um texto estruturado, editável, pronto para copiar.
Uso pessoal, sem backend — cada usuário usa a própria chave de API do Gemini,
guardada só localmente.

## Stack técnica
- **Tauri 2.x** (Rust no backend, WebView2 no Windows)
- **Frontend**: HTML/CSS/TypeScript puro (sem framework — manter a lógica de
  negócio o máximo possível do lado Rust, já que o objetivo é praticar Rust;
  o frontend só deve orquestrar UI e chamar `invoke()`)
- **Captura de áudio**: crate `cpal` (dispositivo de entrada padrão) + `hound`
  para gravar em **WAV** (não precisa replicar o `.m4a`/AAC do Android — WAV é
  aceito pela API do Gemini via `mime_type: audio/wav` e é muito mais simples
  de codificar em Rust puro, sem depender de codec externo)
- **Chamada à API do Gemini**: `reqwest` + `serde`/`serde_json` fazendo REST
  direto (não existe SDK oficial Rust do `google_generative_ai`) contra
  `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`,
  enviando o áudio em `inline_data` (base64) + prompt de texto, autenticado via
  header `x-goog-api-key`
- **Armazenamento seguro da API key**: crate `keyring` (usa o Windows
  Credential Manager — equivalente ao `flutter_secure_storage`)
- **Histórico de notas + configurações não sensíveis**: `rusqlite` (SQLite
  local) ou, se preferir algo mais simples, `serde_json` num arquivo em
  `app_data_dir()` — qualquer uma resolve, mas mantenha a chave de API sempre
  separada disso (só no `keyring`)
- **Clipboard**: plugin oficial `tauri-plugin-clipboard-manager`
- **Eventos em tempo real** (nível de amplitude durante a gravação, para a
  waveform): usar `app_handle.emit("amplitude", valor)` do lado Rust, e o
  frontend escuta com `listen("amplitude", ...)` — substitui o
  `Stream<Amplitude>` do pacote `record` do Flutter

## Estrutura de projeto sugerida (lado Rust, em `src-tauri/src/`)
```
main.rs
commands/         # comandos #[tauri::command] expostos ao frontend
  recording.rs     # start_recording, stop_recording
  transcription.rs # transcribe_and_structure, reprocess
  notes.rs          # list_notes, delete_note
  settings.rs        # get/set model, get/set output format, api key status
audio/
  recorder.rs       # encapsula cpal + hound, expõe amplitude via evento
gemini/
  client.rs          # monta a chamada REST, trata erros
  prompts.rs          # os 4 prompts de estruturação (ver abaixo)
storage/
  api_key.rs          # wrapper do keyring
  notes_repo.rs        # rusqlite/json — histórico
  settings_repo.rs      # modelo e formato preferidos
models.rs              # Note, GeminiModel, OutputFormat, erros
```

## Telas e fluxos (replicar exatamente)

### 1. Tela principal — Gravação (raiz do app)
- Botão circular de gravar/parar, waveform simples com nível de amplitude
  (atualiza a cada ~120ms), cronômetro (mm:ss)
- Seletor de **formato de saída** visível só quando não está gravando (some
  durante a gravação)
- Ícones no topo: histórico e configurações (abrem como "página"/modal; ao
  fechar, volta pra cá)
- Indicador de status (bolinha vermelha pulsando "REC" quando gravando)
- Ao parar de gravar → navega para a tela de Resultado com o caminho do áudio
  e a duração gravada

### 2. Tela de Resultado
- Estados: `loading` (chamando a API), `error` (mensagem amigável + botão
  "Tentar novamente"), `ready` (texto editável)
- Card de texto **editável** em campo de texto multi-linha
- Ações primárias: **Copiar** (clipboard) e **Compartilhar**
  - *Nota de adaptação*: Windows não tem "share sheet" nativo equivalente ao
    Android. Substituir por: salvar como `.txt` (diálogo "Salvar como") e/ou
    abrir no app de e-mail padrão via `mailto:`. Decidir e documentar essa
    troca no README do novo projeto.
- Ações secundárias: **Reprocessar** (reenvia o mesmo áudio já gravado, sem
  regravar — mostra spinner "Reprocessando…") e **Nova gravação** (volta pra
  tela principal)
- Ao chegar nesta tela com sucesso, salva a nota automaticamente no histórico
- Metadado exibido: `dd/mm · mm:ss` (data + duração da gravação)

### 3. Histórico
- Lista de cards colapsados: título, prévia (primeira linha útil, pulando
  cabeçalhos tipo "Resumo", "Pontos principais" etc.), data/hora (`dd/mm ·
  hh:mm`)
- Toque expande revelando o texto completo, com botões **Copiar** e
  **Excluir**
- Estado vazio com mensagem orientativa
- Ordenado por mais recente primeiro

### 4. Configurações
- Indicador de status da chave (configurada / não configurada, com cor)
- Campo de API key com máscara de senha + botão mostrar/ocultar
- Texto explicando que a chave fica só no dispositivo (local Windows,
  Credential Manager), com link textual para `aistudio.google.com/apikey`
- Seletor de **modelo Gemini**:
  - `gemini-2.5-flash` — "Gemini 2.5 Flash — rápido, recomendado" (padrão)
  - `gemini-2.5-pro` — "Gemini 2.5 Pro — mais preciso, limite diário menor"
  - `gemini-2.5-flash-lite` — "Gemini 2.5 Flash-Lite — mais econômico"
- Seletor de **formato de saída**:
  - Tópicos (padrão)
  - Texto corrido
  - Ata de reunião
  - Transcrição corrigida
- Aviso: "No nível gratuito do Google AI Studio, os áudios e textos
  processados podem ser usados pelo Google para melhorar os modelos."
- Botão Salvar

## Modelo de dados (`Note`)
```rust
struct Note {
    id: String,           // uuid
    title: String,
    structured_text: String,
    timestamp: DateTime<Utc>,
}
```

## Prompts de estruturação (usar exatamente estes textos, adaptando só o
necessário para Rust `format!`)

**Instrução base de transcrição** (prefixo comum a Tópicos/Texto corrido/Ata):
```
Transcreva fielmente a fala em português do Brasil contida no áudio a seguir.
Não inclua a transcrição literal na resposta, apenas o conteúdo já organizado
conforme pedido abaixo.
```

**Tópicos:**
```
Organize o conteúdo transcrito em tópicos claros, usando exatamente esta
estrutura de resposta (sem comentários extras, sem markdown de código):

Resumo
Um parágrafo curto resumindo o assunto.

Pontos principais
- Primeiro ponto
- Segundo ponto
- (quantos forem necessários)

Próxima ação
Descreva a ação, tarefa ou pendência mencionada. Se nenhuma ação foi
mencionada, escreva "Nenhuma ação identificada."
```

**Texto corrido:**
```
Reescreva o conteúdo como um texto corrido, natural e bem pontuado, sem
tópicos, marcadores ou títulos, mantendo o sentido original da fala.
```

**Ata de reunião:**
```
Organize o conteúdo no formato de uma ata de reunião, usando as seções abaixo
(omita qualquer seção sem conteúdo correspondente):

Contexto
Participantes ou assunto da reunião, se mencionados.

Discussão
Principais pontos discutidos.

Decisões
Decisões tomadas.

Próximos passos
Ações e responsáveis, se mencionados.
```

**Transcrição corrigida** (prompt completo, sem o prefixo comum):
```
Transcreva fielmente a fala em português do Brasil contida no áudio a seguir,
mantendo todo o conteúdo e o sentido original — não resuma, não organize em
tópicos ou seções.

Ao transcrever, ajuste o texto para leitura:
- Corrija ortografia, concordância e pontuação.
- Remova pausas, hesitações ("é...", "tipo", "né", "hã") e repetições que não
  acrescentam sentido.
- Adeque frases soltas ou cortadas ao contexto, sem alterar o significado do
  que foi dito.

Responda apenas com o texto corrigido, em parágrafos corridos, sem
comentários extras.
```

## Tratamento de erros (mensagens amigáveis, sem termos técnicos)
- Sem chave configurada: "Nenhuma chave de API configurada. Adicione sua
  chave do Gemini nas configurações para gravar notas."
- Chave inválida: "A chave de API informada não é válida. Confira a chave nas
  configurações."
- Quota excedida (detectar por `quota`/`resource_exhausted`/`rate limit`/`429`
  na resposta de erro): "Limite gratuito do Gemini foi atingido por hoje.
  Tente novamente mais tarde."
- Sem internet / falha de conexão: "Sem conexão com a internet. Verifique sua
  rede e tente novamente."
- Falha genérica: "Não foi possível processar o áudio agora. Tente
  novamente."
- Erro de dispositivo de áudio (sem microfone / permissão negada no Windows):
  mensagem equivalente ao "Não conseguimos acessar o microfone", com botão
  "Tentar novamente" — no Windows isso normalmente é permissão do SO em
  Configurações > Privacidade > Microfone, então vale detectar erro do
  `cpal` ao abrir o stream e orientar o usuário a checar essa configuração.

## Paleta de cores (reaproveitar exatamente)
```
background:  #0F1113
surface:     #17191D
surface2:    #1F2227
line:        #2A2D33
text:        #E9EAED
textMuted:   #8A8E96
accent:      #4FD8C4
accentDim:   #2E4C48
rec:         #FF5C5C
recDim:      #4A2A2A
```

## Empacotamento Windows
- `cargo build --release` para o binário; `tauri build` gera instalador
  (`.msi` via WiX ou `.exe` via NSIS, configurável em `tauri.conf.json` →
  `bundle.targets`)
- Configurar ícone do app e metadados (nome, versão, publisher) em
  `tauri.conf.json`

## Fora de escopo (fase 2, não implementar agora)
- Widget/atalho de tela inicial
- Parada automática por silêncio
