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
- Uma **conta gratuita do Interpreta** (usuário e senha; sem pagamento), que você cria na primeira abertura do programa. O acesso é liberado por **código de convite** ou por **aprovação do administrador** (veja "Acesso e licença" abaixo).
- Uma conexão com a internet. Para melhor qualidade, uma chave de API gratuita ou paga de um dos serviços abaixo (opcional: o "Google grátis" funciona sem chave).

### Download

**[Baixar a última versão](https://github.com/LucasPTF/interpreta-downloads/releases/latest)** (arquivo `Interpreta-<versão>-windows.zip`).

**Atualização automática (a partir da 1.5.7):** quando sai versão nova, aparece o botão "Nova versão X — atualizar" no topo do app. Ele baixa o `Interpreta.exe` novo desta página, confere a assinatura oficial, troca o arquivo e reabre o programa. Conversas, configurações e chaves continuam. Os arquivos `Interpreta.exe` e `Interpreta.exe.sig` de cada versão servem para isso; para instalar pela primeira vez, use o `.zip`.

### Início rápido

1. Descompacte o ZIP em qualquer pasta (não precisa instalar).
2. Execute `Interpreta.exe`. Na primeira vez, **crie sua conta gratuita** (ou entre, se já tem); se você recebeu um **código de convite**, cole no campo "Código de convite" para liberar na hora. Sem código, a conta fica aguardando a aprovação do administrador. Depois de liberada, um assistente pede o motor de tradução e a chave de API.
3. Marque **Traduzir** nas conversas que quiser (lista da esquerda).
4. Para responder, há duas formas:
   - **Pela janela do Interpreta:** escreva em português e clique **Copiar**. A tradução vai para a área de transferência e aparece um card de prévia (o inglês pode ser editado); é só colar (**Ctrl+V**) na conversa certa dentro do viewer e apertar Enter. O app nunca envia sozinho, então a mensagem nunca cai na conversa errada.
   - **Por atalho, direto no viewer:** digite em português no campo de chat do viewer (Aurora ou Firestorm) e use o atalho abaixo.

### Atalhos (com o Aurora ou o Firestorm em primeiro plano)

| Atalho | Ação |
|---|---|
| **Ctrl+Shift+Enter** | Traduz e envia no idioma da conversa (automático) |
| **Ctrl+Shift+1** | Traduz e envia sempre em inglês |
| **Ctrl+Shift+2** | Traduz e envia sempre em espanhol |

Todos os atalhos são configuráveis.

### Acesso e licença

- O Interpreta é **gratuito** e **não há pagamentos**. O acesso é controlado: ou você tem um **código de convite** (a conta é liberada na hora) ou o administrador **aprova** a sua conta manualmente (a tela "Aguardando aprovação" tem o botão "Verificar de novo").
- Por enquanto as licenças são **permanentes** (sem validade). O administrador pode bloquear uma conta ou definir uma data de validade; nesses casos o programa mostra "Seu acesso foi bloqueado" ou "Seu acesso expirou" e pede para falar com o suporte.
- O programa reconfirma a conta com o servidor ao abrir, a cada algumas horas e ao voltar da bandeja. Se a internet cair, quem já estava liberado continua usando por até 14 dias; depois é preciso reconectar.
- Em Configurações → Conta aparece a situação do seu acesso (liberado, aguardando aprovação, bloqueado ou a data de validade, se houver).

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

### Fotos, "ativo há pouco" e chat local (novo na 1.4.0; chat local fixado no topo na 1.4.1)

- **Fotos de perfil.** A foto do perfil do avatar no Second Life aparece redonda na lista e no cabeçalho da conversa (sem foto, fica a inicial colorida). Só conversas em que o viewer informa o ID do avatar têm foto; chat local e grupos não têm. Opção em Configurações → Aparência: "Baixar fotos de perfil do Second Life" (ligada por padrão). **Privacidade:** ligada, o programa contacta o site do Second Life (`secondlife.com`) com o ID (UUID) do avatar para baixar a foto pública; **o conteúdo das conversas NÃO é enviado**. Desligada, nada é buscado. As fotos ficam em cache em `%APPDATA%\Interpreta\avatars` (renovadas a cada 14 dias). Depende de o Second Life manter esse serviço no ar.
- **"Ativo há pouco".** O ponto verde no avatar, a hora na lista ("agora", "há 5 min", "ontem", "seg"...) e o "ativo há 5 min" no cabeçalho vêm **somente da hora da última mensagem nos logs**. O Interpreta não está conectado ao Second Life: isto **não é presença online de verdade**.
- **Chat local (opcional).** O chat local do viewer aparece como uma conversa "Local", só leitura (responda pelo próprio viewer). Ela vem **desligada** e nunca traduz sozinha, para não gastar tokens em lugares cheios: ligue o interruptor "Traduzir" (com confirmação) se quiser. A opção "Traduzir chat local automaticamente" só faz o interruptor lembrar sua escolha ao reabrir o app. Fica **fixado no topo da lista**, acima das demais conversas, separado por uma linha fina.
- **O app explica como ativar o chat local.** Se você não vê o chat local, um aviso discreto no topo da lista (com "Como ativar" e "×") ensina a ligar "Salvar chat local" no viewer e some sozinho quando o chat local aparece (novo na 1.4.2).
- **O app guia a primeira configuração.** Se nenhuma conversa for encontrada, uma tela explica, passo a passo, como ligar o registro de conversas no Aurora ou no Firestorm, com o botão "Verificar de novo" (novo na 1.4.3).
### Privacidade

- As mensagens das conversas **marcadas para tradução** são enviadas ao serviço de tradução que você escolheu (com os motores de IA, também até 6 mensagens anteriores como contexto, se a opção estiver ligada). Não use em conversas que não possam sair do seu computador.
- O programa só **lê** os arquivos do Aurora e do Firestorm; não os altera.
- As chaves de API ficam criptografadas (DPAPI do Windows, usuário atual) em `%APPDATA%\Interpreta\config.json`. O programa não tem telemetria. As únicas conexões além dos serviços de tradução são a conta do Interpreta (descrita abaixo) e a verificação opcional de novas versões (GitHub), que pode ser desligada em Configurações.

**Conta e privacidade.** O Interpreta exige uma conta gratuita (cadastro com usuário e senha; o e-mail é opcional). O servidor do Interpreta guarda apenas: o nome de usuário, o e-mail (se você informar), a senha em forma criptografada (hash; nunca a senha em si), datas de acesso (criação da conta e último login), a situação do acesso (aguardando, liberado ou bloqueado, com validade se houver) e o código de convite usado, além de um identificador anônimo do aparelho e a versão do programa. **As mensagens das suas conversas NUNCA são enviadas ao servidor do Interpreta**; elas só vão ao serviço de tradução que você escolheu. Para excluir a conta, abra Configurações → Conta → **Excluir conta** (pede sua senha): os dados da conta são apagados do servidor. Se esquecer a senha, peça a redefinição ao suporte pela página de downloads (ainda não há recuperação automática por e-mail).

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
- A **free Interpreta account** (username and password; no payment), which you create the first time you open the program. Access is granted by an **invite code** or by **administrator approval** (see "Access and license" below).
- Internet access. For best quality, a free or paid API key from one of the services below (optional: "Google free" works without a key).

### Download

**[Get the latest version](https://github.com/LucasPTF/interpreta-downloads/releases/latest)** (`Interpreta-<version>-windows.zip`).

**Automatic updates (from 1.5.7):** when a new version is out, a "New version X — update" button shows at the top of the app. It downloads the new `Interpreta.exe` from this page, checks the official signature, swaps the file and restarts. Chats, settings and keys are kept. Each release's `Interpreta.exe` and `Interpreta.exe.sig` are for this; for a first install, use the `.zip`.

### Quick start

1. Unzip anywhere (no installer).
2. Run `Interpreta.exe`. On first run, **create your free account** (or sign in); if you received an **invite code**, paste it into the "Código de convite" field to get access right away. Without a code, the account waits for the administrator's approval. Once it is enabled, a wizard asks for a translation engine and API key.
3. Switch on **Traduzir** on the chats you want translated (left list).
4. To reply, there are two ways:
   - **From the Interpreta window:** type in Portuguese and click **Copy**. The translation goes to the clipboard and a preview card appears (the English text can be edited); just paste (**Ctrl+V**) into the right conversation inside the viewer and press Enter. The app never sends on its own, so the message never lands in the wrong conversation.
   - **By hotkey, straight in the viewer:** type in Portuguese in the viewer's chat box (Aurora or Firestorm) and press a shortcut.

### Hotkeys (Aurora or Firestorm must be the active window)

| Hotkey | Action |
|---|---|
| **Ctrl+Shift+Enter** | Translate and send in the chat's language (auto) |
| **Ctrl+Shift+1** | Always translate and send in English |
| **Ctrl+Shift+2** | Always translate and send in Spanish |

All hotkeys can be changed.

### Access and license

- Interpreta is **free** and there are **no payments**. Access is gated: either you have an **invite code** (the account is enabled immediately) or the administrator **approves** your account manually (the "Aguardando aprovação" screen has a "Verificar de novo" button).
- For now licenses are **permanent** (no expiry). The administrator can block an account or set an expiry date; in those cases the app shows "Seu acesso foi bloqueado" or "Seu acesso expirou" and asks you to contact support.
- The app re-checks the account with the server at startup, every few hours and when it returns from the tray. If the internet drops, accounts that were already enabled keep working for up to 14 days, then must reconnect.
- Settings → Conta shows your access status (enabled, awaiting approval, blocked, or the expiry date if any).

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

### Photos, "recently active" and local chat (new in 1.4.0)

- **Profile photos.** The avatar's Second Life profile picture is shown as a round avatar in the list and chat header (a colored initial when there is none). Only chats where the viewer gives the avatar ID get a photo; local chat and groups do not. Setting: Settings → Aparência → "Baixar fotos de perfil do Second Life" (on by default). **Privacy:** when on, the app contacts the Second Life website (`secondlife.com`) with the avatar ID (UUID) to download the public picture; **chat contents are NOT involved**. When off, nothing is fetched. Photos are cached in `%APPDATA%\Interpreta\avatars` (refreshed every 14 days). It relies on Second Life keeping that service online.
- **"Recently active".** The green dot, the time in the list ("agora", "há 5 min", "ontem"...) and "ativo há 5 min" in the header come **only from the time of the last message in the logs**. Interpreta is not connected to Second Life: this is **not real online presence**.
- **Local chat (optional).** The viewer's local chat shows as one read-only "Local" conversation (reply from the viewer itself). It starts **off** and never translates by itself, to save tokens in crowded places: switch "Traduzir" on (with a confirmation) if you want it. "Traduzir chat local automaticamente" only makes the switch remember your choice across restarts. It is **pinned at the top of the list**, above the other conversations, with a thin divider line.
- **The app explains how to enable local chat.** If you don't see local chat, a subtle dismissible note at the top of the list ("Como ativar" and "×") shows how to turn on "Salvar chat local" in the viewer, and it disappears once local chat shows up (new in 1.4.2).
- **The app guides first-time setup.** When no conversations are found, a screen shows step by step how to turn on conversation logging in Aurora or Firestorm, with a "Verificar de novo" (check again) button (new in 1.4.3).
### Privacy

Messages from the chats you enable are sent to the translation service you choose (AI engines also receive up to 6 previous messages as context, if enabled). API keys are stored encrypted (Windows DPAPI, current user). There is no telemetry; the only other connections are the Interpreta account (below) and an optional update check against GitHub (can be turned off in Settings).

**Account and privacy.** Interpreta requires a free account (username and password; email is optional). The Interpreta server stores only: the username, the email (if you give one), the password as a salted hash (never the password itself), access dates (account creation and last login), the access status (pending, enabled or blocked, with an expiry if any) and the invite code used, plus an anonymous device ID and the app version. **Your chat messages are NEVER sent to the Interpreta server**; they only go to the translation service you choose. To delete your account, open Settings → Conta → **Excluir conta** (asks for your password): the account data is erased from the server. If you forget your password, ask support to reset it via the downloads page (there is no automatic email recovery yet).

### Windows and antivirus warnings

The exe is **not code-signed**: SmartScreen may show "Unknown publisher" — click **More info → Run anyway**. Some antivirus tools may flag it because it **simulates keystrokes** to send the translation to the viewer; add an exception if needed.

### License (summary)

Free for personal use; redistribution only via the official link; no reverse engineering or resale; provided "as is" without warranty; the author is not responsible for any use. Third-party service terms apply. Full text in `LICENCA.txt` inside the ZIP.
