# App_Dev_Status

---

## 1. Projeto

Stoppy é uma aplicação mobile competitiva baseada em precisão e timing, onde jogadores competem em ligas semanais e torneios knockout.

### Características principais:

* Gameplay baseado em skill (não pay-to-win)
* Liga semanal com divisões progressivas
* Torneios knockout 1vs1
* Economia interna com Game Points (GP)
* Sistema de progressão dinâmica de dificuldade
* Sistema de ranking global
* Sistema anti-cheat robusto (planeado)
* Compatibilidade cross-platform (iOS e Android)

---

## 2. Guia de Estilo

### Linguagem

* Código em inglês
* Documentação em inglês

### Convenções

* Classes: PascalCase
* Variáveis: camelCase
* Ficheiros: snake_case

### Estrutura de código

* Separação clara entre UI e lógica
* Game Engine isolado da UI
* Código modular e reutilizável

### Comentários

* Obrigatórios em:

  * lógica do Game Engine
  * cálculos de pontuação
  * regras de liga
  * qualquer lógica não trivial

---

## 3. Comandos

### Setup

```bash
flutter pub get
```

### Desenvolvimento

```bash
flutter run
```

### Build

```bash
flutter build apk
flutter build ios
```

### Testes

```bash
flutter test
```

---

## 4. Estrutura do Projeto

Estrutura alvo:

/lib
/core
/constants
/utils
/services

/features
/game
/auth
/league
/knockout
/profile

/shared
/widgets

main.dart

/docs
Game_Rules.md
Architecture.md
App_Dev_Status.md

---

## 5. Decisões Técnicas

### Frontend

* Flutter (Dart)

### Backend

* A definir (Firebase vs custom)

### Base de Dados

* A definir

### State Management

* Preferência: Riverpod

---

## 6. Notas Importantes

* O Game Engine será desenvolvido antes do backend
* Toda a lógica crítica deve ser validada no backend (futuro)
* Cliente não é confiável (anti-cheat)
* Todas as regras estão definidas em `Game_Rules.md`

---

## 7. Plano por Sessões

---

### Fase 0 — Setup

#### Sessão 1: Setup inicial

🎯 Objetivo:
Ter o projeto Flutter a correr em iOS e Android

📦 Entregáveis:

* Projeto criado
* App a correr em iOS Simulator
* App a correr em Android Emulator

🛠️ Tarefas:

* Instalar Flutter
* Verificar com `flutter doctor`
* Criar projeto `stoppy_app`
* Abrir no Android Studio
* Configurar simuladores
* Executar app

✅ Critério de conclusão:

* App default corre em ambos dispositivos

---

#### Sessão 2: Estrutura base + documentação

🎯 Objetivo:
Organizar projeto e preparar base para desenvolvimento

📦 Entregáveis:

* Estrutura de pastas criada
* Documentação inicial completa

🛠️ Tarefas:

* Criar pastas `/core`, `/features`, `/shared`
* Criar pasta `/docs`
* Criar:

  * Game_Rules.md
  * Architecture.md
  * App_Dev_Status.md
* Commit inicial

✅ Critério de conclusão:

* Projeto organizado e documentado

---

### Fase 1 — Game Engine

#### Sessão 3: Render base do jogo

🎯 Objetivo:
Renderizar os elementos principais do jogo

📦 Entregáveis:

* Círculo, bola, safe zone e target visíveis

🛠️ Tarefas:

* Criar GameScreen
* Implementar CustomPainter
* Desenhar elementos base
* Criar animação da bola

✅ Done quando:

* Bola se move no círculo

---

#### Sessão 4: Colisão e validação

🎯 Objetivo:
Detectar interações da bola

🛠️ Tarefas:

* Calcular posição angular
* Detectar safe zone
* Detectar target
* Validar centro vs extremidade

---

#### Sessão 5: Sistema de níveis

🎯 Objetivo:
Implementar progressão de dificuldade

🛠️ Tarefas:

* Criar modelo de variáveis
* Implementar níveis 0–10
* Aumentar variável aleatória

---

#### Sessão 6: Run Points (RP)

🎯 Objetivo:
Sistema de economia dentro da run

🛠️ Tarefas:

* Implementar zonas Gold/Silver/Bronze
* Atribuir RP
* Criar menu de escolhas

---

#### Sessão 7: Sistema de vidas

🎯 Objetivo:
Permitir retry após falha

🛠️ Tarefas:

* Implementar compra de vidas
* Repetir nível

---

#### Sessão 8: Precision Points (PP)

🎯 Objetivo:
Sistema de pontuação competitivo

🛠️ Tarefas:

* Calcular distância ao target
* Converter em score
* Acumular pontuação

---

### Fase 2 — Jogador e Economia

#### Sessão 9: Registo/Login

* Criar jogador
* Validar username único

#### Sessão 10: Sistema de GP

* Ganhos por run
* Ganhos por dia
* Warmup

#### Sessão 11: Compras

* Compra de GP
* Remoção de ads

#### Sessão 12: Ads

* Integração de anúncios

---

### Fase 3 — Liga

#### Sessão 13–19

* Estrutura de divisões
* Entrada semanal
* Pontuação semanal
* Weekly League History + Personal Records
* Subidas/descidas
* Última divisão
* Fecho semanal

---

### Fase 4 — Knockout

#### Sessão 20–23

* Inscrição
* Emparelhamento
* Duelos
* Repescagem

---

### Fase 5 — Backend e Escala

#### Sessão 24–28

* Backend base
* Sincronização
* Anti-cheat
* Escalabilidade

---

### Fase 6 — Finalização

#### Sessão 29–34

* Testes
* Observabilidade
* UI/UX
* Stores
* Beta
* Lançamento

---

## 8. Regras de Trabalho

* Cada sessão deve ser concluída antes de avançar
* No final de cada sessão:

  * Atualizar este ficheiro
  * Marcar progresso
* Nunca confiar no histórico do chat
* Este ficheiro é a única fonte de verdade para progresso

---

## 9. Como Retomar o Projeto

Para continuar o desenvolvimento num novo chat:

1. Copiar este ficheiro
2. Colar no novo chat
3. Dizer:

"Continuar desenvolvimento da app Stoppy com base neste estado"

---


## 🔄 Session Update

### Session: Session 2 — Base structure and documentation

### Status:

✅ Completed

---

### 🎯 Objective

Organize project structure and prepare development foundation.

---

### 📦 Deliverables

* [x] Folder structure created (/core, /features, /shared)
* [x] docs folder created
* [x] Architecture.md created
* [x] Game_Rules.md created
* [x] App_Dev_Status.md initialized
* [x] Base GameScreen created

---

### 🛠️ Work Done

* Created base Flutter project structure
* Added initial documentation
* Prepared project for Game Engine development

---

### ⚠️ Notes / Decisions

* Game Engine will be developed before backend
* Architecture enforces strict UI vs logic separation
* Codex will be used from this phase forward

---

### 🧪 Validation

* [x] flutter analyze (no issues)
* [x] flutter test (passing)
* [x] App runs correctly

---

### 📌 Next Session

Session 3 — Game base rendering

Planned tasks:

* [ ] Create CustomPainter
* [ ] Render circle and ball
* [ ] Add animation
* [ ] Draw safe zone and target

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* 🔄 Session 3 — Game base rendering (ready)

---

### 🧭 Current State

Current session: Session 3 — Game base rendering
Status: Ready ⏳


---

## 🔄 Session Update

### Session: Session 3 — Game base rendering

### Status:

✅ Completed

---

### 🎯 Objective

Render the core visual elements of the game.

---

### 📦 Deliverables

* [x] GameScreen created
* [x] CustomPainter implemented
* [x] Circle rendered
* [x] Ball rendered and animated
* [x] Safe zone rendered
* [x] Target marker rendered

---

### 🛠️ Work Done

* Implemented GameScreen with AnimationController
* Created GameAreaPainter using CustomPainter
* Rendered circular game field
* Implemented ball movement based on angular progress
* Added safe zone arc and target marker
* Ensured rendering logic is isolated from UI

---

### ⚠️ Notes / Decisions

* Ball movement is time-based using AnimationController
* Rendering math uses polar coordinates
* Angle system aligned with top-start (clock-like behavior)
* Game Engine logic still not implemented (render-only phase)

---

### 🧪 Validation

* [x] flutter analyze (no issues)
* [x] flutter test (passing)
* [x] App runs correctly on iOS
* [x] App runs correctly on Android

---

### 📌 Next Session

Session 4 — Collision and validation

Planned tasks:

* [ ] Calculate angular position
* [ ] Detect safe zone hit
* [ ] Detect target hit
* [ ] Validate precision (center vs edge)

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* 🔄 Session 4 — Collision and validation (ready)

---

### 🧭 Current State

Current session: Session 4 — Collision and validation  
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 4 — Collision and validation

### Status:

✅ Completed

---

### 🎯 Objective

Implement collision detection and validation logic for ball interactions.

---

### 📦 Deliverables

* [x] GameCollisionValidator implemented
* [x] HitValidationResult model created
* [x] Safe zone detection implemented
* [x] Target detection implemented
* [x] Edge-based collision detection (ball radius considered)
* [x] Debug feedback UI implemented

---

### 🛠️ Work Done

* Implemented GameCollisionValidator with full angular math
* Added angle normalization and circular distance calculations
* Introduced ballAngularRadius using asin(ballRadius / circleRadius)
* Implemented edge-based collision:
  * Safe zone expanded by ball angular radius
  * Target tolerance expanded by ball angular radius
* Created HitValidationResult model with detailed collision data
* Refactored geometry into GameGeometryConfig
* Ensured shared geometry between rendering and validation
* Fixed layout consistency using SizedBox.square
* Moved gameAreaPadding to UI layer (GameScreen)
* Ensured rendering and validation use identical circle radius
* Added debug overlay for validation feedback

---

### ⚠️ Notes / Decisions

* Collision is based on area overlap, not center point
* Ball is treated as an angular interval
* Geometry is centralized to avoid inconsistencies
* UI and Game Engine remain strictly separated
* Layout concerns removed from geometry config

---

### 🧪 Validation

* [x] flutter analyze (no issues)
* [x] flutter test (passing)
* [x] Visual behavior matches collision logic
* [x] Edge contact correctly detected

---

### 📌 Next Session

Session 5 — Level system

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* 🔄 Session 5 — Level system (ready)

---

### 🧭 Current State

Current session: Session 5 — Level system  
Status: Ready ⏳


---

---

## 🔄 Session Update

### Session: Session 5 — Level system

### Status:

✅ Completed

---

### 🎯 Objective

Implement the dynamic difficulty progression system.

---

### 📦 Deliverables

* [x] DifficultyState model implemented
* [x] GameLevelConfig model implemented
* [x] LevelGenerator implemented
* [x] 6 independent difficulty variables implemented
* [x] Randomized level progression implemented
* [x] Per-level random layout implemented
* [x] Ball speed connected to gameplay
* [x] Ball size connected to gameplay
* [x] Stop time level configured
* [x] Safe zone size connected to gameplay
* [x] Safe zone speed connected to gameplay
* [x] Target speed connected to gameplay
* [x] Ball direction randomized
* [x] Safe zone and target move opposite to ball direction
* [x] Debug overlay protected by debug flag

---

### 🛠️ Work Done

* Added full difficulty state with 6 variables from 0 to 10
* Added level config generation from current difficulty state
* Implemented rule where exactly one non-maxed variable increases after each successful level
* Added random start angles for ball, safe zone and target
* Added randomized ball direction per level
* Derived safe zone and target direction as opposite to ball direction
* Connected generated config to GameScreen
* Connected ball speed, ball size and safe zone size to rendering
* Added safe zone and target animations
* Ensured rendering and collision use the same animated angles
* Added temporary debug overlay for difficulty validation
* Moved debug overlay visibility behind `kShowDebugOverlay`

---

### ⚠️ Notes / Decisions

* The target remains a fixed-size marker
* No target tolerance or target sweep system was added
* Target hit and safe zone hit both count as level success for now
* Difficulty progression is independent from RP, PP, lives and economy
* Debug overlay is kept for future balancing and validation
* Debug overlay is hidden automatically in release builds

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Ball speed difficulty visible in emulator
* [x] Ball size difficulty visible in emulator
* [x] Safe zone size difficulty visible in emulator
* [x] Safe zone speed difficulty visible in emulator
* [x] Target speed difficulty visible in emulator
* [x] Difficulty increases after safe zone hit
* [x] Difficulty increases after target hit

---

### 📌 Next Session

Session 6 — Run Points (RP)

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* 🔄 Session 6 — Run Points (RP) (ready)

---

### 🧭 Current State

Current session: Session 6 — Run Points (RP)  
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 6 — Run Points (RP)

### Status:

✅ Completed

---

### 🎯 Objective

Implement the RP (Run Points) economy system and player decision layer.

---

### 📦 Deliverables

* [x] RP reward system (Gold / Silver / Bronze)
* [x] Reward calculation based on safe zone position
* [x] RP accumulation during run
* [x] Debug feedback with RP details
* [x] Reward overlay after successful hit
* [x] Player decision system implemented
* [x] Increase difficulty (random — free)
* [x] Increase difficulty (chosen — 2 RP)
* [x] Skip difficulty increase — 5 RP
* [x] Decrease difficulty (random — 10 RP)
* [x] Decrease difficulty (chosen — 15 RP)
* [x] Buy life — 20 RP (state only, no usage yet)

---

### 🛠️ Work Done

* Implemented RunPointRewardCalculator with deterministic tier mapping
* Connected RP rewards to hit validation system
* Added total RP tracking during gameplay
* Implemented full reward menu overlay (PostHitRewardOverlay)
* Integrated all actions defined in Game_Rules.md
* Added difficulty increase/decrease logic (random and chosen)
* Added life purchase system (state only)
* Ensured correct flow separation:

  * Buy life does NOT advance level
  * All other actions advance level
* Refactored overlay into separate widget for UI/logic separation

---

### ⚠️ Notes / Decisions

* RP system is fully deterministic and based on ball center position
* Safe zone visual segmentation matches RP tiers
* Life system is partially implemented (purchase only)
* Life consumption will be implemented in Session 7
* Economy layer is now complete and stable

---

### 🧪 Validation

* [x] flutter analyze (no issues)
* [x] flutter test (passing)
* [x] RP correctly awarded based on hit position
* [x] RP deducted correctly for all actions
* [x] Buy life increases life count and does not advance level
* [x] Difficulty changes correctly applied
* [x] Overlay flow stable (no freezes)

---

### 📌 Next Session

Session 7 — Lives system

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* 🔄 Session 7 — Lives system (ready)

---

### 🧭 Current State

Current session: Session 7 — Lives system
Status: Ready ⏳

---

---

## 🔄 Session Update

### Session: Session 7 — Lives system

### Status:

✅ Completed

---

### 🎯 Objective

Implement lives usage, timeout failure, and full run-level flow.

---

### 📦 Deliverables

* [x] Life consumption after failed hit
* [x] Retry same level when lives are available
* [x] Game Over when no lives remain
* [x] Failure feedback overlay with OK confirmation
* [x] Stop-time countdown visible to player
* [x] Timeout failure handling
* [x] Run level counter visible to player
* [x] Run level progression independent from difficulty
* [x] Target outside Safe Zone special reward flow
* [x] Safe Zone edge hit handled as success with 0 RP
* [x] Restart run flow

---

### 🛠️ Work Done

* Added lives consumption after failed safe zone and target miss
* Added retry flow using one life without advancing level or difficulty
* Added Game Over state and restart option
* Added player-facing failure messages
* Added OK confirmation before consuming a life
* Added visible stop-time countdown
* Added timeout failure behavior:
  * With lives: use one life and retry
  * Without lives: Game Over
* Added visible run level tracking
* Separated run level from difficulty level
* Added target-outside-safe-zone reward:
  * Advances level
  * Does not increase difficulty
  * Does not show reward menu
* Updated Safe Zone edge hit behavior:
  * Counts as success
  * Grants 0 RP when ball center is outside Safe Zone
  * Shows reward menu
* Ensured timer resets on new level, retry, and restart

---

### ⚠️ Notes / Decisions

* Run level starts at 1
* Run level increases on every successful level completion
* Run level does not increase on retry after life usage
* Difficulty progression remains independent from run level
* Timeout is treated as failure, not as hit validation
* Target hit means any part of the ball touches the target
* Target outside Safe Zone grants free level advance with no difficulty increase
* Safe Zone edge hit remains a valid success but grants 0 RP if the ball center is outside the Safe Zone

---

### 🧪 Validation

* [x] Failed hit with lives consumes one life after OK
* [x] Failed hit without lives triggers Game Over
* [x] Timeout with lives consumes one life after OK
* [x] Timeout without lives triggers Game Over
* [x] Retry keeps same level and difficulty
* [x] Successful hit advances run level
* [x] Reward menu advances run level after selection
* [x] Target outside Safe Zone advances level without difficulty increase
* [x] Safe Zone edge hit opens reward menu with 0 RP
* [x] Restart resets RP, lives, run level, timer and difficulty
* [x] Timer visible and resets correctly
* [x] Run level visible and updates correctly
* [x] flutter analyze
* [x] flutter test

---

### 📌 Next Session

Session 8 — Precision Points (PP)

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* 🔄 Session 8 — Precision Points (PP) (ready)

---

### 🧭 Current State

Current session: Session 8 — Precision Points (PP)  
Status: Ready ⏳


---

## 🔄 Session Update

### Session: Session 8 — Precision Points (PP)

### Status:

✅ Completed

---

### 🎯 Objective

Implement a precision-based competitive scoring system based on angular distance to the target.

---

### 📦 Deliverables

* [x] PrecisionPointCalculator implemented
* [x] PrecisionPointResult model created
* [x] Angular distance-based PP scoring implemented
* [x] Level multiplier applied to PP rewards
* [x] PP accumulation during run
* [x] PP displayed to player before level advancement
* [x] Final Score system implemented
* [x] Final Score breakdown displayed
* [x] RP HUD display refined

---

### 🛠️ Work Done

* Implemented PrecisionPointCalculator using circular angular distance
* Used shortest arc distance between ball center and target
* Mapped base PP to score range [1, 1000]
* Added run level multiplier:
  * Level 1 = ×1.01
  * Level 2 = ×1.02
  * Each run level adds +0.01 multiplier
* Added PP breakdown:
  * Base PP × Level Multiplier = Awarded PP
* Integrated PP into GameScreen hit validation flow
* Ensured PP is only committed after level advancement
* Displayed PP rewards in:
  * PostHitRewardOverlay
  * Target outside Safe Zone overlay
* Added Final Score calculation:
  * Final Score = Total PP + (Run Level × 100)
* Added Final Score breakdown in Game Over screen
* Added committedRunPoints so RP HUD updates only after level advancement decision
* Allowed multiple life purchases before selecting level advancement
* Expanded tap detection area to full screen
* Tuned target hit tolerance
* Increased initial ball size while preserving final hardest ball size

---

### ⚠️ Notes / Decisions

* PP is independent from RP and Safe Zone reward tiers
* PP is based on distance to target, even when advancing through Safe Zone
* Failed hits and timeouts award 0 PP
* Target outside Safe Zone grants PP and advances level without difficulty increase
* PP uses awardedPP after multiplier for total scoring
* basePP is preserved for player-facing breakdown
* RP shown in HUD represents committed RP only
* Reward overlay still uses total RP for purchases and decisions

---

### 🧪 Validation

* [x] PP correctly calculated from circular angular distance
* [x] PP multiplier correctly increases with run level
* [x] PP breakdown visible before level advancement
* [x] PP only added after level advancement confirmation
* [x] Failed hits and timeouts award 0 PP
* [x] Final Score correctly calculated and displayed
* [x] Final Score breakdown matches formula
* [x] RP HUD updates only after level decision
* [x] Multiple life purchases work before level advancement
* [x] Target tolerance feels stricter after adjustment
* [x] Initial ball size increased while final size preserved
* [x] Full-screen tap detection works
* [x] flutter analyze
* [x] flutter test

---

### 📌 Next Session

Session 9 — Registo/Login

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* 🔄 Session 9 — Registo/Login (ready)

---

### 🧭 Current State

Current session: Session 9 — Registo/Login  
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 9 — Registration/Login

### Status:

✅ Completed

---

### 🎯 Objective

Implement player authentication system with registration and login flows.

---

### 📦 Deliverables

* [x] PlayerProfile model implemented
* [x] AuthState model implemented
* [x] AuthRepository contract defined
* [x] MockAuthRepository implemented
* [x] Username-based authentication (nickname removed)
* [x] LoginScreen implemented
* [x] RegisterScreen implemented
* [x] Shared AuthFormCard widget implemented
* [x] AuthGate navigation system implemented
* [x] Authentication flow integrated with GameScreen
* [x] Error handling and loading states implemented
* [x] Dependency injection supported via AuthRepository

---

### 🛠️ Work Done

* Implemented PlayerProfile model with username and creation date
* Implemented AuthState with authenticated/unauthenticated states
* Defined AuthRepository abstraction for future backend integration
* Implemented MockAuthRepository using in-memory storage
* Added username normalization and uniqueness validation
* Replaced all nickname references with username across the system
* Created AuthGate to manage authentication state and navigation
* Implemented LoginScreen and RegisterScreen using shared AuthFormCard
* Added form validation, loading state, and error feedback
* Integrated authentication flow with GameScreen entry point
* Updated and fixed tests to align with username-based system

---

### ⚠️ Notes / Decisions

* Authentication uses in-memory mock (no persistence)
* Users are lost on app restart (expected for this phase)
* No logout flow implemented yet
* Auth logic is partially coupled with UI via AuthGate (acceptable for current phase)
* Structure is prepared for future backend (Firebase or custom)
* Dependency injection via AuthRepository enables testability and future scalability

---

### 🧪 Validation

* [x] flutter analyze (no issues)
* [x] flutter test (passing)
* [x] Register flow works correctly
* [x] Login flow works within same app session
* [x] Username uniqueness enforced
* [x] Error messages displayed correctly
* [x] Navigation to GameScreen on successful authentication

---

### 📌 Next Session

Session 10 — GP System

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* 🔄 Session 10 — GP System (ready)

---

### 🧭 Current State

Current session: Session 10 — GP System
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 10 — GP System

### Status:

✅ Completed

---

### 🎯 Objective

Implement the Game Points (GP) system, including run completion rewards, daily rewards, and warmup rules.

---

### 📦 Deliverables

* [x] GP model added to PlayerProfile
* [x] GamePointRewardCalculator implemented
* [x] GamePointRewardResult model created
* [x] Completion GP system implemented (league, tournament, warmup)
* [x] Daily GP system implemented
* [x] Warmup availability policy implemented
* [x] GP accumulation and persistence implemented
* [x] GP displayed in Game Over screen
* [x] Full test coverage for GP logic

---

### 🛠️ Work Done

* Implemented GamePointRewardCalculator with:

  * +1 GP for league and tournament runs
  * Warmup GP conditional on PP ≥ 10,000
  * +2 Daily GP based on first run of the day
* Implemented GamePointRewardResult with breakdown and total GP
* Added GP fields to PlayerProfile:

  * `gamePoints` (default = 5)
  * `lastDailyGpAwardedAt`
* Implemented safe `copyWith` with nullable field support
* Implemented WarmupAvailabilityPolicy:

  * Warmup available when GP < 10
* Integrated GP calculation into GameScreen:

  * GP calculated at Game Over only
  * Run finalization protected with `_isRunFinalized`
* Fixed critical edge case:

  * Pending PP is committed before GP calculation on run finalization
* Implemented run duration system:

  * Run ends after 1 hour
  * Game Over triggered on duration limit
* Implemented mock persistence via MockAuthRepository
* Added full unit test coverage for GP logic
* Updated Game Over UI with GP breakdown

---

### ⚠️ Notes / Decisions

* All runs end in Game Over (normal completion state)
* Run ends when:

  * Player loses; or
  * 1 hour passes since run start
* GP is always calculated at Game Over
* Daily GP uses the Game Over timestamp (not run start)
* Daily GP is awarded once per local calendar day
* Warmup:

  * Available only when GP < 10
  * Grants GP only if PP ≥ 10,000
* GP is currently client-side only (mock persistence)
* Backend validation will be required for anti-cheat

---

### 🧪 Validation

* [x] flutter analyze (no issues)
* [x] flutter test (passing)
* [x] Completion GP correctly awarded for all run modes
* [x] Warmup threshold correctly enforced
* [x] Daily GP correctly awarded once per day
* [x] Daily GP correctly resets on next day
* [x] Run duration limit triggers Game Over correctly
* [x] GP calculated only once per run
* [x] Pending PP correctly included on run finalization
* [x] PlayerProfile updates correctly persisted in mock repository
* [x] Game Over UI displays correct GP breakdown

---

### 📌 Next Session

Session 11 — Purchases

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* 🔄 Session 11 — Purchases (ready)

---

### 🧭 Current State

Current session: Session 11 — Purchases
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 11 — Purchases

### Status:

✅ Completed

---

### 🎯 Objective

Implement the purchase system, including GP packs and ad removal, with a mockable and scalable architecture.

---

### 📦 Deliverables

* [x] PurchaseProduct model implemented
* [x] PurchaseProductType enum implemented
* [x] PurchaseResult model with typed errors implemented
* [x] PurchaseError enum implemented
* [x] PurchaseRepository contract defined
* [x] MockPurchaseRepository implemented
* [x] StoreScreen implemented
* [x] PlayerProfile extended with `adsRemoved`
* [x] Purchase flow integrated with GameScreen
* [x] Profile update and persistence implemented after purchase
* [x] UI loading and error handling implemented
* [x] Test coverage for purchase logic

---

### 🛠️ Work Done

* Implemented purchase domain layer with clean separation:

  * Models: PurchaseProduct, PurchaseResult
  * Enum-based error handling (PurchaseError)
  * Repository abstraction for future IAP integration
* Implemented MockPurchaseRepository:

  * GP packs (small, large)
  * Remove Ads purchase
  * Protection against duplicate purchases
  * Typed error handling
* Extended PlayerProfile:

  * Added `adsRemoved` field (default = false)
  * Fully integrated with JSON serialization and copyWith
* Implemented StoreScreen:

  * Product listing via repository
  * Purchase flow with loading state
  * Error/success feedback
  * PlayerProfile updates propagated to GameScreen
* Integrated purchase flow into GameScreen:

  * Store button added
  * Purchase results update local and persisted profile
* Improved robustness:

  * Prevented double purchase taps
  * Ensured immutability and safe state updates
  * Added defensive constraints on Game Points
* Ensured full compatibility with future real IAP system

---

### ⚠️ Notes / Decisions

* Purchases are fully mocked (no real store integration)
* PurchaseResult uses typed errors instead of raw strings
* PlayerProfile remains the single source of truth for player state
* StoreScreen maintains local state but propagates updates upward
* Ads removal is persistent via PlayerProfile
* Purchase flow is designed to support future:

  * receipt validation
  * async purchase states
  * backend verification

---

### 🧪 Validation

* [x] flutter analyze (no issues)
* [x] flutter test (passing)
* [x] GP packs correctly increase Game Points
* [x] Remove Ads correctly updates profile
* [x] Remove Ads cannot be purchased twice
* [x] Purchase errors are correctly handled and displayed
* [x] Store UI reflects updated player state
* [x] Profile updates persist correctly via AuthRepository
* [x] No duplicate purchases from rapid taps
* [x] PurchaseResult typed errors behave correctly

---

### 📌 Next Session

Session 12 — Ads

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* 🔄 Session 12 — Ads (ready)

---

### 🧭 Current State

Current session: Session 12 — Ads
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 12 — Ads

### Status:

✅ Completed

---

### 🎯 Objective

Implement a mock-first ads system with strict gameplay performance protection.

---

### 📦 Deliverables

* [x] AdType model implemented
* [x] AdLoadState model implemented
* [x] AdShowResult model implemented
* [x] AdRepository contract defined
* [x] MockAdRepository implemented
* [x] AdController implemented
* [x] Ads integrated with GameScreen
* [x] Banner preload and manual refresh policy implemented
* [x] Interstitial exit flow implemented
* [x] Rewarded continue flow implemented
* [x] Remove Ads rule implemented
* [x] Tests updated for ads logic

---

### 🛠️ Work Done

* Added mock-first ads architecture prepared for future AdMob integration
* Implemented banner, interstitial and rewarded ad types
* Added typed ad load states: loading, loaded and failed
* Added typed ad show result with shown and rewardGranted flags
* Implemented run-start preloading for ads
* Implemented manual banner refresh after safe-zone success and at least 10 run levels
* Implemented Game Over rewarded continue flow
* Implemented score transition before final results
* Implemented interstitial display only when player exits without rewarded continue
* Ensured Remove Ads disables only banners and interstitials
* Ensured rewarded ads remain available because they are optional continue opportunities
* Added protection against multiple rewarded ad taps
* Kept ad loading/showing logic outside critical gameplay timing where possible

---

### ⚠️ Notes / Decisions

* Ads are currently mocked; no real AdMob SDK integration yet
* Rewarded ad does not grant a literal extra life
* Rewarded ad allows the player to continue from the same failed level
* Rewarded continue does not trigger an interstitial
* Remove Ads disables non-optional ads only:
  * banners
  * interstitials
* Remove Ads does not disable rewarded ads
* Banner auto-refresh is intentionally not used
* Banner refresh is manual and sparse to avoid gameplay stutter
* Real AdMob integration must preserve this performance strategy

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Remove Ads skips banners
* [x] Remove Ads skips interstitials
* [x] Remove Ads does not skip rewarded ads
* [x] Rewarded continue remains available when ads are removed
* [x] Rewarded continue does not grant a literal life
* [x] Rewarded continue resumes the same run level
* [x] Rewarded continue prevents interstitial
* [x] Declined rewarded offer triggers interstitial on exit
* [x] Banner refresh happens only after 10 run levels
* [x] Banner refresh happens only after safe-zone success

---

### 📌 Next Session

Session 13 — League structure

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* 🔄 Session 13 — League structure (ready)

---

### 🧭 Current State

Current session: Session 13 — League structure  
Status: Ready ⏳

---

---

## 🔄 Session Update

### Session: Session 12.1 — RP Target Bonus + Reward Summary Flow

### Status:

✅ Completed

---

### 🎯 Objective

Refine RP rewards by adding target-based bonus RP and simplifying the post-hit reward flow.

---

### 📦 Deliverables

* [x] Target RP bonus system implemented
* [x] Target bonus based on base PP before level multiplier
* [x] Safe Zone RP rewards kept unchanged
* [x] Combined Safe Zone + Target RP reward result implemented
* [x] Reward Summary overlay implemented
* [x] Post-hit difficulty menu simplified
* [x] Target outside Safe Zone success flow updated
* [x] Miss outside Safe Zone and Target failure flow preserved
* [x] Tests added for Target RP bonus logic

---

### 🛠️ Work Done

* Added TargetRunPointBonusCalculator
* Added TargetRunPointBonusResult
* Added CombinedRunPointRewardResult
* Added extra RP rewards when the player stops the ball on the target:
  * 1000 base PP: +10 RP
  * 997–999 base PP: +5 RP
  * 990–996 base PP: +3 RP
  * <990 base PP: +2 RP
* Preserved existing Safe Zone RP rewards:
  * Gold: +3 RP
  * Silver: +2 RP
  * Bronze: +1 RP
  * Edge/contact-only success: +0 RP
* Updated successful hit flow:
  * Player stops ball
  * Reward Summary appears
  * Player confirms with OK
  * Difficulty choice menu appears
* Removed temporary debug hit feedback from normal gameplay flow
* Simplified PostHitRewardOverlay to show only:
  * Accumulated RP
  * Accumulated PP
  * Difficulty/action options
* Ensured Target outside Safe Zone now follows the same success flow
* Ensured miss outside both Safe Zone and Target still follows failure/life/Game Over flow
* Ensured target bonus uses base PP, not multiplied awarded PP

---

### ⚠️ Notes / Decisions

* Target RP bonus is awarded only when the ball touches the target
* Target RP bonus is independent from Safe Zone RP
* Safe Zone RP and Target RP can stack
* Target bonus thresholds use base PP before run-level multiplier
* RP is committed after confirming the Reward Summary
* PP is committed after confirming the Reward Summary
* Buy life remains available from the difficulty menu and does not advance level
* All other difficulty actions advance the run level
* Reward Summary is now the only post-hit reward explanation screen before the difficulty menu

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Safe Zone RP rewards unchanged
* [x] Target RP bonus thresholds validated
* [x] Safe Zone + Target combined RP validated
* [x] Target outside Safe Zone succeeds
* [x] Miss outside Safe Zone and Target fails
* [x] Reward Summary appears before difficulty menu
* [x] Difficulty menu shows accumulated RP and PP only
* [x] No duplicate RP award observed
* [x] Target bonus uses base PP before multiplier

---

### 📌 Next Session

Session 13 — League structure

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (completed)
* 🔄 Session 13 — League structure (ready)

---

### 🧭 Current State

Current session: Session 13 — League structure  
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 13 — League structure

### Status:

✅ Completed

---

### 🎯 Objective

Implement the foundational weekly league domain system, including divisions, rankings, score calculation, promotion/relegation logic, and season settlement rules.

---

### 📦 Deliverables

* [x] LeagueDivision model implemented
* [x] LeaguePlayerEntry model implemented
* [x] WeeklyLeagueRun model implemented
* [x] WeeklyLeagueScore model implemented
* [x] LeagueRankingEntry model implemented
* [x] LeagueRankingSnapshot model implemented
* [x] LeagueDivisionSettlement model implemented
* [x] LeagueSeasonId model implemented
* [x] LeagueDivisionPolicy implemented
* [x] WeeklyLeagueScoreCalculator implemented
* [x] LeagueRankingCalculator implemented
* [x] LeagueSeasonSettlementCalculator implemented
* [x] Deterministic ranking tie-breaker chain implemented
* [x] Weekly activity multiplier system implemented
* [x] Promotion/relegation rules implemented
* [x] Last division closure logic implemented
* [x] Ranking snapshot system implemented
* [x] Extensive domain tests implemented

---

### 🛠️ Work Done

* Added full weekly league domain layer under:

  * `lib/features/league/domain/models`
  * `lib/features/league/domain/services`

* Implemented league division structure:

  * Division 1 starts with 10 players
  * Every next division doubles capacity
  * New divisions are automatically created when the lowest division becomes full

* Implemented weekly player participation model:

  * Reserved slots
  * Weekly entry payment state
  * Active vs inactive weekly participation
  * Immutable player entry updates

* Implemented weekly score calculation system:

  * Score blocks based on best runs
  * Activity-day multipliers
  * Base score + bonus score separation
  * Final weekly score calculation
  * Weekly run averaging helpers
  * Best-run extraction helpers

* Implemented deterministic ranking logic using:

  * Final weekly score
  * Active days
  * Run count
  * Weekly average score
  * Best runs
  * Lifetime tournament runs
  * Lifetime average score
  * Registration date

* Implemented ranking snapshot system:

  * Current player ranking
  * Nearby players above and below
  * Promotion-zone score requirement
  * Stay-in-division score requirement

* Implemented promotion/relegation rules:

  * Minimum 40% relegation floor
  * Minimum 20% promotion floor
  * Inactive players always relegate
  * Promotions matched against relegation count where possible

* Implemented special penultimate/last division behavior:

  * Last division active players can be promoted
  * Inactive penultimate players always relegate
  * Last division can close completely when emptied
  * Penultimate division becomes the new last division after closure

* Added defensive domain protections:

  * Assertions
  * Immutable state transitions
  * Deterministic ranking guarantees
  * Duplicate settlement protection

* Added comprehensive test coverage for:

  * Division capacities
  * New player placement
  * Weekly score blocks
  * Activity multipliers
  * Tie-breaker ordering
  * Snapshot ordering
  * Promotion score calculations
  * Relegation rules
  * Division closure scenarios
  * Penultimate/last division edge cases

---

### ⚠️ Notes / Decisions

* Weekly ranking is fully deterministic
* Inactive players display `inactive` instead of numeric score
* Active players with 0 runs still rank above inactive players
* Score needed for promotion/staying requires surpassing tied cutoff scores
* Players above current player are ordered nearest-first for UI usage
* Weekly score calculations assume runs are already filtered by week/season
* Settlement logic is currently domain-only (no persistence/backend yet)
* Inactive reserved slots do not reduce relegation pressure
* Last division may disappear entirely when no active players remain
* Promotions from the last division are capped by available active players
* Promotions and relegations are intentionally allowed to be asymmetric when divisions collapse

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Deterministic ranking verified
* [x] Tie-breaker chain verified
* [x] Weekly score block logic verified
* [x] Activity multiplier logic verified
* [x] Promotion/relegation rules verified
* [x] Last division closure verified
* [x] Snapshot ordering verified
* [x] Promotion score calculations verified
* [x] Relegation floor verified
* [x] Inactive-player relegation verified
* [x] Division collapse edge cases verified

---

### 📌 Next Session

Session 14 — Weekly League Entry + Runtime Integration

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (completed)
* ✅ Session 13 — League structure (completed)
* 🔄 Session 14 — Weekly League Entry + Runtime Integration (ready)

---

### 🧭 Current State

Current session: Session 14 — Weekly League Entry + Runtime Integration
Status: Ready ⏳

---

---

## 🔄 Session Update

### Session: Session 14 — Weekly League Entry + Runtime Integration

### Status:

✅ Completed

---

### 🎯 Objective

Integrate weekly league entry, runtime league mode, score submission, and player-facing league snapshot into the live gameplay flow.

---

### 📦 Deliverables

* [x] LeagueRepository contract implemented
* [x] MockLeagueRepository implemented
* [x] PlayerProfile extended with league fields
* [x] LeagueHomeScreen implemented
* [x] Weekly league entry flow implemented
* [x] Weekly entry GP deduction implemented
* [x] Duplicate weekly entry guard implemented
* [x] League button added to GameScreen
* [x] League runtime mode integrated with GameScreen
* [x] WeeklyLeagueRun submission after finalized league runs
* [x] League run submission guard implemented
* [x] Warmup availability rules updated
* [x] League mode priority over warmup implemented
* [x] Promotion need and Stay need target score rules finalized
* [x] Runtime player profile synchronization implemented
* [x] Tests updated for league runtime behavior

---

### 🛠️ Work Done

* Added LeagueRepository abstraction for backend-ready league runtime access
* Added MockLeagueRepository with deterministic in-memory league state
* Added support for seeded mock ranking data and empty mock test state
* Extended PlayerProfile with:
  * currentLeagueDivision
  * hasWeeklyLeagueEntry
  * reservedLeagueSlot
* Added JSON serialization and copyWith support for new league fields
* Threaded LeagueRepository through:
  * StoppyApp
  * AuthGate
  * GameScreen
* Added LeagueHomeScreen with:
  * current division display
  * GP display
  * weekly entry status
  * ranking preview
  * player snapshot
  * promotion target score
  * stay target score
* Added weekly league entry flow:
  * validates duplicate active entry before GP deduction
  * validates enough GP before entry
  * deducts weekly entry cost
  * updates player profile
  * refreshes league state
* Added League button to GameScreen
* Integrated league runtime mode into GameScreen
* Added automatic WeeklyLeagueRun submission at run finalization
* Ensured league runs submit only when:
  * run mode is RunMode.league
  * player has active weekly league entry
  * league repository exists
  * run has not already been submitted
* Updated run mode selection:
  * league entry takes priority over warmup
  * warmup is only available when player has less than 10 GP and no active league entry
* Finalized ranking target display rules:
  * Promotion need = last promotion slot score + 1
  * Stay need = last safe slot score + 1
* Updated widget and domain tests for new league runtime rules

---

### ⚠️ Notes / Decisions

* Weekly league runtime is still mock-first and in-memory
* Backend validation is still required in a future phase
* Client league submissions are not trusted long-term
* Weekly league players cannot play warmup while enrolled
* Warmup is only a fallback for low-GP players without weekly league entry
* League entry validation must always happen before GP deduction
* League run submission is protected against duplicate finalization
* Promotion need and Stay need are absolute target scores, not deltas from the current player
* Equal scores still rely on deterministic tie breakers
* MockLeagueRepository is designed to be replaceable by Firebase or custom backend later

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Weekly league entry flow validated
* [x] Duplicate weekly entry prevention validated
* [x] GP deduction validated
* [x] PlayerProfile league fields validated
* [x] PlayerProfile JSON compatibility validated
* [x] LeagueRepository dependency injection validated
* [x] MockLeagueRepository runtime behavior validated
* [x] LeagueHomeScreen state loading validated
* [x] League mode priority over warmup validated
* [x] Warmup restriction rules validated
* [x] WeeklyLeagueRun submission validated
* [x] Duplicate league run submission prevention validated
* [x] Restart resets league submission guard
* [x] Promotion need calculation validated
* [x] Stay need calculation validated
* [x] Snapshot UI values validated

---

### 📌 Next Session

Session 15 — Weekly League Scoring + Ranking UI

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (completed)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* 🔄 Session 15 — Weekly League Scoring + Ranking UI (ready)

---

### 🧭 Current State

Current session: Session 15 — Weekly League Scoring + Ranking UI  
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 15 — Weekly League Scoring + Ranking UI

### Status:

✅ Completed

---

### 🎯 Objective

Implement player-facing weekly league scoring breakdown and ranking UI using the existing league domain and runtime systems.

---

### 📦 Deliverables

* [x] Weekly score breakdown UI implemented
* [x] Best-runs scoring display implemented
* [x] Activity multiplier display implemented
* [x] Final weekly score display implemented
* [x] Nearby ranking UI implemented
* [x] Current player highlight implemented
* [x] Promotion/relegation zone display implemented
* [x] Inactive player display implemented
* [x] Snapshot zone metadata integrated into UI
* [x] League UI widget tests implemented

---

### 🛠️ Work Done

* Extended `WeeklyLeagueScore`:

  * Added `bestRunsCount`
  * Added defensive consistency assertions
* Extended `LeagueRankingSnapshot`:

  * Added promotion zone end rank
  * Added relegation zone start rank
  * Added defensive rank assertions
* Updated `LeagueRankingCalculator`:

  * Added promotion/relegation zone metadata generation
  * Preserved deterministic ranking behavior
  * Preserved inactive-player ordering rules
* Updated `LeagueHomeScreen`:

  * Added weekly score breakdown card:

    * weekly runs
    * best runs used
    * average selected best runs
    * active days
    * activity multiplier
    * final weekly score
  * Added nearby ranking section:

    * players above
    * current player
    * players below
  * Added promotion/relegation zone labels
  * Added current-player visual highlight
  * Added inactive player score display
* Confirmed scoring formula:

  * `((runCount - 1) ~/ 5) + 1`
  * Equivalent to:

    * 1–5 runs → best 1
    * 6–10 runs → best 2
    * 11–15 runs → best 3
    * etc.
* Confirmed weekly activity multipliers:

  * 1 day → ×1.0
  * 2 days → ×1.1
  * 3 days → ×1.2
  * 4 days → ×1.4
  * 5 days → ×1.6
  * 6 days → ×1.8
  * 7 days → ×2.0
* Added widget tests covering:

  * best-runs display
  * multiplier display
  * final score display
  * inactive display
  * current-player highlight
  * promotion/stay target display

---

### ⚠️ Notes / Decisions

* UI does not recalculate league scoring rules
* Weekly scoring logic remains isolated in domain services
* `bestRunsCount` is exposed by the domain model for UI safety
* Multiple runs on the same local calendar day count as one active day
* Promotion/stay targets remain absolute score requirements
* Equal scores still rely on deterministic tie breakers
* Nearby ranking ordering is nearest-first in domain logic
* UI reverses upper entries only for visual top-down ordering

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Weekly score breakdown validated
* [x] Best-runs formula validated
* [x] Activity multiplier validated
* [x] Final score display validated
* [x] Inactive player display validated
* [x] Current-player highlight validated
* [x] Promotion/relegation labels validated
* [x] Snapshot zone metadata validated
* [x] Deterministic ranking behavior preserved

---

### 📌 Next Session

Session 16 — Weekly League History + Personal Records

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (completed)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* 🔄 Session 16 — Weekly League History + Personal Records (ready)

---

### 🧭 Current State

Current session: Session 16 — Weekly League History + Personal Records
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 16 — Weekly League History + Personal Records

### Status:

✅ Completed

---

### 🎯 Objective

Implement player-facing weekly league history, personal records, and weekly run tracking using the existing league runtime and ranking systems.

---

### 📦 Deliverables

* [x] PlayerLeagueRecords model implemented
* [x] WeeklyLeagueHistoryEntry model implemented
* [x] PlayerLeagueRecordsCalculator implemented
* [x] WeeklyLeagueHistoryGenerator implemented
* [x] Personal records tracking implemented
* [x] Weekly best score tracking implemented
* [x] Weekly score reset by season implemented
* [x] League history entry generation implemented
* [x] LeagueRepository extended with records/history access
* [x] MockLeagueRepository records integration implemented
* [x] Personal records UI implemented
* [x] League history UI implemented
* [x] Current weekly runs list implemented
* [x] Weekly runs sorting implemented
* [x] Weekly runs ranking display implemented
* [x] Weekly runs aligned leaderboard layout implemented
* [x] Repository and UI tests updated

---

### 🛠️ Work Done

* Added new league domain models:

  * `PlayerLeagueRecords`
  * `WeeklyLeagueHistoryEntry`

* Added new league domain services:

  * `PlayerLeagueRecordsCalculator`
  * `WeeklyLeagueHistoryGenerator`

* Implemented personal records system:

  * all-time best final score
  * current weekly best score
  * season-aware weekly reset logic

* Implemented league history generation:

  * final season rank
  * final division
  * promoted / relegated / stayed result
  * final weekly score

* Extended `LeagueRepository` with:

  * `fetchPlayerRecords`
  * `fetchPlayerHistory`
  * `fetchPlayerWeeklyRuns`

* Refactored `submitLeagueRun`:

  * added `LeagueRunSubmissionResult`
  * added accepted/rejected submission support
  * prepared repository contract for future backend validation

* Updated `MockLeagueRepository`:

  * records update on submitted league runs
  * current weekly runs filtering by season
  * sorting by best score first
  * newest run first on score ties
  * immutable weekly runs return values

* Updated `LeagueHomeScreen`:

  * added Personal Records card
  * added League History card
  * added Weekly Runs card
  * added leaderboard-style weekly runs layout
  * aligned score digits using fixed-width score columns
  * added run ranking order (1º, 2º, 3º...)
  * improved async loading using parallel futures

* Added and updated tests for:

  * weekly record updates
  * season reset behavior
  * history generation
  * repository sorting/filtering
  * weekly runs ordering
  * UI rendering
  * repository contract updates

---

### ⚠️ Notes / Decisions

* All-time records never reset
* Weekly best scores reset automatically when season changes
* Weekly runs are filtered by current season only
* Weekly runs sorting is handled entirely in the repository layer
* Weekly runs are ordered:

  * highest score first
  * newest run first on ties
* League history currently depends on generated settlement data
* Real automated season settlement runtime is deferred to Session 17
* UI does not calculate ranking, sorting, filtering, or records
* Repository contracts are now prepared for backend validation and anti-cheat flows

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Personal records update correctly
* [x] Weekly best resets correctly on season change
* [x] All-time best persists across seasons
* [x] Weekly runs filtering validated
* [x] Weekly runs sorting validated
* [x] Weekly runs leaderboard display validated
* [x] League history rendering validated
* [x] Repository contract updates validated
* [x] Async loading flow validated
* [x] UI alignment validated

---

### 📌 Next Session

Session 16.1 — Gameplay Simplification + PP Tier System

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (completed)
* ✅ Session 7 — Lives system (completed)
* ✅ Session 8 — Precision Points (PP) (completed)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (completed)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* 🔄 Session 16.1 — Gameplay Simplification + PP Tier System

---

### 🧭 Current State

Current session: Session 16.1 — Gameplay Simplification + PP Tier System
Status: Ready ⏳

---

---


## 🔄 Session Update
### Session: Session 16.1 — Gameplay Simplification + PP Tier System

### Status:

✅ Completed

---

### 🎯 Objective

Simplify core gameplay by removing Run Points, lives, RP-based decisions, and segmented Safe Zone rewards, while introducing a tier-based Precision Points progression system.

---

### 📦 Deliverables

* [x] Run Points system removed from active gameplay
* [x] RP HUD removed
* [x] RP reward calculations removed from runtime flow
* [x] RP-based reward menu removed
* [x] Life purchase system removed
* [x] Lives-based retry system removed
* [x] Rewarded continue flow updated to one continue per run
* [x] Safe Zone simplified to a single green zone
* [x] Gold / Silver / Bronze Safe Zone segmentation removed
* [x] PP tier system implemented
* [x] 60 authored PP tiers implemented
* [x] PP tier starts at Tier 1 with 100 max PP
* [x] Target hit increases next level PP tier
* [x] Safe Zone-only success preserves current PP tier
* [x] PP calculation updated to use current tier max PP
* [x] Old PP level multiplier removed
* [x] Between-level reward summary simplified
* [x] Target hit next-tier message added
* [x] Current max PP displayed in the center of the game circle
* [x] Final playable level capped at level 60
* [x] Run finalizes after completing level 60
* [x] Number formatting added for large PP values
* [x] Tests updated for new PP summary format

---

### 🛠️ Work Done

* Added `PrecisionPointTier`
* Added `PrecisionPointTierService`
* Added authored max PP values for tiers 1–60
* Updated `PrecisionPointCalculator` to calculate PP from angular distance using the current tier max value
* Ensured successful hits award at least 1 PP
* Ensured failed hits and timeouts award 0 PP
* Removed old PP run-level multiplier logic
* Refactored successful hit flow:
  * Player stops the ball
  * PP is calculated from distance to target
  * Reward Summary appears
  * Player confirms with `Next Level`
  * Difficulty increases randomly by one variable
  * Run level advances
* Added target-hit tier progression:
  * Target hit advances PP tier for the next level
  * Safe Zone-only success keeps the same PP tier
  * Tier progression is clamped at Tier 60
* Updated Reward Summary overlay to show:
  * PP earned
  * Total PP
  * Target hit next-level max PP message when applicable
  * `Next Level` button only
* Added in-game center display:
  * `Max PP`
  * current tier max PP value
* Simplified Safe Zone rendering:
  * removed Gold/Silver/Bronze visual segmentation
  * kept one green Safe Zone arc
* Removed RP-dependent gameplay decisions:
  * no RP gain
  * no RP spending
  * no difficulty choice menu
  * no life purchases
* Updated failure flow:
  * no lives
  * first failure can offer one rewarded continue
  * rewarded continue resumes the same failed level
  * second failure finalizes the run
* Added maximum level behavior:
  * level 60 is playable
  * successful completion of level 60 finalizes the run
  * level 61 is never reached
* Added readable number formatting for PP displays:
  * Reward Summary earned PP
  * Total PP
  * Target next max PP
  * center Max PP display
  * Final Score display
* Updated widget tests to match the new PP summary text format
* Moved current Max PP display outside the circle area
* Added centered stop-time countdown inside the circle
* Added dynamic countdown urgency states:
  * ≤10 seconds:
    * yellow warning color
    * larger font
  * ≤5 seconds:
    * red danger color
    * even larger font
* Improved gameplay readability by prioritizing stop timing visually
* Added formatted PP values with thousands separators across gameplay UI
* Removed level bonus contribution from final score calculation
* League submissions now use pure PP score only

---

### ⚠️ Notes / Decisions

* Gameplay is now centered on precision and level progression, not run economy management
* RP is no longer part of active gameplay
* GP remains unchanged as the external economy
* Rewarded ads remain optional and only provide one continue opportunity per run
* Rewarded continue does not grant lives
* Safe Zone success still advances the run level
* Target hit is the only action that increases PP tier
* Target hit and Safe Zone hit can both be true on the same stop
* PP tier increases after confirming the reward summary, not immediately on stop
* Current max PP display always reflects the active tier for the current level
* Final score still uses the existing final score flow unless separately refactored
* League, GP, purchase, and ads systems remain compatible with the simplified gameplay flow
* Backend anti-cheat validation will need to validate PP tier progression in the future
* Final score is now equal to total accumulated PP only
* Run level no longer grants hidden bonus score
* League rankings now reflect pure precision performance
* Stop-time countdown is now the central gameplay focus element inside the circle
* Max PP was moved outside the circle to reduce visual competition with gameplay timing

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] RP no longer appears in active gameplay UI
* [x] Safe Zone renders as a single green zone
* [x] Safe Zone-only success keeps the current PP tier
* [x] Target hit advances the next level PP tier
* [x] PP tier clamps at Tier 60
* [x] PP calculation uses current tier max PP
* [x] Old PP multiplier no longer applies
* [x] Reward Summary displays earned PP and total PP
* [x] Target hit message displays next level max PP
* [x] Center circle displays current max PP
* [x] Rewarded continue can only be used once per run
* [x] Rewarded continue resumes the same failed level
* [x] Second failure finalizes the run
* [x] Level 60 can be played
* [x] Completing level 60 finalizes the run
* [x] Level 61 is never reached
* [x] Number formatting displays large PP values correctly
* [x] League run submission still works after run finalization
* [x] GP reward calculation still works after run finalization
* [x] Final score uses PP only
* [x] League submission uses PP-only final score
* [x] Countdown warning states trigger correctly at 10s and 5s
* [x] Countdown color transitions validated
* [x] Countdown size transitions validated
* [x] Max PP display positioning validated

---

### 📌 Next Session

Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* 🔄 Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (ready)

---

### 🧭 Current State

Current session: Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow  
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow

### Status:

✅ Completed

---

### 🎯 Objective

Implement the full weekly league settlement runtime, inactive player handling, updated ranking tie-breakers, promotion/relegation flow, reserved-slot management, and player-facing settlement visibility.

---

### 📦 Deliverables

* [x] Weekly entry cost system set to 10 GP
* [x] Inactive unpaid player state implemented
* [x] Active players ranked above inactive players
* [x] Updated active-player tie-breaker chain implemented
* [x] Updated inactive-player tie-breaker chain implemented
* [x] Regular division bottom-40% relegation implemented
* [x] Regular division promotion flow implemented
* [x] Penultimate ↔ last division special rules implemented
* [x] Last division closure logic implemented
* [x] Reserved slot loss rules implemented
* [x] Weekly settlement runtime implemented
* [x] Duplicate settlement protection implemented
* [x] Weekly settlement schedule implemented (Sunday 23:59 Europe/Lisbon)
* [x] Weekly league history generation implemented
* [x] Settlement visibility added to LeagueHomeScreen
* [x] Inactive player UI indicators implemented
* [x] Weekly settlement history states implemented
* [x] Mock repository runtime settlement flow implemented
* [x] Weekly runs cleanup after settlement implemented
* [x] Domain tests updated
* [x] Repository tests updated
* [x] Widget tests updated
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Updated `LeagueRankingCalculator`:

  * Active players now rank before inactive players
  * Removed obsolete second/third-best-run tie-breakers
  * Added new Session 17 tie-breaker chain:

    * Weekly score
    * Weekly active days
    * Weekly run count
    * Weekly average run score
    * Weekly best individual run
    * Lifetime run count
    * Lifetime average score
    * Oldest registration date
* Added inactive-player tie-breaker chain:

  * Lifetime run count
  * Lifetime average score
  * Oldest registration date
* Updated `LeagueSeasonSettlementCalculator`:

  * Bottom 40% relegation for regular divisions
  * Promotion flow aligned with division structure
  * Penultimate ↔ last division special settlement logic
  * Last division closure support
* Added `WeeklyLeagueSettlementSchedule`

  * Weekly settlement fixed to Sunday 23:59
  * Added backend timezone comments for future Europe/Lisbon authority
* Added `LeagueSeasonSettlementResult`
* Updated `WeeklyLeagueHistoryEntry`

  * Added:

    * `removedFromLeague`
    * `lostReservedSlot`
* Updated `WeeklyLeagueHistoryGenerator`

  * Settlement-based history generation
* Updated `MockLeagueRepository`

  * Runtime settlement execution
  * Duplicate settlement protection
  * Promotion/relegation application
  * Reserved slot management
  * Division closure cleanup
  * Weekly entry reset
  * Weekly run cleanup
  * History persistence
* Updated `LeagueHomeScreen`

  * Settlement information card
  * Settlement history visibility
  * Inactive player indicators
  * Europe/Lisbon settlement wording
  * Active/inactive entry status UI
* Updated tests:

  * Domain tests
  * Repository tests
  * Widget tests

---

### ⚠️ Notes / Decisions

* Active players are always ranked above inactive players
* Inactive players remain in league rankings until reservation loss/removal rules apply
* Regular divisions:

  * bottom 40% are relegated
  * promotion count structurally matches relegation count
* Penultimate ↔ last division uses special settlement rules
* Last division may close when not enough active promotion candidates exist
* Active players always preserve reserved slots
* Inactive players in the last division lose reserved slots
* Players removed from closed last divisions must re-enter the league manually
* Weekly settlement currently uses app runtime clock
* Future backend should enforce explicit Europe/Lisbon timezone authority
* UI settlement display is repository/domain-driven only
* No settlement calculations are performed inside widgets
* Weekly runs are cleared after settlement execution
* Duplicate settlement execution is blocked per season

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Active players rank above inactive players
* [x] Updated tie-breaker chain validated
* [x] Bottom 40% relegation validated
* [x] Promotion flow validated
* [x] Penultimate ↔ last division rules validated
* [x] Last division closure validated
* [x] Reserved slot loss rules validated
* [x] Duplicate settlement prevention validated
* [x] Weekly run cleanup validated
* [x] History generation validated
* [x] Settlement visibility validated
* [x] Inactive UI indicators validated

---

### 📌 Next Session

Session 18 — Last Division Expansion + League Re-entry Flow

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* 🔄 Session 18 — Last Division Expansion + League Re-entry Flow (ready)

---

### 🧭 Current State

Current session: Session 18 — Last Division Expansion + League Re-entry Flow
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 18 — Last Division Expansion + League Re-entry Flow

### Status:

✅ Completed

---

### 🎯 Objective

Implement automatic last division expansion and manual weekly league re-entry flow for players who lose their reserved slot after weekly settlement.

---

### 📦 Deliverables

* [x] Manual weekly league re-entry flow implemented
* [x] Re-entry requires weekly entry cost (10 GP)
* [x] Re-entry places player in current last division
* [x] Automatic last division creation when full
* [x] Division capacity scaling preserved
* [x] Players without reserved slot shown as outside the league
* [x] Re-entry CTA implemented in LeagueHomeScreen
* [x] PlayerProfile synchronization after entry/re-entry implemented
* [x] Duplicate league entry prevention implemented
* [x] GP validation added before entry/re-entry
* [x] Lost reserved slot entries excluded from division capacity usage
* [x] Stable division ordering added
* [x] Repository tests updated
* [x] Domain tests updated
* [x] Widget tests updated
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Updated `MockLeagueRepository`

  * Added re-entry handling for players without reserved slots
  * Added automatic last division expansion
  * Added safe division insertion ordering
  * Preserved settlement cleanup compatibility
  * Preserved duplicate-entry protection
* Updated `LeagueDivisionPolicy`

  * Lost reserved slot entries no longer count toward last division capacity
  * Preserved dynamic division growth rules
* Updated `LeagueHomeScreen`

  * Added outside league state
  * Added re-entry messaging
  * Added dynamic CTA:

    * `Enter Weekly League`
    * `Re-enter Weekly League`
  * Added GP validation before entry
  * Added PlayerProfile synchronization after entry
  * Added safer division fallback handling
  * Added GP clamp protection
* Updated repository tests

  * Re-entry after reserved slot loss
  * Automatic last division creation
  * Reserved slot capacity handling
  * Division expansion behavior
* Updated widget tests

  * Outside league UI state
  * Re-entry CTA
  * GP validation
  * PlayerProfile synchronization
* Updated domain tests

  * Dynamic division placement validation
  * Reserved slot exclusion validation

---

### ⚠️ Notes / Decisions

* Players without reserved slots are considered outside the league
* Re-entry always places the player into the current last division
* New last divisions are created automatically when full
* Division capacities continue doubling from Division 1
* Lost reserved slot players do not occupy division capacity
* Duplicate active entries are blocked
* GP deduction remains outside domain policy ownership
* Repository remains mock-first and backend-ready
* No division calculations are performed inside widgets
* UI remains repository/domain-driven only

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Re-entry flow validated
* [x] Automatic division expansion validated
* [x] Reserved slot exclusion validated
* [x] GP validation validated
* [x] Duplicate entry prevention validated
* [x] Outside league UI validated
* [x] PlayerProfile synchronization validated
* [x] Settlement compatibility validated

---

### 📌 Next Session

Session 19 — League Polish + Edge Case Hardening

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* 🔄 Session 19 — League Polish + Edge Case Hardening (ready)

---

### 🧭 Current State

Current session: Session 19 — League Polish + Edge Case Hardening
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 19 — League Polish + Edge Case Hardening

### Status:

✅ Completed

---

### 🎯 Objective

Polish and harden the weekly league system before advancing to Knockout development.

Focus areas:
- ranking integrity
- reserved slot consistency
- stale state handling
- re-entry robustness
- settlement edge cases
- runtime validation safety

---

### 📦 Deliverables

* [x] Reserved slot ranking filtering implemented
* [x] Invalid league run submission protection implemented
* [x] Outside-league player handling implemented
* [x] Snapshot request guards implemented
* [x] Stale PlayerProfile recovery implemented
* [x] Re-entry flow hardened
* [x] Ranking integrity protections added
* [x] Settlement edge-case handling improved
* [x] LeagueHomeScreen runtime consistency improved
* [x] Repository tests expanded
* [x] Domain tests expanded
* [x] Widget tests expanded
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Updated `MockLeagueRepository`

  * Players without reserved slots can no longer submit league runs
  * Players without reserved slots are excluded from runtime league participation
  * Re-entry flow now safely restores active participation
  * Settlement/runtime consistency improved
  * Ranking safety preserved after slot removal
* Updated `LeagueRankingCalculator`

  * Added reserved slot filtering inside ranking domain logic
  * Players outside the league are no longer ranked
  * Ranking consistency improved across:
    * runtime
    * snapshots
    * settlement
    * UI
  * Preserved deterministic tie-breaker chain
* Updated `LeagueHomeScreen`

  * UI no longer trusts stale local `PlayerProfile` league state
  * Repository state is now authoritative
  * Added safer snapshot request guards
  * Outside-league UI handling improved
  * Re-entry flow recovery improved
  * Snapshot loading for invalid league states prevented
* Updated repository tests

  * Reserved slot loss submission rejection
  * Ranking exclusion after slot loss
  * Re-entry after slot removal
  * Settlement/runtime edge cases
  * Division cleanup compatibility
* Updated domain tests

  * Reserved slot ranking exclusion
  * Snapshot threshold validation
  * Tie-breaker integrity validation
  * Settlement edge-case validation
  * Last division consistency validation
* Updated widget tests

  * Outside-league rendering
  * Re-entry recovery
  * Snapshot suppression validation
  * Stale profile recovery
  * GP synchronization validation
  * Reserved slot loss rendering

---

### ⚠️ Notes / Decisions

* Players without reserved slots are fully considered outside the weekly league
* Ranking validity is enforced inside domain/repository logic
* LeagueHomeScreen now relies on repository runtime state instead of stale local profile flags
* Snapshot requests are prevented for invalid league states
* Invalid run submissions are rejected before runtime insertion
* Tie-breaker determinism remains preserved for future backend authoritative validation
* Repository remains backend-ready and mock-first
* UI remains repository/domain-driven only
* Settlement compatibility preserved across all edge cases
* No competitive calculations moved into widgets

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Reserved slot exclusion validated
* [x] Invalid submission protection validated
* [x] Re-entry recovery validated
* [x] Outside league UI validated
* [x] Snapshot suppression validated
* [x] Stale profile recovery validated
* [x] Ranking consistency validated
* [x] Settlement compatibility validated

---

### 📌 Current Session

Session 20 — Knockout Structure + Registration Flow

Official knockout assumptions aligned:

* One monthly knockout tournament
* Registration cost is always 25 GP
* Registration uses explicit open / closed / in-progress lifecycle states
* Daily duels settle at 23:59 Europe/Lisbon
* Brackets support unlimited registrations, byes and dynamic opening eliminations
* Knockout duel scoring reuses league best-runs block logic without activity multipliers or bonus points
* Repechage preparation follows eliminated score, lifetime runs, lifetime average score and oldest registration tie-breakers

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* 🔄 Session 20 — Knockout Structure + Registration Flow (in progress)

---

### 🧭 Current State

Current session: Session 20 — Knockout Structure + Registration Flow
Status: Official tournament foundation aligned 🔄

---

## 🔄 Session Update

### Session: Session 20 — Knockout Foundation + Tournament Lifecycle

### Status:

✅ Completed

---

### 🎯 Objective

Implement the complete Knockout tournament foundation, including monthly registration lifecycle, dynamic bracket generation, knockout scoring rules, tournament runtime preparation, and repository/UI integration.

---

### 📦 Deliverables

* [x] Knockout feature architecture implemented
* [x] Monthly tournament lifecycle implemented
* [x] Tournament registration windows implemented
* [x] 25 GP entry cost implemented
* [x] Registration open / closed / in progress states implemented
* [x] Tournament schedule service implemented
* [x] Knockout repository contract implemented
* [x] Mock knockout repository implemented
* [x] Knockout registration validation implemented
* [x] Duplicate registration prevention implemented
* [x] GP validation implemented
* [x] Explicit tournament start flow implemented
* [x] Automatic in-progress protection without bracket implemented
* [x] Dynamic knockout bracket generation implemented
* [x] Unlimited registration support implemented
* [x] Opening elimination round generation implemented
* [x] Bye distribution implemented
* [x] 35→32 opening round reduction logic implemented
* [x] Knockout round model implemented
* [x] Knockout match model implemented
* [x] Knockout run model implemented
* [x] Knockout duel score model implemented
* [x] Knockout scoring calculator implemented
* [x] League-style best-runs block scoring implemented
* [x] Knockout no-bonus scoring rule implemented
* [x] Repechage selector implemented
* [x] Official repechage tie-breaker chain implemented
* [x] KnockoutHomeScreen implemented
* [x] Tournament structure preview implemented
* [x] Registration state UI implemented
* [x] Knockout navigation integrated into GameScreen
* [x] StoppyApp dependency injection updated
* [x] AuthGate dependency injection updated
* [x] Repository tests updated
* [x] Domain tests updated
* [x] Widget tests updated
* [x] Bracket generation tests added
* [x] Repechage tests added
* [x] Tournament lifecycle tests added
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Added complete `knockout` feature structure
* Added `KnockoutTournament`
* Added `KnockoutRound`
* Added `KnockoutMatch`
* Added `KnockoutRun`
* Added `KnockoutDuelScore`
* Added `KnockoutPlayerEntry`
* Added `KnockoutRegistrationResult`
* Added `KnockoutTournamentSchedule`
* Added `KnockoutBracketPlanner`
* Added `KnockoutDuelScoreCalculator`
* Added `KnockoutRepechageSelector`
* Added `KnockoutRepository`
* Added `MockKnockoutRepository`
* Added explicit monthly tournament lifecycle
* Added registration open/close runtime handling
* Added deterministic opening-round bracket generation
* Added unlimited player registration support
* Added support for non-power-of-two tournaments
* Added automatic bye generation
* Added repository protections against invalid tournament state transitions
* Added explicit `startTournament()` runtime flow
* Added protection against automatic `inProgress` state without rounds
* Added KnockoutHomeScreen registration flow
* Added tournament structure preview UI
* Added Knockout integration into GameScreen
* Added Knockout repository injection into app bootstrap
* Added extensive repository/domain/widget test coverage

---

### ⚠️ Notes / Decisions

* Knockout tournaments are monthly
* Registration opens before the next monthly tournament starts
* Registration cost is fixed at 25 GP
* Tournament progression is explicit and repository-driven
* Tournament state cannot automatically become `inProgress` without rounds
* Opening rounds dynamically eliminate excess players above the nearest lower power of two
* Bye allocation is automatic and deterministic
* Knockout scoring reuses league best-runs block logic
* No activity multipliers or bonus points are used in knockout scoring
* Repechage follows the official tie-breaker priority chain:

  * Eliminated duel score
  * Lifetime run count
  * Lifetime average run score
  * Oldest account
* Repository remains mock-first and backend-ready
* UI remains repository/domain-driven only
* No bracket calculations are performed inside widgets
* Active duel detection is repository-owned
* Knockout runs are submitted only in `RunMode.tournament`
* Daily round settlement advances winners, tracks eliminated players and starts the next round
* Bye players are carried into the next settlement pool automatically
* Zero-run duels use repechage winners when eligible eliminated players exist

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Tournament lifecycle validated
* [x] Registration flow validated
* [x] GP deduction validated
* [x] Duplicate registration prevention validated
* [x] Opening-round bracket generation validated
* [x] 35-player edge case validated
* [x] Bye generation validated
* [x] Repechage priority validated
* [x] Explicit tournament start flow validated
* [x] Knockout UI rendering validated
* [x] Active matchup detection validated
* [x] Knockout run submission validated
* [x] Daily duel settlement validated
* [x] Winner advancement validated
* [x] Loser elimination tracking validated
* [x] GameScreen tournament submission validated

---

### 📌 Next Session

Session 22 — Knockout Match Gameplay UX

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (ready)

---

### 🧭 Current State

Current session: Session 21 — Active Knockout Runtime + Duel Progression
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 21 — Active Knockout Runtime + Duel Progression

### Status:

✅ Completed

---

### 🎯 Objective

Implement active knockout runtime, duel progression, daily settlement flow, and tournament gameplay integration on top of the existing knockout tournament foundation.

---

### 📦 Deliverables

* [x] Active duel runtime implemented
* [x] `KnockoutDuelSnapshot` model implemented
* [x] Active matchup detection implemented
* [x] Knockout duel score tracking implemented
* [x] Knockout run submission flow implemented
* [x] `GameScreen` tournament mode integration implemented
* [x] Knockout duel scoring integrated with `KnockoutDuelScoreCalculator`
* [x] Daily duel settlement flow implemented
* [x] Winner advancement implemented
* [x] Loser elimination tracking implemented
* [x] Bye advancement implemented
* [x] Zero-run duel repechage flow implemented
* [x] Next-round generation implemented
* [x] Match completion + voided states implemented
* [x] Active Duel UI implemented in `KnockoutHomeScreen`
* [x] Duplicate knockout run submission protection implemented
* [x] Knockout submission retry safety improved
* [x] Knockout run ID collision risk reduced
* [x] Knockout runtime assertions hardened
* [x] Repository tests added/updated
* [x] Widget tests added/updated
* [x] `flutter analyze` passed
* [x] `flutter test` passed (181 tests)

---

### 🛠️ Work Done

* Added `KnockoutDuelSnapshot`
* Added `fetchActiveDuel()` to `KnockoutRepository`
* Added `submitKnockoutRun()` to `KnockoutRepository`
* Added `settleCurrentRound()` to `KnockoutRepository`
* Extended `MockKnockoutRepository`:

  * Active duel detection
  * Duel snapshot generation
  * Knockout run storage
  * Knockout score recalculation
  * Round settlement logic
  * Winner advancement
  * Loser elimination
  * Bye handling
  * Repechage advancement
  * Next-round generation
  * Duplicate run protection
* Added deterministic tie fallback logic
* Added voided duel handling for zero-run matches
* Added repechage candidate selection logic
* Added knockout duel score aggregation models/services
* Integrated tournament runtime flow into `GameScreen`
* Added guarded knockout run submission finalization flow
* Added retry-safe knockout submission logic
* Added safer knockout run ID generation
* Added Active Duel section to `KnockoutHomeScreen`
* Added knockout runtime UI states:

  * Active duel
  * Bye advancement
  * No active duel
  * Waiting for tournament start
* Added repository tests for:

  * Duel detection
  * Duel scoring
  * Settlement
  * Winner advancement
  * Elimination
  * Repechage
  * Duplicate submission protection
* Added widget tests for knockout duel UI
* Added `GameScreen` tournament submission tests
* Updated `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Knockout runtime remains repository-driven and backend-ready
* Gameplay runtime remains separated from tournament settlement logic
* UI layers do not calculate duel winners or bracket state
* Repechage remains deterministic and service-driven
* Settlement flow is deterministic and mock-backend safe
* Tournament scoring intentionally excludes activity multipliers and bonus systems
* Knockout scoring reuses league best-runs block calculation logic
* Duplicate knockout submissions are now guarded at repository level
* Knockout finalization flow now supports safer retry behaviour
* Zero-run duels are marked as `voided` instead of forcing artificial winners
* Repechage advancement is deterministic and ranking-based
* Tie fallback currently uses lifetime stats and oldest account age
* Future backend should enforce authoritative settlement timing and submission locking
* UI runtime state is repository/domain-driven only
* No knockout duel calculations are performed inside widgets

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Active duel detection validated
* [x] Knockout duel score calculation validated
* [x] Winner advancement validated
* [x] Loser elimination validated
* [x] Bye advancement validated
* [x] Repechage flow validated
* [x] Duplicate submission protection validated
* [x] Knockout finalization flow validated
* [x] Active Duel UI validated
* [x] Tournament runtime integration validated

---

### 📌 Next Session

Session 22 — Knockout Duel UI Polish + Player Tournament Status

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* 🔄 Session 22 — Knockout Duel UI Polish + Player Tournament Status (ready)

---

### 🧭 Current State

Current session: Session 22 — Knockout Duel UI Polish + Player Tournament Status
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 22 — Knockout Duel UI Polish + Player Tournament Status

### Status:

✅ Completed

---

### 🎯 Objective

Polish the active knockout duel UI and implement clear player-facing tournament status states for the monthly Knockout system.

---

### 📦 Deliverables

* [x] `KnockoutPlayerStatus` domain model implemented
* [x] Player tournament states implemented:
  * [x] not registered
  * [x] registered waiting for tournament start
  * [x] active duel
  * [x] bye waiting for next round
  * [x] eliminated
  * [x] tournament champion
  * [x] tournament completed
* [x] `fetchPlayerStatus()` added to `KnockoutRepository`
* [x] `fetchPlayerStatus()` implemented in `MockKnockoutRepository`
* [x] Champion tracking added to `KnockoutTournament`
* [x] Champion persistence integrated into tournament settlement flow
* [x] Active duel status UI added to `KnockoutHomeScreen`
* [x] Opponent details UI added
* [x] Duel score summary UI added
* [x] Run count UI added
* [x] Round settlement time UI added
* [x] Bye state UI implemented
* [x] Eliminated state UI implemented
* [x] Champion state UI implemented
* [x] Tournament completed state UI implemented
* [x] Tournament CTA only enabled for active duel state
* [x] Tournament run flow integrated into `GameScreen`
* [x] `RunMode.tournament` gameplay flow connected
* [x] Knockout run submission flow integrated into game finalization
* [x] Duplicate knockout run submission protection implemented
* [x] Knockout submission acceptance validation implemented
* [x] Repository-driven tournament runtime preserved
* [x] UI kept free of tournament calculation logic
* [x] Repechage runtime compatibility preserved
* [x] Bye advancement compatibility preserved
* [x] Tournament completion semantics corrected for non-participants
* [x] Defensive `activeDuel` snapshot assertion added
* [x] Tournament model `copyWith()` null-reset support added
* [x] Champion consistency assertions added
* [x] Repository tests expanded
* [x] Domain tests expanded
* [x] Widget tests expanded
* [x] Edge-case tests added:
  * [x] duplicate knockout submissions
  * [x] post-settlement submission rejection
  * [x] outsider completion status
  * [x] active duel play eligibility
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Added `KnockoutPlayerStatus`
* Added player-facing tournament runtime states
* Added `fetchPlayerStatus()` to `KnockoutRepository`
* Extended `MockKnockoutRepository` with player status runtime flow
* Added champion tracking to `KnockoutTournament`
* Added champion settlement integration
* Polished `KnockoutHomeScreen`
* Added Tournament Status section
* Added opponent runtime details
* Added duel score UI
* Added run count UI
* Added round settlement time UI
* Added active duel CTA flow
* Added active duel CTA gating
* Integrated tournament gameplay flow into `GameScreen`
* Added `RunMode.tournament` runtime integration
* Added guarded tournament run submission flow
* Added knockout submission acceptance validation
* Hardened tournament runtime assertions
* Added non-participant completion safeguards
* Added champion consistency validation
* Improved tournament model `copyWith()` safety
* Added repository tests for:
  * player runtime states
  * champion flow
  * outsider completion handling
  * duplicate submission handling
  * post-settlement rejection
* Added domain tests for:
  * tournament player status
  * active duel eligibility
  * runtime assertions
* Added widget tests for:
  * active duel state
  * waiting state
  * bye state
  * eliminated state
  * champion state
  * completed state
  * CTA enable/disable behaviour
* Updated knockout gameplay integration tests
* Updated `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Knockout runtime remains repository/domain-driven
* UI layers do not calculate duel winners or tournament advancement
* `GameScreen` only submits finalized tournament scores
* Tournament settlement authority remains centralized in repository logic
* Knockout gameplay remains isolated from tournament progression systems
* Tournament CTA is only enabled for active duel states
* Non-participants no longer receive `tournamentCompleted` status
* Active duel states now require a valid duel snapshot
* Champion state persists after final settlement
* Knockout submission flow now validates accepted/rejected submissions
* Tournament runtime remains deterministic and backend-ready
* Repechage and bye runtime flows remain fully compatible
* Tournament scoring intentionally excludes gameplay multipliers and bonus systems
* No knockout tournament calculations are performed inside widgets

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Player runtime state flow validated
* [x] Active duel runtime validated
* [x] Tournament CTA gating validated
* [x] Champion flow validated
* [x] Tournament completion semantics validated
* [x] Duplicate submission rejection validated
* [x] Post-settlement submission rejection validated
* [x] Active duel eligibility validated
* [x] Knockout gameplay integration validated
* [x] Widget runtime states validated

---

### 📌 Next Session

Session 23 — Knockout Tournament History + Records

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* 🔄 Session 23 — Knockout Tournament History + Records (ready)

---

### 🧭 Current State

Current session: Session 23 — Knockout Tournament History + Records  
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 23 — Knockout Tournament History + Records

### Status:

✅ Completed

---

### 🎯 Objective

Implement persistent knockout tournament history, player knockout records, and completed tournament result tracking with scalable player-facing records/history UI.

---

### 📦 Deliverables

* [x] `KnockoutTournamentHistoryEntry` domain model implemented
* [x] `KnockoutPlayerRecords` domain model implemented
* [x] Knockout tournament outcome enum implemented
* [x] Outcome label extension implemented
* [x] Completed tournament history generation implemented
* [x] Persistent player knockout records implemented
* [x] Champion history tracking implemented
* [x] Eliminated player history tracking implemented
* [x] Final round reached tracking implemented
* [x] Best duel score tracking implemented
* [x] Tournament played count tracking implemented
* [x] Tournament won count tracking implemented
* [x] Non-participant exclusion from history/records implemented
* [x] `fetchPlayerHistory()` added to `KnockoutRepository`
* [x] `fetchPlayerRecords()` added to `KnockoutRepository`
* [x] History persistence implemented in `MockKnockoutRepository`
* [x] Personal records persistence implemented in `MockKnockoutRepository`
* [x] Duplicate completed tournament recording prevention implemented
* [x] Seeded history injection support implemented for tests
* [x] Seeded records injection support implemented for tests
* [x] History sorting by newest completion implemented
* [x] Personal Knockout Records UI card implemented
* [x] Tournament History UI card implemented
* [x] History visible entry cap implemented
* [x] Hidden history overflow indicator implemented
* [x] Parallelized tournament state loading implemented
* [x] `didUpdateWidget()` profile synchronization implemented
* [x] Shared `DateTimeFormatter` utility implemented
* [x] Removed unused `_ActiveDuelSection` parameters
* [x] Reduced UI-side opponent lookup responsibilities
* [x] Repository-driven records/history architecture preserved
* [x] UI kept free of tournament calculation logic
* [x] Repechage/runtime/history compatibility preserved
* [x] Repository tests expanded
* [x] Domain tests expanded
* [x] Widget tests expanded
* [x] Edge-case tests added:

  * [x] history ordering
  * [x] seeded cumulative records
  * [x] best duel score preservation
  * [x] hidden history limit rendering
  * [x] `didUpdateWidget()` synchronization
* [x] `KnockoutPlayerRecords.copyWith()` tests added
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Added `KnockoutTournamentHistoryEntry`
* Added `KnockoutPlayerRecords`
* Added knockout tournament outcome enum + labels
* Extended `KnockoutRepository`
* Extended `MockKnockoutRepository`
* Added completed tournament history generation flow
* Added persistent player records flow
* Added tournament played/won tracking
* Added best duel score tracking
* Added final round tracking
* Added champion history tracking
* Added eliminated history tracking
* Added duplicate completion recording safeguards
* Added seeded history/records support for deterministic testing
* Added history sorting
* Added Personal Knockout Records section
* Added Tournament History section
* Added capped history rendering
* Added hidden history overflow indicator
* Parallelized async tournament state loading
* Added `didUpdateWidget()` synchronization flow
* Added shared `DateTimeFormatter`
* Removed unused `_ActiveDuelSection` parameters
* Reduced UI-side tournament lookup responsibilities
* Added repository tests for:

  * history generation
  * champion records
  * eliminated records
  * history ordering
  * cumulative records
  * best duel score preservation
  * outsider exclusion
* Added widget tests for:

  * records rendering
  * history rendering
  * hidden history limit
  * profile synchronization
* Added domain tests for:

  * records defaults
  * `copyWith()` behaviour
* Updated `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Knockout records/history remain fully repository-driven
* UI layers do not calculate tournament statistics
* Completed tournament recording is deterministic and duplicate-safe
* History rendering now scales safely with capped visible entries
* Repository supports seeded history/records for deterministic testing
* Tournament runtime remains backend-ready
* Repechage and bye runtime compatibility fully preserved
* Tournament settlement authority remains centralized in repository logic
* No knockout tournament calculations are performed inside widgets

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Champion history validated
* [x] Eliminated player history validated
* [x] History ordering validated
* [x] Cumulative records validated
* [x] Best duel score preservation validated
* [x] Hidden history limit validated
* [x] `didUpdateWidget()` synchronization validated
* [x] Non-participant exclusion validated
* [x] Records rendering validated
* [x] Tournament history rendering validated
* [x] Knockout runtime compatibility validated

---

### 📌 Next Session

Session 24 — Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* 🔄 Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (ready)

---

### 🧭 Current State

Current session: Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish

### Status:

✅ Completed

---

### 🎯 Objective

Implement a historical Knockout Hall of Fame while simplifying player Knockout records and clearly separating global champion recognition from player-specific statistics.

---

### 📦 Deliverables

* [x] `KnockoutHallOfFameEntry` domain model implemented
* [x] `fetchHallOfFame()` added to `KnockoutRepository`
* [x] Hall of Fame aggregation implemented in `MockKnockoutRepository`
* [x] Historical champion tracking integrated with tournament settlement
* [x] Champion-only Hall of Fame implemented
* [x] Title count aggregation per champion implemented
* [x] Deterministic Hall of Fame ordering implemented
* [x] Knockout Hall of Fame UI card implemented
* [x] Empty Hall of Fame state implemented
* [x] Player records simplified
* [x] Titles won retained in player records
* [x] Best tournament result retained in player records
* [x] Personal best duel score removed from player records
* [x] Personal best duel score removed from tournament history entries
* [x] Tournament history recording flow updated
* [x] Historical champion aggregation preserved across seeded history
* [x] Repository-driven Hall of Fame architecture preserved
* [x] UI kept free of Hall of Fame calculation logic
* [x] Repository tests expanded
* [x] Domain tests expanded
* [x] Widget tests expanded
* [x] `flutter analyze` passed
* [x] `flutter test` passed (204 tests)

---

### 🛠️ Work Done

* Added `KnockoutHallOfFameEntry`
* Extended `KnockoutRepository`
* Extended `MockKnockoutRepository`
* Added Hall of Fame aggregation flow
* Added champion title counting
* Added deterministic Hall of Fame ordering
* Added Hall of Fame repository API
* Added Hall of Fame UI section
* Added Hall of Fame empty-state handling
* Simplified `KnockoutPlayerRecords`
* Removed personal best duel score tracking
* Removed best duel score persistence from tournament history
* Updated completed tournament history recording
* Preserved player titles won tracking
* Preserved best tournament result tracking
* Preserved history ordering behaviour
* Preserved duplicate tournament completion protection
* Preserved seeded history support for deterministic testing
* Added repository tests for Hall of Fame aggregation
* Added widget tests for Hall of Fame rendering
* Updated champion-state UI validation
* Updated personal records validation

---

### ⚠️ Notes / Decisions

* Hall of Fame intentionally includes champions only
* Hall of Fame shows only title counts
* Seasonal rankings were intentionally not implemented
* Ranking-point systems were intentionally not implemented
* Best duel scores were intentionally removed from Hall of Fame scope
* Player progression statistics remain separate from Hall of Fame data
* Hall of Fame remains fully repository-driven
* UI performs no Hall of Fame calculations
* Historical champion aggregation remains deterministic
* Backend-ready architecture preserved

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Hall of Fame aggregation validated
* [x] Champion-only filtering validated
* [x] Title count accumulation validated
* [x] Hall of Fame ordering validated
* [x] Empty Hall of Fame state validated
* [x] Champion history tracking validated
* [x] Player records validation preserved
* [x] Tournament history validation preserved
* [x] Knockout runtime compatibility validated

---

### 📌 Next Session

Session 25 — Competitive Profile + Knockout Statistics Polish

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* 🔄 Session 25 — Competitive Profile + Knockout Statistics Polish (ready)

---

### 🧭 Current State

Current session: Session 25 — Competitive Profile + Knockout Statistics Polish

Status: Ready ⏳

---

Claro — aqui está a atualização da **Session 25** no mesmo formato do ficheiro anterior.

## 🔄 Session Update

### Session: Session 25 — Competitive Profile + Knockout Statistics Polish

### Status:

✅ Completed

---

### 🎯 Objective

Expand player-facing competitive statistics by improving Knockout personal stats, polishing Hall of Fame champion entries, and introducing a combined competitive achievements view for League and Knockout.

---

### 📦 Deliverables

* [x] Knockout player records expanded
* [x] Total duels played tracking implemented
* [x] Total duels won tracking implemented
* [x] Duel win percentage implemented
* [x] Tournaments participated tracking implemented
* [x] Best round reached tracking implemented
* [x] Repechage advancement excluded from duel wins
* [x] Hall of Fame champion-only behaviour preserved
* [x] Hall of Fame tournament win months/years added
* [x] Hall of Fame title month aggregation implemented
* [x] Hall of Fame title month ordering made deterministic
* [x] Hall of Fame UI updated with champion name, title count and won months
* [x] `DateTimeFormatter` utility added
* [x] Domain presentation labels removed where appropriate
* [x] League achievements model implemented
* [x] Best division reached tracking implemented
* [x] Promotions count implemented
* [x] Relegations count implemented
* [x] League achievements repository projection added
* [x] Competitive Achievements UI section implemented
* [x] League and Knockout achievements shown separately in one section
* [x] `LeagueRepository` passed into `KnockoutHomeScreen`
* [x] Knockout UI kept repository/domain-driven
* [x] Tests updated for records, Hall of Fame and achievements
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Expanded `KnockoutPlayerRecords` with:

  * tournaments played
  * tournaments won
  * highest round reached
  * total duels played
  * total duels won
  * duel win percentage
* Updated Knockout records aggregation in `MockKnockoutRepository`
* Ensured repechage advancement does not count as a direct duel win
* Updated Hall of Fame entries to store won tournament months
* Preserved champion-only Hall of Fame aggregation
* Added deterministic title month storage and validation
* Removed UI labels from Hall of Fame domain model
* Added shared `DateTimeFormatter`
* Updated `KnockoutHomeScreen` to format dates/months in the UI layer
* Added `PlayerLeagueAchievements`
* Added `fetchPlayerAchievements()` to `LeagueRepository`
* Implemented League achievements projection in `MockLeagueRepository`
* Added Competitive Achievements section to Knockout UI
* Displayed League achievements:

  * best division reached
  * promotions
  * relegations
* Displayed Knockout achievements:

  * best round reached
  * tournaments participated
  * duel win percentage
  * total duels played
* Updated domain tests
* Updated repository tests
* Updated widget tests
* Removed obsolete references to domain presentation labels

---

### ⚠️ Notes / Decisions

* No Knockout rewards were implemented
* No GP prizes were implemented
* No ranking points were implemented
* No seasonal ranking ladders were implemented
* No new economy system was introduced
* Hall of Fame remains champion-only
* Hall of Fame remains repository-driven
* Competitive achievements are repository/domain-driven
* UI performs formatting only and does not calculate competitive statistics
* League and Knockout achievements remain separate but visible together
* Repechage advancement is not counted as a duel win
* Backend-ready mock-first architecture preserved

---

### 🧪 Validation

* [x] flutter analyze
* [x] flutter test
* [x] Knockout expanded records validated
* [x] Duel win percentage validated
* [x] Repechage win exclusion validated
* [x] Hall of Fame champion-only filtering validated
* [x] Hall of Fame title month aggregation validated
* [x] Hall of Fame deterministic ordering validated
* [x] League achievements projection validated
* [x] Competitive Achievements UI validated
* [x] Date formatting utility validated
* [x] Removed domain label references validated
* [x] Existing Knockout runtime compatibility preserved
* [x] Existing League settlement compatibility preserved

---

### 📌 Next Session

Session 26 — Backend Foundation + Data Persistence Planning

Suggested focus:

* [ ] Define backend architecture direction
* [ ] Decide Firebase vs custom backend
* [ ] Map current repositories to backend contracts
* [ ] Identify authoritative server-side validations
* [ ] Plan persistence for player profiles
* [ ] Plan persistence for League state
* [ ] Plan persistence for Knockout tournaments
* [ ] Plan anti-cheat validation boundaries

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish (completed)
* 🔄 Session 26 — Backend Foundation + Data Persistence Planning (ready)

---

### 🧭 Current State

Current session: Session 26 — Backend Foundation + Data Persistence Planning

Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 26 — Backend Foundation + Data Persistence Planning

### Status:

✅ Completed

---

### 🎯 Objective

Prepare the long-term backend architecture, persistence strategy, API surface, and anti-cheat foundations required to migrate the current mock-first implementation toward a production-ready server-authoritative platform.

---

### 📦 Deliverables

* [x] Backend architecture plan created
* [x] Custom backend direction finalized
* [x] PostgreSQL persistence strategy documented
* [x] REST API strategy documented
* [x] Client vs server responsibilities documented
* [x] Server-authoritative rules documented
* [x] Backend architecture section added to Architecture.md
* [x] Anti-cheat plan created
* [x] Client trust boundaries documented
* [x] Future validation strategy documented
* [x] Settlement protection rules documented
* [x] Replay/event-log strategy documented
* [x] Persistence mapping created
* [x] League persistence requirements documented
* [x] Knockout persistence requirements documented
* [x] Hall of Fame persistence requirements documented
* [x] Future API plan created
* [x] Auth endpoints documented
* [x] Player endpoints documented
* [x] League endpoints documented
* [x] Knockout endpoints documented
* [x] Gameplay submission endpoints documented
* [x] Store/economy endpoints documented
* [x] Internal settlement endpoints documented
* [x] Backend implementation intentionally deferred
* [x] No gameplay changes introduced
* [x] No League runtime changes introduced
* [x] No Knockout runtime changes introduced
* [x] flutter analyze passed
* [x] flutter test passed (208 tests)

---

### 🛠️ Work Done

* Created `docs/Backend_Plan.md`
* Defined target architecture:

  * Flutter Client
  * Custom Backend API
  * PostgreSQL
  * REST API
  * Server-authoritative competitive logic

* Documented client responsibilities:

  * UI
  * local rendering
  * input collection
  * temporary state

* Documented server responsibilities:

  * authentication
  * GP economy
  * purchases
  * league participation
  * league settlement
  * knockout lifecycle
  * Hall of Fame
  * achievements
  * run validation
  * anti-cheat validation

* Defined authoritative ownership for:

  * GP balances
  * purchases
  * league entry
  * league rankings
  * league settlements
  * knockout registration
  * knockout duel results
  * knockout advancement
  * Hall of Fame
  * competitive achievements

* Updated `docs/Architecture.md`

  * Added future backend architecture section
  * Preserved repository-contract architecture
  * Preserved mock repositories for testing
  * Documented backend repository replacement strategy

* Created `docs/Anti_Cheat_Plan.md`

  * Defined client-not-trusted model
  * Documented run validation requirements
  * Documented PP progression validation
  * Documented tier progression validation
  * Documented duplicate submission protection
  * Documented settlement authority requirements
  * Added replay/event-log strategy

* Created `docs/Persistence_Map.md`

  * Mapped PlayerProfile persistence
  * Mapped League persistence
  * Mapped Knockout persistence
  * Mapped Hall of Fame persistence
  * Defined future PostgreSQL ownership
  * Documented validation requirements per entity

* Created `docs/API_Plan.md`

  * Auth endpoints
  * Player endpoints
  * League endpoints
  * Knockout endpoints
  * Gameplay submission endpoints
  * Store/economy endpoints
  * Internal settlement endpoints

---

### ⚠️ Notes / Decisions

* Firebase is no longer the recommended backend direction
* Custom backend is the official target architecture
* PostgreSQL is the planned primary database
* REST API is the planned first integration layer
* Competitive state must remain server-authoritative
* Mock repositories remain the current runtime implementation
* Repository contracts remain the migration boundary
* UI remains isolated from backend implementation details
* League and Knockout rules remain unchanged
* Anti-cheat validation is planned but not yet implemented
* Replay/event-log storage remains a future capability
* No networking layer was introduced during this session
* No persistence layer was implemented during this session

---

### 🧪 Validation

* [x] Backend architecture documentation reviewed
* [x] Anti-cheat documentation reviewed
* [x] Persistence mapping reviewed
* [x] API plan reviewed
* [x] Architecture documentation updated
* [x] No runtime behaviour changed
* [x] No gameplay behaviour changed
* [x] No league calculations changed
* [x] No knockout calculations changed
* [x] flutter analyze passed
* [x] flutter test passed (208 tests)

---

### 📌 Next Session

Session 27 — Backend Repository Contracts Preparation

Planned focus:

* [ ] DTO architecture
* [ ] API response models
* [ ] Serialization strategy
* [ ] BackendAuthRepository preparation
* [ ] BackendLeagueRepository preparation
* [ ] BackendKnockoutRepository preparation
* [ ] Result/error model standardization
* [ ] Mock → Backend migration path preparation

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish (completed)
* ✅ Session 26 — Backend Foundation + Data Persistence Planning (completed)
* 🔄 Session 27 — Backend Repository Contracts Preparation (ready)

---

### 🧭 Current State

Current session: Session 27 — Backend Repository Contracts Preparation

Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 27 — Backend Repository Contracts Preparation

### Status:

✅ Completed

---

### 🎯 Objective

Prepare the backend integration foundation required for future REST API + PostgreSQL connectivity while preserving the existing mock-driven architecture, repository contracts, gameplay systems, league runtime, and knockout runtime.

---

### 📦 Deliverables

* [x] Core backend architecture created under `lib/core/backend`
* [x] Standardized API response envelope implemented
* [x] `ApiResponse<T>` model implemented
* [x] `ApiResult<T>` result abstraction implemented
* [x] `ApiError` infrastructure implemented
* [x] `ApiException` infrastructure implemented
* [x] Backend repository placeholder strategy implemented
* [x] `BackendApiClient` contract created
* [x] Auth DTO architecture introduced
* [x] League DTO architecture introduced
* [x] Knockout DTO architecture introduced
* [x] Explicit serialization strategy established
* [x] Future REST endpoint constants documented
* [x] `BackendAuthRepository` skeleton implemented
* [x] `BackendLeagueRepository` skeleton implemented
* [x] `BackendKnockoutRepository` skeleton implemented
* [x] Repository migration boundary preserved
* [x] Mock repositories preserved unchanged
* [x] Existing repository contracts preserved unchanged
* [x] Backend repositories configured to fail explicitly until connected
* [x] DTO → Domain boundary documented
* [x] API envelope strategy documented
* [x] API error strategy documented
* [x] Mock → Backend migration path documented
* [x] Server-authoritative ownership documented
* [x] PostgreSQL persistence ownership documented
* [x] Validation ownership documented
* [x] Architecture documentation updated
* [x] API plan documentation updated
* [x] Persistence mapping documentation updated
* [x] Backend architecture tests added
* [x] DTO serialization tests added
* [x] Backend repository skeleton tests added
* [x] No networking implementation introduced
* [x] No gameplay changes introduced
* [x] No League runtime changes introduced
* [x] No Knockout runtime changes introduced
* [x] flutter analyze passed
* [x] flutter test passed (214 tests)

---

### 🛠️ Work Done

* Created backend foundation inside:

  * `lib/core/backend/`

* Implemented:

  * `ApiResponse<T>`
  * `ApiResult<T>`
  * `ApiError`
  * `ApiException`
  * `BackendApiClient`
  * Backend repository placeholder helper

* Introduced DTO architecture for:

  * Authentication
  * League runs
  * Knockout runs

* Established serialization strategy:

  * Explicit `fromJson`
  * Explicit `toJson`
  * DTO ↔ Domain separation

* Created backend repository skeletons:

  * `BackendAuthRepository`
  * `BackendLeagueRepository`
  * `BackendKnockoutRepository`

* Added future REST endpoint preparation:

  * Auth endpoints
  * Player endpoints
  * League endpoints
  * Knockout endpoints
  * Run submission endpoints

* Preserved architecture boundary:

  * UI
  * Domain Models
  * Repository Contracts
  * Mock Repositories
  * Future Backend Repositories

* Updated `docs/Architecture.md`

  * Added repository migration architecture
  * Added DTO boundary documentation
  * Added API result/error strategy
  * Added server-authoritative ownership section

* Updated `docs/API_Plan.md`

  * Added standardized API envelope
  * Added DTO strategy
  * Added backend repository expectations
  * Expanded future endpoint ownership rules

* Updated `docs/Persistence_Map.md`

  * Expanded persistence ownership definitions
  * Added validation ownership rules
  * Added migration path documentation
  * Added auditability requirements

---

### ⚠️ Notes / Decisions

* Mock repositories remain the active runtime implementation
* Backend repositories are intentionally disconnected
* Repository contracts remain the migration boundary
* UI remains isolated from backend implementation details
* DTOs remain data-layer only
* Domain models remain backend-agnostic
* Competitive state remains server-authoritative
* PostgreSQL remains the planned primary database
* REST API remains the planned integration layer
* Dependency injection strategy is deferred to the next session
* Networking implementation is intentionally deferred
* No persistence implementation was introduced
* No runtime behavior changed during this session

---

### 🧪 Validation

* [x] API response architecture reviewed
* [x] API error architecture reviewed
* [x] Backend repository architecture reviewed
* [x] DTO architecture reviewed
* [x] Serialization strategy reviewed
* [x] Architecture documentation reviewed
* [x] API plan reviewed
* [x] Persistence mapping reviewed
* [x] Repository boundaries preserved
* [x] No runtime behaviour changed
* [x] No gameplay behaviour changed
* [x] No league calculations changed
* [x] No knockout calculations changed
* [x] flutter analyze passed
* [x] flutter test passed (214 tests)

---

### 📌 Next Session

Session 28 — Backend Integration Layer + Repository Wiring Preparation

Planned focus:

* [ ] Environment configuration strategy
* [ ] Dependency injection preparation
* [ ] Repository factory architecture
* [ ] Backend repository selection by environment
* [ ] Auth session/token abstraction
* [ ] DTO ↔ Domain mapper layer
* [ ] API error → domain error mapping
* [ ] BackendApiClient implementation preparation
* [ ] Mock ↔ Backend switching infrastructure

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League Structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish (completed)
* ✅ Session 26 — Backend Foundation + Data Persistence Planning (completed)
* ✅ Session 27 — Backend Repository Contracts Preparation (completed)
* 🔄 Session 28 — Backend Integration Layer + Repository Wiring Preparation (ready)
---

### 🧭 Current State

Current session: Session 28 — Backend Integration Layer + Repository Wiring Preparation

Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 28 — Backend Integration Layer + Repository Wiring Preparation

### Status:

✅ Completed

---

### 🎯 Objective

Prepare the backend integration layer and repository wiring infrastructure required for future Node.js + PostgreSQL connectivity while preserving the existing mock-driven runtime, gameplay systems, league runtime, knockout runtime, repository contracts, and UI architecture.

---

### 📦 Deliverables

* [x] Environment configuration architecture implemented
* [x] `AppEnvironment` introduced
* [x] Repository runtime selection implemented
* [x] Mock runtime configuration implemented
* [x] Backend runtime configuration implemented
* [x] Dart define environment loading implemented
* [x] Repository factory architecture implemented
* [x] `RepositoryFactory` introduced
* [x] Repository composition root implemented
* [x] Runtime repository selection implemented
* [x] Mock repository bundle wiring implemented
* [x] Backend repository bundle wiring implemented
* [x] Auth session abstraction implemented
* [x] `AuthSession` model implemented
* [x] `AuthSessionStore` contract implemented
* [x] `InMemoryAuthSessionStore` implemented
* [x] Session expiration support implemented
* [x] Session refresh preparation implemented
* [x] Backend API client preparation implemented
* [x] `PendingBackendApiClient` implemented
* [x] Backend configuration integration implemented
* [x] Future authentication header preparation implemented
* [x] Explicit backend placeholder strategy preserved
* [x] DTO ↔ Domain mapper architecture implemented
* [x] Generic `DomainMapper` abstraction implemented
* [x] Auth DTO mapper implemented
* [x] Player profile DTO mapper implemented
* [x] Weekly league run DTO mapper implemented
* [x] Knockout run DTO mapper implemented
* [x] Explicit serialization boundaries preserved
* [x] API error → domain error mapping implemented
* [x] `DomainErrorMapper` implemented
* [x] Repository exception mapping implemented
* [x] Authentication exception mapping implemented
* [x] Backend error isolation implemented
* [x] Repository switching infrastructure implemented
* [x] Mock ↔ Backend runtime switching implemented
* [x] Main application wiring migrated to factory architecture
* [x] `main.dart` integrated with repository factory
* [x] `AuthGate` integrated with factory-provided repositories
* [x] Test injection compatibility preserved
* [x] Existing repository contracts preserved unchanged
* [x] Existing mock repositories preserved unchanged
* [x] Existing gameplay systems preserved unchanged
* [x] Existing league runtime preserved unchanged
* [x] Existing knockout runtime preserved unchanged
* [x] Architecture documentation updated
* [x] API plan documentation updated
* [x] Persistence mapping documentation updated
* [x] Environment configuration tests added
* [x] Repository factory tests added
* [x] Auth session tests added
* [x] Backend client placeholder tests added
* [x] Domain error mapper tests added
* [x] DTO mapper tests added
* [x] No networking implementation introduced
* [x] No persistence implementation introduced
* [x] No gameplay changes introduced
* [x] No League runtime changes introduced
* [x] No Knockout runtime changes introduced
* [x] flutter analyze passed
* [x] flutter test passed (224 tests)

---

### 🛠️ Work Done

* Created environment configuration architecture:

  * `AppEnvironment`
  * `RepositoryRuntime`
  * Runtime selection via Dart defines
  * Backend URL configuration

* Implemented repository composition root:

  * `RepositoryFactory`
  * Mock repository bundle creation
  * Backend repository bundle creation
  * Runtime-based repository selection

* Introduced authentication session infrastructure:

  * `AuthSession`
  * `AuthSessionStore`
  * `InMemoryAuthSessionStore`
  * Session lifecycle preparation

* Implemented backend client preparation:

  * `PendingBackendApiClient`
  * Backend configuration integration
  * Session-aware future networking preparation
  * Explicit failure strategy maintained

* Implemented DTO ↔ Domain mapping architecture:

  * Generic `DomainMapper`
  * `PlayerProfileMapper`
  * `WeeklyLeagueRunMapper`
  * `KnockoutRunMapper`

* Introduced DTO models:

  * `AuthRequestDto`
  * `PlayerProfileDto`
  * `WeeklyLeagueRunDto`
  * `KnockoutRunDto`

* Implemented backend error translation layer:

  * `DomainErrorMapper`
  * Repository exception mapping
  * Authentication exception mapping
  * Backend error isolation

* Updated application composition:

  * `main.dart`
  * Repository factory integration
  * Environment-driven repository resolution
  * Test injection preservation

* Updated documentation:

  * `docs/Architecture.md`
  * `docs/API_Plan.md`
  * `docs/Persistence_Map.md`

---

### ⚠️ Notes / Decisions

* Mock repositories remain the active runtime implementation
* Backend runtime remains optional and disconnected
* `PendingBackendApiClient` intentionally throws explicit errors
* Repository contracts remain the migration boundary
* DTOs remain data-layer only
* Domain models remain backend-agnostic
* UI remains isolated from backend implementation details
* Authentication persistence remains in-memory only
* Secure storage integration is deferred
* Networking implementation is intentionally deferred
* Dependency injection framework is intentionally deferred
* Competitive state remains server-authoritative
* PostgreSQL remains the planned primary database
* REST API remains the planned integration layer
* No persistence implementation was introduced
* No runtime behaviour changed during this session

---

### 🧪 Validation

* [x] Environment architecture reviewed
* [x] Repository factory architecture reviewed
* [x] Auth session architecture reviewed
* [x] Backend client architecture reviewed
* [x] DTO architecture reviewed
* [x] Domain mapper architecture reviewed
* [x] Error mapping architecture reviewed
* [x] Repository boundaries preserved
* [x] Mock runtime preserved
* [x] Backend runtime preparation reviewed
* [x] Documentation reviewed
* [x] No runtime behaviour changed
* [x] No gameplay behaviour changed
* [x] No league calculations changed
* [x] No knockout calculations changed
* [x] flutter analyze passed
* [x] flutter test passed (224 tests)

---

### 📌 Next Session

Session 29 — Backend API Contracts + Serialization Hardening

Planned focus:

* [ ] Final REST API contract definitions
* [ ] Standardized request/response schemas
* [ ] JWT authentication contract definition
* [ ] API error payload standardization
* [ ] Complete DTO coverage for persisted entities
* [ ] Serialization hardening
* [ ] Validation contract definition
* [ ] Backend ownership rules finalization
* [ ] PostgreSQL entity mapping preparation
* [ ] Networking implementation preparation

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League Structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish (completed)
* ✅ Session 26 — Backend Foundation + Data Persistence Planning (completed)
* ✅ Session 27 — Backend Repository Contracts Preparation (completed)
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation (completed)
* 🔄 Session 29 — Backend API Contracts + Serialization Hardening (ready)

---

### 🧭 Current State

Current session: Session 29 — Backend API Contracts + Serialization Hardening

Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 29 — Backend API Contracts + Serialization Hardening

### Status:

✅ Completed

---

### 🎯 Objective

Harden the backend API contract layer before implementing real networking or backend persistence, ensuring DTO serialization, API envelopes, validation payloads, and backend contract definitions are robust and ready for future networking integration.

---

### 📦 Deliverables

* [x] Versioned REST API contract constants implemented
* [x] `/api/v1` API prefix centralized
* [x] API headers centralized
* [x] Auth endpoint constants implemented
* [x] Player endpoint constants implemented
* [x] League endpoint constants implemented
* [x] Knockout endpoint constants implemented
* [x] Competitive run submission endpoint constants implemented
* [x] Defensive `JsonReader` implemented and expanded
* [x] Typed malformed-payload errors implemented
* [x] Required string/int/double/bool/date parsing implemented
* [x] Positive and non-negative number parsing implemented
* [x] Optional object/list parsing implemented
* [x] `ApiError` payload decoding hardened
* [x] `ApiResponse` envelope decoding hardened
* [x] Malformed success envelopes handled safely
* [x] Malformed failure envelopes handled safely
* [x] Null decoded success data rejected
* [x] `ApiResult` reviewed and preserved
* [x] JWT authentication DTOs implemented
* [x] `AuthRequestDto` implemented
* [x] `AuthSessionDto` implemented
* [x] `AuthResponseDto` implemented
* [x] `PlayerProfileDto` serialization hardened
* [x] `PlayerProfileMapper` preserved
* [x] League persisted DTO coverage expanded
* [x] `LeagueDivisionDto` implemented
* [x] `LeaguePlayerEntryDto` implemented
* [x] `WeeklyLeagueScoreDto` implemented
* [x] `WeeklyLeagueHistoryEntryDto` implemented
* [x] `PlayerLeagueRecordsDto` implemented
* [x] `PlayerLeagueAchievementsDto` implemented
* [x] `WeeklyLeagueRunDto` serialization hardened
* [x] `WeeklyLeagueRunMapper` preserved
* [x] Knockout persisted DTO coverage expanded
* [x] `KnockoutPlayerEntryDto` implemented
* [x] `KnockoutMatchDto` implemented
* [x] `KnockoutRoundDto` implemented
* [x] `KnockoutTournamentDto` implemented
* [x] `KnockoutTournamentHistoryEntryDto` implemented
* [x] `KnockoutPlayerRecordsDto` implemented
* [x] `KnockoutHallOfFameEntryDto` implemented
* [x] Hall of Fame title/month consistency validation added
* [x] `KnockoutRunDto` serialization hardened
* [x] `KnockoutRunMapper` preserved
* [x] Competitive run validation DTOs implemented
* [x] `RunValidationClaimDto` implemented
* [x] `RunValidationResultDto` implemented
* [x] Run validation date-order validation added
* [x] Run validation result consistency validation added
* [x] Backend API client contract expanded
* [x] GET/POST headers support added
* [x] PUT/PATCH/DELETE contract methods prepared
* [x] `PendingBackendApiClient` updated to match expanded contract
* [x] Backend repository skeleton paths migrated to centralized API constants
* [x] `BackendAuthRepository` reviewed and preserved as disconnected skeleton
* [x] Backend remains explicitly disconnected
* [x] Mock repositories remain the active runtime
* [x] No real HTTP networking introduced
* [x] No PostgreSQL implementation introduced
* [x] No gameplay behavior changed
* [x] No League runtime behavior changed
* [x] No Knockout runtime behavior changed
* [x] API documentation updated
* [x] Persistence documentation updated
* [x] Architecture documentation updated
* [x] DTO serialization tests expanded
* [x] API envelope tests expanded
* [x] Malformed JSON handling tests expanded
* [x] Backend client placeholder tests updated
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Implemented centralized API contract constants through `ApiContract`
* Standardized the API prefix under `/api/v1`
* Centralized request header constants for JSON and Bearer authentication
* Hardened API envelope parsing in `ApiResponse`
* Added safe handling for malformed success and failure responses
* Ensured successful responses must contain valid decoded data
* Hardened `ApiError` decoding for malformed backend error payloads
* Expanded `JsonReader` as the common defensive DTO parsing utility
* Added stricter numeric validation for competitive and persisted data
* Added authentication DTOs for future JWT-based login/register flow
* Added session serialization support through `AuthSessionDto`
* Added combined auth response contract through `AuthResponseDto`
* Expanded player profile DTO serialization for backend persistence compatibility
* Added persisted League DTOs for divisions, player entries, weekly scores, history, records, and achievements
* Hardened League run DTOs to reject invalid competitive scores
* Added persisted Knockout DTOs for tournaments, entries, rounds, matches, history, records, and Hall of Fame data
* Hardened Knockout run DTOs to reject invalid round numbers and invalid competitive scores
* Added Hall of Fame validation to ensure won tournament month count matches title count
* Added competitive run validation claim/result DTOs for future server-side anti-cheat validation
* Added date ordering validation for run validation claims
* Added consistency validation for accepted/rejected run validation results
* Expanded `BackendApiClient` contract to prepare the future HTTP request pipeline
* Updated `PendingBackendApiClient` to preserve explicit disconnected backend behavior
* Confirmed `BackendAuthRepository` continues to use centralized API contract paths
* Preserved existing repository contracts and mock runtime behavior
* Updated backend architecture, API plan, and persistence documentation

---

### ⚠️ Notes / Decisions

* Mock repositories remain the default and active runtime implementation
* Backend repositories remain optional and disconnected
* `PendingBackendApiClient` remains an explicit placeholder
* Real HTTP networking is intentionally deferred to the next session
* PostgreSQL implementation remains deferred
* DTOs remain data-layer only
* Domain models remain backend-agnostic
* UI remains isolated from backend implementation details
* API contracts are now centralized and versioned
* Persisted DTOs now reject impossible negative competitive values
* Enum decoding remains strict by design
* Server-authoritative validation remains the future production target
* Competitive run validation DTOs are preparation only and do not validate gameplay server-side yet
* No gameplay, League, or Knockout runtime behavior changed during this session

---

### 🧪 Validation

* [x] API contract constants reviewed
* [x] API envelope decoding reviewed
* [x] API error decoding reviewed
* [x] Defensive JSON reader reviewed
* [x] Auth DTOs reviewed
* [x] Player profile DTO reviewed
* [x] League DTOs reviewed
* [x] League run DTO reviewed
* [x] Knockout DTOs reviewed
* [x] Knockout run DTO reviewed
* [x] Hall of Fame consistency validation reviewed
* [x] Competitive run validation DTOs reviewed
* [x] Backend API client contract reviewed
* [x] Pending backend client compatibility reviewed
* [x] Backend auth repository skeleton reviewed
* [x] Repository boundaries preserved
* [x] Mock runtime preserved
* [x] No real networking introduced
* [x] No persistence implementation introduced
* [x] No gameplay behavior changed
* [x] No league calculations changed
* [x] No knockout calculations changed
* [x] flutter analyze passed
* [x] flutter test passed

---

### 📌 Next Session

Session 30 — Backend Networking Client Preparation

Planned focus:

* [ ] Real HTTP client abstraction preparation
* [ ] Request/response pipeline implementation
* [ ] Base URL resolution
* [ ] Query parameter encoding
* [ ] JSON body encoding
* [ ] JSON response decoding
* [ ] Content-Type header handling
* [ ] Authorization header injection
* [ ] Auth session integration
* [ ] Timeout policy
* [ ] Retry policy preparation
* [ ] Network error mapping
* [ ] HTTP status code mapping
* [ ] API response decoding integration
* [ ] Backend client test doubles
* [ ] Backend repositories remain disconnected by default
* [ ] Mock repositories remain active by default

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League Structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish (completed)
* ✅ Session 26 — Backend Foundation + Data Persistence Planning (completed)
* ✅ Session 27 — Backend Repository Contracts Preparation (completed)
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation (completed)
* ✅ Session 29 — Backend API Contracts + Serialization Hardening (completed)
* 🔄 Session 30 — Backend Networking Client Preparation (ready)

---

### 🧭 Current State

Current session: Session 30 — Backend Networking Client Preparation

Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 30 — Backend Networking Client Preparation

### Status:

✅ Completed

---

### 🎯 Objective

Implement the real HTTP networking foundation required for future REST API integration while preserving the existing repository contracts, disconnected backend repository skeletons, mock-driven default runtime, gameplay systems, League runtime, and Knockout runtime.

---

### 📦 Deliverables

* [x] Official Dart `http` package added
* [x] HTTP transport abstraction implemented
* [x] Package-backed HTTP transport implemented
* [x] HTTP request model implemented
* [x] HTTP response model implemented
* [x] HTTP method abstraction implemented
* [x] Transport lifecycle contract implemented
* [x] Transport close handling implemented
* [x] Real `HttpBackendApiClient` implemented
* [x] Backend client configuration implemented
* [x] Configurable request timeout implemented
* [x] Base URL validation implemented
* [x] HTTP and HTTPS scheme validation implemented
* [x] Invalid backend URL credentials rejected
* [x] Backend URL query parameters rejected
* [x] Backend URL fragments rejected
* [x] Relative request path validation implemented
* [x] Absolute request paths rejected
* [x] Configured base paths preserved
* [x] Query parameter encoding implemented
* [x] GET request support implemented
* [x] POST request support implemented
* [x] PUT request support implemented
* [x] PATCH request support implemented
* [x] DELETE request support implemented
* [x] JSON request-body encoding implemented
* [x] JSON response-body decoding implemented
* [x] Default JSON request headers implemented
* [x] Caller-provided request headers supported
* [x] Bearer authorization header injection implemented
* [x] Public authentication endpoint detection implemented
* [x] Login requests excluded from Bearer injection
* [x] Registration requests excluded from Bearer injection
* [x] Authentication session model implemented
* [x] Authentication session store contract implemented
* [x] In-memory authentication session store implemented
* [x] Session expiration detection implemented
* [x] Session near-expiration detection implemented
* [x] Exact expiration-boundary behavior implemented
* [x] Authentication session copying implemented
* [x] Refresh-token clearing supported
* [x] Request timeout mapping implemented
* [x] Network failure mapping implemented
* [x] HTTP status fallback mapping implemented
* [x] Backend error-envelope decoding implemented
* [x] Direct backend error decoding supported
* [x] Backend error details preserved
* [x] HTTP status metadata preserved in errors
* [x] Malformed JSON response handling implemented
* [x] Malformed success-envelope handling implemented
* [x] Empty successful-response handling implemented
* [x] HTTP 204 response handling implemented
* [x] HTTP 205 response handling implemented
* [x] Empty non-204/205 success responses rejected
* [x] Transport errors separated from payload-decoding errors
* [x] Automatic retries intentionally excluded
* [x] Backend configuration exception implemented
* [x] `ApiError` decoding hardened
* [x] `ApiError.copyWith` implemented
* [x] API error-code decoding normalized
* [x] `ApiResponse` decoding hardened
* [x] Failure-envelope validation hardened
* [x] Backend API client contract preserved
* [x] Backend API client converted to an explicit interface
* [x] API contract public-path normalization implemented
* [x] `BackendConfig` adopted as the canonical configuration type
* [x] `BackendApiClientConfig` compatibility type preserved
* [x] Legacy configuration type marked as deprecated
* [x] `PendingBackendApiClient` updated with concrete dependency types
* [x] `PendingBackendApiClient` preserved as an explicit placeholder
* [x] Repository factory backend wiring implemented
* [x] HTTP transport injection added to repository factory
* [x] Backend API client injection preserved
* [x] Authentication session-store injection preserved
* [x] Backend runtime creates the real HTTP client
* [x] Mock runtime remains the default
* [x] Mock runtime remains isolated from backend networking
* [x] One backend client shared across backend repositories
* [x] Backend Auth repository client dependency made explicit
* [x] Backend League repository client dependency made explicit
* [x] Backend Knockout repository client dependency made explicit
* [x] Backend repositories preserved as disconnected skeletons
* [x] Purchase repository remains mock-driven
* [x] Ads repository remains mock-driven
* [x] Application environment configuration reviewed
* [x] Dart define environment configuration preserved
* [x] Backend and mock environment constructors preserved
* [x] HTTP backend client tests expanded
* [x] Authentication session tests added
* [x] Pending backend client tests updated
* [x] Repository factory tests expanded
* [x] Backend repository skeleton tests updated
* [x] Synchronous placeholder exceptions tested correctly
* [x] No PostgreSQL implementation introduced
* [x] No endpoint-specific backend repository implementation introduced
* [x] No gameplay behavior changed
* [x] No League runtime behavior changed
* [x] No Knockout runtime behavior changed
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 🛠️ Work Done

* Added the official Dart `http` package as the production networking dependency
* Introduced `HttpTransport` as a package-independent networking boundary
* Implemented `PackageHttpTransport` using `package:http`
* Added immutable HTTP transport request and response models
* Added GET, POST, PUT, PATCH, and DELETE method support
* Added an explicit transport close contract
* Added protection against executing requests after transport closure
* Implemented `HttpBackendApiClient` as the real HTTP implementation of `BackendApiClient`
* Added strict backend configuration validation
* Added safe base URL and relative endpoint resolution
* Preserved configured base URL paths while resolving API endpoints
* Added query parameter encoding through `Uri`
* Added JSON request-body encoding
* Added JSON response-body decoding
* Added default JSON content headers
* Added custom request-header merging
* Added Bearer authorization for protected endpoints
* Excluded login and registration endpoints from authentication-header injection
* Added runtime authentication session storage through `AuthSessionStore`
* Added an in-memory session-store implementation
* Added session expiration checks
* Added exact threshold handling for near-expiration checks
* Improved `AuthSession.copyWith` so refresh tokens can be explicitly cleared
* Added configurable request timeout behavior
* Mapped timeout failures to typed API errors
* Mapped network failures to typed API errors
* Added HTTP status fallback errors when no valid backend error exists
* Preserved backend-provided error codes, messages, and details
* Added HTTP status metadata to decoded API errors
* Ensured response parsing failures are not classified as network failures
* Added explicit empty-response support for HTTP 204 and HTTP 205
* Rejected empty success payloads for other HTTP success statuses
* Hardened API response-envelope decoding
* Hardened API error-payload decoding
* Added compatibility for backend error-code casing and formatting
* Adopted `BackendConfig` as the canonical networking configuration
* Preserved `BackendApiClientConfig` as a deprecated compatibility type
* Updated `PendingBackendApiClient` to use `BackendConfig` and `AuthSessionStore`
* Preserved `PendingBackendApiClient` as a deliberately disconnected implementation
* Updated `RepositoryFactory` to create `HttpBackendApiClient` only in backend runtime
* Added optional HTTP transport injection for testing and composition
* Preserved optional backend client injection
* Preserved optional authentication session-store injection
* Ensured Auth, League, and Knockout backend repositories share one client
* Made backend repository API-client dependencies required
* Removed nullable API-client fallback behavior from backend repositories
* Preserved backend feature repositories as disconnected skeletons
* Preserved mock repositories as the default application runtime
* Preserved mock Purchase and Ads repositories in backend runtime
* Reviewed `AppRepositories` as the repository dependency container
* Reviewed `AppEnvironment` and Dart define configuration
* Documented the application-lifetime ownership of the default HTTP transport
* Added deterministic HTTP-client tests
* Added authentication session boundary tests
* Expanded repository factory dependency-injection tests
* Updated backend repository tests after making `apiClient` required
* Corrected placeholder tests to expect synchronous exceptions
* Confirmed no endpoint-specific repository calls were introduced

---

### ⚠️ Notes / Decisions

* Mock repositories remain the default application runtime
* Backend runtime must be selected explicitly
* `HttpBackendApiClient` now performs real HTTP transport operations
* Backend feature repositories remain disconnected skeletons
* Registration, login, player profile, League, and Knockout repository operations remain deferred
* `PendingBackendApiClient` remains available only as an explicit placeholder
* `BackendConfig` is now the preferred configuration type
* `BackendApiClientConfig` remains temporarily available for compatibility
* Automatic request retries are intentionally not implemented
* Retrying competitive mutations without idempotency protection could duplicate submissions
* Token-refresh behavior is not implemented yet
* Authentication sessions are currently stored only in memory
* Secure persistent token storage remains deferred
* HTTP 204 and 205 responses are normalized to empty successful data
* Empty responses for other successful HTTP statuses are treated as malformed
* Backend error details are preserved whenever possible
* Network failures and response parsing failures remain distinct
* `backendNotConnected` throws synchronously through its `Never` return type
* Tests for disconnected repository methods must therefore pass closures to `expect`
* The HTTP transport created by `RepositoryFactory` currently has application lifetime
* A disposable application composition root may be introduced later
* Purchase and Ads integrations remain mock-driven
* PostgreSQL implementation remains deferred
* Server-side gameplay validation remains deferred
* Server-authoritative competitive state remains the production target
* No gameplay, League, or Knockout behavior changed during this session
* Physical devices must use a backend address reachable from the device
* Android Emulator development may require `10.0.2.2`
* Physical iPhones may require the development machine's local network IP
* Dependency update notices for indirect test packages do not block analysis or tests

---

### 🧪 Validation

* [x] HTTP transport abstraction reviewed
* [x] Package-backed HTTP transport reviewed
* [x] Transport ownership behavior reviewed
* [x] Transport close behavior reviewed
* [x] Backend configuration validation reviewed
* [x] Base URL validation reviewed
* [x] Base URL resolution reviewed
* [x] Configured base-path preservation reviewed
* [x] Query parameter encoding reviewed
* [x] HTTP method mapping reviewed
* [x] JSON request encoding reviewed
* [x] JSON response decoding reviewed
* [x] Default request headers reviewed
* [x] Custom request-header merging reviewed
* [x] Authorization-header injection reviewed
* [x] Public authentication-path detection reviewed
* [x] Authentication session expiration reviewed
* [x] Near-expiration boundary behavior reviewed
* [x] Refresh-token clearing reviewed
* [x] Timeout error mapping reviewed
* [x] Network error mapping reviewed
* [x] HTTP status error mapping reviewed
* [x] Backend error-envelope decoding reviewed
* [x] Direct error-payload decoding reviewed
* [x] Backend error-detail preservation reviewed
* [x] Malformed JSON handling reviewed
* [x] Malformed success-envelope handling reviewed
* [x] Empty HTTP 204 response handling reviewed
* [x] Empty HTTP 205 response handling reviewed
* [x] Empty HTTP 200 response rejection reviewed
* [x] API error decoding reviewed
* [x] API response decoding reviewed
* [x] Backend API client contract reviewed
* [x] Pending backend client compatibility reviewed
* [x] Synchronous placeholder failure behavior reviewed
* [x] Repository factory wiring reviewed
* [x] Shared backend client wiring reviewed
* [x] HTTP transport injection reviewed
* [x] Authentication session-store injection reviewed
* [x] Backend Auth repository wiring reviewed
* [x] Backend League repository wiring reviewed
* [x] Backend Knockout repository wiring reviewed
* [x] Required backend repository dependencies reviewed
* [x] Mock runtime preservation reviewed
* [x] Backend runtime selection reviewed
* [x] Application environment configuration reviewed
* [x] Official HTTP dependency reviewed
* [x] No endpoint-specific repository integration introduced
* [x] No PostgreSQL persistence introduced
* [x] No gameplay behavior changed
* [x] No League calculations changed
* [x] No Knockout calculations changed
* [x] `flutter analyze` passed
* [x] `flutter test` passed

---

### 📌 Next Session

Session 31 — Backend Authentication Integration

Planned focus:

* [ ] Implement backend registration repository flow
* [ ] Implement backend login repository flow
* [ ] Implement authenticated player profile retrieval
* [ ] Decode `AuthResponseDto`
* [ ] Map backend player-profile DTOs to domain models
* [ ] Convert authentication session DTOs to runtime sessions
* [ ] Save access and refresh tokens in `AuthSessionStore`
* [ ] Restore authentication state from the stored session
* [ ] Clear authentication state during logout
* [ ] Define expired-session behavior
* [ ] Prepare the refresh-token integration boundary
* [ ] Map backend authentication errors to domain-facing failures
* [ ] Add registration HTTP request tests
* [ ] Add login HTTP request tests
* [ ] Add authenticated profile request tests
* [ ] Add malformed authentication response tests
* [ ] Add session save and clear tests
* [ ] Preserve mock authentication as the default runtime
* [ ] Preserve League backend repositories as disconnected skeletons
* [ ] Preserve Knockout backend repositories as disconnected skeletons
* [ ] Preserve existing gameplay behavior
* [ ] Preserve existing League behavior
* [ ] Preserve existing Knockout behavior

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League Structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish (completed)
* ✅ Session 26 — Backend Foundation + Data Persistence Planning (completed)
* ✅ Session 27 — Backend Repository Contracts Preparation (completed)
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation (completed)
* ✅ Session 29 — Backend API Contracts + Serialization Hardening (completed)
* ✅ Session 30 — Backend Networking Client Preparation (completed)
* 🔄 Session 31 — Backend Authentication Integration (ready)

---

### 🧭 Current State

Current session: Session 31 — Backend Authentication Integration

Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 31 — Backend Authentication Integration

### Status:

✅ Completed

---

### 🎯 Objective

Implement backend-driven username/password authentication flows for registration, login, authenticated player-profile restoration, local session management, and domain-facing authentication error mapping while preserving the mock-driven default runtime, existing repository contracts, gameplay systems, League runtime, Knockout runtime, and future compatibility with external authentication providers.

---

### 📦 Deliverables

* [x] Backend registration flow implemented
* [x] Backend login flow implemented
* [x] Authenticated player-profile retrieval implemented
* [x] Authentication response decoding implemented
* [x] Player-profile DTO mapping implemented
* [x] Authentication-session DTO mapping implemented
* [x] Access-token session storage implemented
* [x] Refresh-token session storage implemented
* [x] Authentication-state restoration implemented
* [x] Expired local session detection implemented
* [x] Expired local sessions cleared before profile restoration
* [x] Expired backend-returned sessions rejected
* [x] Invalid backend-returned sessions rejected
* [x] Existing sessions preserved after failed authentication
* [x] Existing sessions preserved after malformed authentication responses
* [x] Existing sessions preserved after network and server restoration failures
* [x] Sessions cleared after authenticated-profile `401` responses
* [x] Sessions cleared after authenticated-profile `403` responses
* [x] Local logout implemented
* [x] Local logout made idempotent
* [x] Backend logout invalidation explicitly deferred
* [x] Shared authentication-completion pipeline implemented
* [x] Registration and login response handling unified
* [x] Registration credential validation implemented
* [x] Login credential validation implemented
* [x] Registration and login password policies separated
* [x] Username normalization implemented
* [x] Password values preserved without trimming
* [x] Registration minimum-password rule preserved
* [x] Login accepts legacy passwords shorter than registration policy
* [x] Blank login passwords rejected
* [x] Authentication API errors mapped to domain exceptions
* [x] Conflict errors preserved for username-registration failures
* [x] Validation errors preserved for presentation
* [x] Authentication failures mapped to stable user-facing messages
* [x] Forbidden errors mapped to stable user-facing messages
* [x] Timeout errors mapped to stable user-facing messages
* [x] Rate-limit errors mapped to stable user-facing messages
* [x] Network failures mapped to stable user-facing messages
* [x] Server failures mapped to stable user-facing messages
* [x] Malformed responses mapped to stable user-facing messages
* [x] Unexpected responses mapped to stable user-facing messages
* [x] Sensitive transport details excluded from presentation errors
* [x] Authentication session DTO validation hardened
* [x] Empty access tokens rejected
* [x] Whitespace-only access tokens rejected
* [x] Empty refresh tokens rejected when provided
* [x] Null refresh tokens omitted from serialized session payloads
* [x] Authentication request DTO validation reviewed
* [x] Authentication response DTO composition reviewed
* [x] Player-profile DTO validation hardened
* [x] Negative GP values rejected
* [x] Invalid League division values rejected
* [x] Player ID normalization implemented
* [x] Username normalization implemented in profile payloads
* [x] Nullable player-profile fields can be cleared through `copyWith`
* [x] Nullable player-profile fields remain unchanged when omitted
* [x] Authentication session copying reviewed
* [x] Refresh-token clearing preserved
* [x] Session expiration-boundary behavior reviewed
* [x] Session near-expiration behavior reviewed
* [x] Repository factory authentication wiring completed
* [x] Shared `AuthSessionStore` wiring enforced
* [x] `HttpBackendApiClient` and `BackendAuthRepository` share one session store
* [x] Injected backend client requires an explicit matching session store
* [x] Backend dependency validation limited to backend runtime
* [x] Mock runtime remains isolated from backend dependencies
* [x] Mock authentication remains the default runtime
* [x] Backend League repository remains a disconnected skeleton
* [x] Backend Knockout repository remains a disconnected skeleton
* [x] Purchase repository remains mock-driven
* [x] Ads repository remains mock-driven
* [x] Player-profile update remains explicitly unsupported
* [x] Server-authoritative player-profile updates preserved as the target
* [x] HTTP request-body serialization hardened
* [x] Unsupported JSON request values mapped to typed API failures
* [x] Cyclic JSON request data handling reviewed
* [x] Relative request-path validation hardened
* [x] Parent-path traversal rejected
* [x] Encoded parent-path traversal rejected
* [x] Request paths containing query strings rejected
* [x] Request paths containing fragments rejected
* [x] Access tokens trimmed before Bearer injection
* [x] Blank stored access tokens excluded from Bearer injection
* [x] Public authentication paths remain excluded from Bearer injection
* [x] API error decoding tests expanded
* [x] API response decoding tests expanded
* [x] Authentication DTO tests expanded
* [x] Authentication session tests expanded
* [x] Backend authentication repository tests expanded
* [x] HTTP backend API client tests expanded
* [x] Repository factory tests expanded
* [x] API contract tests prepared
* [x] No secure device token storage introduced
* [x] No refresh-token execution introduced
* [x] No social-provider SDK introduced
* [x] No backend logout endpoint introduced
* [x] No League backend integration introduced
* [x] No Knockout backend integration introduced
* [x] No gameplay behavior changed
* [x] No League runtime behavior changed
* [x] No Knockout runtime behavior changed

---

### 🛠️ Work Done

* Implemented `BackendAuthRepository.register`
* Implemented `BackendAuthRepository.login`
* Implemented `BackendAuthRepository.currentAuthState`
* Implemented idempotent local logout
* Preserved `updatePlayerProfile` as an explicitly unsupported backend operation
* Added backend registration requests through `ApiContract.authRegister`
* Added backend login requests through `ApiContract.authLogin`
* Added authenticated profile requests through `ApiContract.playerProfile`
* Added a shared `_authenticate` flow for registration and login
* Added a shared authentication-completion pipeline
* Decoded `AuthResponseDto` after successful authentication
* Mapped `PlayerProfileDto` into the `PlayerProfile` domain model
* Mapped `AuthSessionDto` into the runtime `AuthSession`
* Validated access tokens before replacing local sessions
* Validated authentication-session expiration before saving
* Ensured malformed or expired returned sessions do not replace existing sessions
* Restored authenticated player state from valid stored sessions
* Cleared expired sessions before attempting backend restoration
* Cleared sessions only when profile restoration proves authorization is invalid
* Preserved sessions during temporary network, timeout, server, and malformed-response failures
* Added separate registration and login credential validators
* Kept minimum password length as a registration-only policy
* Allowed login attempts using passwords shorter than the current registration policy
* Rejected blank login credentials locally
* Normalized usernames before transport serialization
* Preserved password contents exactly as supplied
* Added `AuthDomainException` mapping through `DomainErrorMapper`
* Preserved backend validation and conflict messages where presentation requires them
* Added stable messages for timeout, authentication, authorization, rate-limit, network, server, malformed, unexpected, and unknown failures
* Hardened `AuthSessionDto` token validation
* Omitted absent refresh tokens from DTO serialization
* Hardened `PlayerProfileDto` GP and League-division validation
* Improved `PlayerProfileDto.copyWith` to distinguish omitted values from explicit null values
* Preserved the `AuthSession` const constructor
* Preserved exact session-expiration boundary behavior
* Preserved explicit refresh-token clearing through `AuthSession.copyWith`
* Updated `RepositoryFactory` so generated clients and authentication repositories share exactly one session store
* Added backend-runtime dependency assertions for injected clients
* Preserved const construction of `RepositoryFactory`
* Kept backend assertions out of mock runtime
* Hardened HTTP request-body serialization
* Prevented unsupported body values from reaching the HTTP transport
* Hardened endpoint-path validation against parent traversal
* Prevented endpoint paths from embedding query parameters or fragments
* Added defensive Bearer-token trimming
* Prevented blank stored tokens from being sent
* Hardened `ApiError` decoding and serialization tests
* Hardened `ApiResponse` envelope validation and decoder-failure tests
* Expanded authentication DTO round-trip and malformed-payload tests
* Expanded session-store, expiration, near-expiration, and copy tests
* Expanded backend authentication behavior tests
* Expanded HTTP backend client security and serialization tests
* Expanded repository-factory dependency-sharing tests
* Preserved future external-provider compatibility through the shared authentication-completion pipeline
* Kept provider credentials outside domain models
* Kept Stoppy-issued access and refresh tokens as the application session authority

---

### ⚠️ Notes / Decisions

* Username/password remains the only implemented authentication method
* Google, Apple, and Facebook authentication remain deferred
* Future social authentication must exchange provider credentials with the Stoppy backend
* Provider identity tokens must never be stored as Stoppy access tokens
* The backend must validate provider credentials before issuing a Stoppy session
* `PlayerProfile` and its internal player ID remain independent from authentication providers
* A future player account may be linked to multiple authentication identities
* Automatic account merging by matching email is not planned
* Social login should reuse the existing authentication-completion pipeline
* Social-provider methods were not added prematurely to `AuthRepository`
* The public competitive username remains required independently of the login provider
* New social-authenticated players may require a unique username during onboarding
* Authentication sessions remain stored only in memory
* Closing and reopening the application currently removes the session
* Secure device persistence remains deferred to Session 32
* Refresh tokens are decoded and stored but are not executed
* Expiring-soon sessions do not trigger refresh yet
* Expired local sessions are cleared immediately
* Expired sessions returned from authentication endpoints are rejected
* Existing sessions are not replaced until the complete new authentication response is validated
* Backend logout invalidation is not implemented
* Logout currently clears only the local session
* HTTP client errors are normally represented through `ApiResponse.failure`
* Normal HTTP `401` and `403` responses do not escape as raw exceptions
* Profile restoration clears sessions only for `unauthenticated` and `forbidden`
* Network and backend availability errors do not silently log the player out
* Player-profile update remains disconnected because no safe backend update contract exists
* Sending full client-owned player profiles would weaken server authority
* League and Knockout backend repositories remain disconnected
* Purchase and Ads repositories remain mock-driven
* Mock repositories remain the default runtime
* Backend runtime must still be selected explicitly
* Automatic HTTP retries remain intentionally excluded
* Competitive and economy mutations require idempotency protection before retries are introduced
* Request paths cannot contain embedded query strings or fragments
* Query parameters must be supplied through the dedicated request argument
* Request paths cannot escape the configured API base path through parent traversal
* API error details are treated as immutable by convention
* `ApiError` retains a const constructor for compile-time error definitions
* Dependency notices for indirect test packages do not block the session
* No gameplay, League, or Knockout behavior changed during this session

---

### 🧪 Validation

* [x] Backend registration request path reviewed
* [x] Backend login request path reviewed
* [x] Authenticated profile request path reviewed
* [x] Authentication request schema reviewed
* [x] Authentication response schema reviewed
* [x] Player-profile mapping reviewed
* [x] Session DTO mapping reviewed
* [x] Access-token validation reviewed
* [x] Refresh-token validation reviewed
* [x] Session expiration validation reviewed
* [x] Existing-session preservation reviewed
* [x] Profile restoration reviewed
* [x] `401` session clearing reviewed
* [x] `403` session clearing reviewed
* [x] Network-failure session preservation reviewed
* [x] Malformed-profile session preservation reviewed
* [x] Local logout behavior reviewed
* [x] Logout idempotency reviewed
* [x] Registration validation reviewed
* [x] Login validation reviewed
* [x] Legacy short-password login behavior reviewed
* [x] Domain error mapping reviewed
* [x] Sensitive error-detail exposure reviewed
* [x] Player-profile GP validation reviewed
* [x] Player-profile League-division validation reviewed
* [x] Nullable DTO field clearing reviewed
* [x] Repository factory session-store sharing reviewed
* [x] Injected backend dependency validation reviewed
* [x] Mock runtime isolation reviewed
* [x] Request-body JSON serialization reviewed
* [x] Unsupported JSON value handling reviewed
* [x] Parent-path traversal validation reviewed
* [x] Encoded traversal validation reviewed
* [x] Query-in-path validation reviewed
* [x] Fragment-in-path validation reviewed
* [x] Bearer-token normalization reviewed
* [x] Blank-token exclusion reviewed
* [x] Public authentication path exclusion reviewed
* [x] API error decoding reviewed
* [x] API response-envelope decoding reviewed
* [x] Authentication DTO tests reviewed
* [x] Authentication session tests reviewed
* [x] Backend authentication repository tests reviewed
* [x] HTTP backend API client tests reviewed
* [x] Repository factory tests reviewed
* [x] Future social-authentication compatibility reviewed
* [x] No secure session persistence introduced
* [x] No refresh-token execution introduced
* [x] No social-provider integration introduced
* [x] No backend logout invalidation introduced
* [x] No League backend integration introduced
* [x] No Knockout backend integration introduced
* [x] No gameplay behavior changed
* [x] No League calculations changed
* [x] No Knockout calculations changed

Final commands to confirm after the last path-validation correction:

```bash
dart format --set-exit-if-changed lib test
flutter analyze
flutter test
```

---

### 📌 Next Session

Session 32 — Secure Session Persistence + Refresh Token Policy

Planned focus:

* [ ] Introduce a secure persistent authentication-session store
* [ ] Evaluate `flutter_secure_storage` for access and refresh tokens
* [ ] Preserve `AuthSessionStore` as the storage abstraction
* [ ] Keep `InMemoryAuthSessionStore` available for tests
* [ ] Define session serialization for secure storage
* [ ] Restore persisted sessions during application startup
* [ ] Define corrupted stored-session behavior
* [ ] Define missing-field stored-session behavior
* [ ] Define expired persisted-session behavior
* [ ] Define access-token near-expiration policy
* [ ] Define refresh-token execution rules
* [ ] Add refresh-token API contract
* [ ] Add refresh-token request and response DTOs
* [ ] Reuse the existing authentication-completion pipeline
* [ ] Prevent concurrent duplicate refresh requests
* [ ] Define refresh failure behavior
* [ ] Clear local sessions after invalid refresh credentials
* [ ] Preserve sessions during temporary refresh network failures where safe
* [ ] Avoid automatic retries for non-idempotent operations
* [ ] Add secure-session persistence tests
* [ ] Add application-restart restoration tests
* [ ] Add refresh-token success tests
* [ ] Add expired-refresh-token tests
* [ ] Add malformed-refresh-response tests
* [ ] Add concurrent-refresh tests
* [ ] Preserve username/password authentication
* [ ] Keep social-provider exchange deferred
* [ ] Preserve mock authentication as the default runtime
* [ ] Preserve League backend repositories as disconnected skeletons
* [ ] Preserve Knockout backend repositories as disconnected skeletons
* [ ] Preserve existing gameplay behavior
* [ ] Preserve existing League behavior
* [ ] Preserve existing Knockout behavior

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup (completed)
* ✅ Session 2 — Base structure and documentation (completed)
* ✅ Session 3 — Game base rendering (completed)
* ✅ Session 4 — Collision and validation (completed)
* ✅ Session 5 — Level system (completed)
* ✅ Session 6 — Run Points (RP) (removed from active gameplay in Session 16.1)
* ✅ Session 7 — Lives system (removed from active gameplay in Session 16.1)
* ✅ Session 8 — Precision Points (PP) (reworked in Session 16.1)
* ✅ Session 9 — Registration/Login (completed)
* ✅ Session 10 — GP System (completed)
* ✅ Session 11 — Purchases (completed)
* ✅ Session 12 — Ads (completed)
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow (superseded by Session 16.1)
* ✅ Session 13 — League Structure (completed)
* ✅ Session 14 — Weekly League Entry + Runtime Integration (completed)
* ✅ Session 15 — Weekly League Scoring + Ranking UI (completed)
* ✅ Session 16 — Weekly League History + Personal Records (completed)
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System (completed)
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow (completed)
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow (completed)
* ✅ Session 19 — League Polish + Edge Case Hardening (completed)
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle (completed)
* ✅ Session 21 — Active Knockout Runtime + Duel Progression (completed)
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status (completed)
* ✅ Session 23 — Knockout Tournament History + Records (completed)
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish (completed)
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish (completed)
* ✅ Session 26 — Backend Foundation + Data Persistence Planning (completed)
* ✅ Session 27 — Backend Repository Contracts Preparation (completed)
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation (completed)
* ✅ Session 29 — Backend API Contracts + Serialization Hardening (completed)
* ✅ Session 30 — Backend Networking Client Preparation (completed)
* ✅ Session 31 — Backend Authentication Integration (completed)
* ⏳ Session 32 — Secure Session Persistence + Refresh Token Policy (ready)

---

### 🧭 Current State

Current session: Session 32 — Secure Session Persistence + Refresh Token Policy

Status: Ready ⏳

---

## 🔄 Session Update

### Session: Session 32 — Secure Session Persistence + Refresh Token Policy

### Status:

✅ Completed

---

### 🎯 Objective

Implement secure persistent authentication-session storage and a controlled refresh-token policy while preserving the existing authentication repository contracts, mock-driven default runtime, backend architecture, gameplay systems, League runtime, Knockout runtime, and server-authoritative competitive model.

---

### 📦 Deliverables

* [x] Secure persistent authentication-session storage implemented
* [x] `flutter_secure_storage` integrated
* [x] `AuthSessionStore` preserved as the session-storage abstraction
* [x] `InMemoryAuthSessionStore` preserved for mock runtime and tests
* [x] Secure storage isolated behind `SecureKeyValueStore`
* [x] Versioned persisted-session schema implemented
* [x] Versioned secure-storage key implemented
* [x] Access token persisted securely
* [x] Refresh token persisted securely when available
* [x] Session expiration persisted in UTC
* [x] Player-profile data excluded from secure session storage
* [x] Stored access tokens normalized
* [x] Stored refresh tokens normalized
* [x] Null refresh tokens omitted from persisted payloads
* [x] Unexpected persisted-session fields rejected
* [x] Malformed persisted-session payloads rejected
* [x] Unsupported persisted-session schema versions rejected
* [x] Blank persisted access tokens rejected
* [x] Blank persisted refresh tokens rejected
* [x] Invalid persisted expiration values rejected
* [x] Corrupted persisted sessions cleared where possible
* [x] Corrupted persisted sessions never returned to the authorization pipeline
* [x] Expired sessions without refresh credentials cleared
* [x] Expired sessions with refresh credentials preserved for renewal
* [x] Secure-storage read failures represented through typed exceptions
* [x] Secure-storage save failures represented through typed exceptions
* [x] Secure-storage clear failures represented through typed exceptions
* [x] Storage exception diagnostics exclude sensitive values
* [x] Generic `AuthSessionStoreException` introduced
* [x] Generic `AuthSessionStoreOperation` introduced
* [x] Secure-storage implementation decoupled from repositories
* [x] Backend runtime wired to secure session persistence
* [x] Mock runtime remains memory-only
* [x] Repository factory dependency validation enforced at runtime
* [x] Injected backend client requires a matching session store
* [x] Custom backend client and custom HTTP transport cannot be injected together
* [x] Generated HTTP client and authentication repository share one session store
* [x] Refresh-token API path added
* [x] Refresh-token request DTO implemented
* [x] Refresh-token response DTO implemented
* [x] Refresh-token request validation implemented
* [x] Refresh-token response validation implemented
* [x] Omitted rotated refresh tokens preserve the previous credential
* [x] Returned rotated refresh tokens replace the previous credential
* [x] Blank previous refresh tokens rejected
* [x] Refresh responses containing expired sessions rejected
* [x] Refresh responses containing malformed sessions rejected
* [x] Near-expiration session policy implemented
* [x] Still-valid sessions without refresh tokens remain usable
* [x] Expired sessions without refresh tokens become unauthenticated
* [x] Concurrent refresh requests coalesced
* [x] Duplicate concurrent refresh-token rotation prevented
* [x] In-flight refresh state cleared after completion
* [x] New refresh operations allowed after previous completion
* [x] Successful refreshed sessions persisted before success is returned
* [x] Refresh persistence failures propagated
* [x] Invalid refresh credentials clear the local session where possible
* [x] Refresh `401` responses invalidate local credentials
* [x] Refresh `403` responses invalidate local credentials
* [x] Temporary refresh failures preserve the stored refresh credential
* [x] Timeout refresh failures preserve the stored session
* [x] Network refresh failures preserve the stored session
* [x] Server refresh failures preserve the stored session
* [x] Malformed refresh responses preserve the previous session
* [x] Local cleanup failures do not replace authoritative authentication errors
* [x] Login requests remain public
* [x] Registration requests remain public
* [x] Refresh requests remain public
* [x] Public authentication endpoints never receive Bearer headers
* [x] Protected endpoints receive valid Bearer tokens
* [x] Expired access tokens are never sent
* [x] Blank stored access tokens are never sent
* [x] Caller-supplied authorization headers cannot override session authorization
* [x] Authentication-session DTO validation centralized
* [x] Authentication-session DTO serialization normalized
* [x] Authentication-session DTO expiration normalized to UTC
* [x] Authentication-response DTO composition reviewed
* [x] Refresh-response DTO round-trip coverage added
* [x] Authentication-response DTO round-trip coverage added
* [x] API public-auth path normalization hardened
* [x] Invalid request-path percent encoding rejected
* [x] Local storage failures assigned a dedicated API error code
* [x] `ApiErrorCode.localStorageUnavailable` introduced
* [x] Local storage failures mapped to a stable presentation message
* [x] `ApiException` preserved as an extensible base exception
* [x] Android minimum SDK raised to API 23
* [x] `flutter_secure_storage` kept in runtime dependencies
* [x] No provider credentials persisted
* [x] No backend logout endpoint introduced
* [x] No automatic HTTP retry policy introduced
* [x] No League backend integration introduced
* [x] No Knockout backend integration introduced
* [x] No gameplay behavior changed
* [x] No League runtime behavior changed
* [x] No Knockout runtime behavior changed

---

### 🛠️ Work Done

* Added `flutter_secure_storage` as a runtime dependency
* Added `SecureKeyValueStore` as a narrow platform-storage adapter
* Added `FlutterSecureKeyValueStore`
* Added `SecureAuthSessionStore`
* Added the versioned `stoppy.auth.session.v1` storage key
* Added persisted-session schema version validation
* Added strict persisted-session field validation
* Added secure session JSON encoding and decoding
* Added token normalization at secure-storage boundaries
* Added UTC normalization for persisted expiration values
* Added corrupted-session cleanup
* Added expired-session cleanup when no refresh credential exists
* Preserved expired sessions that can still be refreshed
* Added `AuthSessionStoreOperation`
* Added `AuthSessionStoreException`
* Removed storage-implementation-specific exception types
* Added safe storage-exception string formatting
* Updated `BackendAuthRepository` to map session-store failures
* Updated logout to map secure-storage cleanup failures
* Updated authentication completion to require successful session persistence
* Added `AuthSessionRefreshCoordinator`
* Added single in-flight refresh coordination
* Added refresh success persistence
* Added invalid-refresh credential cleanup
* Added temporary refresh-failure preservation
* Added refresh-token rotation support
* Added refresh-token preservation when rotation is omitted
* Added `RefreshTokenRequestDto`
* Added `RefreshTokenResponseDto`
* Added `ApiContract.authRefresh`
* Centralized public authentication paths
* Updated `HttpBackendApiClient` to exclude Bearer tokens from refresh requests
* Prevented expired access-token injection
* Added typed handling for session-store read failures during header construction
* Added `ApiErrorCode.localStorageUnavailable`
* Updated `DomainErrorMapper` with a stable local-storage message
* Hardened invalid percent-encoding handling in request paths
* Updated `RepositoryFactory` to build secure persistence only for backend runtime
* Replaced debug-only backend dependency assertions with runtime validation
* Prevented ignored transport injection when a custom backend client is supplied
* Hardened `AuthSessionDto`
* Normalized DTO tokens and expiration values
* Added null-aware map entries for optional refresh tokens
* Hardened `AuthResponseDto`
* Expanded secure-session persistence tests
* Expanded refresh-coordinator tests
* Expanded backend-authentication repository tests
* Expanded HTTP backend-client tests
* Expanded repository-factory tests
* Added API contract tests
* Added authentication-session DTO tests
* Added authentication-response DTO tests
* Added refresh-token DTO tests
* Updated Android `minSdk` to 23 for secure-storage compatibility

---

### ⚠️ Notes / Decisions

* Secure persistence is enabled only in backend runtime
* Mock runtime continues to use in-memory authentication
* Only server-issued session credentials and expiration metadata are persisted
* Player-profile data is not persisted in the secure session payload
* Competitive state remains server-authoritative
* The persisted-session schema is explicitly versioned
* Incompatible future schemas must be migrated or assigned a new storage key
* Corrupted session payloads are never returned, even when cleanup temporarily fails
* Secure-storage infrastructure failures are not treated as unauthenticated state
* Secure-storage errors are represented separately from backend and network errors
* Expired sessions without refresh tokens are invalid
* Expired sessions with refresh tokens may be restored for renewal
* A session near expiration but still valid remains usable when no refresh token exists
* Successful refresh requires the replacement session to be securely persisted
* A failed replacement-session save is not treated as refresh success
* Refresh `401` and `403` responses invalidate the refresh credential
* Temporary refresh failures preserve the session for a later retry
* Local cleanup failure does not replace an authoritative backend authentication failure
* The refresh endpoint never receives a Bearer access token
* Login and registration remain public authentication endpoints
* Expired access tokens are never sent to protected endpoints
* Automatic HTTP retries remain intentionally excluded
* Competitive and economy mutations still require idempotency protection before retry support
* `ApiException` remains non-final because specialized exceptions extend it
* `ApiErrorCode.localStorageUnavailable` distinguishes local infrastructure failures from unexpected backend responses
* Android API 23 is now the minimum supported Android version
* The Android application ID and release signing configuration still require production setup before launch
* Social-provider authentication remains deferred
* Backend logout invalidation remains deferred
* League and Knockout backend repositories remain disconnected
* Purchases and Ads remain mock-driven
* No gameplay, League, or Knockout calculations changed

---

### 🧪 Validation

* [x] Secure session payload serialization reviewed
* [x] Secure session payload restoration reviewed
* [x] Secure session schema validation reviewed
* [x] Unexpected secure session fields reviewed
* [x] Corrupted secure session cleanup reviewed
* [x] Secure-storage read failure reviewed
* [x] Secure-storage write failure reviewed
* [x] Secure-storage delete failure reviewed
* [x] Sensitive storage-error exposure reviewed
* [x] Expired-session behavior reviewed
* [x] Refreshable expired-session behavior reviewed
* [x] UTC expiration normalization reviewed
* [x] Access-token normalization reviewed
* [x] Refresh-token normalization reviewed
* [x] Refresh-token omission reviewed
* [x] Refresh-token preservation reviewed
* [x] Refresh-token rotation reviewed
* [x] Blank refresh-token rejection reviewed
* [x] Expired refresh-response session rejection reviewed
* [x] Malformed refresh-response handling reviewed
* [x] Concurrent refresh coordination reviewed
* [x] Refresh persistence failure reviewed
* [x] Invalid-refresh credential clearing reviewed
* [x] Temporary refresh failure preservation reviewed
* [x] Login Bearer exclusion reviewed
* [x] Registration Bearer exclusion reviewed
* [x] Refresh Bearer exclusion reviewed
* [x] Protected endpoint Bearer injection reviewed
* [x] Expired Bearer-token exclusion reviewed
* [x] Blank Bearer-token exclusion reviewed
* [x] Session-store header failure mapping reviewed
* [x] Local-storage API error mapping reviewed
* [x] Invalid percent encoding reviewed
* [x] Repository-factory runtime validation reviewed
* [x] Shared session-store wiring reviewed
* [x] Mock runtime isolation reviewed
* [x] Authentication-session DTO tests reviewed
* [x] Authentication-response DTO tests reviewed
* [x] Refresh-token DTO tests reviewed
* [x] Secure-session persistence tests reviewed
* [x] Refresh-coordinator tests reviewed
* [x] Backend authentication repository tests reviewed
* [x] HTTP backend API client tests reviewed
* [x] Repository factory tests reviewed
* [x] Android minimum SDK reviewed
* [x] Runtime dependency placement reviewed
* [x] No gameplay behavior changed
* [x] No League calculations changed
* [x] No Knockout calculations changed

Final validation commands:

```bash
flutter pub get
dart format --set-exit-if-changed lib test
flutter analyze
flutter test
flutter build apk --debug
```

---

### 📌 Next Session

Session 33 — Authentication Session Startup Flow Verification

Planned focus:

* [ ] Verify application startup restoration from secure storage
* [ ] Trace the startup authentication-state call path
* [ ] Confirm backend runtime restores the persisted session once
* [ ] Confirm mock runtime never touches secure storage
* [ ] Add focused startup-restoration tests
* [ ] Add focused application-restart simulation tests
* [ ] Confirm loading and authentication-state transitions
* [ ] Confirm storage failures produce a recoverable UI error
* [ ] Update documentation for startup restoration
* [ ] Preserve all gameplay and competitive behavior

Session boundary:

* Maximum target: 3–5 production files
* Maximum target: 2–3 test files
* Do not begin social authentication
* Do not begin backend logout
* Do not begin League or Knockout backend integration
* Move unfinished secondary improvements into Session 34

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ⏳ Session 33 — Authentication Session Startup Flow Verification

---

### 🧭 Current State

Current session: Session 33 — Authentication Session Startup Flow Verification

Status: Ready ⏳

Future session policy:

* Sessions should remain narrowly scoped
* Prefer more sessions with fewer files per session
* Avoid combining unrelated architecture improvements
* Validate production files immediately alongside their tests
* Defer non-critical improvements instead of expanding the active session
* Target a shorter development and validation cycle for each session

---

## 🔄 Session Update

### Session: Session 33 — Authentication Session Startup Flow Verification

### Status:

✅ Completed

---

### 🎯 Objective

Verify and harden the application startup authentication flow after the secure session persistence and refresh-token work completed in Session 32.

Ensure authentication restoration runs through the existing repository boundary, startup failures remain distinguishable from a normal unauthenticated state, stale asynchronous results cannot replace newer state, mock runtime remains isolated from secure storage, and application-level repository instances remain stable across normal widget rebuilds and hot reload.

---

### 📦 Deliverables

* [x] Application startup authentication flow reviewed
* [x] `AuthGate` startup restoration flow hardened
* [x] `AuthRepository.currentAuthState()` preserved as the startup authentication boundary
* [x] Startup restoration initiated from `AuthGate.initState()`
* [x] Startup restoration removed from the widget build path
* [x] Normal `AuthGate` rebuilds prevented from triggering duplicate restoration calls
* [x] Dedicated authentication startup loading state implemented
* [x] Login screen hidden while startup restoration is unresolved
* [x] Game screen hidden while startup restoration is unresolved
* [x] Authenticated startup state routes to `GameScreen`
* [x] Restored `PlayerProfile` passed to `GameScreen`
* [x] Existing gameplay repository dependencies preserved
* [x] Unauthenticated startup state routes to `LoginScreen`
* [x] Startup infrastructure failures no longer silently become unauthenticated state
* [x] Recoverable startup error screen implemented
* [x] Safe startup error messaging implemented
* [x] Startup retry action implemented
* [x] Retry triggers a new `currentAuthState()` call
* [x] Successful retry exits the startup error state
* [x] Repository replacement restoration implemented
* [x] Stale authentication results ignored after repository replacement
* [x] Restoration generation guard implemented
* [x] Returned `AuthState.error` handled explicitly
* [x] Unexpected returned `AuthState.loading()` handled safely
* [x] Mock runtime remains independent from secure-storage initialization
* [x] Mock unauthenticated startup verified
* [x] Mock authenticated startup verified
* [x] Application repositories stabilized across rebuilds
* [x] Repository creation removed from `StoppyApp.build()`
* [x] Hot reload no longer replaces the mock authentication repository
* [x] Mock authenticated state preserved during hot reload
* [x] Hot restart behavior kept distinct from hot reload
* [x] No direct secure-storage dependency introduced into `AuthGate`
* [x] No new state-management dependency introduced
* [x] No backend logout endpoint introduced
* [x] No social authentication introduced
* [x] No refresh-token policy changes introduced
* [x] No League backend integration introduced
* [x] No Knockout backend integration introduced
* [x] No gameplay behavior changed
* [x] No League runtime behavior changed
* [x] No Knockout runtime behavior changed

---

### 🛠️ Work Done

* Replaced the previous startup `FutureBuilder` flow with explicit authentication startup state
* Added `_isRestoringAuthState`
* Added `_startupErrorMessage`
* Added `_restorationGeneration`
* Added `_beginAuthStateRestoration()`
* Added `_restoreAuthState()`
* Added `_showStartupError()`
* Started authentication restoration from `initState()`
* Prevented `currentAuthState()` from being called during `build()`
* Preserved one startup restoration operation across normal rebuilds
* Added authentication repository identity detection through `didUpdateWidget()`
* Restarted restoration when the injected `AuthRepository` changes
* Invalidated unresolved results from previous restoration generations
* Prevented stale authenticated results from replacing newer repository state
* Added explicit handling for `AuthStatus.authenticated`
* Added explicit handling for `AuthStatus.unauthenticated`
* Added explicit handling for `AuthStatus.error`
* Added safe handling for an unexpected returned `AuthStatus.loading`
* Added `_AuthStartupLoadingScreen`
* Added `_AuthStartupErrorScreen`
* Added a retry action to the startup error screen
* Preserved existing login behavior
* Preserved existing registration behavior
* Preserved the existing `GameScreen` dependency wiring
* Converted `StoppyApp` from `StatelessWidget` to `StatefulWidget`
* Moved default repository creation out of `StoppyApp.build()`
* Added persistent `_resolvedRepositories` state
* Created the default repository bundle once during `initState()`
* Added controlled repository recreation through `didUpdateWidget()`
* Recreated repositories only when the injected bundle or environment changes
* Preserved individual repository injection for tests and controlled runtimes
* Prevented hot reload from creating a new `MockAuthRepository`
* Prevented mock authentication state from being lost during hot reload
* Added focused `AuthGate` startup widget tests
* Added unresolved startup-state coverage using `Completer<AuthState>`
* Added unauthenticated startup coverage
* Added authenticated startup coverage
* Added normal rebuild coverage
* Added recoverable startup exception coverage
* Added retry coverage
* Added successful retry coverage
* Added repository replacement coverage
* Added stale-result rejection coverage
* Added unexpected loading-state coverage
* Added mock runtime startup coverage
* Restored unrelated repository-wide formatting changes
* Limited the final session scope to the intended authentication startup files

---

### 📁 Files Changed

Production:

* `lib/main.dart`
* `lib/features/auth/presentation/auth_gate.dart`

Tests:

* `test/features/auth/presentation/auth_gate_startup_test.dart`

---

### ⚠️ Notes / Decisions

* `AuthGate` remains responsible for the player-facing startup authentication transition
* `AuthRepository.currentAuthState()` remains the authentication restoration boundary
* Backend session restoration remains owned by the backend authentication repository
* Secure storage remains hidden behind the authentication repository and session-store abstractions
* `AuthGate` does not access secure storage directly
* Authentication restoration is not performed directly in `main.dart`
* Authentication restoration is not performed during `build()`
* A normal `AuthGate` rebuild does not create a new restoration operation
* Repository replacement intentionally starts a new restoration generation
* Results from previous restoration generations are ignored
* Startup failures are not interpreted as normal logout
* Startup failures do not automatically clear stored credentials from the presentation layer
* Domain-facing `AuthException` messages are reused where available
* Unexpected exceptions use a stable and safe user-facing message
* A returned `AuthState.error` produces recoverable startup UI
* An unexpected returned `AuthState.loading()` is treated as a recoverable restoration failure
* The loading screen prevents stale login or game UI from appearing during restoration
* Retry immediately returns the UI to the loading state
* Mock runtime continues to use in-memory authentication
* Mock startup does not initialize platform secure storage
* The existing login and registration flows remain unchanged
* Existing gameplay, Purchase, Ads, League, and Knockout repository wiring remains unchanged
* Repository bundles must not be created inside `StoppyApp.build()`
* Default repositories are now retained by `_StoppyAppState`
* Hot reload preserves the current widget state and repository instances
* Hot restart recreates the complete application and therefore resets mock in-memory authentication
* Returning to login after hot restart remains expected in mock runtime
* Persistent authentication across a full application restart remains a backend-runtime responsibility
* No provider credentials are stored or restored
* No social-provider authentication was introduced
* No backend logout invalidation was introduced
* No automatic HTTP retry behavior was introduced
* Competitive state remains server-authoritative
* No gameplay, League, or Knockout calculations changed
* Unrelated formatter changes from Sessions 29–32 were restored before final validation

---

### 🧪 Validation

* [x] Startup authentication call path reviewed
* [x] `AuthRepository.currentAuthState()` invocation reviewed
* [x] Single lifecycle restoration reviewed
* [x] Normal `AuthGate` rebuild behavior reviewed
* [x] Startup loading state reviewed
* [x] Authenticated startup transition reviewed
* [x] Restored player-profile propagation reviewed
* [x] Unauthenticated startup transition reviewed
* [x] Startup exception handling reviewed
* [x] Returned authentication error-state handling reviewed
* [x] Unexpected loading-state handling reviewed
* [x] Recoverable startup error UI reviewed
* [x] Retry behavior reviewed
* [x] Successful retry transition reviewed
* [x] Repository replacement behavior reviewed
* [x] Stale restoration-result rejection reviewed
* [x] Mock unauthenticated startup reviewed
* [x] Mock authenticated startup reviewed
* [x] Mock secure-storage isolation reviewed
* [x] Application-level repository lifecycle reviewed
* [x] Repository creation outside `build()` reviewed
* [x] Hot reload repository preservation reviewed
* [x] Hot reload authenticated-state preservation manually verified
* [x] Hot restart mock-runtime behavior reviewed
* [x] Existing repository dependency wiring reviewed
* [x] Unrelated formatter changes removed
* [x] Working-tree session scope reviewed
* [x] Static analysis passed
* [x] Focused startup tests passed
* [x] Full test suite passed
* [x] No gameplay behavior changed
* [x] No League calculations changed
* [x] No Knockout calculations changed

Final validation commands:

```bash
dart format \
  lib/main.dart \
  lib/features/auth/presentation/auth_gate.dart \
  test/features/auth/presentation/auth_gate_startup_test.dart

flutter analyze
flutter test test/features/auth/presentation/auth_gate_startup_test.dart
flutter test
git diff --check
```

Recorded automated validation results:

* `flutter analyze` — no issues found
* Focused startup-authentication tests — 9 tests passed
* Complete Flutter test suite — 429 tests passed
* `git diff --check` — no whitespace errors

Manual iOS Simulator validation:

* Application launched successfully
* Unauthenticated mock startup reached `LoginScreen`
* Registration/login reached `GameScreen`
* Hot reload preserved the authenticated game state
* Hot reload did not replace the mock authentication repository
* Hot restart behavior remained consistent with memory-only mock authentication
* No startup crash or authentication loop was observed

---

### 📌 Next Session

Session 34 — Authentication Logout + Session Lifecycle Hardening

Planned focus:

* [ ] Review the current logout call path
* [ ] Trace logout from `GameScreen` through `AuthRepository`
* [ ] Verify local session cleanup during logout
* [ ] Verify authenticated-to-unauthenticated UI transitions
* [ ] Prevent stale asynchronous authentication operations after logout
* [ ] Add repeated login/logout lifecycle coverage
* [ ] Add focused logout widget tests
* [ ] Add focused backend logout-session cleanup tests
* [ ] Define future backend token-invalidation requirements
* [ ] Preserve local logout behavior when backend invalidation is unavailable
* [ ] Confirm secure-session cleanup behavior
* [ ] Preserve mock runtime isolation
* [ ] Preserve gameplay and competitive behavior

Session boundary:

* Maximum target: 3–5 production files
* Maximum target: 2–3 test files
* Do not begin social authentication
* Do not begin League or Knockout backend integration
* Do not introduce automatic HTTP retries
* Do not redesign authentication repository contracts
* Do not expand refresh-token policy unless required by a confirmed logout defect
* Move unfinished secondary improvements into Session 35

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ⏳ Session 34 — Authentication Logout + Session Lifecycle Hardening

---

### 🧭 Current State

Current session: Session 34 — Authentication Logout + Session Lifecycle Hardening

Status: Ready ⏳

Future session policy:

* Sessions should remain narrowly scoped
* Prefer more sessions with fewer files per session
* Avoid combining unrelated architecture improvements
* Validate production files immediately alongside their tests
* Validate application-level dependency lifecycles when repositories are injected
* Restore unrelated formatter changes before final validation
* Include manual Simulator validation for lifecycle-sensitive authentication changes
* Defer non-critical improvements instead of expanding the active session
* Target a shorter development and validation cycle for each session

---

## 🔄 Session Update

### Session: Session 34 — Authentication Logout + Session Lifecycle Hardening

### Status:

✅ Completed

---

### 🎯 Objective

Harden the complete authentication logout and repeated login/logout lifecycle while preserving repository boundaries, secure-session behavior, mock runtime isolation, application-level repository stability, gameplay systems, League runtime, Knockout runtime, Purchase behavior, and Ads behavior.

Ensure logout is coordinated through `AuthGate`, stale asynchronous authentication operations cannot overwrite newer user intent, failed logout attempts preserve the authenticated UI, and repeated authentication cycles work without recreating the application repository bundle.

---

### 📦 Deliverables

* [x] Existing logout call path reviewed
* [x] Logout traced from `GameScreen` through `AuthGate` and `AuthRepository`
* [x] `AuthGate` established as the logout state owner
* [x] `GameScreen` kept independent from direct repository logout calls
* [x] Logout callback integration added to `GameScreen`
* [x] Logout loading state implemented
* [x] Duplicate logout protection implemented
* [x] Rapid repeated logout taps prevented
* [x] Logout progress indicator implemented
* [x] Logout error presentation implemented
* [x] Failed logout preserves the authenticated `GameScreen`
* [x] Failed logout preserves the active `PlayerProfile`
* [x] Successful logout clears authenticated presentation state
* [x] Successful logout removes `GameScreen`
* [x] Successful logout routes to `LoginScreen`
* [x] Successful logout does not restart startup restoration
* [x] Startup-only generation guard expanded into an authentication lifecycle guard
* [x] Stale startup restoration results rejected
* [x] Stale login results rejected
* [x] Stale registration results rejected
* [x] Stale logout results rejected
* [x] Repository replacement stale-result protection implemented
* [x] Latest authentication lifecycle intent takes priority
* [x] Repeated login → logout → login → logout lifecycle implemented
* [x] Repeated lifecycle works without recreating `AuthGate`
* [x] Backend local session cleanup behavior reviewed
* [x] Backend logout idempotency preserved
* [x] Backend logout confirmed to avoid HTTP logout requests
* [x] Mock logout behavior reviewed
* [x] Mock logout clears only current authentication
* [x] Registered mock users remain available after logout
* [x] Mock user can log in again after logout
* [x] Focused logout lifecycle widget tests implemented
* [x] Mock authentication logout tests implemented
* [x] Manual iOS Simulator validation completed
* [x] No social authentication introduced
* [x] No backend logout endpoint introduced
* [x] No refresh-token policy expansion introduced
* [x] No League backend integration introduced
* [x] No Knockout backend integration introduced
* [x] No gameplay behavior changed
* [x] No League runtime behavior changed
* [x] No Knockout runtime behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

---

### 🛠️ Work Done

* Replaced the startup-only authentication generation guard with `_authLifecycleGeneration`

* Applied authentication lifecycle generation protection to:

  * startup session restoration
  * login
  * registration
  * logout
  * authentication repository replacement

* Added `AuthGate`-owned logout execution

* Added `_isLoggingOut`

* Added `_logoutErrorMessage`

* Added `_logout()`

* Added duplicate logout protection

* Invalidated older asynchronous authentication operations whenever a newer lifecycle action starts

* Prevented stale login results from restoring authenticated state after repository replacement

* Prevented stale logout results from replacing the state of a newly injected repository

* Preserved generation checks after asynchronous operations

* Preserved `mounted` checks before updating widget state

* Added successful logout transition to `AuthState.unauthenticated()`

* Cleared register mode and active submission state after successful logout

* Preserved authenticated state when logout fails

* Reused domain-safe `AuthException` messages for logout errors

* Added a safe generic logout error for unexpected failures

* Passed logout state from `AuthGate` into `GameScreen`

* Added the following `GameScreen` properties:

  * `onLogout`
  * `isLoggingOut`
  * `logoutErrorMessage`

* Added `_LogoutControl`

* Added a stable `game_logout_button` key for widget testing

* Disabled the Logout button while logout is running

* Added a progress indicator while logout is running

* Added logout failure feedback without modifying gameplay state

* Kept `GameScreen` free from direct `AuthRepository.logout()` calls

* Preserved existing Store, League, Knockout, gameplay, score, GP, and ad flows

* Replaced the remaining Portuguese gameplay comment with an English comment

* Added focused widget tests for:

  * authenticated logout
  * authenticated profile removal
  * repeated login/logout cycles
  * rapid duplicate logout taps
  * failed logout
  * stale login completion
  * authentication repository replacement
  * stale logout completion

* Added mock repository coverage confirming:

  * logout clears current authentication
  * registered users remain stored
  * users can log in again after logout

---

### 📁 Files Changed

Production:

* `lib/features/auth/presentation/auth_gate.dart`
* `lib/features/game/game_screen.dart`

Tests:

* `test/features/auth/data/mock_auth_repository_test.dart`
* `test/features/auth/presentation/auth_gate_logout_test.dart`

Documentation:

* `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* `AuthGate` remains the owner of authentication presentation state
* `GameScreen` only reports logout intent through a callback
* `GameScreen` does not call `AuthRepository.logout()` directly
* Authentication repositories remain responsible for their own session cleanup
* Backend logout clears the local `AuthSessionStore`
* Backend logout remains idempotent
* Server-side access-token and refresh-token invalidation remains deferred
* No backend logout HTTP request is made
* Mock logout clears the current authenticated player only
* Mock logout does not delete registered users
* A mock user can log in again during the same application process
* Successful logout transitions directly to `LoginScreen`
* Successful logout does not trigger `currentAuthState()` again
* Failed logout keeps `GameScreen` visible
* Failed logout does not falsely present an unauthenticated state
* Failed logout does not clear the presentation-layer `PlayerProfile`
* Rapid repeated taps cannot create duplicate logout calls
* Stale asynchronous operations cannot replace a newer authentication lifecycle state
* Repository replacement creates a new authentication lifecycle generation
* Results from the previous repository are ignored
* The latest authentication lifecycle intent wins
* Existing startup authentication behavior from Session 33 remains preserved
* Hot reload continues to preserve application repository instances
* Hot restart continues to reset mock in-memory authentication
* Persistent authentication across application restarts remains a backend-runtime responsibility
* No social authentication was introduced
* No refresh-token behavior was modified
* No automatic HTTP retry behavior was introduced
* No new state-management dependency was introduced
* Competitive state remains server-authoritative
* No gameplay, League, Knockout, Purchase, or Ads calculations changed

---

### 🧪 Validation

* [x] Logout callback architecture reviewed
* [x] Direct repository access from `GameScreen` excluded
* [x] `AuthGate` logout ownership reviewed
* [x] Successful logout transition reviewed
* [x] Failed logout transition reviewed
* [x] Authenticated profile removal reviewed
* [x] Login screen transition reviewed
* [x] Startup restoration exclusion after logout reviewed
* [x] Duplicate logout protection reviewed
* [x] Logout progress state reviewed
* [x] Logout error presentation reviewed
* [x] Authentication lifecycle generation guard reviewed
* [x] Stale login-result rejection reviewed
* [x] Stale logout-result rejection reviewed
* [x] Authentication repository replacement reviewed
* [x] Repeated login/logout lifecycle reviewed
* [x] Backend local session cleanup reviewed
* [x] Backend logout idempotency reviewed
* [x] Backend HTTP logout exclusion reviewed
* [x] Mock logout behavior reviewed
* [x] Mock user preservation reviewed
* [x] Mock re-login behavior reviewed
* [x] Code formatting passed
* [x] Static analysis passed
* [x] Focused logout widget tests passed
* [x] Mock authentication repository tests passed
* [x] Full Flutter test suite passed
* [x] Manual iOS Simulator validation passed
* [x] No gameplay behavior changed
* [x] No League calculations changed
* [x] No Knockout calculations changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands:

```bash
dart format lib/features/game/game_screen.dart
flutter analyze
flutter test test/features/auth/presentation/auth_gate_logout_test.dart
flutter test test/features/auth/data/mock_auth_repository_test.dart
flutter test
git diff --check
```

Recorded automated validation results:

* `dart format` — 1 file formatted, 0 changes required
* `flutter analyze` — no issues found
* Focused logout lifecycle tests — 7 tests passed
* Mock authentication repository tests — 8 tests passed
* Complete Flutter test suite — 437 tests passed
* Session 34 changed files — no whitespace errors
* `docs/App_Dev_Status.md` EOF whitespace must be normalized while appending this update
* Run `git diff --check` again after saving the documentation update

Manual iOS Simulator validation:

* Application launched successfully
* Registration reached `GameScreen`
* Logout reached `LoginScreen`
* The authenticated `GameScreen` was removed after logout
* The registered mock user remained available
* Login after logout succeeded
* Repeated login/logout cycles succeeded
* Rapid logout interaction did not create duplicate transitions
* Logout progress state behaved correctly
* Hot reload preserved authenticated state
* Hot restart returned to the login flow in mock runtime
* No authentication loop was observed
* No startup crash was observed
* No logout crash was observed
* No unexpected terminal exception was observed

---

### 📌 Next Session

Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness

Planned focus:

* [ ] Review the complete authentication lifecycle implemented during Sessions 31–34
* [ ] Review authentication repository responsibilities
* [ ] Review startup restoration ownership
* [ ] Review secure-session persistence ownership
* [ ] Review refresh-token coordination ownership
* [ ] Review logout lifecycle ownership
* [ ] Identify duplicated or obsolete authentication code
* [ ] Verify backend runtime repository composition
* [ ] Verify mock runtime isolation
* [ ] Verify authentication tokens cannot reach logs or presentation errors
* [ ] Verify storage exceptions cannot expose sensitive session values
* [ ] Confirm public authentication endpoint handling
* [ ] Confirm protected endpoint Bearer-token handling
* [ ] Identify exact prerequisites for League backend integration
* [ ] Fix confirmed authentication defects only
* [ ] Update authentication architecture documentation where required
* [ ] Do not begin League backend repository implementation
* [ ] Do not begin Knockout backend repository implementation
* [ ] Do not introduce social authentication
* [ ] Do not introduce backend logout invalidation
* [ ] Preserve all gameplay and competitive behavior

Session boundary:

* Maximum target: 3–5 production files
* Maximum target: 2–3 test files
* Keep the session narrowly scoped
* Prefer documentation, review, and confirmed defect fixes
* Do not redesign authentication repository contracts without a confirmed defect
* Do not expand refresh-token behavior without a confirmed defect
* Do not introduce automatic HTTP retries
* Do not begin competitive backend endpoint implementation
* Move non-critical improvements into later sessions

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ⏳ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness

---

### 🧭 Current State

Current session: Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness

Status: Ready ⏳

Future session policy:

* Sessions should remain narrowly scoped
* Prefer more sessions with fewer files per session
* Avoid combining unrelated architecture improvements
* Validate production files immediately alongside their tests
* Validate application-level dependency lifecycles when repositories are injected
* Preserve authentication secrets outside logs and presentation errors
* Restore unrelated formatter changes before final validation
* Include manual Simulator validation for lifecycle-sensitive authentication changes
* Defer non-critical improvements instead of expanding the active session
* Target a shorter development and validation cycle for each session

---

## 🔄 Session Update

### Session: Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness

### Status:

✅ Completed

---

### 🎯 Objective

Perform a final review of the authentication lifecycle implemented during Sessions 31–34 and confirm that the authentication architecture is ready to support future backend-backed competitive features.

Review repository responsibilities, startup restoration, secure-session persistence, refresh coordination, logout ownership, HTTP authorization behavior, runtime composition, mock-runtime isolation, secret safety, and the exact prerequisites required before beginning League backend integration.

Only confirmed defects were to be fixed. No speculative authentication redesign or competitive backend implementation was introduced.

---

### 📦 Deliverables

* [x] Complete authentication lifecycle reviewed
* [x] Authentication repository responsibilities reviewed
* [x] `AuthGate` presentation ownership confirmed
* [x] `GameScreen` logout callback boundary confirmed
* [x] Backend authentication repository ownership confirmed
* [x] Secure-session persistence ownership confirmed
* [x] Refresh-token coordination ownership confirmed
* [x] HTTP Authorization header ownership confirmed
* [x] Startup restoration flow reviewed
* [x] Registration flow reviewed
* [x] Login flow reviewed
* [x] Authenticated profile restoration reviewed
* [x] Near-expiration session flow reviewed
* [x] Expired refreshable session flow reviewed
* [x] Expired non-refreshable session flow reviewed
* [x] Refresh success behavior reviewed
* [x] Invalid refresh credential behavior reviewed
* [x] Temporary refresh failure behavior reviewed
* [x] Logout lifecycle reviewed
* [x] Repeated login/logout lifecycle reviewed
* [x] Repository replacement stale-result protection reviewed
* [x] Authentication lifecycle generation guards reviewed
* [x] Authentication secret and diagnostic safety reviewed
* [x] Access-token exposure protections reviewed
* [x] Refresh-token exposure protections reviewed
* [x] Password exposure protections reviewed
* [x] Secure-storage error safety reviewed
* [x] Public authentication endpoint classification reviewed
* [x] Protected endpoint Bearer-token behavior reviewed
* [x] Exact public authentication path matching hardened
* [x] Query-string authentication path rejection implemented
* [x] Fragment authentication path rejection implemented
* [x] Absolute authentication URL rejection preserved
* [x] Authority-containing path rejection preserved
* [x] Auth-like sibling path rejection validated
* [x] Relative path without leading slash rejection implemented
* [x] Exact case-sensitive endpoint matching validated
* [x] Registration endpoint remains public
* [x] Login endpoint remains public
* [x] Refresh endpoint remains public
* [x] Protected endpoints remain protected
* [x] Repository factory composition reviewed
* [x] Shared backend `AuthSessionStore` wiring confirmed
* [x] Shared backend API client wiring confirmed
* [x] Mock runtime secure-storage isolation confirmed
* [x] Application repository stability reviewed
* [x] Duplicate refresh ownership excluded
* [x] Obsolete authentication architecture statements identified
* [x] Authentication architecture documentation updated
* [x] Secure-session architecture documentation updated
* [x] Refresh-token architecture documentation updated
* [x] Current versioned REST API families documented
* [x] Game Engine RP responsibility removed from documentation
* [x] PP tier responsibilities documented
* [x] League backend integration prerequisites documented
* [x] Manual iOS Simulator validation completed
* [x] No social authentication introduced
* [x] No backend logout invalidation introduced
* [x] No automatic HTTP retries introduced
* [x] No League backend repository implementation introduced
* [x] No Knockout backend repository implementation introduced
* [x] No gameplay behavior changed
* [x] No League runtime behavior changed
* [x] No Knockout runtime behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

---

### 🛠️ Work Done

* Reviewed the complete authentication architecture across:

  * `AuthGate`
  * `AuthRepository`
  * `BackendAuthRepository`
  * `MockAuthRepository`
  * `AuthSessionStore`
  * `SecureAuthSessionStore`
  * `InMemoryAuthSessionStore`
  * `AuthSessionRefreshCoordinator`
  * `HttpBackendApiClient`
  * `RepositoryFactory`
  * application repository composition

* Confirmed that presentation code does not access secure storage directly

* Confirmed that `GameScreen` does not access `AuthRepository` directly

* Confirmed that authentication repositories own session persistence and cleanup

* Confirmed that `AuthGate` owns authentication presentation transitions

* Confirmed that `HttpBackendApiClient` owns Authorization header construction

* Confirmed that refresh coordination remains centralized in `AuthSessionRefreshCoordinator`

* Confirmed that backend runtime shares one `AuthSessionStore` between:

  * `BackendAuthRepository`
  * `HttpBackendApiClient`

* Confirmed that Auth, League, and Knockout backend repositories share one backend API client

* Confirmed that mock runtime remains isolated from:

  * secure storage
  * backend HTTP networking
  * backend session persistence

* Reviewed authentication lifecycle flows for:

  * startup without a session
  * startup with a valid session
  * startup with a near-expiration session
  * startup with an expired refreshable session
  * startup with an expired non-refreshable session
  * registration
  * login
  * authenticated profile restoration
  * refresh success
  * invalid refresh credentials
  * temporary refresh network failure
  * logout
  * repeated login/logout
  * repository replacement during asynchronous authentication

* Confirmed that stale asynchronous authentication results cannot replace newer lifecycle intent

* Reviewed authentication diagnostics and confirmed that presentation and storage errors do not expose:

  * access tokens
  * refresh tokens
  * passwords
  * Authorization header values
  * secure-session payload contents

* Identified one confirmed defect in `ApiContract.isPublicAuthPath`

* The previous normalization behavior could extract `Uri.path` from a path containing a query string or fragment and classify it as a public authentication endpoint

* Hardened public authentication path normalization

* Public authentication path matching now rejects:

  * query parameters
  * fragments
  * absolute URLs
  * URI authorities
  * relative paths without a leading slash
  * auth-like sibling paths
  * case variants

* Preserved trailing-slash normalization

* Preserved surrounding-whitespace normalization

* Preserved exact matching for:

  * `/api/v1/auth/register`
  * `/api/v1/auth/login`
  * `/api/v1/auth/refresh`

* Added focused API contract tests for:

  * all public authentication endpoints
  * protected endpoints
  * surrounding whitespace
  * trailing slashes
  * absolute URLs
  * authority-containing paths
  * query parameters
  * fragments
  * query plus fragment combinations
  * auth-like sibling paths
  * paths without a leading slash
  * case-sensitive matching
  * blank paths

* Updated `docs/Architecture.md`

* Added Authentication Integration Readiness documentation

* Documented authentication ownership rules

* Documented local-only logout behavior

* Documented deferred server-side token invalidation

* Documented prerequisites before League backend integration

* Replaced obsolete in-memory-only session documentation with the current secure-session architecture

* Documented that backend runtime uses `SecureAuthSessionStore`

* Documented that mock runtime remains memory-only

* Documented that refresh-token execution is implemented in the authentication data layer

* Updated Sessions 31–32 authentication architecture documentation

* Updated REST API documentation to use centralized `/api/v1` contract families

* Removed obsolete RP responsibility from the Game Engine documentation

* Documented PP calculation based on the active tier

* Documented PP tier progression after Target hits

---

### 📁 Files Changed

Production:

* `lib/core/backend/api_contract.dart`

Tests:

* `test/core/backend/api_contract_test.dart`

Documentation:

* `docs/Architecture.md`
* `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* The existing authentication lifecycle architecture was generally correct and was preserved
* Only one confirmed production defect was found
* `ApiContract.isPublicAuthPath` now uses strict relative-path validation
* Only registration, login, and refresh are public authentication endpoints
* Public authentication paths are matched exactly
* Public authentication paths may contain surrounding whitespace and trailing slashes
* Paths containing query parameters or fragments are not treated as public
* Absolute authentication URLs are not treated as public paths
* Paths containing URI authorities are not treated as public
* Relative paths without a leading slash are not accepted
* Auth-like sibling paths are not accepted
* Endpoint matching remains case-sensitive
* Request execution already rejected query strings and fragments inside request paths
* The contract helper is now independently strict and no longer depends on later request validation
* `AuthGate` remains the authentication presentation-state owner
* `GameScreen` remains independent from authentication repository implementations
* `BackendAuthRepository` remains responsible for backend authentication and local session cleanup
* `AuthSessionStore` remains responsible for session persistence
* `SecureAuthSessionStore` is used only in backend runtime
* `InMemoryAuthSessionStore` remains available for mock runtime and tests
* `AuthSessionRefreshCoordinator` remains the only refresh coordination owner
* `HttpBackendApiClient` remains responsible for Authorization header construction
* Caller-provided Authorization headers cannot override session authorization
* Expired or blank access tokens are not sent
* Login, registration, and refresh requests do not receive Bearer tokens
* Backend logout remains local-only
* Server-side token invalidation remains deferred until a backend endpoint exists
* Mock runtime remains the default runtime
* Mock runtime does not initialize secure storage
* Backend League and Knockout repositories remain disconnected skeletons
* No broad authentication refactoring was performed
* No authentication repository contract was redesigned
* No new state-management or dependency-injection package was introduced
* No automatic HTTP retry behavior was introduced
* Competitive and economy mutations still require an idempotency strategy before retry support
* Competitive state remains server-authoritative
* No gameplay, League, Knockout, Purchase, or Ads behavior changed

---

### 🧪 Validation

* [x] Authentication repository boundaries reviewed
* [x] Authentication presentation ownership reviewed
* [x] Secure-session ownership reviewed
* [x] Refresh coordination ownership reviewed
* [x] HTTP authorization ownership reviewed
* [x] Startup restoration lifecycle reviewed
* [x] Registration lifecycle reviewed
* [x] Login lifecycle reviewed
* [x] Profile restoration lifecycle reviewed
* [x] Refresh lifecycle reviewed
* [x] Logout lifecycle reviewed
* [x] Repeated authentication lifecycle reviewed
* [x] Stale authentication result protection reviewed
* [x] Secret and diagnostic safety reviewed
* [x] Public authentication endpoint matching reviewed
* [x] Protected endpoint behavior reviewed
* [x] Repository factory wiring reviewed
* [x] Shared backend session store reviewed
* [x] Shared backend API client reviewed
* [x] Mock runtime isolation reviewed
* [x] Application repository stability reviewed
* [x] API contract tests expanded
* [x] Query-path rejection validated
* [x] Fragment-path rejection validated
* [x] Absolute URL rejection validated
* [x] Authority rejection validated
* [x] Auth-like sibling rejection validated
* [x] Missing leading slash rejection validated
* [x] Case-sensitive matching validated
* [x] Blank path rejection validated
* [x] Architecture documentation reviewed
* [x] Secure-session documentation reviewed
* [x] Refresh-token documentation reviewed
* [x] Versioned REST API documentation reviewed
* [x] Game Engine responsibilities reviewed
* [x] League backend prerequisites reviewed
* [x] Code formatting passed
* [x] Static analysis passed
* [x] Focused API contract tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed
* [x] Manual iOS Simulator validation passed
* [x] No gameplay behavior changed
* [x] No League calculations changed
* [x] No Knockout calculations changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands:

```bash
dart format \
  lib/core/backend/api_contract.dart \
  test/core/backend/api_contract_test.dart

flutter test test/core/backend/api_contract_test.dart
flutter analyze
flutter test
git diff --check
```

Recorded automated validation results:

* `dart format` — completed successfully
* Focused API contract tests — passed
* `flutter analyze` — no issues found
* Complete Flutter test suite — 442 tests passed
* `git diff --check` — no whitespace errors
* Session changes remained limited to the intended production, test, and documentation files

Manual iOS Simulator validation:

* Application launched successfully
* Unauthenticated mock startup reached `LoginScreen`
* Registration reached `GameScreen`
* Logout returned to `LoginScreen`
* Login after logout succeeded
* Repeated login/logout cycles succeeded
* Hot reload preserved authenticated state
* Hot restart returned to the login flow in mock runtime
* No authentication loop was observed
* No startup crash was observed
* No logout crash was observed
* No unexpected terminal exception was observed
* No secure-storage access occurred in mock runtime
* No unexpected backend network request occurred in mock runtime

---

### 📌 Next Session

Session 36 — League Backend Integration Foundation

Planned focus:

* [ ] Review the existing `LeagueRepository` contract for backend implementation readiness
* [ ] Review League DTO coverage against repository operations
* [ ] Define exact `/api/v1/league/*` request and response contracts
* [ ] Implement authenticated League read operations first
* [ ] Implement League snapshot retrieval
* [ ] Implement League history retrieval
* [ ] Implement League records retrieval
* [ ] Implement League achievements retrieval
* [ ] Map League DTOs into existing domain models
* [ ] Map API errors into League domain-facing failures
* [ ] Preserve mock League runtime as the default runtime
* [ ] Keep League settlement server-authoritative
* [ ] Do not implement competitive mutations before idempotency contracts are defined
* [ ] Do not implement League entry or run submission without server-side validation rules
* [ ] Add focused backend League repository tests
* [ ] Preserve all existing gameplay and Knockout behavior

Session boundary:

* Begin with authenticated read-only League operations
* Do not combine League reads and competitive mutations in one session
* Do not implement automatic HTTP retries
* Do not implement client-side settlement authority
* Do not change League scoring, ranking, promotion, or relegation rules
* Do not begin Knockout backend integration
* Preserve mock repositories as the default runtime
* Keep the session narrowly scoped
* Move League entry and run submission into later sessions after idempotency and validation contracts are finalized

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ⏳ Session 36 — League Backend Integration Foundation

---

### 🧭 Current State

Current session: Session 36 — League Backend Integration Foundation

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Begin backend feature integration with read-only operations
* Separate backend reads from competitive mutations
* Define idempotency before implementing competitive writes
* Preserve mock repositories as the default runtime
* Keep competitive state server-authoritative
* Validate DTO mapping and error handling alongside each endpoint
* Avoid broad refactoring during backend feature integration
* Preserve existing gameplay and Knockout behavior
* Include Simulator validation when backend runtime becomes available

---

## 🔄 Session Update

### Session: Session 36 — League Backend Integration Foundation

### Status:

✅ Completed

---

### 🎯 Objective

Implement the first backend-backed League integration layer through authenticated read-only League operations while preserving the mock-driven default runtime, existing League domain rules, gameplay behavior, Knockout behavior, and server-authoritative competitive model.

The session focused only on safe League reads. Competitive mutations such as weekly entry, run submission, GP deduction, re-entry, and settlement remain intentionally disconnected until idempotency, validation, and backend authority contracts are finalized.

---

### 📦 Deliverables

* [x] Existing `LeagueRepository` contract reviewed for backend readiness
* [x] League backend read-only operation scope defined
* [x] `BackendLeagueRepository` read-only operations implemented
* [x] Authenticated current League entry retrieval implemented
* [x] Authenticated division ranking retrieval implemented
* [x] Authenticated player snapshot retrieval implemented
* [x] Authenticated player League history retrieval implemented
* [x] Authenticated player League records retrieval implemented
* [x] Authenticated player League achievements retrieval implemented
* [x] Authenticated player weekly runs retrieval implemented
* [x] Backend League mutation methods kept explicitly disconnected
* [x] `enterWeeklyLeague` remains disconnected
* [x] `submitLeagueRun` remains disconnected
* [x] `settleCurrentSeason` remains disconnected
* [x] League API endpoint paths centralized in `ApiContract`
* [x] `leagueCurrentEntry` endpoint added
* [x] `leagueRanking` endpoint added
* [x] League mutation endpoint naming clarified with `leagueEnter`
* [x] League read DTOs implemented
* [x] League ranking entry DTO implemented
* [x] League ranking response DTO implemented
* [x] League ranking snapshot DTO implemented
* [x] League current entry response DTO implemented
* [x] League history response DTO implemented
* [x] League weekly runs response DTO implemented
* [x] League persisted DTO validation hardened
* [x] League DTO malformed payload errors standardized
* [x] DTO-owned malformed payload errors changed to `FormatException`
* [x] `JsonReader` structural malformed payload behavior reviewed
* [x] Defensive League snapshot validation implemented
* [x] Duplicate snapshot rank rejection implemented
* [x] Current player duplicate snapshot rejection implemented
* [x] League ranking entry player/score consistency validation implemented
* [x] Negative competitive value validation preserved
* [x] Invalid enum validation preserved
* [x] Invalid season identifier validation preserved
* [x] Local backend repository input validation implemented
* [x] Empty/whitespace player IDs rejected before HTTP calls
* [x] Invalid division numbers rejected before HTTP calls
* [x] Malformed DTO payloads mapped into repository domain errors
* [x] API failures mapped into repository domain errors
* [x] Network/server/auth failures mapped safely
* [x] Backend read operations use `BackendApiClient`
* [x] Backend League repository does not access `AuthSessionStore` directly
* [x] Repository factory backend League wiring verified
* [x] Shared backend API client wiring preserved
* [x] Mock League repository remains default runtime
* [x] Backend runtime remains opt-in only
* [x] Purchase repository remains mock-driven
* [x] Ads repository remains mock-driven
* [x] Knockout backend integration not started
* [x] No League entry backend implementation introduced
* [x] No League run submission backend implementation introduced
* [x] No League settlement backend implementation introduced
* [x] No GP deduction backend implementation introduced
* [x] No idempotency implementation introduced
* [x] No automatic HTTP retry behavior introduced
* [x] No gameplay behavior changed
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed
* [x] Backend League repository tests added
* [x] League read DTO tests added
* [x] League persistence DTO tests updated
* [x] Repository factory tests updated
* [x] API documentation updated
* [x] Manual review completed
* [x] Static analysis passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed

---

### 🛠️ Work Done

* Implemented read-only backend operations in `BackendLeagueRepository` for:

  * current player League entry
  * division ranking
  * player ranking snapshot
  * player League history
  * player League records
  * player League achievements
  * current weekly League runs

* Preserved explicit disconnected behavior for competitive mutations:

  * `enterWeeklyLeague`
  * `submitLeagueRun`
  * `settleCurrentSeason`

* Added centralized League API contract paths:

  * `GET /api/v1/league/entry`
  * `GET /api/v1/league/ranking`
  * `GET /api/v1/league/snapshot`
  * `GET /api/v1/league/history`
  * `GET /api/v1/league/records`
  * `GET /api/v1/league/runs`
  * `GET /api/v1/league/achievements`

* Clarified the future League entry mutation path naming:

  * renamed `leagueEntry` to `leagueEnter`
  * preserved the path `/api/v1/league/enter`

* Added League read DTO coverage for backend response payloads

* Added mapping from League backend DTOs into existing domain models

* Hardened League DTO payload validation for:

  * missing required fields
  * malformed collection wrappers
  * invalid enum values
  * negative competitive values
  * inconsistent player IDs between ranking entry and weekly score
  * inconsistent snapshot rank relationships
  * duplicate snapshot ranks
  * current player appearing inside nearby ranking lists

* Standardized DTO-owned malformed payload failures to `FormatException`

* Preserved `JsonReader` structural parsing errors as `ApiException(ApiErrorCode.malformedPayload)`

* Updated `BackendLeagueRepository` error handling so backend read operations safely map:

  * API failure responses
  * `ApiException`
  * `FormatException`
  * `ArgumentError`
  * `StateError`

* Added local input validation before backend requests for:

  * empty or whitespace-only player IDs
  * non-positive division numbers

* Confirmed invalid local inputs do not trigger backend API calls

* Confirmed backend read methods use query parameters required by the current `LeagueRepository` contract

* Confirmed `BackendLeagueRepository` uses only `BackendApiClient` and does not access session storage directly

* Updated repository factory coverage to confirm backend runtime wiring

* Confirmed backend runtime wires:

  * `BackendAuthRepository`
  * `BackendLeagueRepository`
  * `BackendKnockoutRepository`

* Confirmed backend repositories share one backend API client

* Confirmed mock runtime continues to use:

  * `MockAuthRepository`
  * `MockLeagueRepository`
  * `MockKnockoutRepository`

* Confirmed mock runtime ignores backend-only dependencies

* Added focused tests for backend League repository reads

* Added focused tests for League read DTO decoding and validation

* Added focused tests for League persistence DTO malformed payload behavior

* Added repository factory tests for backend League wiring and disconnected mutation behavior

* Updated `docs/API_Plan.md` with League read-only backend contracts

---

### 📁 Files Changed

Production:

* `lib/core/backend/api_contract.dart`
* `lib/core/backend/json_reader.dart`
* `lib/features/league/data/backend/backend_league_repository.dart`
* `lib/features/league/data/dto/league_persistence_dtos.dart`
* `lib/features/league/data/dto/league_read_dtos.dart`

Tests:

* `test/core/repositories/repository_factory_test.dart`
* `test/features/league/data/backend/backend_league_repository_test.dart`
* `test/features/league/data/dto/league_persistence_dtos_test.dart`
* `test/features/league/data/dto/league_read_dtos_test.dart`

Documentation:

* `docs/API_Plan.md`

---

### ⚠️ Notes / Decisions

* Session 36 intentionally implemented only authenticated League read operations
* Competitive League mutations remain disconnected
* League entry backend implementation remains deferred
* League run submission backend implementation remains deferred
* League settlement backend implementation remains deferred
* League re-entry backend implementation remains deferred
* GP deduction backend implementation remains deferred
* Idempotency contracts remain required before competitive writes are implemented
* Server-side validation remains required before accepting competitive League mutations
* Backend must remain authoritative for competitive state
* Client-side League ranking, scoring, promotion, relegation, and settlement rules were not changed
* UI does not calculate backend League competitive state
* Backend DTOs remain data-layer only
* Domain models remain backend-agnostic
* `BackendLeagueRepository` does not access `AuthSessionStore`
* Authentication remains owned by the existing backend authentication/session pipeline
* Authorization headers remain owned by `HttpBackendApiClient`
* Mock runtime remains the default runtime
* Backend runtime must be selected explicitly
* Purchase and Ads repositories remain mock-driven
* Knockout backend integration was not started
* No automatic HTTP retry behavior was introduced
* Competitive and economy mutations still require idempotency protection before retry support
* `JsonReader` continues to represent structural malformed JSON errors as `ApiException`
* DTO-specific consistency validations now use `FormatException`
* `BackendLeagueRepository` maps both structural and DTO-specific malformed payloads into repository-domain failures
* Empty or whitespace-only player IDs are rejected before HTTP calls
* Non-positive division numbers are rejected before HTTP calls
* The backend real API still needs to enforce authentication, authorization, player ownership, snapshot consistency, and server-authoritative validation
* Simulator validation should continue using mock runtime until a real backend API is available

---

### 🧪 Validation

* [x] Backend League repository read paths reviewed
* [x] Backend League query parameters reviewed
* [x] Backend League read mapping reviewed
* [x] Current entry response mapping reviewed
* [x] Division ranking response mapping reviewed
* [x] Player snapshot response mapping reviewed
* [x] League history response mapping reviewed
* [x] League records response mapping reviewed
* [x] League achievements response mapping reviewed
* [x] Weekly runs response mapping reviewed
* [x] Backend mutation disconnection reviewed
* [x] API contract path centralization reviewed
* [x] League current entry endpoint reviewed
* [x] League ranking endpoint reviewed
* [x] League enter mutation naming reviewed
* [x] League DTO parsing reviewed
* [x] League DTO malformed payload behavior reviewed
* [x] League snapshot consistency validation reviewed
* [x] Duplicate rank rejection reviewed
* [x] Current player duplicate rejection reviewed
* [x] Negative competitive value rejection reviewed
* [x] Invalid enum rejection reviewed
* [x] Invalid season identifier rejection reviewed
* [x] Backend repository error mapping reviewed
* [x] API failure mapping reviewed
* [x] Network/server/auth failure mapping reviewed
* [x] Local input validation reviewed
* [x] Invalid input no-request behavior reviewed
* [x] Repository factory backend wiring reviewed
* [x] Shared backend API client reviewed
* [x] Mock runtime preservation reviewed
* [x] Backend runtime opt-in behavior reviewed
* [x] DTO tests passed
* [x] Backend League repository tests passed
* [x] Repository factory tests passed
* [x] Static analysis passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed
* [x] No gameplay behavior changed
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands:

```bash
dart format \
  lib/core/backend/api_contract.dart \
  lib/core/backend/json_reader.dart \
  lib/features/league/data/backend/backend_league_repository.dart \
  lib/features/league/data/dto/league_persistence_dtos.dart \
  lib/features/league/data/dto/league_read_dtos.dart \
  test/core/repositories/repository_factory_test.dart \
  test/features/league/data/backend/backend_league_repository_test.dart \
  test/features/league/data/dto/league_persistence_dtos_test.dart \
  test/features/league/data/dto/league_read_dtos_test.dart

flutter analyze
flutter test test/features/league/data/dto
flutter test test/features/league/data/backend/backend_league_repository_test.dart
flutter test test/core/repositories/repository_factory_test.dart
flutter test
git diff --check
````

Recorded automated validation results:

* `dart format` — completed successfully
* League DTO tests — passed
* Backend League repository tests — passed
* Repository factory tests — passed
* `flutter analyze` — no issues found
* Complete Flutter test suite — passed
* `git diff --check` — no whitespace errors
* Session changes remained limited to backend League read integration, League DTO validation, repository wiring tests, and API documentation

Manual iOS Simulator validation:

* Application launched successfully in mock runtime
* Unauthenticated mock startup reached `LoginScreen`
* Registration reached `GameScreen`
* League screen opened successfully
* Mock League state loaded successfully
* League ranking/snapshot UI remained functional
* League history, records, achievements, and weekly runs remained accessible
* Existing League runtime behavior remained unchanged
* No League screen crash was observed
* No gameplay crash was observed
* No unexpected backend network request occurred in mock runtime
* No authentication regression was observed

---

### 📌 Next Session

Session 37 — League Backend Mutation Contract Design + Idempotency Preparation

Planned focus:

* [ ] Review backend League read integration from Session 36
* [ ] Define server-authoritative mutation boundaries for League
* [ ] Define idempotency strategy for competitive League mutations
* [ ] Define idempotency key format and ownership
* [ ] Define League entry backend request/response contract
* [ ] Define League run submission backend request/response contract
* [ ] Define League settlement backend authority requirements
* [ ] Define GP deduction ownership for League entry
* [ ] Define duplicate League entry handling
* [ ] Define duplicate run submission handling
* [ ] Define invalid reserved-slot handling
* [ ] Define stale player-profile handling
* [ ] Define backend validation requirements for submitted League runs
* [ ] Define anti-cheat validation payload requirements
* [ ] Define retry-safe mutation behavior
* [ ] Define mutation error taxonomy
* [ ] Update backend API documentation
* [ ] Update persistence documentation if needed
* [ ] Do not implement League mutations yet unless all contracts are explicit
* [ ] Preserve mock runtime as the default runtime
* [ ] Preserve all gameplay and Knockout behavior

Session boundary:

* Prefer contract/design and test scaffolding before mutation implementation
* Do not combine League entry, League run submission, and settlement implementation unless the design is already complete and narrow
* Do not add automatic retries before idempotency support exists
* Do not move settlement authority to the client
* Do not change League scoring, ranking, promotion, or relegation rules
* Do not begin Knockout backend integration
* Preserve backend read-only League operations from Session 36
* Preserve mock repositories as the default runtime
* Very important: Keep the session narrowly scoped
* Move actual mutation implementation into later sessions if design work is non-trivial

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ⏳ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation

---

### 🧭 Current State

Current session: Session 37 — League Backend Mutation Contract Design + Idempotency Preparation

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Separate backend reads from competitive mutations
* Define idempotency before implementing competitive writes
* Keep settlement server-authoritative
* Preserve mock repositories as the default runtime
* Keep competitive state server-authoritative
* Validate DTO mapping and error handling alongside each endpoint
* Avoid broad refactoring during backend feature integration
* Preserve existing gameplay and Knockout behavior
* Include Simulator validation when backend runtime becomes available

---

## 🔄 Session Update

### Session: Session 37 — League Backend Mutation Contract Design + Idempotency Preparation

### Status:

✅ Completed

---

### 🎯 Objective

Design and harden the backend mutation contracts required for future League entry and League run submission while preserving the mock-driven default runtime, existing League read integration, gameplay behavior, Knockout behavior, and server-authoritative competitive model.

The session focused on idempotency, mutation DTOs, authoritative ownership boundaries, validation rules, error semantics, persistence expectations, and retry-safe contract preparation.

No real League mutation HTTP calls were activated during this session.

---

### 📦 Deliverables

* [x] Existing League backend read integration reviewed
* [x] League backend mutation boundaries defined
* [x] Generic idempotency contract introduced
* [x] `Idempotency-Key` HTTP header centralized in `ApiContract`
* [x] `IdempotencyKey` value object implemented
* [x] Idempotency-key normalization implemented
* [x] Idempotency-key maximum length defined
* [x] Blank idempotency keys rejected
* [x] Invalid idempotency-key characters rejected
* [x] Safe idempotency-key header serialization implemented
* [x] Idempotency-key value redacted from `toString()`
* [x] League entry mutation endpoint centralized
* [x] League run submission mutation endpoint centralized
* [x] `POST /api/v1/league/enter` contract prepared
* [x] `POST /api/v1/runs/league` contract prepared
* [x] League mutation status model implemented
* [x] `accepted` mutation state implemented
* [x] `rejected` mutation state implemented
* [x] `idempotentReplay` mutation state implemented
* [x] League entry rejection taxonomy implemented
* [x] League run submission rejection taxonomy implemented
* [x] Empty League entry request DTO implemented
* [x] League entry request body restricted to exactly `{}`
* [x] Client player identity excluded from League entry request
* [x] Client GP authority excluded from League entry request
* [x] Client division authority excluded from League entry request
* [x] Client reserved-slot authority excluded from League entry request
* [x] Client season authority excluded from League entry request
* [x] Authoritative League entry response DTO implemented
* [x] Authoritative season response support implemented
* [x] Authoritative division response support implemented
* [x] Authoritative remaining GP response support implemented
* [x] Optional authoritative player-profile projection supported
* [x] Contradictory League entry response states rejected
* [x] League run submission request DTO implemented
* [x] Unique run ID contract implemented
* [x] League season contract implemented
* [x] Run start timestamp contract implemented
* [x] Run completion timestamp contract implemented
* [x] Claimed final PP contract implemented
* [x] Explicit League run mode contract implemented
* [x] Optional anti-cheat validation claim supported
* [x] Player identity excluded from League run submission authority
* [x] Weekly score excluded from client authority
* [x] Ranking excluded from client authority
* [x] GP result excluded from client authority
* [x] Achievement result excluded from client authority
* [x] League run submission response DTO implemented
* [x] Accepted run response state implemented
* [x] Rejected run response state implemented
* [x] Idempotent replay response state implemented
* [x] `newlyPersisted` mutation semantics implemented
* [x] Accepted run persistence consistency validation implemented
* [x] Rejected run persistence consistency validation implemented
* [x] Idempotent replay persistence consistency validation implemented
* [x] Accepted run payload required for accepted/replayed submissions
* [x] Rejected submissions prevented from containing accepted runs
* [x] Rejected submissions require a rejection code
* [x] Negative claimed PP rejected
* [x] Completion-before-start timestamps rejected
* [x] Maximum one-hour run duration enforced at DTO boundary
* [x] Validation claim/run submission consistency enforced
* [x] League-only run validation claim enforced
* [x] Run ID consistency enforced
* [x] Claimed PP consistency enforced
* [x] Run timestamp consistency enforced
* [x] League season identifiers hardened
* [x] Canonical League season format restricted to `YYYY-MM-DD`
* [x] League season identifiers restricted to canonical Monday week starts
* [x] Non-canonical timestamps rejected as season identifiers
* [x] Directly constructed mutation DTOs now validate before serialization
* [x] Outbound DTO validation cannot be bypassed through `toJson()`
* [x] Mutation DTO malformed state handling standardized with `FormatException`
* [x] Backend League mutation methods remain explicitly disconnected
* [x] `enterWeeklyLeague` remains disconnected
* [x] `submitLeagueRun` remains disconnected
* [x] `settleCurrentSeason` remains disconnected
* [x] No `POST` requests introduced in `BackendLeagueRepository`
* [x] Existing League read-only backend operations preserved
* [x] Existing League read error mapping preserved
* [x] Existing local input validation preserved
* [x] Mutation disconnection covered by repository tests
* [x] Idempotency-key tests added
* [x] League mutation DTO tests added
* [x] Direct-construction DTO validation tests added
* [x] Canonical season identifier tests added
* [x] Contradictory mutation-state tests added
* [x] API contract tests updated
* [x] Backend League repository tests updated
* [x] API documentation updated
* [x] Persistence documentation updated
* [x] Anti-cheat documentation updated
* [x] Architecture documentation updated
* [x] Mock runtime remains the default runtime
* [x] Backend runtime remains opt-in only
* [x] No League mutation activated
* [x] No automatic HTTP retry behavior introduced
* [x] No PostgreSQL implementation introduced
* [x] No backend server implementation introduced
* [x] No gameplay behavior changed
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed
* [x] Manual code review completed
* [x] Static analysis passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed

---

### 🛠️ Work Done

* Added `IdempotencyKey` as the application-side mutation idempotency value object

* Added validation for idempotency keys:

  * leading/trailing whitespace normalization
  * blank-key rejection
  * maximum length of 128 characters
  * restricted header-safe character set
  * equality based on normalized value
  * safe redacted diagnostic representation

* Added centralized `Idempotency-Key` header support through `ApiContract`

* Preserved versioned mutation paths:

  * `POST /api/v1/league/enter`
  * `POST /api/v1/runs/league`

* Added League mutation DTO architecture:

  * `LeagueEntryRequestDto`
  * `LeagueEntryResponseDto`
  * `LeagueRunSubmissionRequestDto`
  * `LeagueRunSubmissionResponseDto`

* Added mutation state model:

  * `accepted`
  * `rejected`
  * `idempotentReplay`

* Added League entry rejection codes for:

  * already active entry
  * closed entry window
  * insufficient GP
  * missing reserved slot
  * player outside League
  * settlement in progress
  * stale player state

* Added League run submission rejection codes for:

  * no active entry
  * player outside League
  * season mismatch
  * duplicate submission
  * invalid run
  * validation failure
  * invalid timestamps
  * invalid duration
  * settlement in progress
  * stale player state

* Defined League entry request as an empty authenticated mutation payload

* Explicitly prevented the League entry client from submitting authoritative fields such as:

  * player identity
  * GP balance
  * division
  * reserved-slot state
  * entry activation state
  * League season

* Added authoritative League entry response support for:

  * mutation status
  * authoritative season
  * authoritative League entry
  * authoritative division
  * authoritative remaining GP
  * optional authoritative player profile
  * stable rejection code

* Added League run submission request support for:

  * unique run ID
  * canonical League season ID
  * run start timestamp
  * run completion timestamp
  * claimed final Precision Points
  * explicit League run mode
  * optional anti-cheat validation claim

* Preserved authenticated backend identity as the future player-identity authority

* Prevented client authority over:

  * weekly League score
  * League ranking
  * League records
  * League achievements
  * GP mutation results
  * settlement state

* Added League run response support for:

  * accepted submission
  * rejected submission
  * idempotent replay
  * newly persisted state
  * authoritative accepted run
  * player records projection
  * optional authoritative player profile
  * validation result
  * stable rejection code

* Hardened response consistency:

  * newly accepted mutations must be newly persisted
  * idempotent replay results must not be newly persisted
  * accepted/replayed submissions require an accepted run
  * rejected submissions cannot contain an accepted run
  * rejected submissions require a rejection code
  * accepted responses cannot contain rejected validation results

* Hardened League run request validation:

  * blank run IDs rejected
  * blank season IDs rejected
  * negative PP rejected
  * completion-before-start rejected
  * run duration greater than one hour rejected
  * non-League validation claims rejected
  * mismatching claim run IDs rejected
  * mismatching claim PP rejected
  * mismatching claim timestamps rejected

* Hardened League season identifiers:

  * only canonical `YYYY-MM-DD` values accepted
  * only canonical Monday week starts accepted
  * timestamp-form season IDs rejected
  * non-Monday date values rejected
  * domain `LeagueSeasonId.fromDate(...).value` used as canonical reference

* Hardened DTO outbound serialization:

  * directly constructed DTOs now pass invariant validation before `toJson()`
  * invalid outbound DTOs can no longer bypass the validation applied by `fromJson()`

* Hardened `LeagueEntryRequestDto`:

  * only `{}` is accepted
  * unexpected player-owned or economy fields are rejected

* Preserved `BackendLeagueRepository` mutation methods as disconnected placeholders

* Confirmed:

  * `enterWeeklyLeague` performs no HTTP request
  * `submitLeagueRun` performs no HTTP request
  * `settleCurrentSeason` performs no HTTP request

* Preserved all existing read-only backend League operations from Session 36

* Preserved existing repository-domain error mapping

* Added tests proving mutation methods remain disconnected and issue no GET/POST requests

* Added focused tests covering:

  * idempotency key validation
  * empty League entry request contract
  * unexpected League entry request fields
  * accepted entry responses
  * rejected entry responses
  * idempotent entry replay responses
  * invalid GP
  * invalid enums
  * contradictory entry states
  * canonical League seasons
  * non-canonical League seasons
  * direct DTO construction
  * invalid run IDs
  * negative PP
  * invalid run timestamps
  * invalid run duration
  * invalid run modes
  * mismatching anti-cheat claims
  * accepted run responses
  * rejected run responses
  * idempotent run replay responses
  * contradictory persistence states

* Updated backend architecture documentation

* Updated API mutation contract documentation

* Updated persistence documentation with idempotency and transactional requirements

* Updated anti-cheat documentation with future server-side League run validation boundaries

---

### 📁 Files Changed

Production:

* `lib/core/backend/api_contract.dart`
* `lib/core/backend/idempotency_key.dart`
* `lib/features/league/data/backend/backend_league_repository.dart`
* `lib/features/league/data/dto/league_mutation_dtos.dart`

Tests:

* `test/core/backend/api_contract_test.dart`
* `test/core/backend/idempotency_key_test.dart`
* `test/features/league/data/backend/backend_league_repository_test.dart`
* `test/features/league/data/dto/league_mutation_dtos_test.dart`

Documentation:

* `docs/API_Plan.md`
* `docs/Persistence_Map.md`
* `docs/Anti_Cheat_Plan.md`
* `docs/Architecture.md`

---

### ⚠️ Notes / Decisions

* Session 37 intentionally prepared mutation contracts without activating League mutations
* League entry remains disconnected in backend runtime
* League run submission remains disconnected in backend runtime
* League settlement remains disconnected from the Flutter client
* League settlement must remain server-authoritative
* The existing `LeagueRepository.enterWeeklyLeague(PlayerProfile profile)` contract remains unchanged
* Future backend League entry implementation must not serialize the supplied `PlayerProfile` as authority
* The authenticated server session must determine player identity
* The backend must determine the authoritative player GP balance
* The backend must perform League entry GP deduction atomically
* League entry request body is intentionally empty
* The backend must resolve the current League season
* The backend must validate duplicate entry state
* The backend must validate reserved-slot state
* The backend must determine division placement
* The backend must perform last-division expansion where required
* Client-provided division and GP state are not trusted
* League run submissions remain claims, not authoritative results
* Submitted PP remains a client claim until validated server-side
* Backend run validation must verify League participation
* Backend run validation must verify reserved-slot state
* Backend run validation must verify season state
* Backend run validation must verify timestamps and maximum duration
* Backend run validation must verify duplicate run IDs
* Backend run validation must verify PP and tier progression
* Backend anti-cheat validation remains mandatory before accepting competitive scores
* Weekly score must be recalculated by the backend
* League ranking must be recalculated by the backend
* League records and achievements must be updated by the backend
* GP reward decisions must remain server-authoritative in production
* Idempotency keys belong to a single logical mutation
* A retry of the same logical mutation must reuse the same key
* A different logical mutation must use a different key
* Reusing the same key with a different payload must be treated as a conflict by the backend
* Idempotency keys must not expose request payload details in logs
* Automatic HTTP retries remain intentionally excluded
* Retry behavior must not be enabled until server-side idempotency persistence exists
* Mutation DTOs validate both decoded backend payloads and directly constructed outbound payloads
* League season IDs use the canonical Monday `YYYY-MM-DD` representation
* Mock runtime remains the default application runtime
* Backend runtime remains opt-in
* Existing backend League read operations remain unchanged
* Purchase and Ads repositories remain mock-driven
* Knockout backend integration was not started
* No PostgreSQL implementation was introduced
* No backend application server implementation was introduced
* No gameplay, League scoring, League ranking, promotion/relegation, Knockout, Purchase, or Ads behavior changed
* Simulator validation was not required because no active runtime or UI behavior changed

---

### 🧪 Validation

* [x] Idempotency header centralization reviewed
* [x] Idempotency-key normalization reviewed
* [x] Idempotency-key length validation reviewed
* [x] Idempotency-key character validation reviewed
* [x] Idempotency-key diagnostic redaction reviewed
* [x] League entry endpoint reviewed
* [x] League run submission endpoint reviewed
* [x] League entry empty-request contract reviewed
* [x] Unexpected League entry request-field rejection reviewed
* [x] League entry authoritative response reviewed
* [x] League entry accepted state reviewed
* [x] League entry rejected state reviewed
* [x] League entry idempotent replay state reviewed
* [x] League entry contradictory state rejection reviewed
* [x] League run submission request reviewed
* [x] League run submission response reviewed
* [x] League run ID validation reviewed
* [x] Claimed PP validation reviewed
* [x] Run start/completion ordering reviewed
* [x] Maximum one-hour run duration reviewed
* [x] League run mode validation reviewed
* [x] Anti-cheat claim consistency reviewed
* [x] Accepted run response consistency reviewed
* [x] Rejected run response consistency reviewed
* [x] Idempotent replay response consistency reviewed
* [x] `newlyPersisted` semantics reviewed
* [x] Canonical League season format reviewed
* [x] Monday season-start validation reviewed
* [x] Non-canonical season rejection reviewed
* [x] DTO direct-construction validation reviewed
* [x] DTO outbound `toJson()` validation reviewed
* [x] Backend League mutation disconnection reviewed
* [x] League entry no-request behavior reviewed
* [x] League run submission no-request behavior reviewed
* [x] League settlement no-request behavior reviewed
* [x] Existing League read operations reviewed
* [x] Existing repository error mapping reviewed
* [x] Mock runtime preservation reviewed
* [x] No automatic retry behavior reviewed
* [x] Server-authoritative ownership boundaries reviewed
* [x] Persistence/idempotency documentation reviewed
* [x] Anti-cheat mutation boundary reviewed
* [x] Static analysis passed
* [x] Focused League mutation DTO tests passed
* [x] Backend League repository tests passed
* [x] Core backend tests passed
* [x] Repository factory tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed
* [x] No gameplay behavior changed
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands:

```bash
dart format \
  lib/core/backend/api_contract.dart \
  lib/core/backend/idempotency_key.dart \
  lib/features/league/data/backend/backend_league_repository.dart \
  lib/features/league/data/dto/league_mutation_dtos.dart \
  test/core/backend/api_contract_test.dart \
  test/core/backend/idempotency_key_test.dart \
  test/features/league/data/backend/backend_league_repository_test.dart \
  test/features/league/data/dto/league_mutation_dtos_test.dart

flutter analyze
flutter test test/features/league/data/dto
flutter test test/features/league/data/backend/backend_league_repository_test.dart
flutter test test/core/backend
flutter test test/core/repositories/repository_factory_test.dart
flutter test
git diff --check
```

Recorded automated validation results:

* `dart format` — completed successfully
* Focused League mutation DTO tests — 22 tests passed
* Backend League repository tests — passed
* Core backend tests — passed
* Repository factory tests — passed
* `flutter analyze` — no issues found
* Complete Flutter test suite — 506 tests passed
* `git diff --check` — no whitespace errors
* Session changes remained limited to League mutation contract preparation, idempotency infrastructure, focused repository scaffolding/tests, and backend documentation

Manual validation:

* Critical Session 37 production files manually reviewed
* `idempotency_key.dart` reviewed and approved
* `api_contract.dart` reviewed and approved
* `league_mutation_dtos.dart` reviewed, hardened, retested, and approved
* `backend_league_repository.dart` reviewed and approved
* Mutation disconnection test reviewed and approved
* No Simulator validation required because active runtime and UI behavior did not change

---

### 📌 Next Session

Session 38 — League Backend Entry Mutation Integration

Planned focus:

* [ ] Implement the first real backend League mutation
* [ ] Connect `BackendLeagueRepository.enterWeeklyLeague`
* [ ] Preserve existing `LeagueRepository` contract
* [ ] Do not serialize `PlayerProfile` as mutation authority
* [ ] Send an empty authenticated League entry request body
* [ ] Require an explicit idempotency key for the logical League entry mutation
* [ ] Define client-side idempotency-key ownership/lifecycle
* [ ] Reuse the same idempotency key when retrying the same logical entry mutation
* [ ] Use a different key for a different logical entry attempt
* [ ] Send `Idempotency-Key` through `BackendApiClient`
* [ ] Decode `LeagueEntryResponseDto`
* [ ] Map accepted League entry response into existing domain/runtime state
* [ ] Map idempotent replay response into the same authoritative result
* [ ] Map rejected League entry response into stable domain-facing failures
* [ ] Preserve server authority over GP balance
* [ ] Preserve server authority over current League season
* [ ] Preserve server authority over reserved-slot validation
* [ ] Preserve server authority over division placement
* [ ] Preserve server authority over last-division expansion
* [ ] Preserve atomic GP deduction + League entry semantics
* [ ] Ensure no local GP deduction happens before backend acceptance
* [ ] Ensure rejected entry attempts do not modify local authoritative state
* [ ] Add focused HTTP request tests
* [ ] Add idempotency-header tests
* [ ] Add accepted response tests
* [ ] Add idempotent replay tests
* [ ] Add insufficient-GP rejection tests
* [ ] Add duplicate-entry rejection tests
* [ ] Add settlement-in-progress rejection tests
* [ ] Add stale-state rejection tests
* [ ] Add malformed mutation-response tests
* [ ] Confirm authentication Bearer header remains managed by `HttpBackendApiClient`
* [ ] Preserve League run submission as disconnected
* [ ] Preserve League settlement as disconnected
* [ ] Preserve all existing League reads
* [ ] Preserve mock runtime as the default runtime
* [ ] Preserve gameplay and Knockout behavior

Session boundary:

* Implement League entry only
* Do not implement League run submission in the same session
* Do not implement League settlement
* Do not implement PostgreSQL or backend server code
* Do not introduce automatic HTTP retries
* Do not change League scoring, ranking, promotion, or relegation rules
* Do not redesign the `LeagueRepository` contract unless a confirmed blocker requires it
* Keep player identity authentication-derived
* Keep GP and League placement server-authoritative
* Keep the session narrowly scoped
* Move run-submission integration into Session 39

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ✅ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation
* ⏳ Session 38 — League Backend Entry Mutation Integration

---

### 🧭 Current State

Current session: Session 38 — League Backend Entry Mutation Integration

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Integrate one competitive mutation at a time
* League entry should be integrated before League run submission
* Require explicit idempotency for competitive/economy mutations
* Keep settlement server-authoritative and disconnected from normal client control
* Preserve mock repositories as the default runtime
* Preserve backend read-only League operations
* Keep player identity authentication-derived
* Keep economy and competitive state server-authoritative
* Validate mutation DTO mapping and error handling alongside each endpoint
* Avoid automatic retries until server-side idempotency persistence exists
* Avoid broad refactoring during backend feature integration
* Preserve existing gameplay and Knockout behavior
* Add Simulator/backend-runtime validation only when a real backend endpoint becomes available

---

---

## 🔄 Session Update

### Session: Session 38 — League Backend Entry Mutation Integration

### Status:

✅ Completed

---

### 🎯 Objective

Implement the first real backend League mutation by connecting `BackendLeagueRepository.enterWeeklyLeague` to the prepared `POST /api/v1/league/enter` contract while preserving the mock-driven default runtime, existing League reads, server-authoritative economy/competitive ownership, explicit idempotency semantics, gameplay behavior, Knockout behavior, and disconnected League run submission/settlement paths.

The session focused on activating League entry only, consuming authoritative backend mutation results safely in the client, preventing stale local GP state from overriding backend authority, preserving retry-safe logical mutation identity, and keeping post-mutation refresh failures separate from mutation success.

No backend League run submission, settlement implementation, PostgreSQL implementation, or backend application server implementation was introduced.

---

### 📦 Deliverables

* [x] First real backend League mutation activated
* [x] `BackendLeagueRepository.enterWeeklyLeague` connected
* [x] `POST /api/v1/league/enter` HTTP mutation activated
* [x] League entry request body remains exactly `{}`
* [x] Explicit `IdempotencyKey` required for backend League entry
* [x] Caller-side idempotency ownership preserved
* [x] `Idempotency-Key` sent through `BackendApiClient`
* [x] No idempotency-key generation moved into `HttpBackendApiClient`
* [x] Same unresolved logical entry attempt reuses the same idempotency key
* [x] Successful entry clears the pending idempotency key
* [x] Definitive backend rejection clears the completed logical attempt key
* [x] Ambiguous mutation failure preserves the existing idempotency key
* [x] No automatic retry behavior introduced
* [x] Bearer authentication remains owned by `HttpBackendApiClient`
* [x] Client player identity excluded from League entry request body
* [x] Client GP balance excluded from League entry request body
* [x] Client division excluded from League entry request body
* [x] Client reserved-slot state excluded from League entry request body
* [x] Client League season excluded from League entry request body
* [x] `LeagueEntryResponseDto` decoded by `BackendLeagueRepository`
* [x] `accepted` response mapped into authoritative League state
* [x] `idempotentReplay` response mapped through the same success path
* [x] Rejected League entry responses mapped through existing domain error infrastructure
* [x] `alreadyActive` rejection mapped
* [x] `insufficientGp` rejection mapped
* [x] `entryWindowClosed` rejection mapped
* [x] `noReservedSlot` rejection mapped
* [x] `outsideLeague` rejection mapped
* [x] `settlementInProgress` rejection mapped
* [x] `stalePlayerState` rejection mapped
* [x] Malformed League mutation responses mapped safely
* [x] `LeagueEntryResult` introduced as an authoritative entry result projection
* [x] Authoritative season projection supported
* [x] Authoritative remaining GP projection supported
* [x] Optional authoritative `PlayerProfile` projection supported
* [x] Existing `LeaguePlayerEntry` compatibility preserved
* [x] `ServerAuthoritativeLeagueEntryRepository` capability introduced
* [x] `BackendLeagueRepository` implements server-authoritative League entry capability
* [x] Presentation layer depends on semantic capability instead of concrete backend repository type
* [x] Stale local GP no longer blocks backend-authoritative League entry
* [x] Local 10 GP precheck preserved for mock/local runtime
* [x] Backend entry never calculates `local GP - 10`
* [x] Backend entry uses authoritative `playerProfile` when returned
* [x] Backend entry uses authoritative `remainingGamePoints` when full player profile is absent
* [x] Backend entry never writes the completed mutation back through `AuthRepository.updatePlayerProfile`
* [x] Mock/local entry behavior continues to persist the locally updated profile
* [x] Existing mock 10 GP deduction behavior preserved
* [x] Existing mock League entry rules preserved
* [x] Server-authoritative League state propagated through `onPlayerProfileUpdated`
* [x] Accepted backend entry updates current division from authoritative entry state
* [x] Accepted backend entry updates weekly entry state from authoritative entry state
* [x] Accepted backend entry updates reserved-slot state from authoritative entry state
* [x] Rejected backend entry does not deduct local GP
* [x] Rejected backend entry does not modify local authoritative League state
* [x] Successful mutation and post-success League refresh separated
* [x] Post-success refresh failure no longer reports the entry mutation as failed
* [x] Post-success refresh failure preserves authoritative accepted entry state
* [x] Post-success refresh failure preserves authoritative player-profile projection
* [x] Post-success refresh failure preserves completed idempotency state
* [x] Refresh-specific warning message implemented
* [x] Existing League read operations preserved
* [x] Existing League ranking reads preserved
* [x] Existing League snapshot reads preserved
* [x] Existing League history reads preserved
* [x] Existing League records reads preserved
* [x] Existing League achievements reads preserved
* [x] Existing League weekly-runs reads preserved
* [x] `submitLeagueRun` remains disconnected in backend runtime
* [x] `settleCurrentSeason` remains disconnected in backend runtime
* [x] Mock runtime remains the default runtime
* [x] Backend runtime remains opt-in only
* [x] No PostgreSQL implementation introduced
* [x] No backend application server implementation introduced
* [x] No automatic HTTP retry policy introduced
* [x] No gameplay behavior changed
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed
* [x] Manual code review completed
* [x] Simulator mock-runtime validation completed
* [x] Static analysis passed
* [x] Focused backend League repository tests passed
* [x] Focused League presentation tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed

---

### 🛠️ Work Done

* Activated `BackendLeagueRepository.enterWeeklyLeague`

* Added real League entry HTTP behavior:

  * `POST /api/v1/league/enter`
  * request body exactly `{}`
  * explicit `Idempotency-Key` header
  * authenticated Bearer header remains transport-managed
  * no client-owned player or economy authority sent in the payload

* Required an explicit `IdempotencyKey` for backend League entry

* Rejected backend entry calls without an idempotency key before performing HTTP

* Preserved caller-side mutation identity instead of generating keys inside the HTTP client

* Added authoritative League entry decoding through `LeagueEntryResponseDto`

* Treated both mutation statuses as successful authoritative outcomes:

  * `accepted`
  * `idempotentReplay`

* Preserved `rejected` as the only rejected mutation status

* Added backend League entry rejection mapping for:

  * already-active entry
  * insufficient GP
  * closed entry window
  * missing reserved slot
  * player outside League
  * settlement in progress
  * stale player state

* Routed League entry rejection errors through:

  * `ApiError`
  * `DomainErrorMapper`
  * `RepositoryDomainException`

* Added `LeagueEntryResult` as the compatibility result returned by backend League entry

* Preserved the existing `LeaguePlayerEntry` interface shape while exposing additional authoritative mutation projections:

  * League season
  * remaining GP
  * optional authoritative player profile

* Added `ServerAuthoritativeLeagueEntryRepository` as a small semantic capability marker

* Implemented the capability in `BackendLeagueRepository`

* Updated `LeagueHomeScreen` to distinguish backend-authoritative entry behavior from mock/local entry behavior without importing or type-checking the concrete backend repository

* Preserved local 10 GP precheck for mock/local runtime

* Disabled local GP eligibility precheck for server-authoritative League entry runtime

* Prevented stale local GP values from blocking a valid backend mutation

* Updated accepted backend entry projection logic:

  * use authoritative `PlayerProfile` when returned
  * otherwise use authoritative `remainingGamePoints`
  * use authoritative entry division
  * use authoritative entry active state
  * use authoritative reserved-slot state

* Removed local GP arithmetic from backend-authoritative entry flow

* Confirmed backend entry never uses:

  * `local gamePoints - weeklyEntryCost`
  * client-derived remaining GP
  * client-derived division authority

* Prevented backend League entry success from calling `AuthRepository.updatePlayerProfile`

* Preserved mock/local profile persistence through `AuthRepository.updatePlayerProfile`

* Preserved existing mock 10 GP deduction behavior

* Added logical entry-attempt idempotency lifecycle:

  * key created once per unresolved attempt
  * same key reused on ambiguous retry
  * key cleared after accepted/replayed mutation is safely consumed
  * key cleared after definitive server rejection
  * no automatic retry introduced

* Separated mutation success from post-success League state refresh

* Prevented read failures after accepted entry from showing:

  * `Could not enter weekly league. Please try again.`

* Added refresh-specific post-success message:

  * `Weekly league entry confirmed, but league data could not be refreshed.`

* Preserved accepted entry/profile state when post-success League reads fail

* Prevented post-success refresh failures from reopening or reusing a completed mutation idempotency key

* Preserved all existing backend League read integration

* Preserved `submitLeagueRun` as an explicit disconnected backend mutation placeholder

* Preserved League settlement as an explicit disconnected backend mutation placeholder

* Added focused backend repository coverage for:

  * League entry POST path
  * empty request body
  * idempotency header
  * accepted response
  * idempotent replay response
  * rejected responses
  * malformed mutation responses
  * missing idempotency key
  * disconnected League run submission
  * disconnected settlement

* Added focused League presentation coverage for:

  * stale local GP with backend-authoritative entry
  * authoritative `remainingGamePoints`
  * authoritative `PlayerProfile`
  * absence of backend `updatePlayerProfile`
  * preserved mock GP deduction
  * preserved mock profile persistence
  * failed backend mutation without local GP deduction
  * definitive rejection idempotency completion
  * ambiguous failure idempotency reuse
  * successful mutation idempotency completion
  * post-success refresh failure
  * preservation of authoritative state after refresh failure
  * mock success followed by refresh failure

* Updated backend architecture documentation

* Updated API integration documentation

* Updated persistence ownership documentation

* Updated anti-cheat/server-authority documentation

---

### 📁 Files Changed

Production:

* `lib/features/league/domain/repositories/league_repository.dart`
* `lib/features/league/data/backend/backend_league_repository.dart`
* `lib/features/league/data/mock_league_repository.dart`
* `lib/features/league/presentation/screens/league_home_screen.dart`

Tests:

* `test/features/league/data/backend/backend_league_repository_test.dart`
* `test/core/repositories/repository_factory_test.dart`
* `test/features/league/presentation/screens/league_home_screen_test.dart`
* `test/features/knockout/presentation/screens/knockout_home_screen_test.dart`
* `test/widget_test.dart`

Documentation:

* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Persistence_Map.md`
* `docs/Anti_Cheat_Plan.md`

---

### ⚠️ Notes / Decisions

* Session 38 activates only the League entry backend mutation
* League run submission remains disconnected in backend runtime
* League settlement remains disconnected from normal client control
* League settlement remains server-authoritative
* Mock runtime remains the default application runtime
* Backend runtime remains opt-in only
* `LeagueRepository.enterWeeklyLeague` keeps the existing `PlayerProfile` argument for mock/runtime compatibility
* Backend League entry deliberately does not serialize the supplied `PlayerProfile`
* Authenticated backend session remains the authoritative player-identity source
* Backend remains authoritative for GP eligibility and GP deduction
* Backend remains authoritative for current League season
* Backend remains authoritative for reserved-slot validation
* Backend remains authoritative for division placement
* Backend remains authoritative for last-division expansion
* League entry request body remains intentionally empty
* Client-side local GP is not trusted for backend entry eligibility
* Stale local GP cannot block a server-authoritative entry mutation
* Backend League entry results must not be followed by client-owned full-profile writes
* `AuthRepository.updatePlayerProfile` remains part of the mock/local entry path only
* `remainingGamePoints` is the authoritative GP fallback when the backend response does not include a complete `PlayerProfile`
* `LeagueEntryResult` is currently a transitional compatibility projection built on `LeaguePlayerEntry`
* `ServerAuthoritativeLeagueEntryRepository` is intentionally a marker/capability interface
* Presentation depends on server-authoritative semantics rather than the concrete `BackendLeagueRepository`
* Accepted and idempotent-replay entry responses share the same success mapping
* Backend rejection codes are preserved in `RepositoryDomainException.details`
* Definitive League entry rejection completes the logical mutation attempt
* Ambiguous mutation failure preserves the logical idempotency key for explicit retry
* No automatic retry behavior was added
* Post-success League refresh is a separate read concern
* A failed post-success refresh cannot convert a completed mutation into a failed mutation
* Accepted mutation state is preserved if League ranking/history/records/snapshot refresh fails
* A post-success refresh failure does not reopen the mutation idempotency key
* Existing League read integration remains unchanged
* Existing mock League runtime remains fully functional
* Existing mock entry GP deduction remains local by design
* League run submission remains prepared at DTO/contract level but disconnected at repository runtime
* Server-side anti-cheat validation remains mandatory before future competitive run submission is activated
* No PostgreSQL implementation was introduced
* No backend application server implementation was introduced
* No gameplay, League scoring, League ranking, promotion/relegation, Knockout, Purchase, or Ads behavior changed
* `currentDivision` and `entry.divisionNumber` consistency validation remains a possible future contract-hardening improvement and was not treated as a Session 38 blocker
* Authoritative mutation-profile projection may be generalized in a future session if additional mutations return similar economy/competitive projections

---

### 🧪 Validation

* [x] Backend League entry capability reviewed
* [x] `ServerAuthoritativeLeagueEntryRepository` reviewed
* [x] Backend League repository capability implementation reviewed
* [x] League entry POST request reviewed
* [x] Empty request body reviewed
* [x] Idempotency-key requirement reviewed
* [x] Caller-owned mutation identity reviewed
* [x] Missing-idempotency-key handling reviewed
* [x] Authorization ownership boundary reviewed
* [x] No client player identity in request reviewed
* [x] No client GP authority in request reviewed
* [x] No client division authority in request reviewed
* [x] Accepted response mapping reviewed
* [x] Idempotent replay mapping reviewed
* [x] Rejection mapping reviewed
* [x] Malformed-response handling reviewed
* [x] `LeagueEntryResult` projection reviewed
* [x] Authoritative season projection reviewed
* [x] Authoritative remaining-GP projection reviewed
* [x] Optional authoritative player-profile projection reviewed
* [x] Stale local GP handling reviewed
* [x] Mock local GP precheck preservation reviewed
* [x] Backend local GP deduction prevention reviewed
* [x] Backend full-profile write prevention reviewed
* [x] Mock profile persistence preservation reviewed
* [x] Mock 10 GP deduction preservation reviewed
* [x] Successful mutation idempotency completion reviewed
* [x] Definitive rejection key clearing reviewed
* [x] Ambiguous failure key reuse reviewed
* [x] No automatic retry behavior reviewed
* [x] Post-success refresh separation reviewed
* [x] Refresh-specific warning state reviewed
* [x] Authoritative state preservation after refresh failure reviewed
* [x] Completed idempotency state preservation after refresh failure reviewed
* [x] Existing League read operations reviewed
* [x] League run submission disconnection reviewed
* [x] League settlement disconnection reviewed
* [x] Mock runtime preservation reviewed
* [x] Backend runtime remains opt-in reviewed
* [x] Manual Simulator mock-runtime validation completed
* [x] Static analysis passed
* [x] Focused League presentation tests passed
* [x] Backend League repository tests passed
* [x] Repository factory tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed
* [x] No gameplay behavior changed
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands included:

```bash
dart format \
  lib/features/league/presentation/screens/league_home_screen.dart \
  test/features/league/presentation/screens/league_home_screen_test.dart

flutter analyze
flutter test test/features/league/presentation/screens/league_home_screen_test.dart
flutter test test/features/league/data/backend/backend_league_repository_test.dart
flutter test
git diff --check
```

Recorded automated validation results:

* `dart format` — completed successfully
* Focused League presentation tests — passed
* Backend League repository tests — 28 tests passed
* `flutter analyze` — no issues found
* Complete Flutter test suite — 520 tests passed
* `git diff --check` — no whitespace errors
* Session changes remained limited to League entry mutation integration, authoritative profile/economy projection, idempotency lifecycle, presentation integration, focused tests, and backend documentation

Manual validation:

* Critical Session 38 production files manually reviewed
* `league_repository.dart` reviewed and approved
* `league_mutation_dtos.dart` reviewed and approved
* `mock_league_repository.dart` reviewed and approved
* `backend_league_repository.dart` reviewed and approved
* `league_home_screen.dart` reviewed, corrected, retested, and approved
* Server-authoritative capability marker reviewed and approved
* Stale local GP flow reviewed and approved
* Backend authoritative GP projection reviewed and approved
* Idempotency lifecycle reviewed and approved
* Post-success refresh behavior reviewed and approved
* Simulator validation performed using the mock runtime
* Real backend end-to-end Simulator validation remains deferred until an actual backend application server implements `POST /api/v1/league/enter`

---

### 📌 Next Session

Session 39 — League Backend Run Submission Integration

Planned focus:

* [ ] Activate the second League backend mutation
* [ ] Connect `BackendLeagueRepository.submitLeagueRun`
* [ ] Preserve League entry integration from Session 38
* [ ] Require explicit idempotency for League run submission
* [ ] Define caller-side logical run-submission idempotency lifecycle
* [ ] Reuse the same idempotency key for retries of the same logical run submission
* [ ] Use a new idempotency key for a different run submission
* [ ] Send `POST /api/v1/runs/league`
* [ ] Serialize `LeagueRunSubmissionRequestDto`
* [ ] Preserve authenticated backend identity as player authority
* [ ] Do not send client player identity as authoritative ownership
* [ ] Treat submitted final PP as a claim only
* [ ] Preserve server authority over run acceptance
* [ ] Preserve server authority over duplicate-run detection
* [ ] Preserve server authority over League participation validation
* [ ] Preserve server authority over League season validation
* [ ] Preserve server authority over timestamps/duration validation
* [ ] Preserve server authority over anti-cheat validation
* [ ] Decode `LeagueRunSubmissionResponseDto`
* [ ] Handle `accepted`
* [ ] Handle `idempotentReplay`
* [ ] Handle `rejected`
* [ ] Respect `newlyPersisted` semantics
* [ ] Map authoritative accepted run state
* [ ] Map authoritative player-record projections
* [ ] Consume optional authoritative player-profile/economy projection safely
* [ ] Avoid client-side authoritative weekly-score mutation
* [ ] Avoid client-side authoritative ranking mutation
* [ ] Avoid client-side authoritative records mutation
* [ ] Avoid client-side authoritative GP reward mutation
* [ ] Keep retry behavior explicit and non-automatic
* [ ] Add focused request/header/idempotency tests
* [ ] Add accepted run tests
* [ ] Add idempotent replay tests
* [ ] Add duplicate-submission rejection tests
* [ ] Add invalid-run rejection tests
* [ ] Add validation-failure rejection tests
* [ ] Add season-mismatch rejection tests
* [ ] Add settlement-in-progress rejection tests
* [ ] Add stale-state rejection tests
* [ ] Add malformed-response tests
* [ ] Review whether authoritative mutation profile projection should be generalized beyond `LeagueEntryResult`
* [ ] Review consistency requirements for redundant authoritative response fields
* [ ] Preserve League settlement as disconnected
* [ ] Preserve all existing League reads
* [ ] Preserve mock runtime as default
* [ ] Preserve gameplay and Knockout behavior

Session boundary:

* Implement League run submission only
* Do not implement League settlement
* Do not implement PostgreSQL or backend application server code
* Do not introduce automatic HTTP retries
* Do not redesign League scoring or ranking rules
* Do not move server-authoritative calculations back to the client
* Do not trust client-provided player identity
* Do not treat claimed final PP as authoritative without backend validation
* Do not modify Knockout backend integration
* Preserve League entry behavior from Session 38
* Keep the session narrowly scoped

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ✅ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation
* ✅ Session 38 — League Backend Entry Mutation Integration
* ⏳ Session 39 — League Backend Run Submission Integration

---

### 🧭 Current State

Current session: Session 39 — League Backend Run Submission Integration

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Integrate one competitive mutation at a time
* Preserve Session 38 League entry behavior
* Require explicit idempotency for competitive/economy mutations
* Keep logical mutation identity owned above the HTTP transport layer
* Keep settlement server-authoritative and disconnected from normal client control
* Preserve mock repositories as the default runtime
* Preserve backend League read integration
* Keep player identity authentication-derived
* Keep economy and competitive state server-authoritative
* Treat competitive run values as claims until backend validation completes
* Consume authoritative mutation projections without client-side recalculation
* Avoid automatic retries until server-side idempotency persistence exists
* Avoid broad refactoring during backend feature integration
* Preserve existing gameplay and Knockout behavior
* Add backend-runtime Simulator validation only when a real backend application server endpoint is available

---

## 🔄 Session Update

### Session: Session 39 — League Backend Run Submission Integration

### Status:

✅ Completed

---

### 🎯 Objective

Activate the second real backend League mutation by connecting `BackendLeagueRepository.submitLeagueRun` to the prepared `POST /api/v1/runs/league` contract while preserving Session 38 League entry behavior, existing League reads, the mock-driven default runtime, server-authoritative competitive ownership, explicit caller-owned idempotency, gameplay behavior, Knockout behavior, and disconnected League settlement.

The session focused on submitting finalized League runs as backend validation claims rather than authoritative client state, preserving authenticated backend identity as player authority, enforcing stable logical mutation identity across ambiguous retries, consuming authoritative accepted/replayed results safely, preventing automatic retries, and hardening the GameScreen lifecycle so an unresolved League submission cannot be silently discarded.

No League settlement implementation, PostgreSQL implementation, backend application server implementation, Knockout backend mutation integration, or League scoring/ranking redesign was introduced.

---

### 📦 Deliverables

* [x] Second real backend League mutation activated
* [x] `BackendLeagueRepository.submitLeagueRun` connected
* [x] `POST /api/v1/runs/league` HTTP mutation activated
* [x] `ApiContract.leagueRunSubmission` used as centralized endpoint authority
* [x] Explicit `IdempotencyKey` required for backend League run submission
* [x] Caller-side logical run-submission identity preserved
* [x] `Idempotency-Key` sent through `BackendApiClient`
* [x] No mutation identity generation moved into `HttpBackendApiClient`
* [x] No automatic retry behavior introduced
* [x] Same logical finalized League run reuses the same idempotency key
* [x] Different League runs receive different logical mutation identities
* [x] Stable run ID generated per logical finalized League run
* [x] Stable idempotency key retained across ambiguous failures
* [x] Finalized League submission claim preserved for explicit retry
* [x] Explicit `Retry League submission` flow implemented
* [x] Retry reuses the exact finalized `WeeklyLeagueRun`
* [x] Retry reuses the exact same `IdempotencyKey`
* [x] Retry does not recalculate score
* [x] Retry does not recalculate season
* [x] Retry does not recalculate timestamps
* [x] Retry does not recalculate run level
* [x] Retry does not recalculate Precision Point tier
* [x] Retry does not generate a new run ID
* [x] Concurrent duplicate retry submissions prevented
* [x] Restart blocked while an ambiguous League submission remains unresolved
* [x] Successful/replayed mutation clears pending retry state
* [x] Definitive mutation failure clears pending retry state
* [x] Ambiguous mutation failure preserves pending retry state
* [x] Synchronous repository exceptions normalized through `Future.sync`
* [x] Synchronous and asynchronous submission failures share the same classification path
* [x] Synchronous malformed/validation failures cannot escape GameScreen finalization
* [x] Bearer authentication remains owned by `HttpBackendApiClient`
* [x] Client player identity excluded from League run submission body
* [x] Authenticated backend session remains authoritative for player ownership
* [x] Final PP sent as a claim only
* [x] League run ID sent as a claim identifier
* [x] League season sent as a validation claim
* [x] Run start timestamp sent
* [x] Run completion timestamp sent
* [x] Run level sent through validation claim
* [x] Precision Point tier sent through validation claim
* [x] `runMode: league` sent explicitly
* [x] `RunValidationClaimDto` integrated into League run submission
* [x] Structural consistency between submission request and validation claim enforced
* [x] Client-side validation remains structural only
* [x] Backend remains authoritative for run acceptance
* [x] Backend remains authoritative for accepted final score
* [x] Backend remains authoritative for player identity
* [x] Backend remains authoritative for duplicate-run detection
* [x] Backend remains authoritative for active League entry validation
* [x] Backend remains authoritative for League season validation
* [x] Backend remains authoritative for timestamp/duration validation
* [x] Backend remains authoritative for anti-cheat validation
* [x] Backend remains authoritative for weekly score consequences
* [x] Backend remains authoritative for League ranking consequences
* [x] `LeagueRunSubmissionRequestDto` activated
* [x] `LeagueRunSubmissionResponseDto` activated
* [x] `LeagueRunSubmissionResult` expanded for authoritative mutation projections
* [x] `acceptedRun` projection supported
* [x] Optional authoritative `PlayerProfile` projection supported
* [x] `newlyPersisted` semantics propagated
* [x] `accepted` mutation status handled
* [x] `idempotentReplay` mutation status handled
* [x] `rejected` mutation status handled
* [x] `accepted` requires `newlyPersisted == true`
* [x] `idempotentReplay` requires `newlyPersisted == false`
* [x] Rejected mutation cannot report a newly persisted run
* [x] Rejected mutation cannot contain contradictory accepted-run state
* [x] Accepted mutation cannot contain rejected validation state
* [x] `noActiveEntry` rejection mapped
* [x] `outsideLeague` rejection mapped
* [x] `seasonMismatch` rejection mapped
* [x] `alreadySubmitted` rejection mapped
* [x] `invalidRun` rejection mapped
* [x] `validationFailed` rejection mapped
* [x] `timestampInvalid` rejection mapped
* [x] `durationInvalid` rejection mapped
* [x] `settlementInProgress` rejection mapped
* [x] `stalePlayerState` rejection mapped
* [x] Malformed League run responses mapped safely
* [x] Outbound malformed claims rejected before HTTP
* [x] Missing idempotency key rejected before HTTP
* [x] Network-unavailable failure classified as ambiguous
* [x] Request-timeout failure classified as ambiguous
* [x] Server-error failure classified as ambiguous
* [x] Definitive validation failures do not expose retry
* [x] Definitive business rejections do not expose retry
* [x] Malformed synchronous failures do not expose retry
* [x] `WeeklyLeagueRun` extended with backend claim metadata
* [x] Existing mock/runtime `WeeklyLeagueRun` compatibility preserved
* [x] `WeeklyLeagueRunDto` round-trip preserves backend claim metadata
* [x] Mock League repository compatibility preserved
* [x] Existing League entry integration from Session 38 preserved
* [x] Existing League read operations preserved
* [x] League settlement remains disconnected in backend runtime
* [x] Mock runtime remains the default runtime
* [x] Backend runtime remains opt-in only
* [x] No PostgreSQL implementation introduced
* [x] No backend application server implementation introduced
* [x] No automatic HTTP retry policy introduced
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout backend integration changed
* [x] No gameplay behavior intentionally changed outside League submission lifecycle UX
* [x] No Purchase behavior changed
* [x] No Ads behavior changed
* [x] Manual code review completed
* [x] GameScreen submission lifecycle manually reviewed
* [x] Repository mutation implementation manually reviewed
* [x] DTO mutation contract manually reviewed
* [x] Idempotency lifecycle manually reviewed
* [x] Synchronous-error handling manually reviewed
* [x] Static analysis passed
* [x] Focused backend League repository tests passed
* [x] Focused widget/GameScreen tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed

---

### 🛠️ Work Done

* Activated `BackendLeagueRepository.submitLeagueRun`

* Added real League run HTTP behavior:

  * `POST /api/v1/runs/league`
  * explicit `Idempotency-Key`
  * authenticated Bearer header remains transport-managed
  * client player identity is not serialized as ownership authority

* Required an explicit `IdempotencyKey` for backend League run submission

* Rejected backend run-submission calls without an idempotency key before performing HTTP

* Preserved caller-side logical mutation identity instead of generating mutation identity inside the HTTP transport

* Added `LeagueRunSubmissionRequestDto.fromDomain`

* Added outbound League run claim fields:

  * run ID
  * League season ID
  * run start timestamp
  * run completion timestamp
  * claimed final Precision Points
  * run mode
  * validation claim

* Added `RunValidationClaimDto` projection containing:

  * run ID
  * competitive run type
  * final Precision Points
  * level reached
  * Precision Point tier
  * run start timestamp
  * run end timestamp

* Enforced structural consistency between the outer League submission request and nested validation claim

* Prevented `playerId` from being included in the League run submission request body

* Preserved authenticated backend session as authoritative player identity

* Added client-side structural validation for:

  * missing run ID
  * missing season ID
  * missing start timestamp
  * invalid level
  * invalid Precision Point tier
  * negative claimed final Precision Points
  * completion before start
  * run duration exceeding one hour
  * validation-claim/request mismatch

* Kept structural validation separate from anti-cheat authority

* Added `LeagueRunSubmissionResponseDto`

* Added explicit mutation status handling:

  * `accepted`
  * `idempotentReplay`
  * `rejected`

* Enforced response consistency:

  * accepted response requires authoritative accepted run
  * accepted first persistence requires `newlyPersisted == true`
  * idempotent replay requires `newlyPersisted == false`
  * rejected response cannot contain accepted run
  * rejected response cannot report persistence
  * accepted response cannot contain rejected validation state

* Added server-authoritative accepted-run mapping

* Added authoritative player-record projection support

* Preserved compatibility fallback for mandatory `LeagueRunSubmissionResult.playerRecords`

* Added optional authoritative player-profile projection

* Propagated `newlyPersisted` to repository mutation result

* Added League run rejection mapping for:

  * inactive League entry
  * player outside League
  * season mismatch
  * already-submitted run
  * invalid run
  * generic validation failure
  * invalid timestamp
  * invalid duration
  * settlement in progress
  * stale League/player state

* Routed League run rejection errors through:

  * `ApiError`
  * `DomainErrorMapper`
  * `RepositoryDomainException`

* Extended `WeeklyLeagueRun` with optional claim metadata:

  * `id`
  * `seasonId`
  * `startedAt`
  * `levelReached`
  * `precisionPointTier`

* Preserved mandatory `playerId` for local/mock ownership without treating it as backend authentication authority

* Extended `WeeklyLeagueRunDto` to preserve the new claim metadata

* Preserved backward compatibility for existing mock and historical run DTO shapes

* Integrated League run submission into `GameScreen` finalization

* Added stable logical run ID generation based on:

  * run instance sequence
  * original run start timestamp

* Ensured a different run receives a different mutation identity even under a controlled/fixed test clock

* Added stable pending idempotency-key ownership in `GameScreen`

* Added finalized League submission claim preservation

* Added minimal submission lifecycle states:

  * `idle`
  * `submitting`
  * `ambiguousFailure`
  * `completed`

* Added explicit retry path for ambiguous League run submission failures

* Added player-facing League submission messages

* Added `Retry League submission` action to final-results UI

* Disabled retry action while a retry is already in progress

* Disabled `Restart run` while:

  * League submission is in progress
  * League submission has unresolved ambiguous persistence status

* Prevented unresolved League mutation identity from being silently discarded on restart

* Reused the exact same finalized `WeeklyLeagueRun` object during retry

* Reused the exact same `IdempotencyKey` during retry

* Prevented retry from recalculating:

  * run ID
  * season
  * timestamps
  * final score
  * run level
  * Precision Point tier

* Added ambiguous-failure classification for:

  * `ApiErrorCode.networkUnavailable`
  * `ApiErrorCode.requestTimeout`
  * `ApiErrorCode.serverError`

* Treated non-ambiguous repository failures as definitive mutation completion

* Added `Future<LeagueRunSubmissionResult>.sync(...)` around repository invocation

* Unified synchronous and asynchronous repository failure handling

* Prevented synchronous malformed/validation exceptions from escaping the GameScreen finalization flow

* Ensured definitive synchronous failure:

  * clears pending claim
  * clears pending mutation identity
  * does not expose retry
  * allows new run restart

* Preserved no-automatic-retry policy

* Preserved existing Knockout submission behavior unchanged

* Preserved existing League entry integration unchanged

* Preserved all existing backend League read integration

* Preserved League settlement as an explicit disconnected backend mutation

* Added focused backend repository coverage for:

  * League run POST path
  * idempotency header
  * exact outbound request body
  * absence of player identity authority
  * accepted response
  * idempotent replay response
  * rejection states
  * malformed successful response
  * malformed outbound claim
  * missing idempotency key
  * ambiguous API failure
  * timeout
  * absence of automatic retry
  * disconnected settlement

* Added focused GameScreen/widget coverage for:

  * final League run submission
  * one submission per finalized run
  * network ambiguity
  * timeout ambiguity
  * explicit retry
  * same run ID on retry
  * same season on retry
  * same start timestamp on retry
  * same completion timestamp on retry
  * same score on retry
  * same level on retry
  * same Precision Point tier on retry
  * same idempotency key on retry
  * controlled-clock mutation identity preservation
  * concurrent retry prevention
  * definitive business rejection
  * malformed definitive failure
  * synchronous definitive repository failure
  * restart protection during unresolved mutation
  * new run receives new idempotency identity
  * preserved warmup behavior
  * preserved Knockout submission behavior

* Added deferred code note for League runs crossing a weekly season boundary

* Updated backend architecture documentation

* Updated API integration documentation

* Updated persistence ownership documentation

* Updated anti-cheat/server-authority documentation

---

### 📁 Files Changed

Production:

* `lib/features/game/game_screen.dart`
* `lib/features/league/domain/repositories/league_repository.dart`
* `lib/features/league/domain/models/weekly_league_run.dart`
* `lib/features/league/data/backend/backend_league_repository.dart`
* `lib/features/league/data/mock_league_repository.dart`
* `lib/features/league/data/dto/league_mutation_dtos.dart`
* `lib/features/league/data/dto/weekly_league_run_dto.dart`

Tests:

* `test/features/league/data/backend/backend_league_repository_test.dart`
* `test/features/league/data/dto/weekly_league_run_dto_test.dart`
* `test/widget_test.dart`
* related League/Knockout test fakes updated for the optional idempotency-key repository signature

Documentation:

* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Persistence_Map.md`
* `docs/Anti_Cheat_Plan.md`

---

### ⚠️ Notes / Decisions

* Session 39 activates only the League run-submission backend mutation
* League entry behavior from Session 38 remains preserved
* League settlement remains disconnected from normal client control
* League settlement remains server-authoritative
* Mock runtime remains the default application runtime
* Backend runtime remains opt-in only
* Backend League run submission requires caller-provided idempotency
* `HttpBackendApiClient` remains transport-only and does not invent logical mutation identity
* Authenticated backend session remains the authoritative player-identity source
* `WeeklyLeagueRun.playerId` remains required for mock/local ownership compatibility
* Backend run submission deliberately does not serialize `WeeklyLeagueRun.playerId`
* Client final Precision Points are a claim, not authoritative competitive truth
* Client run timestamps are claims subject to backend validation
* Client run level and Precision Point tier are validation claims
* Backend remains authoritative for duplicate detection
* Backend remains authoritative for active League participation
* Backend remains authoritative for League season eligibility
* Backend remains authoritative for accepted score
* Backend remains authoritative for anti-cheat validation
* Backend remains authoritative for weekly League scoring consequences
* Backend remains authoritative for ranking consequences
* `accepted` and `idempotentReplay` share the logical success path
* `newlyPersisted` differentiates first persistence from idempotent replay
* `alreadySubmitted` remains a prepared definitive rejection distinct from same-key idempotent replay
* No automatic retry behavior was introduced
* Ambiguous mutation failures preserve exact finalized claim and mutation identity
* Retry is explicit and player-controlled
* Retry reuses the exact finalized claim instead of rebuilding it from mutable gameplay state
* Retry uses the same idempotency key as the original logical mutation
* New gameplay run receives a new logical mutation identity
* An unresolved ambiguous League submission blocks starting another run
* Concurrent retry submission is guarded both by state and disabled UI
* Synchronous repository errors are normalized through `Future.sync`
* Synchronous and asynchronous errors share the same error-classification lifecycle
* Definitive malformed/validation/auth-style failures do not expose ambiguous retry
* Network unavailable, timeout, and server-error outcomes are currently treated as ambiguous
* `LeagueRunSubmissionResult.playerRecords` remains mandatory for compatibility
* Backend response may omit `playerRecords`; repository currently supplies an empty compatibility projection when necessary
* This fallback is acceptable for the current repository contract but may be revisited if authoritative backend mutation projections are generalized
* `WeeklyLeagueRun` claim metadata remains optional to preserve existing mock/local compatibility
* Backend submission requires the required claim fields even though the shared domain model remains more flexible
* League run season is currently derived from `runEndedAt`
* League season ownership for runs crossing the weekly boundary is explicitly deferred for future protocol/rule review
* A future server-authoritative design may prefer season ownership established by backend context rather than inferred only from client timestamps
* Existing League reads remain unchanged
* Existing League entry mutation remains unchanged
* Existing mock League runtime remains fully functional
* Existing Knockout runtime remains unchanged
* No PostgreSQL implementation was introduced
* No backend application server implementation was introduced
* No League scoring, ranking, promotion/relegation, Purchase, Ads, or general gameplay redesign was introduced
* Real backend end-to-end run-submission validation remains deferred until a backend application server implements `POST /api/v1/runs/league`

---

### 🧪 Validation

* [x] Backend League run-submission implementation reviewed
* [x] `LeagueRunSubmissionRequestDto` reviewed
* [x] `LeagueRunSubmissionResponseDto` reviewed
* [x] `LeagueRunSubmissionResult` reviewed
* [x] `WeeklyLeagueRun` claim metadata reviewed
* [x] `WeeklyLeagueRunDto` claim metadata reviewed
* [x] League repository signature reviewed
* [x] Explicit idempotency requirement reviewed
* [x] Caller-owned mutation identity reviewed
* [x] Missing-idempotency-key handling reviewed
* [x] Authorization ownership boundary reviewed
* [x] Absence of client player authority in request reviewed
* [x] Outbound claim structure reviewed
* [x] Run-validation claim consistency reviewed
* [x] Accepted response mapping reviewed
* [x] Idempotent replay mapping reviewed
* [x] `newlyPersisted` semantics reviewed
* [x] Rejection mapping reviewed
* [x] Malformed-response handling reviewed
* [x] Outbound malformed-claim handling reviewed
* [x] Server-authoritative accepted-run projection reviewed
* [x] GameScreen finalized claim ownership reviewed
* [x] Stable run ID lifecycle reviewed
* [x] Stable idempotency-key lifecycle reviewed
* [x] Ambiguous failure preservation reviewed
* [x] Explicit retry path reviewed
* [x] Same finalized run reuse reviewed
* [x] Same idempotency-key reuse reviewed
* [x] No claim recalculation on retry reviewed
* [x] Concurrent retry guard reviewed
* [x] Restart protection during ambiguous submission reviewed
* [x] Successful mutation completion reviewed
* [x] Idempotent replay completion reviewed
* [x] Definitive rejection completion reviewed
* [x] Malformed definitive failure reviewed
* [x] Synchronous repository failure handling reviewed
* [x] `Future.sync` normalization reviewed
* [x] No automatic retry behavior reviewed
* [x] New-run/new-key lifecycle reviewed
* [x] League settlement disconnection reviewed
* [x] Existing League entry behavior preservation reviewed
* [x] Existing League reads preservation reviewed
* [x] Mock runtime preservation reviewed
* [x] Knockout runtime preservation reviewed
* [x] Static analysis passed
* [x] Backend League repository tests passed
* [x] Widget/GameScreen tests passed
* [x] Complete Flutter test suite passed
* [x] Whitespace validation passed
* [x] No League scoring rules changed
* [x] No League ranking rules changed
* [x] No League promotion/relegation rules changed
* [x] No Knockout behavior changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands included:

```bash
dart format \
  lib/features/game/game_screen.dart \
  test/widget_test.dart

flutter analyze

flutter test \
  test/features/league/data/backend/backend_league_repository_test.dart

flutter test test/widget_test.dart

flutter test --reporter compact

git diff --check
```

Recorded automated validation results:

* `dart format` — completed successfully
* `flutter analyze` — no issues found
* Backend League repository tests — 36 tests passed
* Widget/GameScreen tests — 32 tests passed
* Complete Flutter test suite — 539 tests passed
* `git diff --check` — no whitespace errors
* No automatic retry behavior introduced
* Session changes remained limited to League run mutation integration, claim/idempotency lifecycle, retry/error handling, focused tests, and backend documentation

Manual validation:

* `backend_league_repository.dart` manually reviewed and approved
* `league_mutation_dtos.dart` manually reviewed and approved
* `league_repository.dart` manually reviewed and approved
* `weekly_league_run.dart` manually reviewed and approved
* `weekly_league_run_dto.dart` manually reviewed and approved
* Initial `game_screen.dart` implementation manually reviewed
* Missing explicit retry lifecycle identified during review
* GameScreen retry lifecycle corrected and re-reviewed
* Exact finalized claim preservation manually verified
* Same-key retry lifecycle manually verified
* Restart protection manually verified
* Synchronous-exception handling issue identified during second review
* `Future.sync` hardening correction applied
* Final `game_screen.dart` manually reviewed and approved
* `widget_test.dart` manually reviewed
* True synchronous repository `throw` test verified
* Network retry same-key test verified
* Timeout no-automatic-retry test verified
* Concurrent retry protection test verified
* Definitive rejection test verified
* Unresolved mutation restart protection test verified
* New-run/new-key test verified
* Real backend end-to-end Simulator validation remains deferred until an actual backend server implements `POST /api/v1/runs/league`

---

### 📌 Next Session

Session 40 — Knockout Backend Mutation Integration Preparation

Planned focus:

* [ ] Review current Knockout repository mutation surface
* [ ] Review prepared Knockout API contracts and DTO coverage
* [ ] Identify the safest first Knockout backend mutation to activate
* [ ] Preserve League backend integration from Sessions 36–39
* [ ] Preserve authentication/session architecture
* [ ] Preserve caller-owned idempotency model
* [ ] Reuse Session 39 lessons for competitive mutation identity
* [ ] Keep authenticated backend identity authoritative
* [ ] Keep Knockout competitive state server-authoritative
* [ ] Treat client tournament-run values as validation claims
* [ ] Review Knockout registration mutation readiness
* [ ] Review Knockout run-submission mutation readiness
* [ ] Review tournament/duel identifiers required by backend submissions
* [ ] Review round-number ownership
* [ ] Review tournament-state ownership
* [ ] Review active-duel validation requirements
* [ ] Review replay/idempotency semantics for Knockout mutations
* [ ] Review rejection-code requirements
* [ ] Review authoritative mutation response projections
* [ ] Review whether Knockout submission should reuse the finalized-claim retry pattern introduced in Session 39
* [ ] Review ambiguous-failure handling requirements
* [ ] Review retry UX requirements
* [ ] Review synchronous/asynchronous error normalization requirements
* [ ] Preserve League settlement as disconnected
* [ ] Preserve Knockout settlement as server-authoritative
* [ ] Do not implement backend tournament settlement from the mobile client
* [ ] Preserve mock runtime as default
* [ ] Preserve existing gameplay behavior
* [ ] Preserve League behavior
* [ ] Add focused preparation/contract tests where required
* [ ] Update backend architecture documentation if contracts require clarification

Session boundary:

* Prepare the next Knockout backend mutation integration cleanly
* Do not implement League settlement
* Do not implement Knockout settlement from the client
* Do not implement PostgreSQL or backend application server code
* Do not introduce automatic HTTP retries
* Do not redesign Knockout tournament rules
* Do not redesign League rules
* Do not move competitive authority back to the client
* Do not trust client-provided player identity
* Keep mutation identity above the HTTP transport layer
* Preserve Sessions 36–39 backend League behavior
* Keep the session narrowly scoped

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ✅ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation
* ✅ Session 38 — League Backend Entry Mutation Integration
* ✅ Session 39 — League Backend Run Submission Integration
* ⏳ Session 40 — Knockout Backend Mutation Integration Preparation

---

### 🧭 Current State

Current session: Session 40 — Knockout Backend Mutation Integration Preparation

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Integrate one competitive mutation at a time
* Preserve Sessions 36–39 League backend behavior
* Require explicit idempotency for competitive/economy mutations
* Keep logical mutation identity owned above the HTTP transport layer
* Reuse finalized immutable mutation claims for explicit retries
* Preserve mutation identity across ambiguous persistence outcomes
* Do not automatically retry competitive mutations
* Normalize synchronous and asynchronous repository failures consistently
* Keep settlement server-authoritative and disconnected from normal client control
* Preserve mock repositories as the default runtime
* Preserve backend League read integration
* Keep player identity authentication-derived
* Keep economy and competitive state server-authoritative
* Treat competitive run values as claims until backend validation completes
* Consume authoritative mutation projections without client-side recalculation
* Preserve explicit distinction between definitive rejection and ambiguous transport/service failure
* Avoid broad refactoring during backend feature integration
* Preserve existing gameplay behavior
* Preserve existing League behavior
* Preserve existing Knockout rules
* Review weekly-season ownership for runs crossing season boundaries in a future dedicated protocol-hardening session
* Add backend-runtime Simulator validation only when the relevant real backend application server endpoint exists

---

## 🔄 Session Update

### Session: Session 40 — Knockout Backend Mutation Integration Preparation

### Status:

✅ Completed

---

### 🎯 Objective

Prepare the Knockout backend mutation boundary for future activation while preserving all existing gameplay, League backend integration from Sessions 36–39, authentication/session architecture, mock-default runtime behavior, caller-owned idempotency, server-authoritative competitive ownership, and disconnected Knockout settlement/lifecycle mutations.

The session focused on reviewing the existing Knockout mutation surface, selecting the safest first mutation to activate, preparing registration and run-submission mutation contracts and DTOs, introducing optional caller-owned `IdempotencyKey` support at the repository boundary, defining accepted/rejected/idempotent-replay semantics, preserving the mock repository behavior unchanged, and explicitly keeping tournament lifecycle/settlement operations disconnected from ordinary Flutter backend runtime.

Knockout tournament registration was selected as the safest first backend mutation for the next session because it can use an authenticated empty-object request while the backend remains authoritative for player identity, tournament selection, registration-window validation, duplicate detection, 25 GP deduction, idempotency, and resulting tournament entry state.

No Knockout backend mutation was activated in this session. No PostgreSQL implementation, backend application server implementation, Knockout run-submission integration, tournament settlement integration, bracket progression integration, gameplay change, League behavior change, Purchase behavior change, or Ads behavior change was introduced.

---

### 📦 Deliverables

* [x] Knockout mutation surface reviewed
* [x] Knockout mutation categories explicitly classified
* [x] Player-initiated Knockout registration mutation identified
* [x] Competitive Knockout run-submission mutation identified
* [x] Server/internal Knockout lifecycle mutations identified
* [x] Knockout registration selected as safest first backend mutation
* [x] Knockout backend mutations remain disconnected
* [x] `BackendKnockoutRepository.registerPlayer` remains explicitly disconnected
* [x] `BackendKnockoutRepository.submitKnockoutRun` remains explicitly disconnected
* [x] `closeRegistration` remains explicitly disconnected in backend runtime
* [x] `startTournament` remains explicitly disconnected in backend runtime
* [x] `settleCurrentRound` remains explicitly disconnected in backend runtime
* [x] `ApiContract.knockoutRegistration` used as centralized registration path authority
* [x] `ApiContract.knockoutRunSubmission` used as centralized run-submission path authority
* [x] Knockout repository contract prepared for optional caller-owned idempotency
* [x] `IdempotencyKey?` added to Knockout registration repository signature
* [x] `IdempotencyKey?` added to Knockout run-submission repository signature
* [x] Existing mock repository compatibility preserved
* [x] Existing mock registration behavior preserved
* [x] Existing mock run-submission behavior preserved
* [x] Existing mock tournament lifecycle behavior preserved
* [x] No HTTP mutation identity generation introduced
* [x] No automatic retry behavior introduced
* [x] Registration request contract defined as authenticated empty-object body
* [x] Client player identity excluded from future registration request authority
* [x] Client GP balance excluded from future registration request authority
* [x] Client registration eligibility excluded from future registration request authority
* [x] Client tournament lifecycle excluded from future registration request authority
* [x] Client entry-cost authority excluded from future registration request authority
* [x] Backend remains authoritative for current tournament selection
* [x] Backend remains authoritative for player identity
* [x] Backend remains authoritative for registration window
* [x] Backend remains authoritative for duplicate registration detection
* [x] Backend remains authoritative for 25 GP deduction
* [x] Backend remains authoritative for resulting tournament entry state
* [x] Knockout registration mutation status contract prepared
* [x] `accepted` registration status prepared
* [x] `rejected` registration status prepared
* [x] `idempotentReplay` registration status prepared
* [x] Registration `newlyPersisted` semantics prepared
* [x] Accepted registration response consistency enforced
* [x] Idempotent replay registration consistency enforced
* [x] Rejected registration response consistency enforced
* [x] Accepted registration requires authoritative entry state
* [x] Registration tournament/entry consistency validated
* [x] Authoritative remaining GP projection prepared
* [x] Optional authoritative `PlayerProfile` projection prepared
* [x] Player-profile GP consistency with remaining GP enforced
* [x] Registration rejection-code contract prepared
* [x] Knockout run-submission request DTO prepared
* [x] Knockout run submission defined as a validation claim
* [x] Client player identity excluded from future Knockout run authority
* [x] Run ID prepared as logical run identifier
* [x] Tournament ID prepared as validation context
* [x] Round number prepared as validation context
* [x] Match ID prepared as validation context
* [x] Run start timestamp prepared
* [x] Run completion timestamp prepared
* [x] Claimed final Precision Points prepared
* [x] `runMode: knockout` prepared explicitly
* [x] Optional `RunValidationClaimDto` prepared
* [x] Outer Knockout run request / validation-claim consistency enforced
* [x] Client-side Knockout run validation remains structural only
* [x] Backend remains authoritative for active tournament validation
* [x] Backend remains authoritative for active round validation
* [x] Backend remains authoritative for active duel validation
* [x] Backend remains authoritative for match association
* [x] Backend remains authoritative for accepted score
* [x] Backend remains authoritative for duplicate logical run detection
* [x] Backend remains authoritative for duel aggregation
* [x] Backend remains authoritative for advancement
* [x] Knockout run response mutation status contract prepared
* [x] `accepted` Knockout run status prepared
* [x] `rejected` Knockout run status prepared
* [x] `idempotentReplay` Knockout run status prepared
* [x] Knockout run `newlyPersisted` semantics prepared
* [x] Accepted Knockout run requires authoritative accepted-run projection
* [x] Accepted Knockout run cannot contain rejected validation state
* [x] Rejected Knockout run cannot contain accepted validation state
* [x] Accepted validation score must match authoritative accepted-run score when both are supplied
* [x] Rejected Knockout run cannot report newly persisted state
* [x] Contradictory mutation response states rejected
* [x] Knockout registration request rejects client-supplied identity/state fields
* [x] Knockout run request validates required identifiers
* [x] Knockout run request validates timestamp ordering
* [x] Knockout run request rejects durations over one hour
* [x] Knockout run request rejects negative claimed PP
* [x] Validation-claim run type consistency enforced
* [x] Validation-claim score consistency enforced
* [x] Validation-claim timestamp consistency enforced
* [x] Registration rejection-code enum prepared
* [x] Knockout run rejection-code enum prepared
* [x] Existing League idempotency precedent reviewed
* [x] Existing `IdempotencyKey` abstraction reviewed
* [x] Existing League backend mutation pattern reviewed
* [x] Knockout preparation confirmed consistent with League Sessions 37–39
* [x] Caller-owned idempotency model preserved
* [x] HTTP transport remains free of mutation-identity generation
* [x] Server settlement authority preserved
* [x] Bracket advancement remains server/internal
* [x] Repechage remains server/internal
* [x] Tournament completion remains server/internal
* [x] Champion persistence remains server/internal
* [x] Knockout records updates remain server/internal
* [x] Hall of Fame writes remain server/internal
* [x] Mock runtime remains the default runtime
* [x] Backend runtime remains opt-in only
* [x] Existing League backend reads preserved
* [x] Existing League entry mutation preserved
* [x] Existing League run-submission mutation preserved
* [x] League settlement remains disconnected
* [x] Existing authentication/session architecture preserved
* [x] Existing gameplay behavior preserved
* [x] Existing Knockout rules preserved
* [x] Existing Purchase behavior preserved
* [x] Existing Ads behavior preserved
* [x] No PostgreSQL implementation introduced
* [x] No backend application server implementation introduced
* [x] No automatic HTTP retry policy introduced
* [x] Manual repository-contract review completed
* [x] Manual backend Knockout repository review completed
* [x] Manual mock Knockout repository review completed
* [x] Manual mutation DTO review completed
* [x] Manual mutation DTO test review completed
* [x] Manual backend repository test review completed
* [x] Manual League precedent review completed
* [x] Manual idempotency abstraction review completed
* [x] API documentation reviewed
* [x] Architecture documentation reviewed
* [x] Anti-cheat documentation reviewed
* [x] Persistence documentation reviewed
* [x] Static analysis passed
* [x] Focused Knockout DTO tests passed
* [x] Focused Backend Knockout repository tests passed
* [x] League backend regression tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed

---

### 🛠️ Work Done

* Reviewed the complete Knockout repository mutation surface

* Classified Knockout mutations into three ownership groups:

  * player-initiated:

    * monthly tournament registration

  * competitive:

    * Knockout duel run submission

  * server/internal only:

    * registration close
    * tournament start
    * round settlement
    * bracket advancement
    * repechage
    * tournament completion
    * champion persistence
    * records updates
    * Hall of Fame updates

* Selected Knockout tournament registration as the safest first backend mutation for future activation

* Defined the future Knockout registration HTTP boundary around:

  * `POST /api/v1/knockout/register`
  * authenticated request
  * explicit caller-owned `Idempotency-Key`
  * empty JSON body

* Defined registration backend authority over:

  * authenticated player identity
  * current monthly tournament selection
  * registration-window validation
  * tournament lifecycle validation
  * duplicate-registration detection
  * GP availability
  * 25 GP entry-cost deduction
  * authoritative tournament entry result
  * optional authoritative player profile projection

* Explicitly prevented future registration payloads from treating as authority:

  * player ID
  * GP balance
  * tournament state
  * registration eligibility
  * entry cost

* Added optional `IdempotencyKey` support to:

  * `KnockoutRepository.registerPlayer`
  * `KnockoutRepository.submitKnockoutRun`

* Preserved optional repository-level idempotency signatures so mock behavior and existing callers remain compatible

* Kept backend enforcement deferred until each mutation is activated

* Preserved the existing `MockKnockoutRepository` implementation behavior

* Confirmed the mock repository deliberately ignores HTTP idempotency semantics while preserving logical duplicate-run protection through run IDs

* Preserved mock registration logic for:

  * tournament identity
  * registration window
  * duplicate registration
  * GP eligibility
  * entry creation
  * tournament entry projection

* Preserved mock run-submission logic for:

  * active round
  * active match
  * round association
  * player participation
  * duplicate run ID
  * duel score recalculation

* Preserved all existing mock settlement, bracket, repechage, history, records, and Hall of Fame behavior

* Added centralized Knockout backend path references:

  * tournament path
  * registration path
  * run-submission path
  * status path
  * active-duel path
  * history path
  * records path
  * Hall of Fame path

* Kept `BackendKnockoutRepository.registerPlayer` explicitly disconnected

* Kept `BackendKnockoutRepository.submitKnockoutRun` explicitly disconnected

* Kept backend lifecycle mutations explicitly disconnected:

  * `closeRegistration`
  * `startTournament`
  * `settleCurrentRound`

* Added `KnockoutRegistrationRequestDto`

* Defined Knockout registration request serialization as an empty object

* Added strict rejection of client-supplied registration authority fields

* Added `KnockoutRegistrationResponseDto`

* Added Knockout registration mutation states:

  * `accepted`
  * `rejected`
  * `idempotentReplay`

* Added registration `newlyPersisted` consistency validation

* Added registration response validation for:

  * accepted authoritative tournament
  * accepted authoritative player entry
  * tournament/entry consistency
  * remaining GP
  * optional player profile
  * profile GP / remaining GP consistency
  * rejection code presence
  * contradictory accepted/rejected state

* Added Knockout registration rejection-code preparation

* Added Knockout run-submission request DTO

* Added structural Knockout run claim fields:

  * run ID
  * tournament ID
  * round number
  * match ID
  * run start timestamp
  * run completion timestamp
  * claimed final Precision Points
  * `runMode: knockout`
  * optional validation claim

* Added structural validation for:

  * blank run ID
  * blank tournament ID
  * invalid round number
  * blank match ID
  * completion timestamp before start timestamp
  * run duration exceeding one hour
  * negative Precision Points
  * validation-claim run type mismatch
  * validation-claim score mismatch
  * validation-claim timestamp mismatch

* Preserved Knockout run submission as a claim rather than trusted competitive state

* Added Knockout run-submission response DTO

* Added Knockout run mutation states:

  * `accepted`
  * `rejected`
  * `idempotentReplay`

* Added run-response consistency validation for:

  * accepted-run requirement
  * accepted/replay `newlyPersisted` rules
  * rejected persistence contradictions
  * rejected accepted-run contradictions
  * accepted validation consistency
  * rejected validation consistency
  * accepted-run score / server validation score consistency

* Added registration DTO test coverage for:

  * empty request body
  * rejection of client-supplied player ID
  * accepted response
  * idempotent replay response
  * rejected response
  * contradictory response state
  * GP/profile mismatch

* Added run-submission DTO test coverage for:

  * serialization without player identity authority
  * round-trip with validation claim
  * blank run ID
  * excessive run duration
  * validation-claim run-type mismatch
  * accepted response
  * idempotent replay response
  * contradictory accepted/rejected payloads
  * accepted response with mismatched validation score
  * rejected response with accepted validation result

* Added backend Knockout repository preparation tests for:

  * centralized API paths
  * registration remaining explicitly disconnected
  * run submission remaining explicitly disconnected
  * server-only lifecycle mutations remaining disconnected
  * no HTTP request being performed by disconnected mutations

* Reviewed `LeagueRepository` as the mutation-contract precedent

* Confirmed League repository pattern:

  * optional `IdempotencyKey` at shared repository boundary
  * caller-owned mutation identity
  * settlement still exposed by domain contract but disconnected in backend implementation

* Reviewed `BackendLeagueRepository` as the activated backend mutation precedent

* Confirmed the future Knockout activation pattern should:

  * require non-null idempotency key inside backend repository
  * reject missing key before HTTP
  * send `Idempotency-Key` through `BackendApiClient`
  * use an empty registration body
  * not serialize player identity as authority
  * consume authoritative server response
  * map transport/API errors to repository-domain errors
  * keep settlement disconnected

* Reviewed shared `IdempotencyKey`

* Confirmed shared idempotency abstraction already provides:

  * whitespace normalization
  * blank-key rejection
  * 128-character maximum
  * safe header-friendly character set
  * centralized `Idempotency-Key` header mapping
  * value equality
  * redacted string representation

* Confirmed no Knockout-specific idempotency abstraction is required

* Updated Knockout API documentation

* Documented caller-owned idempotency for registration and run submission

* Documented empty-body tournament registration

* Documented server ownership of identity, tournament lifecycle, GP, and entry state

* Documented Knockout run submission as a validation claim

* Documented server/internal-only settlement and tournament progression

* Corrected the API documentation distinction between logical `runId` and HTTP `Idempotency-Key`

* Normalized the League run endpoint path to `/api/v1/runs/league`

* Updated backend architecture documentation

* Documented the Session 40 Knockout mutation boundary

* Corrected outdated backend-integration wording from earlier preparation sessions

* Updated anti-cheat documentation

* Documented Knockout registration and run-validation authority boundaries

* Confirmed tournament settlement/progression cannot be driven by ordinary client mutation payloads

* Updated persistence documentation

* Documented future atomic Knockout registration transaction

* Documented future atomic Knockout run-submission transaction

* Documented suggested unique registration/run/idempotency constraints

* Preserved server/internal-only settlement persistence ownership

* Corrected outdated authentication persistence documentation from earlier preparation sessions

* Clarified historical Session 27 wiring state versus current backend integration state

---

### 📁 Files Changed

Production:

* `lib/features/knockout/domain/repositories/knockout_repository.dart`
* `lib/features/knockout/data/backend/backend_knockout_repository.dart`
* `lib/features/knockout/data/mock/mock_knockout_repository.dart`
* `lib/features/knockout/data/dto/knockout_mutation_dtos.dart`

Tests:

* `test/features/knockout/data/dto/knockout_mutation_dtos_test.dart`
* `test/features/knockout/data/backend/backend_knockout_repository_test.dart`

Documentation:

* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Anti_Cheat_Plan.md`
* `docs/Persistence_Map.md`

Reference files manually reviewed without Session 40 production changes:

* `lib/features/league/domain/repositories/league_repository.dart`
* `lib/features/league/data/backend/backend_league_repository.dart`
* `lib/core/backend/idempotency_key.dart`

---

### ⚠️ Notes / Decisions

* Session 40 is preparation only; no real Knockout backend mutation is activated
* Knockout tournament registration is selected as the first mutation for Session 41
* Knockout registration is safer to activate before run submission because it uses an authenticated empty request body
* Backend must derive player identity from authentication
* Backend must resolve the current tournament rather than trusting the client to select one
* Backend must own registration-window validation
* Backend must own tournament lifecycle validation
* Backend must own duplicate-registration detection
* Backend must own 25 GP deduction
* Backend must return authoritative tournament/entry state
* Client must not submit player ID as mutation authority
* Client must not submit GP balance as mutation authority
* Client must not submit tournament lifecycle state as authority
* Client must not submit registration eligibility as authority
* Client must not submit entry cost as authority
* Knockout registration requires caller-owned `Idempotency-Key` once connected
* Knockout run submission requires caller-owned `Idempotency-Key` once connected
* Same unresolved logical mutation must reuse the same idempotency key
* A new logical mutation must use a new idempotency key
* `HttpBackendApiClient` must not generate mutation identity
* No automatic retry policy is active
* Mock repositories deliberately do not emulate the HTTP idempotency protocol
* Mock logical duplicate-run handling remains based on run identity
* `runId` and `Idempotency-Key` are distinct concepts
* Knockout run submission is a claim only
* Client run score is not authoritative
* Client tournament ID is validation context, not tournament-ownership authority
* Client round number is validation context
* Client match ID is validation context
* Client timestamps are validation claims
* Client level/tier evidence remains structural validation evidence only
* Backend must validate active tournament
* Backend must validate active round
* Backend must validate active duel
* Backend must validate match association
* Backend must validate duplicate logical runs
* Backend must validate accepted score
* Backend must own duel aggregation
* Backend must own advancement
* Backend must own repechage
* Backend must own tournament completion
* Backend must own champion persistence
* Backend must own records persistence
* Backend must own Hall of Fame persistence
* Knockout settlement must never be exposed as an ordinary mobile-client mutation
* Backend Knockout registration currently remains explicitly disconnected
* Backend Knockout run submission currently remains explicitly disconnected
* Backend lifecycle/settlement methods currently remain explicitly disconnected
* Existing Knockout repository contract still exposes lifecycle methods for mock/domain compatibility
* This mirrors the existing League pattern where settlement remains in the repository contract but is disconnected in backend runtime
* The existing Knockout `submitKnockoutRun` return type remains `Future<bool>`
* A richer Knockout run-submission result will likely be required when that mutation is activated
* That redesign is deliberately deferred to the future Knockout run-submission integration session
* Run-validation result DTO currently does not expose run ID
* Accepted run identity cannot therefore be cross-checked against validation-result run identity at this stage
* Score consistency is validated when both authoritative run score and server validation score are supplied
* Existing League backend integration from Sessions 36–39 remains unchanged
* Existing League mutation idempotency model remains the architectural precedent
* Existing shared `IdempotencyKey` is suitable for Knockout without modification
* League settlement remains disconnected
* Mock runtime remains the default application runtime
* Backend runtime remains opt-in only
* Authentication/session behavior remains unchanged
* Existing gameplay remains unchanged
* Existing Knockout gameplay/tournament rules remain unchanged
* No PostgreSQL implementation was introduced
* No backend application server implementation was introduced
* No automatic HTTP retry behavior was introduced
* No Purchase behavior was changed
* No Ads behavior was changed
* Real backend end-to-end validation remains deferred until the backend application server implements the relevant Knockout endpoints

---

### 🧪 Validation

* [x] `knockout_repository.dart` manually reviewed and approved
* [x] `backend_knockout_repository.dart` manually reviewed and approved
* [x] `mock_knockout_repository.dart` manually reviewed and approved
* [x] `knockout_mutation_dtos.dart` manually reviewed
* [x] Registration GP/profile consistency hardening identified during review
* [x] Rejected-run accepted-validation contradiction identified during review
* [x] Accepted-run/server-score consistency hardening identified during review
* [x] Narrow DTO hardening correction applied
* [x] Corrected `knockout_mutation_dtos.dart` manually re-reviewed and approved
* [x] `knockout_mutation_dtos_test.dart` manually reviewed and approved
* [x] `backend_knockout_repository_test.dart` manually reviewed and approved
* [x] Registration request empty-body contract reviewed
* [x] Client identity exclusion reviewed
* [x] Registration accepted-state semantics reviewed
* [x] Registration idempotent-replay semantics reviewed
* [x] Registration rejected-state semantics reviewed
* [x] Registration `newlyPersisted` semantics reviewed
* [x] Registration profile/remaining-GP consistency reviewed
* [x] Knockout run request claim structure reviewed
* [x] Knockout run timestamp validation reviewed
* [x] Knockout run maximum-duration validation reviewed
* [x] Knockout run score validation reviewed
* [x] Knockout run validation-claim consistency reviewed
* [x] Knockout run accepted-state semantics reviewed
* [x] Knockout run idempotent-replay semantics reviewed
* [x] Knockout run rejected-state semantics reviewed
* [x] Knockout accepted-run/server-score consistency reviewed
* [x] Knockout rejected-response validation-state consistency reviewed
* [x] Backend registration disconnection reviewed
* [x] Backend run-submission disconnection reviewed
* [x] Backend lifecycle/settlement disconnection reviewed
* [x] No accidental HTTP mutation activation reviewed
* [x] Mock registration behavior preservation reviewed
* [x] Mock run-submission behavior preservation reviewed
* [x] Mock tournament lifecycle preservation reviewed
* [x] Mock settlement behavior preservation reviewed
* [x] League repository precedent reviewed
* [x] Backend League mutation precedent reviewed
* [x] Shared `IdempotencyKey` abstraction reviewed
* [x] Caller-owned mutation identity reviewed
* [x] No HTTP-level mutation identity generation reviewed
* [x] No automatic retry policy reviewed
* [x] API documentation manually reviewed
* [x] API `runId` / `Idempotency-Key` distinction corrected
* [x] API endpoint path consistency corrected
* [x] Architecture documentation manually reviewed
* [x] Outdated architecture integration wording corrected
* [x] Anti-cheat documentation manually reviewed and approved
* [x] Persistence documentation manually reviewed
* [x] Outdated authentication persistence wording corrected
* [x] Historical Session 27 wiring state clarified
* [x] Static analysis passed
* [x] Focused Knockout mutation DTO tests passed
* [x] Backend Knockout repository preparation tests passed
* [x] Backend League regression tests passed
* [x] Complete Flutter test suite passed
* [x] Whitespace validation passed
* [x] No gameplay behavior changed
* [x] No League behavior changed
* [x] No Knockout tournament rules changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands included:

```bash
dart format \
  lib/features/knockout/domain/repositories/knockout_repository.dart \
  lib/features/knockout/data/backend/backend_knockout_repository.dart \
  lib/features/knockout/data/mock/mock_knockout_repository.dart \
  lib/features/knockout/data/dto/knockout_mutation_dtos.dart \
  test/features/knockout/data/dto/knockout_mutation_dtos_test.dart \
  test/features/knockout/data/backend/backend_knockout_repository_test.dart

flutter analyze

flutter test \
  test/features/knockout/data/dto/knockout_mutation_dtos_test.dart

flutter test \
  test/features/knockout/data/backend/backend_knockout_repository_test.dart

flutter test \
  test/features/league/data/backend/backend_league_repository_test.dart

flutter test --reporter compact

git diff --check
```

Recorded automated validation results:

* `dart format` — completed successfully
* `flutter analyze` — no issues found
* Focused Knockout mutation DTO tests — 13 tests passed
* Backend Knockout repository preparation tests — 4 tests passed
* Backend League regression tests — 36 tests passed
* Complete Flutter test suite — 556 tests passed
* `git diff --check` — no whitespace errors
* No Knockout backend mutation activated
* No automatic retry behavior introduced
* Session changes remained limited to Knockout mutation preparation, DTO/contracts, idempotency readiness, focused tests, and backend documentation

Manual validation:

* `knockout_repository.dart` manually reviewed and approved
* `backend_knockout_repository.dart` manually reviewed and approved
* `mock_knockout_repository.dart` manually reviewed and approved
* Initial `knockout_mutation_dtos.dart` manually reviewed
* Three DTO hardening opportunities identified
* Narrow DTO correction applied
* Corrected `knockout_mutation_dtos.dart` re-reviewed and approved
* `knockout_mutation_dtos_test.dart` manually reviewed and approved
* `backend_knockout_repository_test.dart` manually reviewed and approved
* `docs/API_Plan.md` manually reviewed
* Logical `runId` / HTTP `Idempotency-Key` terminology correction identified
* Legacy League endpoint path correction identified
* `docs/Architecture.md` manually reviewed
* Outdated backend-integration statement identified
* `docs/Anti_Cheat_Plan.md` manually reviewed and approved without required Session 40 changes
* `docs/Persistence_Map.md` manually reviewed
* Outdated authentication/session persistence text identified
* Historical wiring clarification identified
* `league_repository.dart` manually reviewed as reference precedent
* `backend_league_repository.dart` manually reviewed as reference precedent
* `idempotency_key.dart` manually reviewed and approved for generic League/Knockout use
* No manual Simulator test was required because Session 40 activated no backend Knockout mutation and introduced no intentional gameplay/UI behavior change
* Real backend end-to-end Knockout validation remains deferred until a backend application server implements the relevant endpoint

---

### 📌 Next Session

Session 41 — Knockout Backend Registration Mutation Integration

Planned focus:

* [ ] Activate only `BackendKnockoutRepository.registerPlayer`
* [ ] Connect `POST /api/v1/knockout/register`
* [ ] Require explicit caller-owned `IdempotencyKey` in backend runtime
* [ ] Reject missing idempotency key before HTTP
* [ ] Send `Idempotency-Key` through `BackendApiClient`
* [ ] Preserve mutation identity above the HTTP transport layer
* [ ] Keep authenticated backend session authoritative for player identity
* [ ] Use an authenticated empty-object registration request body
* [ ] Do not serialize `playerId`
* [ ] Do not serialize client GP balance
* [ ] Do not serialize registration eligibility
* [ ] Do not serialize tournament lifecycle state as authority
* [ ] Do not serialize entry cost as authority
* [ ] Let the backend resolve the current monthly tournament
* [ ] Let the backend validate the registration window
* [ ] Let the backend validate duplicate registration
* [ ] Let the backend validate GP availability
* [ ] Let the backend atomically deduct 25 GP
* [ ] Consume authoritative tournament state from the backend response
* [ ] Consume authoritative player-entry state from the backend response
* [ ] Consume authoritative remaining GP/profile projection when supplied
* [ ] Handle `accepted` registration response
* [ ] Handle `idempotentReplay` registration response
* [ ] Handle `rejected` registration response
* [ ] Map Knockout registration rejection codes to domain-facing failures
* [ ] Add backend Knockout repository error mapping consistent with League precedent
* [ ] Normalize malformed successful responses safely
* [ ] Preserve auth/transport error mapping
* [ ] Keep `HttpBackendApiClient` free of logical mutation identity generation
* [ ] Do not introduce automatic HTTP retries
* [ ] Review UI registration flow for client-side GP pre-deduction assumptions
* [ ] Remove/avoid local GP deduction in backend runtime
* [ ] Preserve mock registration behavior
* [ ] Preserve mock runtime as default
* [ ] Preserve League backend integration
* [ ] Preserve Knockout run submission as disconnected
* [ ] Preserve Knockout lifecycle/settlement mutations as disconnected
* [ ] Preserve tournament settlement as server/internal
* [ ] Add focused repository tests for exact HTTP request
* [ ] Add focused response-mapping tests
* [ ] Add focused idempotency tests
* [ ] Add focused rejection/error tests
* [ ] Add focused UI/runtime tests if registration flow requires backend-aware state handling
* [ ] Update backend documentation only where activation status changes

Session boundary:

* Activate only Knockout tournament registration
* Do not activate Knockout run submission
* Do not implement Knockout round settlement
* Do not implement tournament start/close mutations from ordinary client runtime
* Do not implement bracket advancement from Flutter
* Do not implement repechage from Flutter
* Do not implement champion persistence from Flutter
* Do not implement Knockout records/Hall of Fame writes from Flutter
* Do not implement PostgreSQL or backend application server code
* Do not introduce automatic HTTP retries
* Do not redesign Knockout tournament rules
* Do not redesign League rules
* Do not move player identity authority back to the client
* Do not trust client-provided GP/tournament state
* Preserve Sessions 36–40 architecture and backend integration behavior
* Keep the session narrowly scoped

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ✅ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation
* ✅ Session 38 — League Backend Entry Mutation Integration
* ✅ Session 39 — League Backend Run Submission Integration
* ✅ Session 40 — Knockout Backend Mutation Integration Preparation
* ⏳ Session 41 — Knockout Backend Registration Mutation Integration

---

### 🧭 Current State

Current session: Session 41 — Knockout Backend Registration Mutation Integration

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Integrate one competitive/economy mutation at a time
* Preserve Sessions 36–40 backend architecture and League behavior
* Activate Knockout registration before Knockout run submission
* Require explicit caller-owned idempotency for Knockout registration
* Keep logical mutation identity above the HTTP transport layer
* Reuse the same idempotency key only for the same unresolved logical mutation
* Use a new idempotency key for a new logical mutation
* Do not automatically retry competitive/economy mutations
* Keep authenticated backend identity authoritative
* Do not submit player identity as mutation authority
* Do not submit GP balance as mutation authority
* Do not submit tournament lifecycle as mutation authority
* Do not submit registration eligibility as mutation authority
* Let the backend resolve current competitive context
* Consume authoritative mutation projections without client-side reconstruction
* Preserve mock repositories as the default runtime
* Keep backend runtime opt-in only
* Preserve League backend read integration
* Preserve League entry mutation integration
* Preserve League run-submission integration
* Keep League settlement server-authoritative and disconnected
* Keep Knockout run submission disconnected until its dedicated session
* Keep Knockout settlement/lifecycle progression server-authoritative and disconnected
* Treat future Knockout runs as claims until backend validation completes
* Preserve distinction between logical run ID and HTTP idempotency key
* Preserve no-automatic-retry policy
* Normalize transport/API/DTO failures into domain-facing errors
* Avoid broad refactoring during mutation activation
* Preserve existing gameplay behavior
* Preserve existing League behavior
* Preserve existing Knockout tournament rules
* Add backend-runtime Simulator validation only when the relevant real backend application server endpoint exists

---

## 🔄 Session Update

### Session: Session 41 — Knockout Backend Registration Mutation Integration

### Status:

✅ Completed

---

### 🎯 Objective

Activate Knockout tournament registration as the first real Knockout backend mutation while preserving the existing gameplay, League backend integration from Sessions 36–39, authentication/session architecture, mock-default runtime behavior, caller-owned idempotency, server-authoritative competitive/economy ownership, and disconnected Knockout run-submission/lifecycle/settlement mutations.

The session connected `BackendKnockoutRepository.registerPlayer` to the real backend API boundary through `POST /api/v1/knockout/register`, using an authenticated empty-object request and explicit caller-owned `Idempotency-Key`.

The backend remains authoritative for authenticated player identity, current monthly tournament selection, registration-window validation, duplicate registration detection, 25 GP deduction, authoritative tournament entry state, remaining GP, and optional player-profile projection.

The registration caller was hardened to preserve the same idempotency key across ambiguous outcomes, including network, timeout, server, malformed-response, and unexpected-response failures, while clearing the pending mutation identity only after confirmed success/idempotent replay or definitive rejection.

Knockout run submission, tournament lifecycle mutations, settlement, bracket progression, repechage, champion persistence, records writes, and Hall of Fame writes remain explicitly disconnected from ordinary Flutter backend runtime.

No PostgreSQL implementation, backend application server implementation, Knockout run-submission activation, settlement integration, gameplay change, League behavior change, Purchase behavior change, or Ads behavior change was introduced.

---

### 📦 Deliverables

* [x] `BackendKnockoutRepository.registerPlayer` activated
* [x] `POST /api/v1/knockout/register` connected
* [x] Centralized `ApiContract.knockoutRegistration` path used
* [x] Registration request body remains exactly `{}`
* [x] Registration requires explicit caller-owned `IdempotencyKey`
* [x] Missing registration idempotency key rejected before HTTP
* [x] No HTTP request performed when idempotency key is missing
* [x] `Idempotency-Key` sent through existing centralized header abstraction
* [x] HTTP transport remains free of logical mutation identity generation
* [x] Authorization remains owned by `HttpBackendApiClient`
* [x] Backend repository does not inject Bearer authorization itself
* [x] Client player ID excluded from registration request body
* [x] Client username excluded from registration request body
* [x] Client GP balance excluded from registration request body
* [x] Client tournament ID excluded from registration request authority
* [x] Client tournament state excluded from registration request authority
* [x] Client registration eligibility excluded from registration request authority
* [x] Client entry-cost authority excluded from registration request authority
* [x] Backend remains authoritative for authenticated player identity
* [x] Backend remains authoritative for current tournament selection
* [x] Backend remains authoritative for registration-window validation
* [x] Backend remains authoritative for tournament lifecycle validation
* [x] Backend remains authoritative for duplicate registration detection
* [x] Backend remains authoritative for GP availability
* [x] Backend remains authoritative for atomic 25 GP deduction
* [x] Backend remains authoritative for resulting tournament entry
* [x] Backend remains authoritative for remaining GP projection
* [x] Optional authoritative `PlayerProfile` projection supported
* [x] Accepted registration response connected to domain result
* [x] Idempotent replay response connected to domain success
* [x] Definitive registration rejection connected to domain failure
* [x] Registration response DTO validation preserved
* [x] Accepted registration requires authoritative player entry
* [x] Accepted registration requires authoritative remaining GP
* [x] Accepted registration tournament/entry consistency enforced
* [x] Authoritative player-profile GP / remaining-GP consistency enforced
* [x] Contradictory registration response states rejected
* [x] Unknown mutation statuses rejected
* [x] Unknown registration rejection codes rejected
* [x] Backend response decoding failures mapped through repository-domain errors
* [x] API transport failures mapped through existing domain error architecture
* [x] Local backend GP pre-deduction removed from server-authoritative registration flow
* [x] Mock registration GP behavior preserved unchanged
* [x] Mock runtime remains the default runtime
* [x] `ServerAuthoritativeKnockoutRegistrationRepository` capability marker used
* [x] Backend registration distinguished from mock/local registration without concrete repository coupling
* [x] Backend success consumes authoritative `PlayerProfile` when supplied
* [x] Backend success falls back to authoritative `remainingGamePoints` when profile projection is omitted
* [x] Backend registration does not call local `AuthRepository.updatePlayerProfile`
* [x] Mock registration continues to persist local player-profile changes through `AuthRepository`
* [x] Authoritative tournament state consumed from backend result
* [x] Authoritative player-entry state consumed from backend result
* [x] Post-registration state refresh preserved
* [x] Successful registration survives post-success refresh failure
* [x] Registration success projection preserved when subsequent read refresh fails
* [x] Duplicate registration taps blocked while mutation is pending
* [x] Synchronous and asynchronous repository failures normalized through `Future.sync`
* [x] Caller-owned registration mutation identity implemented
* [x] Registration idempotency key generated above HTTP/repository transport boundary
* [x] Registration idempotency key changed to opaque format
* [x] Player ID removed from idempotency key
* [x] Tournament ID removed from idempotency key
* [x] Opaque key format compatible with shared `IdempotencyKey` constraints
* [x] New logical registration attempt creates a new key
* [x] Same unresolved logical registration reuses the same key
* [x] Success clears pending registration key
* [x] Idempotent replay clears pending registration key
* [x] Definitive domain rejection clears pending registration key
* [x] Network ambiguity preserves pending registration key
* [x] Request timeout preserves pending registration key
* [x] Server error preserves pending registration key
* [x] Malformed backend response preserves pending registration key
* [x] Unexpected backend response preserves pending registration key
* [x] No automatic retry behavior introduced
* [x] Retry remains explicit and player initiated
* [x] Definitive rejection creates a new key for a later new logical attempt
* [x] Malformed response ambiguity hardened during manual review
* [x] Unexpected-response ambiguity hardened during manual review
* [x] Idempotency key contains only allowed header-safe characters
* [x] Idempotency key remains below 128-character maximum
* [x] Shared `IdempotencyKey` abstraction preserved unchanged
* [x] `IdempotencyKey.toString()` remains redacted
* [x] Knockout run submission remains disconnected
* [x] `submitKnockoutRun` performs no backend HTTP request
* [x] `closeRegistration` remains disconnected
* [x] `startTournament` remains disconnected
* [x] `settleCurrentRound` remains disconnected
* [x] Server-only lifecycle mutations perform no HTTP request
* [x] Bracket progression remains server/internal
* [x] Bye advancement remains server/internal
* [x] Repechage remains server/internal
* [x] Tournament completion remains server/internal
* [x] Champion persistence remains server/internal
* [x] Knockout records writes remain server/internal
* [x] Hall of Fame writes remain server/internal
* [x] Knockout backend reads remain disconnected
* [x] Existing League backend reads preserved
* [x] Existing League entry mutation preserved
* [x] Existing League run-submission mutation preserved
* [x] Existing League idempotency lifecycle preserved
* [x] League settlement remains disconnected
* [x] Existing authentication/session behavior preserved
* [x] Existing Purchase behavior preserved
* [x] Existing Ads behavior preserved
* [x] Existing gameplay behavior preserved
* [x] Existing Knockout tournament rules preserved
* [x] No PostgreSQL implementation introduced
* [x] No backend application server implementation introduced
* [x] No automatic HTTP retry policy introduced
* [x] Backend registration repository tests expanded
* [x] Knockout registration DTO tests preserved and reviewed
* [x] Knockout registration UI/runtime tests expanded
* [x] Authoritative player-profile projection test added
* [x] Authoritative remaining-GP-only projection test added
* [x] Network ambiguous retry key-reuse test added
* [x] Malformed-response retry key-reuse test added
* [x] Unexpected-response retry key-reuse test added
* [x] Definitive-rejection new-key test added
* [x] Duplicate-tap protection test added
* [x] True synchronous repository failure test added
* [x] Opaque idempotency key test added
* [x] Registration request authority-field exclusion tests added
* [x] Missing idempotency key pre-HTTP test added
* [x] Accepted registration mapping test added
* [x] Idempotent replay mapping test added
* [x] Definitive rejection mapping test added
* [x] API failure no-retry test added
* [x] Malformed success payload rejection test added
* [x] Disconnected Knockout run mutation test preserved
* [x] Disconnected server lifecycle mutation tests preserved
* [x] API documentation updated
* [x] Architecture documentation updated
* [x] Anti-cheat documentation updated
* [x] Persistence documentation updated
* [x] `docs/App_Dev_Status.md` intentionally left unchanged until final Session 41 approval
* [x] Manual production-code review completed
* [x] Manual repository-contract review completed
* [x] Manual registration DTO review completed
* [x] Manual UI idempotency lifecycle review completed
* [x] Manual backend repository test review completed
* [x] Manual widget test review completed
* [x] Manual DTO test review completed
* [x] Manual API error semantics review completed
* [x] Manual shared idempotency abstraction review completed
* [x] Static analysis passed
* [x] Focused Knockout UI tests passed
* [x] Focused Backend Knockout repository tests passed
* [x] Focused Knockout mutation DTO tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed

---

### 🛠️ Work Done

* Activated `BackendKnockoutRepository.registerPlayer`

* Connected registration to:

  * `POST /api/v1/knockout/register`
  * caller-owned `Idempotency-Key`
  * empty JSON body
  * authenticated backend session through the existing HTTP client

* Preserved the backend registration authority boundary:

  * player identity derives from authentication
  * current tournament derives from backend state
  * registration window is validated by backend
  * tournament lifecycle is validated by backend
  * duplicate registration is validated by backend
  * GP availability is validated by backend
  * 25 GP deduction is performed server-side
  * resulting tournament entry is server-authoritative
  * resulting GP is server-authoritative
  * optional returned player profile is server-authoritative

* Prevented client registration payload authority over:

  * player ID
  * username
  * GP balance
  * tournament ID
  * tournament state
  * registration eligibility
  * entry cost

* Required a non-null `IdempotencyKey` inside backend registration

* Rejected missing idempotency keys before performing HTTP

* Used the existing `IdempotencyKey.toHeader()` contract

* Preserved Bearer-token handling inside `HttpBackendApiClient`

* Kept backend repository free of authorization-token construction

* Added backend registration POST response handling through:

  * `KnockoutRegistrationResponseDto`
  * `accepted`
  * `idempotentReplay`
  * `rejected`

* Connected accepted and replay responses to successful `KnockoutRegistrationResult`

* Connected business rejection responses to failure `KnockoutRegistrationResult`

* Preserved API/transport failures as repository-domain exceptions

* Preserved malformed DTO response failures as typed malformed-payload errors

* Extended `KnockoutRegistrationResult` with:

  * authoritative remaining GP
  * optional authoritative player profile

* Preserved existing domain failure reasons

* Preserved the existing capability-marker architecture through:

  * `ServerAuthoritativeKnockoutRegistrationRepository`

* Updated `KnockoutHomeScreen` registration behavior

* Distinguished backend/server-authoritative registration from mock registration

* Preserved mock-only local GP pre-check

* Removed local GP pre-check from backend registration flow

* Preserved mock local 25 GP deduction behavior

* Prevented backend runtime from calculating `current GP - 25`

* Consumed authoritative returned `PlayerProfile` when supplied

* Added authoritative `remainingGamePoints` fallback when no profile projection is supplied

* Prevented backend registration from calling `AuthRepository.updatePlayerProfile`

* Preserved player-profile propagation through `onPlayerProfileUpdated`

* Preserved mock `AuthRepository.updatePlayerProfile` behavior

* Preserved registration result state locally before post-success refresh

* Added safe post-success refresh fallback

* Added player-facing message when registration succeeds but subsequent tournament refresh fails

* Added `_isRegistering` duplicate-tap guard

* Wrapped registration invocation in `Future.sync`

* Unified synchronous and asynchronous failure classification

* Added caller-owned registration idempotency lifecycle

* Added pending registration key state to `KnockoutHomeScreen`

* Initially implemented caller-owned registration key reuse

* Manual review identified that embedding player/tournament identifiers in the key was unnecessary

* Replaced the key with an opaque format:

  * `knockout-registration-{utcMicroseconds}-{counter}`

* Confirmed opaque key contains:

  * no player identity
  * no tournament identity
  * only characters allowed by `IdempotencyKey`
  * significantly fewer than 128 characters

* Added pending-key preservation for ambiguous outcomes:

  * `ApiErrorCode.networkUnavailable`
  * `ApiErrorCode.requestTimeout`
  * `ApiErrorCode.serverError`
  * `ApiErrorCode.malformedPayload`
  * `ApiErrorCode.unexpectedResponse`

* Manual review identified malformed-response ambiguity as a critical idempotency case

* Confirmed a backend mutation may have been committed before response DTO decoding fails

* Prevented malformed response failures from discarding the logical mutation identity

* Preserved the same key for explicit retry after malformed responses

* Preserved the same key for explicit retry after unexpected responses

* Cleared pending key after:

  * successful registration
  * idempotent replay
  * definitive domain/business rejection
  * non-ambiguous failure

* Ensured a later new logical registration attempt creates a fresh key

* Added test coverage proving no automatic retry occurs

* Added tests proving the same key is reused only after explicit player retry

* Added tests proving definitive rejection creates a new mutation identity

* Added opaque-key validation tests

* Added tests proving the generated key does not include player ID

* Added tests proving the generated key does not include tournament ID

* Added tests proving generated key round-trips through `IdempotencyKey`

* Added backend repository request tests for:

  * exact registration path
  * empty body
  * explicit idempotency header
  * absence of player ID
  * absence of GP balance
  * absence of tournament ID
  * absence of repository-level Authorization injection

* Added backend response tests for:

  * accepted registration
  * idempotent replay
  * definitive rejection
  * malformed authoritative response

* Added pre-HTTP missing-key validation test

* Added no-automatic-retry API failure test

* Preserved backend disconnection tests for:

  * Knockout run submission
  * registration close
  * tournament start
  * round settlement

* Confirmed disconnected mutations perform no POST request

* Reviewed registration mutation DTO tests

* Confirmed request body rejects client authority fields

* Confirmed accepted/replay/rejected semantics

* Confirmed contradictory payloads are rejected

* Confirmed profile GP must equal remaining GP when both are supplied

* Added UI test for authoritative profile projection

* Added UI test for authoritative remaining-GP-only projection

* Added ambiguous network retry key-reuse test

* Added malformed-response retry key-reuse test

* Added unexpected-response retry key-reuse test

* Added definitive-rejection key-clear test

* Added duplicate registration tap protection test

* Added true synchronous repository failure test

* Preserved existing mock Knockout UI/runtime tests

* Reviewed `ApiErrorCode`

* Confirmed separate error classifications for:

  * transport ambiguity
  * server ambiguity
  * malformed response
  * unexpected response
  * authentication/authorization
  * validation/business rejection
  * local storage/infrastructure failure

* Reviewed shared `IdempotencyKey`

* Confirmed existing shared abstraction supports:

  * blank-key rejection
  * whitespace normalization
  * 128-character maximum
  * safe header-friendly character set
  * centralized header conversion
  * value equality
  * redacted `toString()`

* Confirmed no Knockout-specific idempotency abstraction is required

* Updated `docs/API_Plan.md`

* Documented active Knockout registration mutation

* Documented authenticated empty-body request contract

* Documented required caller-owned idempotency

* Documented backend ownership of player identity, tournament selection, registration window, duplicate detection, and GP deduction

* Documented authoritative accepted/replay projections

* Preserved Knockout run submission as disconnected

* Updated `docs/Architecture.md`

* Documented Knockout registration as the first connected Knockout backend mutation

* Preserved server-authoritative Knockout lifecycle/settlement ownership

* Updated `docs/Anti_Cheat_Plan.md`

* Documented that ordinary Flutter runtime cannot authoritatively control registration eligibility, tournament selection, or GP mutation

* Preserved run submission as a future validation-claim flow

* Updated `docs/Persistence_Map.md`

* Documented future atomic backend registration persistence

* Preserved server/internal ownership of settlement and tournament progression

---

### 📁 Files Changed

Production:

* `lib/features/knockout/data/backend/backend_knockout_repository.dart`
* `lib/features/knockout/data/dto/knockout_mutation_dtos.dart`
* `lib/features/knockout/domain/models/knockout_registration_result.dart`
* `lib/features/knockout/domain/repositories/knockout_repository.dart`
* `lib/features/knockout/presentation/screens/knockout_home_screen.dart`

Tests:

* `test/features/knockout/data/backend/backend_knockout_repository_test.dart`
* `test/features/knockout/presentation/screens/knockout_home_screen_test.dart`

Existing Session 40 test file manually re-reviewed without required Session 41 production-contract changes:

* `test/features/knockout/data/dto/knockout_mutation_dtos_test.dart`

Documentation:

* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Persistence_Map.md`
* `docs/Anti_Cheat_Plan.md`

Reference files manually reviewed without Session 41 production changes:

* `lib/core/backend/api_error.dart`
* `lib/core/backend/idempotency_key.dart`

---

### ⚠️ Notes / Decisions

* Knockout tournament registration is now the first connected Knockout backend mutation
* Mock repositories remain the default application runtime
* Backend runtime remains opt-in only
* Backend registration requires explicit caller-owned idempotency
* HTTP transport does not generate mutation identity
* The registration request body is intentionally empty
* Authenticated backend session remains the player-identity authority
* Client player ID is not registration authority
* Client username is not registration authority
* Client GP balance is not registration authority
* Client tournament ID is not registration authority
* Client tournament state is not registration authority
* Client registration eligibility is not registration authority
* Client entry cost is not registration authority
* Backend resolves the current monthly tournament
* Backend validates registration window
* Backend validates tournament lifecycle
* Backend validates duplicate registration
* Backend validates GP availability
* Backend atomically deducts the 25 GP entry cost
* Backend returns authoritative tournament entry state
* Backend returns authoritative remaining GP
* Backend may return an authoritative player-profile projection
* Accepted backend profile projection takes precedence over client/local reconstruction
* Backend runtime does not locally deduct 25 GP
* Mock runtime preserves local GP deduction behavior
* Backend registration does not persist profile changes through local `AuthRepository`
* Registration mutation identity belongs to the caller/application layer
* Registration idempotency keys are opaque
* Registration idempotency keys do not contain player ID
* Registration idempotency keys do not contain tournament ID
* Same unresolved logical registration reuses the same key
* New logical registration attempt uses a new key
* Success clears the pending key
* Idempotent replay clears the pending key
* Definitive rejection clears the pending key
* Ambiguous failures preserve the pending key
* Ambiguous failures include network failure
* Ambiguous failures include timeout
* Ambiguous failures include server errors
* Ambiguous failures include malformed backend responses
* Ambiguous failures include unexpected backend responses
* Malformed backend response cannot be treated as proof that registration was not persisted
* No automatic retry behavior exists
* Player must explicitly retry ambiguous registration failures
* Duplicate registration taps are blocked while the mutation is in progress
* `Future.sync` normalizes synchronous and asynchronous failure paths
* Successful mutation result survives subsequent refresh failure
* Knockout backend reads remain disconnected
* Knockout run submission remains disconnected
* Knockout run submission will require its own future server-authoritative validation-claim integration
* Knockout registration close remains disconnected
* Tournament start remains disconnected
* Round settlement remains disconnected
* Bracket advancement remains server/internal
* Bye progression remains server/internal
* Repechage remains server/internal
* Tournament completion remains server/internal
* Champion persistence remains server/internal
* Knockout records writes remain server/internal
* Hall of Fame writes remain server/internal
* Existing League backend integration remains unchanged
* Existing League entry idempotency remains unchanged
* Existing League run-submission idempotency remains unchanged
* League settlement remains disconnected
* Authentication/session behavior remains unchanged
* Purchase and Ads behavior remain unchanged
* No gameplay behavior changed
* No Knockout tournament rules changed
* No PostgreSQL implementation was introduced
* No backend application server implementation was introduced
* Real backend end-to-end Knockout registration validation remains dependent on an actual server implementing the endpoint
* Simulator testing in mock runtime is useful only as a regression/UI smoke test for this session
* Full server-authoritative registration behavior is primarily covered by repository/DTO/widget tests until the backend endpoint exists

---

### 🧪 Validation

* [x] `backend_knockout_repository.dart` manually reviewed and approved
* [x] `knockout_mutation_dtos.dart` manually reviewed and approved
* [x] `knockout_registration_result.dart` manually reviewed and approved
* [x] `knockout_repository.dart` manually reviewed and approved
* [x] `knockout_home_screen.dart` manually reviewed
* [x] Initial registration idempotency lifecycle manually reviewed
* [x] Opaque-key improvement identified during review
* [x] Malformed-response idempotency ambiguity identified during review
* [x] Narrow idempotency lifecycle correction applied
* [x] Corrected `knockout_home_screen.dart` re-reviewed and approved
* [x] `backend_knockout_repository_test.dart` manually reviewed and approved
* [x] `knockout_home_screen_test.dart` manually reviewed and approved
* [x] `knockout_mutation_dtos_test.dart` manually reviewed and approved
* [x] `api_error.dart` manually reviewed and approved
* [x] `idempotency_key.dart` manually reviewed and approved
* [x] Registration request empty-body contract validated
* [x] Registration player-identity exclusion validated
* [x] Registration GP-authority exclusion validated
* [x] Registration tournament-authority exclusion validated
* [x] Missing idempotency key pre-HTTP failure validated
* [x] Caller-owned idempotency header validated
* [x] Repository Authorization ownership boundary validated
* [x] Accepted response mapping validated
* [x] Idempotent replay mapping validated
* [x] Definitive rejection mapping validated
* [x] Registration profile/remaining-GP consistency validated
* [x] Authoritative profile projection validated
* [x] Authoritative remaining-GP-only projection validated
* [x] Mock GP deduction preservation validated
* [x] Backend local GP pre-deduction exclusion validated
* [x] Duplicate registration tap protection validated
* [x] Synchronous failure normalization validated
* [x] Network ambiguous retry identity validated
* [x] Malformed-response ambiguous retry identity validated
* [x] Unexpected-response ambiguous retry identity validated
* [x] Definitive rejection key clearing validated
* [x] Opaque registration key validated
* [x] Player ID exclusion from key validated
* [x] Tournament ID exclusion from key validated
* [x] Shared `IdempotencyKey` charset compatibility validated
* [x] Shared `IdempotencyKey` length compatibility validated
* [x] No automatic retry behavior validated
* [x] Knockout run submission remains disconnected
* [x] Knockout lifecycle mutations remain disconnected
* [x] No HTTP request from disconnected mutations validated
* [x] Static analysis passed
* [x] Focused Knockout presentation tests passed
* [x] Focused Backend Knockout repository tests passed
* [x] Focused Knockout mutation DTO tests passed
* [x] Complete Flutter test suite passed
* [x] Whitespace validation passed
* [x] No gameplay behavior changed
* [x] No League behavior changed
* [x] No Knockout tournament rules changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands included:

```bash
dart format \
  lib/features/knockout/presentation/screens/knockout_home_screen.dart \
  test/features/knockout/presentation/screens/knockout_home_screen_test.dart

flutter analyze

flutter test \
  test/features/knockout/presentation/screens/knockout_home_screen_test.dart

flutter test \
  test/features/knockout/data/backend/backend_knockout_repository_test.dart

flutter test \
  test/features/knockout/data/dto/knockout_mutation_dtos_test.dart

flutter test --reporter compact

git diff --check
```

Recorded automated validation results:

* `flutter analyze` — no issues found
* Focused `KnockoutHomeScreen` tests — 21 tests passed
* Focused Backend Knockout repository tests — 9 tests passed
* Focused Knockout mutation DTO tests — 13 tests passed
* Complete Flutter test suite — 569 tests passed
* `git diff --check` — no whitespace errors

Manual validation:

* Initial `BackendKnockoutRepository` implementation manually reviewed and provisionally approved
* Registration mutation DTOs manually reviewed and approved
* Knockout registration domain result manually reviewed and approved
* Knockout repository contract manually reviewed and approved
* Initial `KnockoutHomeScreen` registration lifecycle manually reviewed
* Opaque-key hardening opportunity identified
* Malformed-response mutation ambiguity identified as a Session 41 blocker
* Narrow correction applied through Codex
* Corrected registration idempotency lifecycle manually re-reviewed
* Backend repository tests manually reviewed and approved
* Knockout presentation tests manually reviewed
* Two final regression-test gaps identified:

  * authoritative remaining-GP response without player-profile projection
  * `unexpectedResponse` idempotency preservation
* Two final regression tests added without production-code changes
* Final presentation test suite manually re-reviewed and approved
* Knockout mutation DTO tests manually reviewed and approved
* `ApiErrorCode` semantics manually reviewed and approved
* Shared `IdempotencyKey` constraints manually reviewed and approved
* Session 41 approved as technically complete
* No additional production files required review for Session 41 closure
* Simulator validation is optional as a mock-runtime regression smoke test; no real backend endpoint exists yet for end-to-end registration verification

---

### 📌 Next Session

Session 42 — Knockout Backend Read Integration

Completed focus:

* [x] Reviewed the complete Knockout backend read surface
* [x] Connected only the minimum backend reads required to make Knockout backend runtime usable
* [x] Implemented `fetchCurrentTournament`
* [x] Implemented current authenticated player entry retrieval
* [x] Implemented player tournament status retrieval
* [x] Implemented active duel read
* [x] Implemented current UI-required records, history, and Hall of Fame reads
* [x] Reused centralized `ApiContract` paths
* [x] Kept authenticated backend identity authoritative
* [x] Avoided trusting caller player IDs as backend authority for authenticated self-projection reads
* [x] Added Knockout backend read DTOs
* [x] Decoded existing Knockout persistence DTOs where appropriate
* [x] Mapped backend read payloads into existing domain models
* [x] Hardened malformed read-response handling
* [x] Preserved backend error → domain error mapping
* [x] Preserved mock repository behavior unchanged
* [x] Preserved mock runtime as default
* [x] Preserved Knockout registration mutation from Session 41 unchanged
* [x] Preserved registration caller-owned idempotency lifecycle
* [x] Preserved no-automatic-retry policy
* [x] Kept Knockout run submission disconnected
* [x] Kept tournament lifecycle mutations disconnected
* [x] Kept round settlement disconnected
* [x] Kept bracket progression server/internal
* [x] Kept repechage server/internal
* [x] Kept champion/records/Hall of Fame writes server/internal
* [x] Preserved League backend integration unchanged
* [x] Added focused backend read repository tests
* [x] Added malformed read-payload tests
* [x] Preserved existing Knockout presentation tests
* [x] Updated backend documentation where read activation status changed

Session boundary:

* Connect backend reads only
* Do not activate Knockout run submission
* Do not activate tournament close/start mutations
* Do not activate settlement
* Do not move bracket progression to Flutter
* Do not move repechage to Flutter
* Do not add client-authoritative player identity
* Do not redesign Knockout tournament rules
* Do not redesign League rules
* Do not introduce automatic HTTP retries
* Do not implement PostgreSQL or backend application server code
* Preserve Session 41 registration mutation exactly unless a confirmed read-integration defect requires a narrow compatibility change
* Keep the session narrowly scoped

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ✅ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation
* ✅ Session 38 — League Backend Entry Mutation Integration
* ✅ Session 39 — League Backend Run Submission Integration
* ✅ Session 40 — Knockout Backend Mutation Integration Preparation
* ✅ Session 41 — Knockout Backend Registration Mutation Integration
* ⏳Session 42 — Knockout Backend Read Integration

---

### 🧭 Current State

Current session: Session 42 — Knockout Backend Read Integration

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Integrate one backend capability group at a time
* Preserve Sessions 36–41 backend architecture and League behavior
* Preserve Knockout registration as the only connected Knockout mutation
* Connect required Knockout reads before Knockout run submission
* Knockout backend reads are now connected for current tournament, current
  authenticated player entry, player status, active duel, player records,
  player history, and Hall of Fame
* Keep authenticated backend identity authoritative
* Prefer authenticated self-projection endpoints for player-specific reads when supported by the API contract
* Do not trust caller-provided competitive state as authority
* Preserve caller-owned registration idempotency
* Reuse the same registration idempotency key only for the same unresolved logical mutation
* Use a new registration key for a new logical mutation
* Do not automatically retry competitive/economy mutations
* Preserve distinction between read failures and mutation ambiguity
* Consume authoritative backend read projections without client-side reconstruction
* Preserve mock repositories as the default runtime
* Keep backend runtime opt-in only
* Preserve League backend read integration
* Preserve League entry mutation integration
* Preserve League run-submission integration
* Keep League settlement server-authoritative and disconnected
* Keep Knockout run submission disconnected until its dedicated session
* Keep Knockout settlement/lifecycle progression server-authoritative and disconnected
* Keep bracket advancement, bye progression, repechage, tournament completion, champion persistence, records writes, and Hall of Fame writes server/internal
* Preserve no-automatic-retry policy
* Normalize transport/API/DTO failures into domain-facing errors
* Avoid broad refactoring during backend read activation
* Preserve existing gameplay behavior
* Preserve existing League behavior
* Preserve existing Knockout tournament rules
* Add backend-runtime Simulator/end-to-end validation only when the corresponding real backend application-server endpoints exist

---

## 🔄 Session Update

### Session: Session 42 — Knockout Backend Read Integration

### Status:

✅ Completed

---

### 🎯 Objective

Connect the required Knockout backend read surface so the existing Knockout UI/runtime can consume server-authoritative tournament state while preserving the Session 41 registration mutation, mock-default runtime behavior, existing League backend integration, caller-owned registration idempotency, and disconnected Knockout run-submission/lifecycle/settlement mutations.

The session connected backend reads for the current tournament, current authenticated player entry, player tournament status, active duel, player records, tournament history, and Hall of Fame.

Authenticated backend identity remains authoritative for player-specific projections. Caller-provided player IDs and tournament IDs remain part of existing repository contracts for mock compatibility but are not treated as backend request authority where authenticated self-projection endpoints are used.

Knockout run submission, tournament close/start mutations, round settlement, bracket progression, bye progression, repechage, tournament completion, champion persistence writes, records writes, and Hall of Fame writes remain explicitly disconnected or server/internal.

No PostgreSQL implementation, backend application server implementation, gameplay change, League behavior change, Purchase behavior change, Ads behavior change, or Knockout tournament-rule change was introduced.

---

### 📦 Deliverables

* [x] Knockout backend read surface reviewed
* [x] `BackendKnockoutRepository.fetchCurrentTournament` activated
* [x] Current authenticated player entry read activated
* [x] Player tournament status read activated
* [x] Active duel read activated
* [x] Player records read activated
* [x] Player tournament history read activated
* [x] Hall of Fame read activated
* [x] `GET /api/v1/knockout/tournament` connected
* [x] `GET /api/v1/knockout/entry` connected
* [x] `GET /api/v1/knockout/status` connected
* [x] `GET /api/v1/knockout/active-duel` connected
* [x] `GET /api/v1/knockout/records` connected
* [x] `GET /api/v1/knockout/history` connected
* [x] `GET /api/v1/knockout/hall-of-fame` connected
* [x] Centralized `ApiContract` paths used
* [x] `ApiContract.knockoutEntry` added
* [x] Player-specific backend reads use authenticated self-projection semantics
* [x] Caller-provided player ID excluded from backend read authority
* [x] Caller-provided tournament ID excluded from backend read authority where current authenticated projection is used
* [x] Knockout backend read DTO layer introduced
* [x] `KnockoutCurrentEntryResponseDto` implemented
* [x] `KnockoutPlayerStatusDto` implemented
* [x] `KnockoutActiveDuelResponseDto` implemented
* [x] `KnockoutDuelSnapshotDto` implemented
* [x] `KnockoutHistoryResponseDto` implemented
* [x] `KnockoutHallOfFameResponseDto` implemented
* [x] Existing persistence DTOs reused where appropriate
* [x] Existing Knockout domain models preserved
* [x] Valid no-entry response supported
* [x] Valid no-active-duel response supported
* [x] Active-duel player status requires a duel snapshot
* [x] Non-active-duel player statuses reject duel snapshots
* [x] Unknown tournament-status values rejected
* [x] Invalid duel round numbers rejected
* [x] Negative duel scores rejected
* [x] Negative duel run counts rejected
* [x] Duel snapshot round consistency enforced
* [x] Duel snapshot player participation consistency enforced
* [x] Duel opponent identity consistency enforced
* [x] Player/opponent score orientation consistency enforced
* [x] Player/opponent run-count orientation consistency enforced
* [x] Valid player-one bye projection preserved
* [x] `hasBye` runtime semantics preserved without incorrectly equating it to `KnockoutMatch.isBye`
* [x] Malformed read payloads mapped to `ApiErrorCode.malformedPayload`
* [x] API failures mapped through existing `DomainErrorMapper`
* [x] Repository reads do not fall back to local/mock reconstructed state
* [x] No idempotency keys introduced for GET reads
* [x] No automatic read retry behavior introduced
* [x] Session 41 registration mutation preserved unchanged
* [x] Registration empty-body request preserved
* [x] Registration caller-owned idempotency preserved
* [x] Registration opaque idempotency-key lifecycle preserved
* [x] Registration ambiguous-failure key reuse preserved
* [x] Registration definitive-rejection key clearing preserved
* [x] Authoritative registration GP/profile behavior preserved
* [x] Knockout run submission remains disconnected
* [x] `submitKnockoutRun` performs no backend HTTP request
* [x] `closeRegistration` remains disconnected
* [x] `startTournament` remains disconnected
* [x] `settleCurrentRound` remains disconnected
* [x] Server-only lifecycle mutations perform no HTTP request
* [x] Bracket progression remains server/internal
* [x] Bye progression remains server/internal
* [x] Repechage remains server/internal
* [x] Tournament completion remains server/internal
* [x] Champion persistence remains server/internal
* [x] Knockout records writes remain server/internal
* [x] Hall of Fame writes remain server/internal
* [x] Mock Knockout repository behavior preserved
* [x] Mock runtime remains the default runtime
* [x] Backend runtime remains opt-in
* [x] Existing League backend reads preserved
* [x] Existing League entry mutation preserved
* [x] Existing League run-submission mutation preserved
* [x] Existing League idempotency behavior preserved
* [x] League settlement remains disconnected
* [x] Existing authentication/session behavior preserved
* [x] Purchase behavior preserved
* [x] Ads behavior preserved
* [x] Gameplay behavior preserved
* [x] Knockout tournament rules preserved
* [x] No PostgreSQL implementation introduced
* [x] No backend application server implementation introduced
* [x] Backend repository read tests expanded
* [x] Knockout read DTO tests added
* [x] Repository factory regression coverage updated
* [x] Authenticated self-projection behavior tested
* [x] Valid no-entry behavior tested
* [x] Valid no-active-duel behavior tested
* [x] Invalid player-status combinations tested
* [x] Malformed duel payloads tested
* [x] Duel participant consistency tested
* [x] Duel opponent consistency tested
* [x] Player-one orientation tested
* [x] Player-two orientation tested
* [x] Duel score consistency tested
* [x] Duel run-count consistency tested
* [x] Valid bye projection tested
* [x] Records/history/Hall of Fame projection tests added
* [x] Disconnected run-submission regression test preserved
* [x] Disconnected lifecycle mutation tests preserved
* [x] Inconsistent test tournament/match round fixture corrected during manual review
* [x] Player-status malformed-payload assertions strengthened
* [x] API documentation updated
* [x] Architecture documentation updated
* [x] Persistence documentation updated
* [x] Manual production-code review completed
* [x] Manual DTO review completed
* [x] Manual backend repository review completed
* [x] Manual repository-factory review completed
* [x] Manual API-contract review completed
* [x] Static analysis passed
* [x] Focused Knockout backend repository tests passed
* [x] Focused Knockout DTO tests passed
* [x] Focused Knockout presentation tests passed
* [x] Repository factory tests passed
* [x] Full Flutter test suite passed
* [x] Whitespace validation passed

---

### 🛠️ Work Done

* Added `ApiContract.knockoutEntry`

* Connected `BackendKnockoutRepository.fetchCurrentTournament`

* Connected current authenticated player entry retrieval

* Connected player tournament status retrieval

* Connected active duel retrieval

* Connected player records retrieval

* Connected tournament history retrieval

* Connected Hall of Fame retrieval

* Reused centralized Knockout API paths:

  * `/api/v1/knockout/tournament`
  * `/api/v1/knockout/entry`
  * `/api/v1/knockout/status`
  * `/api/v1/knockout/active-duel`
  * `/api/v1/knockout/records`
  * `/api/v1/knockout/history`
  * `/api/v1/knockout/hall-of-fame`

* Preserved Bearer-token handling inside `HttpBackendApiClient`

* Kept feature repository code free of authentication-token construction

* Preserved authenticated backend identity as player authority

* Kept existing repository method parameters for mock/runtime contract compatibility

* Prevented backend reads from sending caller-provided player IDs as identity authority

* Prevented backend reads from sending caller-provided tournament IDs for current authenticated self-projections

* Added `knockout_read_dtos.dart`

* Added read DTOs for:

  * current entry
  * player status
  * active duel
  * duel snapshot
  * tournament history list
  * Hall of Fame list

* Reused existing persistence DTOs for:

  * tournaments
  * player entries
  * matches
  * player records
  * tournament history entries
  * Hall of Fame entries

* Added valid-null semantics for:

  * no current player entry
  * no active duel

* Added strict player-status semantics:

  * `activeDuel` requires a duel snapshot
  * non-active-duel states cannot include a duel snapshot

* Added duel snapshot validation for:

  * positive round number
  * non-negative scores
  * non-negative run counts
  * snapshot/match round consistency

* Manual DTO review identified additional internally contradictory payload cases

* Hardened `KnockoutDuelSnapshotDto` to require:

  * snapshot player belongs to embedded match
  * snapshot opponent matches the opposite embedded participant
  * player score matches player orientation inside the match
  * opponent score matches opponent orientation inside the match
  * player run count matches player orientation inside the match
  * opponent run count matches opponent orientation inside the match

* Preserved valid player-one bye mapping with null opponent

* Deliberately did not equate `KnockoutDuelSnapshot.hasBye` with `KnockoutMatch.isBye`

* Preserved existing optional/default duel projection values where compatible with the domain model

* Added shared backend repository GET decoding flow through `_get`

* Preserved backend API failure conversion through `DomainErrorMapper`

* Converted malformed DTO/domain read payloads into typed malformed-payload repository errors

* Prevented read failures from silently reconstructing tournament state locally

* Preserved Session 41 `registerPlayer` implementation unchanged

* Preserved registration:

  * empty request body
  * caller-owned idempotency
  * backend-authenticated identity
  * backend tournament authority
  * backend GP authority
  * authoritative result projections

* Preserved disconnected backend operations:

  * `submitKnockoutRun`
  * `closeRegistration`
  * `startTournament`
  * `settleCurrentRound`

* Confirmed disconnected mutations still fail before HTTP

* Preserved server/internal ownership of:

  * bracket advancement
  * bye progression
  * repechage
  * tournament completion
  * champion persistence
  * records writes
  * Hall of Fame writes

* Expanded backend repository tests for all connected reads

* Added tests proving self-projection requests send no identity query parameters

* Added tests for valid no-entry and no-duel responses

* Added malformed backend read response tests

* Added DTO tests for contradictory player-status states

* Added DTO tests for duel snapshot consistency

* Added DTO tests for both player-one and player-two orientation

* Added DTO tests for player/opponent score mismatch

* Added DTO tests for player/opponent run-count mismatch

* Added valid bye projection test

* Manual repository-test review identified an inconsistent fixture:

  * tournament round used round 1
  * embedded match used round 2

* Corrected the test fixture to derive tournament round number from `_match().roundNumber`

* Strengthened malformed player-status repository tests to require:

  * `RepositoryDomainException`
  * `ApiErrorCode.malformedPayload`

* Reviewed centralized `ApiContract`

* Confirmed all Knockout read paths are centralized

* Confirmed only register/login/refresh remain public authentication paths

* Reviewed `RepositoryFactory`

* Confirmed mock runtime still creates `MockKnockoutRepository`

* Confirmed backend runtime creates `BackendKnockoutRepository`

* Confirmed Auth, League, and Knockout backend repositories share the injected backend client

* Confirmed backend dependency/session validation remains unchanged

* Confirmed disconnected lifecycle behavior remains covered by repository-factory regression testing

* Updated backend documentation to reflect connected Knockout reads

---

### 📁 Files Changed

Production:

* `lib/core/backend/api_contract.dart`
* `lib/features/knockout/data/backend/backend_knockout_repository.dart`
* `lib/features/knockout/data/dto/knockout_read_dtos.dart`

Tests:

* `test/core/repositories/repository_factory_test.dart`
* `test/features/knockout/data/backend/backend_knockout_repository_test.dart`
* `test/features/knockout/data/dto/knockout_read_dtos_test.dart`

Documentation:

* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Persistence_Map.md`

Final status documentation:

* `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Knockout backend reads are now connected
* Mock repositories remain the default application runtime
* Backend runtime remains opt-in only
* Backend identity remains authoritative for player-specific Knockout reads
* Caller-provided player IDs are not used as backend identity authority for authenticated self-projection endpoints
* Caller-provided tournament IDs are not used to override the backend current-tournament projection
* Current tournament state is consumed directly from the backend
* Current tournament entry state is consumed directly from the backend
* Player tournament status is consumed directly from the backend
* Active duel state is consumed directly from the backend
* Player records are consumed directly from the backend
* Tournament history is consumed directly from the backend
* Hall of Fame is consumed directly from the backend
* UI/repositories do not reconstruct backend-authoritative Knockout progression
* Read failures do not create mutation ambiguity
* Reads do not require idempotency keys
* Automatic read retries were not introduced
* Valid no-entry state is distinct from malformed entry payload
* Valid no-active-duel state is distinct from malformed duel payload
* DTOs reject internally contradictory active-duel projections
* Active duel status requires a valid duel snapshot
* Duel snapshot player must exist in the embedded match
* Duel snapshot opponent must match the opposite embedded match participant
* Duel score projections must match embedded match orientation
* Duel run-count projections must match embedded match orientation
* `hasBye` and `KnockoutMatch.isBye` remain distinct concepts unless future backend contract work explicitly unifies them
* Session 41 registration behavior remains unchanged
* Registration remains the only connected Knockout backend mutation
* Registration continues to use caller-owned opaque idempotency
* Registration ambiguous failures continue to preserve the pending mutation key
* Registration definitive outcomes continue to clear the pending mutation key
* Knockout run submission remains disconnected
* Knockout run submission will be addressed in its own dedicated session
* Tournament close remains disconnected
* Tournament start remains disconnected
* Round settlement remains disconnected
* Bracket progression remains server/internal
* Bye progression remains server/internal
* Repechage remains server/internal
* Tournament completion remains server/internal
* Champion persistence remains server/internal
* Knockout records writes remain server/internal
* Hall of Fame writes remain server/internal
* Existing League backend integration remains unchanged
* Existing League entry idempotency remains unchanged
* Existing League run-submission idempotency remains unchanged
* League settlement remains disconnected
* Authentication/session behavior remains unchanged
* Purchase and Ads behavior remain unchanged
* No gameplay behavior changed
* No Knockout tournament rules changed
* No PostgreSQL implementation was introduced
* No backend application server implementation was introduced
* Real backend end-to-end Knockout read validation remains dependent on actual server endpoints
* Simulator testing in mock runtime adds little Session 42-specific value beyond existing regression coverage
* Backend read integration is currently validated primarily through repository, DTO, presentation, and factory tests

---

### 🧪 Validation

* [x] `knockout_read_dtos.dart` manually reviewed
* [x] Initial DTO implementation approved provisionally
* [x] Duel snapshot consistency hardening opportunity identified
* [x] Narrow DTO consistency correction applied
* [x] Corrected DTO implementation manually re-reviewed
* [x] `knockout_read_dtos_test.dart` manually reviewed
* [x] Player participation consistency validated
* [x] Opponent consistency validated
* [x] Player-one orientation validated
* [x] Player-two orientation validated
* [x] Player score consistency validated
* [x] Opponent score consistency validated
* [x] Player run-count consistency validated
* [x] Opponent run-count consistency validated
* [x] Valid bye projection validated
* [x] Player-status duel consistency validated
* [x] `backend_knockout_repository.dart` manually reviewed and approved
* [x] Current tournament backend path validated
* [x] Current entry backend path validated
* [x] Player status backend path validated
* [x] Active duel backend path validated
* [x] Player records backend path validated
* [x] Player history backend path validated
* [x] Hall of Fame backend path validated
* [x] Authenticated self-projection semantics validated
* [x] Caller player-ID authority exclusion validated
* [x] Caller tournament-ID authority exclusion validated
* [x] Valid no-entry behavior validated
* [x] Valid no-active-duel behavior validated
* [x] API error mapping validated
* [x] Malformed read payload mapping validated
* [x] Session 41 registration preservation validated
* [x] Registration request authority boundary preserved
* [x] Registration idempotency behavior preserved
* [x] Disconnected Knockout run submission validated
* [x] Disconnected lifecycle mutations validated
* [x] No HTTP request from disconnected mutations validated
* [x] `backend_knockout_repository_test.dart` manually reviewed
* [x] Inconsistent round fixture identified during review
* [x] Round fixture corrected
* [x] Player-status malformed assertions strengthened
* [x] Corrected backend repository tests manually approved
* [x] `api_contract.dart` manually reviewed and approved
* [x] `repository_factory_test.dart` manually reviewed and approved
* [x] Mock runtime isolation validated
* [x] Backend Knockout repository wiring validated
* [x] Shared backend-client wiring validated
* [x] Static analysis passed
* [x] Focused Knockout backend repository tests passed
* [x] Focused Knockout DTO tests passed
* [x] Focused Knockout presentation tests passed
* [x] Repository factory tests passed
* [x] Complete Flutter test suite passed
* [x] Whitespace validation passed
* [x] No gameplay behavior changed
* [x] No League behavior changed
* [x] No Knockout tournament rules changed
* [x] No Purchase behavior changed
* [x] No Ads behavior changed

Final automated validation commands included:

```bash
dart format \
  lib/features/knockout/data/dto/knockout_read_dtos.dart \
  test/features/knockout/data/dto/knockout_read_dtos_test.dart \
  test/features/knockout/data/backend/backend_knockout_repository_test.dart

flutter analyze

flutter test \
  test/features/knockout/data/backend/backend_knockout_repository_test.dart

flutter test \
  test/features/knockout/data/dto

flutter test \
  test/features/knockout/presentation

flutter test \
  test/core/repositories/repository_factory_test.dart

flutter test --reporter compact

git diff --check
```

Recorded automated validation results:

* `flutter analyze` — no issues found
* Focused Backend Knockout repository tests — 19 tests passed
* Focused Knockout read DTO tests — 16 tests passed after final hardening
* Knockout DTO test directory — passed
* Focused Knockout presentation tests — 21 tests passed
* Repository factory tests — 7 tests passed
* Complete Flutter test suite — 595 tests passed
* `git diff --check` — no whitespace errors

Manual validation:

* Initial Knockout read DTO implementation manually reviewed
* Duel snapshot consistency gap identified
* Narrow DTO hardening correction applied through Codex
* Corrected DTO implementation manually re-reviewed and approved
* Backend Knockout repository implementation manually reviewed
* Authenticated self-projection semantics confirmed
* Read failure → repository-domain error behavior confirmed
* Session 41 registration mutation confirmed unchanged
* Disconnected mutation boundaries confirmed
* Backend repository tests manually reviewed
* Inconsistent tournament/match round test fixture identified
* Fixture corrected without production-code changes
* Malformed player-status assertions strengthened
* Corrected repository tests manually approved
* Centralized Knockout API contract manually reviewed and approved
* Repository factory regression coverage manually reviewed and approved
* Session 42 approved as technically complete
* No additional production files required review for Session 42 closure

---

### 📌 Next Session

Session 43 — Knockout Backend Run Submission Integration

Planned focus:

* [ ] Review existing `KnockoutRun` domain model and submission contract
* [ ] Review `KnockoutRunDto` and prepared mutation DTOs
* [ ] Define server-authoritative Knockout run validation-claim request
* [ ] Activate `BackendKnockoutRepository.submitKnockoutRun`
* [ ] Connect `POST /api/v1/runs/knockout`
* [ ] Require explicit caller-owned `IdempotencyKey`
* [ ] Prevent player identity from being client authority
* [ ] Prevent client duel eligibility from being authoritative
* [ ] Prevent client score acceptance from being authoritative
* [ ] Preserve server authority over active duel assignment
* [ ] Preserve server authority over current round
* [ ] Preserve server authority over accepted score
* [ ] Preserve server authority over run-count aggregation
* [ ] Preserve server authority over duel score aggregation
* [ ] Define accepted submission response semantics
* [ ] Define idempotent replay response semantics
* [ ] Define definitive rejection response semantics
* [ ] Harden malformed submission-response handling
* [ ] Preserve same idempotency key across ambiguous failures
* [ ] Create new idempotency key only for a new logical run submission
* [ ] Preserve explicit player-controlled retry behavior
* [ ] Do not introduce automatic HTTP retries
* [ ] Integrate pending Knockout run submission retry safely into `GameScreen`
* [ ] Preserve finalized Knockout run claim after ambiguous failure
* [ ] Prevent duplicate submission of the same finalized Knockout run
* [ ] Preserve Session 41 registration idempotency independently
* [ ] Preserve Session 42 backend reads unchanged
* [ ] Keep tournament close/start lifecycle mutations disconnected
* [ ] Keep round settlement disconnected
* [ ] Keep bracket progression server/internal
* [ ] Keep bye progression server/internal
* [ ] Keep repechage server/internal
* [ ] Keep tournament completion server/internal
* [ ] Keep champion persistence server/internal
* [ ] Preserve existing League backend integration unchanged
* [ ] Preserve mock runtime as default
* [ ] Add focused backend Knockout run-submission repository tests
* [ ] Add focused Knockout run mutation DTO tests
* [ ] Add `GameScreen` retry/idempotency lifecycle tests
* [ ] Update backend documentation where run-submission activation changes implementation status

Session boundary:

* Connect Knockout run submission only
* Do not activate tournament close/start mutations
* Do not activate round settlement
* Do not move winner calculation to Flutter
* Do not move bracket advancement to Flutter
* Do not move bye progression to Flutter
* Do not move repechage to Flutter
* Do not persist champion/Hall of Fame state from Flutter
* Do not redesign Knockout scoring rules
* Do not redesign League rules
* Do not introduce automatic HTTP retries
* Do not implement PostgreSQL or backend application server code
* Preserve Session 41 registration mutation
* Preserve Session 42 read integration
* Keep the session narrowly scoped

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ✅ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation
* ✅ Session 38 — League Backend Entry Mutation Integration
* ✅ Session 39 — League Backend Run Submission Integration
* ✅ Session 40 — Knockout Backend Mutation Integration Preparation
* ✅ Session 41 — Knockout Backend Registration Mutation Integration
* ✅ Session 42 — Knockout Backend Read Integration
* ⏳ Session 43 — Knockout Backend Run Submission Integration

---

### 🧭 Current State

Current session: Session 43 — Knockout Backend Run Submission Integration

Status: Ready ⏳

Future session policy:

* Keep sessions narrowly scoped
* Integrate one backend capability group at a time
* Preserve Sessions 36–42 backend architecture and League behavior
* Preserve Session 41 Knockout registration mutation
* Preserve Session 42 Knockout backend reads
* Connect Knockout run submission before any lifecycle/settlement mutations
* Keep authenticated backend identity authoritative
* Do not trust caller-provided competitive identity as authority
* Treat Knockout run submission as a server-validation claim, not a trusted result
* Require caller-owned idempotency for competitive mutations
* Reuse the same run-submission idempotency key only for the same unresolved logical mutation
* Use a new idempotency key for each new finalized run
* Do not automatically retry competitive/economy mutations
* Preserve distinction between read failures and mutation ambiguity
* Preserve finalized client claim state across ambiguous submission failures
* Consume authoritative backend submission results without client-side reconstruction
* Preserve mock repositories as the default runtime
* Keep backend runtime opt-in only
* Preserve League backend read integration
* Preserve League entry mutation integration
* Preserve League run-submission integration
* Keep League settlement server-authoritative and disconnected
* Keep Knockout lifecycle/settlement progression server-authoritative and disconnected
* Keep bracket advancement, bye progression, repechage, tournament completion, champion persistence, records writes, and Hall of Fame writes server/internal
* Preserve no-automatic-retry policy
* Normalize transport/API/DTO failures into domain-facing errors
* Avoid broad refactoring during Knockout run-submission activation
* Preserve existing gameplay behavior except for the minimum submission/retry UI required by Session 43
* Preserve existing League behavior
* Preserve existing Knockout tournament rules
* Add backend-runtime Simulator/end-to-end validation only when the corresponding real backend application-server endpoints exist

---


## 🔄 Session Update

### Session: Session 43 — Knockout Backend Run Submission Integration

### Status:

✅ Completed

---

### 🎯 Objective

Connect Knockout run submission in Flutter backend runtime using the existing Knockout domain/repository contracts and prepared mutation DTOs, without giving the client authority over competitive results. Preserve authenticated server identity, server-side duel eligibility and scoring, caller-owned idempotency, Session 41 registration, Session 42 read integrations, and mock runtime as the default.

Integrate `POST /api/v1/runs/knockout` into `BackendKnockoutRepository.submitKnockoutRun` and the `GameScreen` final-results flow. Make manual recovery safe across two distinct stages: transient tournament/duel context-read failures before constructing a claim, and ambiguous POST outcomes after a claim and idempotency key have been fixed.

Tournament close/start, round settlement, bracket/bye/repechage advancement, champion persistence, records writes and Hall of Fame writes remain server/internal or disconnected. No real backend server, PostgreSQL persistence, complete anti-cheat enforcement, offline queue or durable process-restart recovery was implemented.

---

### 📦 Deliverables

* [x] Existing Knockout run domain model, backend repository and mutation contracts reviewed
* [x] `BackendKnockoutRepository.submitKnockoutRun` connected
* [x] `POST /api/v1/runs/knockout` connected through centralized `ApiContract`
* [x] Explicit caller-owned `Idempotency-Key` required before HTTP
* [x] Knockout run claim contains run ID, tournament ID, round number, match ID, start/completion timestamps, claimed final PP and `runMode: knockout`
* [x] Client player ID excluded from authoritative POST payload
* [x] Server remains authoritative for authenticated identity, eligibility, final score, run aggregation and duel results
* [x] Accepted and `idempotentReplay` responses resolve the existing `Future<bool>` repository contract
* [x] Definitive rejected submissions retain machine-readable rejection reasons
* [x] Contradictory accepted/replay `runId`, `matchId` or `roundNumber` mapped to `malformedPayload`
* [x] Server-owned `playerId` and potentially corrected accepted score not compared to untrusted client values
* [x] Structurally invalid claims and missing idempotency keys rejected before transport
* [x] Backend/API failures mapped to domain-facing exceptions
* [x] No automatic HTTP retry introduced
* [x] GameScreen freezes logical run ID, player ID, score, start time and completion time before asynchronous context reads
* [x] Current tournament and active duel read to associate a finalized run with its current Knockout context
* [x] Transient tournament/duel read failures keep frozen run information for manual retry
* [x] Claim and idempotency key created only after valid tournament/duel context is resolved
* [x] Ambiguous POST outcomes retain the identical `KnockoutRun` object and `IdempotencyKey`
* [x] POST retry does not re-read tournament or duel context
* [x] Manual retry covers network, timeout, server, malformed-response and unexpected-response failures
* [x] Definitive no-active-duel and bye cases do not submit a run
* [x] Definitive submission outcomes clear pending retry state
* [x] Restart blocked during context resolution, active submission and unresolved retryable failures
* [x] Repeated retry callbacks cannot trigger concurrent submissions
* [x] Stale asynchronous callbacks and completions after widget disposal are guarded
* [x] New finalized runs receive distinct logical identity and key
* [x] League weekly-run request uses the injected clock for season selection
* [x] Session 41 registration mutation and its independent idempotency preserved
* [x] Session 42 Knockout read integration preserved
* [x] Mock Knockout behavior and default mock runtime preserved
* [x] Existing League backend entry and run submission preserved
* [x] Authentication/session and Purchase/Ads behavior preserved
* [x] No server/internal Knockout lifecycle mutation activated
* [x] No PostgreSQL or backend application server implementation introduced
* [x] Focused Knockout backend repository tests expanded
* [x] GameScreen widget recovery/idempotency tests expanded
* [x] League screen test records and verifies requested `LeagueSeasonId`
* [x] `docs/API_Plan.md` updated and two stale historical references corrected
* [x] `docs/Architecture.md` updated
* [x] `docs/Persistence_Map.md` updated
* [x] Manual review of nine affected production, test and documentation files completed
* [x] `flutter analyze` reported clean by Codex
* [x] Full Flutter suite reported 638 passing tests by Codex
* [x] UTC full Flutter suite reported 638 passing tests by Codex
* [x] Formatting and whitespace checks reported passing by Codex

---

### 🛠️ Work Done

* Activated the previously prepared Knockout run mutation in `BackendKnockoutRepository` with the centralized `/api/v1/runs/knockout` endpoint.

* Preserved authenticated identity as backend authority. The serialized request contains the Knockout run's structural claim (`runId`, `tournamentId`, `roundNumber`, `matchId`, `runStartedAt`, `runCompletedAt`, `claimedFinalPrecisionPoints`, `runMode`) but not `playerId`, client-owned duel results or other competitive projections.

* Required caller-supplied `IdempotencyKey` and valid structural run context before transport. The backend repository neither creates a key nor performs automatic retries.

* Decoded `accepted`, `idempotentReplay` and `rejected` responses. Definitive rejection maps to a typed domain error with `rejectionCode`; accepted and replay responses return `true` after validating the submitted run/match/round association.

* Added defensive checks rejecting any accepted/replayed run whose `id`, `matchId`, or `roundNumber` contradict the POST claim. Contradictions become `ApiErrorCode.malformedPayload` without equating the client-supplied identity/score with authoritative server data.

* Added a finalized Knockout run snapshot in GameScreen containing logical ID, player ID, final score, start time and completion time. The snapshot is frozen before the asynchronous tournament/duel reads.

* Introduced two-phase explicit recovery:
  * **Read/context stage:** when current tournament or active-duel reads fail temporarily, retain the frozen snapshot; retry reads on the player's action.
  * **POST stage:** after valid context produces `KnockoutRun` and `IdempotencyKey`, ambiguous outcomes retain and resubmit that exact claim/key, without re-reading context or changing its match association.

* Protected finalization against duplicated submissions, repeated button callbacks, stale completions and asynchronous results after disposal. Prevented restarting a run while a Knockout submission remains active or unresolved.

* Treated no active duel and bye as definitive non-submission outcomes. Synchronous and asynchronous repository exceptions follow the appropriate classification and final-results UI behavior.

* Kept existing Knockout registration keys independent of run-submission keys, kept reads intact, and retained server/internal ownership of lifecycle, settlement and advancement.

* Fixed the League screen's weekly-run season lookup to use `(widget.now ?? DateTime.now)()` consistently with its displayed settlement calculation; recorded `LeagueSeasonId` calls in the fake repository and asserted a fixed-week request.

* Expanded `widget_test.dart` to cover context reads that complete after disposal; 10 read-failure permutations (tournament/duel × five retryable error codes); frozen snapshot preservation when clock time changes; no-duel/bye cases; asynchronous and synchronous rejection; explicit retry of an identical POST claim/key; repeated callbacks; and distinct keys for subsequent runs.

* Expanded `backend_knockout_repository_test.dart` to verify outbound JSON, mandatory key, the absence of authoritative player identity, accepted and replay semantics, six mismatched association combinations, rejection taxonomy, malformed responses, invalid claims and no automatic retry.

* Updated `docs/API_Plan.md`, `docs/Architecture.md`, and `docs/Persistence_Map.md` with the connected mutation, two-stage recovery, server-authority boundaries and remaining persistence limitations. Corrected two outdated future-tense references in `API_Plan.md` after final manual review.

---

### 📁 Files Changed

Production:

* `lib/features/game/game_screen.dart`
* `lib/features/knockout/data/backend/backend_knockout_repository.dart`
* `lib/features/league/presentation/screens/league_home_screen.dart`

Tests:

* `test/widget_test.dart`
* `test/features/knockout/data/backend/backend_knockout_repository_test.dart`
* `test/features/league/presentation/screens/league_home_screen_test.dart`

Documentation:

* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Persistence_Map.md`

Final status documentation:

* `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Knockout run submission is connected **in the Flutter backend client**, not in a deployed backend server.
* Mock repositories remain the default; backend runtime is opt-in.
* The current POST provides structural claim context, **not complete validation evidence**. Server-side anti-cheat and authoritative run verification remain to be implemented.
* Tournament, round and match identifiers in the client payload are claims; server must validate their eligibility and association.
* Backend owns accepted player identity and score, including score corrections; client validates only the accepted/replayed run association required by the current contract.
* A transient tournament or duel read failure occurs **before** a submission/key exists; the frozen snapshot is used to retry context resolution.
* An ambiguous POST failure occurs **after** the claim/key exists; subsequent attempts must reuse both exactly, without reading the latest tournament/duel again.
* No automatic HTTP retries are permitted for competitive/economy mutations.
* Valid no-duel and bye states result in no submission, not a retryable error.
* A malformed response after the POST is ambiguous and therefore eligible for explicit same-key retry.
* Run recovery is currently **memory-only** in `GameScreen`; pending attempts can be lost on widget/process restart. Persistent recovery and offline queue are deferred.
* Backend storage of idempotency records, request fingerprints and atomic persistence is deferred to the future server.
* Knockout registration behavior remains connected and unchanged; its keys are independent of run-submission keys.
* All Session 42 backend reads remain connected.
* Tournament close/start, round settlement, bracket advancement, bye progression, repechage, champion persistence, records and Hall of Fame writes remain server-only/disconnected.
* League settlement remains disconnected; existing League backend mutations remain intact.
* League uses an injected clock consistently for weekly-run requests and settlement display in the reviewed screen, but separate clock samples can still straddle a week boundary.
* **Known deferred Lisbon DST issue:** fixed-duration week arithmetic may shift the displayed local Sunday settlement time during a timezone transition week. Deterministic widget tests do not fix this.
* No actual backend server, PostgreSQL schema, database migration, production backend integration or live Simulator end-to-end validation is claimed.
* No game scoring, Knockout tournament rules, purchases or ads were redesigned in this session.
* Reported automated checks come from Codex execution; our manual review covered the supplied files rather than independently running the local Flutter project.

---

### 🧪 Validation

* [x] `game_screen.dart` manually reviewed and approved after robustness correction
* [x] `backend_knockout_repository.dart` manually reviewed and approved after response-association correction
* [x] `widget_test.dart` manually reviewed and approved
* [x] `backend_knockout_repository_test.dart` manually reviewed and approved
* [x] `league_home_screen.dart` manually reviewed and approved
* [x] `league_home_screen_test.dart` manually reviewed and approved
* [x] `docs/API_Plan.md` manually reviewed; two historical references corrected and re-reviewed
* [x] `docs/Architecture.md` manually reviewed and approved
* [x] `docs/Persistence_Map.md` manually reviewed and approved
* [x] Verified snapshot identity, player, PP and timestamps stay fixed across read failures
* [x] Verified retries after ambiguous POST reuse the same run/key without additional reads
* [x] Verified duplicate retry callback protection and restart gating
* [x] Verified stale read completions after disposal cannot submit
* [x] Verified valid no-duel and bye behavior
* [x] Verified synchronous/async definitive rejection handling
* [x] Verified accepted/replay association matching for `runId`, `matchId` and `roundNumber`
* [x] Verified malformed association error mapping
* [x] Verified claim omits player identity as authority
* [x] Verified injected League clock determines requested season
* [x] `flutter analyze` reported successful by Codex
* [x] Normal-timezone full test suite reported successful by Codex
* [x] UTC full test suite reported successful by Codex
* [x] Formatting and whitespace checks reported successful by Codex

Final automated validation commands **reported by Codex**:

```bash
flutter analyze
flutter test --reporter compact
env TZ=UTC flutter test --reporter compact
git diff --check
```

Recorded automated validation results (from Codex report):

* `flutter analyze` — no issues found
* `flutter test --reporter compact` — **638 tests passed**
* `env TZ=UTC flutter test --reporter compact` — **638 tests passed**
* `git diff --check` — no whitespace errors reported before the final documentation-only cleanup
* Formatting checks — passed, per Codex report
* No new Flutter test execution was required for the last wording-only update to `API_Plan.md`

Manual validation:

* Nine changed production/test/documentation files reviewed individually and approved
* Response association and retry robustness issues corrected during review
* League injected-clock regression coverage verified
* Two stale historical references in `API_Plan.md` corrected and manually confirmed
* No additional production-code corrections identified after final review
* Session 43 accepted as technically complete

---

### 📌 Next Session

**Proposed:** Session 44 — Backend Server Foundation + Integration Readiness

Planned focus (to confirm when opening the next session):

* [ ] Review `Backend_Plan.md`, `Anti_Cheat_Plan.md`, `API_Plan.md` and current server-readiness assumptions
* [ ] Decide the first narrowly scoped implementation slice for the actual backend application server
* [ ] Prepare a reachable development/test backend environment and PostgreSQL integration plan
* [ ] Define server-side authenticated identity, idempotency persistence and request fingerprinting responsibilities
* [ ] Preserve the existing REST envelope, paths and DTO contracts, identifying any mismatches before server implementation
* [ ] Plan server-authoritative run validation evidence rather than accepting client PP claims as trusted results
* [ ] Decide the implementation/test order for auth, League and Knockout endpoints
* [ ] Plan deterministic integration tests with a real server or controlled test server
* [ ] Keep mock runtime as the default and retain all existing client behavior
* [ ] Keep lifecycle, settlement and anti-cheat changes separate until their server foundations are ready

Session boundary:

* The exact Session 44 scope is **proposed**, not an approved implementation task
* Do not silently add Flutter gameplay or Knockout rule changes
* Do not move settlement, winner decisions or bracket advancement into Flutter
* Do not treat current DTO checks as complete anti-cheat
* Do not enable automatic mutation retries
* Keep sessions incremental and independently testable

---

### 📊 Progress Update

* ✅ Session 1 — Initial setup
* ✅ Session 2 — Base structure and documentation
* ✅ Session 3 — Game base rendering
* ✅ Session 4 — Collision and validation
* ✅ Session 5 — Level system
* ✅ Session 6 — Run Points (superseded)
* ✅ Session 7 — Lives system (superseded)
* ✅ Session 8 — Precision Points
* ✅ Session 9 — Registration/Login
* ✅ Session 10 — GP System
* ✅ Session 11 — Purchases
* ✅ Session 12 — Ads
* ✅ Session 12.1 — RP Target Bonus + Reward Summary Flow
* ✅ Session 13 — League Structure
* ✅ Session 14 — Weekly League Entry + Runtime Integration
* ✅ Session 15 — Weekly League Scoring + Ranking UI
* ✅ Session 16 — Weekly League History + Personal Records
* ✅ Session 16.1 — Gameplay Simplification + PP Tier System
* ✅ Session 17 — Promotion / Relegation Runtime + Weekly Settlement Flow
* ✅ Session 18 — Last Division Expansion + League Re-entry Flow
* ✅ Session 19 — League Polish + Edge Case Hardening
* ✅ Session 20 — Knockout Foundation + Tournament Lifecycle
* ✅ Session 21 — Active Knockout Runtime + Duel Progression
* ✅ Session 22 — Knockout Duel UI Polish + Player Tournament Status
* ✅ Session 23 — Knockout Tournament History + Records
* ✅ Session 24 — Knockout Hall of Fame + Player Knockout Stats Polish
* ✅ Session 25 — Competitive Profile + Knockout Statistics Polish
* ✅ Session 26 — Backend Foundation + Data Persistence Planning
* ✅ Session 27 — Backend Repository Contracts Preparation
* ✅ Session 28 — Backend Integration Layer + Repository Wiring Preparation
* ✅ Session 29 — Backend API Contracts + Serialization Hardening
* ✅ Session 30 — Backend Networking Client Preparation
* ✅ Session 31 — Backend Authentication Integration
* ✅ Session 32 — Secure Session Persistence + Refresh Token Policy
* ✅ Session 33 — Authentication Session Startup Flow Verification
* ✅ Session 34 — Authentication Logout + Session Lifecycle Hardening
* ✅ Session 35 — Authentication Lifecycle Final Review + Backend Integration Readiness
* ✅ Session 36 — League Backend Integration Foundation
* ✅ Session 37 — League Backend Mutation Contract Design + Idempotency Preparation
* ✅ Session 38 — League Backend Entry Mutation Integration
* ✅ Session 39 — League Backend Run Submission Integration
* ✅ Session 40 — Knockout Backend Mutation Integration Preparation
* ✅ Session 41 — Knockout Backend Registration Mutation Integration
* ✅ Session 42 — Knockout Backend Read Integration
* ✅ Session 43 — Knockout Backend Run Submission Integration

* ⏳ Session 44 — Backend Server Foundation + Integration Readiness (proposed)

---

### 🧭 Current State

Last completed session: **Session 43 — Knockout Backend Run Submission Integration**

Status: **Completed ✅**

Next proposed session: **Session 44 — Backend Server Foundation + Integration Readiness**

Future session policy:

* Keep work narrowly scoped, with explicit review before each new integration slice
* Preserve the connected Auth, League and Knockout client backend integrations from Sessions 31–43
* Preserve mock repositories as the default runtime; backend remains opt-in
* Keep the real backend server authoritative for authentication, GP, tournament and League state, scores, validation and settlement
* Treat run-submission payloads as untrusted claims, never as confirmed competitive results
* Use caller-owned idempotency keys and require server-side atomic persistence and replay before production use
* Never introduce automatic retries for competitive/economy mutations without an explicitly safe contract
* Preserve two-stage manual recovery in Flutter; plan durable pending-submission recovery separately
* Keep Knockout registration idempotency independent of run submissions
* Keep tournament lifecycle, bracket advancement, bye progression, repechage, settlement, champion, records and Hall of Fame writes server/internal
* Keep League settlement server-authoritative and disconnected from ordinary Flutter mutations
* Address Europe/Lisbon DST transition-week correctness before production scheduling
* Plan complete validation evidence and server-side anti-cheat before real competitive scoring is trusted
* Require backend-integrated/Simulator end-to-end tests only after compatible reachable server endpoints exist
* Preserve existing gameplay rules, League rules, Knockout rules, Purchase and Ads behavior unless explicitly scoped

---

## 🔄 Session Update

### Session: Session 44 — Backend Server Foundation + Integration Readiness

### Status:

✅ Completed

---

### 🎯 Objective

Implement the first real Stoppy backend application server using Node.js, TypeScript, Fastify and PostgreSQL, establishing an independently testable server foundation compatible with the existing Flutter REST API contracts.

Introduce environment validation, HTTP lifecycle management, PostgreSQL connection pooling, transactional database migrations, operational health/readiness endpoints, standardized API error handling, and reproducible local development infrastructure.

Preserve all existing Flutter authentication, League, Knockout, gameplay, economy and repository behavior.

Production authentication, competitive mutations, server-authoritative run validation, settlement, anti-cheat enforcement and business-data persistence remain outside this session.

---

### 📦 Deliverables

* [x] Isolated `backend/` application created
* [x] Node.js 24 backend runtime established
* [x] TypeScript backend configuration implemented
* [x] Fastify HTTP server implemented
* [x] PostgreSQL integration using `pg` implemented
* [x] Backend package management and build scripts configured
* [x] Development and production configuration prepared
* [x] Environment variable validation implemented
* [x] PostgreSQL URL validation implemented
* [x] Production PostgreSQL TLS enforcement implemented
* [x] Connection-string SSL override protection implemented
* [x] PostgreSQL connection pool abstraction implemented
* [x] Bounded connection pool and request/query timeouts implemented
* [x] Database connectivity verification implemented
* [x] `GET /api/v1/health` liveness endpoint implemented
* [x] `GET /api/v1/ready` database readiness endpoint implemented
* [x] Standardized API success/error envelopes preserved
* [x] Centralized HTTP error handling implemented
* [x] Safe handling of unknown routes implemented
* [x] Safe logging and resource limits implemented
* [x] Startup database connectivity validation implemented
* [x] Graceful shutdown and resource cleanup implemented
* [x] PostgreSQL migration infrastructure implemented
* [x] Consecutive numbered SQL migration validation implemented
* [x] SHA-256 migration checksum verification implemented
* [x] Migration version ledger implemented
* [x] Transaction-scoped PostgreSQL advisory locking implemented
* [x] Transactional migration execution implemented
* [x] Duplicate migration execution protection implemented
* [x] Migration history mismatch detection implemented
* [x] Defensive migration input validation implemented
* [x] Immutable validated migration execution snapshot implemented
* [x] Separate bounded migration query timeout policy implemented
* [x] Ambiguous transaction failure handling hardened
* [x] Failed BEGIN/COMMIT connection-discard handling implemented
* [x] Rollback failure connection-discard protection implemented
* [x] Repeated shutdown signal handling hardened
* [x] Shutdown safety deadline behavior corrected
* [x] Local PostgreSQL setup documentation created
* [x] Docker Compose development configuration prepared
* [x] Initial infrastructure-only SQL migration created
* [x] Backend unit tests implemented and expanded
* [x] PostgreSQL integration tests implemented
* [x] Real HTTP lifecycle and draining tests implemented
* [x] Backend architecture documentation updated
* [x] API documentation updated
* [x] Persistence documentation updated
* [x] Backend README created and updated
* [x] Flutter mock runtime preserved
* [x] Existing Flutter backend contracts preserved
* [x] No Flutter gameplay or competitive rules changed
* [x] Final targeted robustness audit completed
* [x] `npm run typecheck` passed
* [x] `npm run build` passed
* [x] `npm test` passed — 24 tests
* [x] PostgreSQL integration tests passed — 2 tests
* [x] `flutter analyze` passed
* [x] `flutter test` passed — 638 tests
* [x] `git diff --check` passed

---

### 🛠️ Work Done

* Created an isolated backend application under `backend/` using Node.js 24, TypeScript and Fastify.

* Introduced backend project configuration:
  * `package.json` and `package-lock.json`
  * `tsconfig.json`
  * `tsconfig.build.json`
  * `.env.example`
  * `.gitignore`
  * Development, build, validation and testing scripts

* Implemented backend environment configuration through `config.ts`:
  * Explicit development, test and production environments
  * HTTP host and port validation
  * Log level validation
  * PostgreSQL connection URL validation
  * Database TLS configuration validation
  * Mandatory verified TLS for production
  * Rejection of SSL connection-string overrides
  * Configuration errors that avoid exposing database credentials
  * Immutable configuration object

* Implemented PostgreSQL infrastructure through `database.ts`:
  * Database abstraction supporting dependency injection
  * Query and transactional connection interfaces
  * PostgreSQL connection pooling
  * Maximum pool size of five connections
  * Connection timeout of three seconds
  * Idle connection timeout of ten seconds
  * Normal API statement timeout of five seconds
  * Normal API client query timeout of six seconds
  * PostgreSQL connectivity check
  * Idle connection error handling
  * Explicit pool shutdown

* Implemented the Fastify application and standardized HTTP behavior:
  * Versioned API prefix `/api/v1`
  * Liveness endpoint `GET /api/v1/health`
  * Database readiness endpoint `GET /api/v1/ready`
  * Existing `success/data` response envelope
  * Existing `success:false/error` failure envelope
  * Centralized error handling
  * Safe 404 responses for unknown endpoints
  * Bounded request resources and timeouts
  * Safe logging behavior

* Implemented application startup and lifecycle handling:
  * PostgreSQL connectivity verification before accepting requests
  * Fail-fast startup behavior
  * Separation of liveness and readiness
  * Safe application cleanup after startup failure
  * Fastify shutdown handling
  * PostgreSQL resource cleanup
  * SIGINT/SIGTERM handling
  * In-flight HTTP request draining
  * Protection against duplicate shutdown execution

* Created SQL migration infrastructure:
  * Numbered SQL files
  * Three-digit consecutive migration versions
  * Deterministic migration ordering
  * SHA-256 checksums
  * PostgreSQL migration ledger
  * Transaction-scoped advisory lock
  * Transactional migration execution
  * Applied-history and checksum verification
  * Idempotent migration command execution

* Created the first migration:
  * `migrations/001_runtime_foundation.sql`
  * Infrastructure namespace and migration tracking only
  * No player accounts, competitive entities or economy tables introduced

* Performed a focused robustness audit and implemented corrections:
  * `runMigrations()` now validates migration input independently
  * Invalid, duplicated or incorrectly ordered migration versions are rejected before connecting
  * Migration SQL and checksum inputs are validated
  * The validated migration list is snapshotted before execution
  * Migration CLI now uses a 120-second statement timeout and 125-second client query timeout
  * Normal API timeout configuration remains unchanged
  * Failed BEGIN or COMMIT operations cause the connection to be discarded
  * Failed rollback operations also cause connection disposal
  * No automatic replay is performed after uncertain COMMIT outcomes
  * Shutdown safety deadline remains active after a close rejection
  * Repeated termination signals trigger cleanup only once

* Reviewed existing PostgreSQL TLS safeguards:
  * Production verified TLS requirement preserved
  * SSL URL override rejection preserved
  * Default hostname verification preserved
  * No unnecessary TLS configuration changes introduced

* Created deterministic backend tests covering:
  * Environment validation
  * PostgreSQL TLS requirements
  * HTTP health/readiness responses
  * API error envelopes
  * Unknown HTTP routes
  * Migration numbering and checksums
  * Invalid migration sequences
  * Immutable migration snapshots
  * Transaction failures
  * Connection disposal behavior
  * Query timeout profiles
  * Startup failure cleanup
  * Repeated shutdown signals
  * Failed/stalled shutdown
  * In-flight HTTP request draining

* Created PostgreSQL integration tests covering migration/database behavior with a local PostgreSQL instance.

* Verified migration execution:
  * First execution applied one migration
  * Second execution applied zero migrations
  * No duplicate migration application occurred

* Updated backend documentation:
  * `docs/Backend_Plan.md`
  * `docs/API_Plan.md`
  * `docs/Architecture.md`
  * `docs/Persistence_Map.md`
  * `backend/README.md`

* Preserved all existing Flutter behavior and repository contracts.

---

### 📁 Files Changed

Backend configuration and infrastructure:

* `backend/.env.example`
* `backend/.gitignore`
* `backend/README.md`
* `backend/compose.yaml`
* `backend/package.json`
* `backend/package-lock.json`
* `backend/tsconfig.json`
* `backend/tsconfig.build.json`

Backend migrations:

* `backend/migrations/001_runtime_foundation.sql`

Backend production code:

* `backend/src/api_error.ts`
* `backend/src/app.ts`
* `backend/src/config.ts`
* `backend/src/database.ts`
* `backend/src/lifecycle.ts`
* `backend/src/main.ts`
* `backend/src/migrate.ts`
* `backend/src/migrations.ts`

Backend tests:

* `backend/test/app.test.ts`
* `backend/test/config.test.ts`
* `backend/test/fakes.ts`
* `backend/test/migrations.test.ts`
* `backend/test/integration/postgres.test.ts`

Documentation:

* `docs/Backend_Plan.md`
* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Persistence_Map.md`

Final status documentation:

* `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Node.js 24, TypeScript, Fastify and PostgreSQL form the initial real backend server foundation.
* The backend is isolated from the Flutter application within `backend/`.
* PostgreSQL is accessed through `pg` and an explicit database abstraction.
* Database migrations are versioned, transactional and checksum-protected.
* Advisory locks serialize concurrent migration execution.
* Migration files are trusted deployment assets, not externally submitted SQL.
* Applied migrations must not be silently modified or reordered.
* Migration history mismatches cause explicit failure.
* Normal API queries and migrations have separate bounded timeout policies.
* Timeout budgets are per query, not a global migration execution deadline.
* Uncertain COMMIT results must be investigated through the migration ledger before an explicit rerun.
* Automatic migration replay after an uncertain COMMIT is not permitted.
* PostgreSQL connections with uncertain transaction state must be discarded.
* Backend startup requires PostgreSQL connectivity.
* Liveness and readiness have separate operational responsibilities.
* Readiness currently verifies database connectivity, not database schema compatibility.
* The health endpoint does not establish that competitive backend functionality is available.
* Verified PostgreSQL TLS is mandatory in production configuration.
* No live production PostgreSQL TLS handshake was tested.
* Local PostgreSQL integration tests were performed without Docker.
* Docker Compose configuration was prepared but not executed because Docker was unavailable.
* Backend authentication, account persistence, JWT issuance, refresh sessions and logout remain unimplemented server-side.
* Existing Flutter authentication contracts remain unchanged.
* League backend mutations remain implemented on the Flutter client side only.
* Knockout backend mutations and read endpoints remain implemented on the Flutter client side only.
* The real server does not yet implement League or Knockout business endpoints.
* Competitive run submissions must not trust client-submitted scores.
* Server-authoritative PP validation and anti-cheat remain future requirements.
* Server-side mutation idempotency persistence and request fingerprinting remain unimplemented.
* League settlement remains server-owned and unimplemented in the real backend.
* Knockout lifecycle, settlement, advancement and Hall of Fame persistence remain unimplemented in the real backend.
* No player, League, Knockout, GP, purchase or competitive persistence tables were created.
* Flutter mock repositories remain the default runtime.
* Backend runtime remains opt-in and is not yet suitable for complete end-to-end gameplay.
* Existing Flutter gameplay, scoring, League, Knockout, ads and purchase rules were preserved.
* Production deployment requires HTTPS ingress, rate limiting and deployment configuration.
* No separate backend lint tool is currently configured.
* No production deployment or live Simulator backend integration was performed.
* Automated validation results were reported by Codex; manual review covered the selected backend infrastructure files.
* No commit or push was performed during implementation or audit.

---

### 🧪 Validation

* [x] `migrations.ts` manually reviewed
* [x] `database.ts` manually reviewed
* [x] `config.ts` manually reviewed
* [x] `lifecycle.ts` manually reviewed
* [x] Migration validation weakness identified and corrected
* [x] Migration timeout separation implemented
* [x] Ambiguous COMMIT handling corrected
* [x] Failed rollback connection disposal validated
* [x] Graceful shutdown robustness corrected
* [x] Startup failure cleanup validated
* [x] Database pool closure validation completed
* [x] Repeated termination signal handling validated
* [x] Real in-flight HTTP draining validated
* [x] PostgreSQL TLS configuration reviewed
* [x] Environment validation tests passed
* [x] Migration integrity tests passed
* [x] Transaction failure tests passed
* [x] HTTP lifecycle tests passed
* [x] Real PostgreSQL integration tests passed
* [x] Migration execution and repeat execution validated
* [x] HTTP health endpoint returned 200
* [x] Database readiness endpoint returned 200 when PostgreSQL was available
* [x] Database readiness endpoint returned safe 503 during outage
* [x] Unknown feature endpoint returned envelope-wrapped 404
* [x] Backend typecheck passed
* [x] Backend build passed
* [x] Backend unit test suite passed — 24 tests
* [x] PostgreSQL integration test suite passed — 2 tests
* [x] `flutter analyze` passed
* [x] Full Flutter test suite passed — 638 tests
* [x] `git diff --check` passed

Final automated validation commands reported by Codex:

```bash
cd backend
npm run typecheck
npm run build
npm test
env NODE_ENV=test TEST_DATABASE_URL=postgresql://stoppy@127.0.0.1:55444/stoppy_audit_test npm run test:integration
```

Flutter and repository validation:

```bash
flutter analyze
flutter test
git diff --check
```

Recorded automated validation results:

* `npm run typecheck` — passed
* `npm run build` — passed
* `npm test` — **24 tests passed**
* PostgreSQL integration — **2 tests passed**
* `flutter analyze` — no issues
* `flutter test` — **638 tests passed**
* `git diff --check` — passed

Manual validation:

* Four core backend infrastructure files reviewed individually.
* Migration sequencing, transaction handling, database configuration and lifecycle concerns identified.
* Targeted corrective audit requested and completed.
* All identified robustness corrections reported implemented.
* Existing startup, connection cleanup and PostgreSQL TLS protections confirmed sufficient by Codex audit.
* No further production-code corrections required for the agreed Session 44 scope.
* No Simulator end-to-end test required because no new Flutter-facing functionality was introduced.
* Session 44 accepted as technically complete.

---

### 📌 Next Session

**Proposed:** Session 45 — Backend Authentication + PostgreSQL Account/Session Persistence

Planned focus (to confirm when opening the next session):

* [ ] Review the existing Flutter authentication contracts from Sessions 31–35
* [ ] Review current backend authentication DTOs and API schemas
* [ ] Define the first server-side authentication implementation scope
* [ ] Introduce PostgreSQL player account persistence
* [ ] Define secure password hashing and credential storage
* [ ] Implement registration/login endpoints compatible with existing Flutter contracts
* [ ] Prepare server-side JWT access-token issuance and verification
* [ ] Define refresh-token persistence and rotation responsibilities
* [ ] Preserve authenticated server identity as the authority
* [ ] Prevent duplicate usernames through database constraints
* [ ] Introduce transaction-safe authentication persistence
* [ ] Add deterministic authentication and PostgreSQL integration tests
* [ ] Preserve existing Flutter mock runtime behavior
* [ ] Keep account/session persistence separate from competitive state and GP economy

Session boundary:

* The exact Session 45 scope is **proposed**, not yet an approved implementation task.
* Do not silently alter Flutter authentication DTOs or REST contracts.
* Do not activate League or Knockout server business mutations.
* Do not implement competitive run scoring or settlement in the authentication session.
* Do not trust client-supplied player identity.
* Keep the next implementation incremental and independently testable.

---

### 📊 Progress Update

* ✅ Sessions 1–43 — Completed, including intermediate refinement sessions and superseded functionality
* ✅ Session 44 — Backend Server Foundation + Integration Readiness
* ⏳ Session 45 — Backend Authentication + PostgreSQL Account/Session Persistence (proposed)

---

### 🧭 Current State

Last completed session: **Session 44 — Backend Server Foundation + Integration Readiness**

Status: **Completed ✅**

Next proposed session: **Session 45 — Backend Authentication + PostgreSQL Account/Session Persistence**

Current backend state:

* Real Node.js/TypeScript/Fastify application server foundation implemented
* PostgreSQL connectivity and transactional migration infrastructure operational in local testing
* Health and readiness endpoints implemented
* Backend unit and PostgreSQL integration tests passing
* Authentication and competitive server endpoints not yet implemented
* Flutter mock runtime remains the default
* Existing Flutter Auth, League and Knockout backend client contracts preserved

Future session policy:

* Keep implementation sessions narrowly scoped and independently testable
* Continue reviewing Codex changes before marking sessions completed
* Preserve Flutter gameplay and existing competitive rules
* Keep authentication and competitive state server-authoritative
* Preserve mock repositories as the default until real backend integration is ready
* Implement server-side identity, credential protection and session persistence before competitive mutations
* Require atomic mutation idempotency and request fingerprint verification before production usage
* Treat submitted runs as untrusted claims until complete server validation exists
* Preserve explicit retry semantics without unsafe automatic mutation retries
* Keep League and Knockout settlement, advancement and authoritative calculations on the server
* Address Europe/Lisbon timezone and DST correctness before production scheduling
* Introduce real Simulator end-to-end tests when compatible backend endpoints are available
* Keep PostgreSQL migrations append-only and protected by checksums and transactional locking
* Maintain comprehensive unit, integration and Flutter regression tests
* Do not introduce gameplay or economy redesigns without an explicitly approved scope

---

## 🔄 Session Update

### Session: Session 45 — Backend Authentication + PostgreSQL Account/Session Persistence

### Status:

✅ Completed

---

### 🎯 Objective

Implement the first real PostgreSQL-backed authentication system for the Stoppy backend established in Session 44, connecting the existing Flutter authentication REST contracts to persistent server-side player accounts and authentication sessions.

Introduce secure password hashing, player registration and login, JWT access-token issuance and verification, refresh-token persistence and rotation, session-family replay detection and revocation, authenticated player profile retrieval, and basic authentication abuse protection.

Preserve PostgreSQL transaction integrity, connection lifecycle safety, existing Flutter authentication DTOs, the default mock runtime, and all existing gameplay, League, Knockout and GP economy behavior.

Server-side competitive mutations, authoritative run validation, GP economy transactions, League and Knockout persistence, remote logout and production deployment remain outside this session.

---

### 📦 Deliverables

* [x] Existing Flutter authentication contracts reviewed
* [x] Existing backend server architecture reviewed
* [x] Session 45 authentication architecture audit completed
* [x] PostgreSQL player account persistence implemented
* [x] PostgreSQL authentication session persistence implemented
* [x] PostgreSQL refresh-token persistence implemented
* [x] Append-only authentication migration created
* [x] `002_auth_accounts_sessions.sql` implemented
* [x] Migration 001 preserved unchanged
* [x] `stoppy_auth.players` table created
* [x] `stoppy_auth.auth_sessions` table created
* [x] `stoppy_auth.auth_refresh_tokens` table created
* [x] Server-generated UUID player identities implemented
* [x] Canonical username uniqueness enforced at database level
* [x] Case-insensitive username matching implemented
* [x] Player display username preservation implemented
* [x] Initial player balance of 5 GP persisted
* [x] Existing Flutter player profile defaults preserved
* [x] PostgreSQL authentication constraints and indexes implemented
* [x] Argon2id password hashing implemented
* [x] Secure password verification implemented
* [x] Password input validation implemented
* [x] Bounded password length and UTF-8 size validation implemented
* [x] Dart-compatible Unicode whitespace validation implemented
* [x] Exact password content preservation implemented
* [x] `POST /api/v1/auth/register` implemented
* [x] `POST /api/v1/auth/login` implemented
* [x] `POST /api/v1/auth/refresh` implemented
* [x] `GET /api/v1/player/profile` implemented
* [x] Existing authentication request DTO compatibility preserved
* [x] Existing authentication response DTO compatibility preserved
* [x] Existing API success/error envelopes preserved
* [x] PostgreSQL-backed authenticated player profile retrieval implemented
* [x] Server-authoritative authenticated identity implemented
* [x] Ed25519 JWT signing infrastructure implemented
* [x] EdDSA JWT issuance and verification implemented
* [x] JWT issuer and audience validation implemented
* [x] JWT algorithm and type validation implemented
* [x] JWT expiration and required-claim validation implemented
* [x] JWT subject, session and token identifier validation implemented
* [x] Production signing-key configuration requirements implemented
* [x] Configurable access-token lifetime implemented
* [x] Configurable refresh-token lifetime implemented
* [x] Cryptographically secure opaque refresh-token generation implemented
* [x] SHA-256 refresh-token digest persistence implemented
* [x] Atomic refresh-token rotation implemented
* [x] PostgreSQL session-family locking implemented
* [x] Concurrent refresh-token use protection implemented
* [x] Refresh-token replay detection implemented
* [x] Session-family revocation implemented
* [x] Database-backed session revocation verification implemented
* [x] Authentication transaction helper implemented
* [x] Transaction-safe account and session creation implemented
* [x] Uncertain BEGIN/COMMIT handling preserved
* [x] Failed rollback connection-discard protection preserved
* [x] Checked-out PostgreSQL client error handling hardened
* [x] Failed connection disposal and duplicate-release protection implemented
* [x] Authentication IP rate limiting implemented
* [x] Username-based registration/login rate limiting implemented
* [x] Password hashing concurrency limits implemented
* [x] Authentication resource and input bounds implemented
* [x] Safe authentication error handling implemented
* [x] Sensitive credential logging protection preserved
* [x] Backward-clock refresh timestamp defect identified and corrected
* [x] Acquired PostgreSQL client error-event defect identified and corrected
* [x] Whitespace-only password compatibility defect identified and corrected
* [x] U+0085 Unicode whitespace compatibility defect identified and corrected
* [x] Backend authentication unit tests implemented
* [x] PostgreSQL authentication integration tests implemented
* [x] Authentication concurrency and security regression tests implemented
* [x] Backend architecture documentation updated
* [x] API documentation updated
* [x] Persistence documentation updated
* [x] Anti-cheat documentation updated
* [x] Backend README updated
* [x] Flutter mock runtime preserved
* [x] Existing Flutter gameplay and competitive rules preserved
* [x] Initial implementation security audit completed
* [x] Targeted security corrections completed
* [x] Final targeted correction audit completed
* [x] Eight core backend files manually reviewed
* [x] `npm run typecheck` passed
* [x] `npm run build` passed
* [x] `npm test` passed — 68 tests
* [x] PostgreSQL integration tests passed — 19 tests
* [x] `flutter analyze` passed
* [x] `flutter test` passed — 638 tests
* [x] `git diff --check` passed

---

### 🛠️ Work Done

* Reviewed the existing Flutter authentication architecture:
  * `AuthRepository` domain boundary
  * `BackendAuthRepository`
  * `BackendApiClient`
  * `AuthSessionStore`
  * `AuthSessionRefreshCoordinator`
  * Authentication request and response DTOs
  * Player profile DTOs
  * Existing authentication API contracts
  * Authentication error mapping
  * Secure local session persistence

* Confirmed compatibility with the existing Flutter authentication endpoints:
  * `POST /api/v1/auth/register`
  * `POST /api/v1/auth/login`
  * `POST /api/v1/auth/refresh`
  * `GET /api/v1/player/profile`

* Created PostgreSQL authentication persistence infrastructure:
  * Authentication schema `stoppy_auth`
  * Player account storage
  * Authentication session storage
  * Refresh-token lifecycle storage
  * Database-enforced account uniqueness
  * Database-enforced session ownership
  * Database-enforced refresh-token family integrity

* Created migration `002_auth_accounts_sessions.sql`:
  * `stoppy_auth.players`
  * `stoppy_auth.auth_sessions`
  * `stoppy_auth.auth_refresh_tokens`
  * UUID primary keys
  * Foreign-key relationships
  * Unique canonical usernames
  * Unique refresh-token digests
  * Timestamp integrity constraints
  * Nonnegative GP balance constraint
  * Refresh-token replacement integrity constraints
  * Partial unique index preventing multiple unconsumed refresh credentials within one session
  * Session and token expiration indexes

* Preserved migration infrastructure from Session 44:
  * Migration 001 remains unchanged
  * Consecutive migration numbering
  * Checksum verification
  * Transactional migration execution
  * PostgreSQL advisory locking
  * Applied migration history protection

* Implemented player account persistence:
  * Server-generated UUID player identifier
  * Display username storage
  * Canonical lowercase username generation
  * Case-insensitive username uniqueness
  * Argon2id password hash storage
  * Account creation timestamp
  * Initial `gamePoints` value of 5
  * Initial `adsRemoved` value of false
  * Nullable daily GP award timestamp
  * Nullable League division
  * Initial weekly League entry status of false
  * Initial reserved League slot status of false

* Implemented `AuthService`:
  * Registration orchestration
  * Login orchestration
  * Session creation
  * Refresh-token renewal orchestration
  * Authenticated profile retrieval
  * Server-generated player and session identifiers
  * Dependency injection for repository, hashing, token services and clock
  * Credential responses returned only after successful persistence

* Implemented `PostgresAuthRepository`:
  * Transactional account registration
  * PostgreSQL username conflict handling
  * Credential lookup by canonical username
  * Transactional authentication session creation
  * Session-family refresh-token rotation
  * Refresh-token replay detection
  * Session-family revocation
  * Authenticated player profile retrieval
  * Database verification of session ownership, expiration and revocation

* Implemented authentication REST routes:
  * Registration endpoint
  * Login endpoint
  * Refresh endpoint
  * Authenticated profile endpoint
  * Existing `success/data` response envelopes
  * Existing standardized authentication error envelopes
  * Authentication-specific rate limiting
  * Fastify route encapsulation

* Implemented secure password handling:
  * Argon2id hashing using the `argon2` dependency
  * Secure password verification
  * Generic invalid-credential responses
  * Registration minimum of four UTF-16 code units
  * Password maximum of 128 UTF-16 code units
  * UTF-8 byte-size limit of 512 bytes
  * Passwords never trimmed or normalized before hashing
  * Meaningful leading and trailing whitespace preserved
  * Whitespace-only registration passwords rejected
  * Login minimum length not unnecessarily restricted by registration rules

* Implemented Dart-compatible password blankness validation:
  * Dedicated `isDartTrimEmpty()` helper
  * Explicit Unicode whitespace recognition
  * Compatibility with the installed Dart VM whitespace set
  * U+0085 NEXT LINE handling
  * Byte order mark whitespace handling
  * Original password bytes preserved for hashing and verification

* Implemented JWT authentication:
  * Ed25519 signing keys
  * EdDSA JWT signing through `jose`
  * Explicit JWT algorithm validation
  * JWT type validation
  * Issuer validation
  * Audience validation
  * Expiration validation
  * Required claim validation
  * UUID verification for `sub`, `sid` and `jti`
  * Access-token lifetime enforcement
  * JWT expiration capped by authentication session expiration
  * Database-backed session validation after JWT verification

* Implemented configurable authentication token lifetimes:
  * Default access-token lifetime of 24 hours
  * Default refresh-session lifetime of 30 days
  * Production signing-key configuration requirements
  * Configurable JWT issuer and audience
  * Development/test ephemeral signing-key support

* Implemented secure refresh-token lifecycle management:
  * 32 cryptographically random bytes per refresh token
  * Base64url token encoding
  * SHA-256 token digest persistence
  * Raw refresh tokens not stored in PostgreSQL
  * Atomic refresh-token consumption
  * Atomic replacement-token creation
  * Session-family row locking with `FOR UPDATE`
  * Token state re-reading after acquiring the family lock
  * Concurrent rotation protection
  * Consumed token retention for replay detection
  * Session-family revocation on token reuse
  * Replacement expiration constrained by the original session-family expiration

* Implemented transaction-safe authentication persistence:
  * Shared `inTransaction()` helper
  * Explicit BEGIN/COMMIT/ROLLBACK lifecycle
  * Transaction-local PostgreSQL lock timeout
  * Atomic account and session creation
  * Atomic refresh-token rotation
  * No password hashing while holding database transaction locks
  * No automatic replay after uncertain commits
  * Connection discard after uncertain BEGIN/COMMIT failures
  * Connection discard after failed rollbacks
  * Credential responses only after successful transaction completion

* Extended PostgreSQL acquired-client protection:
  * Error listener attached immediately after checkout
  * Connection failure state tracking
  * Pending query rejection after connection error events
  * Further SQL prevented on failed connections
  * Damaged connections discarded
  * Healthy connections remain reusable
  * Duplicate release protection
  * Listener cleanup after pool handoff
  * Safe sanitization of connection errors

* Implemented authentication abuse protection:
  * Process-local IP request limiting
  * Username-based registration/login attempt limiting
  * 30 authentication requests per IP per minute
  * 10 registration/login attempts per username per minute
  * Maximum of 10,000 rate-limit buckets
  * Maximum of two concurrent password-hashing operations
  * Bounded request payloads
  * Bounded credential lengths
  * Existing safe error logging preserved

* Performed initial post-implementation security audit:
  * Registration and login flows reviewed
  * PostgreSQL schema constraints reviewed
  * Concurrent registration reviewed
  * JWT verification reviewed
  * Refresh-token rotation reviewed
  * Session-family replay revocation reviewed
  * Database transaction failure handling reviewed
  * PostgreSQL client error lifecycle reviewed
  * Flutter DTO and authentication behavior compared

* Identified and corrected a backward-clock refresh-token revocation defect:
  * Application timestamps could precede persisted creation timestamps
  * PostgreSQL constraints could reject replay-revocation writes
  * Failed revocation transactions could leave compromised sessions active
  * Lifecycle writes now use persisted timestamps as lower bounds
  * Token consumption and replacement creation use consistent timestamps
  * JWT issuance remains based on application wall time
  * Original session-family expiration is not extended
  * PostgreSQL regression tests added for clock skew, replay revocation and concurrency

* Identified and corrected an acquired PostgreSQL connection error defect:
  * Checked-out PostgreSQL clients could emit unhandled error events
  * Connection errors could previously terminate the Node.js process
  * Acquired connections now retain explicit error-event protection
  * Failed connections are rejected and discarded
  * Release behavior is idempotent
  * Connection listener lifecycle is safely managed
  * Regression tests cover errors before and during transactions, commit, rollback and release

* Identified and corrected a password compatibility defect:
  * Whitespace-only passwords could previously be accepted during registration
  * Flutter login rejects whitespace-only passwords
  * Backend registration now rejects passwords without meaningful characters
  * Existing valid passwords with surrounding whitespace remain unchanged
  * Registration minimum and maximum bounds remain intact
  * Short-password login compatibility remains supported at repository/backend level

* Performed final targeted correction audit:
  * Backward-clock transaction integrity correction confirmed
  * PostgreSQL acquired-client lifecycle correction confirmed
  * Remaining U+0085 Unicode whitespace incompatibility identified
  * Dedicated Dart-compatible whitespace predicate implemented
  * Final unit and PostgreSQL regression tests added
  * No further approval-blocking defect reported

* Completed manual review of eight backend files:
  * `backend/src/auth/auth_repository.ts`
  * `backend/src/auth/auth_service.ts`
  * `backend/src/database.ts`
  * `backend/src/transaction.ts`
  * `backend/src/auth/token_service.ts`
  * `backend/src/auth/auth_validation.ts`
  * `backend/migrations/002_auth_accounts_sessions.sql`
  * `backend/src/auth/auth_routes.ts`

* Updated backend and project documentation:
  * Authentication API behavior
  * PostgreSQL account/session persistence
  * Authentication security architecture
  * Session lifecycle responsibilities
  * Credential validation policies
  * Backend environment requirements
  * Deferred production authentication requirements

* Preserved all existing Flutter authentication and competitive behavior:
  * No Flutter implementation changes
  * No authentication REST contract changes
  * No gameplay or scoring changes
  * No League business rule changes
  * No Knockout business rule changes
  * No GP awarding or spending implementation
  * Mock repositories remain the default runtime

---

### 📁 Files Changed

Backend migration:

* `backend/migrations/002_auth_accounts_sessions.sql`

Backend authentication production code:

* `backend/src/auth/auth_config.ts`
* `backend/src/auth/auth_repository.ts`
* `backend/src/auth/auth_service.ts`
* `backend/src/auth/auth_routes.ts`
* `backend/src/auth/auth_validation.ts`
* `backend/src/auth/auth_rate_limiter.ts`
* `backend/src/auth/password_hasher.ts`
* `backend/src/auth/token_service.ts`

Backend infrastructure:

* `backend/src/transaction.ts`
* `backend/src/database.ts`
* `backend/src/app.ts`
* `backend/src/config.ts`
* `backend/src/api_error.ts`

Backend tests:

* `backend/test/auth.test.ts`
* `backend/test/auth_service.test.ts`
* `backend/test/transaction.test.ts`
* `backend/test/app.test.ts`
* `backend/test/config.test.ts`
* `backend/test/database.test.ts`
* `backend/test/migrations.test.ts`
* `backend/test/fakes.ts`
* `backend/test/integration/postgres.test.ts`

Backend configuration and documentation:

* `backend/.env.example`
* `backend/package.json`
* `backend/package-lock.json`
* `backend/README.md`

Project documentation:

* `docs/API_Plan.md`
* `docs/Architecture.md`
* `docs/Persistence_Map.md`
* `docs/Anti_Cheat_Plan.md`
* `docs/Backend_Plan.md`

Final status documentation:

* `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Session 45 introduces the first real server-side Stoppy authentication implementation.
* PostgreSQL is now responsible for persistent player accounts and authentication sessions.
* Player identities are generated by the backend using UUIDs.
* Authenticated player identity is established from verified JWT credentials and database session state.
* Client-supplied player identifiers are not trusted as authentication authority.
* The server implements registration, login, token refresh and authenticated profile retrieval.
* Authentication responses preserve the existing Flutter REST and DTO contracts.
* Existing authentication API error envelopes remain compatible with Flutter.
* Passwords are protected using Argon2id.
* Passwords are not trimmed or normalized before hashing or verification.
* Registration requires at least four UTF-16 code units and a non-whitespace character.
* Password length and UTF-8 byte-size limits are enforced.
* The four-character minimum is retained temporarily for compatibility.
* Stronger production password requirements must be coordinated with Flutter validation.
* Backend usernames follow an explicit ASCII policy with a maximum of 32 characters.
* Username uniqueness is case-insensitive while display case is preserved.
* Flutter username validation remains broader than the backend policy and must be aligned before production.
* Flutter login form validation and backend support for shorter legacy passwords are not fully aligned.
* Dart-compatible whitespace-only password validation includes U+0085.
* Valid passwords containing meaningful surrounding whitespace remain unchanged.
* JWTs use EdDSA with Ed25519 signing keys.
* JWT issuer, audience, algorithm, type, expiration and required claims are verified.
* Default access-token lifetime is 24 hours.
* The 24-hour access-token lifetime is a transitional policy, not necessarily the final production setting.
* Default refresh-session lifetime is 30 days.
* Access-token expiration never exceeds the corresponding session expiration.
* Refresh tokens contain 32 cryptographically secure random bytes.
* PostgreSQL stores refresh-token digests rather than plaintext tokens.
* Refresh tokens rotate strictly and atomically.
* PostgreSQL row locking serializes refresh operations within a session family.
* Reuse of a consumed refresh token revokes its authentication session.
* Consumed refresh-token records are retained to support replay detection.
* A successful refresh response lost in transit can require a new login.
* No refresh-token reuse grace period was introduced.
* Refresh-token lifecycle timestamp clamping protects database integrity against backward clock movement.
* Timestamp clamping does not guarantee absolute-time correctness under arbitrary server clock skew.
* Correct clock synchronization remains necessary for JWT issuance, verification and expiration.
* Session-family expiration is not extended during refresh-token rotation.
* PostgreSQL authentication writes use explicit transactions.
* No automatic replay occurs after uncertain COMMIT results.
* Connections with uncertain transaction state are discarded.
* Acquired PostgreSQL connections are protected against unhandled error events.
* Failed PostgreSQL connections cannot be intentionally reused as healthy connections.
* Authentication rate limiting is currently process-local.
* The implemented limits are 30 requests/IP/minute and 10 registration/login attempts/username/minute.
* Rate-limit storage is bounded to 10,000 buckets.
* Password hashing concurrency is limited to two operations.
* Distributed rate limiting remains necessary for a multi-instance production deployment.
* Authentication logging must not expose plaintext passwords, access tokens, refresh tokens, password hashes, signing keys or database credentials.
* Production requires stable, securely managed JWT signing keys.
* Development/test ephemeral signing keys can invalidate existing access tokens after backend restart.
* PostgreSQL accounts and sessions survive backend restarts, but usable authentication also depends on stable signing configuration.
* Signing-key rollover remains unimplemented.
* Remote logout and server-side logout revocation remain unimplemented.
* Flutter logout continues to clear only the locally stored session.
* Full automatic refresh of protected Flutter requests remains a future integration requirement.
* Expired authentication-record cleanup remains unimplemented.
* Account recovery, account deletion, social authentication and profile editing remain deferred.
* The PostgreSQL player table includes the initial GP balance and profile-related fields.
* The presence of GP fields does not mean that server-side GP economy mutations are implemented.
* Server-side GP earning, spending and reward validation remain future requirements.
* Existing League backend mutations remain implemented only on the Flutter client integration side.
* Existing Knockout backend mutations and read operations remain implemented only on the Flutter client integration side.
* No real League or Knockout business endpoints were implemented server-side.
* No server-side competitive score validation was introduced.
* Client-submitted runs must continue to be treated as untrusted claims.
* Server-authoritative Precision Points validation and anti-cheat remain future requirements.
* Server-side mutation idempotency persistence and request fingerprint verification remain unimplemented.
* League settlement and Knockout lifecycle settlement remain server-owned future work.
* Existing Flutter gameplay, scoring, League, Knockout, ads and purchase behavior remains unchanged.
* Flutter mock repositories remain the default runtime.
* Backend runtime remains opt-in and is not yet ready for complete end-to-end competitive gameplay.
* Migration 001 remains unchanged.
* Migration 002 must remain checksum-protected and must not be silently modified after application.
* The Session 45 implementation was reviewed through multiple targeted security audits.
* Eight core backend files were manually reviewed individually.
* All identified Session 45 approval-blocking security and compatibility defects were reported corrected.
* Automated validation results were reported by Codex.
* Local PostgreSQL integration tests used a disposable test database.
* No mobile-to-server end-to-end authentication test was performed.
* No live Simulator backend authentication test was performed.
* No production deployment was performed.
* No commit or push was performed during implementation and review.

---

### 🧪 Validation

* [x] Existing Flutter authentication repository contracts reviewed
* [x] Existing authentication DTO compatibility reviewed
* [x] Existing backend architecture reviewed
* [x] Authentication implementation architecture audit completed
* [x] PostgreSQL authentication schema reviewed
* [x] Authentication migration reviewed
* [x] Player account uniqueness constraints reviewed
* [x] Authentication session constraints reviewed
* [x] Refresh-token replacement constraints reviewed
* [x] Concurrent registration behavior tested
* [x] Registration endpoint behavior tested
* [x] Login endpoint behavior tested
* [x] Refresh endpoint behavior tested
* [x] Authenticated profile endpoint behavior tested
* [x] Password hashing and verification tested
* [x] Generic invalid-credential behavior tested
* [x] JWT signature and algorithm validation tested
* [x] JWT issuer and audience validation tested
* [x] JWT expiration and required claims tested
* [x] Session revocation behavior tested
* [x] Refresh-token rotation tested
* [x] Concurrent refresh-token behavior tested
* [x] Refresh-token replay revocation tested
* [x] Expired credential handling tested
* [x] Transaction rollback behavior tested
* [x] Uncertain COMMIT handling tested
* [x] PostgreSQL client error-event handling tested
* [x] Failed connection disposal tested
* [x] Duplicate connection release protection tested
* [x] Backward-clock refresh timestamp defect reproduced during audit
* [x] Backward-clock timestamp correction implemented
* [x] Clock-skewed refresh rotation tested against PostgreSQL
* [x] Replay revocation and protected-access denial tested
* [x] Failed revocation rollback behavior tested
* [x] Acquired PostgreSQL client error defect reproduced during audit
* [x] PostgreSQL client lifecycle correction implemented
* [x] Error events during transaction lifecycle tested
* [x] Healthy connection reuse and listener cleanup tested
* [x] Whitespace-only registration password defect identified
* [x] Whitespace-only password rejection implemented
* [x] Unicode U+0085 password incompatibility identified
* [x] Dart-compatible Unicode whitespace validation implemented
* [x] U+0085-only password rejection tested
* [x] Meaningful password with surrounding U+0085 preserved and tested
* [x] Real PostgreSQL registration/login with Unicode password tested
* [x] Password validation boundaries tested
* [x] Authentication rate-limit behavior tested
* [x] Resource bounds and error-handling tests passed
* [x] Final focused security correction review completed
* [x] `auth_repository.ts` manually reviewed
* [x] `auth_service.ts` manually reviewed
* [x] `database.ts` manually reviewed
* [x] `transaction.ts` manually reviewed
* [x] `token_service.ts` manually reviewed
* [x] `auth_validation.ts` manually reviewed
* [x] `002_auth_accounts_sessions.sql` manually reviewed
* [x] `auth_routes.ts` manually reviewed
* [x] Backend typecheck passed
* [x] Backend build passed
* [x] Backend unit tests passed — 68 tests
* [x] PostgreSQL integration tests passed — 19 tests
* [x] `flutter analyze` passed
* [x] Full Flutter test suite passed — 638 tests
* [x] `git diff --check` passed

Final automated validation commands reported by Codex:

```bash
cd backend
npm run typecheck
npm run build
npm test
env NODE_ENV=test TEST_DATABASE_URL=postgresql://stoppy@127.0.0.1:55445/stoppy_auth_test npm run test:integration
```

Flutter and repository validation:

```bash
flutter analyze
flutter test --reporter compact
git diff --check
```

Recorded automated validation results:

* `npm run typecheck` — passed
* `npm run build` — passed
* `npm test` — **68 tests passed**
* PostgreSQL integration — **19 tests passed**
* `flutter analyze` — no issues
* `flutter test` — **638 tests passed**
* `git diff --check` — passed
* Total reported automated tests — **725 passed, 0 failed**

Manual validation:

* Eight core Session 45 backend files reviewed individually.
* Authentication repository transaction and token rotation logic reviewed.
* Authentication service registration/login/refresh/profile flows reviewed.
* PostgreSQL acquired-client lifecycle protection reviewed.
* Transaction BEGIN/COMMIT/ROLLBACK handling reviewed.
* JWT issuance and validation reviewed.
* Authentication input validation reviewed.
* PostgreSQL authentication schema constraints reviewed.
* Fastify authentication route registration reviewed.
* Initial security audit identified three approval-blocking issues.
* Targeted security corrections were implemented and regression-tested.
* Final correction audit confirmed the timestamp and connection lifecycle fixes.
* Remaining Unicode whitespace incompatibility was corrected.
* No additional approval-blocking defect was identified during manual review.
* No changes were required to Flutter implementation or existing migrations.
* No real mobile-to-backend authentication flow was executed.
* Session 45 accepted as technically complete within its agreed scope.

---

### 📌 Next Session

**Proposed:** Session 46 — Backend Player Profile + Game Points Persistence Foundation

Planned focus (to confirm when opening the next session):

* [ ] Review the server-side player schema introduced in Session 45
* [ ] Review existing Flutter player profile models and repository responsibilities
* [ ] Review existing GP earning, spending and balance presentation rules
* [ ] Define server ownership of player profile and GP balances
* [ ] Distinguish authoritative persisted fields from derived competitive fields
* [ ] Define profile persistence and mutation responsibilities
* [ ] Review existing authentication profile endpoint compatibility
* [ ] Design server-authoritative GP balance mutation contracts
* [ ] Define atomic GP balance update requirements
* [ ] Prevent negative GP balances and conflicting concurrent spending
* [ ] Prepare auditable GP transaction persistence
* [ ] Prepare idempotency and request fingerprinting requirements for GP mutations
* [ ] Define future daily GP reward persistence responsibilities
* [ ] Define future run GP reward persistence responsibilities
* [ ] Define future League and Knockout entry fee integration boundaries
* [ ] Preserve server-authoritative authenticated player identity
* [ ] Define boundaries between profile/GP persistence and competitive run validation
* [ ] Prepare deterministic backend unit tests
* [ ] Prepare PostgreSQL integration and concurrency tests
* [ ] Preserve existing Flutter mock runtime behavior
* [ ] Preserve existing gameplay and competitive rules

Session boundary:

* The exact Session 46 scope is **proposed**, not yet an approved implementation task.
* Review the existing GP economy rules before implementing mutations.
* Do not silently redefine GP rewards, prices or spending rules.
* Do not trust client-supplied GP balances or player identities.
* Do not award GP for unverified competitive run claims.
* Avoid implementing full League or Knockout business logic during profile/GP foundation work.
* Keep mutation idempotency and concurrency correctness explicit.
* Preserve existing authentication security and session lifecycle guarantees.
* Keep implementation incremental and independently testable.
* Continue using Codex implementation reports and manual review before session approval.

---

### 📊 Progress Update

* ✅ Sessions 1–44 — Completed, including intermediate refinement sessions and superseded functionality
* ✅ Session 45 — Backend Authentication + PostgreSQL Account/Session Persistence
* ⏳ Session 46 — Backend Player Profile + Game Points Persistence Foundation (proposed)

---

### 🧭 Current State

Last completed session: **Session 45 — Backend Authentication + PostgreSQL Account/Session Persistence**

Status: **Completed ✅**

Next proposed session: **Session 46 — Backend Player Profile + Game Points Persistence Foundation**

Current backend state:

* Real Node.js 24, TypeScript and Fastify application server foundation implemented
* PostgreSQL connectivity and transactional migration infrastructure operational in local testing
* Health and readiness endpoints implemented
* PostgreSQL authentication account and session persistence implemented
* Server-side registration and login endpoints implemented
* Server-side refresh-token rotation and replay revocation implemented
* Authenticated player profile retrieval implemented
* Argon2id password hashing implemented
* EdDSA JWT issuance and validation implemented
* Server-authoritative authenticated player identity implemented
* PostgreSQL transaction and acquired-client lifecycle protections implemented
* Authentication abuse protection implemented at process level
* Authentication backend unit and PostgreSQL integration tests passing
* Existing Flutter authentication REST contracts preserved
* Existing Flutter League and Knockout backend client contracts preserved
* Flutter mock runtime remains the default
* Real backend competitive business endpoints remain unimplemented
* GP economy mutations remain unimplemented server-side
* Server-authoritative run scoring and anti-cheat validation remain pending
* Mobile-to-backend end-to-end authentication validation remains pending
* Production authentication hardening and deployment remain pending

Future session policy:

* Keep implementation sessions narrowly scoped and independently testable
* Continue reviewing Codex changes before marking sessions completed
* Preserve Flutter gameplay and existing competitive rules
* Keep authenticated identity and competitive state server-authoritative
* Preserve mock repositories as the default until real backend integration is ready
* Reuse the completed authentication infrastructure for future protected backend endpoints
* Never trust client-supplied player identities, GP balances or authoritative scores
* Require atomic mutation idempotency and request fingerprint verification before production usage
* Treat submitted runs as untrusted claims until complete server validation exists
* Preserve explicit retry semantics without unsafe automatic mutation retries
* Keep League and Knockout settlement, advancement and authoritative calculations on the server
* Address Europe/Lisbon timezone and DST correctness before production scheduling
* Introduce real Simulator end-to-end tests when compatible backend endpoints are available
* Keep PostgreSQL migrations append-only and protected by checksums and transactional locking
* Preserve PostgreSQL connection lifecycle and uncertain transaction safeguards
* Maintain secure password hashing, JWT verification and refresh-token replay protection
* Address production key management, remote logout, refresh integration and distributed rate limiting
* Maintain comprehensive backend unit, PostgreSQL integration and Flutter regression tests
* Do not introduce gameplay or economy redesigns without an explicitly approved scope

---

## 🔄 Session Update

### Session: Session 46 — Backend Player Profile + Game Points Persistence Foundation

### Status:

✅ Completed

---

### 🎯 Objective

Implement the first persistent, auditable and transaction-safe Game Points (GP) economy foundation for the Stoppy backend, building on the PostgreSQL account and authentication infrastructure completed in Session 45.

Introduce an immutable GP ledger, durable mutation idempotency, canonical request fingerprinting, atomic GP credit/debit primitives, concurrency-safe balance updates, opening-balance persistence and integration with new player registration.

Ensure that existing accounts retain their balances, newly registered players retain exactly 5 initial GP, and all internal GP mutations preserve database consistency under concurrent operations, rejected business decisions, transaction failures and uncertain COMMIT outcomes.

Preserve the existing Flutter player profile contracts, authentication security guarantees, mock runtime, gameplay, League, Knockout and GP economy rules.

Server-authoritative run rewards, daily and warmup GP awarding, League and Knockout fee execution, purchases, ads integration, public GP mutation endpoints and production deployment remain outside this session.

---

### 📦 Deliverables

* [x] Existing player profile and GP economy architecture reviewed
* [x] Session 46 GP persistence architecture audit completed
* [x] Existing GP earning and spending rules reviewed
* [x] Existing PostgreSQL player balance persistence reviewed
* [x] Flutter/backend player profile compatibility reviewed
* [x] Existing GP ownership and mock repository responsibilities reviewed
* [x] Server-authoritative GP persistence boundaries defined
* [x] GP ledger persistence implemented
* [x] Durable GP mutation persistence implemented
* [x] Append-only migration `003_game_points_ledger.sql` created
* [x] Migrations 001 and 002 preserved unchanged
* [x] `stoppy_economy` PostgreSQL schema created
* [x] `stoppy_economy.gp_ledger` table created
* [x] `stoppy_economy.gp_mutations` table created
* [x] Immutable GP ledger protections implemented
* [x] Immutable mutation audit-record protections implemented
* [x] GP balance arithmetic constraints implemented
* [x] Nonnegative GP balance constraints preserved
* [x] PostgreSQL integer overflow protection implemented
* [x] Duplicate logical GP source protection implemented
* [x] Cross-player mutation association protection implemented
* [x] Ledger association with rejected mutations prevented
* [x] Existing-player opening-balance backfill implemented
* [x] Existing player balances preserved during migration
* [x] Zero-delta opening snapshots implemented
* [x] Opening snapshots for zero-GP accounts supported
* [x] Duplicate opening snapshots prevented
* [x] Transactional migration backfill and locking implemented
* [x] Internal GP repository implemented
* [x] Internal GP service implemented
* [x] Atomic GP credit operations implemented
* [x] Atomic GP debit operations implemented
* [x] Insufficient-funds rejection implemented
* [x] Balance overflow rejection implemented
* [x] Transaction-bound GP repository operations implemented
* [x] Player-level PostgreSQL row locking implemented
* [x] Guarded GP balance updates implemented
* [x] Concurrent credit and debit safety implemented
* [x] Atomic balance, mutation and ledger persistence implemented
* [x] GP transaction rollback guarantees preserved
* [x] Durable GP mutation idempotency implemented
* [x] Player-scoped idempotency keys implemented
* [x] Operation name and version scoping implemented
* [x] Versioned SHA-256 request fingerprints implemented
* [x] Deterministic JSON intent canonicalization implemented
* [x] Accepted mutation replay implemented
* [x] Definitive rejection replay implemented
* [x] Idempotency-key conflict detection implemented
* [x] Duplicate-source rejection across different keys implemented
* [x] Historical mutation outcomes separated from current balances
* [x] Explicit same-key retry semantics preserved
* [x] Uncertain COMMIT protection preserved
* [x] No automatic retry after uncertain transactions
* [x] Missing opening-snapshot fail-closed behavior implemented
* [x] New-player opening-snapshot registration integration implemented
* [x] Initial player balance of exactly 5 GP preserved
* [x] Atomic player, opening snapshot and authentication session creation implemented
* [x] Existing registration/login/refresh/profile contracts preserved
* [x] Existing player sessions and balances preserved
* [x] Flutter high-GP balance truncation defect identified
* [x] Flutter `PlayerProfile.copyWith()` upper clamp removed
* [x] Valid authoritative balances above 999,999 GP preserved
* [x] Existing negative-GP copy behavior preserved
* [x] Flutter player profile and Knockout regression tests added
* [x] Final cross-component security and integration audit completed
* [x] PostgreSQL least-privilege runtime tests implemented
* [x] Separate restricted PostgreSQL login tested
* [x] Audit-table UPDATE/DELETE/TRUNCATE protections tested
* [x] Audit-trigger and protected-DDL restrictions tested
* [x] Legitimate authentication operations tested with restricted credentials
* [x] Legitimate economy operations tested with restricted credentials
* [x] Migration and registration deployment ordering documented
* [x] PostgreSQL runtime and migration role separation requirements documented
* [x] Backend economy documentation updated
* [x] Backend README corrected
* [x] Project architecture documentation updated
* [x] Persistence documentation updated
* [x] Existing Flutter mock runtime preserved
* [x] Existing gameplay and competitive rules preserved
* [x] No public arbitrary-GP mutation endpoint introduced
* [x] Session 46 implementation completed in incremental stages
* [x] Final targeted compatibility correction completed
* [x] Eight critical implementation and test files manually reviewed
* [x] `npm run typecheck` passed
* [x] `npm run build` passed
* [x] `npm test` passed — 95 tests
* [x] PostgreSQL integration tests passed — 66 tests
* [x] Focused migration tests passed — 9 tests
* [x] `flutter analyze` passed
* [x] `flutter test` passed — 648 tests
* [x] `git diff --check` passed

---

### 🛠️ Work Done

* Reviewed the existing Flutter GP economy architecture:
  * `PlayerProfile`
  * `PlayerProfileDto`
  * `BackendAuthRepository`
  * `MockAuthRepository`
  * `GamePointRewardCalculator`
  * `WarmupAvailabilityPolicy`
  * `GameScreen`
  * League entry and re-entry GP handling
  * Knockout registration GP handling
  * Mock purchase GP handling
  * Existing backend API and idempotency contracts

* Confirmed the existing GP economy rules:
  * New players start with 5 GP
  * Completed League and Knockout runs award 1 GP under the existing client economy rules
  * Warmup completion awards 1 GP when reaching at least 10,000 PP
  * The first completed run of a local calendar day awards 2 additional GP under the existing client rules
  * Weekly League entry and re-entry cost 10 GP
  * Monthly Knockout registration costs 25 GP
  * Warmup availability is documented for players with fewer than 10 GP
  * Existing GP purchase packs contain 10 GP and 25 GP
  * No existing GP earning, spending or purchase rule was changed

* Identified existing economy ownership limitations:
  * GP rewards were previously calculated in Flutter gameplay
  * League and Knockout screens handled existing client-side fee projections
  * Mock repositories stored and returned local player profiles
  * Backend player balances already existed in PostgreSQL
  * No durable GP transaction history previously existed
  * No server-side reward or fee evidence validation was available
  * Client-provided balances and reward amounts must not be treated as authoritative

* Created migration `003_game_points_ledger.sql`:
  * Added PostgreSQL schema `stoppy_economy`
  * Added immutable `gp_ledger` table
  * Added durable `gp_mutations` table
  * Added UUID primary keys and player foreign keys
  * Added mutation status and fingerprint constraints
  * Added player-scoped operation/idempotency uniqueness
  * Added logical GP source uniqueness
  * Added opening-snapshot constraints
  * Added ledger movement arithmetic constraints
  * Added nonnegative balance constraints
  * Added accepted-mutation association constraints
  * Added ledger and mutation audit indexes
  * Preserved migrations 001 and 002 unchanged

* Implemented GP ledger persistence:
  * Signed GP movement deltas
  * Balance before each movement
  * Balance after each movement
  * Credit, debit and opening-snapshot movement types
  * Explicit movement reasons
  * Stable logical source identifiers
  * Associated accepted mutation identifiers
  * Server-generated timestamps
  * Database-enforced movement arithmetic
  * Duplicate logical source protection
  * Cross-player mutation reference protection
  * Rejected mutation association prevention

* Implemented append-only audit protections:
  * PostgreSQL statement-level triggers
  * UPDATE protection
  * DELETE protection
  * TRUNCATE protection
  * Restricted schema and function privileges
  * Ledger mutation restrictions
  * Durable mutation-record rewrite restrictions
  * Requirement for runtime credentials without ownership or protected DDL privileges

* Implemented existing-player opening-balance backfill:
  * One opening snapshot for each existing player
  * Opening movement delta of zero
  * Existing `game_points` preserved
  * `balance_before` equal to the existing balance
  * `balance_after` equal to the existing balance
  * Canonical player-ID opening source
  * No associated GP mutation
  * No additional initial 5 GP credit
  * Zero-GP account support
  * Player-write locking during migration
  * Transactional migration rollback guarantees

* Implemented `GpRepository`:
  * Transaction-bound database access
  * Opening-snapshot insertion
  * Player balance locking using `SELECT ... FOR UPDATE`
  * Existing mutation lookup
  * Opening-snapshot existence verification
  * Logical movement source lookup
  * Guarded GP balance updates
  * Durable mutation outcome persistence
  * GP ledger movement persistence
  * No independent transaction ownership
  * No separate connection acquisition
  * No automatic transaction retry

* Implemented `GpService`:
  * Internal trusted credit primitive
  * Internal trusted debit primitive
  * Shared PostgreSQL transaction execution
  * Player-first lock ordering
  * Explicit READ COMMITTED transaction isolation
  * Current authoritative balance retrieval
  * Missing-player handling
  * Missing-opening-snapshot fail-closed protection
  * Existing mutation replay
  * Idempotency conflict detection
  * Duplicate logical source rejection
  * Insufficient-funds rejection
  * Balance overflow rejection
  * Atomic balance and audit persistence
  * Historical outcome and current balance separation
  * Infrastructure failure handling
  * Conservative uncertain-COMMIT handling

* Implemented safe GP arithmetic:
  * Strictly positive integer credit/debit amounts
  * Maximum signed PostgreSQL integer balance of 2,147,483,647
  * Widened `bigint` arithmetic during balance calculations
  * Guarded SQL updates
  * Expected previous-balance verification
  * Negative resulting balances rejected
  * Overflowing resulting balances rejected
  * No undocumented 999,999 GP business cap introduced

* Implemented durable idempotency:
  * Authenticated-player scope expected from trusted future callers
  * Operation name and version scope
  * Existing compatible idempotency-key character rules
  * Versioned SHA-256 fingerprints
  * Deterministic canonical JSON representation
  * Sorted object properties
  * Preserved array ordering
  * Distinct JSON value types
  * Validated intent size and depth
  * Immutable mutation outcomes
  * Same-key/same-intent accepted replay
  * Same-key/same-intent definitive rejection replay
  * Same-key/different-intent conflict
  * Duplicate source protection across different keys
  * Historical balance snapshots preserved on replay
  * Current authoritative balance returned separately
  * Explicit same-key retry required after ambiguous failures

* Implemented GP intent validation:
  * Internal `GpCommand` contract
  * Player identifier validation
  * Operation identity validation
  * Idempotency-key validation
  * Positive integer amount validation
  * Stable source type and identifier validation
  * Reserved opening-snapshot identity protection
  * Canonical business context representation
  * Rejection of unsupported JSON values
  * Canonical fingerprint generation
  * Validated intent snapshot before asynchronous execution

* Integrated opening snapshots into PostgreSQL registration:
  * Existing player registration transaction reused
  * Player inserted with database-default 5 GP
  * One zero-delta opening snapshot inserted
  * Opening source derived from the new player UUID
  * Authentication session created in the same transaction
  * Refresh-token credential created in the same transaction
  * One final COMMIT
  * No additional GP credit
  * No secondary GP transaction
  * No independent database connection
  * Duplicate opening snapshots rejected rather than silently ignored
  * Registration rollback preserves cross-component consistency

* Preserved authentication compatibility:
  * Existing registration request and response contracts
  * Existing login behavior
  * Existing refresh-token rotation and replay detection
  * Existing authenticated profile retrieval
  * Existing JWT verification requirements
  * Existing password hashing and validation
  * Existing canonical username uniqueness
  * Existing session ownership and revocation guarantees
  * Existing connection lifecycle protection
  * Existing uncertain transaction handling
  * Existing Flutter authentication DTO compatibility

* Implemented economy and registration regression tests:
  * GP ledger schema constraints
  * Opening-snapshot backfill
  * Migration rollback
  * Duplicate source rejection
  * Invalid arithmetic rejection
  * Overflow handling
  * Concurrent credits
  * Concurrent debits
  * Concurrent credit/debit interaction
  * Insufficient funds
  * Accepted replay
  * Rejected replay
  * Fingerprint conflicts
  * Cross-player idempotency separation
  * Duplicate logical source protection
  * Transaction fault injection
  * Uncertain COMMIT outcomes
  * Ledger reconciliation
  * Registration opening-snapshot creation
  * Registration rollback
  * Concurrent registration
  * Existing-account compatibility
  * Authenticated profile compatibility

* Performed final cross-component integration and security audit:
  * Economy transaction boundaries reviewed
  * Registration atomicity reviewed
  * PostgreSQL row locking reviewed
  * Concurrency tests reviewed
  * Fingerprint canonicalization reviewed
  * Mutation replay and duplicate-source handling reviewed
  * Ledger arithmetic and immutability reviewed
  * Authentication compatibility reviewed
  * Migration and deployment ordering reviewed
  * Runtime database privileges reviewed
  * Flutter high-balance handling reviewed
  * One confirmed Flutter compatibility defect identified
  * Deployment and least-privilege requirements documented

* Identified and corrected the Flutter GP balance truncation defect:
  * `PlayerProfile.copyWith()` previously limited balances to 999,999
  * PostgreSQL supports valid balances above that value
  * Existing authoritative balances could be silently reduced during profile copying
  * Removed the upper clamp
  * Preserved valid balances up to 2,147,483,647
  * Preserved the existing negative-value guard
  * Preserved existing player profile constructors and JSON contracts
  * Added player-profile regression tests
  * Added backend DTO high-balance regression tests
  * Added Knockout backend-authoritative fallback regression tests

* Implemented restricted PostgreSQL runtime-role integration tests:
  * Dedicated temporary non-superuser role created
  * Separate authenticated PostgreSQL runtime connection used
  * Runtime role does not own protected economy tables
  * Legitimate registration tested
  * Opening snapshot persistence tested
  * Login and refresh-token rotation tested
  * Refresh-token replay revocation tested
  * GP credit and debit tested
  * Durable replay tested
  * Insufficient-funds rejection tested
  * Audit UPDATE/DELETE/TRUNCATE attempts rejected
  * Trigger disabling attempts rejected
  * Protected schema/table/function modification attempts rejected
  * Unauthorized profile attribute changes rejected
  * Unauthorized initial-balance selection rejected
  * Temporary roles and connections cleaned up after testing

* Documented production deployment requirements:
  * Migration 003 must be applied before starting updated registration workers
  * Old registration workers must be drained before the migration backfill
  * Unrestricted mixed-version registration deployment is unsafe
  * Opening-snapshot coverage must be verified before economy activation
  * Migration and application database credentials must be separated
  * Runtime database credentials must not own audit tables or disable their protections
  * Production grants and rollout ordering remain subject to deployment verification
  * Direct database updates to player balances remain a privilege/trust-boundary consideration

* Updated backend and project documentation:
  * `backend/README.md`
  * `backend/src/economy/README.md`
  * `docs/Architecture.md`
  * `docs/Persistence_Map.md`
  * GP persistence and transaction ownership
  * Opening-balance behavior
  * Internal economy service responsibilities
  * Durable mutation/idempotency persistence
  * Deployment sequencing
  * PostgreSQL least-privilege requirements
  * Explicitly deferred GP business integrations

* Completed independent manual review of eight critical files:
  * `backend/migrations/003_game_points_ledger.sql`
  * `backend/src/economy/gp_service.ts`
  * `backend/src/transaction.ts`
  * `backend/src/economy/gp_repository.ts`
  * `backend/src/economy/gp_intent.ts`
  * `backend/src/auth/auth_repository.ts`
  * `lib/features/auth/domain/models/player_profile.dart`
  * `backend/test/integration/gp_runtime_role_cases.ts`

* Preserved existing gameplay and competitive functionality:
  * No gameplay changes
  * No Precision Points scoring changes
  * No GP reward or pricing rule changes
  * No League business rule changes
  * No Knockout business rule changes
  * No public arbitrary-GP mutation route
  * No server-authoritative run reward activation
  * No backend League/Knockout fee execution
  * No purchase or ads integration
  * Flutter mock runtime remains the default
  * Backend runtime remains opt-in

---

### 📁 Files Changed

Backend migration:

* `backend/migrations/003_game_points_ledger.sql`

Backend GP economy production code:

* `backend/src/economy/gp_intent.ts`
* `backend/src/economy/gp_repository.ts`
* `backend/src/economy/gp_service.ts`

Backend authentication integration:

* `backend/src/auth/auth_repository.ts`

Backend unit tests:

* `backend/test/gp_service.test.ts`
* `backend/test/auth_registration_gp.test.ts`
* `backend/test/auth_service.test.ts`
* `backend/test/migrations.test.ts`

Backend PostgreSQL integration tests:

* `backend/test/integration/gp_schema_cases.ts`
* `backend/test/integration/gp_service_cases.ts`
* `backend/test/integration/registration_gp_cases.ts`
* `backend/test/integration/gp_runtime_role_cases.ts`
* `backend/test/integration/postgres.test.ts`

Flutter production code:

* `lib/features/auth/domain/models/player_profile.dart`

Flutter tests:

* `test/features/auth/domain/models/player_profile_test.dart`
* `test/features/auth/data/dto/player_profile_dto_test.dart`
* `test/features/knockout/presentation/screens/knockout_home_screen_test.dart`

Backend documentation:

* `backend/README.md`
* `backend/src/economy/README.md`

Project documentation:

* `docs/Architecture.md`
* `docs/Persistence_Map.md`

Final status documentation:

* `docs/App_Dev_Status.md`

---

### ⚠️ Notes / Decisions

* Session 46 establishes the first persistent server-side GP economy transaction foundation.
* PostgreSQL `stoppy_auth.players.game_points` remains the authoritative current GP balance.
* The GP ledger is an audit history, not a second competing balance store.
* The existing player balance is represented by an opening snapshot.
* Opening snapshots do not add GP to a player's balance.
* Existing player GP balances were preserved during migration 003.
* New registrations continue to begin with exactly 5 GP.
* New registrations create the player, opening snapshot, authentication session and refresh-token credentials atomically.
* The economy service requires an opening snapshot before executing GP balance mutations.
* Accounts without an opening snapshot fail closed rather than receiving an invented credit.
* The GP ledger contains immutable accounting movements.
* GP mutation records contain immutable final semantic outcomes.
* PostgreSQL constraints enforce valid movement arithmetic and nonnegative recorded balances.
* Logical GP source uniqueness prevents repeated credits or charges for the same source.
* Mutations and ledger entries are linked to the same player.
* Ledger entries cannot reference definitively rejected mutations.
* Accepted GP movements update the authoritative balance and record the mutation and ledger entry in one transaction.
* Rejected GP operations do not change the balance.
* Insufficient funds is a definitive business rejection.
* Balance overflow is a definitive business rejection.
* Duplicate logical sources are rejected.
* Durable idempotency keys are scoped by player, operation name and operation version.
* Request fingerprints are generated from canonical validated business intent.
* JSON object property order does not affect the fingerprint.
* JSON value types and array order remain significant.
* Reusing the same key for a different intent results in an idempotency conflict.
* Replaying the same committed intent returns its original semantic outcome.
* Historical replay balance values are not authoritative current balances.
* Concurrent GP operations on the same player are serialized using PostgreSQL row locking.
* Database updates use guarded arithmetic with widened integer calculations.
* The supported persisted GP balance range is defined by PostgreSQL's nonnegative signed integer domain.
* No artificial upper limit of 999,999 GP was introduced.
* Flutter `PlayerProfile.copyWith()` now preserves valid authoritative GP balances above 999,999.
* The existing negative-value copy behavior remains unchanged.
* PostgreSQL transactions preserve rollback and uncertain-COMMIT safeguards from Session 44.
* No automatic retry occurs after uncertain COMMIT outcomes.
* Explicit retries must reuse the same mutation identity and idempotency key.
* Infrastructure failures are not converted into definitive business rejections.
* The economy service is an internal trusted backend component.
* Authentication and business eligibility must be enforced by future trusted callers.
* Mobile clients must never choose arbitrary authoritative GP credits, debits or balances.
* The server does not currently validate submitted competitive runs.
* GP rewards for completed runs remain outside the current backend implementation.
* Daily GP rewards remain outside the current backend implementation.
* Warmup GP rewards remain outside the current backend implementation.
* League entry and re-entry fees remain outside the current backend business implementation.
* Knockout registration fees remain outside the current backend business implementation.
* GP purchase verification and fulfillment remain unimplemented.
* Rewarded ads and ads-removal business integrations remain deferred.
* No public HTTP endpoint was added for arbitrary GP credits or debits.
* Existing Flutter League and Knockout backend client contracts remain unchanged.
* Real server-side competitive endpoints remain future work.
* Weekly League and monthly Knockout settlement remain future server responsibilities.
* Server-authoritative run scoring and anti-cheat remain pending.
* The existing mock runtime remains the default.
* The real backend runtime remains opt-in.
* Session 46 does not establish complete end-to-end gameplay against the real backend.
* The migration runner must apply migration 003 before the updated registration code is deployed.
* Old registration workers must stop accepting registrations before migration 003 runs.
* Mixed old/new registration workers can create accounts without opening snapshots if deployment ordering is not controlled.
* Existing players must be checked for missing opening snapshots before activating economy business flows.
* Production runtime database credentials must be separate from privileged migration credentials.
* Runtime credentials must not own audit tables or possess protected DDL/trigger-disabling privileges.
* Restricted-role integration tests demonstrate the intended permission model in a disposable PostgreSQL environment.
* Local restricted-role tests do not verify actual production database credentials or grants.
* Production permissions and rollout procedures remain mandatory deployment checks.
* Runtime access to `UPDATE (game_points)` is necessary for the current internal service implementation.
* PostgreSQL ledger constraints do not independently enforce that every possible direct balance update has a matching ledger movement.
* Avoiding unauthorized direct balance updates remains dependent on trusted application code, database access control and future security review.
* Stronger database-level coupling between balance updates and ledger movements may be considered before production if the threat model requires it.
* The final independent review found no approval-blocking defect in the eight inspected critical files.
* One initial observation about conservative COMMIT error classification was resolved by reviewing `transaction.ts`.
* The original Flutter high-balance compatibility defect was corrected and regression-tested.
* Automated test results were reported by Codex.
* Local PostgreSQL tests used a disposable database and restricted test credentials where applicable.
* The production database was not deployed or validated.
* No real mobile-to-backend GP economy integration test was performed.
* No production GP rewards, fees or purchases were activated.
* No commit or push was performed during the reported implementation and review.

---

### 🧪 Validation

* [x] GP persistence architecture audit completed
* [x] Existing economy and profile rules reviewed
* [x] PostgreSQL player balance schema reviewed
* [x] Migration 003 implemented
* [x] Existing migration checksums preserved
* [x] Opening-balance backfill tested
* [x] Existing balances preserved during backfill
* [x] Zero-GP opening snapshots tested
* [x] Duplicate opening snapshots rejected
* [x] Ledger arithmetic constraints tested
* [x] Ledger overflow protection tested
* [x] Duplicate logical source constraints tested
* [x] Cross-player mutation association constraints tested
* [x] Audit record immutability tested
* [x] Migration rollback behavior tested
* [x] Atomic GP credit tested
* [x] Atomic GP debit tested
* [x] Insufficient-funds handling tested
* [x] GP balance overflow handling tested
* [x] Concurrent credits tested
* [x] Concurrent debits tested
* [x] Concurrent credit/debit interaction tested
* [x] PostgreSQL lock contention verified
* [x] Accepted idempotency replay tested
* [x] Definitive rejection replay tested
* [x] Idempotency fingerprint conflicts tested
* [x] Duplicate logical source behavior tested
* [x] Cross-player idempotency separation tested
* [x] Transaction failure rollback tested
* [x] Uncertain COMMIT outcomes tested
* [x] Durable mutation replay tested
* [x] GP ledger reconciliation tested
* [x] New registration opening-snapshot creation tested
* [x] Initial 5 GP balance preserved
* [x] Registration rollback behavior tested
* [x] Concurrent registration tested
* [x] Duplicate username behavior tested
* [x] Existing account compatibility tested
* [x] Authentication/profile compatibility tested
* [x] Login and refresh-token lifecycle regression tested
* [x] Internal GP service availability after registration tested
* [x] Final cross-component integration audit completed
* [x] Flutter high-balance defect identified and corrected
* [x] Flutter high-balance model regression tests passed
* [x] High-balance DTO decoding tested
* [x] Knockout authoritative balance projection tested
* [x] Restricted PostgreSQL runtime identity tested
* [x] Restricted-role authentication operations tested
* [x] Restricted-role economy operations tested
* [x] Restricted-role ledger rewrite denial tested
* [x] Restricted-role trigger disabling denied
* [x] Restricted-role protected DDL denied
* [x] Temporary PostgreSQL role cleanup verified
* [x] Deployment sequencing documented
* [x] Runtime/migration privilege separation requirements documented
* [x] `003_game_points_ledger.sql` manually reviewed
* [x] `gp_service.ts` manually reviewed
* [x] `transaction.ts` manually reviewed
* [x] `gp_repository.ts` manually reviewed
* [x] `gp_intent.ts` manually reviewed
* [x] `auth_repository.ts` manually reviewed
* [x] `player_profile.dart` manually reviewed
* [x] `gp_runtime_role_cases.ts` manually reviewed
* [x] Backend typecheck passed
* [x] Backend build passed
* [x] Backend unit tests passed — 95 tests
* [x] PostgreSQL integration tests passed — 66 tests
* [x] Focused migration tests passed — 9 tests
* [x] `flutter analyze` passed
* [x] Full Flutter test suite passed — 648 tests
* [x] `git diff --check` passed

Final automated validation commands reported by Codex:

```bash
cd backend
npm run typecheck
npm run build
npm test
env NODE_ENV=test TEST_DATABASE_URL=postgresql://stoppy@127.0.0.1:55446/stoppy_gp_test npm run test:integration
node --import tsx --test test/migrations.test.ts
```

Flutter and repository validation:

```bash
flutter analyze
flutter test --reporter compact
git diff --check
```

Recorded automated validation results:

* `npm run typecheck` — passed
* `npm run build` — passed
* `npm test` — **95 tests passed**
* PostgreSQL integration — **66 tests passed**
* Focused migration tests — **9 tests passed**
* `flutter analyze` — no issues
* `flutter test` — **648 tests passed**
* `git diff --check` — passed
* Total primary automated test suites — **809 passed, 0 failed**
* Focused migration tests were executed separately and are not added again to the primary total

Manual validation:

* Eight critical Session 46 files reviewed individually.
* GP ledger migration and constraints reviewed.
* GP transaction, locking and balance update logic reviewed.
* Durable mutation idempotency and replay logic reviewed.
* Transaction BEGIN/COMMIT/ROLLBACK safeguards reviewed.
* GP intent canonicalization and fingerprinting reviewed.
* Atomic new-player registration and opening-snapshot creation reviewed.
* Flutter high-balance compatibility correction reviewed.
* Restricted PostgreSQL role and audit-protection tests reviewed.
* No additional approval-blocking defect identified in the inspected implementation.
* Production deployment credentials, grants and rollout gates remain unverified.
* No real mobile-to-backend GP business flow was executed.
* Session 46 accepted as technically complete within its agreed scope.

---

### 📌 Next Session

**Proposed:** Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning

Planned focus (to confirm when opening the next session):

* [ ] Review the completed Session 46 GP repository and service contracts
* [ ] Review existing Flutter run completion and GP reward workflows
* [ ] Review existing League and Knockout backend client mutation contracts
* [ ] Identify trusted server-side sources for GP earning and spending
* [ ] Define the authoritative player identity requirements for GP business operations
* [ ] Define the server-side run identity and validation requirements
* [ ] Review the existing anti-cheat architecture and untrusted client run claims
* [ ] Determine how validated run completion will authorize GP rewards
* [ ] Define the durable source identity for each future GP reward
* [ ] Define daily GP uniqueness and reward eligibility
* [ ] Review Europe/Lisbon calendar-day and DST requirements
* [ ] Define warmup run eligibility and reward validation
* [ ] Define League entry fee validation and transaction requirements
* [ ] Define Knockout registration fee validation and transaction requirements
* [ ] Determine which first business integration can be implemented safely without trusting client balances or scores
* [ ] Define atomic relationships between future business records and GP mutations
* [ ] Define retry and idempotency requirements for client-facing business operations
* [ ] Identify necessary backend persistence and API contract changes
* [ ] Identify Flutter/backend integration boundaries
* [ ] Prepare deterministic backend unit and PostgreSQL integration tests
* [ ] Preserve existing Flutter gameplay and economy rules
* [ ] Preserve the default Flutter mock runtime

Session boundary:

* The exact Session 47 scope is proposed and must be approved before implementation.
* Do not activate GP rewards from unverified client run submissions.
* Do not allow clients to choose authoritative GP amounts or balances.
* Do not trust client-supplied player identities or competitive scores.
* Do not introduce arbitrary GP credit/debit endpoints.
* Reuse Session 46 transactions, ledger and durable idempotency infrastructure.
* Preserve all existing GP earning, spending and pricing rules.
* Keep League and Knockout lifecycle business decisions server-authoritative.
* Resolve calendar-day and timezone semantics before implementing daily rewards.
* Preserve append-only PostgreSQL migrations.
* Keep development incremental, independently testable and reviewable.

---

### 📊 Progress Update

* ✅ Sessions 1–45 — Completed, including intermediate refinement sessions and superseded functionality
* ✅ Session 46 — Backend Player Profile + Game Points Persistence Foundation
* ⏳ Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning (proposed)

---

### 🧭 Current State

Last completed session: **Session 46 — Backend Player Profile + Game Points Persistence Foundation**

Status: **Completed ✅**

Next proposed session: **Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning**

Current backend state:

* Node.js 24, TypeScript and Fastify application server foundation implemented
* PostgreSQL connectivity and transactional migration infrastructure implemented
* Health and readiness endpoints implemented
* PostgreSQL player account and authentication session persistence implemented
* Registration, login, refresh and authenticated profile endpoints implemented
* Argon2id password hashing implemented
* EdDSA JWT signing and verification implemented
* PostgreSQL session validation and refresh-token replay revocation implemented
* Server-authoritative authenticated player identity infrastructure implemented
* PostgreSQL transaction and connection lifecycle protections implemented
* PostgreSQL economy schema introduced through migration 003
* Immutable GP ledger and durable mutation records implemented
* Existing GP balances documented through opening snapshots
* New registrations atomically create opening snapshots
* Initial GP balance remains exactly 5
* Internal atomic GP credit/debit service implemented
* Concurrency-safe GP balance updates implemented
* Durable idempotency, fingerprinting and replay implemented
* GP ledger reconciliation supported through opening balances and committed movements
* Flutter high-balance profile compatibility corrected
* PostgreSQL restricted-role economy/authentication integration tests implemented
* Backend unit and PostgreSQL integration tests passing
* Flutter mock runtime remains the default
* Existing Flutter authentication REST contracts preserved
* Existing Flutter League and Knockout backend client contracts preserved
* GP business reward and fee endpoints remain unimplemented
* Server-authoritative run validation remains unimplemented
* Real backend League and Knockout business endpoints remain unimplemented
* Server-authoritative Precision Points and anti-cheat remain pending
* GP purchase and ads business integrations remain pending
* Mobile-to-backend end-to-end gameplay validation remains pending
* Production PostgreSQL roles, grants and deployment ordering remain unverified
* Controlled migration deployment and opening-snapshot verification remain required
* Direct SQL balance updates remain a database trust-boundary consideration
* Production deployment remains pending

Future session policy:

* Keep implementation sessions narrowly scoped and independently testable
* Continue reviewing Codex changes before marking sessions completed
* Preserve Flutter gameplay and existing competitive rules
* Keep authenticated identity and competitive state server-authoritative
* Preserve mock repositories as the default until real backend integration is ready
* Reuse the completed Session 45 authentication infrastructure
* Reuse the completed Session 46 GP ledger and internal transaction service
* Never trust client-supplied player identities, GP balances or authoritative scores
* Require trusted business evidence before awarding or charging GP
* Require atomic mutation idempotency and request fingerprint verification
* Treat submitted runs as untrusted claims until complete server validation exists
* Preserve explicit retry semantics without unsafe automatic retries
* Keep League and Knockout settlement and authoritative calculations on the server
* Address Europe/Lisbon timezone and DST correctness before production scheduling
* Introduce real Simulator end-to-end tests when compatible backend endpoints are available
* Keep PostgreSQL migrations append-only and checksum-protected
* Preserve PostgreSQL transaction and connection lifecycle safeguards
* Keep production runtime database privileges separate from migration privileges
* Verify ledger integrity, opening-snapshot coverage and deployment safety before production
* Preserve authentication security, JWT verification and refresh-token replay protection
* Maintain comprehensive backend unit, PostgreSQL integration and Flutter regression tests
* Do not introduce gameplay or economy redesigns without an explicitly approved scope

---

## 🔄 Session Update

### Session: Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning

### Status:

✅ Completed

---

### 🎯 Objective

Extend the persistent and transaction-safe Game Points (GP) economy foundation completed in Session 46 by preparing authoritative GP business integrations and implementing the first internal server-side business operation using the existing financial infrastructure.

Review the current Flutter gameplay reward mechanisms, League and Knockout participation fees, daily and warmup GP rewards, purchase and advertising boundaries, and existing competitive run submission contracts.

Identify which operations can safely authorize GP movements without relying on unverified client-side scores, balances, eligibility claims or timestamps.

Introduce reusable transaction-bound GP execution, allowing future business services to combine domain persistence and financial movements within a single PostgreSQL transaction.

Implement the first authoritative GP business integration through internal Knockout tournament registration, including trusted tournament eligibility, a fixed 25 GP registration fee, durable registration persistence, exact financial source attribution, business-level idempotency, concurrency protection and recovery from uncertain COMMIT outcomes.

Define the evidence and validation requirements for future server-authoritative gameplay runs and GP rewards without prematurely implementing an incomplete anti-cheat or scoring system.

Preserve the existing Flutter mock runtime, gameplay mechanics, Precision Points calculations, League and Knockout business rules, authentication infrastructure, GP economy invariants and existing backend API contracts.

Public Knockout registration endpoints, tournament lifecycle automation, server-authoritative run validation, League fee execution, gameplay GP rewards, purchases, advertising integration and production deployment remain outside this session.

---

### 📦 Deliverables

* [x] Session 46 GP economy foundation reviewed
* [x] Existing GP earning and spending mechanisms inventoried
* [x] Existing Flutter reward calculation responsibilities reviewed
* [x] League and Knockout participation fee workflows reviewed
* [x] Daily and warmup GP reward eligibility reviewed
* [x] Purchase and rewarded-ad economy boundaries reviewed
* [x] Existing backend competitive run submission contracts reviewed
* [x] Trusted server-side GP business evidence requirements identified
* [x] Server-authoritative run validation requirements documented
* [x] Existing client-submitted run evidence limitations identified
* [x] Future run identity, event validation and PP recalculation requirements defined
* [x] Future daily GP uniqueness and timezone requirements reviewed
* [x] Future League fee transaction requirements reviewed
* [x] Knockout registration selected as the first safe GP business integration
* [x] Session 47 implementation scope divided into independently reviewable stages
* [x] Transaction-bound GP executor implemented
* [x] `GpExecutor` introduced as a reusable internal economy component
* [x] Existing `GpService` refactored to reuse `GpExecutor`
* [x] Standalone GP service behavior preserved
* [x] Existing GP request validation and fingerprinting preserved
* [x] Existing GP idempotency and replay behavior preserved
* [x] Existing GP ledger and balance arithmetic protections preserved
* [x] Outer-transaction GP execution supported
* [x] Multiple GP operations within one transaction supported
* [x] Outer-transaction rollback guarantees tested
* [x] Existing uncertain-COMMIT handling preserved
* [x] No nested financial transactions introduced
* [x] Append-only migration `004_knockout_registration.sql` created
* [x] Migrations 001–003 preserved unchanged
* [x] PostgreSQL schema `stoppy_knockout` created
* [x] Trusted tournament catalog persistence implemented
* [x] `stoppy_knockout.tournaments` table created
* [x] `stoppy_knockout.registrations` table created
* [x] `stoppy_knockout.registration_operations` table created
* [x] Unique monthly tournament identity implemented
* [x] Authoritative registration window persistence implemented
* [x] Unique player/tournament registration constraint implemented
* [x] Durable registration business outcomes implemented
* [x] Registration business idempotency persistence implemented
* [x] Immutable registration and operation audit protections implemented
* [x] Successful registration financial evidence requirements implemented
* [x] Same-player GP debit reference integrity implemented
* [x] Exact 25 GP registration fee reference integrity implemented
* [x] Accepted financial mutation association enforced
* [x] Registration fee movement reuse prevented
* [x] Cross-purpose financial attribution defect identified and corrected
* [x] Exact Knockout registration financial source attribution enforced
* [x] Existing GP ledger migration checksum preserved
* [x] Fresh PostgreSQL installation and upgrade compatibility tested
* [x] Internal `KnockoutRegistrationService` implemented
* [x] Transaction-bound `KnockoutRegistrationRepository` implemented
* [x] Fixed server-authoritative Knockout registration fee implemented
* [x] Trusted player and tournament identities required
* [x] Existing tournament eligibility validation implemented
* [x] Registration admission window validation implemented
* [x] Registration duplicate prevention implemented
* [x] Atomic 25 GP debit and registration persistence implemented
* [x] Atomic business outcome persistence implemented
* [x] Catalog-before-player locking protocol implemented
* [x] Deterministic registration identity implemented
* [x] Stable financial intent reconstruction implemented
* [x] Business-level accepted outcome replay implemented
* [x] Business-level rejected outcome replay implemented
* [x] Idempotency-key conflict detection implemented
* [x] Explicit uncertain-COMMIT recovery implemented
* [x] No automatic retry after uncertain transactions
* [x] Missing opening-snapshot fail-closed behavior preserved
* [x] Financial source conflicts handled safely
* [x] Registration timestamp consistency defect identified and corrected
* [x] PostgreSQL microsecond-precision admission validation preserved
* [x] Opening-inclusive and closing-exclusive registration boundaries enforced
* [x] Consistent registration and business outcome timestamps implemented
* [x] Historical timestamps preserved during replay
* [x] Backward database clock changes handled for completion timestamps
* [x] Concurrent same-player registration safety tested
* [x] Concurrent different-player registration safety tested
* [x] Concurrent tournament closure protection tested
* [x] Concurrent GP spending protection tested
* [x] Transaction failure injection and rollback tested
* [x] Restricted PostgreSQL runtime-role tests extended
* [x] Knockout financial evidence rewrite protections tested
* [x] Restricted runtime tournament provisioning denial tested
* [x] Timestamp column-specific INSERT privilege requirements documented
* [x] Final financial security and transaction-integrity audit completed
* [x] Final business idempotency and recovery audit completed
* [x] Final concurrency and locking audit completed
* [x] Final timestamp and registration-window audit completed
* [x] Final PostgreSQL migration and permission audit completed
* [x] Five critical Session 47 implementation and test files manually reviewed
* [x] Existing transaction utility manually reviewed
* [x] Relevant backend documentation updated
* [x] Existing Flutter mock runtime preserved
* [x] Existing gameplay and competitive rules preserved
* [x] No public Knockout registration endpoint activated
* [x] No arbitrary GP credit/debit endpoint introduced
* [x] No Flutter production changes introduced
* [x] No tournament lifecycle jobs introduced
* [x] `npm run typecheck` passed
* [x] `npm run build` passed
* [x] `npm test` passed — 105 tests
* [x] PostgreSQL integration tests passed — 118 tests
* [x] Focused migration tests passed — 9 tests
* [x] `flutter analyze` passed
* [x] `flutter test` passed — 648 tests
* [x] `git diff --check` passed
* [x] Final Session 47 audit verdict: PASS

---

### 🛠️ Work Done

* Completed the initial GP business integration architecture review:
  * Reviewed the existing Session 46 GP service and repository contracts
  * Reviewed Flutter gameplay completion and GP reward calculations
  * Reviewed existing League entry and re-entry behavior
  * Reviewed existing Knockout registration behavior
  * Reviewed GP purchase packs and ads-removal behavior
  * Reviewed rewarded advertising continuation behavior
  * Reviewed existing backend League and Knockout run submission contracts
  * Identified server-authoritative eligibility and ownership requirements
  * Distinguished implemented backend functionality from mock-only economy behavior

* Confirmed the existing GP earning and spending rules:
  * Newly registered players start with 5 GP
  * Completed League and Knockout runs award 1 GP under existing client-side rules
  * Warmup completion awards 1 GP when reaching at least 10,000 PP
  * The first completed run of a calendar day awards 2 additional GP under existing client rules
  * Weekly League entry and re-entry cost 10 GP
  * Monthly Knockout registration costs 25 GP
  * Existing GP purchase packs contain 10 GP and 25 GP
  * Rewarded advertisements currently authorize gameplay continuation rather than GP credits
  * No existing GP earning or pricing rule was changed

* Identified the limitations of existing client-authoritative run completion:
  * Flutter currently controls gameplay progression and collision outcomes
  * Flutter calculates Precision Points locally
  * Client-side run submissions do not contain enough independently verifiable evidence
  * Submitted scores cannot currently authorize trusted backend GP rewards
  * Client-controlled timestamps cannot independently establish reward eligibility
  * Run identity and competitive ownership must be issued and verified by the server
  * Future run validation requires versioned gameplay configurations and authoritative progression checks
  * Future validation must reconstruct collision, timing and score outcomes
  * Future validation must account for continuation, retries and duplicate submissions
  * Replaying client-generated event data alone does not prove legitimate human interaction
  * Server-authoritative run validation remains a separate future implementation

* Identified future reward integration requirements:
  * Completed-run rewards require trusted terminal run evidence
  * Warmup rewards require validated PP and authoritative eligibility
  * Daily rewards require durable player/day uniqueness
  * Daily reward calendar policy must be approved before implementation
  * Europe/Lisbon timezone and DST transitions require explicit handling
  * Server-side run completion instants must be defined independently of delayed client submission
  * Cross-midnight and cross-season run ownership require additional contract decisions
  * All reward sources require stable server-authoritative identifiers
  * No reward endpoint based solely on client assertions was introduced

* Selected internal Knockout registration as the first GP business integration:
  * Registration fee is a fixed server rule
  * The business operation does not require competitive score validation
  * Existing PostgreSQL authentication identifies players authoritatively
  * Existing GP executor can perform the financial debit
  * Tournament eligibility can be based on trusted persisted catalog records
  * League entry requires additional division placement and reservation logic
  * Purchases require external payment verification
  * Gameplay rewards require authoritative run evidence
  * Internal Knockout registration was selected as the smallest defensible atomic business operation

* Implemented transaction-bound `GpExecutor`:
  * Added reusable transaction-bound GP credit and debit operations
  * Preserved existing GP command validation
  * Preserved deterministic fingerprint generation
  * Preserved accepted and rejected mutation replay
  * Preserved idempotency conflict detection
  * Preserved duplicate financial source protection
  * Preserved missing opening-snapshot safeguards
  * Preserved player row locking
  * Preserved nonnegative GP balance requirements
  * Preserved PostgreSQL integer overflow protections
  * Preserved atomic balance, mutation and ledger updates
  * Reused the caller-provided database connection
  * Introduced no independent connection acquisition
  * Introduced no transaction-control SQL inside the executor
  * Introduced no automatic retries

* Refactored the existing standalone `GpService`:
  * Delegated financial execution to the new `GpExecutor`
  * Retained standalone transaction ownership
  * Retained READ COMMITTED transaction isolation
  * Retained pre-acquisition command validation and snapshotting
  * Retained existing service interfaces
  * Retained infrastructure failure classification
  * Retained conservative uncertain-COMMIT classification
  * Preserved historical outcome and current balance separation
  * Preserved existing Session 46 compatibility

* Verified transaction composition:
  * Multiple GP operations can execute within one outer transaction
  * Provisional GP changes remain invisible to external connections before commit
  * Outer-transaction rollback removes associated financial changes
  * Business services can combine financial and business persistence atomically
  * The caller remains responsible for transaction ownership
  * The caller must propagate execution failures for rollback
  * Catalog locking must precede player locking when required by business operations

* Created migration `004_knockout_registration.sql`:
  * Added schema `stoppy_knockout`
  * Added trusted tournament catalog persistence
  * Added player tournament registration persistence
  * Added durable business registration operation outcomes
  * Added UUID primary keys
  * Added foreign key relationships to existing authenticated players
  * Added unique monthly tournament identity
  * Added unique player/tournament registration constraints
  * Added operation-scoped idempotency uniqueness
  * Added versioned request fingerprint persistence
  * Added business rejection reason constraints
  * Added accepted/rejected outcome consistency constraints
  * Added immutable audit protections
  * Preserved migrations 001–003 unchanged

* Implemented trusted tournament catalog persistence:
  * Server-owned tournament UUID
  * Unique first-of-month Portugal-calendar label
  * Tournament name
  * Authoritative registration opening and closing instants
  * Authoritative tournament start instant
  * Controlled tournament status values
  * Database constraints for invalid date intervals
  * No automatic tournament creation
  * No public tournament provisioning endpoint
  * No tournament lifecycle or scheduling jobs

* Implemented durable registration persistence:
  * Server-generated registration UUID
  * Foreign keys to trusted tournament and player records
  * Maximum one registration per player per tournament
  * Persistent registration timestamp
  * Reference to the associated GP ledger movement
  * Reference to the associated GP mutation
  * Unique registration fee movement association
  * Database-enforced financial attribution constraints
  * Append-only registration audit protection

* Identified and corrected a financial attribution defect:
  * Original migration 004 required a same-player accepted debit of 25 GP
  * Original constraints did not establish the debit's precise business purpose
  * A PostgreSQL regression reproduced the cross-purpose attribution vulnerability
  * Financial references were strengthened to require the correct source type
  * Required financial `source_type` is `knockout_registration`
  * Required `source_id` identifies the exact tournament UUID and registration UUID
  * Generated columns enforce the expected financial source identity
  * Different-purpose debit movements cannot finance Knockout registrations
  * A fee movement cannot be reused for multiple registrations
  * The migration correction was made while migration 004 remained confined to disposable environments
  * Migrations 001–003 and their checksums remained unchanged

* Implemented durable business registration operations:
  * Player-scoped operation identity
  * Operation name and version
  * Idempotency key
  * Request fingerprint and fingerprint version
  * Trusted resolved tournament reference
  * Accepted and rejected outcome statuses
  * Registration reference for accepted outcomes
  * Semantic rejection reason for rejected outcomes
  * Historical semantic outcome JSON
  * Creation and completion timestamps
  * Durable business replay support
  * Append-only operation audit protection

* Implemented `KnockoutRegistrationRepository`:
  * Transaction-bound PostgreSQL persistence
  * Shared tournament catalog advisory locking
  * Trusted tournament status retrieval
  * Existing business operation lookup
  * Existing registration detection
  * Authoritative registration window evaluation
  * Registration insertion
  * Business outcome persistence
  * Parameterized SQL queries
  * No independent transaction or commit ownership
  * No tournament provisioning responsibility

* Implemented `KnockoutRegistrationService`:
  * Internal `register({ playerId, tournamentId, idempotencyKey })` interface
  * Trusted server-side player identity requirement
  * Trusted existing tournament identity requirement
  * Fixed authoritative 25 GP registration fee
  * Explicit READ COMMITTED transaction
  * Tournament advisory lock acquired before player lock
  * Existing business operation replay checked under the player lock
  * Registration window and tournament state validated
  * Existing player registration checked
  * Insufficient-funds handling implemented
  * Atomic GP debit through `GpExecutor`
  * Successful registration created only after an accepted debit
  * Business outcome persisted inside the same transaction
  * Idempotency conflicts returned without a second debit
  * Missing-player handling implemented
  * Infrastructure errors sanitized
  * Uncertain COMMIT outcomes classified conservatively
  * No automatic retries
  * No HTTP route activation

* Implemented exact Knockout financial identity:
  * Financial operation name `knockout_registration_fee`
  * Financial operation version 1
  * Same business idempotency key used by the financial operation
  * Fixed debit amount of 25 GP
  * Financial reason `knockout_registration`
  * Financial source type `knockout_registration`
  * Financial source ID formed from tournament UUID and registration UUID
  * Business context records tournament and registration identities
  * Accepted financial mutation and ledger identities retained
  * Registration references the exact accepted financial evidence
  * Independent financial mutations cannot be substituted for the intended operation

* Implemented deterministic registration identity and recovery:
  * Domain-separated SHA-256 derivation
  * Deterministic UUIDv8 registration identity
  * Identity derived from the validated logical intent and idempotency key
  * Identical explicit retries reconstruct the same registration identity
  * Financial intent remains stable when recovering from uncertain COMMIT
  * Changed tournament targeting produces a business idempotency conflict
  * Accepted replay does not debit GP again
  * Rejected replay does not repeat the original financial operation
  * Historical business outcome remains unchanged after balance changes
  * Historical business outcome remains unchanged after tournament closure
  * A genuinely new attempt requires a new idempotency key
  * No automatic replay was introduced

* Implemented concurrency protection:
  * Shared advisory lock acquired for tournament admission
  * Player row lock acquired before GP and business operations
  * Same-player registration attempts serialized
  * Concurrent same-key requests recover the original outcome
  * Concurrent different-key duplicate registrations cannot charge twice
  * Different players can register independently under shared tournament locks
  * Financial spending against the same player balance remains serialized
  * Future tournament closure writers must acquire the matching exclusive advisory lock
  * Tournament admission and closure races tested
  * Lock timeout behavior tested
  * No unsafe alternative lock ordering introduced

* Implemented authoritative registration time handling:
  * Opening boundary is inclusive
  * Closing boundary is exclusive
  * Registration eligibility uses PostgreSQL time
  * Eligibility is evaluated after relevant lock waits
  * PostgreSQL microsecond precision preserved
  * JavaScript Date truncation is not used for eligibility decisions
  * Tournament month identity remains a Portugal-calendar label
  * Registration and business outcome timestamps use authoritative database instants
  * Historical timestamps remain stable during replay

* Identified and corrected the registration timestamp defect:
  * Migration 004 initially used `CURRENT_TIMESTAMP` defaults
  * PostgreSQL `CURRENT_TIMESTAMP` represents transaction start time
  * A transaction waiting for locks could be admitted after opening but record an earlier timestamp
  * Admission now captures a fresh authoritative PostgreSQL instant
  * `registered_at` uses the exact admission instant
  * Business `created_at` uses the same admission instant
  * Business `completed_at` uses the finalization clock
  * Completion timestamp is clamped against backward clock changes
  * `completed_at >= created_at` remains guaranteed
  * Replays retain original persisted timestamps
  * Existing response contracts preserved
  * Migration checksums remained unchanged

* Implemented transaction and recovery regression tests:
  * Failure before GP debit
  * Failure after GP debit
  * Failure while inserting the registration
  * Failure while persisting the business outcome
  * Complete rollback of provisional GP and business writes
  * COMMIT acknowledgement lost after persistence
  * COMMIT failure before persistence
  * Explicit same-key recovery
  * Stable financial fingerprint reconstruction
  * Stable financial source and context reconstruction
  * No automatic retry after uncertain COMMIT
  * Transaction setup failures
  * Catalog lock timeout and rollback
  * Missing GP opening-snapshot failures
  * Conflicting financial source identity failures

* Implemented real PostgreSQL concurrency tests:
  * Same-key overlapping registrations
  * Different-key overlapping registrations
  * Different players sharing a tournament
  * Competing GP debit and Knockout registration
  * Tournament closure acquiring the exclusive catalog lock first
  * Registration holding the shared lock before tournament closure
  * PostgreSQL blocking behavior verified through `pg_blocking_pids()`
  * No duplicate registration
  * No double charging
  * No overspending
  * No admission after a completed authoritative closure

* Implemented registration boundary and timestamp tests:
  * Registration before opening rejected
  * Exact opening boundary accepted
  * Exact closing boundary rejected
  * Registration after tournament start rejected
  * Unavailable tournament rejected
  * Closed tournament rejected
  * Microsecond opening and closing boundaries tested
  * Admission after waiting across opening tested
  * Rejection after waiting across closing tested
  * Actual registration timestamp checked against the admission instant
  * Business timestamp consistency verified
  * Backward and forward database clock changes tested
  * Historical timestamp preservation during replay tested

* Extended restricted PostgreSQL runtime-role tests:
  * Legitimate internal Knockout registration tested
  * Existing financial mutation and ledger permissions preserved
  * Runtime role prevented from provisioning arbitrary tournaments
  * Protected audit rewrite attempts rejected
  * Protected schema and privilege escalation attempts rejected
  * No elevated runtime ownership required
  * Column-specific timestamp INSERT grants validated
  * Eight restricted-role integration cases passed in the final audit
  * Production role provisioning remains an operator responsibility

* Completed final Session 47 audit:
  * Reviewed the GP executor and standalone service compatibility
  * Reviewed transaction ownership and rollback
  * Reviewed business and financial idempotency relationships
  * Reviewed registration UUID and financial source derivation
  * Reviewed player and tournament trust boundaries
  * Reviewed registration uniqueness and financial attribution constraints
  * Reviewed concurrent registration behavior
  * Reviewed catalog locking requirements
  * Reviewed registration window semantics
  * Reviewed PostgreSQL clock and timestamp consistency
  * Reviewed migration ordering and compatibility
  * Reviewed audit immutability protections
  * Reviewed restricted runtime permissions
  * Reviewed production deployment assumptions
  * Added missing adversarial regression coverage
  * Corrected a low-severity documentation inconsistency regarding timestamp grants
  * No unresolved Critical or High defects identified
  * Final audit verdict: PASS

* Performed additional independent manual code review:
  * `backend/src/economy/gp_executor.ts`
  * `backend/src/economy/gp_service.ts`
  * `backend/migrations/004_knockout_registration.sql`
  * `backend/src/knockout/knockout_registration_service.ts`
  * `backend/src/knockout/knockout_registration_repository.ts`
  * `backend/test/integration/knockout_registration_cases.ts`
  * `backend/src/transaction.ts`
  * Financial attribution correction reviewed
  * Timestamp correction reviewed
  * Transaction and concurrency tests reviewed
  * No further approval-blocking defect identified in the inspected files

* Updated backend and project documentation:
  * `backend/README.md`
  * `backend/src/economy/README.md`
  * `docs/Backend_Plan.md`
  * `docs/Persistence_Map.md`
  * Internal GP transaction ownership clarified
  * Knockout registration persistence documented
  * Registration fee financial attribution documented
  * Business idempotency and replay responsibilities documented
  * Tournament advisory lock protocol documented
  * Registration timestamp semantics documented
  * Restricted runtime permission requirements documented
  * Deferred HTTP integration and deployment boundaries clarified

* Preserved existing functionality:
  * No Flutter production changes
  * No Flutter gameplay changes
  * No Precision Points scoring changes
  * No GP pricing rule changes
  * No League implementation changes
  * No Knockout UI changes
  * No public registration route activated
  * No public arbitrary-GP mutation route introduced
  * No tournament scheduling or lifecycle jobs implemented
  * No bracket generation implemented
  * No gameplay run-validation activation
  * No gameplay, daily or warmup GP reward activation
  * No purchase or advertising provider verification implemented
  * Flutter mock runtime remains the default
  * Backend runtime remains opt-in

---

### 📁 Files Changed

Backend migration:

* `backend/migrations/004_knockout_registration.sql`

Backend GP economy production code:

* `backend/src/economy/gp_executor.ts`
* `backend/src/economy/gp_service.ts`

Backend Knockout production code:

* `backend/src/knockout/knockout_registration_service.ts`
* `backend/src/knockout/knockout_registration_repository.ts`

Backend unit tests:

* `backend/test/gp_service.test.ts`
* `backend/test/knockout_registration.test.ts`
* `backend/test/migrations.test.ts`

Backend PostgreSQL integration tests:

* `backend/test/integration/gp_service_cases.ts`
* `backend/test/integration/gp_runtime_role_cases.ts`
* `backend/test/integration/knockout_schema_cases.ts`
* `backend/test/integration/knockout_registration_cases.ts`
* `backend/test/integration/postgres.test.ts`

Backend documentation:

* `backend/README.md`
* `backend/src/economy/README.md`

Project documentation:

* `docs/Backend_Plan.md`
* `docs/Persistence_Map.md`

Final status documentation:

* `docs/App_Dev_Status.md`

No Flutter production or test files were changed during Session 47.

Migrations 001, 002 and 003 remained unchanged.

---

### ⚠️ Notes / Decisions

* Session 47 completes the first server-authoritative GP business operation using the persistent economy introduced in Session 46.
* The new Knockout registration service is internal only.
* It is not yet available through a public REST endpoint.
* Flutter Knockout registration remains unchanged.
* End-to-end real-backend Knockout registration is not yet operational.
* The existing Flutter mock runtime remains the default.
* The backend runtime remains opt-in.
* Knockout registration costs exactly 25 GP.
* The fee is defined on the server and cannot be selected by a client.
* Player identity must come from verified server authentication.
* Tournament identity must come from trusted server-side resolution.
* Tournament metadata must already exist in the trusted PostgreSQL catalog.
* No automatic tournament provisioning was implemented.
* A tournament registration is only accepted when the persisted window and authoritative state permit it.
* Registration opening is inclusive.
* Registration closing is exclusive.
* Registration eligibility uses the authoritative PostgreSQL clock after lock waits.
* Tournament month identity represents a trusted Portugal-calendar month.
* Exact registration window scheduling relative to the previous tournament's end remains a future lifecycle decision.
* `GpExecutor` is a reusable transaction-bound internal GP component.
* `GpExecutor` does not begin, commit or roll back transactions independently.
* The outer business service owns the financial transaction boundary.
* Standalone `GpService` retains its existing Session 46 behavior.
* The caller must provide a valid active transaction to `GpExecutor`.
* The caller must propagate execution failures rather than committing partial results.
* Accepted Knockout registration effects belong to one READ COMMITTED transaction.
* A successful Knockout registration and its 25 GP debit commit together or roll back together.
* The registration cannot reference another player's financial movement.
* The registration cannot reference a credit or an incorrect fee amount.
* The registration cannot reference a financial movement for an unrelated purpose.
* The registration financial source is identified by the exact tournament and registration UUIDs.
* The same fee movement cannot finance two registrations.
* A different idempotency key cannot create a second successful registration for the same player/tournament.
* The GP ledger remains the authoritative audit history, while the player table retains the authoritative current GP balance.
* The registration operation stores an immutable historical business outcome.
* Historical outcome balances must not be interpreted as current profile balances.
* Business and financial idempotency are separate but coordinated by the registration service.
* The business operation and financial mutation share the original idempotency key.
* The financial operation has its own operation name and version.
* The registration UUID is deterministically derived from the validated intent and key.
* Identical explicit retries preserve the intended registration identity.
* Replaying an accepted registration does not charge GP again.
* Replaying a rejected registration does not re-evaluate and replace the historical rejection.
* A new legitimate attempt after a definitive rejection requires a new idempotency key.
* Changing the tournament target while reusing the same business key produces an idempotency conflict.
* A future HTTP adapter must preserve original tournament targeting across retries.
* An empty-body registration request must not silently resolve to a different tournament during retry.
* A future HTTP response must distinguish historical registration outcomes from the current player balance.
* Concurrent same-player registrations are serialized through player row locking.
* Tournament catalog locks are acquired before player locks.
* Registration uses a shared tournament advisory lock.
* Future tournament lifecycle writers must acquire the matching exclusive advisory lock before changing catalog state.
* This locking protocol must be respected by all future lifecycle services.
* The existing database uniqueness constraints provide additional protection against concurrent duplicates.
* Infrastructure failures are not recorded as successful business operations.
* Uncertain COMMIT outcomes are classified conservatively.
* An uncertain COMMIT must not be interpreted as a confirmed rollback.
* No automatic retry is performed after an uncertain COMMIT.
* Explicit recovery must reuse the same logical intent and idempotency key.
* `registered_at` and business `created_at` reuse the authoritative admission instant.
* Business `completed_at` is recorded at finalization and clamped against backward clock changes.
* Replay preserves original registration and business timestamps.
* PostgreSQL microsecond precision is preserved for admission decisions.
* Migration 004 introduces the new Knockout persistence schema.
* Migrations 001–003 and their checksums remain unchanged.
* Migration 004 was corrected while confined to disposable development and test databases.
* Production rollout of migration 004 has not been performed.
* The runtime database role must have narrowly scoped permissions for legitimate Knockout registration operations.
* Timestamp columns require appropriate column-specific INSERT grants.
* Restricted-role tests verify the intended permission model in disposable PostgreSQL environments.
* Actual production database roles, grants and credentials remain unverified.
* Tournament catalog provisioning requires privileged, trusted server-side functionality.
* Direct database access by privileged identities remains an operational trust boundary.
* A committed financial debit without its corresponding registration is prevented by the implemented service transaction, not by a general reverse foreign-key constraint.
* Future business services must preserve this transaction-level guarantee.
* No client can currently trigger the internal Knockout registration service through a public HTTP route.
* Existing client-submitted competitive runs remain untrusted claims.
* Server-authoritative run identity, evidence validation and scoring remain unimplemented.
* GP rewards for completed runs remain unimplemented in the real backend.
* Daily GP reward uniqueness and Europe/Lisbon calendar semantics remain pending.
* Warmup eligibility and reward validation remain pending.
* Weekly League entry and re-entry business fee execution remain pending.
* GP purchase receipt verification and fulfillment remain pending.
* Rewarded advertisement verification and continuation integration remain pending.
* Knockout read APIs and tournament lifecycle endpoints remain pending.
* Monthly tournament scheduling, bracket generation and settlement remain pending.
* Production deployment and mobile-to-backend end-to-end validation remain pending.
* The final Codex audit found no unresolved Critical or High defects.
* No production-code or migration correction was required during Part 5.
* One low-severity documentation inconsistency was corrected during Part 5.
* Automated test results were reported by Codex.
* Additional independent manual review found no approval-blocking defect in the inspected implementation.
* No production database or live payment/provider integration was tested.
* No commit or push was performed during the reported Session 47 implementation and review.

---

### 🧪 Validation

* [x] GP business integration architecture reviewed
* [x] Existing Flutter GP reward mechanisms reviewed
* [x] League and Knockout fee responsibilities reviewed
* [x] Future run validation evidence requirements defined
* [x] Future daily and warmup reward requirements reviewed
* [x] First safe business integration selected
* [x] Transaction-bound GP executor implemented
* [x] Standalone GP service compatibility preserved
* [x] Outer-transaction GP execution tested
* [x] Outer-transaction rollback tested
* [x] Multiple GP mutations in one transaction tested
* [x] Accepted and rejected GP mutation replay tested
* [x] GP idempotency fingerprint conflicts tested
* [x] Existing GP ledger integrity preserved
* [x] Missing opening-snapshot failure tested
* [x] Duplicate financial source protection tested
* [x] Migration 004 created
* [x] Fresh migration installation tested
* [x] Upgrade from migration 003 tested
* [x] Migration ordering and checksums tested
* [x] Tournament monthly identity uniqueness tested
* [x] Invalid registration windows rejected
* [x] Duplicate player/tournament registrations rejected
* [x] Business idempotency uniqueness tested
* [x] Accepted and rejected business outcome constraints tested
* [x] Registration financial foreign-key integrity tested
* [x] Cross-purpose financial attribution regression reproduced and corrected
* [x] Exact Knockout fee source attribution tested
* [x] Same-player fee attribution tested
* [x] Exact 25 GP debit reference tested
* [x] Wrong financial purpose rejected
* [x] Wrong tournament/registration source rejected
* [x] Fee movement reuse rejected
* [x] Append-only registration and business outcome protections tested
* [x] Internal Knockout registration service implemented
* [x] Successful registration and debit tested
* [x] Insufficient GP rejection tested
* [x] Duplicate registration rejection tested
* [x] Unknown tournament rejection tested
* [x] Unavailable tournament rejection tested
* [x] Registration-closed rejection tested
* [x] Tournament-already-started rejection tested
* [x] Missing-player behavior tested
* [x] Same-key accepted replay tested
* [x] Same-key rejected replay tested
* [x] Changed tournament intent conflict tested
* [x] Different-key duplicate registration protection tested
* [x] Accepted replay after balance changes tested
* [x] Accepted replay after tournament closure tested
* [x] Rejected replay after eligibility changes tested
* [x] Rejected replay after additional GP funding tested
* [x] Deterministic registration financial identity tested
* [x] Atomic transaction rollback before debit tested
* [x] Atomic transaction rollback after debit tested
* [x] Registration insertion failure rollback tested
* [x] Business outcome persistence failure rollback tested
* [x] Uncertain COMMIT before persistence tested
* [x] Uncertain COMMIT after persistence tested
* [x] Explicit same-key recovery tested
* [x] No automatic retry confirmed
* [x] Concurrent same-key registration tested
* [x] Concurrent different-key registration tested
* [x] Independent different-player registration tested
* [x] Concurrent GP spending tested
* [x] Tournament closure before admission tested
* [x] Tournament closure after admission locking tested
* [x] Catalog advisory lock timeout tested
* [x] PostgreSQL actual lock blocking verified
* [x] Inclusive registration opening tested
* [x] Exclusive registration closing tested
* [x] Microsecond registration boundaries tested
* [x] Admission after a lock wait across opening tested
* [x] Rejection after a lock wait across closing tested
* [x] Registration timestamp consistency tested
* [x] Business completion timestamp ordering tested
* [x] Backward/forward database clock changes tested
* [x] Historical timestamp replay tested
* [x] Restricted-role legitimate registration tested
* [x] Restricted-role tournament provisioning denial tested
* [x] Restricted-role audit rewrite denial tested
* [x] Restricted-role protected DDL denial tested
* [x] Timestamp INSERT permissions tested
* [x] Final security and financial-integrity audit completed
* [x] Final transaction and uncertain-COMMIT audit completed
* [x] Final business idempotency audit completed
* [x] Final concurrency and locking audit completed
* [x] Final timestamp and registration-window audit completed
* [x] Final migration and permission audit completed
* [x] Critical GP executor code manually reviewed
* [x] Standalone GP service compatibility manually reviewed
* [x] Knockout migration 004 manually reviewed
* [x] Knockout registration service manually reviewed
* [x] Knockout registration repository manually reviewed
* [x] Knockout PostgreSQL integration tests manually reviewed
* [x] Transaction utility manually reviewed
* [x] Backend typecheck passed
* [x] Backend build passed
* [x] Backend unit tests passed — 105 tests
* [x] PostgreSQL integration tests passed — 118 tests
* [x] Focused migration tests passed — 9 tests
* [x] `flutter analyze` passed
* [x] Full Flutter test suite passed — 648 tests
* [x] `git diff --check` passed

Final automated validation commands reported by Codex:

```bash
cd backend
npm run typecheck
npm run build
npm test
node --import tsx --test test/migrations.test.ts
env NODE_ENV=test TEST_DATABASE_URL=postgresql://stoppy@127.0.0.1:55447/stoppy_executor_test npm run test:integration
```

Flutter and repository validation:

```bash
flutter analyze
flutter test --reporter compact
git diff --check
```

Recorded automated validation results:

* `npm run typecheck` — passed
* `npm run build` — passed
* `npm test` — **105 tests passed**
* PostgreSQL integration — **118 tests passed**
* Focused migration tests — **9 tests passed**
* `flutter analyze` — no issues
* `flutter test` — **648 tests passed**
* `git diff --check` — passed
* Total primary automated test suites — **871 passed, 0 failed**
* Focused migration tests were executed separately and are not added again to the primary total
* Restricted PostgreSQL runtime-role coverage included 8 passing cases
* No tests were reported as skipped
* PostgreSQL validation used a disposable local database cluster
* The disposable PostgreSQL cluster was stopped after verification

Manual validation:

* Seven critical Session 47 implementation, migration and test files reviewed individually.
* GP transaction ownership and standalone-service compatibility reviewed.
* Knockout registration database constraints reviewed.
* Financial purpose attribution reviewed and corrected.
* Registration business and financial idempotency reviewed.
* Tournament and player locking reviewed.
* PostgreSQL concurrency tests reviewed.
* Transaction rollback and uncertain-COMMIT safeguards reviewed.
* Authoritative registration time and timestamp behavior reviewed.
* No additional approval-blocking defect identified in the inspected implementation.
* Production database privileges and rollout remain unverified.
* No real HTTP registration workflow was activated or tested.
* Session 47 accepted as technically complete within its agreed internal-service scope.

---

### 📌 Next Session

**Proposed:** Session 48 — Backend Knockout Tournament Lifecycle and Registration API Readiness

Planned focus (to confirm when opening the next session):

* [ ] Review the completed Session 47 internal Knockout registration service
* [ ] Review the existing Flutter Knockout registration API contract
* [ ] Review existing Knockout tournament, status and registration read contracts
* [ ] Define trusted tournament provisioning and monthly lifecycle ownership
* [ ] Define the authoritative tournament month and registration-window selection policy
* [ ] Resolve registration scheduling relative to the previous tournament's completion
* [ ] Define server-side tournament resolution for empty-body registration requests
* [ ] Preserve tournament identity across retries and uncertain COMMIT recovery
* [ ] Define authenticated player identity requirements for the registration HTTP boundary
* [ ] Define HTTP responses for accepted registration, rejection, replay and idempotency conflict
* [ ] Define historical financial outcome versus current profile projection behavior
* [ ] Ensure tournament lifecycle writers follow the exclusive advisory-lock protocol
* [ ] Review production PostgreSQL role and timestamp INSERT grant requirements
* [ ] Define which Knockout read endpoints are required for a usable backend registration flow
* [ ] Identify the smallest safe end-to-end integration scope
* [ ] Define migration, service and API sequencing requirements
* [ ] Prepare deterministic backend and PostgreSQL integration tests
* [ ] Preserve existing Flutter mock runtime and gameplay rules
* [ ] Keep future backend activation incremental and independently reviewable

Session boundary:

* The Session 48 scope is proposed and must be confirmed before implementation.
* Do not activate a registration route that trusts a client-provided player ID.
* Do not accept client-provided GP balances, registration fee amounts or authoritative tournament status.
* Do not silently retarget an existing idempotency key to a different tournament.
* Do not bypass the Session 47 atomic debit and registration service.
* Do not create tournament catalog records from untrusted registration requests.
* Do not implement tournament lifecycle writers without the agreed catalog-lock protocol.
* Do not expose incomplete Knockout functionality as a production-ready end-to-end experience.
* Preserve the Session 46 GP ledger and mutation invariants.
* Preserve the Session 47 registration financial attribution guarantees.
* Preserve explicit recovery after uncertain COMMIT.
* Keep PostgreSQL migrations append-only and checksum-protected.
* Preserve the existing authentication and session security model.
* Keep the Flutter mock runtime as the default until the real backend flow is ready.

---

### 📊 Progress Update

* ✅ Sessions 1–45 — Completed, including intermediate refinement sessions and superseded functionality
* ✅ Session 46 — Backend Player Profile + Game Points Persistence Foundation
* ✅ Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning
* ⏳ Session 48 — Backend Knockout Tournament Lifecycle and Registration API Readiness (proposed)

---

### 🧭 Current State

Last completed session: **Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning**

Status: **Completed ✅**

Next proposed session: **Session 48 — Backend Knockout Tournament Lifecycle and Registration API Readiness**

Current backend state:

* Node.js 24, TypeScript and Fastify application server foundation implemented
* PostgreSQL connectivity and transactional migration infrastructure implemented
* Health and readiness endpoints implemented
* PostgreSQL player account and authentication session persistence implemented
* Registration, login, refresh and authenticated profile endpoints implemented
* Argon2id password hashing implemented
* EdDSA JWT signing and verification implemented
* PostgreSQL session validation and refresh-token replay revocation implemented
* Server-authoritative authenticated player identity infrastructure implemented
* PostgreSQL transaction and connection lifecycle protections implemented
* PostgreSQL economy schema introduced through migration 003
* Immutable GP ledger and durable mutation records implemented
* Existing GP balances documented through opening snapshots
* New registrations atomically create opening snapshots
* Initial GP balance remains exactly 5
* Internal atomic GP credit/debit service implemented
* Transaction-bound GP executor implemented
* Standalone GP service behavior preserved
* GP operations can participate in larger business transactions
* Concurrency-safe GP balance updates implemented
* Durable GP mutation idempotency, fingerprinting and replay implemented
* GP ledger reconciliation supported through opening balances and committed movements
* PostgreSQL Knockout schema introduced through migration 004
* Trusted Knockout tournament catalog persistence implemented
* Knockout registration persistence implemented
* Durable Knockout business operation persistence implemented
* Unique player/tournament registration constraints implemented
* Exact-purpose financial evidence required for paid Knockout registration
* Internal server-authoritative Knockout registration service implemented
* Atomic Knockout registration and 25 GP debit implemented
* Business-level registration idempotency and replay implemented
* Deterministic registration and financial source identity implemented
* Tournament catalog advisory locking and player row locking implemented
* Concurrency protection against duplicate registrations and charges implemented
* Explicit uncertain-COMMIT recovery supported
* PostgreSQL-authoritative admission window comparisons implemented
* Registration timestamp consistency and historical replay implemented
* Restricted-role PostgreSQL registration and economy integration tests implemented
* Final Session 47 security and integration audit passed
* Backend unit and PostgreSQL integration tests passing
* Flutter mock runtime remains the default
* Existing Flutter authentication REST contracts preserved
* Existing Flutter League and Knockout backend client contracts preserved
* Knockout registration service remains internal and has no public HTTP route
* Trusted tournament provisioning and lifecycle automation remain unimplemented
* Knockout read endpoints remain unimplemented in the real backend
* League entry and re-entry fee execution remains unimplemented in the real backend
* Server-authoritative gameplay run validation remains unimplemented
* Real backend gameplay GP rewards remain unimplemented
* Daily and warmup GP reward integration remains unimplemented
* Server-authoritative Precision Points and anti-cheat remain pending
* GP purchase verification and fulfillment remain pending
* Rewarded-ad verification and ads-removal business integration remain pending
* Monthly Knockout scheduling, brackets and settlement remain pending
* Mobile-to-backend end-to-end Knockout registration validation remains pending
* Production PostgreSQL roles, grants and deployment ordering remain unverified
* Timestamp column-specific INSERT grants require production provisioning
* Controlled migration deployment and opening-snapshot verification remain required
* Direct SQL balance updates remain a database trust-boundary consideration
* Production deployment remains pending

Future session policy:

* Keep implementation sessions narrowly scoped and independently testable
* Continue reviewing Codex changes before marking sessions completed
* Preserve Flutter gameplay and existing competitive rules
* Keep authenticated identity and competitive state server-authoritative
* Preserve mock repositories as the default until real backend integration is ready
* Reuse the completed Session 45 authentication infrastructure
* Reuse the completed Session 46 GP ledger and persistence infrastructure
* Reuse the completed Session 47 transaction-bound GP executor
* Reuse the completed Session 47 internal Knockout registration service
* Never trust client-supplied player identities, GP balances, fees or authoritative scores
* Require trusted server-side business evidence before awarding or charging GP
* Preserve atomic financial movements and associated business persistence
* Require durable business and financial idempotency
* Preserve stable operation targeting across retries
* Preserve explicit uncertain-COMMIT recovery without automatic retries
* Keep tournament lifecycle and admission decisions server-authoritative
* Require exclusive catalog locking for future tournament lifecycle mutations
* Treat submitted runs as untrusted claims until complete server validation exists
* Define Europe/Lisbon calendar and DST policies before implementing daily rewards or tournament scheduling
* Keep League and Knockout settlement and authoritative calculations on the server
* Introduce real Simulator end-to-end tests when compatible backend endpoints are available
* Keep PostgreSQL migrations append-only and checksum-protected
* Preserve PostgreSQL transaction and connection lifecycle safeguards
* Keep production runtime database privileges separate from migration privileges
* Verify restricted-role grants, ledger integrity and opening-snapshot coverage before production
* Preserve authentication security, JWT verification and refresh-token replay protection
* Maintain comprehensive backend unit, PostgreSQL integration and Flutter regression tests
* Do not introduce gameplay, pricing or economy redesigns without an explicitly approved scope

---

## 🔄 Session Update

### Session: Session 48 — Backend Knockout Tournament Lifecycle and Registration API Readiness

### Status:

✅ Completed — PASS WITH FOLLOW-UPS

---

### 🎯 Objective

Extend the server-authoritative Knockout registration foundation completed in Session 47 by introducing trusted tournament provisioning, controlled registration lifecycle transitions, durable client retry identity, an authenticated registration HTTP adapter and authoritative tournament discovery and registration reads.

Establish a safe distinction between the current competition tournament and the upcoming registration tournament, using trusted PostgreSQL state, authoritative timestamps and Europe/Lisbon calendar semantics.

Preserve the existing atomic 25 GP registration fee, immutable financial outcomes, business-level idempotency, advisory-lock ordering, explicit uncertain-COMMIT recovery and restricted PostgreSQL runtime permissions.

Implement a stable registration request contract that explicitly identifies the tournament and prevents ordinary Flutter retries from silently targeting another tournament after navigation, network failures, application restart or month rollover.

Separate historical registration financial outcomes from the current authenticated player profile to prevent stale GP balances from replacing the authoritative wallet state.

Provide tournament metadata, confirmed player registration and registration-status reads without inventing brackets, active duels, competitive results, achievements, champions or historical records.

Keep public paid Knockout registration disabled by default and restrict the implemented paid HTTP adapter to controlled test injection until the authoritative competition lifecycle and production activation requirements are completed.

Preserve the existing Flutter mock runtime, gameplay mechanics, League functionality, Precision Points calculations, economy rules and previous backend security guarantees.

Complete a final security and integration audit, correct confirmed blocking defects and document all remaining requirements before future paid-registration activation.

---

### 📦 Deliverables

* [x] Session 47 internal Knockout registration foundation reviewed
* [x] Existing backend and Flutter Knockout contracts audited
* [x] Tournament lifecycle and registration prerequisites identified
* [x] Historical GP versus current player profile contract reviewed
* [x] Existing registration retry and idempotency risks identified
* [x] Authoritative tournament selection requirements defined
* [x] Europe/Lisbon calendar and monthly identity requirements reviewed
* [x] Existing PostgreSQL schema and transaction guarantees reviewed
* [x] Existing authentication and persisted-session infrastructure reviewed
* [x] Session 48 divided into five independently reviewable implementation steps

* [x] Trusted operator-only Knockout tournament catalog implemented
* [x] Canonical Europe/Lisbon monthly tournament identity implemented
* [x] Monthly tournament provisioning implemented
* [x] Idempotent provisioning of existing tournament months supported
* [x] Conflicting provisioning parameters rejected
* [x] Concurrent duplicate tournament provisioning prevented
* [x] Explicit `unavailable` tournament creation implemented
* [x] Controlled `unavailable → registrationOpen` transition implemented
* [x] Controlled `registrationOpen → registrationClosed` transition implemented
* [x] Unsupported lifecycle transitions rejected
* [x] PostgreSQL-authoritative registration window checks preserved
* [x] Existing exclusive tournament advisory-lock protocol reused
* [x] Registration-versus-closure concurrency behavior tested
* [x] Operator catalog permissions separated from runtime permissions
* [x] No automatic tournament scheduler introduced
* [x] No new PostgreSQL migration required

* [x] Explicit tournament UUID added to registration request contract
* [x] Original tournament UUID preserved across retries
* [x] Caller-owned `Idempotency-Key` preserved across retries
* [x] Secure-storage-backed pending registration attempts implemented
* [x] Pending attempts scoped to backend and authenticated player
* [x] Pending attempts persisted before HTTP submission
* [x] Pending registration recovery supported across navigation
* [x] Pending registration recovery supported across screen refreshes
* [x] Pending registration recovery supported across tournament changes
* [x] Repository recreation recovery tested with retained storage
* [x] Concurrent submissions within the same application scope prevented
* [x] New registrations blocked when an unresolved attempt exists
* [x] Unreadable recovery storage prevents unsafe new attempts
* [x] Unknown COMMIT and infrastructure failures preserve pending attempts
* [x] Original registration target retained after month rollover

* [x] Authenticated Knockout registration HTTP adapter implemented
* [x] Explicit `POST /api/v1/knockout/register` contract implemented
* [x] Existing Session 47 registration service reused
* [x] Verified bearer authentication required
* [x] Persisted authenticated session validation required
* [x] Player identity derived from authenticated server state
* [x] Canonical tournament UUID validation implemented
* [x] Idempotency-key validation implemented
* [x] Unexpected request fields and query overrides rejected
* [x] Duplicate and ambiguous authority headers rejected
* [x] Duplicate JSON request fields rejected
* [x] Request body and content-type validation implemented
* [x] Independent IP and player registration rate limiting implemented
* [x] Accepted registration response mapping implemented
* [x] Accepted idempotent replay mapping implemented
* [x] Rejected registration and rejected replay mapping implemented
* [x] Idempotency conflict response implemented
* [x] Infrastructure and unknown-COMMIT response mapping implemented
* [x] Historical registration GP separated from current profile GP
* [x] Post-transaction authenticated profile retrieval implemented
* [x] Failed post-commit receipt retrieval handled conservatively
* [x] Paid registration feature gate disabled by default
* [x] Paid registration restricted to disposable test environments
* [x] Normal application startup prevents listening with paid registration enabled

* [x] Authoritative Knockout tournament discovery implemented
* [x] Independent competition and registration tournament slots introduced
* [x] PostgreSQL clock sampled consistently for tournament discovery
* [x] Europe/Lisbon current-month calculation implemented
* [x] Tournament selection priorities implemented
* [x] Ambiguous tournament selection rejected
* [x] Explicit historical tournament UUID lookup implemented
* [x] Authenticated tournament metadata reads implemented
* [x] Authenticated player registration reads implemented
* [x] Authenticated tournament-scoped player status reads implemented
* [x] Missing tournament and unavailable-state handling implemented
* [x] Unsupported competitive projections return explicit `501` responses
* [x] Read endpoints restricted to trusted player and tournament context
* [x] No database mutations introduced in GET handlers
* [x] Flutter tournament selection model introduced
* [x] Flutter competition and registration slot selection implemented
* [x] Flutter entry/status correlation checks implemented
* [x] Flutter backend mode handles unavailable competitive projections
* [x] Flutter backend mode prevents new paid registration actions
* [x] Flutter backend mode prevents unsupported duel actions
* [x] Existing Flutter mock behavior preserved

* [x] Final Session 48 architecture audit completed
* [x] Final registration financial-integrity audit completed
* [x] Final HTTP authentication and authorization audit completed
* [x] Final tournament discovery and read consistency audit completed
* [x] Final Flutter persistence and compatibility audit completed
* [x] One confirmed HIGH-severity test-route isolation defect identified
* [x] Fastify instance-level injection-only isolation implemented
* [x] Direct `app.listen()` prohibited for paid-registration test instances
* [x] Network socket binding prevented before the underlying Node.js listen call
* [x] `app.inject()` remains functional for paid-registration tests
* [x] Normal backend listening and graceful shutdown preserved
* [x] Three non-blocking MEDIUM findings documented
* [x] Relevant implementation files independently reviewed
* [x] Applied PostgreSQL migrations 001–004 preserved unchanged
* [x] Backend technical documentation updated
* [x] Flutter mock runtime remains the default
* [x] No public paid registration activation performed
* [x] No authoritative competitive execution introduced
* [x] Backend typecheck and build passed
* [x] Backend unit tests passed — 116 tests
* [x] PostgreSQL integration tests passed — 142 tests
* [x] `flutter analyze` passed
* [x] Flutter tests passed — 655 tests
* [x] `git diff --check` passed
* [x] Final Session 48 verdict: PASS WITH FOLLOW-UPS

---

### 🛠️ Work Done

* Completed Session 48 Step 1 — Knockout architecture and contract audit:
  * Reviewed the existing Session 47 registration transaction
  * Reviewed tournament catalog persistence and database constraints
  * Reviewed existing GP ledger and business idempotency infrastructure
  * Reviewed authentication and persisted-session verification
  * Reviewed current Fastify route composition
  * Reviewed Flutter Knockout registration and read contracts
  * Identified unstable tournament targeting across retries
  * Identified historical GP balance projection risks
  * Identified missing tournament provisioning and lifecycle ownership
  * Identified missing authoritative Knockout reads
  * Identified current-versus-upcoming tournament selection ambiguity
  * Identified incomplete competitive execution dependencies
  * Defined incremental implementation and testing boundaries

* Implemented Session 48 Step 2 — Trusted tournament provisioning:
  * Added `KnockoutTournamentCatalog`
  * Added Europe/Lisbon tournament calendar utilities
  * Introduced operator-controlled monthly tournament provisioning
  * Required canonical first-of-month identity in `YYYY-MM-01` format
  * Validated tournament start against the intended Lisbon calendar month
  * Preserved absolute registration opening, closing and start timestamps
  * Enforced `registrationOpensAt < registrationClosesAt < startsAt`
  * Preserved the inclusive opening and exclusive closing convention
  * Created new tournaments initially with `unavailable` status
  * Returned the existing tournament UUID for identical provisioning requests
  * Rejected conflicting metadata for existing tournament months
  * Used PostgreSQL uniqueness to prevent duplicate monthly tournaments
  * Preserved existing tournament identities after lifecycle changes
  * Required trusted operator credentials for catalog mutations
  * Did not expose catalog provisioning through public Fastify routes

* Implemented limited Knockout lifecycle transitions:
  * Added explicit operator-controlled transition validation
  * Supported `unavailable → registrationOpen`
  * Required authoritative PostgreSQL time within the registration window before opening
  * Supported `registrationOpen → registrationClosed`
  * Supported explicit early registration closure
  * Treated repetition of an already reached supported target state as idempotent
  * Rejected unsupported and backwards transitions
  * Prevented premature transitions into `inProgress` or `completed`
  * Reused the exclusive tournament advisory lock from the Session 47 protocol
  * Serialized lifecycle updates against registration admission
  * Preserved tournament-before-player lock ordering
  * Kept operator lifecycle operations separate from GP mutations
  * Documented unresolved trusted completion and scheduling requirements

* Implemented safe tournament calendar behavior:
  * Used Europe/Lisbon calendar identity rather than the host timezone
  * Distinguished civil calendar arithmetic from adding 24 hours
  * Supported month and year rollover
  * Covered daylight-saving transitions and 23-/25-hour civil days
  * Maintained absolute timestamp comparisons for registration eligibility
  * Avoided introducing automatic tournament scheduling assumptions
  * Required operator-supplied registration and start instants

* Implemented Session 48 Step 3 — Stable registration target binding:
  * Changed the future registration request body to contain `tournamentId`
  * Required a canonical backend-issued tournament UUID
  * Preserved the caller-owned idempotency key
  * Ensured retries use the original tournament UUID and key
  * Prevented Flutter from deriving registration targets from device-local month calculations
  * Prevented a displayed tournament change from replacing a pending attempt
  * Preserved the Session 47 server-side registration service as the only mutation boundary
  * Tested retry behavior across tournament-month rollover
  * Preserved fresh eligibility evaluation for a rolled-back original attempt
  * Preserved historical outcome replay after successful COMMIT

* Implemented durable Flutter pending registration recovery:
  * Added `KnockoutRegistrationAttemptStore`
  * Reused the existing secure key-value storage infrastructure
  * Stored the original registration request and idempotency key
  * Scoped attempts to a backend configuration and player identity
  * Stored pending attempts before transmitting registration requests
  * Reused stored attempts for explicit retries
  * Prevented conflicting pending attempts from being replaced through the normal repository flow
  * Protected overlapping submissions through per-scope in-process locking
  * Preserved attempts after network failures and ambiguous results
  * Preserved attempts after tournament closure or display changes
  * Prevented new attempts when recovery storage is unreadable
  * Tested repository recreation with retained storage
  * Left physical-device process-restart validation for future end-to-end testing

* Implemented Session 48 Step 4 — Authenticated registration HTTP adapter:
  * Added `POST /api/v1/knockout/register`
  * Required a verified bearer access token
  * Required a matching valid persisted authentication session
  * Derived the player UUID exclusively from authenticated backend state
  * Required one valid `Idempotency-Key` header
  * Required one canonical tournament UUID in the request body
  * Rejected client-provided player identity overrides
  * Rejected unknown request body fields
  * Rejected duplicate JSON fields
  * Rejected unexpected query parameters
  * Rejected malformed and duplicate authority headers
  * Restricted supported JSON content types and request sizes
  * Added independent registration request rate limiting
  * Reused `KnockoutRegistrationService.register`
  * Introduced no independent registration or GP debit transaction
  * Preserved deterministic registration identity
  * Preserved durable accepted and rejected outcomes
  * Preserved player-scoped idempotency conflicts
  * Preserved PostgreSQL-authoritative admission checks
  * Preserved tournament advisory locking and player row locking
  * Preserved uncertain-COMMIT recovery requirements

* Implemented authoritative registration response mapping:
  * Added a dedicated registration response adapter
  * Returned correlated player and tournament identifiers
  * Returned a persisted registration receipt for accepted outcomes
  * Distinguished newly accepted registration from accepted replay
  * Returned semantic rejection reasons for rejected outcomes
  * Preserved historical replay results
  * Returned explicit idempotency conflict errors
  * Returned retryable infrastructure and unknown-COMMIT errors
  * Avoided presenting uncertain outcomes as definitive rejections
  * Required persisted registration evidence before constructing an accepted receipt
  * Retrieved a current authenticated profile after the registration transaction
  * Returned `historicalRemainingGamePoints` separately from the current player profile
  * Prevented historical registration balances from being applied as current GP
  * Preserved the pending registration identity when definitive success could not be verified
  * Did not fabricate tournament rounds, matches or competitive results

* Implemented controlled registration HTTP feature gating:
  * Added the `KNOCKOUT_REGISTRATION_HTTP` configuration
  * Kept registration HTTP functionality disabled by default
  * Restricted enabled registration tests to `NODE_ENV=test`
  * Required a disposable loopback test database
  * Prevented normal startup with the paid route enabled
  * Returned `404` when the paid registration route was not mounted
  * Preserved ordinary backend startup behavior
  * Preserved the Flutter default mock runtime
  * Did not activate public or production paid registration

* Implemented Session 48 Step 5 — Authoritative tournament discovery:
  * Added `KnockoutReadRepository`
  * Added authenticated Knockout read routes
  * Introduced separate `competition` and `registration` discovery slots
  * Sampled PostgreSQL `clock_timestamp()` consistently for selection
  * Used Europe/Lisbon to identify the current tournament month
  * Prioritized a started `inProgress` competition
  * Supported an eligible `completed` competition from the current Lisbon month
  * Prioritized a tournament with an active registration window
  * Selected upcoming catalog tournaments using persisted state and future start instants
  * Preserved unavailable tournament status independently of calendar eligibility
  * Rejected ambiguous winning selection candidates with HTTP `409`
  * Returned nullable discovery slots when no relevant tournament exists
  * Supported explicit UUID lookup for historical tournaments
  * Did not automatically create tournaments during discovery

* Implemented authoritative registration read endpoints:
  * `GET /api/v1/knockout/tournament`
  * `GET /api/v1/knockout/tournament?tournamentId=<UUID>`
  * `GET /api/v1/knockout/entry?tournamentId=<UUID>`
  * `GET /api/v1/knockout/status?tournamentId=<UUID>`
  * Required authenticated and persisted-session identity for all reads
  * Required explicit tournament UUIDs for player-specific registration reads
  * Returned catalog metadata from trusted PostgreSQL rows
  * Returned confirmed paid registration evidence or `null`
  * Returned player registration state derived from trusted persistence
  * Distinguished `notRegistered`, `registeredWaitingStart` and `registeredCompetitionUnavailable`
  * Returned `404` for unknown explicit tournament UUIDs
  * Validated read query parameters and player scope
  * Performed no database writes from GET handlers

* Implemented explicit unavailable competitive projections:
  * `GET /api/v1/knockout/active-duel?tournamentId=<UUID>`
  * `GET /api/v1/knockout/records`
  * `GET /api/v1/knockout/history`
  * `GET /api/v1/knockout/hall-of-fame`
  * Returned HTTP `501 notImplemented` with reason `competitiveProjectionUnavailable`
  * Did not fabricate duel snapshots, player records, tournament history or champions
  * Did not treat a confirmed registration as evidence of competition participation
  * Kept future competitive read implementation dependent on authoritative execution and settlement

* Updated Flutter Knockout read compatibility:
  * Added `KnockoutTournamentSelection`
  * Supported separate registration and competition tournament selection
  * Pinned player entry and status reads to the selected tournament UUID
  * Validated player and tournament correlation in backend responses
  * Detected inconsistent entry and status results
  * Retained catalog information when nonessential registration reads fail
  * Supported explicit unavailable registration-status presentation
  * Avoided unsupported competitive and League achievement reads in backend mode
  * Disabled new paid registration actions in authoritative backend mode
  * Disabled unsupported competitive duel actions in backend mode
  * Preserved pending registration retry access independently of current tournament discovery
  * Preserved mock-mode tournament presentation and competition functionality

* Completed final Session 48 security and compatibility audit:
  * Reviewed tournament provisioning and lifecycle transitions
  * Reviewed Europe/Lisbon calendar boundaries and selection behavior
  * Reviewed PostgreSQL transaction and advisory-lock compatibility
  * Reviewed registration financial integrity
  * Reviewed registration HTTP authentication and authorization
  * Reviewed idempotency and uncertain-COMMIT recovery
  * Reviewed historical GP versus current-profile handling
  * Reviewed authoritative tournament selection and scoped reads
  * Reviewed Flutter registration persistence and recovery
  * Reviewed production database permission assumptions
  * Confirmed no Critical findings
  * Identified one HIGH-severity test-route isolation defect
  * Identified three safely deferred MEDIUM findings
  * Identified one LOW-severity documentation inconsistency
  * Initial final audit verdict: FAIL

* Corrected the confirmed HIGH-severity injection-only isolation defect:
  * Identified a direct `buildApp(...).listen()` path bypassing the normal startup guard
  * Introduced an injection-only HTTP server through Fastify `serverFactory`
  * Prevented the paid-registration test server from binding network sockets
  * Preserved real Fastify route execution through `app.inject()`
  * Verified Promise-based and callback-based listen attempts
  * Verified alternate host, port and Unix-socket listen options
  * Intercepted Node.js socket binding during regression tests
  * Confirmed zero underlying socket-binding calls
  * Confirmed the test server remained non-listening
  * Confirmed injection remained usable after refused listen attempts
  * Confirmed normal backend listening remained functional
  * Confirmed graceful shutdown and database cleanup remained correct
  * Confirmed no GP or registration transaction changes were required

* Completed additional independent manual review:
  * `backend/src/app.ts`
  * `backend/test/knockout_registration_route.test.ts`
  * `backend/src/knockout/knockout_registration_route.ts`
  * `backend/src/knockout/knockout_registration_response.ts`
  * `backend/src/knockout/knockout_read_repository.ts`
  * `backend/src/knockout/knockout_read_routes.ts`
  * `lib/features/knockout/data/backend/knockout_registration_attempt_store.dart`
  * `lib/features/knockout/data/backend/backend_knockout_repository.dart`
  * `lib/core/backend/idempotency_key.dart`
  * `lib/features/knockout/data/dto/knockout_mutation_dtos.dart`
  * `lib/features/knockout/presentation/screens/knockout_home_screen.dart`
  * Confirmed `IdempotencyKey` implements value equality
  * Confirmed normal repository flow rejects conflicting pending attempts
  * Confirmed current profile GP is used for authoritative registration success
  * Confirmed new paid registration remains disabled in normal backend mode
  * Confirmed unsupported competitive gameplay remains unavailable
  * No additional approval-blocking defect identified in the reviewed code

* Preserved existing functionality and boundaries:
  * No Flutter gameplay mechanics changed
  * No Precision Points calculation rules changed
  * No GP registration fee changes
  * No League business logic changes
  * No arbitrary GP mutation endpoint introduced
  * No public paid Knockout registration enabled
  * No production tournament automation enabled
  * No bracket generation implemented
  * No authoritative duel execution implemented
  * No competitive run-validation backend activated
  * No Knockout settlement or rewards implemented
  * No fabricated records, champions or Hall of Fame data introduced
  * Flutter mock runtime remains the default
  * Existing authentication, transaction and GP ledger guarantees preserved

---

### 📁 Files Changed

Backend Knockout production code:

* `backend/src/knockout/knockout_tournament_calendar.ts`
* `backend/src/knockout/knockout_tournament_catalog.ts`
* `backend/src/knockout/knockout_registration_route.ts`
* `backend/src/knockout/knockout_registration_response.ts`
* `backend/src/knockout/knockout_read_repository.ts`
* `backend/src/knockout/knockout_read_routes.ts`
* `backend/src/knockout/knockout_registration_service.ts`

Backend application and infrastructure:

* `backend/src/app.ts`
* `backend/src/config.ts`
* `backend/src/lifecycle.ts`
* `backend/src/api_error.ts`
* `backend/src/request_rate_limiter.ts`
* `backend/src/auth/auth_rate_limiter.ts`

Backend unit tests:

* `backend/test/knockout_tournament_catalog.test.ts`
* `backend/test/knockout_registration_route.test.ts`
* `backend/test/knockout_read_routes.test.ts`
* `backend/test/config.test.ts`

Backend PostgreSQL integration tests:

* `backend/test/integration/knockout_tournament_catalog_cases.ts`
* `backend/test/integration/knockout_registration_cases.ts`
* `backend/test/integration/knockout_registration_http_cases.ts`
* `backend/test/integration/knockout_read_cases.ts`
* `backend/test/integration/gp_runtime_role_cases.ts`
* `backend/test/integration/postgres.test.ts`
* `backend/test/integration/http_shutdown.test.ts`

Flutter production code:

* `lib/core/backend/backend_api_client.dart`
* `lib/core/backend/http_backend_api_client.dart`
* `lib/core/repositories/repository_factory.dart`
* `lib/features/knockout/data/backend/knockout_registration_attempt_store.dart`
* `lib/features/knockout/data/backend/backend_knockout_repository.dart`
* `lib/features/knockout/data/dto/knockout_mutation_dtos.dart`
* `lib/features/knockout/data/dto/knockout_persistence_dtos.dart`
* `lib/features/knockout/domain/models/knockout_registration_result.dart`
* `lib/features/knockout/domain/models/knockout_tournament.dart`
* `lib/features/knockout/domain/models/knockout_tournament_selection.dart`
* `lib/features/knockout/domain/models/knockout_player_status.dart`
* `lib/features/knockout/domain/repositories/knockout_repository.dart`
* `lib/features/knockout/presentation/screens/knockout_home_screen.dart`

Flutter tests:

* `test/core/backend/http_backend_api_client_test.dart`
* `test/features/knockout/data/backend/backend_knockout_repository_test.dart`
* `test/features/knockout/data/dto/knockout_mutation_dtos_test.dart`
* `test/features/knockout/presentation/screens/knockout_home_screen_test.dart`

Project and backend documentation:

* `backend/README.md`
* `docs/API_Plan.md`
* `docs/Backend_Plan.md`
* `docs/Persistence_Map.md`
* `docs/Anti_Cheat_Plan.md`

Final status documentation:

* `docs/App_Dev_Status.md`

No new PostgreSQL migration was introduced.

Migrations 001–004 remained unchanged, including their checksums.

---

### ⚠️ Notes / Decisions

* Session 48 completes the trusted Knockout registration infrastructure and authoritative registration-read foundation within the agreed development scope.
* The implementation is not a complete production-ready monthly Knockout competition.
* Final Session 48 verdict: PASS WITH FOLLOW-UPS.
* One HIGH-severity defect was identified and corrected before closure.
* Three MEDIUM findings remain intentionally deferred behind the disabled paid-registration feature gate.
* Public paid Knockout registration remains disabled by default.
* Production paid Knockout registration activation is not authorized.
* `KNOCKOUT_REGISTRATION_HTTP` is restricted to controlled test environments.
* An enabled paid-registration test instance cannot open a network listener.
* Fastify `app.inject()` remains available for controlled registration tests.
* Normal backend instances retain standard HTTP listening.
* Flutter mock remains the default runtime.
* Backend mode remains opt-in.
* Knockout registration costs exactly 25 GP.
* The Session 47 registration service remains the sole authoritative registration mutation boundary.
* Accepted registration and its 25 GP debit commit atomically.
* Replayed accepted registrations do not charge GP again.
* Rejected registrations do not create fee movements.
* Durable financial and business idempotency remain enforced.
* An accepted registration receipt requires persisted database evidence.
* The registration request uses an explicit canonical tournament UUID.
* The authenticated player identity cannot be selected by the client.
* Flutter retains the original tournament UUID and idempotency key for retries.
* The normal Flutter repository flow prevents replacing an unresolved attempt with a conflicting new attempt.
* Pending attempts are saved before HTTP submission.
* Network failures and uncertain outcomes preserve pending attempts.
* Secure-storage read failures block unsafe creation of replacement attempts.
* The application-level pending-attempt lock is not a substitute for backend idempotency.
* The GP balance stored with a historical registration outcome is not the current wallet balance.
* Accepted registration responses provide a separate authenticated current-profile snapshot.
* A later concurrent GP movement can change the balance after that snapshot.
* Flutter backend mode requires the current authoritative profile for a successful registration.
* Tournament provisioning requires trusted operator credentials.
* New tournament catalog rows begin in `unavailable` state.
* Provisioning is idempotent for identical monthly tournament parameters.
* Conflicting provisioning parameters are rejected.
* Only limited registration lifecycle transitions are implemented.
* Entering `inProgress` or `completed` requires future trusted competition execution.
* Registration eligibility is evaluated against PostgreSQL-authoritative time.
* Registration opening is inclusive and closing is exclusive.
* The existing strict ordering `opens < closes < starts` remains enforced.
* Exact registration scheduling relative to previous tournament completion remains unresolved.
* A trusted previous-tournament completion source must be defined.
* Current-versus-upcoming tournament discovery is now implemented.
* Discovery does not create or advance tournaments automatically.
* A tournament with an expired registration-only state may disappear from discovery while remaining accessible by explicit UUID.
* Tournament-specific reads use explicit UUID correlation.
* Player-specific reads use authenticated player identity.
* No competitive result is inferred solely from an accepted paid registration.
* Duel, records, history and Hall of Fame endpoints intentionally return `501 competitiveProjectionUnavailable`.
* Backend Flutter mode does not enable unsupported competitive gameplay.
* No real bracket, duel or settlement engine has been implemented.
* No server-authoritative run validation has been implemented.
* Existing client-submitted scores remain untrusted claims.
* No real-backend gameplay GP rewards were activated.
* No additional database migration was required.
* Applied migrations 001–004 and their checksums remain unchanged.
* Disposable PostgreSQL tests verified separate operator and restricted runtime roles.
* Actual production PostgreSQL grants and credentials remain unverified.
* Native secure-storage recovery across a physical application restart remains unverified.
* Existing gameplay, League, economy and mock behavior were preserved.

Remaining MEDIUM findings requiring resolution before paid-registration activation:

1. **Server-side target binding after rollback:** A rolled-back attempt leaves no durable server-side association between the original idempotency key and tournament. Flutter preserves the intended UUID and key, but the server cannot reject a changed-target retry if no original operation committed. Decide whether separate durable server-side binding is required, and implement it if approved.
2. **Canonical backend recovery identity:** Equivalent backend URLs can currently produce different secure-storage scope keys. Define canonical effective backend identity and preserve access to previously stored attempts when migrating the scope format.
3. **Contradictory API envelopes:** A malformed response containing both successful registration data and an error can currently be interpreted as definitive success-data processing. Reject contradictory envelopes without clearing pending attempts.

Additional pending requirements:

* Correct outdated API overview descriptions distinguishing Flutter repository wiring from implemented backend routes.
* Define the trusted source and timing of previous tournament completion.
* Approve final monthly registration opening, closing and start conventions.
* Define complete tournament handoff and lifecycle ownership.
* Implement trusted transition into tournament execution.
* Implement bracket generation and deterministic participant assignment.
* Implement authoritative duel scheduling and progression.
* Implement server-authoritative gameplay run identity, validation and scoring.
* Implement persisted competitive results and round settlement.
* Implement Knockout records, history and Hall of Fame projections.
* Implement trusted championship and reward processing.
* Verify production PostgreSQL roles, grants, credentials and deployment ordering.
* Perform physical-device and mobile-to-backend end-to-end testing.
* Complete a separate paid-registration activation security review before enabling real player registration.
* Preserve Session 46 and Session 47 economy, transaction and financial evidence guarantees throughout future work.

No real paid registration endpoint was exposed to public network traffic during the reported Session 48 implementation and audit.

No commit or push was performed during the reported implementation and review.

---

### 🧪 Validation

* [x] Session 47 registration infrastructure reviewed
* [x] Knockout HTTP and Flutter contract audit completed
* [x] Trusted tournament catalog implementation reviewed
* [x] Canonical Europe/Lisbon month validation tested
* [x] Month and year rollover tested
* [x] Daylight-saving calendar boundaries tested
* [x] Idempotent tournament provisioning tested
* [x] Conflicting provisioning parameters tested
* [x] Concurrent tournament provisioning tested
* [x] Operator catalog grants tested
* [x] Restricted runtime catalog-write denial tested
* [x] Supported lifecycle transitions tested
* [x] Unsupported lifecycle transitions rejected
* [x] Registration-versus-closure lock serialization tested
* [x] Uncertain provisioning COMMIT behavior tested
* [x] Original registration UUID targeting preserved
* [x] Original registration idempotency key preserved
* [x] Month-rollover registration retry tested
* [x] Persistent pending-attempt recovery tested
* [x] Repository recreation with retained storage tested
* [x] Storage failure handling tested
* [x] Conflicting pending registration attempts rejected
* [x] Concurrent local registration submission protection tested
* [x] Registration request UUID validation tested
* [x] Duplicate request field rejection tested
* [x] Duplicate authorization and idempotency header rejection tested
* [x] Invalid content-type rejection tested
* [x] Oversized body rejection tested
* [x] Authenticated and persisted-session registration tested
* [x] Expired and revoked session rejection tested
* [x] Registration rate limiting tested
* [x] Player identity spoofing prevented
* [x] Exactly one 25 GP debit on accepted registration tested
* [x] No extra debit on accepted replay tested
* [x] No debit on rejected registration tested
* [x] Registration against competing GP debit tested
* [x] Same-key concurrent HTTP registration tested
* [x] Registration closure race tested
* [x] Unknown-COMMIT recovery tested
* [x] Post-COMMIT receipt-read failure recovery tested
* [x] Historical registration replay after later GP movements tested
* [x] Historical/current GP separation tested
* [x] Feature-disabled registration endpoint tested
* [x] Injection-only registration route tested
* [x] Direct Fastify listening refusal tested
* [x] Promise-based and callback-based listen refusal tested
* [x] Alternate listening options rejected
* [x] Underlying Node.js socket-binding call count verified as zero
* [x] Injection remains functional after failed listen attempts
* [x] Ordinary backend startup and shutdown regression tested
* [x] Authoritative tournament discovery tested
* [x] Current and upcoming tournament selection tested
* [x] Ambiguous tournament selection tested
* [x] Missing and unavailable tournament behavior tested
* [x] Explicit UUID tournament reads tested
* [x] Tournament-scoped player entry reads tested
* [x] Tournament-scoped player status reads tested
* [x] Player identity correlation tested
* [x] Unsupported competitive projection responses tested
* [x] No database writes from read endpoints verified
* [x] Flutter tournament selection compatibility tested
* [x] Flutter backend registration action disabled
* [x] Flutter unsupported duel action disabled
* [x] Flutter mock regression behavior preserved
* [x] Final Session 48 security and integration audit completed
* [x] Final HIGH-severity defect corrected
* [x] Independent critical-file review completed
* [x] Backend typecheck passed
* [x] Backend build passed
* [x] Backend unit tests passed — 116 tests
* [x] PostgreSQL integration tests passed — 142 tests
* [x] `flutter analyze` passed
* [x] Full Flutter test suite passed — 655 tests
* [x] `git diff --check` passed

Final automated validation commands reported by Codex:

```bash
cd backend
npm run typecheck
npm run build
npm test
```

PostgreSQL integration validation:

```bash
cd backend
npm run test:integration
```

The PostgreSQL integration suite was executed against the established disposable local test database, not a production database.

Flutter and repository validation:

```bash
flutter analyze
flutter test
git diff --check
```

Recorded automated validation results:

* `npm run typecheck` — passed
* `npm run build` — passed
* Backend unit tests — **116 passed**
* PostgreSQL integration tests — **142 passed**
* `flutter analyze` — no issues
* Flutter tests — **655 passed**
* `git diff --check` — passed
* Total primary automated test suites — **913 passed, 0 failed**
* No regression failures reported
* The paid-route isolation regression verified zero socket-binding calls
* The ordinary backend shutdown test verified graceful draining
* Financial registration and concurrency tests remained passing
* Applied migrations were preserved unchanged
* Production database permissions and deployment were not tested

Manual validation:

* Eleven implementation and test files were independently reviewed.
* The Fastify injection-only isolation mechanism was reviewed.
* The direct-listener security regression tests were reviewed.
* The registration HTTP authentication and validation were reviewed.
* The registration response and GP projection contracts were reviewed.
* The authoritative tournament selection repository was reviewed.
* The authenticated Knockout read routes were reviewed.
* The Flutter pending-registration storage implementation was reviewed.
* The Flutter backend registration repository was reviewed.
* The value-based `IdempotencyKey` equality implementation was reviewed.
* The Knockout registration mutation DTOs were reviewed.
* The Knockout home screen's backend/mock behavior was reviewed.
* No further Critical or High defect was identified in the inspected code.
* The three previously identified MEDIUM findings remain documented and gated.
* Session 48 accepted as technically complete within its agreed scope.

Final audit outcome:

**PASS WITH FOLLOW-UPS**

---

### 📌 Next Session

**Proposed:** Session 49 — Authoritative Knockout Execution Design

Planned focus (to confirm when opening the next session):

* [ ] Review the completed Session 48 tournament and registration architecture
* [ ] Review existing Knockout competition rules in `Game_Rules.md`
* [ ] Define the trusted monthly tournament completion source
* [ ] Approve definitive Europe/Lisbon tournament opening, closing and start policy
* [ ] Define tournament handoff between consecutive months
* [ ] Define trusted tournament transition into competition execution
* [ ] Design the authoritative bracket and participant assignment model
* [ ] Define opening elimination and bye assignment requirements
* [ ] Define deterministic round and duel identities
* [ ] Define authoritative one-day duel windows and settlement boundaries
* [ ] Define player eligibility and match ownership
* [ ] Define server-authoritative run initiation and validation requirements
* [ ] Define how submitted runs become accepted competitive evidence
* [ ] Define best-runs-block duel scoring on the server
* [ ] Define tie-breakers and repechage behavior
* [ ] Define immutable round settlement and advancement outcomes
* [ ] Define champion persistence and historical record requirements
* [ ] Define required PostgreSQL schema additions and migration sequencing
* [ ] Define background execution, reconciliation and idempotent settlement ownership
* [ ] Prepare incremental implementation steps and adversarial tests
* [ ] Keep public paid registration disabled
* [ ] Preserve existing mock gameplay and competition behavior
* [ ] Preserve the Session 47 financial registration guarantees
* [ ] Preserve Session 48 tournament identity and authentication contracts

Session boundary:

* Session 49 must not assume that paid Knockout registration is ready for production.
* Do not enable paid registration without resolving the deferred MEDIUM findings and completing a separate activation review.
* Do not trust client-submitted scores, timestamps or duel assignments as authoritative.
* Do not create champions or settle rounds without trusted competitive evidence.
* Preserve the existing GP ledger, transaction and registration financial attribution guarantees.
* Preserve explicit retry identity and uncertain-COMMIT recovery.
* Require durable and replay-safe competition state transitions.
* Preserve Europe/Lisbon month and calendar semantics.
* Keep PostgreSQL migrations append-only and checksum-protected.
* Maintain restricted runtime permissions and operator ownership boundaries.
* Keep Flutter mock as the default until the real competition backend is complete.

---

### 📊 Progress Update

* ✅ Sessions 1–45 — Completed, including intermediate refinement sessions and superseded functionality
* ✅ Session 46 — Backend Player Profile + Game Points Persistence Foundation
* ✅ Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning
* ✅ Session 48 — Backend Knockout Tournament Lifecycle and Registration API Readiness
* ⏳ Session 49 — Authoritative Knockout Execution Design (proposed)

---

### 🧭 Current State

Last completed session: **Session 48 — Backend Knockout Tournament Lifecycle and Registration API Readiness**

Status: **Completed ✅ — PASS WITH FOLLOW-UPS**

Next proposed session: **Session 49 — Authoritative Knockout Execution Design**

Current backend state:

* Node.js 24, TypeScript and Fastify backend foundation implemented
* PostgreSQL connectivity and transactional migration infrastructure implemented
* Health and readiness endpoints implemented
* PostgreSQL authentication and player account persistence implemented
* Registration, login, refresh and authenticated profile endpoints implemented
* Argon2id password hashing implemented
* EdDSA JWT signing and verification implemented
* Persisted-session validation and refresh-token replay protection implemented
* Server-authoritative authenticated player identity implemented
* PostgreSQL transaction and connection lifecycle safeguards implemented
* PostgreSQL GP economy schema introduced through migration 003
* Immutable GP ledger and durable financial mutation records implemented
* Opening GP snapshots implemented
* New player registration starts with 5 GP
* Transaction-bound GP executor implemented
* Standalone GP service behavior preserved
* Durable GP idempotency, fingerprinting and financial source integrity implemented
* PostgreSQL Knockout schema introduced through migration 004
* Trusted monthly Knockout tournament persistence implemented
* Operator-only monthly tournament provisioning implemented
* Europe/Lisbon tournament calendar utilities implemented
* Idempotent provisioning and conflicting-parameter rejection implemented
* Controlled registration opening and closure transitions implemented
* Tournament catalog advisory-lock compatibility preserved
* Persistent player Knockout registration and business outcome records implemented
* Atomic 25 GP Knockout registration and financial evidence persistence implemented
* Registration business-level idempotency and historical replay implemented
* Explicit tournament UUID registration request contract implemented
* Flutter secure-storage-backed registration retry identity implemented
* Pending registration attempt recovery implemented
* Authenticated Knockout registration HTTP adapter implemented
* Strict registration request validation and rate limiting implemented
* Historical registration GP separated from current authenticated profile GP
* Paid registration HTTP disabled by default
* Paid registration test route restricted to injection-only execution
* Direct network listening prohibited for paid registration test instances
* Authoritative competition and registration tournament discovery implemented
* PostgreSQL-authoritative tournament selection implemented
* Authenticated tournament catalog reads implemented
* Authenticated tournament-scoped player registration reads implemented
* Authenticated tournament-scoped player status reads implemented
* Unsupported competitive projections return explicit `501` responses
* Flutter backend mode supports tournament discovery and registration-state reads
* Flutter backend mode does not expose new paid registration or unsupported duels
* Flutter mock runtime remains the default
* Existing League and Knockout gameplay behavior preserved
* Session 48 final audit completed with one HIGH correction
* Session 48 final verdict: PASS WITH FOLLOW-UPS
* Three deferred MEDIUM issues remain mandatory before paid activation
* Server-side first-target binding after rollback remains undecided
* Canonical backend recovery identity and storage migration remain pending
* Contradictory HTTP envelope rejection remains pending
* Previous tournament completion source remains undefined
* Definitive monthly tournament handoff and timing remain pending
* Automatic tournament scheduling remains unimplemented
* Trusted transition into actual Knockout competition remains unimplemented
* Bracket generation and duel scheduling remain unimplemented
* Authoritative Knockout match and round settlement remain unimplemented
* Server-authoritative run validation and scoring remain unimplemented
* Server-side gameplay GP reward integration remains unimplemented
* Daily and warmup GP reward integration remains unimplemented
* League entry and re-entry financial execution remains unimplemented
* GP purchase verification and fulfillment remain pending
* Rewarded-ad verification and ads-removal integration remain pending
* Knockout player records, history and Hall of Fame persistence remain pending
* Physical-device and mobile-to-backend end-to-end validation remain pending
* Production PostgreSQL roles, grants and deployment ordering remain unverified
* Production migration rollout and runtime configuration verification remain pending
* Production paid-registration activation remains prohibited pending further review

Future session policy:

* Keep implementation sessions narrowly scoped and independently testable
* Continue reviewing Codex changes before declaring sessions complete
* Preserve Flutter gameplay, economy pricing and competitive rules
* Keep competitive state and authenticated identity server-authoritative
* Keep mock repositories as the default until real backend integration is ready
* Reuse the Session 45 authentication infrastructure
* Reuse the Session 46 GP ledger and persistence infrastructure
* Reuse the Session 47 transaction-bound GP executor and Knockout registration service
* Reuse the Session 48 tournament catalog, registration contracts and authoritative reads
* Never trust client-supplied player identities, GP balances, fees, scores or competition status
* Require trusted server-side evidence before financial rewards or competitive settlement
* Preserve atomic GP movements and associated business persistence
* Preserve durable business and financial idempotency
* Preserve stable tournament targeting across retries
* Resolve the three deferred MEDIUM findings before enabling paid registration
* Preserve explicit uncertain-COMMIT recovery without automatic retries
* Keep tournament provisioning and lifecycle mutations under trusted ownership
* Require appropriate catalog advisory-lock coordination
* Treat submitted competitive runs as untrusted claims until authoritative validation exists
* Use Europe/Lisbon calendar identity and explicitly approved scheduling rules
* Keep League and Knockout scoring and settlement server-authoritative
* Introduce real Simulator and physical-device end-to-end tests when compatible endpoints exist
* Keep migrations append-only and checksum-protected
* Preserve transaction, connection and graceful-shutdown safeguards
* Keep production runtime roles separate from operator and migration privileges
* Verify production grants, opening snapshots and ledger integrity before deployment
* Preserve JWT, persisted-session and refresh-token replay security
* Maintain comprehensive backend unit, PostgreSQL integration and Flutter tests
* Do not activate incomplete paid registration or competitive execution functionality
* Do not introduce unapproved gameplay, economy or pricing redesigns

---

## 🔄 Session Update

### Session: Session 49 — Authoritative Knockout Execution Design

### Status:

✅ Completed — READY WITH EXPLICIT DEFERRED DEPENDENCIES

---

### 🎯 Objective

Design and audit the complete server-authoritative Knockout competition execution architecture, extending the authenticated tournament catalog, paid registration infrastructure and financial guarantees completed in Sessions 47–48.

Define the authoritative monthly tournament lifecycle, registration handoff, roster freeze, random bracket generation, duel scheduling, gameplay validation, exact scoring, repechage, advancement, champion determination, immutable history and financial cancellation procedures.

Establish the required trust boundaries between Flutter gameplay and backend-validated competitive evidence, including deterministic gameplay reconstruction and recovery after interruptions.

Approve the product policies governing tournament timing, participation, run validation, competitive results, exceptional lifecycle transitions and guaranteed refunds.

Preserve the existing 25 GP registration cost, PostgreSQL transaction guarantees, GP ledger attribution, idempotency, uncertain-COMMIT recovery and restricted runtime permissions.

Produce a complete, dependency-ordered implementation roadmap identifying technical feasibility proofs, persistence requirements, security controls, testing gates and unresolved operational dependencies.

Keep all work strictly within architecture, review and planning scope. Preserve the existing repository implementation, Flutter mock runtime and disabled paid-registration feature gate.

---

### 📦 Deliverables

* [x] Session 48 architecture and implementation baseline reviewed
* [x] Existing Knockout game rules and mock behavior reviewed
* [x] Backend authentication, registration and GP infrastructure reviewed
* [x] PostgreSQL migrations 001–004 reviewed
* [x] Flutter gameplay engine and submission contracts reviewed
* [x] Existing authoritative versus client-controlled behavior distinguished
* [x] Session 49 organized into six architecture and audit steps

* [x] Step 1 — Architecture and Competition Rules Audit completed
* [x] Step 2 — Authoritative Tournament Lifecycle & Calendar Design completed
* [x] Step 2 — Final Design Consolidation completed
* [x] Step 3 — Authoritative Knockout Bracket & Duel Design completed
* [x] Step 3 — Final Design Consolidation completed
* [x] Step 4 — Authoritative Run Validation & Scoring Design completed
* [x] Step 4 — Final Design Consolidation completed
* [x] Step 5 — Authoritative Settlement, Advancement & Persistence Design completed
* [x] Step 5 — Final Design Consolidation completed
* [x] Step 6 — Final Architecture Audit & Implementation Roadmap completed

* [x] Lifecycle decisions L1–L5 approved
* [x] Bracket and duel decisions B1–B6 approved
* [x] Run validation decisions V1–V6 approved
* [x] Settlement decisions S1–S8 approved
* [x] Exceptional gameplay and lifecycle decisions S5.1–S5.6 approved

* [x] Authoritative tournament completion source designed
* [x] Europe/Lisbon registration handoff policy approved
* [x] Registration opening on the civil day after qualifying terminal evidence approved
* [x] Registration closing at the first midnight of the competition month approved
* [x] Future scheduling constraint `opens < closes <= starts` approved
* [x] Durable skipped-month handling designed
* [x] Automatic continuation to the first viable future tournament month approved
* [x] Definitive cancellation as a qualifying calendar handoff event approved
* [x] UUID-preserving tournament postponement approved
* [x] Seven-day mandatory suspension review policy approved
* [x] Separate champion, no-champion and cancellation outcomes designed

* [x] Verified paid-registration roster eligibility defined
* [x] Minimum initial field of two participants approved
* [x] Uniform server-authoritative random draw for every round approved
* [x] Uniform bye allocation and opening bracket reduction designed
* [x] Stable tournament, round, duel and draw identities designed
* [x] Immutable publication of complete participant assignments designed
* [x] Same-round repechage eligibility and ranking approved
* [x] Fully inactive duelists included in repechage eligibility
* [x] Persistent tied-duel vacancies included in repechage design
* [x] Auditable server-random final repechage tie-break approved
* [x] Unique advancement and incomplete-bracket continuation designed

* [x] Server-authorized run attempt protocol designed
* [x] Authoritative attempt ownership and duel binding designed
* [x] Device-independent competitive gameplay rules approved
* [x] Backend deterministic gameplay reconstruction selected
* [x] Versioned gameplay configuration and randomness provenance designed
* [x] Input transcript and immutable evidence receipt contract designed
* [x] One-hour elapsed gameplay limit preserved
* [x] No competitive advantage or continuation through advertisements approved
* [x] Deterministic interruption recovery policy approved
* [x] One actively playable attempt per player across devices approved
* [x] Unlimited sequential runs within the authorized window preserved
* [x] Complete pre-cutoff evidence admission required
* [x] Validation of every timely admitted submission required
* [x] Zero-point valid runs distinguished from inactivity
* [x] No partial competitive score from round closure approved
* [x] Late round opening with any positive remaining duration approved
* [x] Original exclusive round closing cutoff preserved
* [x] Durable evidence sealing and pending-validation blocking designed

* [x] Exact best-runs-block scoring approved
* [x] Exact competitive average comparison approved
* [x] Best individual accepted run approved as ordinary duel tie-break
* [x] Persistent ordinary ties classified without direct winners
* [x] Valid zero-point evidence approved to defeat inactivity
* [x] Strict direct-final-victory championship eligibility approved
* [x] Legitimate completion without champion approved
* [x] Immutable official results, opponents and advancement approved
* [x] Knockout-only historical runs approved for repechage statistics
* [x] Reproducible historical ranking snapshots designed
* [x] Officially finalized assigned duels counted for both players
* [x] Byes and repechage excluded from ordinary duel victories
* [x] Champion-only Hall of Fame architecture designed
* [x] Rebuildable player records and historical projections designed

* [x] Full 25 GP cancellation refund requirement preserved
* [x] Refund capacity reservation policy S6 approved
* [x] Combined wallet balance and outstanding refund reserve invariant defined
* [x] Atomic reservation creation with accepted paid registration designed
* [x] Independent, attributed and idempotent refund operation designed
* [x] Legacy liability reconciliation identified as a migration prerequisite
* [x] GP write-path and privilege enforcement identified as activation prerequisites

* [x] Final end-to-end architecture consistency audit completed
* [x] Transaction ownership and lock ordering reviewed
* [x] Publication, recovery and uncertain-COMMIT boundaries reviewed
* [x] Required forward-only PostgreSQL migrations planned
* [x] Deterministic gameplay parity proof identified as an early prerequisite
* [x] Financial reservation integrity proof identified as a critical prerequisite
* [x] Dependency-ordered implementation roadmap produced
* [x] Flutter Simulator and physical-device verification boundaries identified
* [x] Production activation and rollback gates defined
* [x] Three deferred Session 48 MEDIUM findings retained
* [x] No implementation changes performed
* [x] No migrations introduced
* [x] No documentation files modified by Codex
* [x] No commits created
* [x] Existing Flutter mock remains the default
* [x] Public paid Knockout registration remains disabled
* [x] Unsupported competitive backend routes remain unavailable
* [x] Final Session 49 verdict: READY WITH EXPLICIT DEFERRED DEPENDENCIES

---

### 🛠️ Work Done

* Completed Session 49 Step 1 — Architecture and Competition Rules Audit:
  * Reviewed the completed Session 48 registration and tournament foundation
  * Compared written Knockout rules with Flutter mock behavior
  * Identified missing authoritative execution and persistence components
  * Distinguished existing backend functionality from future client contracts
  * Reviewed game scoring, progression, registration timing and historical statistics
  * Identified gameplay trust-boundary and financial dependencies
  * Organized the subsequent design work into independently reviewable steps

* Completed Session 49 Step 2 — Authoritative Tournament Lifecycle & Calendar Design:
  * Defined authoritative terminal evidence for tournament completion
  * Approved monthly registration opening from the previous qualifying terminal event
  * Required Europe/Lisbon civil-date calculations
  * Defined registration closing at midnight on the first day of the competition month
  * Approved the future schedule constraint `registration_opens_at < registration_closes_at <= starts_at`
  * Defined the operator-authorized first tournament opening
  * Designed durable month-skip dispositions
  * Prohibited fabricated tournament completions and retroactive registration windows
  * Preserved tournament UUID and paid registrations during postponement
  * Distinguished definitive cancellation from legitimate completion without champion
  * Preserved full 25 GP refund obligations on cancellation
  * Defined consecutive civil-day round scheduling
  * Identified trusted lifecycle ownership, transaction and calendar dependencies

* Completed Session 49 Step 3 — Authoritative Knockout Bracket & Duel Design:
  * Approved eligibility for all verified committed paid registrants
  * Required a minimum of two eligible participants at initial roster freeze
  * Defined cancellation and refunds for zero- or one-player initial fields
  * Designed immutable frozen roster publication
  * Approved fresh uniform server-controlled draws for every round
  * Designed reproducible randomness provenance and draw identities
  * Defined opening bracket reduction and uniform byes
  * Designed unique participant assignment across duels and byes
  * Defined same-round repechage eligibility and common ranking
  * Included both participants of fully inactive duels in the candidate pool
  * Approved historical run count, historical score average and account-age ranking criteria
  * Approved reproducible random ordering for absolute repechage ties
  * Required one advancement per participant and explicit unfilled vacancies
  * Defined progression from the actual advancing field after incomplete rounds
  * Prohibited automatic champion attribution based only on survivor count
  * Approved late round publication with the original fixed closing midnight
  * Approved irreversible official publication of competitive results
  * Designed immutable result records and separate post-publication audit incidents

* Completed Session 49 Step 4 — Authoritative Run Validation & Scoring Design:
  * Audited Flutter's local level generation, animation, timing, geometry and PP calculation
  * Identified the absence of an authoritative competitive run POST on the backend
  * Confirmed that the existing Flutter final-score claim is not sufficient authoritative evidence
  * Selected server-issued configuration and deterministic replay of gameplay input evidence
  * Distinguished gameplay consistency verification from human-play assurance
  * Approved uniform competitive geometry independently of physical screen dimensions
  * Defined a future versioned headless gameplay simulation
  * Identified the need for portable randomness, numeric representation and simulation timing
  * Preserved the one-hour elapsed limit, including interruptions and background time
  * Removed ad-dependent competitive continuation from the approved design
  * Designed separate run-start, evidence-submission and status-recovery contracts
  * Bound each attempt to authenticated player, published duel and authorized window
  * Approved PostgreSQL-authoritative complete receipt admission before round cutoff
  * Preserved existing qualifying receipts on retries after cutoff
  * Required definitive validation for every timely admitted submission
  * Prevented evidence sealing while required validations remain unresolved
  * Designed immutable accepted-run and validation-outcome identities
  * Approved exact mathematical comparison of best-runs-block averages
  * Distinguished valid zero PP, invalid runs, inactivity and pending evidence
  * Approved progressive anti-automation protection with explicit residual risk
  * Identified cross-platform replay conformance as a mandatory implementation proof

* Completed Session 49 Step 5 — Authoritative Settlement, Advancement & Persistence Design:
  * Designed authoritative intake closure and immutable evidence sealing
  * Required settlement to consume only sealed, validated evidence
  * Defined exact duel score aggregates and selected accepted-run identities
  * Approved higher best individual run as the first ordinary tie-break
  * Defined tied duels without direct winners when all approved criteria remain equal
  * Approved valid zero-point evidence defeating inactivity
  * Included tied and inactive participants in the same-round repechage pool
  * Permitted an eligible candidate to fill the vacancy created by their own tied duel
  * Preserved unique candidate consumption and stable vacancy ordering
  * Prohibited ordinary victories or champion titles from repechage alone
  * Required a legitimate S1 direct win in a two-participant final for a championship
  * Designed `completedWithChampion`, `completedWithoutChampion` and `cancelled` outcomes
  * Approved Knockout-only authoritative historical statistics for repechage
  * Excluded the current round from historical tie-break inputs
  * Required stable historical snapshot membership and explicit missing-data handling
  * Approved counting every officially finalized assigned duel for both players
  * Excluded byes and repechage from ordinary wins and additional played-duel counts
  * Designed immutable competition history and champion-only Hall of Fame
  * Approved recovery of interrupted gameplay under the original attempt and clock
  * Required normally completed runs and prohibited round-cutoff partial scoring
  * Approved opening a delayed round with any positive remaining window
  * Approved one active competitive attempt per player across all devices
  * Approved suspension and authorized rescheduling after prolonged infrastructure failure
  * Approved mandatory suspension review within seven days
  * Approved recurring seven-day reviews after authorized extensions
  * Approved reserved wallet capacity for every outstanding potentially refundable entry
  * Designed full, independent 25 GP refund credits and reservation consumption
  * Approved cancellation as a qualifying calendar handoff event
  * Approved automatic skipping to the first future valid monthly tournament window
  * Designed idempotent financial obligations, settlement and historical projections

* Completed Session 49 Step 6 — Final Architecture Audit & Implementation Roadmap:
  * Reviewed the complete approved L, B, V and S decision sets
  * Audited the end-to-end paid-entry-to-settlement lifecycle
  * Audited roster freeze, draw, attempt authorization and receipt boundaries
  * Audited evidence validation, sealing and official publication
  * Audited repechage, advancement, championship and no-champion outcomes
  * Audited immutable competition history and player-record projections
  * Audited cancellation, monthly handoff, skipped months and suspension
  * Audited transaction ownership, lock ordering and uncertain-COMMIT recovery
  * Identified the GP refund-capacity invariant as a critical activation dependency
  * Confirmed current GP writers do not yet enforce refund reservations
  * Identified legacy liability reconciliation and writer-privilege restrictions as prerequisites
  * Identified animation-driven timing, local randomness and layout geometry as replay obstacles
  * Recommended a headless Dart/backend known-answer proof before full implementation
  * Confirmed midnight closes new evidence intake but not timely evidence validation
  * Verified the approved rules do not require provisional competitive results
  * Defined forward-only schema and API implementation sequencing
  * Defined separate architecture, implementation, migration, verification and activation gates
  * Produced twelve proposed implementation phases numbered 0–11
  * Recommended early parallel gameplay parity and financial integrity work
  * Identified remaining product, operational and technical blockers
  * Confirmed no repository modifications or production activation during Session 49

---

### 📁 Files Changed

No files were changed during Session 49.

Session 49 was strictly limited to architecture analysis, product-policy decisions, security review, technical design and implementation planning.

Relevant existing files reviewed included:

* `docs/App_Dev_Status.md`
* `docs/Game_Rules.md`
* `docs/Architecture.md`
* `docs/API_Plan.md`
* `docs/Backend_Plan.md`
* `docs/Persistence_Map.md`
* `docs/Anti_Cheat_Plan.md`
* `backend/src/app.ts`
* `backend/src/transaction.ts`
* `backend/src/economy/gp_executor.ts`
* `backend/src/economy/gp_repository.ts`
* `backend/src/knockout/knockout_tournament_catalog.ts`
* `backend/src/knockout/knockout_registration_service.ts`
* `backend/src/knockout/knockout_registration_repository.ts`
* `backend/src/knockout/knockout_tournament_calendar.ts`
* `backend/src/knockout/knockout_read_routes.ts`
* `backend/migrations/002_auth_accounts_sessions.sql`
* `backend/migrations/003_game_points_ledger.sql`
* `backend/migrations/004_knockout_registration.sql`
* `lib/features/game/game_screen.dart`
* `lib/features/game/domain/level_generator.dart`
* `lib/features/game/engine/game_collision_validator.dart`
* `lib/features/game/engine/precision_point_calculator.dart`
* `lib/features/knockout/data/mock_knockout_repository.dart`
* `lib/features/knockout/data/backend/backend_knockout_repository.dart`
* `lib/features/knockout/data/backend/knockout_registration_attempt_store.dart`
* `lib/features/knockout/domain/services/knockout_duel_score_calculator.dart`
* `lib/features/knockout/domain/services/knockout_repechage_selector.dart`

No new PostgreSQL migrations were created.

Migrations 001–004 and their checksums remained unchanged.

No implementation files, tests or documentation were modified.

No commit or push was performed during the reported Session 49 work.

---

### ⚠️ Notes / Decisions

* Session 49 is complete within its agreed architecture and design-only scope.
* Final verdict: READY WITH EXPLICIT DEFERRED DEPENDENCIES.
* The approved architecture is not equivalent to implemented competitive functionality.
* No authoritative Knockout execution engine was implemented during this session.
* No real bracket, run-validation, settlement or championship persistence was introduced.
* No existing PostgreSQL migration was modified.
* Flutter mock remains the default runtime.
* Paid registration remains disabled by default and restricted to controlled test injection.
* Competitive HTTP endpoints remain unavailable.
* Existing unsupported competitive projections continue to return explicit `501` responses.
* The 25 GP registration cost remains unchanged.
* The future registration schedule requires a forward migration supporting `opens < closes <= starts`.
* The existing strict `opens < closes < starts` constraint remains implemented until migration.
* Calendar handoff must be derived from qualifying committed terminal evidence.
* Definitive cancellation is now an approved qualifying handoff source.
* Skipped months must have durable evidence and cannot represent fabricated completed tournaments.
* Tournament postponement preserves UUID, paid registration and published competitive evidence.
* Round schedules use Europe/Lisbon civil days.
* Late publication may shorten the competitive window without extending the closing cutoff.
* No minimum remaining duration is required for late round opening.
* A round with no positive remaining window cannot be opened retroactively.
* All timely admitted runs must receive definitive validation.
* Infrastructure failure alone cannot invalidate timely competitive evidence.
* Official result publication requires completed validation and a sealed evidence set.
* Official scores, winners, advancement, opponents and titles are immutable after publication.
* Competitive runs require prior authoritative attempt authorization.
* Client-submitted scores and wall timestamps are not authoritative.
* Backend deterministic replay is approved but not implemented or independently proven.
* Competitive geometry and simulation timing must be device-independent.
* Competitive runs retain the one-hour elapsed cap and level-60 limit.
* Interruptions do not suspend or reset the one-hour clock.
* Recovery of interrupted runs requires verifiable original state and input history.
* Only one actively playable competitive attempt per player is permitted.
* Unlimited sequential runs remain allowed within the authorized window.
* No run receives partial PP solely because its round closes.
* New competitive evidence must obtain qualifying receipt admission before exclusive round closure.
* A previously committed receipt may be recovered after the cutoff.
* Rejected runs do not become valid zero-point runs.
* Valid zero-point runs count as legitimate competitive evidence.
* Best-runs-block scoring uses exact averages without pre-comparison rounding.
* Ordinary duels use highest individual accepted run to break exact-average ties.
* Ordinary ties can remain without a direct winner.
* Repescagem may fill a no-winner vacancy without creating an ordinary win.
* Repechage rankings use only qualifying same-round candidates.
* Repechage historical statistics use earlier authoritative Knockout rounds only.
* A championship requires a legitimate direct win in a two-participant final.
* A tournament can legitimately complete without champion.
* Byes and repechage do not count as ordinary duel victories.
* Officially finalized head-to-head duels count as played for both assigned players.
* Historical records and Hall of Fame must derive from immutable authoritative facts.
* Seven-day suspension reviews do not trigger automatic cancellation.
* A suspended tournament requires an authorized reschedule, extension or cancellation decision.
* Cancellation requires full independently attributed 25 GP refunds.
* Refund obligations must remain durable until actually satisfied.
* Each potentially refundable paid entry must reserve sufficient GP wallet capacity.
* The approved wallet invariant is `balance + outstanding reserve <= wallet ceiling`.
* Current GP infrastructure does not yet enforce the reserved-capacity invariant.
* All GP writers and database privileges must be audited before paid activation.
* Existing balances and refund liabilities require migration-time reconciliation.
* An unresolved or uncertain financial operation must not be automatically retried.
* No partial refunds or duplicate credits are permitted.
* Public paid registration activation requires separate authorization.
* Competitive endpoint activation requires separate authorization.
* Store submission readiness is not established by this architecture session.

Remaining product and operational decisions:

1. **Seven-day suspension timing:** Confirm seven elapsed 24-hour days versus Lisbon civil days and the anchor for repeated reviews.
2. **Suspension escalation:** Define precise operational triggers, responsible operator authority and authorized rescheduling/cancellation criteria.
3. **Interrupted gameplay behavior:** Specify deterministic phase progression during absence and the precise failure behavior when state reconstruction is impossible.
4. **Post-cap delivery:** Confirm that a legally finalized run can be submitted after its personal one-hour cap, provided receipt admission occurs before the round's fixed cutoff.
5. **Historical evidence gaps:** Preserve ranking holds when authoritative coverage is incomplete and specify any future exceptional fallback through separate approval.
6. **Participation reporting:** Decide how post-play tournament cancellations affect headline participation totals.
7. **Final-only ranking:** Decide whether an informational, non-advancing repechage ranking is required for an inactive or tied final.

Critical engineering and verification dependencies:

* Establish a portable versioned headless gameplay specification.
* Prove deterministic parity between Dart and the backend using canonical known-answer vectors.
* Prove deterministic interruption and restart recovery.
* Implement and verify authoritative start, receipt, validation and status operations.
* Implement immutable evidence sealing and round settlement.
* Implement complete roster, draw, duel and advancement persistence.
* Implement S6 refund reservation creation and full-credit execution.
* Prove all GP writers enforce the reserved-capacity invariant.
* Reconcile existing liability states and balances before financial cutover.
* Verify production PostgreSQL privileges and deployed database roles.
* Complete concurrent transaction, timeout, DST and unknown-COMMIT tests.
* Complete Flutter Simulator and physical-device end-to-end verification.
* Perform a separate security and production activation review.

Deferred Session 48 MEDIUM findings still requiring resolution before paid-registration activation:

1. **Server-side target binding after rollback:** Prevent an unresolved original idempotency key from being used against a changed tournament target after rollback.
2. **Canonical backend recovery identity:** Normalize backend identity while safely preserving previously stored Flutter pending attempts.
3. **Contradictory API envelopes:** Reject responses combining incompatible success and error states without clearing pending recovery information.

---

### 🧪 Validation

* [x] Step 1 — Architecture and Competition Rules Audit completed
* [x] Step 2 — Lifecycle and Calendar Design reviewed and consolidated
* [x] Step 3 — Bracket and Duel Design reviewed and consolidated
* [x] Step 4 — Run Validation and Scoring Design reviewed and consolidated
* [x] Step 5 — Settlement and Persistence Design reviewed and consolidated
* [x] Step 6 — Final Architecture Audit completed
* [x] All approved L, B, V and S policies included in consistency review
* [x] End-to-end authoritative competition state transitions audited
* [x] Transaction and financial safety boundaries reviewed
* [x] Registration and competition cutoff interactions reviewed
* [x] Uniform draw and opening bracket arithmetic checked
* [x] Same-round repechage and tie behavior reviewed
* [x] Exact scoring examples and block-selection boundaries checked
* [x] Champion and no-champion terminal rules reviewed
* [x] Calendar month skipping and DST arithmetic checked
* [x] GP refund reserve arithmetic and ceiling examples checked
* [x] Legacy over-capacity liability scenario analyzed
* [x] Known-answer gameplay parity proof plan defined
* [x] PostgreSQL and Flutter integration test requirements identified
* [x] Security and production activation blockers documented
* [x] Backend typecheck reported as passed
* [x] Backend unit tests reported as passed — 116 tests
* [x] `flutter analyze` reported no issues
* [x] Flutter test suite reported as passed — 655 tests
* [x] `git diff --check` reported as passed
* [x] Initial and final Git status reported clean
* [x] No files modified during Session 49

Final automated validation results reported by Codex:

* Backend typecheck — passed
* Backend unit tests — **116 passed**
* Flutter analysis — no issues
* Flutter tests — **655 passed**
* `git diff --check` — passed
* Total unit and Flutter tests rerun — **771 passed, 0 failed**

Validation limitations:

* PostgreSQL integration tests were not rerun during Session 49.
* The 142 PostgreSQL integration tests passed in the prior Session 48 baseline.
* Backend build was not independently verified in the final Step 6 audit.
* Deterministic Dart/backend replay parity was not tested.
* No authoritative competition integration tests were executed.
* No refund reservation or concurrency implementation tests were executed.
* No Flutter Simulator or physical-device trials were performed in Session 49.
* Production PostgreSQL grants and deployment credentials remain unverified.

Final audit outcome:

**READY WITH EXPLICIT DEFERRED DEPENDENCIES**

Session 49 is accepted as complete for architecture design and planning only.

---

### 📌 Next Session

**Proposed:** Session 50 — Knockout Implementation Foundations: Policy Contracts, Calendar Compatibility & Deterministic Gameplay Proof

Planned focus (to confirm when opening the next session):

* [ ] Review the approved Session 49 architecture and implementation roadmap
* [ ] Confirm remaining policies required for the initial implementation slices
* [ ] Establish versioned authoritative execution and timing contracts
* [ ] Define explicit technical acceptance gates for each implementation slice
* [ ] Preserve the existing Session 48 implementation baseline
* [ ] Prepare forward-only compatibility for `registration_opens_at < registration_closes_at <= starts_at`
* [ ] Update backend calendar validators and compatible Flutter readers
* [ ] Design and introduce authoritative calendar and lifecycle persistence incrementally
* [ ] Identify and reconcile legacy GP refund liabilities
* [ ] Inventory all GP balance writers and database privileges
* [ ] Prepare reservation-aware GP persistence and transaction boundaries
* [ ] Begin a portable headless gameplay specification
* [ ] Define canonical geometry, deterministic randomness and integer or fixed-point simulation timing
* [ ] Build an initial Dart/backend known-answer replay corpus
* [ ] Verify deterministic intermediate state and PP agreement in isolation
* [ ] Preserve current Flutter mock and unrelated gameplay modes
* [ ] Keep public paid registration disabled
* [ ] Keep competitive HTTP routes unavailable
* [ ] Require tests and independent review before each subsequent implementation step
* [ ] Carry forward all unresolved production and activation blockers

Session boundary:

* Session 50 must not assume Session 49 architecture is already implemented.
* Do not enable paid registration or competitive routes during initial foundation work.
* Do not modify migrations 001–004 or their checksums.
* Do not bypass historical GP ledger or idempotency constraints.
* Do not weaken the approved V3 receipt cutoff, V4 validation requirements or B6 finality.
* Do not treat client-reported PP, timestamps or gameplay results as authoritative.
* Do not introduce unapproved changes to the existing mock or League experience.
* Require separate authorization for financial migration cutover and production activation.

---

### 📊 Progress Update

* ✅ Sessions 1–45 — Completed, including intermediate refinement sessions and superseded functionality
* ✅ Session 46 — Backend Player Profile + Game Points Persistence Foundation
* ✅ Session 47 — Backend GP Business Integration Readiness + Authoritative Run Validation Planning
* ✅ Session 48 — Backend Knockout Tournament Lifecycle and Registration API Readiness
* ✅ Session 49 — Authoritative Knockout Execution Design
* ⏳ Session 50 — Knockout Implementation Foundations: Policy Contracts, Calendar Compatibility & Deterministic Gameplay Proof (proposed)

---

### 🧭 Current State

Last completed session: **Session 49 — Authoritative Knockout Execution Design**

Status: **Completed ✅ — READY WITH EXPLICIT DEFERRED DEPENDENCIES**

Next proposed session: **Session 50 — Knockout Implementation Foundations: Policy Contracts, Calendar Compatibility & Deterministic Gameplay Proof**

Current backend and competition state:

* Node.js 24, TypeScript and Fastify backend foundation implemented
* PostgreSQL connection, transaction and migration infrastructure implemented
* Backend authentication and persisted-session verification implemented
* Server-authoritative authenticated player identity implemented
* PostgreSQL GP economy, ledger and mutation persistence implemented
* Transaction-bound GP executor and existing financial idempotency implemented
* PostgreSQL Knockout registration persistence introduced through migration 004
* Operator-only tournament provisioning implemented
* Limited registration opening and closure transitions implemented
* Atomic 25 GP paid registration service implemented
* Historical financial and business replay behavior preserved
* Authenticated tournament discovery and registration reads implemented
* Separate competition and registration tournament selection supported
* Flutter durable pending-registration recovery implemented
* Paid registration HTTP adapter implemented but disabled by default
* Paid test route restricted to injection-only execution
* Competitive reads remain unavailable where authoritative evidence is missing
* Flutter backend mode remains opt-in
* Flutter mock runtime remains the default
* Session 49 lifecycle and calendar architecture approved
* Session 49 bracket, duel and repechage architecture approved
* Session 49 deterministic gameplay validation architecture approved
* Session 49 exact scoring and settlement architecture approved
* Session 49 championship and historical record policies approved
* Session 49 cancellation, suspension, refund and handoff policies approved
* Session 49 final architecture audit and implementation roadmap completed
* Calendar equality constraint remains unimplemented
* Automatic tournament handoff and month skipping remain unimplemented
* Tournament suspension and recurring review remain unimplemented
* Refund reservation and cancellation credit execution remain unimplemented
* Authoritative frozen roster and bracket persistence remain unimplemented
* Authoritative duel publication and progression remain unimplemented
* Server-authoritative run attempts and evidence validation remain unimplemented
* Deterministic cross-platform gameplay replay remains unimplemented and unproven
* Evidence sealing and immutable competitive settlement remain unimplemented
* Championship persistence and Hall of Fame remain unimplemented
* Historical player-statistic projections remain unimplemented
* The three Session 48 MEDIUM activation findings remain unresolved
* Production GP reservation integrity remains unverified
* Production PostgreSQL roles, grants and migration rollout remain unverified
* Physical-device and full competitive end-to-end testing remain pending
* Paid-registration production activation remains prohibited
* Competitive backend endpoint activation remains prohibited
* Store submission readiness has not been established

Future session policy:

* Keep implementation sessions narrowly scoped and independently testable
* Use the Session 49 architecture as the approved design baseline
* Preserve all approved L1–L5, B1–B6, V1–V6 and S1–S8 decisions
* Resolve remaining policies before dependent implementation approvals
* Prioritize deterministic gameplay feasibility and refund integrity proofs
* Preserve transaction-bound GP mutation ownership and ledger attribution
* Preserve durable idempotency and explicit uncertain-COMMIT reconciliation
* Enforce authoritative tournament, round, duel and player identities
* Keep backend validation independent of client-reported scores
* Require exact competitive scoring and immutable published results
* Keep all timely receipt validation mandatory before official settlement
* Enforce one active competitive attempt per player across devices
* Preserve original attempt timing across interruption and recovery
* Preserve Europe/Lisbon civil-date and DST correctness
* Implement forward-only PostgreSQL migrations without changing applied checksums
* Resolve the three deferred Session 48 MEDIUM findings before paid activation
* Reconcile all outstanding refund liabilities and restrict GP writer privileges
* Keep existing mock functionality as the default until authoritative execution is ready
* Validate Flutter and backend integration before exposing competitive features
* Require PostgreSQL concurrency, device, recovery and load testing
* Keep production activation and Store submission as separate approval decisions
* Do not claim completion of functionality based solely on approved architecture
