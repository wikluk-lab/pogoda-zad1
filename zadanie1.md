# Sprawozdanie Zadanie 1 - Wiktor Łuksik

## Dockerfile:
![Dockerfile](img/dockerfile.png)

## Budowanie obrazu: `docker build -t pogoda-zad1 .`
![Budowanie obrazu](img/build.png)

## Uruchomienie kontenera: `docker run -d -p 8080:8080 --name kontener-pogoda pogoda-zad1`
![Uruchomienie kontenera](img/run.png)

## Logi: `docker logs kontener-pogoda`
![Logi](img/logs.png)

## Rozmiar obrazu: `docker images | grep pogoda-zad1`
![Rozmiar obrazu](img/size.png)

## Liczba warstw: `docker history pogoda-zad1`
![Liczba warstw](img/layers.png)

## Działanie aplikacji:
![Działanie aplikacji](img/app.png)