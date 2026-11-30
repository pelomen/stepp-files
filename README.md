# stepp-files

Раздача SteppClient: лоадер, клиент и подписанный манифест версий.

- `stepp-loader.exe` — лоадер (устанавливает Java 21, Minecraft 1.21.11, Fabric, Fabric API и клиент SteppClient)
- `step-client-1.0.0.jar` — клиент (Fabric-мод `stepp`, требует fabric-api)
- `manifest.json` — подписанный манифест (ECDSA P-256); лоадер проверяет подпись своим зашитым ключом

Лоадер читает `https://github.com/pelomen/stepp-files/releases/latest/download/manifest.json`.
Подмена любого файла ломает подпись — обновляйте манифест через `--writesign` приватным ключом (ключи не публиковать).
