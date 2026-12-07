# SunSet Viewer — Registro de Mudanças (Changelog)

Todas as mudanças notáveis, novidades e correções de bugs do projeto **SunSet Viewer** estão documentadas neste arquivo.

---

## [0.9.14] — 2026-12-06

### 🔄 Sincronização Upstream Completa: Aurora v0.9.14
- **Interface Modular Personalizável**: Barras superior, inferior e laterais com blocos fixos, gavetas, blocos flutuantes, atalhos por bloco, troca de ícones/rótulos, predefinições prontas, além de salvar/carregar layouts em notecards no inventário.
- **NVIDIA DLSS, Ray Reconstruction, Frame Generation & Reflex**: Suporte completo ao NVIDIA DLSS (modos DLAA/qualidade e modelos K/L/M), Ray Reconstruction para sombras e iluminação com ray tracing, Geração de Quadros e NVIDIA Reflex para menor latência.
- **Animation Overrider (AO) Integrado & Nado**: AO nativo completo com múltiplos conjuntos, camadas (*layers*), pilhas (*stacks*), visualização prévia em 3D, importação de conjuntos do Legacy Viewer/Alchemy/notecards e sistema experimental de nado e caminhada sobre a água.
- **Atmosfera, Nevoeiro & Câmera**: Nevoeiro volumétrico e de altura configurável no clima, raios crepusculares do sol e da lua, desfoque de movimento (*motion blur*) na cena e no Diretor, além da barra `/zoffset` e comando de limite de FPS (`cmd fps`).
- **Busca por Área, Inspeção 3D & Fit Lab**: Nova janela de busca por área com faixas de distância, filtros por tipo/permissões/preço e impacto no terreno; janela **Inspecionar** para avatares e objetos com palco 3D e cálculo comparativo de complexidade; e **Laboratório de Ajuste (Fit Lab)** com manequins e detecção de *clipping*.
- **Inventário, Maya LiveMesh, Construção & Listas Legadas**: Abas múltiplas no inventário, histórico Desfazer/Refazer, Acesso Rápido fixável, agrupamento, envio rápido em 2048×2048, cópia de formato de prims, suporte ao **Aurora LiveMesh para Maya**, importação de listas e compartilhamento seguro de logs do Legacy Viewer, terminal de pagamento por aproximação, aviso de login sem criptografia (`http://`) e idiomas regionais `English (US/UK/AU)`.

### 🛡️ Exclusões Permanentes & Preservação dos Recursos SunSet Viewer
- **Precedência Absoluta do Combate & Hitbox SunSet**: Removido integralmente o overlay `O10` / `DebugView::avatar_hitboxes` (incluindo atualizações do `PR #5123` / `PR #4050`). Mantida exclusivamente a aba **Combate** do SunSet Viewer (`Page::Combat` com hitboxes 3D, raycast local, oclusão por objetos/terreno e presets de cores).
- **Preservação das Cores Individuais, Alcance, Dash & Temas**: Mantidos o submenu `Marcar cor` com precedência máxima no minimapa e hitboxes, textos flutuantes até **`192 m`** combinados (`128 m + 64 m`), alcance de visão **`8192 m`** + `/dd` + SpeedRez, movimentação **`100×`** + Dash (`Bridge v1.44` / `sunset-dash.bvh`), skins SunSet e isolamento total de perfis em `%APPDATA%\SunSet\SunSetViewer` e `%LOCALAPPDATA%\SunSet\SunSetViewer`.
- **Auto-Updater SunSet & Paridade de Traduções**: Excluída a verificação Ed25519 `.sig` (`PR #4632`), mantendo o updater SHA-256 + HTTPS apontando para `SunSet-Viewer/SunSet-Viewer`, e catálogos Fluent atualizados com **16.240 chaves** em paridade total entre `en`, `pt-BR`, `es`, `fr` e `ja`, sem nenhuma chave `dev-toolbox-o10`.

---

## [0.9.13] — 2026-11-24

