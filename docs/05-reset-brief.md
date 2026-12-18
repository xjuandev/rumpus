> Brief del dueño, recibido el 18 dic 2026, tal como llegó. Imagen de referencia adjunta:
> [05-reset-concept.webp](05-reset-concept.webp). El plan por fases está en
> [06-reset-plan.md](06-reset-plan.md).

# RUMPUS — COMPLETE PRODUCT RESET & DEVELOPMENT MASTER BRIEF
## Agentic Fleet Instructions | Principal Game Designer, Board Systems Engineer & Creative Director

**Product:** Rumpus — The Game That Rewrites Itself  
**Track:** Burn The Chat — Wildcard  
**Rendering:** PixiJS 2D  
**Dynamic UI:** OpenUI  
**AI Game Master:** Google Gemini  
**Persistence:** SQLite  
**Initial Mode:** Solo — 1 human player + 3 AI bots  
**Design Direction:** Hand-painted 2D storybook adventure board game

---

# 0. CRITICAL INSTRUCTION: RESET THE PRODUCT DIRECTION

This is a deliberate product and design reset.

All previous visual directions, game-board concepts, design briefs and implementation instructions that conflict with this document are obsolete.

Treat this document as the new source of truth for Rumpus.

The current implementation is not the design baseline to extend. It is legacy work that must be evaluated and replaced where necessary.

## 0.1 What must be abandoned

Do not continue the previous implementation based on:

- PixiJS 3D.
- `@pixi/3d`.
- Three-dimensional terrain.
- Three-dimensional characters.
- The 5 × 4 snake-shaped board.
- Hexagonal or square platforms.
- A board made of floating primitive shapes.
- Large colored ribbons representing connections.
- Fixed Trap, Treasure or Mystery spaces.
- Traditional Snakes & Ladders mechanics.
- Forced ladder or snake movement.
- Duplicate representations of the complete board.
- The previous dashboard-oriented game layout.
- Static interactions presented as dynamic OpenUI.
- Generic AI-generated cards without contextual gameplay.

Do not attempt to preserve these concepts just because they have already been implemented.

## 0.2 What should be preserved

Before making changes:

1. Create a recoverable Git checkpoint or branch.
2. Inspect the repository.
3. Identify working infrastructure.
4. Identify existing server-side validation.
5. Identify useful Gemini integrations.
6. Identify usable OpenUI integrations.
7. Identify reusable persistence and database utilities.
8. Identify localization and accessibility infrastructure.
9. Identify the existing Solo mode and bot systems.
10. Document which modules will be replaced and which can be retained.

Preserve useful infrastructure when compatible.

Do not delete files blindly.

Do not perform a total repository rewrite without an explicit technical reason.

However, do not let legacy UI components or outdated game mechanics constrain the new product.

## 0.3 New product authority

This document supersedes previous game design instructions where they conflict with the new concept.

The central idea is:

**Rumpus is a team-based adventure board game where players travel through an interconnected illustrated world. Every landing creates an adaptive encounter, hidden connections can be discovered, and the world evolves according to the match. OpenUI creates the interactive experience required by each situation.**

The product should feel like a real 2D video game, not a dashboard, not an AI chatbot and not a collection of generated cards.

---

# 1. PRODUCT VISION

## 1.1 Product definition

Rumpus is an adaptive adventure board game for four adventurers divided into two teams of two.

Players travel through a connected map containing multiple paths, junctions, hidden passages and changing environments.

Every time an adventurer lands on a position, the game can introduce an unexpected event.

That event may be:

- A trap.
- A reward.
- A team challenge.
- An opportunity.
- A secret connection.
- A mysterious encounter.
- A world event.

These events are not permanently assigned to individual board positions.

The same position can produce different experiences in different matches.

The AI Game Master adapts events, environmental conditions, hidden connections and world transformations to the real context of the game.

OpenUI generates the interface needed to interact with each event.

The player's decisions influence what happens next.

## 1.2 Product positioning

Rumpus is NOT:

- A conventional Snakes & Ladders game.
- A card-collection game.
- A fixed maze.
- A generic procedural dungeon.
- A chatbot with a board.
- A static board game with randomized descriptions.

Rumpus combines:

1. Strategic movement through an interconnected board.
2. Adaptive events.
3. Team cooperation and competition.
4. Hidden routes.
5. Dynamic environments.
6. Contextual generative gameplay interfaces.

## 1.3 Main product statement

**"Every step is a new situation. Every decision changes the adventure. The board never plays the same game twice."**

---

# 2. TECHNOLOGY STACK

The technical direction is explicitly 2D.

Do not use PixiJS 3D.

Do not introduce Phaser.

Do not introduce Three.js or Babylon.js for this implementation.

## 2.1 PixiJS 2D — World Rendering

Use PixiJS as the rendering engine for the illustrated game map.

PixiJS is responsible for:

- Background illustrations.
- The map.
- Paths.
- Node markers.
- Colored player pawns.
- Selection indicators.
- Route highlights.
- Environmental objects.
- Event illustrations.
- Card reveal effects where appropriate.
- Sprite animation.
- Particle effects.
- World transitions.
- Visual feedback.

Use PixiJS 2D with the compatible version already in the project or a deliberate upgrade after compatibility assessment.

Build a clean rendering architecture.

Suggested modules:

- `GameScene`
- `BoardRenderer`
- `MapLayer`
- `PathLayer`
- `NodeLayer`
- `PawnLayer`
- `EventEffectsLayer`
- `WorldTransitionController`
- `AnimationController`
- `InteractionController`
- `BoardPresentationAdapter`

The renderer receives authoritative game state and converts it into visual representations.

The renderer must not determine legal moves or modify game rules.

## 2.2 OpenUI — Dynamic Gameplay Interfaces

OpenUI is the most important product differentiator.

Its responsibilities:

- Event cards.
- Decision panels.
- Route comparisons.
- Hidden passage discovery interactions.
- Team decisions.
- Ability interactions.
- Mystery challenges.
- World Shift presentations.
- Contextual gameplay explanations.

OpenUI must generate or compose genuinely contextual, functional interfaces.

Do not simply hardcode five static cards and change their text.

Do not create a universal interface for every interaction.

Different events need different interaction structures.

Inspect the actual OpenUI integration, its supported schema and runtime before implementation.

Use actual supported OpenUI capabilities.

Do not invent SDK features or pretend that a static React component is a generated OpenUI interface.

## 2.3 Google Gemini — AI Game Master

Gemini is the creative Game Master.

It receives a controlled representation of the actual match state.

It proposes:

- Adaptive encounter content.
- Event variations.
- Contextual narratives.
- World changes.
- Hidden passage proposals.
- Temporary node modifiers.
- New world conditions.
- Dynamic contextual interface intents.

Gemini must work within approved gameplay catalogs and schemas.

It does not control authoritative gameplay.

## 2.4 Game Engine — Source of Truth

The deterministic Game Engine remains the authority over:

- Player positions.
- Teams.
- Dice.
- Movement.
- Legal routes.
- Event effects.
- Ability usage.
- Bond Tokens.
- Hidden connections.
- Board transformations.
- Victory.
- Event history.
- Fairness validation.

No model can directly change the authoritative game state.

## 2.5 SQLite — Persistence

Use SQLite when compatible with the project's runtime.

Persist:

