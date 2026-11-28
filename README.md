# ⚡ Mestre do Jogo — A Nuvem em Tempo Real (WebSockets)

SaaS com **Google Gemini** que agora tem uma **Sala Pública em tempo real**. Com **Socket.io (WebSocket)**, todos os usuários logados veem as mensagens de todos na hora, sem F5. O **🤖 Moderador Gemini** fica dentro da sala: ele só responde quando alguém o chama com `@gemini` ou `@bot`, e censura palavrões.

O sistema mantém tudo das Sprints anteriores: login com **bcrypt + JWT**, jogo de charadas com **XP e Ranking**, **RAG** com documentos PDF/TXT, **visão** de imagens com **Cloudinary**, **Function Calling** (clima e moedas), **MongoDB Atlas** e **Health Check** com monitoramento.

Projeto da disciplina **Serviços em Nuvem** — IFPR Campus Assis Chateaubriand.

## 🔗 Links

| | |
|---|---|
| 🌐 Aplicação (Vercel) | _adicionar após o deploy_ |
| ⚙️ API (Render) | _adicionar após o deploy_ |
| 🩺 Health Check | _URL do Render_ + `/api/health` |

## ⚡ Sala Pública em Tempo Real (Sprint 7)

```
Aba A ──emit('novaMensagem')──▶ Servidor (Socket.io)
                                   │ 1. valida o Token JWT na conexão (io.use)
                                   │ 2. censura palavrões
                                   │ 3. salva no MongoDB (coleção mensagemsalas)
                                   ├──io.emit('mensagemRecebida')──▶ Aba A, Aba B, Aba C...
                                   │
                                   └─ contém @gemini ou @bot?
                                        sim → Gemini responde → io.emit('mensagemRecebida') como "🤖 Moderador Gemini"
                                        não → a IA fica em silêncio
```

**Segurança:** o Front conecta com `io(URL, { auth: { token } })`. No back-end, o middleware `io.use` verifica o JWT e **recusa a conexão** (`NAO_AUTORIZADO`) se o token faltar ou for inválido. O nome do autor vem do Token, nunca do Front.

**Proteções extras:** mensagens de até 1000 caracteres, anti-flood (1 mensagem a cada 0,5 s) e cada usuário só chama o bot a cada 5 s.

**🚀 Desafio Hacker (os dois):**
- **"Fulano está digitando..."** em itálico abaixo do chat, que some quando a pessoa envia (o robô também aparece enquanto pensa).
- **Contador de usuários online:** 🟢 N usuários online na sala, no topo, que sobe e desce quando abas abrem e fecham.

**Eventos do Socket.io:**

| Evento | Direção | Dados |
|---|---|---|
| `novaMensagem` | Front → Servidor | `{ texto }` |
| `mensagemRecebida` | Servidor → todos | `{ autor, usuarioId, texto, tipo: 'usuario' \| 'bot', dataHora }` |
| `historicoSala` | Servidor → quem entrou | últimas 50 mensagens |
| `identidade` | Servidor → quem entrou | `{ usuarioId, nome }` |
| `usuariosOnline` | Servidor → todos | número de conexões |
| `digitando` / `parouDeDigitar` | Front → Servidor | — |
| `usuarioDigitando` / `usuarioParouDeDigitar` | Servidor → os outros | `{ usuarioId, nome }` |
| `botDigitando` | Servidor → todos | `true` / `false` |
| `avisoSala` | Servidor → quem enviou | mensagem de aviso |

**No Front-end:** depois do login, a tela inicial é a **💬 Sala Pública**. O botão **🎲 Mestre do Jogo** volta para o jogo, o RAG e as imagens.

## 📄 RAG: Conversar com Documento (Sprint 6)