### 🔄 Sincronização Upstream Completa: Aurora v0.9.13
- **Ray Tracing, Sombras Suaves & Curvatura Planetária**: Suporte opcional a Ray Tracing por hardware (*Deluxe (RT)* com sombras solares e locais traçadas, luz indireta, sondas GI e reflexos por ray tracing), além de sombras solares suaves e curvatura do planeta configurável em **Preferências › Gráficos**.
- **Interface, Câmera, Mini AO & Multi-Janelas**: Novo modo compacto para **Mini AO**, janelas e abas destacáveis para fora da janela principal, salvamento de posição exata da câmera (`controls-position`), opções de enquadramento e câmera fixa no posador, seleção independente de **Saída de voz**, correção de animação ociosa Bento e fechamento seguro de conversas de IM com chamada ativa.
- **Modo Foto, Blender Live & Construção**: Catálogo interativo de efeitos com favoritos no Modo Foto, visualização rápida (*Quick Look*), verificação de pesos de dobra e *Desfazer* no Blender Live, ambientes locais salvos por parcela, barra de faces com inversão/seleção total, salvar material PBR no inventário, filtros de inventário (`sem cópia`, `sem modificação`, `sem transferência`), desanexar e excluir itens vestidos, limite oficial de 60 camadas de roupa e atualizações de decodificação `aurora-j2k` / RLVa.

### 🛡️ Exclusões Permanentes & Preservação dos Recursos SunSet Viewer
- **Precedência Absoluta do Combate & Hitbox SunSet**: Removido integralmente o overlay `O10` / `DebugView::avatar_hitboxes` introduzido no `Aurora-Viewer#4050` (e seu toque em `#4470`). Permanece exclusivamente a aba **Combate** do SunSet Viewer (`Page::Combat` com ícone de espadas cruzadas, hitboxes 3D até `8192 m` / `128 m+`, raycast local, oclusão por objetos/terreno e presets de cores).
- **Preservação das Cores Individuais (`Marcar cor`)**: Submenu completo de marcação individual por avatar (9 cores predefinidas + seletor RGB `Cor personalizada...` + limpar individual/todos) preservado com precedência máxima sobre Contact Sets em hitboxes 3D, minimapa, listas de pessoas e placas de nome.
- **Textos Flutuantes (`llSetText`) Ampliados**: Sliders de alcance máximo e faixa de desvanecimento ampliados de `64 m / 32 m` para **`0–128 m`** (distância) e **`0.25–64 m`** (faixa suave), permitindo visibilidade e desvanecimento até **`192 m`** combinados em **Preferências › Gráficos**.
- **Alcance 8192 m, Dash 100×, Temas & Isolamento**: Mantidos draw distance até `8192 m` + SpeedRez + `/dd`, movimentação `100×` + Dash nativo (`Bridge v1.44` / `sunset-dash.bvh`), famílias de skins SunSet/Firestorm e isolamento total em `%APPDATA%\SunSet\SunSetViewer` e `%LOCALAPPDATA%\SunSet\SunSetViewer`.
- **Auto-Updater SunSet & Política Documentada de Sincronização**: Excluído o sistema de chaves Ed25519 do upstream (`PR #4632`), mantendo o updater SHA-256 + HTTPS no repositório `SunSet-Viewer/SunSet-Viewer`. Regras permanentes e testes mecânicos de não-regressão documentados em `AGENTS.md`, `docs/UPSTREAM_SYNC_POLICY.md`, `docs/HITBOX_E_CORES.md` e `sunset_tests.rs`.
- **Paridade Completa de Traduções**: Catálogos Fluent atualizados com **15.387 chaves** em paridade entre `en`, `pt-BR`, `es`, `fr` e `ja`, sem nenhuma chave `dev-toolbox-o10`.

---

## [0.9.12] — 2026-11-21

### 🔄 Sincronização Upstream Completa: Aurora v0.9.11 & v0.9.12
- **Phototools & Filtros de Mundo (95 LUTs)**: Nova janela **Phototools** com abas *Environment* e *General*, além de filtros de mundo e 95 LUTs nativos integrados (incluindo o pacote JuicyBomb).
- **Renderização, Áudio e Avatares**: Cache local de avatares durante o carregamento da região, escolha de origem do áudio e mídia pela câmera ou pelo avatar, nuvens volumétricas sem bordas em silhuetas, suavização em camadas com oclusão de ambiente, correções na redução de LOD de malha, glTF com rigging e importação de poses Alchemy.
- **Inventário, Chat e Permissões**: Busca e substituição no editor de notecards, edição de permissões de conteúdo para objetos aninhados, ordenação A–Z nas listas de ambiente, seleção de fontes do sistema por teclado e correções em links de trajes (HTTP 400), teleporte com classificação de conteúdo, gestos e relógio do grid.
- **15 Idiomas Embutidos & Segurança**: Ampliação para 15 idiomas empacotados no cliente e integração das correções de segurança e estabilidade de rede/mídia/LLSD do upstream.

