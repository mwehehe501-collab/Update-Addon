# Update Addon for Minecraft Bedrock

## Version: 1.26.20

### Features
- ✅ Fully compatible with Minecraft Bedrock Edition 1.26.20
- ✅ Achievement-friendly (uses standard game achievements)
- ✅ Compatible with other add-ons
- ✅ Behavior pack with custom functions
- ✅ Resource pack support
- ✅ Custom entities support

### Structure
```
Update-Addon/
├── behavior_packs/
│   └── update-addon/
│       ├── manifest.json
│       ├── functions/
│       │   ├── load.mcfunction
│       │   └── tick.mcfunction
│       ├── entities/
│       │   └── custom_entity.json
│       └── loot_tables/
│           └── entity/player.json
├── resource_packs/
│   └── update-addon/
│       └── manifest.json
├── manifest.json
└── README.md
```

### Installation
1. Download the addon files
2. Place in your Minecraft Bedrock add-ons folder
3. Enable in world settings
4. Enjoy!

### Compatibility
- Works with other add-ons (non-conflicting UUIDs)
- Vanilla achievement support maintained
- No breaking changes to base game

### Development Notes
- Pack format: 34 (Bedrock 1.20.0+)
- Minimum engine version: 1.20.0
- Module separation: Behavior and Resource packs

## Contributing
Feel free to extend this addon with custom features!

## License
MIT