```
Front (FormData: documento + pergunta + Bearer Token)
      ↓
autenticarToken (sem Token → 401)
      ↓
multer.memoryStorage() → arquivo só na RAM (nada salvo no disco do Render)
      ↓
pdf-parse (PDF) ou buffer.toString (TXT) → texto puro
      ↓
MongoDB: salva o TEXTO do documento ativo do usuário (RAG Persistente)
      ↓
Prompt RAG: regra "responda APENAS com o documento" + DOCUMENTO + PERGUNTA
      ↓
Gemini (sem ferramentas, temperatura 0.1) → resposta em Markdown → marked.js no Front
```

**Prompt anti-alucinação:** se a resposta não estiver no texto, a IA responde exatamente
_"Desculpe, não encontrei essa informação no documento."_

**🚀 Desafio Hacker (RAG Persistente):** o texto extraído fica salvo no MongoDB (coleção `documentos`, um documento ativo por usuário). O usuário envia o arquivo **uma vez** e continua fazendo perguntas sem reenviar. Depois do F5 o documento continua ativo. Enviar outro arquivo substitui o anterior.

**Regras de upload:** apenas `.pdf` ou `.txt` · até **10 MB** · PDF escaneado (só imagem, sem texto) → `422` com mensagem amigável · outros formatos → `400`.

**No Front-end:** botão **📄 Conversar com Documento** liga o modo documento, mostra a barra com o arquivo ativo e o campo `<input type="file" id="docUpload" accept=".pdf, .txt">`.

## 🩺 Health Check e Monitoramento

A rota pública `GET /api/health` faz um *ping* no MongoDB:

```json
{ "status": "ok", "bancoDeDados": "conectado", "timestamp": "2026-11-28T20:00:00.000Z" }
```

Se o banco não responder, devolve `503`. No Front, uma luz mostra 🟢 **Sistema Operacional** ou 🔴 **API Offline**. Um monitor do **UptimeRobot** consulta a rota a cada 5 minutos.

## 🔌 Rotas

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/api/health` | Pública | Health Check: `{ status, bancoDeDados, timestamp }` |
| POST | `/api/auth/register` | Pública | `{ nome, email, senha }` → cria a conta |
| POST | `/api/auth/login` | Pública | `{ email, senha }` → `{ token, nome }` |
| GET | `/api/auth/perfil` | 🔒 Token | Nome, e-mail e XP do usuário |
| POST | `/api/chat/documento` | 🔒 Token | `multipart/form-data`: `documento` (PDF/TXT, opcional se já houver um salvo) + `pergunta` → `{ resposta, documento }` |
| GET | `/api/chat/documento` | 🔒 Token | Documento ativo do usuário (ou `null`) |
| DELETE | `/api/chat/documento` | 🔒 Token | Remove o documento ativo |
| POST | `/api/chat` | 🔒 Token | `{ pergunta }` → `{ resposta, xpGanho }` |
| POST | `/api/chat/vision` | 🔒 Token | `multipart/form-data`: `imagem` + `prompt` → `{ resposta, imagemUrl }` |
| GET | `/api/chat/historico` | 🔒 Token | Últimas 50 mensagens |
| DELETE | `/api/chat/limpar` | 🔒 Token | Apaga o histórico (o XP continua) |
| GET | `/api/ranking` | 🔒 Token | Top 10 por XP |
| POST | `/api/pdf` | 🔒 Token | `{ historico }` → PDF com o resumo |

## 📁 Estrutura

```
├── controllers/
│   ├── authController.js
│   ├── chatController.js
│   ├── documentController.js  # RAG: extração (pdf-parse) + prompt + Gemini
│   ├── pdfController.js
│   └── rankingController.js
├── middlewares/
│   ├── authMiddleware.js      # autenticarToken (JWT)
│   └── uploadMiddleware.js    # multer para imagens
├── models/
│   ├── Documento.js           # texto do documento ativo por usuário
│   ├── MensagemSala.js        # mensagens da Sala Pública
│   ├── Mensagem.js
│   └── Usuario.js
├── routes/
│   ├── documentRoutes.js      # /api/chat/documento + multer memoryStorage
│   ├── authRoutes.js
│   ├── chatRoutes.js
│   ├── healthRoutes.js
│   ├── pdfRoutes.js
│   └── rankingRoutes.js
├── services/
│   ├── moderadorService.js    # Moderador Gemini: gatilho @gemini, censura e resposta
│   └── ...                    # clima, moedas, Cloudinary, XP
├── sockets/
│   └── salaSocket.js          # Socket.io: auth JWT, broadcast, bot, digitando, online
├── tests/
│   ├── documento.test.js      # testes automatizados do RAG
│   └── sala.test.js           # testes automatizados da Sala (WebSocket)
├── tools/ferramentas.js
├── frontend/
│   ├── index.html
│   └── style.css
├── .env.example
├── .gitignore
├── package.json
├── README.md
└── server.js
```

## ▶️ Como rodar

1. `npm install`
2. Copie `.env.example` para `.env` e preencha:
   - `GEMINI_API_KEY` → https://aistudio.google.com/apikey
   - `GEMINI_MODEL` (opcional) → padrão `gemini-2.5-flash`
   - `MONGO_URI` → MongoDB Atlas (Connect → Drivers)
   - `WEATHER_API_KEY` → https://home.openweathermap.org/api_keys
   - `JWT_SECRET` → um texto longo e difícil
   - `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` → painel do Cloudinary
3. `npm start` → site em `http://localhost:3000`
4. `npm test` → roda os testes automatizados (não precisa de `.env`)