- Match state.
- Players and teams.
- Board topology.
- Hidden passage states.
- World conditions.
- Event history.
- Player decisions.
- Active statuses.
- Bond Tokens.
- Used abilities.
- Generated event specifications.
- World Shift proposals and accepted changes.
- Cached Gemini and OpenUI content.
- Match snapshots.

Implement migrations and schema versioning.

The game must support restoring a match after reloading the application.

---

# 3. VISUAL IDENTITY AND CREATIVE DIRECTION

## 3.1 Art direction

The game uses:

**HAND-PAINTED 2D STORYBOOK ADVENTURE ART**

The visual reference is the user-provided illustration of a colorful fantasy board game with:

- Painted environments.
- Expressive illustrations.
- Soft shadows.
- Distinct character silhouettes.
- Hand-drawn outlines.
- Rich organic scenery.
- Clear visual hierarchy.

However, the board must NOT resemble a chessboard or a grid of squares.

The environment is a painted map containing interconnected paths.

The design should feel like a beautiful illustrated adventure book that has become playable.

## 3.2 Artistic personality

The world should be:

- Colorful.
- Whimsical.
- Mysterious.
- Adventurous.
- Slightly mischievous.
- Charming.
- Unexpected.

Do not make it horror-focused.

Do not make it childish.

Do not reproduce recognizable elements from Harry Potter, Jumanji or other franchises.

The references are only conceptual inspiration for adaptive architecture, hidden connections and adventure-board-game atmosphere.

Create an original visual identity.

## 3.3 Color palette

Use a controlled palette.

Primary world colors:

| Color | Hex | Purpose |
|---|---|---|
| Warm parchment | `#F1E4C8` | Light surfaces and paper |
| Forest green | `#66865D` | Vegetation |
| Deep forest | `#344B3B` | Dark environment details |
| Moss | `#9AA66B` | Natural highlights |
| Path ochre | `#C99A61` | Main roads |
| Warm stone | `#D5C39D` | Map structures |
| Muted coral | `#D96D59` | Important interaction accent |
| Indigo | `#6D61A7` | Mystery and magic |
| Teal | `#68A9A0` | Discovery and secondary highlights |
| Golden amber | `#E4B75D` | Rewards and important reveals |

Colors are a starting design system.

Do not use every color simultaneously.

Maintain enough contrast between paths, environment, player tokens and interactive elements.

## 3.4 Texture

Use:

- Watercolor-like texture.
- Gouache-like painted surfaces.
- Subtle paper grain.
- Hand-drawn outlines.
- Soft painted shadows.
- Illustrated vegetation.
- Natural terrain variations.
- Slightly imperfect organic shapes.

Avoid:

- Flat generic vector geometry.
- Excessive gradients.
- Primitive geometric backgrounds.
- Heavy dark outlines.
- Generic stock low-poly graphics.
- Photorealistic textures.

The map should feel like an illustrated physical adventure board.

## 3.5 Typography

Use two complementary typographic roles:

DISPLAY:

A distinctive illustrated fantasy-style display font for:

- World names.
- Event titles.
- Important revelations.
- Special announcements.

BODY:

A clean, readable sans-serif for:

- Rules.
- Choices.
- Effects.
- Buttons.
- Statuses.
- Numbers.
- Turn instructions.

Gameplay text must always prioritize legibility.

## 3.6 Character representation

The MVP must use simple colored pawns.

Do not spend MVP development time creating four complex character models.

Use four distinct colored tokens.

Recommended:

- Red team: coral and red pawn.
- Blue team: teal and blue pawn.

Use different small identifying shapes or markings to distinguish teammates.

Each token must show:

- Player identity.
- Team identity.
- Current position.
- Active-turn status.

More detailed character artwork can be introduced after the core experience is validated.

## 3.7 Animation direction

Animations should feel playful, responsive and polished.

Suggested timing:

| Interaction | Approximate duration |
|---|---:|
| Button feedback | 120–180 ms |
| Pawn movement per node | 180–300 ms |
| Route highlight | 250–450 ms |
| Card reveal | 400–650 ms |
| Secret connection reveal | 500–850 ms |
| World Shift | 1,200–2,000 ms |

These are design targets, not rigid technical constraints.

Use:

- Smooth easing.
- Small object movement.
- Gentle scale changes.
- Illustrated particle effects.
- Paper-like card reveals.
- Subtle path animation.
- Soft environmental transitions.

Animations must clarify gameplay.

Never obstruct the player's ability to understand a decision.

---

# 4. BOARD DESIGN — THE CONNECTED ADVENTURE MAP

## 4.1 Core board principle

There is no grid.

There are no square cells.

There are no hexagonal cells.

The board is an illustrated map with nodes and interconnected paths.

Think of it as a board-game map designed on paper.

Players travel through an interconnected network.

The map may contain:

- Main paths.
- Branching paths.
- Secondary routes.
- Hidden connections.
- Temporarily closed paths.
- Newly revealed connections.
- Different environmental regions.

## 4.2 Logical board structure

For the MVP, use 20 logical positions.

These are identifiers, not visual squares.

Represent them as nodes in a graph.

Every node has:

- Unique ID.
- World-map coordinates.
- Connected edges.
- Current visibility.
- Temporary modifiers.
- Occupying characters.
- Relevant environmental metadata.

Every edge has:

- Unique ID.
- Source node.
- Destination node.
- Direction.
- Open or closed state.
- Hidden or visible state.
- Temporary or permanent status.
- Visibility scope.
- Discovery history.

Keep the graph separate from its visual representation.

The map coordinates are presentation data.

The graph determines movement.

## 4.3 Initial map layout

Create one initial map containing:

- 20 nodes.
- One starting position.
- One finishing position.
- One clear main route.
- Three initial branch points.
- Two hidden candidate connections.
- Several optional alternative paths.

These values are initial design targets and may be adjusted during the prototype if the route structure is unclear.

The main route must always provide a valid connection to the finish.

Use forward-directed movement in the MVP.

Do not introduce arbitrary loops or movement backtracking.

A hidden shortcut can connect a lower node to a higher node.

The player must discover and unlock it before using it.

Do not implement snakes, ladders or forced jumps.

The secret passage is simply an alternative graph connection.

## 4.4 Board design sketch requirements

Before implementing the map, produce:

1. A paper-style top-down board sketch.
2. A logical graph diagram.
3. A visual map with node positions.
4. A path-state legend.
5. A secret connection diagram.
6. Start and Finish placement.
7. Initial branch point decisions.
8. A representation of all four player pawns.

The visual drawing and logical graph must be validated against each other.

## 4.5 Route presentation

When a player rolls:

The server provides legal movement options.

PixiJS highlights the actual available routes.

The player can inspect:

- Route length.
- Destination.
- Whether it is known or hidden.
- Relevant event information, if available.
- Current connection state.

OpenUI can present an interactive comparison when multiple options are strategically meaningful.

The player chooses the route.

Do not calculate legal movement in the frontend.

## 4.6 No fixed special positions

A critical rule:

**No node is permanently a Trap or permanently a Treasure.**

All regular nodes are neutral locations.

When a character lands on a node, the event system determines what happens.

This means the same node can produce:

- A reward in one match.
- A trap in another.
- A team opportunity in another.
- A secret discovery in another.

Temporary environmental modifiers may be attached to nodes during a world.

These modifiers are contextual and expire according to the game rules.

They must not turn the board into a collection of permanently assigned trap and reward spaces.

---

# 5. GAME MODES AND MATCH STRUCTURE

## 5.1 MVP mode: Solo