### 🛡️ Preservação Integral dos Recursos Exclusivos SunSet Viewer
- **Combate SunSet**: Aba **Combate** com ícone de espadas cruzadas, hitboxes 3D até 128 m, diagnósticos de raycast local, bloqueio por objetos do cenário e desvanecimento suave de textos flutuantes.
- **Alcance 8192 m & Dash 100×**: Draw distance progressivo até 8192 m com SpeedRez e comando `/dd`, aliado à movimentação 100× e Dash nativo (`Bridge v1.44` / `sunset-dash.bvh`).
- **Temas, Marcadores e Isolamento de Dados**: Cores individuais para avatares, famílias de skins SunSet (escuras e claras) e esquemas clássicos, além do isolamento completo em `%APPDATA%\SunSet\SunSetViewer`, `%LOCALAPPDATA%\SunSet\SunSetViewer`, `SunSetViewerCache`, token do Blender Live e AUMID `SunSet.Viewer`.
- **Paridade e Ajustes `pt-BR` / `es`**: Catálogos com **15.173 chaves** em paridade com o inglês e correções de terminologia, atalhos de busca LSL, controles de gamepad, identidade do splash (`SunSet Viewer`) e unicidade em português e espanhol.

---

## [0.9.11] — 2026-11-16

### 🔄 Sincronização Upstream Completa: Aurora v0.9.10
- **Avatar Studio**: Ferramenta dedicada para captura e enquadramento de avatares com iluminação controlada, poses locais e geração limpa de miniaturas e retratos.
- **Câmera do Diretor (Director Camera)**: Gravação e reprodução de trajetórias de câmera com interpolação suave de keyframes para vídeos cinematográficos e machinimas.
- **Ambiente e Clima Personalizado (Weather & Environment)**: Suporte completo à customização de condições climáticas, iluminação de céu e água por parcela e região.
- **Controle por Joystick e Space Mouse**: Suporte nativo a controles analógicos de 6 eixos, gamepads e manche para navegação fluida em terra e voo.
- **Correções e Estabilidade do Motor Aurora**: Integração de dezenas de correções de bugs de travessia de regiões (crossing ask & portals), edição de IK de avatares, reprodução de mídia em lote, descarte de sombras em hardware AMD e estabilidade de rede.

### 🛡️ Preservação Integral dos Recursos Exclusivos SunSet Viewer
- **Alcance Visual Extremo (8192 m)**: Contrato de renderização e probe de longo alcance calibrado e validado em 8192 metros com SpeedRez acelerado.
- **Dash & Mobilidade Avançada**: Movimento nativo instantâneo por teclas rápidas (Shift / toque duplo W, A, S, D) e multiplicador de velocidade 100×.
- **Hitboxes 3D e Marcadores de Avatar**: Renderização de hitboxes e caixas delimitadoras até 128 m, com personalização individual de cores de avatares no mini-mapa, radar e placas de nome.
- **Localização 100% Atualizada**: Paridade absoluta de 14.329 chaves traduzidas em Português do Brasil (`pt-BR.ftl`) e Espanhol (`es.ftl`), incluindo todos os novos termos do Aurora v0.9.10.
- **Temas SunSet & Coexistência**: 6 paletas visuais exclusivas SunSet e isolamento total de diretórios (`SunSet\SunSetViewer`) coexistindo em harmonia com o Aurora oficial.

---

## [0.9.10] — 2026-11-15

### 📁 Isolamento Total de Dados (`SunSet\SunSetViewer`) e Coexistência com o Aurora Oficial
- **Diretórios Próprios do SunSet Viewer**: Configurações, contas salvas, histórico de conversas, skins, cache (`SunSetViewerCache`), media plugins e logs (`sunset-<pid>.log`) passam a ser armazenados exclusivamente em `%APPDATA%\SunSet\SunSetViewer\config` e `%LOCALAPPDATA%\SunSet\SunSetViewer\{cache,data}`, evitando conflitos de `settings.json`, chaves criptografadas de cache e credenciais ao manter o **Aurora Viewer Oficial** instalado no mesmo PC.
- **Migração Automática Única e Não Destrutiva**: Na primeira inicialização sem perfil próprio, o SunSet copia automaticamente as configurações existentes, contas, histórico, skins e `media-plugins` de `%APPDATA%\Aurora\AuroraViewer` / `%LOCALAPPDATA%\Aurora\AuroraViewer` sem alterar nem remover os arquivos do Aurora Oficial.
- **Desinstalador, Atualizador e Diagnóstico Isolados**: O atualizador e o desinstalador operam exclusivamente nas pastas `SunSet\SunSetViewer`, preservando integralmente os perfis e logs do Aurora Oficial.

