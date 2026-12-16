# SportConnect

Plataforma para organizar esportes amadores: formação de times, agendamento de quadras em tempo real e
**rateio automático** de custos (a reserva só é confirmada quando todas as cotas estão pagas).
Contexto completo do produto em [`docs/00-brief.md`](docs/00-brief.md).

Este repositório contém o app **Kotlin Multiplatform + Compose Multiplatform** com UI 100% compartilhada para
**Android, iOS, Desktop (JVM) e Web (Wasm)**. No estado atual já tem o design system, as regras de negócio (rateio, prazos,
estados da reserva, reembolso), as telas do atleta/organizador e da arena — o app em si ainda roda contra dados fictícios
(`core/data/fake`), mas já existe o esqueleto de um **backend real** (módulo `:server`, Ktor) com autenticação OTP/JWT e
persistência Postgres, e a decisão do gateway de pagamento (Asaas) já foi tomada. Veja o quadro "Estado atual do projeto"
mais abaixo e a arquitetura do backend em [`docs/14-arquitetura-backend.md`](docs/14-arquitetura-backend.md).

## Design

O design é a parte mais documentada do projeto: identidade visual, design system, telas e textos. Ideia central da marca:
**"Fechou o jogo"** — o horário só é confirmado quando todas as cotas estão pagas.

<p align="center">
  <img src="docs/assets/app-icon.svg" alt="Ícone do SportConnect" width="96">
</p>

