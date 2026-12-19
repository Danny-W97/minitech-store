# Frontend sklepu

Dokumentacja frontendu znajduje się w głównym podręczniku projektu:

- [General_Instruction.md — Frontend sklepu](../docs/General_Instruction.md#frontend-sklepu)

Ten plik pozostaje jako wskaźnik dla osób szukających README w katalogu frontendu.

Pamięć koszyka ma wspólny moduł ES używany przez sklep i szczegóły produktu (A42.4).
Serwuj pliki przez dotychczasowy serwer HTTP(S), np. `frontend-up` w CC.

Sklep/katalog oraz szczegóły produktu i zamówienia korzystają ze wspólnego modułu
transportu JSON. Przy dostarczaniu zmian uwzględnij `store-client.js` i wszystkie
zmienione skrypty/HTML (A42.8).

Faktury PDF korzystają z tego samego transportu i osobnego modułu cyklu pobierania (A42.9).

Widget czatu również używa modułów ES i wspólnego klienta HTTP, z niezależnym
kluczem rozmowy (A42.10).

Konwersja opcji i danych WebAuthn ma osobny moduł bez DOM (A42.11).