Requer **Node.js 22.3 ou superior** (exigência do `pdf-parse` v2).

## 🧪 Testes

**Automatizados (`npm test`):**

| Teste | Requisito |
|---|---|
| Extrai o texto de um PDF gerado na memória | REQ-004 |
| Extrai o texto de um TXT | — |
| Recusa formatos que não são PDF nem TXT | — |
| Prompt RAG contém documento, pergunta e regra anti-alucinação | REQ-003 |
| `POST /api/chat/documento` sem Token → `401` | REQ-001 (Sprint 6) |
| Socket sem Token ou com Token inválido é recusado | Segurança de Socket |
| Mensagem da Aba A chega na Aba B com o nome do autor | Fim do F5 + Identificação |
| Conversa normal não chama a IA; `@gemini` chama e o bot responde para todos | Invocation Trigger |
| Palavrão é censurado antes do broadcast | Moderação |
| Contador online sobe e desce; aviso de "digitando" chega aos outros | Desafio Hacker |

**Manuais (aceite):**

| Teste | Esperado |
|---|---|
| Abrir o site em duas abas (ou uma anônima com outra conta) e mandar mensagem na Aba A | Aparece na Aba B na hora, com o nome de quem enviou |
| Conversar sem `@gemini` | A IA fica em silêncio |
| Mandar `@gemini, me ajude` | O 🤖 Moderador Gemini responde para todos |
| Digitar na Aba A | A Aba B mostra "Fulano está digitando..." |
| Fechar uma aba | O contador de online diminui |

**Manuais da Sprint 6 (RAG):**

| Teste | Esperado |
|---|---|
| Chamar `/api/chat/documento` no Insomnia sem Token | `401 Unauthorized` |
| PDF das regras do IFPR + "Qual é a capital da França?" | "Desculpe, não encontrei essa informação no documento." |
| Pergunta sobre um dado que existe no PDF | Resposta correta com base no texto |
| Resposta com negrito ou listas | Renderizada pelo marked.js |
| Nova pergunta sem reenviar o arquivo (e após F5) | A IA continua respondendo sobre o mesmo documento |

## 🛠️ Tecnologias

Node.js · Express · Socket.io (WebSocket) · Multer (memoryStorage) · pdf-parse · RAG · Google Gemini · Mongoose · MongoDB Atlas · bcryptjs · JSON Web Token · Cloudinary · marked.js · DOMPurify · PDFKit · OpenWeatherMap · AwesomeAPI · UptimeRobot
