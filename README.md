# Quizz – GitOps

Detta repository innehåller Kubernetes-manifest och konfiguration för
distributionen av Quizz-applikationen i OKD.

## Arkitektur

Applikationens källkod finns i ett separat repository.
GitHub Actions bygger containerimagen och publicerar den till
GitHub Container Registry (GHCR).

Argo CD övervakar detta repository och synkroniserar manifesten
med OKD-klustret.

## Kubernetes-resurser

- `Deployment` – hanterar applikationens pod och container.
- `Service` – ger intern nätverkskommunikation till applikationen.
- `Route` – exponerar applikationen externt i OKD.
- `ConfigMap` – innehåller applikationens icke-känsliga konfiguration.
- `PersistentVolumeClaim` – begär persistent lagring för applikationens data.

## Säkerhet

Känsliga värden hanteras separat och lagras inte i detta Git-repository.
