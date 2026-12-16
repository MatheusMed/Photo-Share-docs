# Changelog — Photo Mobile

## 0.1.78 — 16/12/2026

### Novidades

- **portfolio:** álbuns da conta primeiro na tela de Álbuns do portfólio
- **portfolio:** layout e fundo de cada seção no editor
- **portfolio:** tela "Estilo" no editor do portfólio
- **portfolio:** cubit do Estilo e layout/fundo de seção no editor
- **portfolio:** estilo do site e layout/fundo das seções na camada de dados
- **portfolio:** status de publicação no editor e tela de pré-visualização (WebView)
- **portfolio:** publicar e descartar no editor e cubit do link de pré-visualização
- **portfolio:** regras de navegação da pré-visualização (link no site do app, app=1, links externos)
- **portfolio:** rascunho e publicação na camada de dados (status, link de pré-visualização, publicar, descartar)

### Correções

- **portfolio:** cores dos temas iguais às do site (docs/PORTFOLIO-API.md, Estilo)

### Outras mudanças

- rascunho, publicação e pré-visualização do portfólio (API_MAP e FEATURES)
- **portfolio:** dart format na camada de dados de publicação
- **deps:** webview_flutter para a pré-visualização do portfólio

## 0.1.65 — 16/12/2026

### Novidades

- **painel:** cards abrem a aba já filtrada, voltar retorna ao painel e sem saudação
- **upload:** progresso animado ao enviar fotos no álbum e na criação da sala

### Correções

- **portfolio:** price limit R$ 1.000.000,00 like the API; test lint fixes

### Outras mudanças

- Meu portfólio (incl. Valores) in API_MAP and FEATURES

## 0.1.61 — 15/12/2026

### Novidades

- **update:** popup de nova versão com download e instalação pelo app
- **portfolio:** "Meu portfólio" editor (capa e perfil, seções, álbuns, sobre, contato, encerramento)
- **upload:** portfolio upload target (POST /uploads portfolio: { slot, sectionId })
- **branding:** Photo Mobile name and the website's camera icon
- **albums:** "Aguardando pagamento" lock (paymentLock)
- destructive confirmations without typing the name (simple Cancelar / Sim, excluir dialog)
- **shell:** badge on Mais with the number of photos still uploading
- **albums:** Portfólio card in the Acesso tab
- **site:** Site e portfólio page with photo picker and focal point
- **rooms:** reactivate a suspended room (POST /billing/rooms/active), like the web
- **albums:** photographer downloads album originals (all or one) through the download queue
- **site:** domain and data for GET/PUT /me/site
- **albums:** send portfolio changes in PATCH /albums/:id
- **rooms:** editada toggle (grid + viewer), editing progress card, photo filters, changed-after-send banner, Copiar lista
- wire cross-feature seams (notifications route, selection link, album tabs, logout order)

### Correções

- **albums:** signature switch tile on a Material so its ink and background show (ListTile assertion in debug)
- **network:** body-less requests go without Content-Type (Fastify answered 400 to POST /auth/verify, breaking login)

### Desempenho

- **viewer:** smooth photo swipe in room and album viewers
- profile-mode test (220-photo scroll frame timings, 50-photo upload) and the emulator numbers in the README

### Outras mudanças

- **release:** avisos de estilo não bloqueiam mais a publicação
- Add unit tests for portfolio domain and widgets
- **release:** obfuscated AAB/APK build, sizes, release keystore + Firebase SHA steps; CI formats test_driver
- **e2e:** full emulator flow passes (byte-for-byte downloads, album original, edited toggle, signature); gallery picker labels include the file name
- remove screenshots from the repo
- **e2e:** emulator flow against the local API (room, uploads, client selection, SHA-256 downloads, edited toggle, album PIN + original download, signature); screenshots off by default
- ignore local credential notes (*.local.md)
- FEATURES parity status (every item done or explained), API gaps for App Links and legacy photos
- site settings and album portfolio card done
- **albums:** tidy album download test
- flutter run sem argumentos funciona (flavor padrão prod, padrões de produção) e configurações do VS Code
