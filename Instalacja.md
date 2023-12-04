# Instalacja

Aplikacja przewiduje system linux:

w przypadku dystrybucji opartych o Ubuntu, należy zainstalować `nodejs` z alternatywnego źródła, ponieważ domyślna wersja jest zbyt stara (wymagana jest wersja>`14`:
```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl gnupg
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_20.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
sudo apt-get update && sudo apt-get install nodejs -y
```

```bash
sudo apt install docker docker-buildx docker-compose openjdk-17-jdk
git clone https://github.com/PIK23/skelp_internetowy.git && cd skelp_internetowy
./build.sh
```

# Uruchomienie
Będąc w folderze `skelp_internetowy`:
```bash
sudo systemctl start docker
sudo docker-compose up
```
W sieci lokalnej na porcie `8080` pojawi się strona sklepu