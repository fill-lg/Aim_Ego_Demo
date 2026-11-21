# Система анимаций

Анимации разделены на locomotion персонажа и процедурную визуализацию оружия. За первую часть отвечает `PlayerAnimationController.cs`, за вторую — `WeaponViewModel.cs` и Animator конкретной ViewModel.

## PlayerAnimationController

Компонент требует `Animator` и получает ссылки на `PlayerController`, `PlayerInputHandler` и `PlayerShooting`. Идентификаторы параметров кэшируются через `Animator.StringToHash`, чтобы не выполнять поиск по строкам при каждом обновлении.

Используются параметры:

- `Speed` — нормализованная горизонтальная скорость;
- `isGrounded` — результат `PlayerController.IsGrounded()`;
- `WeaponType` — текущий числовой слот `PlayerShooting.CurrentSlot`;
- `Jump` — trigger при переходе из grounded в не-grounded;
- `isCrouching` — hash объявлен, но в текущем `PlayerAnimationController.Update()` не устанавливается.

## Скорость и Blend Trees

`UpdateMovementAnimations()` получает `GetHorizontalSpeed()`, делит её на `controller.walkSpeed`, ограничивает результат диапазоном 0–1 и записывает в `Speed`:

```text
normalizedSpeed = Clamp01(currentSpeed / walkSpeed)
```

Blend Trees в Animator Controller используют скорость для смешивания Idle, Walk и Run. Поэтому при изменении `walkSpeed` меняется и нормализация анимационного параметра. При появлении других режимов скорости необходимо отдельно проверить соответствие визуальных порогов фактическому движению.

## Прыжок и состояние земли

`isGrounded` обновляется каждый кадр. Trigger `Jump` устанавливается, когда на предыдущем кадре персонаж был на земле, а на текущем уже нет. Состояние `wasGroundedLastFrame` обновляется после обработки анимационных параметров.

## Тип оружия

Если назначен `PlayerShooting`, в целочисленный параметр `WeaponType` записывается `CurrentSlot`. Это позволяет Animator различать наборы состояний по активному слоту. Смена слота должна проверяться вместе с ViewModel и HUD.

## Humanoid Rigging

Проект использует Humanoid-совместимые анимации и retargeting. При замене модели или рига необходимо проверить все locomotion-клипы и переходы, а не только Idle.

## WeaponViewModel

`WeaponViewModel` отдельно реализует:

- equip-смещение и поворот;
- переход в ADS по `AimHeld` и параметрам `WeaponConfig`;
- sway от дельты мыши;
- процедурный bob от скорости и sprint;
- landing dip и strafe lean;
- восстановление kick;
- движение затвора и магазина;
- синхронную перезарядку по `ReloadProgress`;
- триггеры Animator `Reload`, `Switch` и `Fire`;
- процедурный melee swing.

Финальные локальные позиция и поворот собираются из базовой позы и перечисленных смещений. Это визуальный слой: он читает движение и стрельбу, но не рассчитывает hitscan, боеприпасы или урон.

## Текущее ограничение

Приседание отключено в `PlayerController`, а `IsCrouching()` возвращает `false`. Хотя связанные параметры присутствуют в коде анимаций и ViewModel, полноценный crouch-контур в текущем коммите не активен.
