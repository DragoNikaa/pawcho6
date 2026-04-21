## Utworzenie repozytorium
Utworzenie publicznego repozytorium na **GitHub** o nazwie *pawcho6*, wykorzystując klienta CLI w postaci programu **gh**:
```
gh repo create
? What would you like to do? Create a new repository on github.com from scratch
? Repository name pawcho6
? Description Dockerized Spring Boot web application with multi-stage builds, nginx frontend server, SSH access, and ghcr publishing.
? Visibility Public
? Would you like to add a README file? No
? Would you like to add a license? Yes
? Choose a license MIT License
? This will create "pawcho6" as a public repository on github.com. Continue? Yes
✓ Created repository DragoNikaa/pawcho6 on github.com
  https://github.com/DragoNikaa/pawcho6
? Clone the new repository locally? Yes
Cloning into 'pawcho6'...
```

Powiązanie utworzonego repozytorium z katalogiem zawierającym rozwiązanie zadania obowiązkowego z lab. 5:
```
cd pawcho6
cp -r ../../2_wieloetapowe_budowanie_obrazow/* .
git add .
git commit -m "feat: add lab 5 task"
git push
```

## Modyfikacja pliku Dockerfile
Modyfikacja pliku [Dockerfile](Dockerfile) z rozwiązania lab. 5 polegała na:
- zmianie roli na frontend dla silnika **BuildKit**,
- pobieraniu zawartości repozytorium *pawcho6* za pomocą protokołu **SSH** zamiast kopiowania lokalnych plików.
<br><br>
## Budowa obrazu
Zbudowanie obrazu o nazwie *lab6* z określeniem wersji aplikacji (w przypadku pominięcia zostanie użyta wartość domyślna):
```
docker build --ssh default -t lab6 --build-arg VERSION=6.6.6 .
```
```
[+] Building 74.4s (18/18) FINISHED                                                                                      docker:default
 => [internal] load build definition from Dockerfile                                                                               0.0s
 => => transferring dockerfile: 2.44kB                                                                                             0.0s
 => resolve image config for docker-image://docker.io/docker/dockerfile:1.0.0-experimental                                         0.3s
 => CACHED docker-image://docker.io/docker/dockerfile:1.0.0-experimental@sha256:d2d402b6fa1dae752f8c688d72066a912d7042cc1727213f7  0.0s
 => => resolve docker.io/docker/dockerfile:1.0.0-experimental@sha256:d2d402b6fa1dae752f8c688d72066a912d7042cc1727213f7990cdb57f60  0.0s
 => [internal] load build definition from Dockerfile                                                                               0.0s
 => => transferring dockerfile: 32B                                                                                                0.0s
 => [internal] load .dockerignore                                                                                                  0.0s
 => => transferring context: 2B                                                                                                    0.0s
 => [internal] load metadata for docker.io/library/nginx:1.29.8-alpine                                                             0.2s
 => [internal] load build context                                                                                                  0.0s
 => => transferring context: 59B                                                                                                   0.0s
 => CACHED [internal] helper image for file operations                                                                             0.0s
 => => resolve docker.io/docker/dockerfile-copy:v0.1.9@sha256:e8f159d3f00786604b93c675ee2783f8dc194bb565e61ca5788f6a6e9d304061     0.0s
 => CACHED [stage-1 1/5] FROM docker.io/library/nginx:1.29.8-alpine@sha256:5616878291a2eed594aee8db4dade5878cf7edcb475e59193904b1  0.0s
 => => resolve docker.io/library/nginx:1.29.8-alpine@sha256:5616878291a2eed594aee8db4dade5878cf7edcb475e59193904b198d9b830de       0.0s
 => [build 1/4] ADD alpine-minirootfs-3.23.3-x86_64.tar /                                                                          0.2s
 => [build 2/4] RUN apk add --no-cache openssh-client git openjdk17 gradle &&  mkdir -p -m 0600 ~/.ssh &&  ssh-keyscan github.co  36.1s
 => [build 3/4] RUN --mount=type=ssh git clone git@github.com:DragoNikaa/pawcho6.git .                                             3.1s
 => [build 4/4] RUN gradle clean bootJar                                                                                          21.9s
 => [stage-1 2/5] COPY --from=build /usr/app/entrypoint.sh .                                                                       0.1s
 => [stage-1 3/5] COPY --from=build /usr/app/nginx.conf /etc/nginx/nginx.conf                                                      0.1s
 => [stage-1 4/5] COPY --from=build /usr/app/web/build/libs/*.jar webapp.jar                                                       0.2s
 => [stage-1 5/5] RUN apk add --no-cache openjdk17-jre &&  chmod +x entrypoint.sh                                                  5.0s
 => exporting to image                                                                                                             6.1s
 => => exporting layers                                                                                                            4.7s
 => => exporting manifest sha256:0dde7460436220eb0db60287c8acf264c5744099d9fee977c888947102dcf4e2                                  0.0s
 => => exporting config sha256:8886cb5aa8237927a9c5aad65c88955c84c1a69d5ecbf843d40b93788d86631a                                    0.0s
 => => exporting attestation manifest sha256:ada7265d592effa0d95d5aae5640f0cce02c3ceae3b33394b2c61287eb6eee37                      0.0s
 => => exporting manifest list sha256:c29cbc0ea3acec8a24f4c9fe5fc789e72380cd1942e240f4cf7767b14ec325cf                             0.0s
 => => naming to docker.io/library/lab6:latest                                                                                     0.0s
 => => unpacking to docker.io/library/lab6:latest                                                                                  1.2s
```

## Przesłanie obrazu do repozytorium na GitHub
Otagowanie obrazu:
```
docker tag lab6 ghcr.io/dragonikaa/pawcho6:lab6
```
Przesłanie obrazu do repozytorium:
```
docker push ghcr.io/dragonikaa/pawcho6:lab6
```
Obraz jest dostępny w repozytorium pod adresem:<br>
https://github.com/DragoNikaa/pawcho6/pkgs/container/pawcho6

Widoczność obrazu została zmieniona na publiczną w ustawieniach, a repozytorium obrazów zostało powiązane z utworzonym na początku zadania repozytorium **Git** o nazwie *pawcho6*. 