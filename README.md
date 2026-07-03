# NEXUS
### Assistente de Inteligência Artificial — by ElectroSat

Criadores: **João Simão Muanza** e **Gerson Muanza**

---

## Sobre

NEXUS é um chatbot inteligente construído inteiramente com **HTML5, CSS3 e JavaScript ES6+**, sem backend nem base de dados — todos os dados do utilizador (perfil, conversas, configurações) são guardados no `localStorage` do navegador através de uma camada dedicada, o `StorageManager`.

## Como executar

Como o projeto não usa build tools, basta servir a pasta com qualquer servidor estático:

```bash
cd NEXUS
python3 -m http.server 8080
# depois abrir http://localhost:8080
```

> Não abra o `index.html` diretamente com `file://` em alguns navegadores, pois pode bloquear pedidos `fetch` à API da Gemini. Use sempre um servidor local.

## Configurar a IA (Google Gemini)

1. Abra o NEXUS e vá a **Menu → Configurações**.
2. Cole a sua chave de API da Google Gemini no campo **"Chave da API Gemini"**.
3. Prima **Guardar Chave**. A chave fica guardada apenas no `localStorage` do seu dispositivo — nunca é enviada para servidores da ElectroSat.

## Estrutura do Projeto

```
NEXUS/
├── index.html              # Shell único da aplicação (todas as vistas e modais)
├── assets/
│   └── logos/nexus-logo.svg
├── css/
│   ├── themes.css          # Tokens de design (cores, tipografia, espaçamento)
│   ├── main.css            # Reset e layout base
│   ├── components.css      # Componentes reutilizáveis
│   ├── animations.css      # Micro-animações
│   └── responsive.css      # Breakpoints
└── js/
    ├── utils.js             # Funções puras (validação, sanitização, markdown)
    ├── storageManager.js    # Única porta de entrada para localStorage
    ├── aiService.js         # Comunicação isolada com a API Gemini
    ├── speechService.js     # Web Speech API (voz)
    ├── uploadService.js     # Leitura e validação de anexos
    ├── toolsService.js      # Templates do Centro de Ferramentas
    ├── router.js            # Navegação entre vistas
    ├── profile.js            # Lógica da página de Perfil
    ├── history.js            # Lógica da página de Histórico
    ├── settings.js           # Lógica da página de Configurações
    ├── ui.js                 # Renderização de componentes e eventos
    └── app.js                # Arranque, splash, autenticação
```

## Arquitetura e migração futura

Nenhum módulo de interface acede diretamente a `localStorage` ou à API de IA — tudo passa por `StorageManager` e `AIService`. Isto significa que, no futuro, é possível substituir:

- `StorageManager` por chamadas a uma API REST/backend, mantendo a mesma assinatura pública dos seus métodos;
- `AIService` por outro fornecedor de IA (ex: OpenAI), reescrevendo apenas a função interna de chamada, sem tocar em nenhuma vista.

## Funcionalidades

- Splash screen animado (2,5s) com logótipo e identidade da marca
- Registo e login com dados guardados localmente (palavra-passe protegida por hash SHA-256)
- Chat com markdown, blocos de código, cópia, regeneração, leitura por voz e feedback
- Reconhecimento e síntese de voz (Web Speech API)
- Upload de ficheiros (PDF, TXT, DOCX, imagens, áudio, vídeo) com pré-visualização
- Histórico de conversas com pesquisa, renomear e apagar
- Perfil editável com foto, palavra-passe e remoção de conta
- Configurações: tema claro/escuro, idioma, som, notificações, exportar/importar dados
- Centro de Ferramentas de IA: resumidor, tradutor, gerador de código, explicador de imagens, reescritor de texto, gerador de e-mails
- Totalmente responsivo (telemóvel, tablet, desktop) e acessível (foco visível, `aria-label`, `prefers-reduced-motion`)

## Segurança

- Sanitização de todas as entradas de formulário
- Escape de HTML em todo o conteúdo dinâmico (proteção contra XSS)
- Palavras-passe nunca guardadas em texto simples (hash SHA-256 via `SubtleCrypto`)
- Nenhum uso de `eval` ou `Function()` dinâmico

> **Nota:** por não existir backend, esta autenticação é adequada a um protótipo/demo local. Para produção real, a autenticação e o armazenamento de credenciais devem migrar para um backend seguro.

## Versão

NEXUS v1.0.0
