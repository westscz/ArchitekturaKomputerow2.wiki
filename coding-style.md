# Coding Style

## Wcięcia

Instrukcja kolumna 17 (4 tab)
Dane od kolumny 25  (6 tab)

```asm
_start:         movl    $rozmiar, %edx
                movl    $komunikat, %ecx
                movl    $STDOUT, %ebx
                movl    $WRITE, %eax
                int     $SYSCALL32
                movl    $EXIT, %eax
                int     $SYSCALL32
```

## Zmienne

Camel case

## Globalne

Upper case

## Komentarze

Tak dużo jak potrzeba, 49 kolumna