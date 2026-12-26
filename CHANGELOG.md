# Changelog — Photo Mobile

## 0.1.183 — 26/12/2026

### Novidades

- **portfolio:** esconder e excluir seções de fotos pela lista
- **portfolio:** assinatura em um lugar só, capa em carrossel e aviso de seção escondida
- **design:** avisos ganham o X para fechar
- **notificacoes:** sem a opção de novo agendamento pelo site
- **agenda:** só o estúdio agenda; envio ao cliente, exclusão e link dos dias livres
- **portfolio:** dias livres no site e página do agendamento

### Correções

- **portfolio:** texto do menu em linha própria, sem quebrar palavras
- **design:** aviso com botão some sozinho e não cobre a próxima tela
- **portfolio:** regras da disponibilidade legíveis e textos mais curtos

### Outras mudanças

- criador de GIF espera o arquivo em vez de um tempo fixo
- agenda do estúdio, disponibilidade e página do agendamento
- agenda do estúdio, dias livres e página do agendamento

## 0.1.170 — 25/12/2026

### Novidades

- **notificações:** aviso de ensaio sem valor e links do app abrem a tela certa
- **faturamento:** ensaios sem valor lançado e previsto na agenda
- **agenda:** pedidos dos clientes, confirmação, histórico e link do cliente

### Correções

- **agenda:** ajustes conferidos com a API real dos pedidos
- **agenda:** textos do prazo do pedido e aviso com o app aberto não descarta formulário

### Outras mudanças

- segunda parte da agenda
- pedidos, lançamento, histórico e links do app

## 0.1.160 — 25/12/2026

### Novidades

- tela Atualizações com a lista do que mudou em cada versão

## 0.1.159 — 25/12/2026

### Novidades

- botão Verificar atualizações em Mais

## 0.1.158 — 25/12/2026

### Novidades

- **notificações:** avisos da agenda, horário da manhã e abertura do agendamento ou do dia
- **painel, mais:** próximos ensaios, Agenda e Faturamento só para quem tem o recurso
- **faturamento:** lançamentos, totais e gráficos de meses e anos
- **agenda:** mês, dia, próximos, agendamento, disponibilidade, bloqueios e link para clientes
- **agenda, faturamento:** modelos e repositórios do contrato
- **recursos:** acesso por conta com GET /me/recursos e saída tranquila no RECURSO_INDISPONIVEL
- **design:** seletores de data, hora e mês, aviso, etiqueta e proteção de formulário
- **core:** datas do estúdio em UTC-3, dinheiro em centavos, telefone, requestId e ações de link

### Correções

- **agenda, faturamento:** relógio único do estúdio e textos em uma linha com fonte grande

### Outras mudanças

- Agenda, Faturamento e recursos em FEATURES e API_MAP
- **agenda, faturamento:** fluxos, acesso, fusos, layout e servidor de mentira do contrato

## 0.1.146 — 23/12/2026

### Novidades

- **textos:** exemplos e nomes de reserva neutros no lugar do nome da fotógrafa
- **site:** "Meu site" em Mais e links montados com o endereço de cada fotógrafo (GET /me/tenant)
- **envios:** fila em espera enquanto a conta está em análise e retomada após a aprovação
- **auth:** conta em análise (403 CONTA_INATIVA) mantém o login e mostra só "Cadastro em análise"

### Outras mudanças

- conta em análise, Meu site e links por fotógrafo
- **site:** leitura do tenant, troca de conta, links e tela Meu site
- como o app em produção (9fd21fa) reage ao 403 CONTA_INATIVA

## 0.1.138 — 22/12/2026

### Novidades

- **portfolio:** "Destaque do cartão" no editor de pacote (efeito animado, selo, cor e tamanho)
- **portfolio:** destaque do cartão "Mais procurado" nos dados (highlightStyle)
- **portfolio:** "Assinatura manuscrita" no Encerramento (primeiro nome, texto ou não mostrar)
- **portfolio:** assinatura manuscrita do encerramento nos dados (closing.signature)

### Correções

- **portfolio:** barra "Salvar" sem AnimatedSize com animações reduzidas

## 0.1.133 — 22/12/2026

### Novidades

