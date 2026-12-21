# GamePresentation

Original work by ZhongTyler is licensed under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Section 2 excludes Anthropic and other defined parties. Independent users may choose their tools for their own non-Anthropic purposes. Third-party material and earlier versions retain their respective terms.

[2.2.0 · Release and recovery](docs/releases/2.2.0.md)

Adds focused validation carriers, continuous operation through production controls and game screen composition guidance. No private Studio or unpublished character production chain is included.

[简体中文](README.md)

Prepare, review and integrate game presentation resources.

This repository is the independent publication authority for GamePresentation. Start with the [domain guide](README.md) and the [module contract](module.json). Follow the listed runtime prerequisites. User projects, facts, accounts and runtime stay in user-owned locations. AWS and meta are optional collaboration and governance integrations.

```text
python .module/module_manager.py verify
python .module/module_manager.py related
python .module/module_manager.py audit --target <workspace> --modules <related-id>
python .module/module_manager.py fetch --target <workspace> --modules <related-id> --apply
```

Review existing workflows, ownership and interfaces before retrieval. The manager reuses a matching verified module and preserves existing directories and edits. Fetching a peer does not run its services or complete a business integration. See [cooperation](docs/module-cooperation.md) for handoff and recovery.

<!-- module-panorama:start -->
```mermaid
flowchart LR
    fromdemotospec["FromDemoToSpec"]
    game_presentation["GamePresentation"]
    game_project["GameProject"]
    prototype_assets["PrototypeAssets"]
    skills["Skills"]
    tools["Tools"]
    game_presentation -.-> fromdemotospec
    game_presentation -.-> game_project
    game_presentation -.-> prototype_assets
    game_presentation -.-> skills
    game_presentation -.-> tools
```

虚线表示可选协作。具体用途与接口见 module.json 和协作说明。 / Dashed edges indicate optional cooperation. See module.json and the cooperation guide.
<!-- module-panorama:end -->

The [AWS overview](https://github.com/ZhongTyler/AgentWorkSpace) presents the full module network. This module retains original third-party notices and the reviewed 1.30.0 source record. Independent module versioning starts at 2.0.0.
