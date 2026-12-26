# Rust 240 Devblog — индекс сурсов (MYRUST / OldRust)

> Дата сборки: 2026-12-26. Ссылки проверялись по открытым страницам.
> В этот репозиторий третьи сурсы не вендорятся: предыдущий коммит
> (`Remove rust/ third-party source`) убрал `rust/` именно из-за отсутствия
> лицензии. Здесь — только указатель, куда смотреть и что качать самому.

## Что такое «240 девблог»

- Rust Devblog **240**, дата — **11 February 2021**.
- MYRUST прямо говорит: «проект, созданный на базе 240 девблога» —
  https://myrust.ru/
- В запросах на серверные сборки 240 обычно указывают **протокол 2283**
  (сверяйся со своим клиентом, на ServerRust этот запрос висит открытым).
- Открытого исходника игры от Facepunch нет и не было. «Сурсы» на практике =
  (1) чистый клиент, из которого делается дамп, (2) чистый сервер,
  (3) дамп/оффсеты, (4) чужие базы (external/internal) на форумах.

## 1. Чистый клиент 240 (для дампа Assembly-CSharp / GameAssembly)

Скачивается со Steam через DepotDownloader при наличии аккаунта Steam с Rust.
Инструкция и таблицы манифестов: https://oxide-russia.ru/threads/8544/

| Параметр | Значение |
|---|---|
| AppID | `252490` |
| DepotID `252495` (исполняемые файлы) | manifest `8661263418347873708` |
| DepotID `252494` (модели/текстуры и пр.) | manifest `143761872410088606` |
| DepotDownloader | https://github.com/SteamRE/DepotDownloader/releases |

Из клиента нужны прежде всего:

```
RustClient_Data/il2cpp_data/Metadata/global-metadata.dat
GameAssembly.dll
```

### Готовый клиент MYRUST (пиратский лаунчер проекта)

- https://myrust.ru/MYRUST_LAUNCHER_Setup.exe (ссылка со страницы «Как начать играть»)

⚠️ Сторонний лаунчер. Не запускай на основной машине без проверки в песочнице/VM
и сканирования файла. Для дампа чище клиент из депотов выше, а не сборка проекта.

## 2. Чистый сервер 240 (RustDedicated)

Инструкция и таблицы манифестов: https://oxide-russia.ru/threads/8542/

| Параметр | Значение |
|---|---|
| AppID | `258550` |
| DepotID `258551` (исполняемые файлы) | manifest `5001838749379419875` |
| DepotID `258554` (модели/текстуры и пр.) | manifest `9207117747988768314` |

Оговорки по серверу:

- Чистый `RustDedicated` — это ещё не «готовый сервер под проект»:
  нужен Oxide именно под эту эпоху, часть сборок на форумах — пропатченные
  вручную, в открытом доступе стабильного варианта почти нет.
- Искать/спрашивать сборки: тема «240 Devblog» на ServerRust —
  https://server-rust.com.ua/threads/240-devblog.4442/
  и раздел сборок — https://server-rust.com.ua/forums/sborki-serverov.15/
- Обсуждение создания сервера на 240 (Spacewar/Steam, где брать сервер):
  https://oxide-russia.ru/threads/9410/

## 3. Дамп и оффсеты под 240

Для билда 2021 года нужен **классический** Il2CppDumper (Perfare) +
просмотр DummyDLL в dnSpy/ILSpy. Современные дамперы под Unity 6 / metadata
v39 (Rodroid и т.п.) для 240 не нужны и могут не подойти.

- Il2CppDumper (классический): https://github.com/Perfare/Il2CppDumper

На UnknownCheats есть живой тред именно с дампом 240 / OldRust, автор
просит подтвердить цепочки — считай значения **непроверенными**, перепроверяй
по своему `dump.cs`:

- https://www.unknowncheats.me/forum/rust/738149-help-offsets-decrypts.html

Там, в частности, публикуют:

```
BaseNetworkable: 0x2FF92B0 + 0x12F + 0xE0
MainCamera:      0x2FFA3F8 + 0x12F + 0xE0
GameObjectManager: 0x17C1F18 + 0x12F + 0xE0
TOD_Sky:         0x2FFB4A0
BasePlayer: playerFlags = 0x5F8, playerEyes = 0x600,
            playerInput = 0x4C8, playerInventory = 0x608, playerModel = 0x4A8,
            baseMovement = 0x4D0, clActiveItem = 0x570
PlayerInput: bodyAngles = 0x3C, headAngles = 0x58, recoilAngles = 0x64, viewDelta = 0x70
BaseProjectile: aimCone = 0x2D0, recoil = 0x2C0, primaryMagazine = 0x2A0,
            reloadTime = 0x298, projectileVelocityScale = 0x26C
Item: amount = 0x30, heldEntity = 0x98, uid = 0x28, itemDefinition = 0x20
ItemDefinition: itemid = 0x18, shortName = 0x20, displayName = 0x28
```

Отдельный тред «не совпадают оффсеты/дампы» по OldRust 240 (полезно как
список граблей: Il2CppDumper без нужного `global-metadata.dat` от той же
сборки даёт нули):

- https://www.unknowncheats.me/forum/rust/746178-help-oldrust-240-devblog-offsets-dumps-issue.html

### Универсальные (не под 240, а под текущие билды) дамперы — методология та же

- https://github.com/etr-dev/rust-data — TS-инструмент извлечения оффсетов
- https://github.com/peatreat/rust-offset-dumper — Rust crate, паттерн-скан
  `GameAssembly.dll` на этапе сборки, генерирует `offsets.rs` и decrypt-функции
- https://github.com/t3s-co/rustalkaddumper — пайплайн под современный Rust
  (Unity 6, metadata v39) — для 240 не применять

## 4. Чужие базы (external/internal) под девблоги

Это то, что обычно имеют в виду под «сурс чита на 240». Лежат на форумах,
авторство/лицензии у ликов — никакие, код внутри надо чистить и проверять:

- Подборка по тегу 240 на YouGame: https://yougame.biz/tags/240/
- Раздел «Исходники читов RUST»: https://yougame.biz/forums/1110/
- «External devblog source leak» (теги 236/240/246/261/266):
  https://yougame.biz/threads/372278/
- В том же разделе искать темы вида «240-286 External Base», «CrYstalize» —
  по тегу 240 выше.

⚠️ Любой скачанный архив оттуда: проверяй SHA/вирусы, не запускай бинарники
из чужих сборок, не вставляй в проект как есть — это пасты с чужими
оффсетами и часто с мусором/логами.

## 5. Что мне нужно от тебя для следующего шага

Скажи, какая ветка нужна, и соберём именно её (а не всё сразу):

1. **Клиент → дамп → `offsets.h`** под твой external/overlay в этом репо
   (пришли свой `GameAssembly.dll` + `global-metadata.dat` от сборки 240,
   либо подтверди оффсеты из треда выше — сделаю хедер и структуру чтения).
2. **Сервер 240 + Oxide** для своего проекта (подниму манифесты выше,
   проверю запуск чистого RustDedicated).
3. **База external с нуля** под Unity-overlay: EntityList/MainCamera/W2S —
   напишу свой каркас и подключу оффсеты из п. 3 после проверки.
