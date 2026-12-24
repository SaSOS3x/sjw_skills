# sjw_skills 0.5.0 — различия с оригиналом

## Итог: изменений кода нет

Проверены jar и декомпилированные исходники `sjw_skills-0.5.0+mc1.21.1.jar`
(SHA-256 — см. `tools/work/addon-patches/reports/jar-audit.json`). В 0.5.0:

- реальный функционал — прицеливание/зум мушкета (`MusketAim*`, keybinds, клиентские
  обработчики);
- классы `com.mamoru.sjwskills.stealth.StealthDetection` / `StealthPolicy` существуют, но
  **не используются** ни одним классом мода (поиск по ссылкам показывает только собственные
  файлы; в `neoforge.mods.toml` нет зависимостей от них);
- backstab/stealth-крит, осведомлённость и направление удара находятся в `sj_mamoru_addon`
  (`dev`, `StealthCritCooldownManagerMixin`, `GuardBreakCrit`, `StealthMultipliers`); `sjw_skills`
  в этой цепочке не участвует. В `sengoku-jidai-neoforge` (`mamoru`) backstab-изменений нет.

Поэтому `sjw_skills` не патчился: backstab остаётся в `sj_mamoru_addon` (см.
`DIFFS/sj-mamoru-addon/`); в оригинальном sengoku backstab-изменений нет. Если хочется, чтобы
`StealthDetection`/`StealthPolicy` стали частью боевой системы, это отдельная задача:
их нужно подключить к `sj_mamoru_addon`/оригиналу и добавить зависимость в `neoforge.mods.toml`.

## Отличие от оригинала

Нет (код не изменялся). Этот файл — только фиксация результата аудита, чтобы при создании
репозитория `sjw-skills` было понятно, почему в нём нет коммита с исправлением.
