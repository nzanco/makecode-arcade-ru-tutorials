# Проба: расширения и функции

## Шаг 1

Проверка расширений. В панели блоков должен быть раздел «Status Bars».

1. Открой раздел «Status Bars».
2. Открой раздел «Спрайты» и найди блок `set mySprite data`.

```blocks
let mySprite = sprites.create(img`
    2 2 2 2
    2 2 2 2
    2 2 2 2
    2 2 2 2
`, SpriteKind.Player)
sprites.setDataNumber(mySprite, "hp", 3)
let bar = statusbars.create(20, 4, StatusBarKind.Health)
bar.attachToSprite(mySprite)
statusbars.onZero(StatusBarKind.Health, function (status) {
    status.spriteAttachedTo().destroy()
})
```

## Шаг 2

Проверка функций. Открой раздел «Функции» и нажми «Создать функцию…».

1. Добавь параметр «Число».
2. Нажми «Готово».

```blocks
function grow (n: number) {
    mySprite.x += n
}
let mySprite = sprites.create(img`
    2 2
    2 2
`, SpriteKind.Player)
grow(10)
```

```package
pxt-status-bar=github:jwunderl/pxt-status-bar#v0.4.2
arcade-sprite-data=github:microsoft/arcade-sprite-data#v0.2.1
```
