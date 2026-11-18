# Jogos: criar, pagar, cancelar Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implementar `POST /jogos`, `POST /jogos/{id}/pagar` e `POST /jogos/{id}/cancelar` no backend `:server`, ponta a ponta contra Postgres real, reaproveitando a máquina de estados/calculadoras já portadas (plano anterior, Task 7) e um gateway de pagamento fake que confirma sozinho, para que o fluxo central do produto ("rachou, confirmou") funcione de verdade no servidor pela primeira vez.

**Architecture:** Camada de persistência nova (Exposed) para `arenas/quadras/slots` (leitura, com seed) e `jogos/cotas/jogos_historico/pagamentos` (leitura+escrita, com concorrência otimista via `version`); um `GameService` que orquestra `ReservationStateMachine` + persistência + efeitos (slot, estorno) — versão deliberadamente mais enxuta que o `ReservationService` do cliente, sem jobs agendados, WebSocket, lista de espera, analytics ou repasse (fora de escopo desta rodada); três rotas HTTP novas que portam a lógica de `CreateGameUseCase`/`PayShareUseCase`/`CancelGameUseCase` do cliente, adaptada para a persistência real.

**Tech Stack:** Mesma stack do `:server` já em produção — Ktor 3.6.1, Koin (`koin-ktor`), Exposed + HikariCP + Flyway, PostgreSQL, `kotlin.test`, Testcontainers (reusa `PostgresTestContainer` do plano anterior). Nenhuma biblioteca nova.

**Spec:** [14 — Arquitetura técnica](../../14-arquitetura-backend.md) §6 (máquina de estados), §7 (concorrência otimista), §9 (jobs agendados — fora de escopo, citado só para contraste); [15 — Contrato de API](../../15-contrato-api.md) §3 (Arenas e quadras), §5 (Jogos), §12 (catálogo de erros), §13 (apêndice eventos→endpoint); [16 — Modelo de dados](../../16-modelo-dados.md) §3 (arenas/quadras/slots), §4 (jogos/reservas/cotas), §5 (pagamentos). Depende do plano já executado e mesclado: [2026-11-18-esqueleto-backend-ktor.md](2026-11-18-esqueleto-backend-ktor.md) — em especial a Task 7 dele, que já portou `ReservationStateMachine`, `HoldDeadlineCalculator`, `SplitCostUseCase`, `RefundPolicy` e os `core/model` (`Jogo`, `Reserva`, `Cota`, `Arena`, `Slot`, `Sport`, `Money`, `Pagamento`, `Social`) para `server/src/main/kotlin/br/com/sportconnect/core/` — **este plano não re-porta nada disso, só constrói persistência e rotas em cima**.

## Global Constraints

- Dinheiro é sempre `Long` em centavos (RN-01) — já garantido pelo `Money` portado; nenhuma tabela nova usa `numeric`/`float`.
- `V` (valor total) é congelado na criação do jogo a partir do `slots.preco_centavos` vigente (RN-02) — nunca recalculado depois.
- `N` (número de vagas) válido por `Sport.aceitaVagas(n, capacidadeQuadra)` (RN-03/05) — já implementado em `Sport.kt` portado, só chamar.
- Cota mínima R$ 5,00 = `SplitCostUseCase.COTA_MINIMA` (RN-06) — já portado, só chamar `rateio.respeitaCotaMinima`.
- Trava de checkout de 10 min = `HoldDeadlineCalculator.TRAVA_CHECKOUT` (RN-08/19) — já portado.
- **Zero double-booking (RNF-04/05):** dois `POST /jogos` concorrentes para o mesmo slot não podem ambos criar um jogo não-terminal; dois `/pagar` concorrentes para a mesma cota `PENDENTE` não podem ambos "ganhar" a cota. Garantido em camadas: constraint `EXCLUDE USING gist` do Postgres (doc16 §4, índice `jogos_sem_sobreposicao`) + índice único `jogos_slot_ativo_unico` para o slot, e `version` otimista (doc14 §7) para a `Reserva`/`Jogo` — toda escrita checa o `version` lido e falha com `409 CONFLITO_DE_VERSAO` se desatualizado, nunca sobrescreve silenciosamente.
- `Idempotency-Key` obrigatório em `/jogos/{id}/pagar` (RNF-06, doc15 header): reenviar a mesma chave devolve a mesma `Cobranca`, nunca gera um segundo `Pagamento`.
- Convenção de nomes já estabelecida (doc14 §3): campo JSON = nome Kotlin exato da propriedade.
- Envelope de erro já estabelecido (Tasks 2 do plano anterior): `{"erro":{"codigo":"...","mensagem":"..."}}`; nenhum código novo sem estar documentado no catálogo (doc14 §5) — ver Ruling abaixo sobre `TRANSICAO_INVALIDA`.
- **Ruling (decisão deste plano, documentar no doc15 §12 na Task 4):** `ReservationStateMachine` lança `TransicaoInvalidaException` (mensagem livre, sem campo `codigo`) para transições inválidas que dependem do estado atual (ex.: cancelar fora da janela gratuita, RN-23). O catálogo de erros do doc15 não tem um código por mensagem de transição — e doc14 §5 proíbe inventar um código novo por situação sem documentar. Em vez de inventar um código por caso, este plano documenta **um** código genérico e estável, `TRANSICAO_INVALIDA` (422), para qualquer rejeição da máquina de estados que não tenha um código mais específico já catalogado — e adiciona essa entrada ao doc15 §12 como parte da Task 4. A mensagem da exceção vai no campo `mensagem` do envelope (já é texto amigável).
- **Ruling (decisão deste plano):** a tabela `convites` (doc16 §6) **não é criada nesta rodada** — `GET /jogos/convite/{codigo}` (que a usaria para múltiplos canais) está fora de escopo, e `jogos.codigo_convite` já tem índice único (doc16 §4) suficiente para o que `POST /jogos` precisa (gerar e devolver o código). Revisitar quando a página de convite web for implementada.
- Gateway fake: usa `java.security.SecureRandom`-equivalente já não é necessário aqui (não há segredo numérico pequeno tipo OTP); o código de convite usa `kotlin.random` **não** — ver Task 5, que corrige a geração para `java.security.SecureRandom` (o cliente usa `kotlin.random.Random`, não criptográfico; o servidor, sendo JVM puro, não tem essa limitação e deve ser a versão "de verdade" que doc14 §13.4 pede).

## Review Focus