| Quero ver… | Onde |
|---|---|
| Todas as telas-chave do MVP numa imagem só | [`docs/assets/mockups/00-overview-light.png`](docs/assets/mockups/00-overview-light.png) · [tema escuro](docs/assets/mockups/00-overview-dark.png) |
| Mockups interativos das telas | [`docs/ui-mockups.html`](docs/ui-mockups.html) ([abrir no navegador](https://htmlpreview.github.io/?https://github.com/TalissonVitorino/sportconnect/blob/main/docs/ui-mockups.html)) |
| Style guide (cores, tipografia, componentes) | [`docs/style-guide.html`](docs/style-guide.html) ([abrir no navegador](https://htmlpreview.github.io/?https://github.com/TalissonVitorino/sportconnect/blob/main/docs/style-guide.html)) · [PDF](docs/style-guide.pdf) |
| Identidade visual (marca, cor, tipo, forma, movimento) | [`docs/05-visual-design.md`](docs/05-visual-design.md) |
| Design system "Placar DS" (componentes `SC*`) | [`docs/06-design-system.md`](docs/06-design-system.md) |
| Design de cada tela (estados, regras, tokens) | [`docs/10-ui-design.md`](docs/10-ui-design.md) |
| Fluxos e wireframes | [`docs/09-ux-design.md`](docs/09-ux-design.md) |
| Textos do app | [`docs/07-ux-writing.md`](docs/07-ux-writing.md) |
| Tokens de design (JSON) | [`docs/design-tokens.json`](docs/design-tokens.json) |
| Logo | [`docs/assets/logo.svg`](docs/assets/logo.svg) · [ícone](docs/assets/app-icon.svg) |

### Telas do fluxo principal

Do jogo marcado ao jogo confirmado: início → buscar quadra → escolher horário → criar jogo → detalhe do rateio →
pagar com Pix → convite → "Fechou!".

<table>
  <tr>
    <td align="center"><img src="docs/assets/mockups/01-home.png" width="180" alt="Início"><br><sub><b>Início</b></sub></td>
    <td align="center"><img src="docs/assets/mockups/02-explore.png" width="180" alt="Buscar quadra"><br><sub><b>Buscar quadra</b></sub></td>
    <td align="center"><img src="docs/assets/mockups/03-slots.png" width="180" alt="Escolher horário"><br><sub><b>Escolher horário</b></sub></td>
    <td align="center"><img src="docs/assets/mockups/04-create.png" width="180" alt="Criar jogo"><br><sub><b>Criar jogo</b></sub></td>
    <td align="center"><img src="docs/assets/mockups/05-game.png" width="180" alt="Rateio do jogo"><br><sub><b>Rateio do jogo</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/mockups/06-pix.png" width="180" alt="Pagar com Pix"><br><sub><b>Pagar com Pix</b></sub></td>
    <td align="center"><img src="docs/assets/mockups/07-invite.png" width="180" alt="Convite"><br><sub><b>Convite</b></sub></td>
    <td align="center"><img src="docs/assets/mockups/08-fechou.png" width="180" alt="Fechou!"><br><sub><b>"Fechou!"</b></sub></td>
    <td align="center"><img src="docs/assets/mockups/09-arena.png" width="180" alt="Minha Arena"><br><sub><b>Minha Arena</b></sub></td>
    <td></td>
  </tr>
</table>

Painel da arena em tela grande (desktop/web):

<p align="center">
  <img src="docs/assets/mockups/10-desk.png" width="720" alt="Painel da arena em tela grande">
</p>

### O app rodando

Capturas renderizadas pelos testes do próprio app (tema claro e escuro), em [`build-screens/`](build-screens/):

<table>
  <tr>
    <td align="center"><img src="build-screens/app-home-compact-light.png" width="180" alt="Início, tema claro"><br><sub>Início · claro</sub></td>
    <td align="center"><img src="build-screens/app-home-compact-dark.png" width="180" alt="Início, tema escuro"><br><sub>Início · escuro</sub></td>
    <td align="center"><img src="build-screens/app-game-compact-light.png" width="180" alt="Jogo, tema claro"><br><sub>Jogo · claro</sub></td>
    <td align="center"><img src="build-screens/app-pix-compact-light.png" width="180" alt="Pagamento Pix"><br><sub>Pix</sub></td>
    <td align="center"><img src="build-screens/app-fechou-compact-light.png" width="180" alt="Fechou!"><br><sub>"Fechou!"</sub></td>
  </tr>
</table>

## Estrutura

```
sportconnect/
├── settings.gradle.kts / build.gradle.kts / gradle.properties
├── gradle/libs.versions.toml          # version catalog (única fonte de versões)
├── gradlew, gradlew.bat, gradle/wrapper/  # Gradle 9.9.1
├── androidApp/                        # app Android (com.android.application): MainActivity, Application, Manifest
├── composeApp/                        # módulo KMP com o app inteiro (biblioteca Android-KMP no Android)
│   └── src/
│       ├── commonMain/kotlin/br/com/sportconnect/   # código compartilhado (ver pacotes abaixo)
│       ├── commonMain/composeResources/             # strings/imagens (Compose Resources, classe Res)
│       ├── commonTest/                              # testes kotlin.test (rodam em todos os alvos)
│       ├── iosMain/       # MainViewController() consumido pelo Swift
│       ├── desktopMain/   # main.kt com Window
│       └── wasmJsMain/    # main.kt com ComposeViewport + resources/index.html
├── iosApp/                            # projeto Xcode (SwiftUI hospedando o Compose)
│   ├── iosApp.xcodeproj
│   ├── Configuration/Config.xcconfig  # TEAM_ID, bundle id, versão
│   └── iosApp/ (iOSApp.swift, ContentView.swift, Info.plist, Assets.xcassets)
├── server/                            # backend real (Kotlin/JVM puro, Ktor) — NÃO depende de :composeApp
│   └── src/
│       ├── main/kotlin/br/com/sportconnect/
│       │   ├── server/        # routing, auth (OTP+JWT), config, persistência (Exposed/Flyway)
│       │   └── core/          # arquivos de domínio puro PORTADOS verbatim de composeApp (ver docs/14 §1)
│       ├── main/resources/db/migration/   # migrações Flyway
│       └── test/kotlin/       # kotlin.test; testes de persistência usam Testcontainers (Postgres real)
└── docs/                              # documentação de produto/design/arquitetura
```

## Arquitetura de pacotes (`commonMain`)

Todo o código compartilhado fica no módulo `:composeApp` (o `:androidApp` só tem o entry point Android), organizado em camadas por pacote. As dependências apontam sempre
"para dentro": `feature → domain ← data`, e `model` não depende de nada.

```
                ┌──────────────┐
                │  navigation  │  rotas type-safe (@Serializable) + NavHost
                └──────┬───────┘
                       ▼
┌────────────┐   ┌──────────────┐    ┌─────────────────────┐
│     di     │──▶│  feature/*   │───▶│ core/designsystem   │ tema, tokens, componentes
│  (Koin)    │   │ Screen + VM  │    └─────────────────────┘
└─────┬──────┘   └──────┬───────┘
      │                 ▼
      │          ┌──────────────┐     ┌──────────────┐
      ├─────────▶│ core/domain  │◀────│  core/data   │ repositórios (memória → Ktor)
      │          │ casos de uso │     └──────┬───────┘
      │          │ + interfaces │            │
      │          └──────┬───────┘            │
      │                 ▼                    ▼
      │          ┌──────────────────────────────┐
      └─────────▶│         core/model           │ entidades puras (Sport, Money…)
                 └──────────────────────────────┘
```

| Pacote | Responsabilidade | Hoje contém |
|---|---|---|
| `core/model` | Entidades e value objects puros, serializáveis | `Sport`, `Money` (centavos de BRL), `Jogo`, `Reserva`, `Cota`, `Arena`, `Slot`, `Pagamento`, `Repasse` |
| `core/domain` | Regras de negócio e contratos de repositório | `SplitCostUseCase` (rateio), `HoldDeadlineCalculator`, `ReservationStateMachine`, `RefundPolicy`, `WaitlistManager`, `PayoutCalculator`, casos de uso das telas e interfaces de repositório |
| `core/data` | Implementações de repositório (remoto/local) | Repositórios fictícios em memória (`core/data/fake`): arenas, jogos, Pix simulado, autenticação |
| `core/designsystem` | Tema Material 3 e componentes do design system | `SportConnectTheme` (claro e escuro), 19 componentes `SC*`, catálogo e logo |
| `feature/<nome>` | Uma pasta por funcionalidade: `XxxScreen` + `XxxViewModel` (+ UiState) | `home`, `explore`, `arena`, `slots`, `creategame`, `game`, `payment`, `invite`, `resolve`, `mygames`, `profile`, `auth`, `onboarding` e `arenaadmin` (Minha Arena) |
| `navigation` | Grafo de navegação e rotas | Rotas type-safe, `AppNavHost` e navegação adaptativa (barra inferior e rail) |
| `di` | Módulos Koin e `initKoin()` (chamado por cada plataforma) | `dataModule`, `domainModule`, `featureModule` |

Decisões e trade-offs:

- **Módulo único por enquanto.** Mais simples e mais rápido de configurar; a separação é garantida por pacote.
  Quando o código crescer (ou o build ficar lento), os pacotes `core/*` e `feature/*` podem virar módulos
  Gradle próprios (`:core:model`, `:feature:game`…) sem mudar a estrutura de pastas interna.
- **Koin** para DI por ser multiplataforma, sem geração de código, e com `koinViewModel()` para Compose.
- **Navegação/ViewModel da JetBrains** (`org.jetbrains.androidx.*`) para manter a mesma API do Jetpack em
  todos os alvos.
- **Dinheiro em centavos (`Long`)**, nunca `Double`: no rateio, a sobra de centavos vai para a cota do
  organizador (PRD, RN-04), para que a soma das cotas seja sempre igual ao total.
- **Ktor** já está declarado (core, content-negotiation, logging, engines OkHttp/Darwin/JS), pronto para o
  `core/data` remoto.

## Backend (`:server`)

Módulo Gradle novo e **independente** — Kotlin/JVM puro, não depende de `:composeApp` como dependência Gradle.
O código de domínio puro (`core/model`, `ReservationStateMachine` e afins) é **copiado verbatim** de `:composeApp`
para dentro de `:server` (mesmo pacote), em vez de compartilhado via módulo — decisão registrada em
[`docs/14-arquitetura-backend.md`](docs/14-arquitetura-backend.md) §1, pra manter os ciclos de deploy do app e do
servidor desacoplados.

| Camada | Stack | Onde |
|---|---|---|
| HTTP/routing | Ktor 3.6.1 (Netty), StatusPages com envelope de erro único (`{"erro":{"codigo","mensagem"}}`) | `server/.../server/http`, `server/.../server/routes` |
| Autenticação | OTP + JWT (`com.auth0:java-jwt`), claim `tipo` distingue token de acesso/renovação | `server/.../server/auth` |
| Persistência | PostgreSQL via Exposed + HikariCP; migrações Flyway | `server/.../server/persistence`, `server/.../resources/db/migration` |
| DI | Koin (`koin-ktor`) | `server/.../server/di` |
| Config | `AppConfig` a partir de variáveis de ambiente (`JWT_SECRET`, `DATABASE_URL`, …) | `server/.../server/config` |

Rotas implementadas até aqui: `GET /saude`, `POST /auth/otp`, `POST /auth/otp/confirmar`, `GET /me` (protegida por JWT).
O contrato completo (todas as rotas, catálogo de erros) está em [`docs/15-contrato-api.md`](docs/15-contrato-api.md); o
modelo de dados/schema em [`docs/16-modelo-dados.md`](docs/16-modelo-dados.md); a escolha do gateway de pagamento
(**Asaas**) em [`docs/17-adr-gateway-pagamento.md`](docs/17-adr-gateway-pagamento.md). O cliente (`:composeApp`) ainda
não fala com esse backend — continua 100% contra `core/data/fake` até esse trabalho de integração ser feito.

```bash
./gradlew :server:test   # requer Docker rodando (Testcontainers sobe um Postgres real para os testes)
```

## Como rodar

Pré-requisitos: JDK 17+ (testado com JDK 21). Use sempre o wrapper (`./gradlew`).

### Android
- Abra a pasta raiz no **Android Studio** (ou IntelliJ IDEA com plugin Kotlin Multiplatform) e rode a
  configuração `androidApp`.
- Pela linha de comando: `./gradlew :androidApp:assembleDebug` (APK em `androidApp/build/outputs/apk/debug/`)
  ou `./gradlew :androidApp:installDebug` com um dispositivo/emulador conectado.
- Requer Android SDK (compileSdk 37). Defina `sdk.dir` em `local.properties` ou `ANDROID_HOME`.

### Desktop (JVM)
```bash
./gradlew :composeApp:run
```
Pacote nativo: `./gradlew :composeApp:packageDistributionForCurrentOS` (DMG/MSI/DEB).

### Web (Wasm)
```bash
./gradlew :composeApp:wasmJsBrowserDevelopmentRun
```
Abre um dev server com hot reload. Build de produção: `./gradlew :composeApp:wasmJsBrowserDistribution`
(saída em `composeApp/build/dist/wasmJs/productionExecutable/`). O Gradle baixa Node.js e Yarn sozinho.

### iOS
Requer macOS + Xcode 16 ou superior.
1. Abra `iosApp/iosApp.xcodeproj` no Xcode (ou use a configuração `iosApp` do Android Studio / Fleet com o
   plugin KMP).
2. Opcional para rodar em dispositivo: preencha `TEAM_ID` em `iosApp/Configuration/Config.xcconfig`.
3. Escolha um simulador e rode. A fase de build "Compile Kotlin Framework" chama
   `./gradlew :composeApp:embedAndSignAppleFrameworkForXcode`, que gera o framework `ComposeApp`.

O `.xcodeproj` foi escrito à mão seguindo o template do wizard do KMP (formato Xcode 16, pasta
sincronizada) e **não pôde ser aberto num Xcode real** no ambiente em que foi criado (Linux). Se o Xcode
recusar o projeto, recrie-o assim:
1. Xcode → File → New → Project → iOS App (SwiftUI), nome `iosApp`, salvo dentro de `iosApp/`, bundle id
   `br.com.sportconnect.app`; troque os arquivos gerados por `iOSApp.swift`, `ContentView.swift` e `Info.plist`
   deste repositório.
2. Em Build Phases, adicione uma *Run Script Phase* **antes** de "Compile Sources" com:
   `cd "$SRCROOT/.." && ./gradlew :composeApp:embedAndSignAppleFrameworkForXcode`
3. Em Build Settings: `ENABLE_USER_SCRIPT_SANDBOXING = NO`,
   `FRAMEWORK_SEARCH_PATHS += $(SRCROOT)/../composeApp/build/xcode-frameworks/$(CONFIGURATION)/$(SDK_NAME)`,
   `OTHER_LDFLAGS += -framework ComposeApp`.

Alternativa: gerar um projeto novo no [wizard do KMP](https://kmp.jetbrains.com) com os mesmos ids e copiar
só a pasta `iosApp/`.

### Testes
```bash
./gradlew :composeApp:desktopTest          # rápido, roda commonTest na JVM
./gradlew :composeApp:allTests             # todos os alvos disponíveis no host
./gradlew :composeApp:testAndroidHostTest  # commonTest no Android (requer SDK)
./gradlew :server:test                     # backend; requer Docker rodando (Testcontainers)
```

## Máquinas sem Android SDK (`disableAndroid`)

O alvo Android vem **habilitado por padrão** (`disableAndroid=false` em `gradle.properties`). Para CI de
desktop/web ou containers sem SDK, desligue o plugin Android-KMP, o target Android do `:composeApp` e o
módulo `:androidApp` por completo:

```bash
./gradlew :composeApp:desktopTest -PdisableAndroid=true
```

ou, para valer sempre na sua máquina sem alterar o repositório, adicione em `~/.gradle/gradle.properties`:

```properties
disableAndroid=true
```

Com a propriedade ligada, o build registra `SportConnect: alvo Android DESABILITADO`, o `androidMain`
é ignorado e o `:androidApp` sai do build. Não faça commit de `disableAndroid=true` no `gradle.properties` do projeto.

## Estado atual do projeto

| Camada | Estado |
|---|---|
| Documentação de design (`docs/01` a `docs/10`) | Completa. Os pontos que dependem de decisão estão em "Pendências" abaixo |
| Design System em Compose (`core/designsystem`) | 19 componentes `SC*`, temas claro e escuro, catálogo |
| Domínio e dados fake (`core/model`, `core/domain`, `core/data`) | Regras de rateio, prazos, estados, reembolso, lista de espera e repasse, com dados de demonstração |
| Telas do atleta e organizador (`feature/*`) | Implementadas sobre dados fake |
| Telas da Minha Arena (`feature/arenaadmin`) | Implementadas sobre dados fake |
| Desktop e Web (Wasm) | Compilam; 196 testes passando em `desktopTest` |
| Android e iOS | Android compila e gera APK (`:androidApp:assembleDebug`); iOS compila o framework Kotlin e o app Xcode contra o simulador |
| Backend (`:server`) | Esqueleto real: módulo Ktor, auth OTP+JWT, Postgres (Exposed/Flyway), `GET /me` protegida — 75 testes, incluindo integração real contra Postgres via Testcontainers. Ainda não implementa `/jogos` nem pagamento; ver [`docs/14`](docs/14-arquitetura-backend.md) |

O app (`:composeApp`) ainda roda contra dados fictícios: o Pix é simulado (`FakePaymentGateway`) e confirma sozinho
após cerca de 3 s. O gateway de pagamento real já foi escolhido (**Asaas** — [`docs/17`](docs/17-adr-gateway-pagamento.md)),
mas a integração em `:server` ainda não foi implementada.

### Demonstração

- Usuário padrão: Rafael Souza (organizador). Código OTP de demonstração: `123456`.
- Jogo de exemplo para o convidado: código `RACHA8`.
- Em Perfil, "Tenho uma arena" entra como gestor da Arena Vila Madalena.
- Capturas de tela renderizadas pelos testes: `build-screens/`. Mockups de design: `docs/ui-mockups.html`. Style guide: `docs/style-guide.html`.

### Pendências (decisões de produto e jurídicas)

- ~~Escolher o gateway de pagamento e saber se ele exige CPF de quem paga~~ — resolvido: **Asaas**, CPF é exigência
  do gateway (não do Banco Central), decisão técnica tomada mas pendente de validação jurídica da base regulatória.
  Ver [`docs/17-adr-gateway-pagamento.md`](docs/17-adr-gateway-pagamento.md).
- Q-06 (`docs/03` §15): a página de convite em Compose/Wasm atinge LCP ≤ 2,5s, ou precisa de página web leve separada?
- Definir quem emite nota fiscal.
- Redigir os termos de uso, a política de privacidade e o termo de adesão da arena (CT-05 a CT-07 do PRD) e fazer a revisão jurídica (CDC) dos prazos, multas e textos de dinheiro e reembolso. Prazos, taxas e percentuais dos documentos são propostas, não validados.
- Validar com usuários reais as hipóteses do `docs/01-ux-research.md`.
- A fonte de verdade das strings é `composeApp/src/commonMain/composeResources/values/` (`strings.xml` e `strings_arena.xml`). O `docs/strings-pt-BR.xml` é uma cópia gerada por `python3 tools/sync_strings_doc.py`; não edite à mão.

## Rastreabilidade: os 5 planos dos Elementos da Experiência do Usuário (Garrett)

| Plano | Elementos | Onde está |
|---|---|---|
| Estratégia | Necessidades do usuário; objetivos do produto | `docs/01-ux-research.md`, `docs/03-product-design-prd.md`, `docs/04-ux-metrics.md` |
| Escopo | Especificações funcionais; requisitos de conteúdo | `docs/03-product-design-prd.md` (user stories e regras de negócio), `docs/07-ux-writing.md` |
| Estrutura | Design de interação; arquitetura da informação | `docs/09-ux-design.md` (fluxos, sitemap, estados), `docs/02-service-design.md` |
| Esqueleto | Design de interface; navegação; design da informação | `docs/09-ux-design.md` (wireframes), `docs/10-ui-design.md`, `docs/06-design-system.md`, pacote `navigation/` |
| Superfície | Design sensorial | `docs/05-visual-design.md`, `docs/style-guide.html`, `docs/ui-mockups.html`, pacote `core/designsystem/` |

Transversais: `docs/08-design-ops.md` (processo do time) e `docs/00-brief.md` (contexto). Os requisitos de conteúdo além de texto (fotos de arenas, regras por esporte, termos de uso, ajuda) estão em `docs/03-product-design-prd.md`, seção 6.4; os textos jurídicos ainda precisam ser redigidos e revisados.

## Versões

| Componente | Versão |
|---|---|
| Gradle (wrapper) | 9.9.1 |
| Kotlin (KMP, Compose compiler, serialization) | 2.4.21 |
| Compose Multiplatform (runtime/foundation/ui/resources) | 1.12.2 |
| Compose Material 3 (`org.jetbrains.compose.material3`) | 1.9.0 |
| Material Icons Extended (`org.jetbrains.compose.material`) | 1.7.3 (última publicada) |
| Android Gradle Plugin (`com.android.application` + `com.android.kotlin.multiplatform.library`) | 9.5.1 |
| Android compileSdk / targetSdk / minSdk | 37 / 37 / 24 |
| androidx.activity:activity-compose | 1.13.0 |
| JetBrains lifecycle-viewmodel-compose / runtime-compose | 2.11.0 |
| JetBrains navigation-compose | 2.10.0 |
| kotlinx-coroutines | 1.11.0 |
| kotlinx-datetime | 0.8.0 |
| kotlinx-serialization-json | 1.13.0 |
| Koin (BOM: core, compose, compose-viewmodel, android) | 4.2.2 |
| Ktor client | 3.6.1 |
| iOS deployment target | 16.0 (alvos `iosArm64`, `iosSimulatorArm64`) |

Observações:
- Com o AGP 9 o plugin `com.android.application` não pode mais ser aplicado num módulo KMP. Por isso o
  entry point Android foi para `:androidApp` (Kotlin embutido do AGP, sem `kotlin-android`) e o
  `:composeApp` usa `com.android.kotlin.multiplatform.library` (sem build variants: o `ui-tooling` entra
  via `androidRuntimeClasspath`).
- O Gradle 9.9 ainda mostra avisos de depreciação vindos dos plugins do Kotlin 2.4 e do Compose
  (atributos enum / hot reload); somem ao atualizar para o Kotlin 2.5 quando sair.
- O alvo `iosX64` (simuladores em Macs Intel) não foi incluído.
