# dbd-roblox

Асимметричный хоррор-режим 1v5 для Roblox в духе Dead by Daylight и Район насилия (Violence District).

## Что уже готово (MVP)

- 3 команды: Spectators, Survivors, Killer
- - Лобби-плашки для смены команды
  - - Нормализация размеров модели игрока (R15-стандарт, скин сохраняется)
    - - Состояния здоровья: Healthy -> Injured -> Downed -> Hooked -> Dead
      - - Удар убийцы (ЛКМ, конус 90°, дистанция 6 studs)
        - - Паллета: Q уронить, оглушает убийцу на 2с; E сломать (killer)
          - - Крюк: E подобрать даунутого, нести, повесить; таймер смерти 60с
            - - Спасение с крюка: E рядом (survivor)
              - - F2 — дебаг-панель (admin only): спавн ботов, смена своей роли
                - - AssetSanitizer — скан вставленных ассетов на вирусы
                 
                  - ## Стек
                 
                  - - Roblox Studio + Luau
                    - - Team Create (совместная работа с нескольких ПК)
                      - - GitHub + ручной экспорт .rbxlx как снапшот (пока без Rojo)
                       
                        - ## Структура Place
                       
                        - ```
                          ReplicatedStorage/
                            Shared/Config
                            Modules/CharacterNormalizer, RoleService, HealthStates
                            Remotes/DebugRequest, RoleChanged, HealthChanged, Interact, Attack, DropPallet
                          ServerStorage/
                            Bots/DummyRig
                            AssetSanitizer
                          ServerScriptService/
                            Main, LobbyService, BotService, AttackService, PalletService, HookService
                          StarterPlayer/StarterPlayerScripts/
                            DebugPanel (F2), InputClient, HUD
                          Workspace/Map/
                            Floor, Lobby (3 pads), SpawnPoints, Hook, Pallets
                          Teams/
                            Spectators, Survivors, Killer
                          ```

                          ## Как тестить

                          1. Открыть плейс в Roblox Studio, Play.
                          2. 2. Встать на цветную плашку → сменить команду.
                             3. 3. **Killer**: ЛКМ — удар, E — pickup/hang/break.
                                4. 4. **Survivor**: Q — уронить паллету, E — спасение с крюка.
                                   5. 5. **F2** — дебаг-панель (только для `morv3xx`): спавн ботов, быстрая смена своей роли.
                                     
                                      6. ## TODO
                                     
                                      7. - Генераторы + Skill Check
                                         - - Окна (vault)
                                           - - Прогресс-бары для действий
                                             - - Второй убийца с уникальной способностью
                                               - - Матчмейкинг на 6 игроков
                                                 - - Выход через ворота / люк
                                                   - 
