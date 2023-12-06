![architecture](https://github.com/PIK23/skelp_internetowy/assets/150360383/35117936-70c6-4119-9496-d03645bef8bd)


# Opis architektury
Cała aplikacja składa się z 4 większych komponentów, których diagram został przedstawiony powyżej, zaś opis poniżej.
* Baza danych

Cassandra działa na porcie 9042 i do niej są kierowane żądania z backendu. Jest ważna dla działania całej aplikacji ze względu na przechowywane informacje o produktach w Skelpie.
* Backend

Jest napisany w javie. Komunikuje się z bazą danych i jednocześnie z serwerem http, jest istotnym łącznikiem między nimi. Odpowiada za całą logikę aplikacji.
* Frontend

Napisany w Reakcie, buduje jednorazowo pliki statyczne, z których następnie korzysta serwer http.
* ngnix

Jest to serwer http, który korzysta ze zbudowanych plików przez frontend i komunikuje się z backendem. Jest to kluczowy element do interakcji z użytkownikiem, jak i do obsługi API backendu.