---

## [0.9.9] — 2026-11-14

### 🌐 Localização Nativa em Espanhol (`es.ftl`)
- **Paridade Completa em Espanhol**: Catálogo completo `crates/aurora-i18n/locales/es.ftl` com **13.077 chaves** traduzidas e validadas em paridade absoluta com Inglês (`en.ftl`) e Português do Brasil (`pt-BR.ftl`).
- **Pacotes de Idioma e Sistema**: Atualizados os metadados de idioma para macOS (`es.lproj/InfoPlist.strings`) e Linux (`aurora-viewer.desktop`), além do verificador automático de catálogos (`aurora-i18n/tests/catalogs.rs`).

### 🎨 Temas e Esquemas de Skins SunSet (Preferências › Aparência)
- **Seletor de Família e Esquema ao Vivo**: Novo painel em **Preferências › Aparência** para alternar entre as famílias **Aurora** e **SunSet** com aplicação instantânea em tempo real e restauração rápida para Aurora.
- **6 Esquemas Exclusivos SunSet**: *Padrão (SunSet)*, *Rosa*, *Rosa Pastel*, *Violeta*, *Roxo* e *Lilás Claro*, integrados à paleta, fundos e widgets da interface.

### 💬 Textos Flutuantes (`llSetText`) e Combate 128 m
- **Distância e Desvanecimento de Textos Flutuantes**: Novos controles de alcance máximo (`0–128 m`) e faixa de desvanecimento suave (`1–64 m`) em **Preferências › Gráficos** e nas **Preferências Rápidas**.
- **Combate Até 128 m**: Alcance de exibição de hitboxes 3D e raycast de combate ampliado para até `128 m`.

---

## [0.9.8] — 2026-11-10

### 👗 Vitrine de Trajes, Retratos Automáticos e Foto HD (Aurora v0.9.6 Final)
- **Retratos Automáticos de Trajes (Auto Portrait)**: Enquadramento inteligente por ossos do avatar (corpo inteiro, busto e rosto), poses locais de estúdio e iluminação dedicada sem afetar a visão dos demais residentes.
- **Retratos em Lote (Batch Portraits)**: Geração sequencial automatizada de retratos para todos os trajes do inventário sem imagem a partir da Vitrine de Trajes.
- **Foto HD Opcional para Trajes**: Suporte a texturas em alta resolução (512×512 ou 1024×1024) salvas na pasta do traje além da miniatura gratuita (256×256).

### 📸 65 Looks de Foto Embutidos e Aprimoramentos no Poser
- **LUTs por Czar Fenris e Nanner Pudding**: 65 tabelas de cores 3D (20 do Czar Fenris e 45 do Nanner Pudding) integradas e comprimidas nativamente no executável.
- **Importação Múltipla de LUTs**: Suporte à seleção e importação de múltiplos arquivos `.cube` simultâneos.
- **Poser com Profundidade de Campo (DoF)**: O editor de poses agora preserva o desfoque de profundidade de campo configurado no modo de fotografia.

### 🎮 Renderização, GPU e Controles
- **Tipos de Renderização (Advanced › Rendering Types)**: Menu com alternância rápida para Terreno, Água, Céu, Nuvens, Objetos, Avatares, Animesh, Árvores, Grama e Partículas com atalhos de teclado dedicados no padrão do visualizador clássico.
- **Correção para AMD Radeon RX 9000 (RDNA 4)**: Eliminação de travamentos de GPU (TDR/device lost) nas sombras de contato através de shader sem dependência de workgroup memory.
- **Freio com Barra de Espaço**: Tecla `Espaço` interrompe o movimento do avatar imediatamente no solo ou no ar.
- **Confirmações de Inventário com Teclado**: Teclas `Enter` e `Tab` agora respondem diretamente aos diálogos de exclusão de itens e esvaziamento da lixeira.
- **Proteção de Região/Propriedade**: Diálogo de confirmação para alterações de acesso que enviem residentes de volta para casa.

### 📦 Instalador Windows MSI e Atualizador Automático
- **Diretório Customizável de Instalação no MSI**: O instalador oficial Windows agora permite selecionar qualquer pasta de destino (`WixUI_InstallDir`).
- **Elevação UAC Transparente via `%TEMP%`**: O atualizador executa a instalação a partir do diretório temporário do usuário, garantindo elevação segura de privilégios administrativos.

