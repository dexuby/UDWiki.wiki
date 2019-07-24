# Ultimate Drugs wiki

Welcome to the Ultimate Drugs wiki, please use the sidebar to navigate.

### Quick Start: config.yml
    block-shutdown-save: <True/False> (Optional) (Default: False)
    npc-dealers: (Optional)
      '<NPC ID>':
        type: <SELL/BUY>
    vanilla: (Optional)
      auto-replant:
        enabled: <True/False> (Optional) (Default: False)
        blacklist: (Optional)
        - '<Material>'
        - ...
      drops:
        '1':
          type: <BLOCK/MOB>
          permission: <Permission>
          override-drops: <True/False> (Optional) (Default: False)
          override-exp: <True/False> (Optional) (Default: False)
          blocks: (Only if BLOCK)
            '1':
              type: '<Material>'
              data:
              - '<Block Data Segment>'
              - ...
          entity-types: (Only if MOB)
          - '<Entity Type>'
          - ...
          drops:
            '1':
              item:
                type: '<Material>'
                amount: <Amount> (Optional)
                durability: <Durability> (Optional)
                unbreakable: <True/False> (Optional)
                flags: (Optional)
                - '<Item Flag>'
                - ...
                skull-texture: <Encoded Skin Texture> (Optional)
                enchantments: (Optional)
                - '<Name>:<Level>'
                - ...
                potion-effects: (Optional)
                - '<Name>:<Duration>:<Amplifier>'
                - ...
                display-name: '<Display Name>' (Optional)
                lore: (Optional)
                - '<Lore Line>'
                - ...
              min-amount: <Minimum Amount> (Optional) (Default: 1)
              max-amount: <Maximum Amount> (Optional) (Default: 1)
              drop-chance: <Drop Chance> (Optional) (Default: 100.0)
    fertilizers: (Optional)
      '<Fertilizer Id>':
        item:
          type: '<Material>'
          amount: <Amount> (Optional)
          durability: <Durability> (Optional)
          unbreakable: <True/False> (Optional)
          flags: (Optional)
          - '<Item Flag>'
          - ...
          skull-texture: <Encoded Skin Texture> (Optional)
          enchantments: (Optional)
          - '<Name>:<Level>'
          - ...
          potion-effects: (Optional)
          - '<Name>:<Duration>:<Amplifier>'
          - ...
          display-name: '<Display Name>' (Optional)
          lore: (Optional)
          - '<Lore Line>'
          - ...
      grow-amount: <Bonus Grow Time> (In Seconds)
      drug-ids:
      - '<Drug Id>'
      - ...

### Quick Start: File Configuration
    id: '<Drug Id>'
    legal: <True/False> (Optional) (Default: False)
    sell-price: <Sell Price> (Optional) (Default: 0.0)
    buy-price: <Buy Price> (Optional) (Default: 0.0)
    effect-duration: <Duration> (Optional) (Default: 20) (In Ticks)
    item:
      type: '<Material>'
      amount: <Amount> (Optional)
      durability: <Durability> (Optional)
      unbreakable: <True/False> (Optional)
      flags: (Optional)
      - '<Item Flag>'
      - ...
      skull-texture: <Encoded Skin Texture> (Optional)
      enchantments: (Optional)
      - '<Name>:<Level>'
      - ...
      potion-effects: (Optional)
      - '<Name>:<Duration>:<Amplifier>'
      - ...
      display-name: '<Display Name>' (Optional)
      lore: (Optional)
      - '<Lore Line>'
      - ...
    consume-conditions:
      sneak-required: <True/False> (Optional) (Default: False)
      disabled-world-list: (Optional)
      - '<World Name>'
      - ...
      disabled-region-list: (Optional)
      - '<Region Id>'
      - ...
      required-item-list: (Optional)
        '1':
          item:
            type: '<Material>'
            amount: <Amount> (Optional)
            durability: <Durability> (Optional)
            unbreakable: <True/False> (Optional)
            flags: (Optional)
            - '<Item Flag>'
            - ...
            skull-texture: <Encoded Skin Texture> (Optional)
            enchantments: (Optional)
            - '<Name>:<Level>'
            - ...
            potion-effects: (Optional)
            - '<Name>:<Duration>:<Amplifier>'
            - ...
            display-name: '<Display Name>' (Optional)
            lore: (Optional)
            - '<Lore Line>'
            - ...
          damage-on-consume: <True/False> (Optional) (Default: False)
          remove-on-consume: <True/False> (Optional) (Default: False)
    consume-actions:
      '1':
        type: '<CHAT_MESSAGE/COMMAND/PARTICLE_EFFECT/POTION_EFFECT/SOUND_EFFECT>'
        delay: <Delay> (Optional) (In Ticks)
        chance: <Trigger Chance> (Optional) (Default: 100.0)

        chat-message: '<Message>' (Only if CHAT_MESSAGE)

        command: '<Command>' (Only if COMMAND)

        particle: '<Name>' (Only if PARTICLE_EFFECT)
        count: <Particle Count> (Optional) (Default: 1) (Only if PARTICLE_EFFECT)
        direction-multiplier: <Multiplier> (Optional) (Default: 1.0) (Only if PARTICLE_EFFECT)
        offset-x: <Offset> (Optional) (Default: 0.0) (Only if PARTICLE_EFFECT)
        offset-y: <Offset> (Optional) (Default: 0.0) (Only if PARTICLE_EFFECT)
        offset-z: <Offset> (Optional) (Default: 0.0) (Only if PARTICLE_EFFECT)
        extra: <Value> (Optional) (Default: 1.0) (Only if PARTICLE_EFFECT)

        potion: '<Name>' (Only if POTION_EFFECT)
        duration: <Duration> (Optional) (Default: 20) (In Ticks) (Only if POTION_EFFECT)
        amplifier: <Amplifier> (Optional) (Default: 0) (Only if POTION_EFFECT)
        ambient: <True/False> (Optional) (Default: False) (Only if POTION_EFFECT)
        particles: <True/False> (Optional) (Default: False) (Only if POTION_EFFECT)

        sound: '<Name>' (Only if SOUND_EFFECT)
        volume: <Volume> (Optional) (Default: 1.0) (Only if SOUND_EFFECT)
        pitch: <Pitch> (Optional) (Default: 1.0) (Only if SOUND_EFFECT)