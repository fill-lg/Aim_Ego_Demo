# Aim_Ego — обзор проекта

Aim_Ego — технический прототип шутера от первого лица на Unity и C#. Проект сосредоточен на отзывчивом Game Feel: движении в стиле Source Engine, камере без сглаживания ввода, плавных locomotion-анимациях, модульной настройке оружия и процедурных эффектах ViewModel.

Документация подготовлена по публичному репозиторию `fill-lg/Aim_Ego_Demo` и описывает фактическую структуру кода, включая текущие ограничения.

## Основные подсистемы

- **Ввод:** `PlayerInputHandler.cs` — единая точка чтения Unity Input System.
- **Движение:** `PlayerController.cs` — CharacterController, наземное ускорение, Air Strafing, прыжок и гравитация.
- **Камера:** `PlayerCamera.cs` — раздельные yaw/pitch, чувствительность мыши и визуальная отдача.
- **Анимации:** `PlayerAnimationController.cs` — передача скорости, grounded, прыжка и типа оружия в Animator.
- **Бой:** `PlayerShooting.cs` — слоты, hitscan, разброс, spray pattern, перезарядка, ADS, подбор и выброс.
- **Конфигурация оружия:** `WeaponConfig.cs` — ScriptableObject с параметрами конкретного оружия.
- **ViewModel:** `WeaponViewModel.cs` — sway, bob, kick, equip, ADS и процедурная перезарядка.
- **Эффекты:** `WeaponEffects.cs` и связанные компоненты — трассеры, вспышки, декали и частицы.
- **Здоровье и HUD:** `PlayerHealth.cs`, `Hitbox.cs`, `Hud.cs`.
- **Переиспользование объектов:** универсальный `ObjectPool<T>`.

## Технологии

Unity, C#, CharacterController, Unity Input System в Action-based режиме, Animator Controller, Blend Trees, Humanoid Rigging, ScriptableObject, uGUI и события C#.

## Карта документации

- `architecture.md` — модули, зависимости и события.
- `movement.md` — GroundMove, AirAccelerate, прыжок и текущее состояние приседания.
- `input-camera.md` — Input Actions, кэширование ввода и камера.
- `animation.md` — параметры Animator и процедурная ViewModel.
- `weapons.md` — конфиги, стрельба, слоты, ADS и взаимодействие.
- `effects-ui.md` — эффекты, пулинг, здоровье и HUD.

## Приоритеты сопровождения

При изменениях важно сохранять единую точку ввода, отделять физику от визуализации, выносить баланс оружия в `WeaponConfig`, проверять согласованность скорости и анимаций, а новые визуальные эффекты по возможности подключать через `WeaponEffects`, не перегружая расчёт попадания.