- **images:** BlurHash das fotos de álbum e portfólio sob o esqueleto; prévia da sala sem brilho sobre a miniatura
- **images:** esqueleto com brilho (shimmer) e BlurHash enquanto a foto carrega, com fade-in
- **upload:** indicador "Enviando para N destinos" acima da navegação e conjunto no nome do destino
- **upload:** "Envios" agrupado por destino (progresso, tempo restante, status e ações por álbum/sala)
- **upload:** fila justa entre destinos (round-robin + teto por destino) e mais fotos em paralelo (4, de 2 a 6)
- **upload:** limites compartilhados de preparo (2 fotos) e de partes em voo (12) + rede móvel no monitor

## 0.1.127 — 22/12/2026

### Novidades

- **activity:** tela Registro de atividades (lista estilo log, detalhes ao tocar, filtros, Ao vivo, compartilhar .txt e copiar) no menu Mais
- **activity:** cubit do registro com filtros, paginação por cursor e atualização ao vivo a cada 10 s (pausa em segundo plano)
- **activity:** registro de atividades do servidor (GET /me/activity e /me/activity.txt) com leitura tolerante e filtros de período, nível, área e busca
- **network:** app se identifica em toda chamada à API (X-Client, X-Client-Version, X-Client-Screen com a tela atual do go_router)

### Outras mudanças

- **activity:** tela (lista, expandir, filtros, busca com espera, ao vivo, compartilhar/copiar, vazio, erro, 404, 360×640 a 150 %, acessibilidade)
- **activity:** cubit (filtros, resposta antiga descartada, paginação, ao vivo com relógio e timer falsos, pausa/retomada)
- **activity:** leitura do registro (completo, mínimo, campos desconhecidos, itens quebrados, 404, parâmetros da busca, .txt)
- **network:** cabeçalhos X-Client-* (versão, tela atual, limpeza da tela, cabeçalhos existentes mantidos, buildDio, rastreio do go_router)

## 0.1.119 — 22/12/2026

### Correções

- **upload:** portfólio deixa reenviar uma foto já enviada antes (não fica mais "Já enviada")

## 0.1.118 — 22/12/2026

### Novidades

- **upload:** seletor de fotos com as mais recentes primeiro e seleção arrastando o dedo

### Correções

- **portfolio:** ajustes de lint no endereço próprio de cada seção

### Outras mudanças

- **portfolio:** endereço próprio de cada seção (leitura com e sem slug/url, slugify, validação local, PUT só com o slug renomeado, renomear com sucesso / INVALID_SLUG / SLUG_TAKEN voltando atrás, linhas com endereço, copiar/compartilhar/abrir, folha de edição com erro do servidor, seção escondida, API antiga sem endereço, Compartilhar seção na barra do editor)

## 0.1.115 — 20/12/2026

### Novidades

- **portfolio:** add slug functionality for section addresses

## 0.1.114 — 18/12/2026

### Novidades

- **portfolio:** Estilo → Cores em lista por parte, com uma tela para cada cor
- **portfolio:** cor própria para cada parte do site no domínio e nos dados

### Outras mudanças

- limita a memória do Gradle no GitHub (build de release morria sem memória, código 143)
- **portfolio:** cores por parte (14 chaves com e sem a API nova, derivação local, linhas sem mudar os botões, cubit por chave) e a tela nova de Cores (grupos, tela da parte com prévia, salvar e usar a cor da paleta, API antiga só com 7, sem estouro em 360×640 a 1,5×)
- libera espaço em disco no runner antes do build Android e gera o APK de debug só para arm64

## 0.1.109 — 17/12/2026

### Novidades

- **portfolio:** Estilo → Letras com fonte por parte (Títulos, Textos, Assinatura) e a folha Trocar
- **portfolio:** cubits das fontes (busca no Google Fonts com espera e páginas, adicionar/enviar/excluir com validação, papel no Estilo com volta em erro), carregador de fontes em tempo real e navegador do Google Fonts
- **portfolio:** fontes próprias no domínio e nos dados (style.fonts, fontLibrary, limite de envio, catálogo do Google Fonts, envio de arquivo, exclusão e regras de URL do navegador do Google Fonts)
- **core:** sendBytes com Content-Type e query próprios e códigos de erro das fontes

