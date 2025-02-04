# 📦 Configuration Overview
The plugin configuration is structured to manage multiple mystery boxes, each with unique items, commands, sounds, and rarities.  

Example Configuration:  
```
mystery_boxes:
  basic_box:
    name: "&aBasic Mystery Box"
    material: PLAYER_HEAD
    texture: "base64_texture_code_here"
    lore:
      - "&7Right-click to open!"
      - "&fContains common rewards."
      - "&6★ &eWorth: &a11.99k"
    sound: "minecraft:entity.player.levelup"
    rewards:
      common:
        chance: 50
        items:
          - "IRON_INGOT:10"
          - "GOLD_INGOT:5"
        command:
          - "give %player% diamond 1"
        message:
          - "tell %player% &7★ &fYou have received a &aCommon &freward! &7★"
      rare:
        chance: 30
        items:
          - "DIAMOND:2"
        command:
          - "give %player% minecraft:diamond_sword 1"
        message:
          - "tell %player% &7★ &fYou have received a &aRare &freward! &7★"
      epic:
        chance: 15
        items:
          - "DIAMOND:2"
          - "ANCIENT_DEBRIS:4"
        command:
          - "give %player% minecraft:netherite_sword 1"
          - "give %player% minecraft:netherite_helmet 1"
        message:
          - "tell %player% &7★ &fYou have received a &aEpic &freward! &7★"
      legendary:
        chance: 5
        items:
          - "DIAMOND_BLOCK:10"
          - "NETHERITE_INGOT:1"
        command:
          - "give %player% minecraft:shulker_box 1"
          - "eco add %player% 20000"
        give:
          legendary_crown_of_immortality:
            material: NETHERITE_HELMET
            amount: 1
            custom_model_data: 00001
            display:
              name: '§6✪ Legendary Crown of Immortality'
              lore:
                - '§eWorn by the eternal kings.'
                - '§6Grants near-invincibility to its bearer.'
            enchantments:
              - id: PROTECTION
                level: 5
              - id: UNBREAKING
                level: 4
              - id: MENDING
                level: 1
              - id: RESPIRATION
                level: 3
            tags:
              Unbreakable: true
              HideFlags: 4
        message:
          - "tell %player% &7★ &fYou have received a &aLegendary &freward! &7★"
```

# ⚙️ Configuration Breakdown

## 1. Mystery Box Settings

- `name`: The display name of the mystery box (supports color codes `&`).

- `material`: The Minecraft material used as the box item (e.g., `PLAYER_HEAD`).

- `texture`: Base64 texture code for custom player heads.

- `lore`: Description shown when hovering over the box.

- `sound`: Sound played when the box is opened.

## 2. Rewards

- `common`, `rare`, `epic`, `legendary`: Rarity tiers for rewards.

    - `chance`: Drop rate percentage for this tier.

    - `items`: List of items in the format `MATERIAL:AMOUNT` (e.g., `DIAMOND:2`).

    - `command`: Commands executed when the reward is won. Use `%player%` as a placeholder.

    - `message`: Message sent to the player upon receiving the reward.

## 3. Custom Items (`give` section)

- Allows detailed item customization:

- `material`: Base material (e.g., `NETHERITE_HELMET`).

- `amount`: Number of items given.

- `custom_model_data`: Custom model data for resource pack integration.

- `display`:

   - `name`: Custom name of the item.

   - `lore`: List of lore lines.

- `enchantments`:

   - `id`: Enchantment ID (e.g., `PROTECTION`).

   - `level`: Level of the enchantment.

- `tags`:

   - `Unbreakable`: Makes the item unbreakable (`true`/`false`).

   - `HideFlags`: Hides item attributes (use values like `4` to hide specific data).

# 🗂️ Commands

- **Command Format:**

    - Use `%player%` to dynamically insert the player's name.

    - Example: `give %player% diamond 1`

- **Compatible with:**

    - Vanilla commands (`/give`, `/eco`, etc.)

    - Plugin commands (e.g., `iagive`, `lp`, etc.)

# 📊 Reward Chance System

The `chance` field defines the probability (in %) for each rarity tier. The sum doesn't need to equal 100, as each chance is calculated individually.

Example:

- **Common**: 50%

- **Rare**: 30%

- **Epic**: 15%

- **Legendary**: 5%

# 📝 Placeholder Support

- `%player%`: Replaced with the player's name in commands and messages.

# ❓ Troubleshooting

- **Invalid Material Error**: Ensure material names are correct (`minecraft:` prefix is optional).

- **Command Not Working**: Verify plugin compatibility if using third-party commands.

- **Item Not Displaying Properly**: Check `custom_model_data` and resource pack compatibility.

# 💡 Credits

Developed by the Sky X Network Team.

If you encounter issues, feel free to submit them via GitHub Issues!