### 🌐 Localização e Não-Regressão
- **Paridade Total em Português (`pt-BR.ftl`)**: 169 novas chaves traduzidas e validadas, com 100% de paridade em relação ao inglês.
- **12 Testes Unitários de Não-Regressão**: Suíte automatizada validando permanentemente todos os recursos exclusivos do SunSet e a base 0.9.6.

---

## [0.9.7] — 2026-11-10

### 🧪 Suíte de Testes Unitários de Não-Regressão SunSet
- **11 Testes Unitários Automatizados**: Implementada a suíte `crates/aurora-viewer/src/sunset_tests.rs` validando permanentemente contra regressões:
  - Alcance visual estendido até 8.192m e sanitização (`Settings::sanitized`).
  - Escalonamento progressivo do SpeedRez (`Stepping`) até 8.192m.
  - Controle de movimento e voo com multiplicadores de até 100x.
  - Janela de Dash instantâneo, atalhos de Mouselook (tecla `E` e botão do meio) e física do Aurora LSL Bridge v1.42.
  - Caixas de colisão 3D de combate (`CombatSettings`) e oclusão de raycast por terreno/objetos de cena.
  - Presença da página de preferências de Combate (`Page::Combat` em `Page::ALL`).
  - Precedência de cores individuais de residentes (`avatar_marks`) sobre Contact Sets no Minimapa e Hitboxes 3D.
  - Localização 100% nativa em Português do Brasil com paridade absoluta (0 chaves ausentes em relação ao `en.ftl`).
  - Integridade da identidade visual SunSet (logo `assets/branding/sunset-logo.png` e metadados).
  - Preservação da infraestrutura CI/CD (runner macOS ARM64 `macos-15` e símbolos PDB do Windows).

### 🌌 Sincronização Upstream Aurora-Viewer v0.9.5 & v0.9.6
- **Céu Noturno e Via Láctea (Milky Way)**: Renderização realista da Via Láctea integrada ao pipeline de renderização estelar com catálogo Tycho-2.
- **Vitrine de Trajes (Outfit Showcase)**: Nova janela e fluxo para inspecionar, pré-visualizar e gerenciar trajes e anexos diretamente pelo inventário.
- **Rastreador de Regiões (Region Tracker)**: Monitoramento em segundo plano do status operacional e lotação de regiões favoritas (`Mundo › Rastreador de região`).
- **Aprimoramentos de Renderização Alfa**: Nova ordenação de transparência alfa reduzindo artefatos em camadas de roupas, cabelos e vegetação.
- **Encaixe de Terreno (Terrain Snapping)**: Ferramenta aprimorada para alinhamento e ancoragem de prims ao relevo da parcela.
- **Chat e Emojis**: Suporte a emojis recentes, favoritos, atalho `Alt+Enter` para `(( OOC ))` e histórico de GIFs.
- **Gerenciamento de Memória de Áudio**: Implementado algoritmo LRU com liberação dinâmica de clipes de áudio não utilizados (`SoundClip` cache eviction).

### 🚀 Desbloqueio e Aceleração do Multiplicador de Velocidade (até 100x)
- **Correção da Barreira de 5x**: Resolvida a falha onde a velocidade do avatar não aumentava acima de 5x. O parser de telemetria do bridge (`Ack::parse`) rejeitava respostas com velocidade alvo superior a 2.565 cm/s (`5.13 m/s * 5`), o que causava perda de pacotes e desativação do motor pelo watchdog. O limite foi ampliado para suportar velocidades de até 1.000.000 cm/s.
- **Ampliação do Limite de 20x para 100x**: O multiplicador de velocidade agora permite valores de **1.0x até 100.0x**, com a adição dos botões de predefinição rápida **`50x`** e **`100x`** no painel `Movimento & Dash` e ajuste fino via slider/drag.
- **Atualização do Script Aurora LSL Bridge para v1.42**:
  - Rampa de aceleração dinâmica proporcional à velocidade solicitada, eliminando a lentidão para atingir altas velocidades.
  - Aumento da força máxima de empuxo (até 6.000 m/s²) para superar a resistência do arrasto físico imposta pelo Havok em solo.
  - Tolerância adaptativa a desníveis e relevo do terreno no eixo Z, evitando cancelamentos indevidos de corrida ao cruzar pequenas inclinações.
  - Suporte a curvas suaves com ângulo de até 45° sem zerar bruscamente a velocidade acumulada.
- **Paridade em Voo Assistido**: O multiplicador de velocidade de voo assistido (`fly_multiplier`) agora também escala até 100x tanto no painel `Movimento & Dash` quanto no floater de movimento nativo.

