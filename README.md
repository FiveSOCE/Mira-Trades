# ValkyriaTrades

Secure escrowed player-to-player item and Vault-money trading for the Mira suite.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraTrades_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Trades/releases/download/dev-1.18.2/MiraTrades_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaTrades_1.21.11-26.3.jar` | [Download modern JAR](https://github.com/FiveSOCE/Valkyria-Trades/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaTrades_1.21.11-26.3.jar) |

**Build status:** Modern build passed ([CI run 46888493286](https://github.com/FiveSOCE/Valkyria-Trades/actions/runs/46888493286)), source `03a1b1a451d9c17d0b2c94bf5e8f7604bdc48057`. Published JAR SHA-256: `43dd57665d614419c011781e3d4e648daa22b31a9572c8af6c7364dda2fa38f8`. In-game testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Trades/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Trades) · [All releases](https://github.com/FiveSOCE/Valkyria-Trades/releases)

## Requirements

- Paper 1.21.11 through 26.2
- Java 21
- MiraCore 0.3.0+
- Vault
- a Vault-compatible economy provider

## Secure Trading

Trade items are placed into a shared escrow inventory rather than copied or tracked only by display metadata.

A trade supports:

- item offers from both players
- Vault money offers from both players
- independent confirmation from both players
- final countdown once both sides confirm
- automatic confirmation reset whenever an offer changes
- cancellation when either player closes the trade
- cancellation/recovery if either player disconnects
- inventory-capacity validation before delivery
- Vault balance validation immediately before completion
- persistent emergency returns when items cannot be returned immediately

Trade completion is deliberately transactional. Both sides are validated before the exchange commits, and escrowed items are not intentionally consumed when a trade fails.

## Money Offers

The dedicated money-offer GUI provides configurable increment/decrement buttons, clear-offer controls and a maximum available balance option.

Money is not withdrawn simply because it is offered. Vault transactions occur only when the final trade completes successfully.

## Trade Request Privacy

Players can disable or re-enable incoming trade requests with:

```text
/trade toggle
```

The preference persists in:

```text
plugins/MiraTrades/settings.yml
```

## Commands

| Command | Permission | Purpose |
| --- | --- | --- |
| `/trade <player>` | `miratrades.use` | Sends a trade request. |
| `/trade accept <player>` | `miratrades.use` | Accepts a pending request. |
| `/trade deny [player]` | `miratrades.use` | Denies one or all pending requests. |
| `/trade cancel` | `miratrades.use` | Cancels the active trade and safely returns escrow. |
| `/trade toggle` | `miratrades.use` | Enables/disables incoming requests. |

## Permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `miratrades.use` | Everyone | Normal MiraTrades use. |

## Data Files

```text
config.yml   - request expiry, countdown and money button values
settings.yml - persistent per-player trade request preference
returns.yml  - emergency escrow-return queue
```

## MiraCore Integration

Trade start, completion and cancellation are recorded through MiraCore's shared audit service.


## Dependencies and installation

- **Required:** MiraCore, Vault; matching Paper version and Java runtime.
- **Optional integrations:** None declared.
- Back up plugin data, remove old JARs, and restart after installing the appropriate release.

## Modern installation

Fresh Valkyria data directory; no automatic legacy data import. Legacy Java integration contracts and permission nodes remain available during the coordinated rebrand. Never install both plugin JARs.