The MVP must support:

- One human player.
- Three AI bots.
- Two teams of two.
- One human and one companion bot on Team Red.
- Two opposing bots on Team Blue.

This is a genuine team-versus-team experience.

The bots must work together.

The companion bot helps the human.

The opponent bots cooperate toward their team's victory.

The architecture must support replacing a bot participant with a human participant in the future.

Do not implement online multiplayer during the MVP.

## 5.2 Turn order

Each cycle consists of all four adventurers playing once.

Use alternating teams:

Red, Blue, Red, Blue.

Rotate the starting player between cycles.

Every player gets exactly one turn per cycle unless the match ends early.

After all four turns, the Major World Shift occurs.

## 5.3 Winning condition

The first adventurer to reach the final position wins for their team.

Solo Mode exception:

- The human must personally reach the final position to win for Team Red.
- The companion bot cannot independently reach the finish.
- The opposing bots can win for Team Blue.

The match stops immediately when a valid winner is determined.

No subsequent event or world transformation can override a completed match.

---

# 6. MOVEMENT AND TURN RULES

## 6.1 Dice

Use a standard six-sided die.

The server generates the result.

Movement budget is between 1 and 6.

Statuses and abilities may modify the result according to validated rules.

## 6.2 Movement

The player moves through open graph connections.

Every traversal to an adjacent node consumes one movement point.

A player cannot traverse the same node twice within one movement action.

If several legal paths exist, the player chooses.

The movement engine must identify all valid destinations.

If a path can consume the full movement budget, use the full budget.

Otherwise, move as far as possible.

Landing at the finish ends movement immediately.

There are no automatic snakes, ladders or forced displacement effects in the MVP.

## 6.3 Turn stages

Use five clear stages:

1. PREPARE.
2. ROLL.
3. ROUTE.
4. RESOLVE.
5. NEXT TURN.

PREPARE:

- Inspect the character ability.
- Use an available team action.
- Consider available resources.

ROLL:

- Roll the die.
- Apply applicable status modifiers.
- Display the result and its breakdown.

ROUTE:

- Highlight legal paths.
- Compare destinations.
- Select a legal route.

RESOLVE:

- Land on the destination.
- Generate or select the applicable adaptive event.
- Present its OpenUI interaction.
- Apply validated effects.

NEXT TURN:

- Show the next adventurer.
- Trigger an adaptive Micro Shift.
- Prepare the next turn.

After all four adventurers have played, trigger the Major World Shift.

---

# 7. TEAM SYSTEM

Teams must be an actual gameplay feature, not just red and blue decoration.

## 7.1 Team composition

Each team has two members.

The team state includes:

- Member positions.
- Shared Bond Tokens.
- Available cooperation actions.
- Team event history.
- Discovered team information.
- Current advantage and disadvantages.

## 7.2 Bond Tokens

Include a simple shared resource.

Each team starts with two Bond Tokens.

Maximum: three.

Bond actions:

COVER:

Protect a teammate from the next eligible negative effect.

BOOST:

Give a teammate +1 to their next roll, subject to the roll limit.

One Bond action per player turn.

Bond Tokens can be earned through approved team events and discoveries.

The engine validates all actions.

## 7.3 Team event targeting

Events may affect:

- Active player.
- Teammate.
- Entire team.
- Opposing team.
- All four players.

The OpenUI experience must clearly identify who is affected.

The player must understand whether they are making a personal or team decision.

---

# 8. CHARACTER ROLES AND ABILITIES

The MVP uses four roles.

Each role has a distinct ability.

Abilities refresh after the Major World Shift.

EXPLORER — SECRET SIGHT

Reveals nearby hidden connections or clues.

The player can inspect potential shortcuts.

GUARDIAN — PROTECT

Protects the player or teammate from an eligible negative effect.

TRICKSTER — FATE TWIST

Changes the current dice result by +1 or -1, within valid limits.

ORACLE — FUTURE GLIMPSE

Receives a contextual preview of the next world condition or upcoming event theme.

The Oracle preview must be grounded in the world that will actually be introduced.

Every role ability must:

- Have a clear interaction.
- Display availability.
- Explain its effect.
- Show its remaining cooldown.
- Be validated by the server.

OpenUI should generate the appropriate contextual ability interface.

Do not create four completely different static application pages.

The visual presentation can differ, while the underlying interaction system remains consistent.

---

# 9. ADAPTIVE EVENT SYSTEM

This is one of the most important systems in Rumpus.

## 9.1 Fundamental rule

Every normal node is neutral.

When a player lands on a node, the Event Director determines the appropriate event.

The event depends on:

- Current world.
- Active player.
- Team position.
- Opponent positions.
- Recent encounters.
- Current statuses.
- Available abilities.
- Team resources.
- Discovered connections.
- Existing world rules.
- Previous player decisions.
- Recent event repetition.

The event is not a permanent property of the node.

## 9.2 Event categories

Implement the following initial event categories.

A. TRAP

A negative event affecting the active player.

Examples:

- A temporary penalty.
- Rooted status.
- A lost team resource.
- A blocked option.
- A decision with a cost.

B. BENEFIT

A positive event.

Examples:

- A protective effect.
- A bonus on a future roll.
- A team resource.
- An ability-related advantage.
- A clue.

C. TEAM EVENT

An event involving the active player and their teammate.

Examples:

- Cooperatively resolving an obstacle.
- Deciding who receives a benefit.
- Spending a Bond Token for shared protection.
- Choosing between individual and team advantage.

D. RIVAL EVENT

An opportunity or disadvantage affecting the opposing team.

Do not create unfair guaranteed victories.

E. OPPORTUNITY

An event that reveals:

- A hidden connection.
- A new route.
- A valuable resource opportunity.
- An alternate strategic choice.

F. WORLD EVENT

An event with consequences for the entire match.

Examples:

- A temporary world condition.
- An environmental mutation.
- A temporary modification to a path.
- A rule that affects everyone.

## 9.3 Event scopes

Each event must identify its target scope:

- `self`
- `teammate`
- `team`
- `opposing_team`
- `all_players`

An event's scope must be visible in the UI.

## 9.4 Initial event catalog

The MVP should begin with approximately 12 authored event templates.

Recommended distribution:

- 3 Trap templates.
- 3 Benefit templates.
- 2 Team Event templates.
- 2 Opportunity templates.
- 1 Rival Event template.
- 1 World Event template.

Each template may contain multiple contextual variations.

Do not make all 12 events identical cards with different descriptions.

Some should offer two choices.

Some should involve a teammate.

Some should involve revealing a passage.

Some should present a risk-reward decision.

Some should produce immediate effects.

Others may introduce temporary conditions.

## 9.5 Approved effect catalog

Gemini must use supported effect IDs.

Initial effect types:

- Apply Shield.
- Apply Rooted.
- Apply Blessed.
- Gain Bond Token.
- Spend Bond Token.
- Reveal Hidden Passage.
- Open Connection.
- Temporarily Close Connection.
- Place Temporary Node Modifier.
- Remove Temporary Node Modifier.
- Reveal Clue.
- Grant One-Time Ability Boost.
- Start Interactive Challenge.
- Create Temporary World Condition.

Effects must have validated parameters and durations.

Do not introduce unrestricted model-generated mechanics.

For the MVP, avoid automatic forward or backward displacement as a random punishment or reward.

The excitement should come from choices, resources, statuses and route changes rather than automatic Snakes & Ladders-style movement.

