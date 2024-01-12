![image](https://github.com/PIK23/skelp_internetowy/assets/131388374/85926606-144d-4d16-b225-78ae2885ca9f)



# Opis architektury
Cała aplikacja składa się z 5 większych komponentów, których diagram został przedstawiony powyżej, zaś opis poniżej.
* Baza danych

Cassandra działa na porcie 9042 i do niej są kierowane żądania z backendu. Jest ważna dla działania całej aplikacji ze względu na przechowywane informacje o produktach w Skelpie.
* Backend

Jest napisany w javie. Komunikuje się z bazą danych i jednocześnie z serwerem http, jest istotnym łącznikiem między nimi. Odpowiada za całą logikę aplikacji.
* Frontend

Napisany w Reakcie, buduje jednorazowo pliki statyczne, z których następnie korzysta serwer http.
* ngnix

Jest to serwer http, który korzysta ze zbudowanych plików przez frontend i komunikuje się z backendem. Jest to kluczowy element do interakcji z użytkownikiem, jak i do obsługi API backendu.
* keycloak

Jest serwer, który chodzi na osobnym dockerze i to on obsługuje sesje użytkowników. Dlatego też backend czasem odpytuje keycloaka o użytkownika czy ma sesje stworzoną i jak ma to dla niego zwraca id koszyka. 

