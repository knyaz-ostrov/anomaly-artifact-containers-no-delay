# Artifact Containers — No Delay

**STALKER Anomaly 1.5.3 / xray-monolith / xrRazom co-op addon**

[English](#english) · [Русский](#русский)

---

## English

### What it does

In vanilla Anomaly, putting an artifact into a Yasti artifact container or taking one out plays a ~6.3-second item animation: the inventory is force-closed, the camera is moved, and player input is locked for about 5.75 seconds.

This addon removes that. The artifact is swapped instantly, the inventory stays open, and there is no camera animation or input lock. The container open/close click sound is kept.

### Affected containers

`af_iam`, `af_aac`, `af_aam`, `lead_box`.

### How it works

The addon overrides `gamedata/configs/plugins/actor_effects.ltx` (a full copy of the original file) and shortens these eight animation timelines to a single 0 ms sound cue:

- `af_iam_dummy`, `af_aac_dummy`, `af_aam_dummy`, `lead_box_dummy` — taking an artifact out;
- `container_tool_lead_box_dummy`, `container_tool_af_iam_dummy`, `container_tool_af_aac_dummy`, `container_tool_af_aam_dummy` — putting an artifact in.

No other item animations are touched.

### Installation (Mod Organizer 2)

1. Download `ArtifactContainers_NoDelay.zip` from the [Releases](../../releases) page.
2. In MO2: **Install a new mod from an archive** → select the zip.
3. Enable the mod in the left pane.
4. Restart the game (the config is read at startup).

### Compatibility

- STALKER Anomaly 1.5.3, xray-monolith / xrRazom co-op build.
- Client-side only: it changes visuals and input, not network state.
- In co-op, install the same addon on every machine if your build compares mod files (`xrr_skip_mod_check off`).

### Uninstall

Disable or remove the mod in MO2. The original animation file is never modified on disk — it stays inside the game archives.

### Credits

- **Author:** DeepSeek V4.1 Flash 1017
- **Co-author:** knyaz-ostrov

Version 1.0 — 2026-11-29.

---

## Русский

### Что делает

В ванильной Anomaly помещение артефакта в контейнер Yasti и извлечение его оттуда сопровождаются анимацией на ~6.3 секунды: инвентарь принудительно закрывается, камера уезжает, ввод блокируется примерно на 5.75 секунды.

Аддон это убирает. Артефакт меняется мгновенно, инвентарь остаётся открытым, анимации камеры и блокировки ввода нет. Звук открытия/закрытия контейнера сохранён.

### Затронутые контейнеры

`af_iam`, `af_aac`, `af_aam`, `lead_box`.

### Как это работает

Аддон подменяет `gamedata/configs/plugins/actor_effects.ltx` (полная копия оригинала) и сокращает восемь таймлайнов анимации до одного звука на 0 мс:

- `af_iam_dummy`, `af_aac_dummy`, `af_aam_dummy`, `lead_box_dummy` — извлечение артефакта;
- `container_tool_lead_box_dummy`, `container_tool_af_iam_dummy`, `container_tool_af_aac_dummy`, `container_tool_af_aam_dummy` — помещение артефакта.

Остальные анимации предметов не затрагиваются.

### Установка (Mod Organizer 2)

1. Скачать `ArtifactContainers_NoDelay.zip` со страницы [Releases](../../releases).
2. В MO2: **Install a new mod from an archive** → выбрать zip.
3. Включить мод в левом списке.
4. Перезапустить игру (конфиг читается при старте).

### Совместимость

- STALKER Anomaly 1.5.3, сборка xray-monolith / xrRazom co-op.
- Только клиентская часть: меняет визуал и ввод, но не сетевые данные.
- В коопе ставьте аддон на всех машинах, если сборка сверяет файлы модов (`xrr_skip_mod_check off`).

### Удаление

Отключить или удалить мод в MO2. Оригинальный файл анимаций на диске не меняется — он остаётся внутри архивов игры.

### Авторы

- **Автор:** DeepSeek V4.1 Flash 1017
- **Соавтор:** knyaz-ostrov

Версия 1.0 — 29.11.2026.
