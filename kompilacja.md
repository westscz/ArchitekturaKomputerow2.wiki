# Kompilacja i konsolidacja

Do stworzenia pliku wynikowego potrzebujemy dwóch komendy

```bash
as -g -o prog.o prog.s
ld -o prog prog.o
```

Pierwszy z nich to **kompilator**. Tworzy on plik wynikowy _prog.out_, flaga -g jest potrzebna aby wygenerować tablice dla narzędzia _gdb_.
Drugi z nich to **konsolidator**. Tworzy on plik wynikowy _prog_ który możemy uruchomić następnie za pomocą komendy

    ./prog

W przypadku gdy pracujemy na maszynie 64 bitowej a pracujemy na rejestrach 32 bitowych i chcemy korzystać ze stosu, program należy skompilować wykorzystując specjalne flagi

    as -g -o prog.o prog.s --32
    ld -o prog prog.o -m elf_i386

## Typowe błędy przy kompilacji