---

# 10. ADAPTIVE EVENT GENERATION

## 10.1 Game context

Before producing an event, prepare a structured game context.

Include:

- Match ID.
- World ID.
- Round.
- Active turn.
- Active player.
- Active character role.
- Team.
- Current position.
- Teammate position.
- Opponent positions.
- Team standings.
- Bond Tokens.
- Active statuses.
- Available abilities.
- Available resources.
- Recent event history.
- Previously encountered event categories.
- Repeated event information.
- Current world rule.
- Known and hidden connections.
- Current board graph.
- Active node modifiers.

Only provide the information the event-generation process needs.

Respect the game's privacy rules.

## 10.2 Adaptation principles

The system should create relevant situations, not artificially force outcomes.

Examples:

A player is already Rooted.

Avoid repeatedly presenting identical negative roll penalties.

A team is separated.

Consider a cooperation opportunity.

A player has discovered a hidden connection.

Introduce an event that relates to the discovery without automatically rewarding them again.

A player repeatedly takes risky decisions.

Introduce interesting risk-reward opportunities without forcing them into traps.

A player is running out of resources.

Consider offering a meaningful opportunity to recover, but do not guarantee an advantage.

A team has been working together.

Reward or challenge that cooperative behavior.

## 10.3 Fairness and randomness

Use bounded adaptive selection.

A player must still face uncertainty.

Do not make every encounter deterministic based on standings.

Do not automatically punish the leader.

Do not automatically rescue the losing team.

Avoid:

- Repeated identical events.
- Unavoidable negative loops.
- Infinite resource generation.
- Impossible movement states.
- Permanent player lockouts.
- Unfairly targeted event sequences.

Use a deterministic random seed per match when practical.

This allows match replay and debugging.

## 10.4 Gemini's responsibility

Gemini may:

- Choose an eligible event template.
- Adapt the event narrative.
- Select supported variations.
- Propose an eligible effect configuration.
- Suggest event-specific UI intent.
- Explain why the event relates to the current world.

Gemini cannot:

- Roll dice.
- Decide movement.
- Decide victory.
- Modify authoritative positions.
- Invent unsupported effects.
- Apply effects directly.
- Override fairness constraints.

All proposals require server validation.

---

# 11. EVENT CARDS — DYNAMIC INTERACTION DESIGN

Cards are the main visual format for encounter presentation.

However, not all cards must have the same interaction.

The card is a contextual gateway into the event.

## 11.1 Card families

TRAP CARD:

- Event illustration.
- Description.
- Affected player or team.
- Consequences.
- Available mitigation.
- Decision when applicable.

BENEFIT CARD:

- Reward illustration.
- Reward explanation.
- Who receives the benefit.
- Selection or confirmation.

TEAM CARD:

- Both teammates are visually represented.
- Available cooperative choices.
- Shared cost or reward.
- Clear consequences for each player.

OPPORTUNITY CARD:

- Hidden connection or discovery.
- Current position.
- Potential destination.
- Known uncertainty.
- Investigate or ignore decision.

MYSTERY CARD:

- Narrative.
- Two or three available choices.
- Explicit costs and consequences.
- Disabled unaffordable choices.
- At least one available choice.

WORLD EVENT CARD:

- World condition.
- What changes.
- Duration.
- Affected players.
- Relevant next actions.

## 11.2 Card visual direction

Use a hand-painted storybook style.

Card elements:

- Distinct illustration.
- Attractive but restrained frame.
- Clear title.
- Short narrative.
- Effect icon.
- Target indicator.
- Cost or reward.
- Contextual action.

Use color to communicate event category.

Do not rely on color alone.

Recommended category language:

- Trap: warm red or terracotta.
- Benefit: amber and gold.
- Team: teal or green.
- Opportunity: indigo or blue.
- World event: violet or changing world palette.

## 11.3 Card reveal animation

When an event activates:

1. Reduce attention on the background map.
2. Highlight the landing location.
3. Present the event illustration.
4. Reveal the event card.
5. Show the event description.
6. Display available actions.
7. Await player interaction.
8. Validate and animate the outcome.
9. Return focus to the board.

Do not block the player indefinitely.

Allow the card to close only after its required interaction is completed or automatically resolved according to the rules.

---

# 12. SECRET PASSAGE SYSTEM

Secret passages are dynamic graph connections.

They are not decorative doors.

They are not a recreation of Harry Potter's architecture.

The underlying idea is that the map contains undiscovered paths that can become accessible during the match.

## 12.1 Passage states

A passage has four states:

1. Hidden.
2. Discovered.
3. Open.
4. Closed or expired.

Hidden connections are not usable.

Discovered connections may become available according to their unlock requirements.

Open connections are included in legal movement.

Expired or closed connections are removed from legal movement.

## 12.2 Discovery mechanisms

Players can discover connections through:

- Explorer ability.
- Opportunity events.
- Mystery events.
- Specific world conditions.
- Interactive clues.
- Team discoveries.

The discovery can require a decision or challenge.

## 12.3 Passage types

Initial catalog:

- Permanent shortcut.
- Temporary shortcut.
- Team-exclusive discovery.
- Publicly discovered shortcut.
- World-dependent connection.

## 12.4 Visual representation

Use the environmental art to communicate the discovery.

Possible visual cues:

- A faint path.
- An unusual ground marking.
- A partially concealed trail.
- A subtle interruption in the map.
- A strange symbol.
- A shadow suggesting a connection.

Avoid reproducing recognizable magical portrait or secret-door motifs from existing franchises.

The map's own visual language should communicate hidden information.

## 12.5 Passage fairness

Every accepted passage change must preserve at least one valid route to the Finish for every reachable position.

Only create forward connections during the MVP.

A secret passage should offer an alternative strategic route, not an arbitrary teleport.

Every passage has an explicit expiration and visibility policy.

---

# 13. ADAPTIVE NODE SYSTEM

The map positions remain neutral.

However, the environment can temporarily react to game events.

A node can receive a temporary modifier such as:

- Unstable.
- Rewarding opportunity.
- Hidden clue.
- Dangerous environment.
- Safe resting opportunity.
- World anomaly.

These modifiers are temporary world state.

They are not permanent node types.

The same node can have a different modifier in the next world.

Every modifier must define:

- Activation.
- Duration.
- Eligible effect.
- Expiration.
- Visual representation.
- Event interaction.

The renderer must display the current modifier.

A modifier never overrides the deterministic event rules.

---

# 14. TWO LEVELS OF WORLD TRANSFORMATION

The world must respond throughout the match.

However, it must not change so much that the player loses orientation.

Implement two transformation scales.

## 14.1 MICRO SHIFT — After each turn

After an adventurer finishes their turn, trigger a small contextual world reaction.

Examples:

- A previously discovered path becomes visible.
- A small connection opens.
- A temporary connection closes.
- A node changes its environmental appearance.
- A new clue appears.
- A local world modifier becomes active.

A Micro Shift may also be an atmospheric response without a graph modification.

Maximum one gameplay-relevant minor mutation per turn.

Do not force a path mutation after every turn if no valid or meaningful mutation exists.

## 14.2 MAJOR WORLD SHIFT — After each cycle

After all four adventurers complete their turns:

- Introduce a new public world condition.
- Update the environmental atmosphere.
- Potentially introduce a new event theme.
- Reconfigure a limited number of connections.
- Introduce or expire temporary node modifiers.
- Update world memory.
- Refresh role abilities.