### 👁️ Alcance Visual Desbloqueado até 8.192m e SpeedRez
- **Progressive Draw Distance (SpeedRez)**: Início dinâmico em 32m com duplicação gradual até a distância configurada, com teto de até 8.192m (`dd 5000+` no chat local e slider de preferências).

### 📚 Documentação Técnica Criada e Atualizada
- **Checklist Definitivo de Release**: Guia passo a passo em [`docs/CHECKLIST_RELEASE.md`](docs/CHECKLIST_RELEASE.md).
- **Controle de Movimento e Dash**: Guia completo em [`docs/MOVEMENT_DASH.md`](docs/MOVEMENT_DASH.md).
- **Distância de Visão Estendida**: Guia em [`docs/DRAW_DISTANCE.md`](docs/DRAW_DISTANCE.md).
- **Hitboxes 3D e Cores Individuais**: Guia em [`docs/HITBOX_E_CORES.md`](docs/HITBOX_E_CORES.md).
- **Arquitetura da Versão 0.9.7**: Detalhamento em [`docs/ATUALIZACAO_V0.9.7.md`](docs/ATUALIZACAO_V0.9.7.md).

---

## [0.9.6] — 2026-11-08

### 🎨 Marcador de Cores Individual para Contatos (Estilo Firestorm)
- **Menu de Contexto de Avatar**: Adicionado o submenu `Marcar cor` com paleta rápida de cores e seletor personalizado RGB/HSV completo para destacar qualquer avatar individualmente pelo botão direito.
- **Sobreposição e Precedência de Cores**: A cor individual marcada tem prioridade sobre as cores de predefinição herdadas de conjuntos de contatos (Contact Sets), aplicando-se aos hitboxes de combate 3D, pontos do minimapa e listas de pessoas/nomes.
- **Restauração Dinâmica**: Opção `Limpar cor` para restaurar imediatamente o avatar à cor predefinida do seu conjunto de contatos (ou padrão do sistema).
- **Persistência Entre Sessões**: As marcações individuais de cor de avatares são salvas automaticamente em `settings.json` e restauradas em cada inicialização.
- **Localização Multilíngue**: Suporte completo às novas opções nos idiomas Português do Brasil (`pt-BR`), Inglês (`en`), Francês (`fr`) e Japonês (`ja`).

---

## [0.9.5] — 2026-11-08

### ⚡ Novo Sistema Nativo de Movimento & Dash Instantâneo
- **Painel Flutuante Dedicado**: Adicionada a janela `Controle de Movimento & Dash`, acessível via menu superior (`Mundo` -> `Controle de Movimento & Dash`) ou pelo chat (`/dash menu`).
- **Salto Instantâneo (Dash)**: Permite saltar distâncias predefinidas (25m, 50m, 100m, 200m, 500m) ou qualquer metragem personalizada instantaneamente via comando `/dash <metros>` ou botão no painel.
- **Atalhos no Mouselook**: Pressione a tecla **`E`** ou dê um **clique com o botão do meio do mouse** na visão em primeira pessoa para disparar um dash em direção à mira.
- **Multiplicador de Velocidade de Movimento**: Controle preciso da velocidade de corrida e voo (1x até 20x), com ativação automática ao se mover e reset seguro instantâneo ao desligar o sistema ou retornar para 1x.

### 🌐 Correções de Localização (pt-BR)
- **Mouse**: Substituídas as ocorrências de "Rato" por **"Mouse"** em toda a interface de preferências, atalhos de controle e cabeçalhos de configuração ("Mouse e teclado", "Mouse para trás", seção "MOUSE").

### 👁️ Alcance Visual Desbloqueado (Draw Distance)
- **Extensão de Draw Distance**: Desbloqueado o limite máximo de alcance de renderização de até **8.192 metros** via comando `dd` no chat e no protocolo de rede `AgentUpdate`.

---

## [0.9.4] — 2026-11-07

### 🌐 Melhorias e Correções na Localização em Português do Brasil (pt-BR)
- **Menu de Anexos**: Corrigida a tradução de `Detach from yourself` de "Desapegue-se de você mesmo" para **"Desanexar de você"**.
- **Itens em Uso**: Corrigida a tradução de `Worn` de "Desgastado" para **"Em uso"** (aba do inventário, etiquetas e filtros) e botão `Take off` para **"Tirar"**.
- **Alternância de Corrida e Atalhos**: Corrigido `Always run` de "Always run: Ativado / Desativado" para **"Sempre correr: Ativado / Desativado"**.
- **Correções de Tradução Literal**:
  - Tecla Esc: Corrigido de "A fuga é cancelada" / "Fuga" para **"Pressione Esc para cancelar."** e **"Esc"**.
  - Contatos: Corrigido `Calling card` de "Cartão telefônico" para **"Cartão de visita"**.
  - Região/Terreno: Corrigido `Bake the terrain` de "Assar o terreno" para **"Fixar o terreno"**.
  - Contexto de Inventário: `Find all links` corrigido de "Find Todos links" para **"Localizar todos os links"**.
  - Mover pastas: Corrigido `Move to…` de "Mude para…" para **"Mover para…"**.
  - Câmera: `Cannot focus: too close` corrigido de "Cannot focus: too Fechar" para **"Não é possível focar: muito próximo"**.
