<img src="icone.png" width="96" align="right" alt="Ícone do Interpreta">

# Interpreta

**O motor de tradução do [Aurora Interpreta](https://github.com/LucasPTF/aurora-interpreta)** — gratuito.

> Interpreta é um programa independente. Não é afiliado, patrocinado ou endossado pela Linden Lab (Second Life®) nem pelos desenvolvedores do Aurora Viewer.

[Português](#português) · [English](#english)

---

## Português

### O que é

O **Aurora Interpreta** é o Aurora Viewer (Second Life) com a tradução dentro da própria conversa: as mensagens privadas e o chat local aparecem traduzidos para o português, e você responde em português com uma prévia no idioma da pessoa antes de enviar.

O **Interpreta** é o programa que faz essas traduções por trás. O Aurora Interpreta abre o Interpreta sozinho, escondido na bandeja (perto do relógio). A janela do Interpreta serve só para a **conta** e as **configurações**: chave de API, motor de tradução e idiomas.

![Interpreta escuro](capturas/main-dark.png)

![Interpreta claro](capturas/main-light.png)

> A partir da versão 1.6.0 o Interpreta não tem mais janela de chat e não funciona mais com o Firestorm: ele trabalha só junto com o Aurora Interpreta.

### Como instalar

1. Baixe o **Aurora Interpreta**: **[página de downloads](https://github.com/LucasPTF/aurora-interpreta/releases/latest)**, arquivo que termina em **`-instalar.zip`**. Ele já vem com o Interpreta.
2. Extraia o zip inteiro numa pasta própria e abra o `aurora-viewer.exe`.
3. Na primeira vez, o Interpreta abre a janela dele: **crie sua conta gratuita** (ou entre). Se você recebeu um **código de convite**, cole no campo "Código de convite" para liberar na hora; sem código, a conta fica aguardando a aprovação do administrador.
4. Depois de liberada, o assistente pede o **motor de tradução** e a **chave de API**.
5. No Aurora Interpreta, abra uma conversa, clique no botão **文A**, marque **"Traduzir esta conversa"** e escolha o idioma da pessoa.

Esta página guarda as versões do Interpreta sozinho (`Interpreta-<versão>-windows.zip`), usadas pela atualização automática. Para instalar, prefira o zip do Aurora Interpreta.

### Atualização automática

O Interpreta se atualiza sozinho a partir desta página: aparece o botão "Nova versão X — atualizar" no topo da janela (ou use **Verificar atualizações**). Ele baixa o `Interpreta.exe` novo, confere a assinatura oficial, troca o arquivo e reabre. Conta, configurações e chaves continuam. O Aurora Interpreta tem a atualização dele, que aparece no próprio viewer.

### Acesso e licença

- O Interpreta é **gratuito** e **não há pagamentos**. O acesso é controlado: ou você tem um **código de convite** (a conta é liberada na hora) ou o administrador **aprova** a sua conta (a tela "Aguardando aprovação" tem o botão "Verificar de novo").
- Por enquanto as licenças são **permanentes** (sem validade). O administrador pode bloquear uma conta ou definir uma data de validade; nesses casos o programa mostra "Seu acesso foi bloqueado" ou "Seu acesso expirou".
- O programa reconfirma a conta com o servidor ao abrir e a cada algumas horas. Se a internet cair, quem já estava liberado continua usando por até 14 dias.
- A situação do acesso aparece na janela do Interpreta, em **Conta**.

### Motores de tradução

| Motor | Custo | Observação |
|---|---|---|
| **Gemini** (Google AI Studio) | Grátis com limite | Muito natural; mantém gírias e risadas (kkkk ↔ lol) |
| **Claude** (Anthropic) | Pago, centavos | Muito natural |
| **OpenAI e compatíveis** (OpenAI, Groq, OpenRouter, NVIDIA, Ollama, LM Studio…) | Varia (local é grátis) | Cole só a chave: o Interpreta reconhece o serviço e testa os modelos sozinho |
| **DeepL** | Grátis até 500 mil caracteres/mês | Plano API Free |
| **Microsoft Translator** | Grátis até 2 milhões de caracteres/mês | Azure AI Translator |
| **Google grátis** | Grátis, sem cadastro | Não oficial; pode parar de funcionar; menos natural; não recomendado como principal |

Se o motor escolhido falhar ou a cota acabar, o Interpreta traduz pelo Google grátis e mostra um aviso amarelo no topo; volta sozinho ao motor principal quando possível.

Links para criar chaves: [Gemini](https://aistudio.google.com/apikey) · [Claude](https://platform.claude.com/) · [DeepL](https://www.deepl.com/pro-api) · [Microsoft](https://portal.azure.com/) · [OpenAI](https://platform.openai.com/api-keys) · [Groq](https://console.groq.com/keys) · [OpenRouter](https://openrouter.ai/keys)

### Privacidade

- Só as mensagens das conversas em que **você ligou a tradução** são enviadas, e só ao serviço de tradução que você escolheu.
- As chaves de API ficam criptografadas (DPAPI do Windows, usuário atual) em `%APPDATA%\Interpreta\config.json`. O programa não tem telemetria.
- O Interpreta só conversa com o Aurora Interpreta dentro do próprio computador (endereço local, protegido por um segredo gerado a cada abertura).

**Conta e privacidade.** O servidor do Interpreta guarda apenas: o nome de usuário, o e-mail (se você informar), a senha em forma criptografada (hash; nunca a senha em si), datas de acesso, a situação do acesso e o código de convite usado, além de um identificador anônimo do aparelho e a versão do programa. **As mensagens das suas conversas NUNCA são enviadas ao servidor do Interpreta.** Para excluir a conta, use **Excluir conta** na janela do Interpreta (pede sua senha). Se esquecer a senha, peça a redefinição ao suporte.

### Avisos do Windows

Os programas **não são assinados digitalmente**. O SmartScreen pode mostrar "O Windows protegeu o computador": clique em **Mais informações → Executar assim mesmo**.

### Licença (resumo)

Gratuito para uso pessoal; redistribuição só pelo link oficial; proibido fazer engenharia reversa ou revender; fornecido "como está", sem garantia. Os termos dos serviços de terceiros se aplicam. Texto completo no arquivo `LICENCA.txt` dentro do zip. O Aurora Interpreta é software livre (GPLv3), com o código em [LucasPTF/aurora-interpreta](https://github.com/LucasPTF/aurora-interpreta).

---

## English

### What it is

**Aurora Interpreta** is the Aurora Viewer (Second Life®) with translation inside the conversation itself: private messages and local chat show up translated into Portuguese, and you reply in Portuguese with a preview in the other person's language before sending.

**Interpreta** is the program that does those translations behind the scenes. Aurora Interpreta starts it on its own, hidden in the tray. Interpreta's window is only for the **account** and **settings** (API key, translation engine, languages). The interface is in Brazilian Portuguese.

> Since version 1.6.0, Interpreta has no chat window and no longer works with Firestorm: it only works together with Aurora Interpreta.

### Install

1. Download **Aurora Interpreta** from its **[releases page](https://github.com/LucasPTF/aurora-interpreta/releases/latest)** — the file ending in **`-instalar.zip`** (Interpreta is included).
2. Unzip it into its own folder and run `aurora-viewer.exe`.
3. The first time, Interpreta opens its window: **create your free account** (or sign in). With an **invite code** the account is enabled right away; otherwise it waits for the administrator's approval.
4. Once enabled, the wizard asks for a translation engine and API key.
5. In Aurora Interpreta, open a conversation, click the **文A** button, tick **"Traduzir esta conversa"** and pick the other person's language.

The releases on this page are the standalone Interpreta builds used by its automatic update.

### Access and privacy

Interpreta is **free**, with **no payments**; access is by invite code or administrator approval. Only the messages of conversations where you turned translation on are sent, and only to the translation service you chose. API keys are stored encrypted (Windows DPAPI). There is no telemetry. **Your chat messages are NEVER sent to the Interpreta server**, which stores only the account data (username, optional email, password hash, access dates and status, invite code, an anonymous device ID and the app version).

### License (summary)

Free for personal use; redistribution only via the official link; no reverse engineering or resale; provided "as is" without warranty. Third-party service terms apply. Full text in `LICENCA.txt`. Aurora Interpreta is free software (GPLv3); its source is at [LucasPTF/aurora-interpreta](https://github.com/LucasPTF/aurora-interpreta).