- **`Idempotency-Key` reenviada em `/pagar` não pode duplicar cobrança.** Reenviar a mesma chave (ex.: retry de rede do cliente) deve devolver a `Cobranca` já existente, nunca criar um segundo `Pagamento`/segunda cobrança no gateway fake. Teste na Task 6.
- **Duas pessoas pagando a última cota `PENDENTE` ao mesmo tempo — só uma deve conseguir.** Testa o `version` otimista na escrita de `cotas`/`jogos` sob concorrência real (duas corrotinas, mesmo jogo). Teste na Task 2 (camada de persistência) e revalidado na Task 6 (rota).
- **Dois `POST /jogos` concorrentes para o mesmo slot — só um deve criar o jogo.** Testa a constraint `EXCLUDE USING gist`/índice único do Postgres sob concorrência real, não só a checagem `slot.disponivelEm()` em memória (que sozinha tem uma janela de corrida entre o `SELECT` e o `INSERT`). Teste na Task 5.
- **Cancelamento fora da janela gratuita (RN-23) precisa de um erro HTTP estável, não 500.** Hoje nada captura `TransicaoInvalidaException` — cairia no catch-all genérico. Teste na Task 4 (o handler) e na Task 7 (o caso de uso real via rota).
- **Pagamento confirmando depois que o jogo já foi cancelado nesse meio-tempo precisa estornar automaticamente (RN-18), não falhar silenciosamente.** O gateway fake confirma de forma assíncrona (depois de alguns segundos); se o jogo mudar de estado antes disso, a confirmação tardia não pode travar a cota pendente para sempre nem lançar uma exceção não tratada — tem que disparar o estorno, igual ao `ReservationService.onWebhook` do cliente já faz. Teste na Task 6.

---

### Task 1: Persistência de arenas/quadras/slots (leitura) + seed

**Files:**
- Create: `server/src/main/resources/db/migration/V2__arenas_quadras_slots.sql`
- Create: `server/src/main/resources/db/migration/V3__seed_arena_exemplo.sql`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/ArenasTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/EsportesTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/QuadrasTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/QuadraEsportesTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/SlotsTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/ArenaRepository.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/ExposedArenaRepository.kt`
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt` (registrar `ArenaRepository`)
- Test: `server/src/test/kotlin/br/com/sportconnect/server/persistence/ExposedArenaRepositoryTest.kt`

**Interfaces:**
- Consumes: `PostgresTestContainer` (plano anterior, Task 4) — reusar, não subir outro container. `Arena`/`Quadra`/`Slot`/`Sport` já portados em `core/model`.
- Produces: `interface ArenaRepository { suspend fun arena(id: String): Arena?; suspend fun quadra(id: String): Quadra?; suspend fun slot(id: String): Slot?; suspend fun atualizarSlot(slotId: String, transform: (Slot) -> Slot): Slot? }` (assinatura espelha `ArenaRepository` do cliente, só sem os `Flow`/métodos de agenda/repasse que não são usados por este plano — comentar no arquivo por quê). `class ExposedArenaRepository(private val db: Database) : ArenaRepository`.

- [ ] **Step 1: Escrever o teste**

```kotlin
class ExposedArenaRepositoryTest {
    // companion object com config/dataSource/db + @AfterClass fechando o pool — mesmo padrão de
    // ExposedUsuarioRepositoryTest (Task 4 do plano anterior). @BeforeTest não precisa limpar
    // tabelas aqui: o seed da V3 é fixo e nenhum teste deste arquivo escreve em arenas/quadras/slots.

    @Test
    fun arena_semeada_e_encontrada_por_id() = runBlocking {
        val arena = repo.arena(ARENA_SEED_ID)
        assertNotNull(arena)
        assertEquals("ATIVA", arena.status.name) // só aparece em GET /arenas (fora de escopo) se ATIVA
    }

    @Test
    fun slot_semeado_esta_livre_e_disponivel() = runBlocking {
        val slot = repo.slot(SLOT_SEED_ID)
        assertNotNull(slot)
        assertEquals(SlotStatus.LIVRE, slot.status)
    }

    @Test
    fun atualizar_slot_persiste_e_devolve_o_novo_estado() = runBlocking {
        val atualizado = repo.atualizarSlot(SLOT_SEED_ID) { it.copy(status = SlotStatus.EM_CHECKOUT, jogoId = "jogo-teste") }
        assertEquals(SlotStatus.EM_CHECKOUT, atualizado?.status)
        assertEquals(SlotStatus.EM_CHECKOUT, repo.slot(SLOT_SEED_ID)?.status) // persistiu de verdade
        repo.atualizarSlot(SLOT_SEED_ID) { it.copy(status = SlotStatus.LIVRE, jogoId = null) } // devolve ao estado original p/ não vazar entre testes
    }
}
```

- [ ] **Step 2: Rodar para confirmar que falha**

Run: `./gradlew :server:test --tests "*ExposedArenaRepositoryTest*" 2>&1 | tail -60`
Expected: FAIL (classes não existem)

- [ ] **Step 3: Migração `V2__arenas_quadras_slots.sql`**