- **Mensagens do Sistema e Chat**: Traduzidas notificações de transações L$, alertas de amigos online/offline, diálogos de terreno e mensagens de sistema que estavam em inglês.

---

## [0.9.3] — 2026-11-06

Esta versão marca a consolidação do **SunSet Viewer** como um projeto independente derivado do Aurora Viewer, incorporando as novidades do Aurora v0.9.3 (incluindo FSR 3.1), preservando o sistema proprietário de combate, introduzindo o novo sistema autônomo de auto-atualização e entregando 100% de suporte nativo ao Português do Brasil (pt-BR).

### 🚀 Principais Novidades (Features)

#### 1. Desvinculação e Nova Identidade (SunSet Viewer)
- **Repositório Independente**: Todas as URLs, feeds de atualização, issue trackers e links de documentação foram remapeados para `https://github.com/SunSet-Viewer/SunSet-Viewer`.
- **Ferramentas de Desenvolvimento**: Criado o script mestre `sunset-tools.cmd` no root do projeto (removido `aurora-tools.cmd`).
- **Conformidade de Licença**: Preservadas todas as licenças de código aberto (GPLv3) e atribuições de direitos autorais a Linden Lab e autores do Aurora em `NOTICE.md` e `LICENSE`.

#### 2. Sincronização Upstream (Aurora v0.9.3)
- **AMD FidelityFX Super Resolution (FSR 3.1)**:
  - Adicionado pipeline FSR 3.1 com shaders nativos em WGSL (`crates/aurora-render/src/fsr.rs` e `crates/aurora-render/src/shaders/fsr/`).
  - Upscaling de alta fidelidade e redução de carga na GPU em resoluções altas.
- **Aceleração e Otimização de Cena**:
  - `PickIndex`: Otimizada a seleção espacial excluindo malhas com rigging para evitar sobrecarga de CPU (`crates/aurora-viewer/src/scene/hover.rs`).
  - Cache de candidatos e nova lógica de cálculo de raio de hover.
- **Rede e Sessão**:
  - Reconciliados campos `owner_id` em diálogos de script (`NetEvent::ScriptDialog`), `critical_required` no login e novas permissões de grupo.

#### 3. Sistema de Combate SunSet Preservado
- **Módulo de Combate em Tempo Real**:
  - Código customizado preservado integralmente em `crates/aurora-viewer/src/scene/combat.rs`.
  - Detecção local de hitboxes e cálculo de raycast do centro da tela para armas e combate.
  - Opções dedicadas nas preferências do visualizador para diagnóstico de mira e combate.
  - Todos os testes de unidade de combate validados com sucesso (`scene::combat::tests`).

#### 4. Auto-Update Nativo e Resiliente
- **Feed do GitHub Releases**:
  - Configurado para consultar diretamente a API de releases de `SunSet-Viewer/SunSet-Viewer` (`crates/aurora-updater/src/feed.rs`).
- **Políticas e Metadados**:
  - Suporte a `sunset-update-policy.json` e `aurora-update-policy.json`.
  - Suporte a `sunset-install.json` e argumentos `--sunset-update-helper`.
- **Instalação Atômica**:
  - Swap de diretório com segurança transacional via helper externo, verificação estrita de hash SHA-256 e rollback automático em caso de erro.
  - Polling em segundo plano periódico e inteligente (com cabeçalhos `ETag` para economia de banda).

#### 5. Localização Completa em Português do Brasil (100% pt-BR)
- **12.659 Chaves e Seletores Traduzidos**:
  - Catálogo `crates/aurora-i18n/locales/pt-BR.ftl` com 100% de paridade de chaves em relação ao `en.ftl`.
  - Paridade estrita de variáveis Fluent (`{ $count }`, `{ $name }`, `{ $duration }`, etc.).
