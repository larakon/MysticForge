# MysticForge (MFRG) - Arcane Essence Token

## 🔮 Overview

MysticForge is an enchanted fungible token infused with ancient magical properties. Governed by the phases of the lunar cycle, MFRG harnesses arcane energies through the Stacks blockchain, creating a mystical economy where wizards, sorcerers, and enchanters can trade magical essence.

## 🌙 Core Philosophy

The MysticForge operates in harmony with the **Lunar Cycles**, drawing power from celestial movements. Each moon phase represents a unique moment in the magical calendar, influencing spell casting, ritual timing, and the flow of arcane essence throughout the realm.

## ✨ Enchanted Features

### Lunar Cycle Synchronization
- Magic flows through discrete moon phases
- All enchantments aligned with celestial events
- Natural rhythm prevents magical overload

### Arcane Transfer Magic
- **Spell Recharge**: 10 moons between transfers
- Prevents mana exhaustion
- Maintains balance in the magical ecosystem

### Enchanted Vault System
- Seal essence behind magical barriers
- Time-locked enchantments
- Automatic unsealing at predetermined moon phase
- Perfect for long-term arcane accumulation

### Ritual Proposal Framework
- Community-driven magical ceremonies
- Time-gated participation through lunar phases
- Collective spellcasting governance

## 📊 Magical Economics

- **Token Name**: MysticForge
- **Symbol**: MFRG
- **Maximum Supply**: 99,000,000,000 MFRG
- **Arcane Authority**: GRAND-WIZARD

## 🪄 Enchanted Contract Functions

### Public Spells

#### `advance-lunar-cycle()`
Advances the moon to its next phase.
```clarity
(advance-lunar-cycle)
```

#### `arcane-transfer(amount, destination)`
Channel essence to another wielder with spell cooldown.
```clarity
(arcane-transfer u1000 'SP2WIZARD...)
```

#### `seal-in-enchanted-vault(essence-amount, seal-duration)`
Bind essence within an enchanted vault for specific moon phases.
```clarity
(seal-in-enchanted-vault u5000 u100)
```

#### `unseal-from-vault()`
Release essence when the breaking moon arrives.
```clarity
(unseal-from-vault)
```

#### `propose-arcane-ritual(ritual-scroll, preparation-period)`
Inscribe a new ritual into the magical archives.
```clarity
(propose-arcane-ritual "Summon Celestial Phoenix" u50)
```

#### `join-arcane-ritual(ritual-id)`
Add your magical energy to an ongoing ritual.
```clarity
(join-arcane-ritual u0)
```

### Divination Spells (Read-Only)

#### `get-lunar-cycle()`
Reveals the current moon phase number.
```clarity
(get-lunar-cycle)
```

## 🎓 Spellcasting Guide

### Prerequisites
- Stacks-compatible magical focus (wallet)
- Understanding of Clarity incantations
- Patience to wait for proper lunar alignments

### Ritual Preparation
```bash
clarinet contract summon mysticforge
```

### Enchantment Examples
```clarity
;; Check current moon phase
(contract-call? .mysticforge get-lunar-cycle)

;; Transfer essence (respecting recharge time)
(contract-call? .mysticforge arcane-transfer u1000 'SP2...)

;; Seal essence for 50 moons
(contract-call? .mysticforge seal-in-enchanted-vault u5000 u50)
```

## 🛡️ Mystical Error Codes

- `u100` - ERR-WIZARD-ONLY: Forbidden spell, Grand-Wizard access required
- `u101` - ERR-MANA-EXHAUSTED: Insufficient arcane essence
- `u102` - ERR-SPELL-RECHARGE: Cooldown period active
- `u111` - Enchanted vault not found in records
- `u112` - Breaking moon not yet risen
- `u113` - Ritual scroll missing from archives
- `u114` - Ritual casting window has closed

## 🌟 Mystical Applications

1. **Long-Term Enchantments**: Vault essence for future rituals
2. **Strategic Spellcasting**: Time transfers with lunar phases
3. **Collective Rituals**: Participate in community magic
4. **Arcane Research**: Study moon-based magical economics

## ⚠️ Magical Safeguards

- Spell cooldowns prevent mana burn
- Vault seals are absolute until proper moon phase
- Rituals have strict temporal boundaries
- Grand-Wizard authority cannot be transferred

## 🔮 Prophesied Enhancements

- Eclipse event bonuses
- Multi-element essence mixing
- Familiar companion NFT integration
- Cross-realm portal mechanics

## 📜 Ancient Texts

This grimoire is provided for those who seek to understand the mystical arts of blockchain sorcery.

## 🤝 Magical Circle

Wizards and enchanters are welcome to contribute new spells. Ensure all enchantments maintain the harmony of the lunar cycle system.

---

**Sacred Wisdom**: The moon's power flows through those who respect its rhythm. Cast your spells wisely, for the arcane energies remember all who wield them. 🌙✨🔮