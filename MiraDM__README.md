# MiraDM 4.4.0 — aplicativo independente

MiraDM é distribuído separadamente do MiraFriends e usa a API central 3.0.0 em `https://mirafriends-big-update.onrender.com`.

- Login próprio do cliente de mensagens com usuário/senha da conta central.
- Token de sessão local separado do app principal.
- Mensagens de texto, imagem, GIF, vídeo e áudio; MediaRecorder e reprodução.
- Histórico, edição/exclusão, sincronização Socket.IO e fallback de polling.
- Chamadas WebRTC de voz e vídeo com controles de câmera/microfone e sinalização pela API.
- Painel `/admin/` sem login ou código de entrada, com sessão administrativa silenciosa derivada do MiraFriends, cargos validados no backend, métricas, moderação, etiquetas e Central de Contas Oficiais. A confirmação da senha do MiraFriends ocorre somente na criação de contas oficiais.

O MiraDM não tem variante PWA para iPhone nesta entrega; somente o MiraFriends possui pacote iPhone.


A Central integrada em `admin/` usa o arquivo `../mf-cloud-config.js` e os recursos em `../assets/`. Abra pelo atalho Central MiraDM no MiraFriends.


Para abrir a Central, use o atalho **Central MiraDM** no MiraFriends. A tela administrativa integrada em `admin/` carrega `../mf-cloud-config.js` e os recursos em `../assets/`.