- **Terminologia Second Life Padronizada**:
  - Ajustados todos os jargões para o vocabulário oficial do Second Life:
    - Câmera: *Panorâmica* (corrigido de "Panela"), *Rolagem* (corrigido de "Role"), *Órbita*, *Mouselook*, *Objeto*.
    - Navegação: *Dock* (corrigido de "banco dos réus"), *Lixeira*, *Inventário*, *Pontos de referência (Landmarks)*.
    - Marca: *SunSet* (corrigido de "Pôr do sol" na aba de preferências e telas de login).
    - Conteúdo: *Scripts* (corrigido de "roteiros"), *Malhas/Mesh*, *Rigged*, *Prims*, *Rez*, *L$*.
  - Eliminação completa de frases híbridas em inglês (como *"Only Amigos and Grupos"*, *"Changes Aplicar"*, *"Modified Configurações"*).
- **Ajustes de Layout e Interface**:
  - Aba de configurações modificadas renomeada para **Modificadas** para evitar truncamento no menu lateral.
  - Rótulos dos botões da câmera simplificados para **Objeto** e **Mouselook**, eliminando colisão visual de texto.

---

### 🐛 Correções de Bugs (Bug Fixes)

1. **Sobreposição de Letras e Textos nos Botões da Câmera**:
   - **Problema**: Os botões "Visualização de objeto" e "Visão em primeira pessoa" excediam a largura de ~90px do `ButtonGrid`, fazendo seus textos colidirem e ficarem ilegíveis.
   - **Correção**:
     - Simplificados os textos para os termos padrão do Second Life: `Objeto` e `Mouselook`.
     - Adicionado recorte estrito (`with_clip_rect(rect)`) no renderizador `action_button_keyed` em `crates/aurora-viewer/src/ui/widgets.rs`, impedindo qualquer texto de vazar para botões adjacentes.

2. **Termos Traduzidos Erroneamente por Scripts Legados**:
   - **Problema**: O termo `controls-pan` (pan da câmera) foi traduzido como "Panela", `ui-options-aurora` traduzido como "Pôr do sol", e o dock traduzido como "banco dos réus".
   - **Correção**: Corrigidos para `Panorâmica`, `SunSet` e `Dock`.

3. **Frases Híbridas Inglês/Português nas Preferências**:
   - **Problema**: Substituições ingênuas de palavras isoladas geraram frases como *"Only Amigos and Grupos know I'm online"*, *"Open email notification Configurações"* e *"Changes Aplicar immediately"*.
   - **Correção**: Reescritas e retraduzidas 976 linhas para português natural brasileiro em conformidade com as regras gramaticais e de contexto.

4. **Duplicação de Seletores Fluent em Malhas e Animações**:
   - **Problema**: As linhas `import-mesh-info` e `import-animation-info` continham seletores duplicados (`{ $models -> { $models ->`), quebrando o parser do `fluent-syntax`.
   - **Correção**: Sintaxe Fluent restabelecida perfeitamente em ambas as entradas.

5. **Falha de Escape `\u` em Regex de Tradução**:
   - **Problema**: Strings contendo quebras de linha (`\u000A`) disparavam erro de template no `re.sub` do Python.
   - **Correção**: Substituído por chamada via função lambda `patt.sub(lambda _, p=ph: p, restored)`.

6. **Esgotamento de Memória (OOM) Durante a Compilação**:
   - **Problema**: Compilações paralelas de crates pesadas (`aurora-viewer`, `wgpu`, shaders) podiam estourar a RAM do host (`STATUS_STACK_BUFFER_OVERRUN`).
   - **Correção**: Scripts de release e ferramentas configurados para limitar estritamente a concorrência a 2 threads (`cargo build -j 2`).

7. **Suporte a Builds Locais nos Scripts de Empacotamento**:
   - **Problema**: O script `scripts/build-release.ps1` buscava sempre `origin/main` remoto, impedindo compilar commits locais antes do push.
   - **Correção**: Adicionada a flag `-Local` ao `scripts/build-release.ps1`.

---

### 📦 Artefatos de Release Gerados

- **Executável Standalone**: `RELEASE/SunSet-Viewer/SunSet-Viewer.exe` (177 MB, otimizado para produção).
- **Pacote Portátil**: `RELEASE/SunSet-Viewer-v0.9.3-windows-x64.zip` (73.7 MB, pronto para distribuição).
- **Símbolos de Depuração**: `RELEASE/src/target/release/SunSet_Viewer.pdb` (411 MB, para triagem de crashes).
- **Metadados de Instalação**: `sunset-install.json` e `version.txt` gerados e validados.

