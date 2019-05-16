# Funkcje w ASM

## Wywolanie funkcji

Funkcje wywołujemy za pomocą instrukcji _call_. Dzięki temu na stos trafi adres do którego funkcja ma wrócić po wykonaniu działania (w przeciwności do instrukcji _jmp_ która tego nie zapewnia). Jeżeli nasza funkcja potrzebuje jakieś wartości wejściowe, należy je tutaj wprowadzić przed wywołaniem funkcji w kolejności odwrotnej. W tym przykładzie funkcja na wejście przyjmuje liczbę (spod %eax), oraz adres bufora (spod \$out). Jeżeli nasza funkcja zwraca jakąś wartość, należy ją po wykonaniu funkcji pobrać ze stosu. Działanie na wartościach globalnych jest raczej niemiło widziane. Dobrze widziane jest także sprzątanie po funkcji (pop wszystkich wartości jakie wprowadzono co jest wygodniejsze, bądź nadpisanie ich w pamięci zerami).

```asm
 push $out
 push %eax
 call funkcja
 pop %eax
 pop %ebx
```

## Konstrukcja funkcji

W funkcji na początku i na końcu należy zawsze wykonać operacje na rejestrach stosu. Następnie jeżeli nasza funkcja przyjmuje zmienne, należy je pobrać ze stosu. Zaczynamy od pozycji 8, ponieważ na pozycji 4 jest wartość rejestru %ebp, a na pozycji 0 adres powrotu z funkcji. Patrząc na przykład z góry, do rejestru %eax przypisujemy wartość spod %eax, a do %ebx adres bufora. Jeżeli po wykonaniu funkcji nasza funkcja coś zwraca, należy zwracaną wartość przenieść na stos, zaczynając od pozycji 8.

```nasm
funkcja:
 push %ebp
 mov %esp, %ebp

 mov 8(%ebp), %eax
 mov 12(%ebp), %ebx

#kod funkcji

 mov %eax, 8(%ebp)

 mov %ebp, %esp
 pop %ebp
 ret
```
