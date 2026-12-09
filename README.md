<img src="icone.png" width="96" align="right" alt="Ícone do Interpreta">

# Interpreta

**Tradutor automático de conversas do Second Life** — gratuito.

> Interpreta é um programa independente. Não é afiliado, patrocinado ou endossado pela Linden Lab (Second Life®) nem pelos desenvolvedores do Aurora Viewer ou do Firestorm.

[Português](#português) · [English](#english)

---

## Português

### O que é

O Interpreta lê as conversas privadas (IMs) do **Aurora Viewer** e do **Firestorm** e mostra as mensagens recebidas já traduzidas para o português, numa janela própria (tema escuro moderno ou claro, ótima para segundo monitor). Para responder, você digita em português e ele traduz e envia no idioma da conversa (inglês ou espanhol, detectado automaticamente), direto no viewer, por atalho de teclado.

![Interpreta escuro](capturas/main-dark.png)

![Interpreta claro](capturas/main-light.png)

### Requisitos

- Windows 10 ou 11 (usa o .NET Framework 4, que já vem no Windows).
- Aurora Viewer **ou** Firestorm (o programa lê os arquivos de chat dos dois; em Configurações → Viewer você escolhe Automático, Aurora ou Firestorm).
- Uma **conta gratuita do Interpreta** (usuário e senha; sem pagamento), que você cria na primeira abertura do programa.
- Uma conexão com a internet. Para melhor qualidade, uma chave de API gratuita ou paga de um dos serviços abaixo (opcional: o "Google grátis" funciona sem chave).

### Download

**[Baixar a última versão](https://github.com/LucasPTF/interpreta-downloads/releases/latest)** (arquivo `Interpreta-<versão>-windows.zip`).

### Início rápido

1. Descompacte o ZIP em qualquer pasta (não precisa instalar).
2. Execute `Interpreta.exe`. Na primeira vez, **crie sua conta gratuita** (ou entre, se já tem). Em seguida, um assistente pede o motor de tradução e a chave de API.
3. Marque **Traduzir** nas conversas que quiser (lista da esquerda).
4. Para responder, digite em português no campo de chat do viewer (Aurora ou Firestorm) e use o atalho abaixo.

### Atalhos (com o Aurora ou o Firestorm em primeiro plano)

| Atalho | Ação |
|---|---|
| **Ctrl+Shift+Enter** | Traduz e envia no idioma da conversa (automático) |
| **Ctrl+Shift+1** | Traduz e envia sempre em inglês |
| **Ctrl+Shift+2** | Traduz e envia sempre em espanhol |

Todos os atalhos são configuráveis.

### Motores de tradução

| Motor | Custo | Observação |
|---|---|---|
| **Gemini** (Google AI Studio) | Grátis com limite | Muito natural; mantém gírias e risadas (kkkk ↔ lol) |
| **Claude** (Anthropic) | Pago, centavos | Muito natural |
| **OpenAI e compatíveis** (OpenAI, Groq, OpenRouter, Ollama, LM Studio…) | Varia (local é grátis) | Informe URL, chave (opcional em local) e modelo |
| **DeepL** | Grátis até 500 mil caracteres/mês | Plano API Free |
| **Microsoft Translator** | Grátis até 2 milhões de caracteres/mês | Azure AI Translator |
| **Google grátis** | Grátis, sem cadastro | Não oficial; pode parar de funcionar; menos natural; não recomendado como principal |

Se o motor escolhido falhar ou a cota acabar, o Interpreta traduz a mensagem pelo Google grátis e mostra um aviso amarelo no topo; volta sozinho ao motor principal quando possível.

Links para criar chaves: [Gemini](https://aistudio.google.com/apikey) · [Claude](https://platform.claude.com/) · [DeepL](https://www.deepl.com/pro-api) · [Microsoft](https://portal.azure.com/) · [OpenAI](https://platform.openai.com/api-keys) · [Groq](https://console.groq.com/keys) · [OpenRouter](https://openrouter.ai/keys)

### Privacidade

- As mensagens das conversas **marcadas para tradução** são enviadas ao serviço de tradução que você escolheu (com os motores de IA, também até 6 mensagens anteriores como contexto, se a opção estiver ligada). Não use em conversas que não possam sair do seu computador.
- O programa só **lê** os arquivos do Aurora e do Firestorm; não os altera.
- As chaves de API ficam criptografadas (DPAPI do Windows, usuário atual) em `%APPDATA%\Interpreta\config.json`. O programa não tem telemetria. As únicas conexões além dos serviços de tradução são a conta do Interpreta (descrita abaixo) e a verificação opcional de novas versões (GitHub), que pode ser desligada em Configurações.

**Conta e privacidade.** O Interpreta exige uma conta gratuita (cadastro com usuário e senha; o e-mail é opcional). O servidor do Interpreta guarda apenas: o nome de usuário, o e-mail (se você informar), a senha em forma criptografada (hash; nunca a senha em si) e datas de acesso (criação da conta e último login), além de um identificador anônimo do aparelho e a versão do programa. **As mensagens das suas conversas NUNCA são enviadas ao servidor do Interpreta**; elas só vão ao serviço de tradução que você escolheu. Para excluir a conta, abra Configurações → Conta → **Excluir conta** (pede sua senha): os dados da conta são apagados do servidor. Se esquecer a senha, peça a redefinição ao suporte pela página de downloads (ainda não há recuperação automática por e-mail).

### Avisos do Windows e antivírus

- O executável **não é assinado digitalmente**. O SmartScreen pode mostrar "Editor desconhecido": clique em **Mais informações → Executar assim mesmo**.
- Alguns antivírus podem alertar porque o programa **simula teclas** (Ctrl+A/C/V e Enter) para enviar a tradução ao viewer. Se necessário, adicione uma exceção para `Interpreta.exe`.

### Licença (resumo)

Gratuito para uso pessoal; redistribuição só pelo link oficial; proibido fazer engenharia reversa ou revender; fornecido "como está", sem garantia. Os termos dos serviços de terceiros se aplicam. Texto completo no arquivo `LICENCA.txt` dentro do ZIP.

---

## English

### What it is

Interpreta reads the private chats (IMs) of the **Aurora Viewer** and **Firestorm** (Second Life® viewers) and shows incoming messages translated into Portuguese in its own window (modern dark theme or light theme, great for a second monitor). To reply, you type in Portuguese and it translates and sends the text in the chat's language (English or Spanish, detected automatically) straight into the viewer with a keyboard shortcut. The interface is in Brazilian Portuguese.

![Interpreta dark](capturas/main-dark.png)

![Interpreta light](capturas/main-light.png)

> Interpreta is an independent program. It is not affiliated with, sponsored or endorsed by Linden Lab (Second Life®) or by the developers of the Aurora Viewer or Firestorm.

### Requirements

- Windows 10 or 11 (uses .NET Framework 4, built into Windows).
- Aurora Viewer **or** Firestorm (the app reads the chat files of both; pick Automatic, Aurora or Firestorm in Settings → Viewer).
- A **free Interpreta account** (username and password; no payment), which you create the first time you open the program.
- Internet access. For best quality, a free or paid API key from one of the services below (optional: "Google free" works without a key).

### Download

**[Get the latest version](https://github.com/LucasPTF/interpreta-downloads/releases/latest)** (`Interpreta-<version>-windows.zip`).

### Quick start

1. Unzip anywhere (no installer).
2. Run `Interpreta.exe`. On first run, **create your free account** (or sign in). Then a wizard asks for a translation engine and API key.
3. Switch on **Traduzir** on the chats you want translated (left list).
4. To reply, type in Portuguese in the viewer's chat box (Aurora or Firestorm) and press a shortcut.

### Hotkeys (Aurora or Firestorm must be the active window)

| Hotkey | Action |
|---|---|
| **Ctrl+Shift+Enter** | Translate and send in the chat's language (auto) |
| **Ctrl+Shift+1** | Always translate and send in English |
| **Ctrl+Shift+2** | Always translate and send in Spanish |

All hotkeys can be changed.

### Engines

| Engine | Cost | Notes |
|---|---|---|
| **Gemini** (Google AI Studio) | Free with limits | Very natural; keeps slang and laughter |
| **Claude** (Anthropic) | Paid, cents | Very natural |
| **OpenAI and compatible** (OpenAI, Groq, OpenRouter, Ollama, LM Studio…) | Varies (local is free) | Set URL, key (optional for local) and model |
| **DeepL** | Free up to 500k chars/month | API Free plan |
| **Microsoft Translator** | Free up to 2M chars/month | Azure AI Translator |
| **Google free** | Free, no sign-up | Unofficial; may stop working; less natural; not recommended as primary |

If the chosen engine fails or runs out of quota, Interpreta translates that message with Google free and shows a yellow banner; it returns to the main engine on its own when possible.

### Privacy

Messages from the chats you enable are sent to the translation service you choose (AI engines also receive up to 6 previous messages as context, if enabled). API keys are stored encrypted (Windows DPAPI, current user). There is no telemetry; the only other connections are the Interpreta account (below) and an optional update check against GitHub (can be turned off in Settings).

**Account and privacy.** Interpreta requires a free account (username and password; email is optional). The Interpreta server stores only: the username, the email (if you give one), the password as a salted hash (never the password itself), access dates (account creation and last login), plus an anonymous device ID and the app version. **Your chat messages are NEVER sent to the Interpreta server**; they only go to the translation service you choose. To delete your account, open Settings → Conta → **Excluir conta** (asks for your password): the account data is erased from the server. If you forget your password, ask support to reset it via the downloads page (there is no automatic email recovery yet).

### Windows and antivirus warnings

The exe is **not code-signed**: SmartScreen may show "Unknown publisher" — click **More info → Run anyway**. Some antivirus tools may flag it because it **simulates keystrokes** to send the translation to the viewer; add an exception if needed.

### License (summary)

Free for personal use; redistribution only via the official link; no reverse engineering or resale; provided "as is" without warranty; the author is not responsible for any use. Third-party service terms apply. Full text in `LICENCA.txt` inside the ZIP.