For the MVP, allow up to two accepted graph mutations per Major World Shift.

All changes must preserve connectivity and game fairness.

The new world condition replaces the previous condition.

Do not stack unlimited world rules.

## 14.3 World memory

Track three signals:

GREED:

Interest in rewards, resources and advantageous shortcuts.

COOPERATION:

Team support, Bond usage and collaborative events.

CHAOS:

Risk-taking, unusual decisions and willingness to activate uncertain opportunities.

These signals must come from real game actions.

They influence creative world generation.

They never determine gameplay results.

---

# 15. WORLDS AND ENVIRONMENTS

## 15.1 MVP environment

Create one polished initial environment:

**THE FORGOTTEN GARDEN**

A mysterious illustrated garden with:

- Winding paths.
- Ancient stone sections.
- Trees and vegetation.
- Small bridges.
- Garden courtyards.
- Forgotten ruins.
- Distinct environmental landmarks.
- Hidden connections.
- A final destination.

Use one coherent illustrated map.

## 15.2 MVP world conditions

The initial environment can experience multiple world conditions without requiring entirely new maps.

Examples:

- The Garden Wakes.
- The Paths Forget.
- The Unfinished Storm.
- The Silent Bloom.
- The Shifting Ground.

These conditions change environmental mood and gameplay opportunities.

They can modify:

- Event selection weights.
- Eligible connections.
- Temporary node modifiers.
- Narrative tone.
- Visual lighting and environmental effects.

The world condition must have a clear mechanical explanation.

## 15.3 Future environments

The architecture must support new biomes without redesigning the engine.

Future examples:

THE CLOCKWORK GARDEN:

A mechanical environment with rotating pathways and ancient mechanisms.

THE LOST ARCHIVE:

An illustrated world of forgotten maps, symbols and mysterious books.

THE UPSIDE-DOWN LAND:

A surreal environment where the landscape appears to ignore gravity.

These are future environments, not MVP requirements.

---

# 16. OPENUI — THE CENTRAL PRODUCT INNOVATION

This section has the highest strategic priority.

OpenUI is not a decorative layer.

It is the system that transforms gameplay context into meaningful interactive experiences.

## 16.1 Core principle

**The situation determines the interface.**

Do not show the same card layout for every event.

The system must choose the interaction format that fits the actual gameplay situation.

## 16.2 Supported interaction patterns

Develop a reusable design system containing:

A. EVENT REVEAL

For a new unexpected event.

B. CHOICE PANEL

For two or three decisions with explicit consequences.

C. TEAM DECISION

For an event affecting both teammates.

D. ROUTE COMPARISON

For choosing between legal paths.

E. SECRET DISCOVERY

For discovering and unlocking a hidden connection.

F. ABILITY ACTIVATION

For using a character's unique skill.

G. WORLD REVEAL

For showing the result of a Major World Shift.

H. INTERACTIVE CHALLENGE

For a short puzzle or contextual task.

## 16.3 Contextual generation pipeline

Implement this pipeline:

1. Game Engine identifies a game situation.
2. Game Engine builds a safe structured context.
3. Gemini proposes an approved event or world response.
4. Game Engine validates the proposal.
5. OpenUI receives the validated event data and required interaction intent.
6. OpenUI generates the appropriate interface using supported components.
7. Player interacts.
8. The action is converted into a typed command.
9. Game Engine validates the command.
10. Game Engine applies the actual effect.
11. PixiJS displays the result.
12. SQLite stores the event and interaction.

OpenUI must use the real current game context.

Do not pass the entire database or unnecessary private state.

## 16.4 OpenUI output contract

Design a schema equivalent to:

`GameplayUIProposal`

Fields:

- `schemaVersion`
- `interactionId`
- `interactionType`
- `title`
- `description`
- `targetScope`
- `contextSummary`
- `visualIntent`
- `components`
- `availableActions`
- `requiredAction`
- `completionState`
- `language`

Only supported OpenUI components and validated actions are permitted.

The interface must never introduce a new gameplay effect that the engine does not support.

## 16.5 Real OpenUI usage

The implementation must demonstrate actual OpenUI-generated or OpenUI-composed interactive experiences.

A predesigned static card with a changed title does not count as meaningful dynamic UI.

The MVP must include at least:

1. Adaptive event card.
2. Multi-choice event interface.
3. Route comparison interface.
4. Secret passage discovery interface.
5. World Shift interface.

A fallback system is allowed.

However, real OpenUI generation must be used in the main demonstration.

Track generation time, schema version, interaction type and validation results.

## 16.6 Consistent interface identity

All generated interfaces must respect the same design system.

Dynamic does not mean visually inconsistent.

The system can generate different structures while retaining:

- Typography.
- Colors.
- Spacing.
- Button styles.
- Illustration treatment.
- Animation behavior.
- Accessibility rules.

---

# 17. GEMINI — GAME MASTER RESPONSIBILITIES

Gemini must make the experience contextually interesting.

It is responsible for:

- Selecting eligible adaptive events.
- Writing event narratives.
- Proposing world conditions.
- Proposing hidden connection changes.
- Proposing temporary node modifiers.
- Creating contextual event variants.
- Providing interface-generation intent.
- Producing world summaries.
- Adapting future events to match history.

Gemini must use the actual game context.

## 17.1 Gemini output contracts

Use structured contracts such as:

`EventProposal`

`WorldShiftProposal`

`SecretPassageProposal`

`NodeModifierProposal`

`WorldNarrative`

`GameplayUIIntent`

All outputs must be schema-validated.

## 17.2 Strict restrictions

Gemini must never:

- Roll the die.
- Calculate movement.
- Decide legal routes.
- Change authoritative positions.
- Determine the winner.
- Directly mutate SQLite.
- Invent unsupported effects.
- Create unrestricted gameplay rules.
- Open invalid graph connections.
- Reveal information the human is not allowed to see.

Gemini proposes.

The Game Engine validates.

The Game Engine applies.

## 17.3 Model failure

The game must remain playable if Gemini is unavailable.

Use predefined contextual fallback events.

Use validated fallback world changes.

Never block the match indefinitely.

Cache validated content when reuse is genuinely safe.

Do not reuse a generated event that is incompatible with the current game context.

---

# 18. BOT SYSTEM

The MVP must support three bots.

The bots have different personalities but must follow the same legal game rules.

COMPANION:

Prioritizes the human team's success.

Uses cooperation and resources appropriately.

OPPONENT A:

Prioritizes route efficiency and steady progress.

OPPONENT B:

Takes calculated risks and values beneficial opportunities.

Bots should:

- Choose legal routes.
- Consider the active world.
- Consider their teammate.
- Use abilities appropriately.
- React to events.
- Avoid impossible actions.
- Respect hidden information.

Do not call Gemini for every bot decision.

Use deterministic heuristics and seeded randomness.

The human should receive understandable feedback about important bot decisions.

---

# 19. GAME FLOW

The complete MVP match follows this sequence.

## GAME SETUP

- Create four adventurers.
- Assign two teams.
- Select the human's role.
- Assign companion and rival bots.
- Initialize the 20-node board.
- Initialize hidden connections.
- Initialize Bond Tokens.
- Generate or install the initial world condition.

## TURN

PREPARE:

Use an available role ability or team action.

ROLL:

Roll the die and apply approved modifiers.

ROUTE:

Choose a legal path.

RESOLVE:

Land on a neutral node.

Generate an adaptive event.

