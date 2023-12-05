![architecture](https://github.com/PIK23/skelp_internetowy/assets/150360383/35117936-70c6-4119-9496-d03645bef8bd)


# Opis architektury
* Baza danych

Cassandra działa na porcie 9042 i do niej są kierowane żądania z backendu
* Backend

Jest napisany w javie i komunikuje się z bazą danych i jednocześnie z serwerem http.
* Frontend

Napisany w Reactcie, buduje jednorazowo pliki statyczne, z których następnie korzysta serwer http.
* ngnix

Jest to serwer http, który korzysta ze zbudowanych plików przez frontend i komunikuje się z backendem.

