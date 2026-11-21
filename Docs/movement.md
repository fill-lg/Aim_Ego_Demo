# Система перемещения

Перемещение реализовано в `Assets/Scripts/PlayerController.cs` на основе `CharacterController`. Пивот персонажа находится у ног: `transform.position` обозначает точку под ногами, а центр капсулы пересчитывается от текущей высоты.

## Входное направление

`UpdateMovement()` читает `PlayerInputHandler.Move` и строит `wishDir` из `transform.right` и `transform.forward`. Вертикальная составляющая удаляется, направление нормализуется. `wishSpeed` зависит от величины ввода и выбранной скорости передвижения.

Значения по умолчанию в коде:

- `walkSpeed = 6.5` м/с;
- `crouchSpeed = 3.0` м/с;
- `groundAcceleration = 70`;
- `airAcceleration = 10`;
- `airSpeedCap = 0.8` м/с;
- `jumpHeight = 1.0` м;
- `gravity = -20` м/с².

Это значения полей по умолчанию; на конкретном prefab или в сцене Unity они могут быть переопределены в инспекторе.

## Наземное движение: GroundMove

На земле вызывается `GroundMove`. Целевая скорость равна `wishDir * wishSpeed`, а текущая горизонтальная скорость приближается к ней через:

```csharp
Vector3.MoveTowards(horizontalVelocity, target, groundAcceleration * Time.deltaTime)
```

Таким образом, реализация использует быстрое, но конечное ускорение, а не мгновенное присваивание скорости. Изменение `groundAcceleration` влияет на разгон и торможение, в том числе на ощущение counter-strafing.

## Воздушное движение: AirAccelerate

В воздухе вызывается `AirAccelerate`. Общая длина горизонтальной скорости напрямую не ограничивается. Вместо этого ограничивается проекция текущей скорости на `wishDir`:

1. `cappedWishSpeed = min(wishSpeed, airSpeedCap)`.
2. `currentSpeed = Dot(horizontalVelocity, wishDir)`.
3. `addSpeed = cappedWishSpeed - currentSpeed`.
4. При положительном `addSpeed` вычисляется `airAcceleration * wishSpeed * deltaTime`.
5. Прирост ограничивается оставшимся `addSpeed` и добавляется вдоль `wishDir`.

Такое ограничение проекции, а не общей скорости, позволяет Air Strafing увеличивать скорость при синхронном изменении направления взгляда и стрейфа.

## Проверка земли

`UpdateGround()` использует `Physics.CheckSphere` с `groundCheck`, `groundDistance` и `groundMask`, игнорируя триггеры. Если персонаж на земле и вертикальная скорость отрицательна, устанавливается небольшое прижатие `-2`.

## Прыжок и гравитация

При `JumpPressed` на земле вертикальная скорость вычисляется по формуле:

```text
verticalVelocity = sqrt(jumpHeight * -2 * gravity)
```

Затем на каждом кадре гравитация добавляется к вертикальной скорости. Финальное перемещение выполняется через `CharacterController.Move` с учётом `Time.deltaTime`.

## Приседание: текущее состояние

Код содержит `UpdateCrouch`, проверку потолка `IsCeilingBlocked`, плавное изменение высоты и режимы toggle/hold. Однако вызов `UpdateCrouch()` в `Update()` закомментирован, а `IsCrouching()` всегда возвращает `false`. Поэтому в текущем коммите приседание следует считать **отключённым**, несмотря на наличие параметров и вспомогательных методов.

## Высота камеры

`UpdateCameraHeight()` меняет только локальную Y-координату `cameraRoot`: высота глаз равна `currentHeight - eyeOffset`. Наклон камеры выполняется отдельно в `PlayerCamera`.

## Проверка изменений

После настройки движения нужно проверить GroundMove, AirAccelerate, прыжок, приземление, отсутствие столкновений с собственной геометрией, параметр Animator `Speed`, bob ViewModel и переходы между землёй и воздухом. При включении приседания отдельно проверяются высота капсулы, потолок, камера и анимации.