OpenUI presents the appropriate interaction.

The engine validates the decision.

Apply the effect.

MICRO SHIFT:

Allow a small contextual world reaction.

NEXT PLAYER:

Continue to the next adventurer.

## CYCLE COMPLETION

After all four players complete one turn:

- Evaluate standings.
- Apply world memory.
- Trigger the Major World Shift.
- Update the world condition.
- Apply approved graph mutations.
- Refresh character abilities.
- Expire temporary effects.
- Begin the next cycle.

## VICTORY

The first valid adventurer to reach Finish wins for their team.

In Solo mode, the human must personally reach Finish for Team Red.

A rival bot can win for Team Blue.

End the game immediately after a valid victory.

---

# 20. GAMEPLAY CLARITY AND SCREEN DESIGN

The main screen must be redesigned from scratch.

Do not preserve the existing dashboard layout.

## 20.1 Desktop composition

Recommended proportions:

- 65–70%: illustrated board.
- 30–35%: contextual interaction panel.

The board must dominate visually.

The interaction panel must change according to the current game phase.

## 20.2 Main screen elements

WORLD HEADER:

- World name.
- Cycle.
- Current world condition.

BOARD:

- Illustrated map.
- Paths.
- Nodes.
- Player pawns.
- Visible hidden connection clues.
- Active modifiers.
- Selected route.

TEAM PANEL:

- Four players.
- Team assignment.
- Positions.
- Bond Tokens.
- Public statuses.

CONTEXTUAL INTERACTION:

- Generated OpenUI component appropriate to the current situation.

EVENT CHRONICLE:

- Recent significant events only.

Do not display a second complete board.

Do not fill the screen with statistics.

Do not show all possible actions all the time.

Use progressive disclosure.

## 20.3 First-time player

The game must explain itself through contextual onboarding.

A new player should understand:

- Where to start.
- How to roll.
- How to choose a path.
- Why a card appeared.
- How to help their teammate.
- How hidden connections work.
- What changes after a cycle.
- How to win.

Use concise contextual messages rather than a lengthy tutorial document.

---

# 21. SQLITE AND DATA ARCHITECTURE

The architecture must support the complete roadmap without rewriting the game engine.

Use a data-driven model.

Suggested logical tables:

- `game_sessions`
- `players`
- `teams`
- `game_events`
- `turns`
- `board_nodes`
- `board_edges`
- `hidden_passages`
- `world_states`
- `world_modifiers`
- `player_statuses`
- `team_resources`
- `ability_usage`
- `event_choices`
- `game_snapshots`
- `generated_content_cache`

Names may be adapted to the existing database conventions.

## 21.1 Event history

Record:

- Turn started.
- Dice rolled.
- Route selected.
- Character moved.
- Event generated.
- UI interaction generated.
- Player decision made.
- Effect applied.
- Secret discovered.
- Connection opened.
- Connection closed.
- Micro Shift occurred.
- Major World Shift occurred.
- Match completed.

Store relevant input signatures and output versions for AI-generated content.

## 21.2 Snapshots

Store periodic authoritative game snapshots.

A snapshot must allow restoration of:

- Current positions.
- Board graph.
- Hidden passage states.
- World conditions.
- Active modifiers.
- Team resources.
- Player abilities.
- Recent event state.

## 21.3 Caching

Cache:

- Validated event specifications.
- Compatible narrative content.
- Reusable interface templates.
- World presentation data.
- Generated interaction schemas.

Use versioned keys.

Invalidate content when its underlying schema or game context changes.

Never cache an AI proposal and apply it without validation.

---

# 22. ARCHITECTURE FOR THE FULL ROADMAP

This instruction is critical:

**Build the MVP first, but design the architecture so the full product can grow without replacing the core game engine.**

Do not build the complete roadmap now.

Do not introduce speculative microservices.

Prepare clear extension points.

## 22.1 Future-proof the board graph

The board must be data-driven.

Support:

- Different map sizes.
- Different graph topologies.
- Multiple world environments.
- Hidden edges.
- Temporary edges.
- Team-specific discoveries.
- Versioned map configurations.

The renderer must not assume exactly 20 nodes.

The MVP uses 20 nodes, but the architecture should support different counts.

## 22.2 Future-proof participants

Use a common participant abstraction.

A participant can be:

- Human.
- AI bot.

The input controller must not be tightly coupled to the UI.

A future human network participant should be able to submit the same typed game commands as a local human.

Do not implement networking in the MVP.

## 22.3 Future-proof event generation

Keep separate:

- Event catalog.
- Event proposal.
- Event validation.
- Event resolution.
- Event presentation.
- Event persistence.

A new event category should not require rewriting the turn system.

## 22.4 Future-proof OpenUI

Maintain a versioned library of:

- Interaction schemas.
- Supported components.
- Design tokens.
- Action contracts.
- Event presentation patterns.

The OpenUI layer should work with new world types and event categories through structured data.

## 22.5 Future-proof localization

Use localization keys.

Support English and Spanish throughout:

- Event titles.
- Descriptions.
- Effects.
- World names.
- Button labels.
- UI interactions.
- Bot messages.

Do not store English or Spanish prose directly inside authoritative mechanics.

## 22.6 Future-proof rendering

Separate:

- World map data.
- Sprite assets.
- Rendering coordinates.
- Graph connections.
- Event animations.
- UI overlays.

A new biome should be implemented primarily through new visual assets and configuration, not a new movement engine.

---

# 23. AGENTIC FLEET ORGANIZATION

The Orchestrator owns integration and product consistency.

Assign the following agents.

## Agent 0 — Product Orchestrator

- Coordinates all agents.
- Maintains the implementation plan.
- Prevents conflicting architecture.
- Owns integration.
- Enforces priorities.
- Approves phase completion.

## Agent 1 — Principal Board Designer & Game Systems Engineer

- Designs the 20-node map.
- Creates the graph topology.
- Defines branching paths.
- Defines hidden connections.
- Defines movement rules.
- Defines event balance.
- Defines world transformations.
- Owns the canonical game specification.

## Agent 2 — PixiJS 2D Engineer

- Implements the illustrated map.
- Implements paths and nodes.
- Implements pawn rendering.
- Implements animation.
- Implements route highlighting.
- Implements world transitions.
- Optimizes rendering.

## Agent 3 — Visual Design & Illustration

- Establishes the Art Bible.
- Designs the map.
- Creates hand-painted visual assets.
- Defines event illustrations.
- Defines card frames.
- Creates pawn designs.
- Defines animation guidelines.
- Maintains visual consistency.

## Agent 4 — OpenUI Engineer

- Implements dynamic gameplay interfaces.
- Designs event interaction patterns.
- Integrates the actual OpenUI runtime.
- Implements structured UI proposals.
- Validates interaction actions.
- Implements fallback presentation.

## Agent 5 — Gemini Game Master Engineer

- Implements contextual event generation.
- Implements world generation.
- Implements hidden connection proposals.
- Implements adaptive event logic.
- Implements world memory.
- Implements structured response validation.

## Agent 6 — Backend, Game Engine and SQLite

- Implements authoritative game state.
- Implements movement.
- Implements event resolution.
- Implements bot commands.
- Implements team logic.
- Implements persistence.
- Implements migrations.
- Implements snapshots.

## Agent 7 — QA and Game Balance

- Tests game rules.
- Tests event balance.
- Tests bot strategy.
- Tests graph connectivity.
- Tests AI failure.
- Tests OpenUI failure.
- Tests match recovery.
- Tests mobile and desktop.
- Tests localization.

