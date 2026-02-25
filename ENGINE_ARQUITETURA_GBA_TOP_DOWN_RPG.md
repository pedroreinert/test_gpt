# GBA Top-Down RPG Engine — Plano de Arquitetura e Desacoplamento

## 0) Contexto e premissas

Este documento define como converter a base de decompilação de **Pokémon FireRed** em uma engine 2D genérica para GBA, removendo dependências de IP, termos e sistemas específicos de Pokémon.

**Escopo de reaproveitamento (manter):**
- Sistema de mapas.
- Tilesets e pipeline de renderização de mapa.
- Engine de movimentação top-down.
- Sistema de colisão.
- Sistema de eventos/script.
- Loop principal do jogo.
- Sistema de NPCs.

**Escopo de remoção (não manter):**
- Sistema de Pokémon e derivados (espécies, moves, tipos, habilidades etc.).
- Pokédex.
- Sistema de batalha original de Pokémon.
- Qualquer asset/referência Nintendo/Game Freak.

---

## 1) Análise arquitetural da base atual (visão macro)

Mesmo sem depender dos nomes exatos de arquivos, o FireRed decompilado costuma estar organizado em camadas semelhantes às abaixo:

1. **Core GBA / runtime**
   - Inicialização de hardware (VRAM, OAM, BG, DMA, IRQ, timers).
   - Loop de frame + VBlank callbacks.
   - Gerência de tarefas (task scheduler) e callbacks de estado.

2. **Field Engine (mundo)**
   - Carregamento de mapa, blocos, metatiles, tilesets, comportamento de tile.
   - Objetos de mapa (player/NPC), rotas de movimento, colisão.
   - Warps, gatilhos, scripts de mapa e objetos.

3. **Scripting/Evento**
   - VM de script bytecode.
   - Comandos de diálogo, flags, variáveis, controle de fluxo, chamadas de sistema.
   - Ponte entre script e sistemas de campo.

4. **UI/Scenes**
   - Menus, caixas de texto, transições, telas específicas.

5. **Sistema RPG específico (Pokémon)**
   - Estruturas de monstro, progressão, status, party, box.
   - Batalha (turnos, cálculo de dano, status ailments, IA).
   - Dados de tipos, espécies, moves, habilidades, itens específicos.

### Conclusão técnica

A parte reaproveitável para uma engine genérica está fortemente em **Core + Field + Script + partes de UI base**. O domínio Pokémon deve ser isolado e substituído por módulos genéricos orientados a entidade/componente de gameplay.

---

## 2) Módulos que devem ser removidos ou desacoplados

## 2.1 Remover integralmente

- Dados de espécies, Pokédex e tabelas relacionadas.
- Sistema de party/box focado em criaturas capturáveis.
- Sistema de tipos elementais original e tabelas de efetividade.
- Moves e efeitos codificados para regras Pokémon.
- Batalha original (comandos, animações, estados e regras específicas).
- Itens exclusivos do universo Pokémon.
- Menus/telas acoplados ao domínio Pokémon (dex, summary, bag específica etc.).

## 2.2 Desacoplar para reaproveitar

- **Player object**: transformar de “treinador + party” para “Actor jogável”.
- **Map object templates**: tornar scripts independentes de IDs Pokémon.
- **Script commands**: remover comandos monolíticos de Pokémon e criar API de comandos genéricos.
- **Save block**: separar progresso global (flags, inventário genérico, quests) do estado de combate.
- **Text/UI**: abstrair caixas de diálogo para módulo de UI independente de conteúdo.

## 2.3 Dependências críticas a quebrar

- Referências cruzadas entre Field e Battle específicas de Pokémon.
- Dependência de dados estáticos Pokémon em inicialização global.
- Comandos de script que invocam telas Pokémon diretamente.

---

## 3) Nova arquitetura modular proposta

Modelo recomendado: **núcleo de engine + plugins de gameplay**.

## 3.1 Camadas

1. **Platform Layer (GBA HAL)**
   - `video`, `audio`, `input`, `irq`, `dma`, `memory`.

2. **Engine Core**
   - Game loop.
   - Scheduler (tasks).
   - Scene manager.
   - Asset/resource manager.

3. **World Module**
   - Mapas, tilesets, colisão.
   - Entidades de mundo (player, NPC, trigger, objeto interativo).
   - Sistema de movimentação e path/patrol simples.

4. **Script Module**
   - VM de comandos genéricos.
   - Binding para world/ui/combat/quest.

5. **Gameplay Modules (plugáveis)**
   - Combat (turn-based genérico).
   - Inventory.
   - Quest.
   - Dialogue.

6. **Data Layer**
   - Tabelas declarativas (C arrays/binários) de NPCs, classes, itens, skills.
   - Serialização de save.