### Outras mudanças

- **portfolio:** fontes próprias (JSON com e sem style.fonts, chamadas do repositório, URLs do Google Fonts, cubits com espera, páginas e volta em erro, carregador) e telas (cartões, abas, busca, envio, exclusão em uso, navegador com WebView falsa)
- **portfolio:** dart format no código das fontes

## 0.1.103 — 17/12/2026

### Novidades

- **portfolio:** Estilo → Cores com paletas prontas (mini página), Suas cores (seletor HSV, sugestões e código), Onde cada cor aparece e selos de leitura
- **portfolio:** cubit do Estilo salva cores (otimista com volta em erro, digitação com espera de 400 ms, padrão por cor, restaurar tudo, tema mantendo ou trocando as cores)
- **portfolio:** cores do site no domínio (chaves, hex, contraste WCAG), style.colors/resolvedColors lidos com segurança e 5 temas novos (Pérola, Terracota, Oceano, Grafite, Lavanda)

### Correções

- **portfolio:** as 10 paletas com as cores exatas do site (docs/PORTFOLIO-API.md)

### Outras mudanças

- **portfolio:** cores personalizadas (hex, contraste, JSON, corpos do PUT, cubit com espera) e telas (paletas, manter cores, linhas, destaque no desenho, selos)

## 0.1.98 — 17/12/2026

### Novidades

- **gif:** tela Criador de GIFs (vídeo ou GIF pronto, ajustes, progresso com cancelar, resultado com salvar, compartilhar e usar no portfólio) e rota /portfolio/gif?destino=
- **gif:** canal nativo photoshare/video_frames (MediaMetadataRetriever OPTION_CLOSEST no Android, AVAssetImageGenerator sem tolerância no iOS)
- **gif:** conversão de vídeo em GIF no aparelho (quadros exatos, recorte, velocidade, bumerangue, estimativa e Caber no limite) com package:image em isolate
- **portfolio:** "Criar GIF de um vídeo" ao lado das fotos da capa e das seções
- **portfolio:** Estrutura da página (arrastar, setas, mover para o início/fim, restaurar ordem padrão, mostrar/esconder, menu) e blocos personalizados com editor por tipo
- **portfolio:** Estilo em grupos (Cores, Letras, Botões e cantos, Espaçamento, Cabeçalho e capa, Movimento) com miniaturas das novas opções
- **portfolio:** Pré-visualizar em todas as telas do editor, "Ver como ficou" abre o site no bloco salvo e alternância celular/tablet
- **portfolio:** GIFs animados nas grades do editor com selo "GIF" (animatedUrl com o token só para a API; volta à miniatura)
- **portfolio:** Estilo salva as novas opções (botões, cantos, espaçamento, cabeçalho e capa); testes do editor para estrutura e blocos
- **portfolio:** editor reordena e liga/desliga blocos da página (otimista com volta no erro), CRUD de blocos personalizados e âncora do bloco salvo
- **portfolio:** dados da estrutura da página, blocos personalizados, novas opções de estilo e GIF nas fotos (contrato lido de forma defensiva)
- **upload:** GIF animado só para o portfólio (até 4 MB) e destino de envio de um bloco (slot block)
- **portfolio:** telas Depoimentos, Como funciona e Perguntas; menu na ordem do site e atalho Pré-visualizar no aviso de salvo
- **portfolio:** editor dos blocos de lista no cubit (cabeçalho, itens, ordem) e textos
- **portfolio:** dados de Depoimentos, Como funciona e Perguntas frequentes (contrato espelhando o de serviços)
- **portfolio:** Valores vira "Serviços" (Experiências e serviços no site)
- **portfolio:** nova identidade padrão no Estilo (Clássico marfim/ônix/dourado champagne, Elegante com Cormorant Garamond)
- **upload:** destino de envio da foto de um depoimento (slot testimonial)

### Outras mudanças

- **gif:** ajustes de lint nos testes do Criador de GIFs
- **gif:** cubit, conversão em lotes com cancelar, telas do Criador de GIFs (opções, progresso, resultado, destino no portfólio)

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