Agents must agree on shared contracts before editing shared modules.

Do not allow multiple agents to implement competing versions of the game engine.

---

# 24. PHASED IMPLEMENTATION

# PHASE 0 — RESET, AUDIT AND DESIGN APPROVAL

Priority: Critical.

Do not implement new gameplay before completing this phase.

Tasks:

1. Create a Git checkpoint.
2. Audit the existing repository.
3. Identify obsolete UI and rendering modules.
4. Inspect the current game engine.
5. Identify reusable backend infrastructure.
6. Inspect Gemini integration.
7. Inspect OpenUI integration.
8. Inspect SQLite.
9. Document dependencies.
10. Create the new architecture proposal.

Create:

- `docs/reset-audit.md`
- `docs/product-vision.md`
- `docs/game-rules-v2.md`
- `docs/board-graph-spec.md`
- `docs/art-bible.md`
- `docs/openui-interaction-spec.md`
- `docs/gemini-game-master-spec.md`
- `docs/roadmap.md`

Produce paper-style sketches before coding:

- Main board.
- Graph connectivity.
- Event cards.
- Trap cards.
- Benefit cards.
- Team cards.
- Secret passage interactions.
- World Shift.
- Main game screen.
- OpenUI decision panel.

The sketches must describe an implementable product, not just attractive illustrations.

APPROVAL GATE:

The Orchestrator must verify that all design decisions agree with this document.

# PHASE 1 — PIXIJS 2D FOUNDATION

Priority: Critical.

Implement a small vertical slice.

Include:

- One illustrated map background.
- 20 logical nodes.
- Main path.
- Three branches.
- Two hidden candidate edges.
- Four colored pawns.
- Start and Finish.
- Route highlights.
- Pawn movement.
- One secret passage reveal.

Use real graph data.

Do not build all maps or all card art yet.

Acceptance:

A complete legal movement can be rendered and interacted with.

# PHASE 2 — SOLO GAME ENGINE

Priority: Critical.

Implement:

- One human.
- Three bots.
- Two teams.
- Turn sequence.
- Dice.
- Movement.
- Path selection.
- Victory.
- Role abilities.
- Bond Tokens.
- Basic statuses.
- Event resolution.

Bots must work autonomously using legal deterministic decisions.

Acceptance:

A complete match can be played without manually intervening in bot turns.

# PHASE 3 — ADAPTIVE EVENT SYSTEM

Priority: Critical.

Implement the initial event catalog.

Create event selection using:

- Match context.
- Position.
- Team situation.
- Recent event history.
- Active conditions.
- Existing resources.
- World state.

Implement the supported event effects.

Test repetitive events and fairness.

Acceptance:

Two matches reaching the same position can produce different but valid and relevant events.

# PHASE 4 — OPENUI GAMEPLAY EXPERIENCE

Priority: Highest strategic importance.

Integrate the actual OpenUI runtime.

Implement:

1. Adaptive event card.
2. Benefit and trap decisions.
3. Team interaction.
4. Route comparison.
5. Secret passage discovery.
6. World Shift interface.

The UI must adapt to the real context.

It must present functional decisions.

The game engine validates all resulting actions.

Acceptance:

The player can complete multiple genuinely different interactions generated or composed through OpenUI.

# PHASE 5 — GEMINI GAME MASTER

Priority: Critical.

Implement:

- Adaptive event proposals.
- Contextual narratives.
- Secret passage proposals.
- Node modifier proposals.
- World conditions.
- Micro Shift generation.
- Major World Shift generation.
- World memory.
- Contextual UI intent.

Use strict schemas.

Use approved event and effect catalogs.

Acceptance:

Gemini creates relevant and valid variations in response to actual gameplay.

# PHASE 6 — WORLD EVOLUTION AND VISUAL EXPERIENCE

Implement:

- Small changes after individual turns.
- Major changes after complete cycles.
- Visual path opening and closing.
- Temporary node modifier presentation.
- Environmental transitions.
- World condition changes.
- Event reveal animations.
- Responsive map presentation.

Acceptance:

The board visibly reacts to gameplay and changes without losing its readability.

# PHASE 7 — PERSISTENCE AND REPLAYABILITY

Implement:

- SQLite migrations.
- Match restoration.
- Event history.
- Board snapshots.
- Cached content.
- Versioned world state.
- Deterministic seeds.

Acceptance:

A match can be interrupted and restored without losing its actual state.

# PHASE 8 — CONTENT AND POLISH

Complete the MVP with:

- More event templates.
- More contextual UI variations.
- Improved illustrations.
- Better animations.
- Tutorial.
- Audio feedback.
- Difficulty settings.
- Accessibility.
- English and Spanish.
- Performance optimization.

Acceptance:

The game is polished enough to be played and demonstrated without developer explanation.

---

# 25. MVP SCOPE — WHAT MUST BE BUILT FIRST

The MVP is a complete, polished Solo experience.

Do not confuse MVP with a static proof of concept.

## MVP game mode

- One human.
- Three bots.
- Two teams of two.
- Human and companion bot on the same team.
- Two opposing bots.
- Alternating turn order.

## MVP board

- One map.
- 20 logical positions.
- Organic hand-painted 2D layout.
- One primary path.
- Three branching points.
- Two hidden candidate connections.
- Start and Finish.
- No grid.
- No fixed trap or benefit positions.
- No snakes.
- No ladders.

## MVP gameplay

- Dice from 1 to 6.
- Legal movement through open connections.
- Route selection.
- Adaptive landing events.
- Four character roles.
- Four basic abilities.
- Team cooperation.
- Bond Token resource.
- Basic statuses.
- Hidden passage discovery.
- Victory condition.

## MVP adaptive events

At least 12 authored event templates across the approved categories.

Include:

- Trap.
- Benefit.
- Team Event.
- Rival Event.
- Opportunity.
- World Event.

## MVP OpenUI

Implement at least five functional interaction types:

- Event card with meaningful choices.
- Reward selection.
- Team decision.
- Route comparison.
- Secret passage discovery.

Add the World Shift interaction as part of the complete match flow.

## MVP Gemini

Implement:

- Contextual event adaptation.
- Secret passage proposal.
- Adaptive node modifier proposal.
- Micro Shift proposal.
- Major World Shift proposal.
- Narrative adaptation.

## MVP world

One illustrated environment:

THE FORGOTTEN GARDEN.

Several world conditions can reuse this map.

## MVP persistence

SQLite-backed match state, event history, and restoration.

## MVP quality

- English.
- Spanish.
- Desktop.
- Mobile-responsive.
- Deterministic gameplay validation.
- AI fallback.
- OpenUI fallback.
- Testable demo scenario.

## Explicitly out of MVP

Do not build:

- Online multiplayer.
- Matchmaking.
- User accounts.
- Multiple complete biomes.
- Complex collectible inventories.
- Hundreds of event cards.
- A character customization system.
- Monetization.
- Ranked matchmaking.
- Social features.
- An unrestricted AI-generated rules engine.

---

# 26. COMPLETE PRODUCT ROADMAP

The MVP must be built with the following roadmap in mind.

Do not implement the entire roadmap now.

Prepare the architecture to support it without rewriting core systems.

## RELEASE 0 — MVP: THE FORGOTTEN GARDEN

Core experience:

- Solo mode.
- 20-node branching map.
- Four adventurers.
- Adaptive events.
- Secret connections.
- Contextual OpenUI.
- Gemini Game Master.
- Micro Shift.
- Major World Shift.
- SQLite persistence.

Success criterion:

Players can complete a compelling match with meaningful decisions and visible dynamic interface generation.

## RELEASE 1 — THE LIVING WORLDS

Introduce multiple environmental themes.

Potential worlds:

- The Forgotten Garden.
- The Clockwork Garden.
- The Lost Archive.
- The Upside-Down Land.

Each world brings:

- New map illustrations.
- New environment assets.
- New event themes.
- New connection types.
- New temporary conditions.
- New OpenUI interaction possibilities.

The core graph and event systems remain reusable.

## RELEASE 2 — DEEPER ADVENTURE SYSTEMS

Introduce additional gameplay depth:

- Collectible ability cards.
- More abilities.
- More team resources.
- Advanced statuses.
- More complex mysteries.
- Multi-stage challenges.
- Persistent adventure objectives.
- More sophisticated bot personalities.
- Additional event combinations.

Do not introduce complexity without strategic value.

## RELEASE 3 — PARTY MODE

Add the multiplayer experience:

- One shared board on a television or computer.
- Four human participants.
- One mobile interface per participant.
- Room creation.
- Join codes.
- Real-time state synchronization.
- Private player information.
- OpenUI-specific experiences for each player.
- Shared team interactions.

The architecture must already support human and bot participants through the same command interface.

Implement network synchronization only in this release.

## RELEASE 4 — EXPANDED GAME MODES

Potential features:

- Different map sizes.
- Alternative victory conditions.
- New event sets.
- Cooperative adventures.
- More competitive formats.
- Custom match settings.
- Different difficulty levels.
- More world combinations.

Do not fragment the game engine into separate incompatible implementations.

## RELEASE 5 — THE ADAPTIVE ADVENTURE PLATFORM

Explore advanced features:

- Procedurally composed adventure campaigns.
- Persistent world memory.
- More advanced world evolution.
- User-created world configurations.
- Event-pack customization.
- Additional languages.
- Advanced AI Game Master personalities.
- Seasonal content.
- Replay and match analysis.

These are future opportunities, not current requirements.

---

# 27. ARCHITECTURAL REQUIREMENTS FOR ROADMAP COMPATIBILITY

The most important engineering requirement is:

**Build only what the MVP needs, but never design the MVP in a way that prevents the roadmap.**

Implement these boundaries now.

## A. Data-driven graph

Do not hardcode map connections inside PixiJS components.

The graph must be represented as data.

Different maps must be loadable without changing the movement engine.

## B. Participant abstraction

Every participant must use the same legal game command interface.

A human and a bot differ in how decisions are generated, not in how the game engine processes them.

## C. Event catalog

Events must be data-driven.

The event engine should support adding categories and templates without rewriting turn processing.

## D. World adapter

World presentation must be separate from game mechanics.

A new biome should not require a new Game Engine.

## E. OpenUI contracts

OpenUI interfaces must receive structured data and return typed actions.

New interaction types must fit the existing integration architecture.

## F. Gemini provider boundary

Separate AI proposal generation from game validation.

Prompt versions and response schemas must be versioned.

## G. Persistence

Store sufficient state to resume and replay matches.

Avoid tying persistence to the current visual layout.

## H. Localization

Separate all game text from mechanics.

Support English and Spanish without duplicating the rule engine.

## I. Realtime readiness

The command and event model must be compatible with future network transport.

Do not build the multiplayer infrastructure during the MVP.

---

# 28. TESTING AND ACCEPTANCE

The QA agent must validate all core gameplay.

## Board tests

- All nodes have unique IDs.
- Every reachable node has a path to Finish.
- Every edge has a valid source and destination.
- Hidden edges are unusable until opened.
- Closed edges cannot be traversed.
- Accepted mutations preserve graph fairness.
- No player can become permanently trapped.

## Event tests

- Event categories are valid.
- Targets are correct.
- Effects are from the approved catalog.
- Costs are validated.
- Unavailable decisions are disabled.
- There is always a valid way to complete an interaction.
- Event repetition is controlled.
- No infinite reward loops exist.

## Movement tests

- Dice results are valid.
- Routes are legal.
- Movement budgets are respected.
- Players cannot repeat nodes during one move.
- Branching choices work.
- Finish stops movement immediately.
- Bot movement obeys the same rules.

## Solo tests

- One human and three bots play correctly.
- Team assignments are correct.
- Companion behavior supports the human.
- Rival bots cooperate.
- Turn order rotates correctly.
- World Shift happens after every complete cycle.
- Human victory exception works.
- Rival bots can win.

## OpenUI tests

- Event UI uses current game context.
- Team scope is displayed correctly.
- Actions correspond to server-approved choices.
- Invalid actions are rejected.
- Loading states work.
- Fallbacks work.
- Generated interactions are not merely static decorative components.

## Gemini tests

- Valid event proposal.
- Invalid effect ID.
- Invalid edge proposal.
- Unfair world change.
- Repetitive events.
- Timeout.
- Malformed JSON.
- Model unavailability.

## Persistence tests

- Save.
- Restore.
- Resume.
- Reconstruct board state.
- Restore event history.
- Avoid duplicate event execution.
- Apply migrations safely.

---

# 29. DEMO STRATEGY

The final hackathon demonstration should show a short but convincing gameplay sequence.

Recommended sequence:

1. Start a Solo match.
2. Show the four colored pawns and two teams.
3. Show the illustrated branching board.
4. Roll the die.
5. Select between two legal routes.
6. Land on a neutral node.
7. Reveal an adaptive event card.
8. Show OpenUI creating a contextual decision.
9. Make a decision affecting the human and teammate.
10. Discover a hidden connection.
11. Show the connection opening on the board.
12. Complete the cycle.
13. Trigger a Gemini-generated Major World Shift.
14. Show the new world condition.
15. Show how OpenUI presents its consequences.
16. Continue the match with changed opportunities.

The demo must show real interactions and real state changes.

Do not substitute prerecorded AI outputs for live functionality.

Use deterministic demo seeds for reproducibility, but preserve genuine Gemini and OpenUI generation.

---

# 30. FINAL EXECUTION INSTRUCTIONS

The Orchestrator must start with Phase 0.

Do not begin by generating assets or rewriting components.

First:

1. Establish a recoverable code checkpoint.
2. Audit the existing implementation.
3. Approve the new product direction.
4. Create the paper-style board and UI sketches.
5. Define the graph and event contracts.
6. Validate the PixiJS 2D foundation.
7. Implement the MVP incrementally.

Do not ask unnecessary clarification questions.

Use this document as the approved product specification.

Report the completion of each phase with:

- Completed deliverables.
- Files changed.
- Tests executed.
- Known defects.
- Architectural decisions.
- Roadmap compatibility assessment.
- Next dependencies.

No agent can declare a task complete because code was generated.

It must be integrated, runnable and tested.

Do not let the roadmap distract the fleet from the MVP.

Do not let the MVP create architectural limitations that force a future rewrite.

The desired final experience is:

**A beautiful illustrated adventure board where every landing can produce a new situation, players discover unexpected connections, teams make meaningful decisions, the world reacts to their actions, and OpenUI creates the interface through which the adventure unfolds.**

Rumpus is not a board with AI added to it.

**Rumpus is an adaptive game where the board, the events and the interface evolve together.**