Schema exatamente como docs/16-modelo-dados.md §3 descreve, nesta ordem: `esportes` (tabela de referência, RN-05 — ver tabela de valores em [03 §8.1](../../03-product-design-prd.md#81-valores-e-rateio)), `arenas`, `quadras`, `quadra_esportes`, `slots` — incluindo os `CHECK`/índices que o doc16 §3 especifica (`duracao_hold_horas BETWEEN 1 AND 48`, `janela_cancelamento_horas BETWEEN 0 AND 72`, índice único `slots_jogo_ativo_unico`). `CREATE EXTENSION btree_gist;` já existe na V1 do plano anterior — não repetir.

- [ ] **Step 4: Migração `V3__seed_arena_exemplo.sql`**

Popula as 10 linhas de `esportes` (RN-05, valores exatos do [03 §8.1](../../03-product-design-prd.md#81-valores-e-rateio)) e **uma** arena `ATIVA` de exemplo com uma quadra que suporta `FUTEBOL_SOCIETY` e um punhado de slots `LIVRE` com `inicio` no futuro (ex.: `now() + interval '1 day'`, `+ '2 days'`, etc. — usar `CURRENT_TIMESTAMP` do Postgres, não um valor fixo, para os slots nunca ficarem no passado). IDs fixos e conhecidos (constantes `ARENA_SEED_ID`/`QUADRA_SEED_ID`/`SLOT_SEED_ID`, UUIDs literais) para os testes das Tasks 1 e 5 referenciarem sem precisar consultar o banco primeiro.

- [ ] **Step 5: Implementar as tabelas Exposed e `ExposedArenaRepository`**

Seguir exatamente o padrão de `UsuariosTable.kt`/`ExposedUsuarioRepository.kt` (Task 4 do plano anterior): `object ArenasTable : Table("arenas") { ... }` com só as colunas que `Arena`/`Quadra`/`Slot` (os data classes já portados) precisam para os campos que este plano lê/escreve — documentar no KDoc, como já foi feito em `UsuariosTable`, que colunas existem no banco mas não são mapeadas ainda.

- [ ] **Step 6: Rodar para confirmar que passa**

Run: `./gradlew :server:test --tests "*ExposedArenaRepositoryTest*" 2>&1 | tail -60`
Expected: PASS

- [ ] **Step 7: Registrar no Koin e commitar**

`ServerModule.kt`: `single<ArenaRepository> { ExposedArenaRepository(get()) }`.

```bash
git add server/src/main/resources/db/migration/V2__arenas_quadras_slots.sql server/src/main/resources/db/migration/V3__seed_arena_exemplo.sql server/src/main/kotlin/br/com/sportconnect/server/persistence server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt server/src/test/kotlin/br/com/sportconnect/server/persistence/ExposedArenaRepositoryTest.kt
git commit -m "feat(server): persistencia de arenas/quadras/slots com seed de exemplo"
```

---

### Task 2: Persistência de jogos/cotas/histórico + concorrência otimista

**Files:**
- Create: `server/src/main/resources/db/migration/V4__jogos_cotas_historico.sql`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/JogosTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/JogosHistoricoTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/CotasTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/GameRepository.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/ExposedGameRepository.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/VersaoDesatualizadaException.kt`
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt` (registrar `GameRepository`)
- Test: `server/src/test/kotlin/br/com/sportconnect/server/persistence/ExposedGameRepositoryTest.kt`

**Interfaces:**
- Consumes: `Jogo`/`Reserva`/`Cota`/`RegistroTransicao` (já portados). `ArenaRepository`/`SlotsTable` (Task 1) só para o teste montar um slot válido antes de criar um jogo contra ele.
- Produces: `class VersaoDesatualizadaException(val esperada: Long, val atual: Long) : IllegalStateException(...)`; `interface GameRepository { suspend fun novoId(prefixo: String): String; suspend fun game(id: String): Jogo?; suspend fun criar(jogo: Jogo); suspend fun salvar(jogo: Jogo) }` onde `criar` faz o primeiro `INSERT` (jogo novo, `version` começa em 0 — já é o default do `Reserva.version`) e `salvar` faz `UPDATE ... WHERE id = ? AND version = ?` usando o `jogo.reserva.version` **que veio no objeto antes de qualquer transição aplicada nele** (ou seja: quem chama `salvar` já aplicou a transição e incrementou `version` em memória — `salvar` escreve o novo valor condicionado ao valor anterior, e lança `VersaoDesatualizadaException` se zero linhas forem afetadas). `class ExposedGameRepository(private val db: Database) : GameRepository`.

- [ ] **Step 1: Escrever os testes (cobre Review Focus #2)**

```kotlin
class ExposedGameRepositoryTest {
    // companion object com pool compartilhado, igual às outras classes de persistência.

    @Test
    fun cria_e_busca_jogo_com_cotas() = runBlocking {
        val jogo = fixtureJogoRascunho() // helper local: Jogo em RASCUNHO, 2 cotas, slot = SLOT_SEED_ID (Task 1)
        repo.criar(jogo)
        val encontrado = repo.game(jogo.id)
        assertEquals(jogo.reserva.cotas.size, encontrado?.reserva?.cotas?.size)
        assertEquals(0L, encontrado?.reserva?.version)
    }

    @Test
    fun salvar_com_version_correto_incrementa_e_persiste() = runBlocking {
        val jogo = fixtureJogoRascunho(); repo.criar(jogo)
        val atualizado = jogo.copy(reserva = jogo.reserva.copy(
            cotas = jogo.reserva.cotas.map { it.copy(status = StatusCota.PAGA) },
            version = jogo.reserva.version + 1,
        ))
        repo.salvar(atualizado)
        assertEquals(StatusCota.PAGA, repo.game(jogo.id)?.reserva?.cotas?.first()?.status)
    }

    @Test
    fun salvar_com_version_desatualizado_lanca_excecao_e_nao_escreve() = runBlocking {
        val jogo = fixtureJogoRascunho(); repo.criar(jogo)
        val base = jogo.copy(reserva = jogo.reserva.copy(cotas = jogo.reserva.cotas.map { it.copy(status = StatusCota.PAGA) }, version = jogo.reserva.version + 1))
        repo.salvar(base) // agora o banco está em version=1
        val desatualizado = jogo.copy(reserva = jogo.reserva.copy(observacoes = null, version = jogo.reserva.version + 1)) // ainda baseado em version=0
        assertFailsWith<VersaoDesatualizadaException> { repo.salvar(desatualizado) }
    }

    @Test
    fun duas_escritas_concorrentes_com_mesmo_version_base_so_uma_vence() = runBlocking {
        val jogo = fixtureJogoRascunho(); repo.criar(jogo)
        val a = async { runCatching { repo.salvar(jogo.copy(reserva = jogo.reserva.copy(titulo_ou_campo_qualquer_1, version = 1))) } }
        val b = async { runCatching { repo.salvar(jogo.copy(reserva = jogo.reserva.copy(titulo_ou_campo_qualquer_2, version = 1))) } }
        val resultados = listOf(a.await(), b.await())
        assertEquals(1, resultados.count { it.isSuccess })
        assertEquals(1, resultados.count { it.isFailure })
    }
}
```

(O implementador escolhe o campo exato a mudar em cada ramo do teste de concorrência — qualquer mudança observável serve, o que importa é provar que só uma das duas escritas com `version=1` baseadas no mesmo `version=0` original é aceita.)

- [ ] **Step 2: Rodar para confirmar que falham**

Run: `./gradlew :server:test --tests "*ExposedGameRepositoryTest*" 2>&1 | tail -80`
Expected: FAIL

- [ ] **Step 3: Migração `V4__jogos_cotas_historico.sql`**

Schema exatamente como docs/16-modelo-dados.md §4 descreve para `jogos`, `jogos_historico` e `cotas` — **incluindo** a constraint `jogos_sem_sobreposicao` (`EXCLUDE USING gist`) e os índices únicos `jogos_slot_ativo_unico`/`jogos_codigo_convite_unico` (cobre Review Focus #3). Não criar a tabela `convites` (ruling nas Global Constraints).

- [ ] **Step 4: Implementar `JogosTable`/`JogosHistoricoTable`/`CotasTable`**

Mapeamento direto das colunas do doc16 §4. `cotas.jogo_id` como FK para `jogos.id`.

- [ ] **Step 5: Implementar `ExposedGameRepository`**

`criar(jogo)`: um `INSERT` em `jogos` + um `INSERT` por cota em `cotas`, tudo numa `transaction(db) { }`. `game(id)`: `SELECT` de `jogos` + `SELECT` de `cotas WHERE jogo_id = ?` + `SELECT` de `jogos_historico WHERE jogo_id = ? ORDER BY em`, remontando o `Jogo`/`Reserva`/lista de `Cota`/lista de `RegistroTransicao`. `salvar(jogo)`: dentro de uma `transaction(db)`, um `UPDATE jogos SET ..., version = ? WHERE id = ? AND version = ?` (o novo valor e o valor−1 como condição) — se `Table.update { }` do Exposed devolver `0` linhas afetadas, lança `VersaoDesatualizadaException`; se devolver `1`, continua e sincroniza `cotas` (delete+insert das cotas que mudaram é aceitável para este escopo — não precisa de diff fino) e insere as novas linhas de `jogos_historico` que o `jogo.reserva.historico` tiver além do que já estava salvo (comparar por tamanho da lista é suficiente, já que `historico` só cresce, nunca é editado/removido — RN-34, append-only).

- [ ] **Step 6: Rodar para confirmar que passam**

Run: `./gradlew :server:test --tests "*ExposedGameRepositoryTest*" 2>&1 | tail -80`
Expected: PASS — incluindo o teste de concorrência (pode rodar com `--rerun` 2-3x pra checar que não é só sorte).

- [ ] **Step 7: Registrar no Koin e commitar**

```bash
git add server/src/main/resources/db/migration/V4__jogos_cotas_historico.sql server/src/main/kotlin/br/com/sportconnect/server/persistence server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt server/src/test/kotlin/br/com/sportconnect/server/persistence/ExposedGameRepositoryTest.kt
git commit -m "feat(server): persistencia de jogos/cotas/historico com concorrencia otimista"
```

---

### Task 3: Gateway de pagamento fake (servidor) + persistência de pagamentos

**Files:**
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/config/AppConfig.kt` (novo campo `pagamentoAtrasoConfirmacaoMs: Long`, env var `PAGAMENTO_ATRASO_CONFIRMACAO_MS`, default `2000`)
- Create: `server/src/main/resources/db/migration/V5__pagamentos.sql`
- Create: `server/src/main/kotlin/br/com/sportconnect/core/domain/repository/PaymentGateway.kt` (cópia verbatim **só dos data classes** `Cobranca`/`SolicitacaoCobranca`/`WebhookPagamento` do arquivo homônimo em `composeApp` — **não** copiar a `interface PaymentGateway` do cliente, que é `Flow`-based e feita para um app reativo; o servidor define sua própria interface suspend-only no Step 4)
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/PagamentosTable.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/PagamentoRepository.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/persistence/ExposedPagamentoRepository.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/jogos/PaymentGateway.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/jogos/FakePaymentGateway.kt`
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt` (registrar `PagamentoRepository`/`PaymentGateway`)
- Test: `server/src/test/kotlin/br/com/sportconnect/server/persistence/ExposedPagamentoRepositoryTest.kt`
- Test: `server/src/test/kotlin/br/com/sportconnect/server/jogos/FakePaymentGatewayTest.kt`

**Interfaces:**
- Consumes: `Money`/`MetodoPagamento`/`StatusPagamento`/`Pagamento` (já portados).
- Produces: `interface PaymentGateway { suspend fun criarCobrancaPix(s: SolicitacaoCobranca): Cobranca; suspend fun criarCobrancaCartao(s: SolicitacaoCobranca): Cobranca; suspend fun pagamento(id: String): Pagamento?; suspend fun estornar(pagamentoId: String, valor: Money) }` em `br.com.sportconnect.server.jogos` (sem `Flow`/`observePagamento`/`informarChavePixReembolso`/`simularConfirmacao` — não usados neste escopo). `class FakePaymentGateway(private val pagamentos: PagamentoRepository, private val onConfirmado: suspend (WebhookPagamento) -> Unit, private val scope: CoroutineScope, private val clock: Clock, private val atrasoConfirmacao: Duration) : PaymentGateway` — `atrasoConfirmacao` **não tem default**: vem de `AppConfig.pagamentoAtrasoConfirmacaoMs` (novo campo, ver Files acima), para que os testes HTTP da Task 6 possam configurar um atraso curto (ex. `100`) em vez de esperar os 2000ms de produção — mesma técnica já usada para `databaseUrl`/`jwtSecret` nas tasks de auth do plano anterior (um `AppConfig` de teste, não um default de código). Ao criar uma cobrança, agenda `scope.launch { delay(atrasoConfirmacao); confirmarEChamarWebhook(id) }`, chamando `onConfirmado` (em vez de emitir num `Flow` que precisa de um assinante rodando desde o boot, como o cliente faz — aqui é uma chamada direta, mais simples para este escopo). `interface PagamentoRepository { suspend fun criar(pagamento: Pagamento); suspend fun porId(id: String): Pagamento?; suspend fun porIdempotencyKey(chave: String): Pagamento?; suspend fun atualizarStatus(id: String, status: StatusPagamento, confirmadoEm: Instant? = null, estornadoEm: Instant? = null) }`.

- [ ] **Step 1: Escrever os testes de `ExposedPagamentoRepository` (cobre Review Focus #1, a parte de persistência)**

```kotlin
class ExposedPagamentoRepositoryTest {
    @Test
    fun cria_e_busca_por_idempotency_key() = runBlocking {
        val pagamento = fixturePagamento(idempotencyKey = "chave-1")
        repo.criar(pagamento)
        assertEquals(pagamento.id, repo.porIdempotencyKey("chave-1")?.id)
    }

    @Test
    fun idempotency_key_duplicada_falha_na_escrita() = runBlocking {
        repo.criar(fixturePagamento(id = "pg-1", idempotencyKey = "chave-dup"))
        assertFails { repo.criar(fixturePagamento(id = "pg-2", idempotencyKey = "chave-dup")) } // viola o indice unico do doc16 §5
    }

    @Test
    fun atualizar_status_persiste() = runBlocking {
        val pagamento = fixturePagamento(); repo.criar(pagamento)
        repo.atualizarStatus(pagamento.id, StatusPagamento.CONFIRMADO, confirmadoEm = Clock.System.now())
        assertEquals(StatusPagamento.CONFIRMADO, repo.porId(pagamento.id)?.status)
    }
}
```

- [ ] **Step 2: Rodar para confirmar que falham**

Run: `./gradlew :server:test --tests "*ExposedPagamentoRepositoryTest*" 2>&1 | tail -60`
Expected: FAIL

- [ ] **Step 3: Migração `V5__pagamentos.sql`, `PagamentosTable`, `ExposedPagamentoRepository`**

Schema exatamente como docs/16-modelo-dados.md §5 descreve para `pagamentos`, incluindo o índice único `pagamentos_idempotency_key_unico`.

- [ ] **Step 4: Rodar para confirmar que passam**

Run: `./gradlew :server:test --tests "*ExposedPagamentoRepositoryTest*" 2>&1 | tail -60`
Expected: PASS

- [ ] **Step 5: Escrever o teste de `FakePaymentGateway`**

```kotlin
class FakePaymentGatewayTest {
    @Test
    fun cobranca_pix_confirma_sozinha_apos_o_atraso_e_chama_o_webhook() = runTest {
        var webhookRecebido: WebhookPagamento? = null
        val gateway = FakePaymentGateway(pagamentos = repo, onConfirmado = { webhookRecebido = it }, scope = backgroundScope, clock = TestClock(...), atrasoConfirmacao = 1.seconds)
        val cobranca = gateway.criarCobrancaPix(fixtureSolicitacao())
        assertNull(webhookRecebido) // ainda nao confirmou
        advanceTimeBy(1.seconds + 100.milliseconds); runCurrent()
        assertEquals(StatusPagamento.CONFIRMADO, webhookRecebido?.status)
        assertEquals(cobranca.pagamentoId, webhookRecebido?.pagamentoId)
    }

    @Test
    fun segunda_cobranca_pix_para_a_mesma_solicitacao_nao_e_testada_aqui() = Unit // idempotencia e responsabilidade da rota (Task 6), nao do gateway
}
```

- [ ] **Step 6: Adicionar `pagamentoAtrasoConfirmacaoMs` ao `AppConfig`**

Mesmo padrão dos campos já existentes em `AppConfig.kt` (Task 3 do plano anterior): `pagamentoAtrasoConfirmacaoMs: Long`, lido de `PAGAMENTO_ATRASO_CONFIRMACAO_MS` com default `2000`. É o que permite às `testApplication`s HTTP das Tasks 6-7 configurar um atraso curto em vez dos 2s de produção — o `FakePaymentGatewayTest` isolado deste Step não usa esse campo, continua passando a duração direto no construtor (`runTest`/`advanceTimeBy`, tempo virtual).

- [ ] **Step 7: Implementar `PaymentGateway`/`FakePaymentGateway` e registrar no Koin**

`criarCobrancaPix`/`criarCobrancaCartao` persistem um `Pagamento` com `status = AGUARDANDO_CONFIRMACAO` via `PagamentoRepository.criar` (gera `pixCopiaECola` com um valor fixo simples tipo `"PIX-COPIA-COLA-${id}"` — **não** precisa replicar o BR Code/CRC16 do `PixBrCode` do cliente, que é só cosmético para a UI mostrar; nenhuma rota deste escopo exibe isso para um humano). `ServerModule.kt`: `single<PaymentGateway> { FakePaymentGateway(pagamentos = get(), onConfirmado = { /* Task 6 substitui por um handler que chama GameService; aqui um no-op é suficiente até lá */ }, scope = ..., clock = ..., atrasoConfirmacao = config.pagamentoAtrasoConfirmacaoMs.milliseconds) }`.

- [ ] **Step 8: Rodar para confirmar que passa e commitar**

Run: `./gradlew :server:test --tests "*FakePaymentGatewayTest*" 2>&1 | tail -60`

```bash
git add server/src/main/kotlin/br/com/sportconnect/server/config/AppConfig.kt server/src/main/resources/db/migration/V5__pagamentos.sql server/src/main/kotlin/br/com/sportconnect/core/domain/repository/PaymentGateway.kt server/src/main/kotlin/br/com/sportconnect/server/persistence server/src/main/kotlin/br/com/sportconnect/server/jogos server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt server/src/test/kotlin/br/com/sportconnect/server/persistence/ExposedPagamentoRepositoryTest.kt server/src/test/kotlin/br/com/sportconnect/server/jogos/FakePaymentGatewayTest.kt
git commit -m "feat(server): gateway de pagamento fake com confirmacao assincrona e persistencia"
```

---

### Task 4: `GameService` — aplica a máquina de estados contra a persistência real

**Files:**
- Create: `server/src/main/kotlin/br/com/sportconnect/server/jogos/GameService.kt`
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/http/CatalogoErros.kt` (adicionar `"TRANSICAO_INVALIDA" -> HttpStatusCode.UnprocessableEntity`)
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/http/TratamentoDeErros.kt` (capturar `TransicaoInvalidaException` e `VersaoDesatualizadaException`)
- Modify: `../../15-contrato-api.md` (adicionar `TRANSICAO_INVALIDA` 422 à tabela do §12, e `CONFLITO_DE_VERSAO` 409 se ainda não estiver lá — conferir antes de duplicar)
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt` (registrar `GameService`)
- Test: `server/src/test/kotlin/br/com/sportconnect/server/jogos/GameServiceTest.kt`

**Interfaces:**
- Consumes: `GameRepository`/`ArenaRepository` (Tasks 1-2), `PaymentGateway` (Task 3, só para o efeito `Reembolsar`), `ReservationStateMachine` (já portada, plano anterior).
- Produces: `class GameService(private val games: GameRepository, private val arenas: ArenaRepository, private val gateway: PaymentGateway, private val stateMachine: ReservationStateMachine = ReservationStateMachine()) { suspend fun aplicar(jogoId: String, vararg eventos: EventoReserva): Result<Jogo> }`. Efeitos tratados: `SlotAlterado` (chama `arenas.atualizarSlot`) e `Reembolsar` (chama `gateway.estornar`, só se `pagamentoId != null`). Efeitos **ignorados de propósito** nesta rodada (documentar isso no KDoc da classe, citando por que): `Ativada`/`Confirmada`/`Expirada`/`Cancelada`/`PoliticaAplicada`/`CobrarCobertura`/`PropostaRerrateio` (seriam analytics/notificação — fora de escopo) e `VagaLiberada` (lista de espera — fora de escopo).

- [ ] **Step 1: Escrever os testes (cobre Review Focus #4)**

```kotlin
class GameServiceTest {
    @Test
    fun aplicar_evento_valido_salva_o_jogo_com_version_incrementado() = runBlocking {
        val jogo = criarJogoDeTeste(/* RASCUNHO, 1 cota do organizador PENDENTE */)
        val resultado = service.aplicar(jogo.id, EventoReserva.CotaPaga(jogo.reserva.cotas.first().id, Clock.System.now()))
        assertTrue(resultado.isSuccess)
        assertEquals(1L, games.game(jogo.id)?.reserva?.version)
    }

    @Test
    fun transicao_invalida_devolve_failure_com_TransicaoInvalidaException() = runBlocking {
        val jogo = criarJogoDeTeste(/* RASCUNHO */)
        val resultado = service.aplicar(jogo.id, EventoReserva.Concluir(Clock.System.now())) // Concluir so vale em EM_ANDAMENTO
        assertTrue(resultado.exceptionOrNull() is TransicaoInvalidaException)
    }

    @Test
    fun efeito_slot_alterado_atualiza_o_slot_de_verdade() = runBlocking {
        val jogo = criarJogoDeTeste(/* RASCUNHO, 1 vaga so, organizador paga e ja confirma */)
        service.aplicar(jogo.id, EventoReserva.CotaPaga(jogo.reserva.cotas.first().id, Clock.System.now()))
        assertEquals(SlotStatus.RESERVADO, arenas.slot(jogo.slotId)?.status)
    }
}
```

- [ ] **Step 2: Rodar para confirmar que falham**

Run: `./gradlew :server:test --tests "*GameServiceTest*" 2>&1 | tail -60`
Expected: FAIL

- [ ] **Step 3: Adicionar `TRANSICAO_INVALIDA` ao catálogo e ao handler de erros**

`CatalogoErros.kt`: nova entrada. `TratamentoDeErros.kt`: `exception<TransicaoInvalidaException> { call, cause -> ... }` usando `cause.message` como `mensagem` do envelope. Também `exception<VersaoDesatualizadaException> { call, cause -> ... }` → `409`, código `CONFLITO_DE_VERSAO` (já citado no doc15 §12 original como "novo no backend real" — conferir se precisa só de implementação ou também de ajuste de texto).

- [ ] **Step 4: Atualizar docs/15-contrato-api.md §12**

Adicionar a linha de `TRANSICAO_INVALIDA` (422) à tabela, com a nota "rejeição genérica da máquina de estados sem código mais específico — ver [14 §6](../../14-arquitetura-backend.md#6-máquina-de-estados-transições-não-salvar-o-objeto-inteiro)".

- [ ] **Step 5: Implementar `GameService`**

- [ ] **Step 6: Rodar para confirmar que passam e commitar**

```bash
git add server/src/main/kotlin/br/com/sportconnect/server/jogos/GameService.kt server/src/main/kotlin/br/com/sportconnect/server/http server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt server/src/test/kotlin/br/com/sportconnect/server/jogos/GameServiceTest.kt docs/15-contrato-api.md
git commit -m "feat(server): GameService liga a maquina de estados a persistencia real"
```

---

### Task 5: `POST /jogos`

**Files:**
- Create: `server/src/main/kotlin/br/com/sportconnect/server/jogos/CreateGameUseCase.kt`
- Create: `server/src/main/kotlin/br/com/sportconnect/server/routes/JogoRoutes.kt`
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/Application.kt` (registrar `jogoRoutes`)
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/http/CatalogoErros.kt` (entradas de `POST /jogos`: `SLOT_INEXISTENTE`, `SLOT_INDISPONIVEL`, `QUADRA_INEXISTENTE`, `ARENA_INEXISTENTE`, `ESPORTE_NAO_SUPORTADO`, `VAGAS_INVALIDAS`, `COTA_MINIMA`, `POLITICA_INVIAVEL` — status conforme doc15 §12)
- Test: `server/src/test/kotlin/br/com/sportconnect/server/routes/JogoRoutesTest.kt`

**Interfaces:**
- Consumes: `ArenaRepository`/`GameRepository` (Tasks 1-2), `SplitCostUseCase`/`HoldDeadlineCalculator` (já portados), `UsuarioRepository`/`jwtAuth` (plano anterior, para extrair o `usuarioId` do token).
- Produces: `data class NovoJogoRequest(val slotId: String, val esporte: String, val numeroVagas: Int? = null, val politica: String = "ORGANIZADOR_COBRE", val garantia: String = "PIX", val tetoComplementoPct: Int = 50, val visibilidade: String = "PRIVADO", val titulo: String? = null, val observacoes: String? = null)` (nomes de campo idênticos ao request do doc15 §5). `class CreateGameUseCase(...) { suspend operator fun invoke(usuarioId: String, usuarioNome: String, params: NovoJogoRequest): Result<Jogo> }`. `fun Route.jogoRoutes(usuarios: UsuarioRepository, arenas: ArenaRepository, games: GameRepository, criarJogo: CreateGameUseCase)` registrando `POST /jogos` dentro de `authenticate("jwt")`.

- [ ] **Step 1: Escrever os testes (cobre Review Focus #3)**

```kotlin
class JogoRoutesTest {
    @Test
    fun criar_jogo_com_slot_valido_devolve_201_com_codigo_convite() = testApplication { /* module(config), token de acesso real via fluxo OTP */
        val resposta = client.post("/jogos") { bearerAuth(token); contentType(Json); setBody("""{"slotId":"$SLOT_SEED_ID","esporte":"FUTEBOL_SOCIETY"}""") }
        assertEquals(HttpStatusCode.Created, resposta.status)
        assertTrue(Json.parseToJsonElement(resposta.bodyAsText()).jsonObject["codigoConvite"]!!.jsonPrimitive.content.isNotBlank())
    }

    @Test
    fun criar_jogo_com_slot_inexistente_devolve_404_slot_inexistente() = testApplication { /* ... */
        val resposta = client.post("/jogos") { bearerAuth(token); contentType(Json); setBody("""{"slotId":"nao-existe","esporte":"FUTEBOL_SOCIETY"}""") }
        assertEquals(HttpStatusCode.NotFound, resposta.status)
        assertTrue(resposta.bodyAsText().contains("SLOT_INEXISTENTE"))
    }

    @Test
    fun duas_criacoes_concorrentes_no_mesmo_slot_so_uma_ganha() = testApplication {
        val (r1, r2) = coroutineScope {
            val a = async { client.post("/jogos") { bearerAuth(token1); contentType(Json); setBody(corpoParaSlotX) } }
            val b = async { client.post("/jogos") { bearerAuth(token2); contentType(Json); setBody(corpoParaSlotX) } }
            a.await() to b.await()
        }
        val statuses = listOf(r1.status, r2.status)
        assertEquals(1, statuses.count { it == HttpStatusCode.Created })
        assertEquals(1, statuses.count { it != HttpStatusCode.Created }) // 409 ou SLOT_INDISPONIVEL, o que a constraint do banco disparar primeiro
    }
}
```

(Para o teste de concorrência, usar dois usuários/tokens distintos simplifica — criar o segundo usuário via um segundo fluxo OTP no `@BeforeTest`, igual ao padrão já usado em `AuthRoutesTest`.)

- [ ] **Step 2: Rodar para confirmar que falham**

Run: `./gradlew :server:test --tests "*JogoRoutesTest*" 2>&1 | tail -80`
Expected: FAIL

- [ ] **Step 3: Implementar `CreateGameUseCase`**

Porta a lógica de `CreateGameUseCase` do cliente (composeApp, mesmo arquivo citado no cabeçalho deste plano) quase literalmente: mesmas validações, mesmos códigos de erro, na mesma ordem (slot existe → disponível → quadra existe → arena existe → esporte suportado → vagas válidas → cota mínima → política viável). Única mudança real: `gerarCodigo()` usa **`java.security.SecureRandom`** em vez de `kotlin.random.Random`/`alfabeto.random()` do cliente (ver Global Constraints — o servidor é JVM puro, deve ser a versão "de verdade" que o doc14 §13.4 já pede), e a checagem de unicidade é via `catch` de violação de constraint única do Postgres em vez de um `SELECT` prévio (evita a janela de corrida entre checar e inserir).

- [ ] **Step 4: Implementar `jogoRoutes` e registrar em `Application.kt`**

`POST /jogos` dentro de `authenticate("jwt")`, extrai `usuarioId` do `JWTPrincipal` (mesmo padrão de `MeRoutes.kt`), busca o `Usuario` via `usuarios.buscarPorId` para pegar o nome, chama `criarJogo(...)`, mapeia `RegraNegocioException` → envelope (já genérico via `TratamentoDeErros`, só adicionar os códigos novos ao catálogo).

- [ ] **Step 5: Rodar para confirmar que passam e commitar**

```bash
git add server/src/main/kotlin/br/com/sportconnect/server/jogos/CreateGameUseCase.kt server/src/main/kotlin/br/com/sportconnect/server/routes/JogoRoutes.kt server/src/main/kotlin/br/com/sportconnect/server/Application.kt server/src/main/kotlin/br/com/sportconnect/server/http/CatalogoErros.kt server/src/test/kotlin/br/com/sportconnect/server/routes/JogoRoutesTest.kt
git commit -m "feat(server): POST /jogos cria reserva em RASCUNHO com slot travado"
```

---

### Task 6: `POST /jogos/{id}/pagar`

**Files:**
- Create: `server/src/main/kotlin/br/com/sportconnect/server/jogos/PayShareUseCase.kt`
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt` (troca o `onConfirmado` no-op do `FakePaymentGateway`, registrado na Task 3, por um handler real)
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/routes/JogoRoutes.kt` (adicionar a rota)
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/http/CatalogoErros.kt` (`JOGO_EM_RASCUNHO`, `JA_PAGOU`, `PRAZO_ENCERRADO`, `SEM_VAGAS`, `JOGO_FECHADO`, `JOGO_INEXISTENTE`)
- Test: `server/src/test/kotlin/br/com/sportconnect/server/routes/JogoRoutesPagarTest.kt`

**Interfaces:**
- Consumes: `GameService` (Task 4), `PaymentGateway`/`PagamentoRepository` (Task 3).
- Produces: `data class PagarRequest(val metodo: String = "PIX", val cotaId: String? = null)`; `class PayShareUseCase(private val games: GameRepository, private val gateway: PaymentGateway, private val pagamentos: PagamentoRepository) { suspend operator fun invoke(usuarioId: String, usuarioNome: String, jogoId: String, idempotencyKey: String, metodo: MetodoPagamento, cotaId: String?): Result<Cobranca> }` — **primeiro** checa `pagamentos.porIdempotencyKey(idempotencyKey)`; se já existir, devolve a `Cobranca` reconstruída dele sem travar nenhuma cota de novo (cobre Review Focus #1). `POST /jogos/{id}/pagar` exige o header `Idempotency-Key` (ausente → `VALIDATION_ERROR` 422, mesmo padrão já usado em `/auth/otp`).

- [ ] **Step 1: Escrever os testes (cobre Review Focus #1 e #5)**

Todos os testes abaixo usam `AppConfig.fromEnv(mapOf(..., "PAGAMENTO_ATRASO_CONFIRMACAO_MS" to "100"))` (via o mesmo padrão de `config` de teste que `AuthRoutesTest`/`MeRoutesTest` já usam) para o `FakePaymentGateway` confirmar em ~100ms em vez de 2s — depois de cada ação que depende da confirmação assíncrona, o teste faz `delay(300.milliseconds)` (3x a margem) antes de checar o estado final; não existe uma primitiva de "avançar tempo virtual" disponível aqui porque `testApplication` roda o cliente HTTP e o `FakePaymentGateway.scope.launch` em dispatchers reais, não um `TestScope` compartilhado (diferente do `FakePaymentGatewayTest` isolado do Step 1-7 acima, que roda em `runTest`/tempo virtual puro).

```kotlin
class JogoRoutesPagarTest {
    @Test
    fun pagar_cota_do_organizador_em_rascunho_confirma_apos_o_atraso_do_gateway_fake() = testApplication {
        val resposta = client.post("/jogos/$jogoId/pagar") { bearerAuth(token); header("Idempotency-Key", "chave-1"); contentType(Json); setBody("""{"metodo":"PIX"}""") }
        assertEquals(HttpStatusCode.Created, resposta.status)
        delay(300.milliseconds)
        assertEquals(StatusReserva.CONFIRMADO, gameRepository.game(jogoId)?.status) // le direto do GameRepository injetado no teste — nao existe GET /jogos/{id} nesta rodada (fora de escopo)
    }

    @Test
    fun reenviar_a_mesma_idempotency_key_devolve_a_mesma_cobranca_sem_duplicar() = testApplication {
        val r1 = client.post("/jogos/$jogoId/pagar") { bearerAuth(token); header("Idempotency-Key", "chave-2"); contentType(Json); setBody(corpo) }
        val r2 = client.post("/jogos/$jogoId/pagar") { bearerAuth(token); header("Idempotency-Key", "chave-2"); contentType(Json); setBody(corpo) }
        assertEquals(pagamentoIdDe(r1), pagamentoIdDe(r2))
    }

    @Test
    fun sem_idempotency_key_devolve_422_validation_error() = testApplication {
        val resposta = client.post("/jogos/$jogoId/pagar") { bearerAuth(token); contentType(Json); setBody(corpo) }
        assertEquals(HttpStatusCode.UnprocessableEntity, resposta.status)
    }

    @Test
    fun duas_pessoas_pagando_a_ultima_cota_pendente_ao_mesmo_tempo_so_uma_ganha(/* Review Focus #2, via HTTP real */) = testApplication {
        /* jogo com exatamente 1 cota PENDENTE restante (as outras ja PAGA); dois usuarios/tokens distintos */
        val (r1, r2) = coroutineScope {
            val a = async { client.post("/jogos/$jogoId/pagar") { bearerAuth(token1); header("Idempotency-Key", "chave-a"); contentType(Json); setBody(corpo) } }
            val b = async { client.post("/jogos/$jogoId/pagar") { bearerAuth(token2); header("Idempotency-Key", "chave-b"); contentType(Json); setBody(corpo) } }
            a.await() to b.await()
        }
        val statuses = listOf(r1.status, r2.status)
        assertEquals(1, statuses.count { it == HttpStatusCode.Created })
        assertEquals(1, statuses.count { it != HttpStatusCode.Created }) // SEM_VAGAS ou CONFLITO_DE_VERSAO, dependendo de qual checagem pegar a corrida primeiro
    }

    @Test
    fun pagamento_que_confirma_apos_o_jogo_ser_cancelado_estorna_em_vez_de_travar(/* RN-18 */) = testApplication {
        /* paga, cancela o jogo imediatamente (antes dos 100ms do gateway fake vencerem) */
        client.post("/jogos/$jogoId/cancelar") { bearerAuth(token); contentType(Json); setBody("{}") }
        delay(300.milliseconds)
        assertEquals(StatusPagamento.ESTORNADO.name, buscarStatusDoPagamento(pagamentoId)) // via PagamentoRepository injetado no teste, nao existe rota GET /pagamentos nesta rodada
    }
}
```

- [ ] **Step 2: Rodar para confirmar que falham**

Run: `./gradlew :server:test --tests "*JogoRoutesPagarTest*" 2>&1 | tail -80`
Expected: FAIL

- [ ] **Step 3: Implementar `PayShareUseCase`**

Porta a lógica de `PayShareUseCase` do cliente quase literalmente: seleção de cota por estado (RASCUNHO → organizador; `COLETANDO_COTAS` → primeira livre; `JANELA_RESOLUCAO` → complemento do usuário), trava a cota (`checkoutAte`), chama `gateway.criarCobrancaPix`/`criarCobrancaCartao`. Substitui o `onConfirmado` no-op que a Task 3 registrou no Koin (`ServerModule.kt`) por um handler de verdade que decide os eventos exatamente como `ReservationService.onWebhook` do cliente: se `jogo.status == RASCUNHO` → `[CotaPaga, Ativar]`; senão → `[CotaPaga]`; e se `GameService.aplicar(...)` falhar (cota não está mais `PENDENTE` — jogo cancelado nesse meio-tempo) → chama `gateway.estornar(pagamentoId, valor)` em vez de propagar o erro (RN-18, cobre Review Focus #5).

- [ ] **Step 4: Adicionar a rota em `JogoRoutes.kt`**

- [ ] **Step 5: Rodar para confirmar que passam e commitar**

```bash
git add server/src/main/kotlin/br/com/sportconnect/server/di/ServerModule.kt server/src/main/kotlin/br/com/sportconnect/server/jogos/PayShareUseCase.kt server/src/main/kotlin/br/com/sportconnect/server/routes/JogoRoutes.kt server/src/main/kotlin/br/com/sportconnect/server/http/CatalogoErros.kt server/src/test/kotlin/br/com/sportconnect/server/routes/JogoRoutesPagarTest.kt
git commit -m "feat(server): POST /jogos/id/pagar com idempotencia e confirmacao assincrona"
```

---

### Task 7: `POST /jogos/{id}/cancelar`

**Files:**
- Create: `server/src/main/kotlin/br/com/sportconnect/server/jogos/CancelGameUseCase.kt`
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/routes/JogoRoutes.kt` (adicionar a rota)
- Modify: `server/src/main/kotlin/br/com/sportconnect/server/http/CatalogoErros.kt` (`SEM_PERMISSAO` 403)
- Test: `server/src/test/kotlin/br/com/sportconnect/server/routes/JogoRoutesCancelarTest.kt`

**Interfaces:**
- Consumes: `GameService` (Task 4).
- Produces: `data class CancelarRequest(val motivo: String? = null)`; `class CancelGameUseCase(private val games: GameRepository, private val service: GameService) { suspend operator fun invoke(usuarioId: String, jogoId: String, motivo: String?): Result<Jogo> }` — resolve `Ator.ORGANIZADOR` se `usuarioId == jogo.organizadorId`, senão falha com `SEM_PERMISSAO` (403). **Nota explícita (limitação conhecida, documentar no KDoc):** o caminho `Ator.ARENA` existe no código (igual ao cliente) mas não é exercitável com dados reais nesta rodada — `ExposedUsuarioRepository` (plano anterior) ainda preenche `Usuario.papeis`/`arenaId` com os defaults do data class (`{ATLETA}`/`null`), não lê essas colunas do banco; conectar isso é fora de escopo aqui.

- [ ] **Step 1: Escrever os testes (cobre Review Focus #4)**

```kotlin
class JogoRoutesCancelarTest {
    @Test
    fun organizador_cancela_jogo_em_aguardando_pagamentos() = testApplication {
        val resposta = client.post("/jogos/$jogoId/cancelar") { bearerAuth(tokenOrganizador); contentType(Json); setBody("""{"motivo":"Chuva"}""") }
        assertEquals(HttpStatusCode.OK, resposta.status)
        assertEquals("CANCELADO", jsonStatus(resposta))
    }

    @Test
    fun quem_nao_e_organizador_nao_pode_cancelar() = testApplication {
        val resposta = client.post("/jogos/$jogoId/cancelar") { bearerAuth(tokenOutraPessoa); contentType(Json); setBody("{}") }
        assertEquals(HttpStatusCode.Forbidden, resposta.status)
        assertTrue(resposta.bodyAsText().contains("SEM_PERMISSAO"))
    }

    @Test
    fun cancelar_confirmado_fora_da_janela_gratuita_devolve_transicao_invalida_422() = testApplication {
        /* jogo CONFIRMADO com inicio daqui a menos que janelaCancelamentoHoras */
        val resposta = client.post("/jogos/$jogoId/cancelar") { bearerAuth(tokenOrganizador); contentType(Json); setBody("{}") }
        assertEquals(HttpStatusCode.UnprocessableEntity, resposta.status)
        assertTrue(resposta.bodyAsText().contains("TRANSICAO_INVALIDA"))
    }
}
```

- [ ] **Step 2: Rodar para confirmar que falham**

Run: `./gradlew :server:test --tests "*JogoRoutesCancelarTest*" 2>&1 | tail -80`
Expected: FAIL

- [ ] **Step 3: Implementar `CancelGameUseCase` e a rota**

Porta `CancelGameUseCase` do cliente: resolve o `Ator`, busca `janelaCancelamentoHoras` (como este plano não tem endpoint de administração da arena, usar o default `24` já que `ArenaRepository.arena(id)` existe desde a Task 1 — ler `arena.janelaCancelamentoHoras` de lá, não hardcode), chama `service.aplicar(jogoId, EventoReserva.CancelarPor(...))`.

- [ ] **Step 4: Rodar para confirmar que passam e commitar**

```bash
git add server/src/main/kotlin/br/com/sportconnect/server/jogos/CancelGameUseCase.kt server/src/main/kotlin/br/com/sportconnect/server/routes/JogoRoutes.kt server/src/main/kotlin/br/com/sportconnect/server/http/CatalogoErros.kt server/src/test/kotlin/br/com/sportconnect/server/routes/JogoRoutesCancelarTest.kt
git commit -m "feat(server): POST /jogos/id/cancelar com reembolso automatico das cotas pagas"
```

---

*Plano gerado a partir de [14](../../14-arquitetura-backend.md), [15](../../15-contrato-api.md), [16](../../16-modelo-dados.md), e do plano já executado [2026-11-18-esqueleto-backend-ktor.md](2026-11-18-esqueleto-backend-ktor.md). Fora de escopo, explicitamente deixado para planos futuros: jobs agendados reais (expiração automática de prazo — hoje só RN-18/pagamento tardio é tratado, não a varredura periódica do doc14 §9), WebSocket/tempo real, administração de arena (doc15 §4), as rotas de leitura pública de arenas/quadras/slots (doc15 §3 — este plano só constrói a persistência necessária para `POST /jogos` ler contra ela, não os endpoints `GET /arenas`/`GET /arenas/{id}`/`GET .../slots` em si), lista de espera/avaliação/substituição de vaga (doc15 §6-7), `GET`s de leitura de jogos (`/jogos/{id}`, `/jogos/meus`, `/jogos/abertos`, `/jogos/convite/{codigo}`), tabela `convites`, repasses (doc16 §5 `repasses` — só são gerados no evento `Concluir`, que é disparado pelo job agendado também fora de escopo), integração real com o Asaas, e conectar o `:composeApp` real neste backend.*