## 3.2 Princípios de projeto

- **Sem domínio hardcoded** no core.
- **Interfaces C explícitas** (`struct + function pointers`) para módulos plugáveis.
- **Eventos internos** (event bus simples) para reduzir acoplamento.
- **Dados dirigem comportamento** sempre que possível (scripting + tabelas).

---

## 4) Estrutura de pastas sugerida

```txt
engine/
  platform/
    gba/
      video.c
      audio.c
      input.c
      irq.c
      dma.c
  core/
    game_loop.c
    scheduler.c
    scene_manager.c
    resources.c
    save_system.c
  world/
    map/
      map_loader.c
      tileset.c
      collision.c
      warp.c
    entity/
      entity.c
      entity_player.c
      entity_npc.c
      movement.c
    interaction/
      trigger.c
      interact.c
  script/
    vm.c
    vm_commands_core.c
    vm_commands_world.c
    vm_commands_ui.c
    vm_commands_gameplay.c
  gameplay/
    combat/
      combat_system.c
      combat_rules_default.c
    inventory/
      inventory.c
    quest/
      quest.c
    dialogue/
      dialogue.c
  ui/
    text_box.c
    menu.c
    hud.c
  data/
    maps/
    entities/
    npcs/
    items/
    skills/
    localization/
  tools/
    data_packer/
    script_compiler/
```

---

## 5) Exemplos práticos de transformação

## 5.1 `struct Pokemon` -> `struct Entity` genérica

### Antes (conceitual)
- Estrutura orientada a criatura colecionável com campos de espécie/tipo/move/exp de Pokémon.

### Depois (genérico)
- Estrutura orientada a entidade de gameplay reutilizável no mundo e combate.

```c
typedef enum {
    ENTITY_KIND_PLAYER,
    ENTITY_KIND_NPC,
    ENTITY_KIND_ENEMY,
    ENTITY_KIND_OBJECT
} EntityKind;

typedef struct {
    int16_t x;
    int16_t y;
    uint8_t mapId;
} Transform2D;

typedef struct {
    uint16_t hp;
    uint16_t hpMax;
    uint16_t atk;
    uint16_t def;
    uint16_t spd;
} CombatStats;

typedef struct Entity {
    uint16_t id;
    EntityKind kind;
    Transform2D transform;
    CombatStats stats;
    uint16_t flags;      // bits: solid, interactable, hostile...
    uint16_t scriptId;   // script de interação/comportamento
    uint16_t spriteId;   // referência de render
    void *userData;      // extensão específica por módulo
} Entity;
```

## 5.2 Sistema de combate modular

Use uma interface de regras para permitir múltiplos estilos sem alterar o core:

```c
typedef struct Combatant Combatant;

typedef struct {
    void (*beginBattle)(Combatant *a, Combatant *b);
    void (*computeTurnOrder)(Combatant *a, Combatant *b, Combatant **first, Combatant **second);
    uint16_t (*computeDamage)(const Combatant *attacker, const Combatant *defender, uint16_t power);
    void (*endBattle)(Combatant *winner, Combatant *loser);
} CombatRules;

typedef struct {
    const CombatRules *rules;
    uint8_t active;
} CombatSystem;
```

## 5.3 Sistema de eventos genérico

Comandos de script devem agir como API de alto nível, sem semântica Pokémon:

- `CMD_SHOW_TEXT(textId)`
- `CMD_MOVE_ENTITY(entityId, routeId)`
- `CMD_WAIT_MOVEMENT(entityId)`
- `CMD_IF_FLAG(flagId, jumpLabel)`
- `CMD_START_COMBAT(encounterId)`
- `CMD_GIVE_ITEM(itemId, amount)`

A VM interpreta e delega para módulos (`world`, `ui`, `gameplay`).

---

## 6) Exemplos reais de código C (genéricos)

## 6.1 Criar entidade jogável

```c
#include <stdint.h>
#include <string.h>

typedef enum {
    ENTITY_KIND_PLAYER,
    ENTITY_KIND_NPC,
    ENTITY_KIND_ENEMY,
    ENTITY_KIND_OBJECT
} EntityKind;

typedef struct {
    int16_t x, y;
    uint8_t mapId;
} Transform2D;

typedef struct {
    uint16_t hp, hpMax;
    uint16_t atk, def, spd;
} CombatStats;

typedef struct {
    uint16_t id;
    EntityKind kind;
    Transform2D transform;
    CombatStats stats;
    uint16_t flags;
    uint16_t scriptId;
    uint16_t spriteId;
    void *userData;
} Entity;

#define ENTITY_FLAG_SOLID        (1 << 0)
#define ENTITY_FLAG_INTERACTABLE (1 << 1)

Entity Entity_CreatePlayer(uint16_t id, uint8_t mapId, int16_t x, int16_t y) {
    Entity e;
    memset(&e, 0, sizeof(e));

    e.id = id;
    e.kind = ENTITY_KIND_PLAYER;
    e.transform.mapId = mapId;
    e.transform.x = x;
    e.transform.y = y;

    e.stats.hpMax = 100;
    e.stats.hp = 100;
    e.stats.atk = 12;
    e.stats.def = 8;
    e.stats.spd = 10;

    e.flags = ENTITY_FLAG_SOLID;
    e.spriteId = 1; // sprite do herói no atlas
    return e;
}
```

