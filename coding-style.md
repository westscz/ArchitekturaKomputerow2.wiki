# Coding Style

## Wcięcia

```asm
label:          inst    $var1, %reg             // comment
```

Labelka: kolumna 0 (0 tab)
Instrukcja: kolumna 17 (4 tab)
Dane: kolumna 25 (6 tab)
Komentarz: kolumna 49 (12 tab)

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

---

Literatura

- http://www.sourceformat.com/standard/asm-coding-standard-assembly-7.htm
- http://www.sourceformat.com/pdf/asm-coding-standard-hyde.pdf
- http://www.sourceformat.com/pdf/asm-coding-standard-brown.pdf
- http://www.sourceformat.com/pdf/asm-coding-standard-cady.pdf
- https://blog.klauspost.com/asmfmt-assembler-formatter/
- https://github.com/klauspost/asmfmt#formatting