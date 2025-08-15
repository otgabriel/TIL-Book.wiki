# Операция сравнения в классе `Relational`

## Класс
`Relational`

## Функция
Если два верхних элемента стека равны, они заменяются флагом `True`.  
В противном случае оба элемента заменяются флагом `False`.

## Ввод/вывод
- **Вход:** два элемента стека
- **Выход:** один элемент стека (флаг `True` или `False`)

## Использование
Проверка условия перед ветвлением (branching).

## Код для Z80
```z80
POP HL        ; GET TOP
POP DE        ; GET 2ND
AND A         ; RESET CARRY
SBC HL, DE    ; TOP - 2ND
LD DE, 0      ; SET FLAG FALSE
JR NZ, PUSHIT ; IF NOT ZERO, PUSH FALSE
INC E         ; SET FLAG TRUE
PUSHIT: PUSH DE ; FLAG TO STACKWelcome to the TIL-Book wiki!