## 6.2 Criar NPC com interação

```c
#include <stdbool.h>
#include <stdint.h>

typedef struct {
    uint16_t entityId;
    uint16_t talkScriptId;
    uint8_t facing;
} NpcComponent;

bool Npc_CanInteract(uint16_t playerX, uint16_t playerY, uint16_t npcX, uint16_t npcY) {
    int16_t dx = (int16_t)playerX - (int16_t)npcX;
    int16_t dy = (int16_t)playerY - (int16_t)npcY;
    return (dx == 0 && (dy == 1 || dy == -1)) || (dy == 0 && (dx == 1 || dx == -1));
}

void Npc_Interact(const NpcComponent *npc) {
    // Encaminha para VM de scripts.
    // ScriptVM_Run(npc->talkScriptId);
}
```

## 6.3 Sistema simples de batalha por turno (genérico)

```c
#include <stdint.h>

typedef struct {
    const char *name;
    uint16_t hp;
    uint16_t atk;
    uint16_t def;
    uint16_t spd;
} Combatant;

static uint16_t Combat_ComputeDamage(const Combatant *attacker, const Combatant *defender, uint16_t power) {
    uint16_t raw = (uint16_t)(attacker->atk + power);
    uint16_t reduced = (raw > defender->def) ? (raw - defender->def) : 1;
    return reduced;
}

static Combatant *Combat_First(Combatant *a, Combatant *b) {
    return (a->spd >= b->spd) ? a : b;
}

void Combat_ExecuteTurn(Combatant *a, Combatant *b, uint16_t actionPowerA, uint16_t actionPowerB) {
    Combatant *first = Combat_First(a, b);
    Combatant *second = (first == a) ? b : a;

    uint16_t dmg1 = (first == a)
        ? Combat_ComputeDamage(a, b, actionPowerA)
        : Combat_ComputeDamage(b, a, actionPowerB);

    if (second->hp > dmg1) second->hp -= dmg1;
    else second->hp = 0;

    if (second->hp == 0) return; // batalha termina

    uint16_t dmg2 = (second == a)
        ? Combat_ComputeDamage(a, b, actionPowerA)
        : Combat_ComputeDamage(b, a, actionPowerB);

    if (first->hp > dmg2) first->hp -= dmg2;
    else first->hp = 0;
}
```

---

## 7) Roadmap de evolução da engine

## Fase 1 — Higienização legal e técnica (1-2 semanas)
- Renomear símbolos públicos e namespaces.
- Isolar/remover assets proprietários.
- Compilar build mínima com mapa + player + colisão.

## Fase 2 — Core mínimo jogável (2-4 semanas)
- Congelar API de `core`, `world`, `script`.
- Implementar entidade genérica + NPC + interação básica.
- Migrar comandos essenciais da VM para nomes neutros.

## Fase 3 — Gameplay modular (3-6 semanas)
- Inserir `gameplay/combat` como módulo plugável.
- Criar inventário e quest logs genéricos.
- Definir formato de dados externo para conteúdo do jogo.

## Fase 4 — Ferramentas e pipeline (2-4 semanas)
- Empacotador de dados (maps/entities/scripts).
- Compilador de script com validação estática.
- Testes de regressão de mapa/eventos.

## Fase 5 — Produto de engine (contínuo)
- Documentação de API pública.
- Exemplos de jogo demo.
- Versão semântica e changelog.

### Critérios de pronto por fase
- Build reproduzível.
- Sem dependência de domínio Pokémon no core.
- Smoke tests para load de mapa, movimento, colisão, script e combate plugável.

---

## 8) Estratégia de migração recomendada

1. **Strangler Pattern**: manter executável funcionando enquanto substitui módulos internamente.
2. Criar wrappers: API antiga chama nova API até remoção total.
3. Remover domínio Pokémon por fatias verticais (dados + código + UI por feature).
4. Validar cada fatia com teste de regressão funcional em hardware/simulador GBA.

Esse caminho minimiza risco de regressão e evita “big bang rewrite”.
