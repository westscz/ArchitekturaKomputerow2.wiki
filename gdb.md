# GDB - GNU Project Debugger

## Komendy

Komendy w **GDB** można używać w wersjach skróconych co na tym krótkim spisie oznaczono pogrubieniem.

### Komendy podstawowe

- **r**un
- **b**reak - Ustawia tzw. breakpoint w wybranym miejscu. Wykorzystuje do tego nr lini, etykiete bądź nazwe funkcji.
- clear - Usuwa poprzednio założony breakpoint
- **s**tep - Robi kolejny krok przechodząc do następnej linii
- **c**ontinue - Wznawia działanie programu

### Komendy do wyświetlanie informacjii

- **p**rint \$reg - wyświetla wartość spod rejestru %reg. Wartość można formatować, do tego celu należy skorzystać z komendy **p**rint/f, gdzie f jest znakiem formatu (o - oct, d - dec, x - hex, c - char, f - float, t - binary)
- **disp**lay \$reg - wyświetla wartość spod rejestru przy każdym breakpointcie
- **i**nfo **r**eg - Informacje o wszystkich rejestrach
- **i**nfo **b**reakpoints - Informacje o wszystkich ustawionych breakpointach

## Uruchamianie GDB z predefiniowanymi funkcjami

Jeżeli co chwilę uruchamiacie GDB ustawiając te same breakpointy, bądź sprawdzacie ciągle te same informacje, to możecie to zautomatyzować uruchamiając narzędzie gdb z listą komend za pomocą

    gdb -x gdb_command_list executable_program

Komendy wpisane bezpośrednio w pliku zostaną uruchomione automatycznie

```gdb
b 10
b 64 if $esi>2
```

Można także definiować własne funkcje. Dla przykładu posłużą mi dwie funkcje. Pierwsza z nich _io_ wyświetla pierwsze 10 wartości buforów in oraz out, druga _krok_ wykonuje krok i wyświetla wartości rejestrów %eax oraz %ebx

```asm
def io
 x /10cb &in
 x /10cb &out
end

def krok
 s
 print $eax
 print $ebx
end
```

---

Literatura

- https://sourceware.org/gdb/current/onlinedocs/gdb/
