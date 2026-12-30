# vt-protobuf

Protobuf и gRPC контракты для Vacancy Tracker. Сгенерированные Go-пакеты находятся в `gen/go`.

## Установка

```sh
go get github.com/Timurkazan99/vt-protobuf@latest
```

Пакеты можно импортировать по отдельности:

```go
import (
    gatewayv1 "github.com/Timurkazan99/vt-protobuf/gen/go/gateway/v1"
    applicationv1 "github.com/Timurkazan99/vt-protobuf/gen/go/application/v1"
    stagev1 "github.com/Timurkazan99/vt-protobuf/gen/go/stage/v1"
    statsv1 "github.com/Timurkazan99/vt-protobuf/gen/go/stats/v1"
    userv1 "github.com/Timurkazan99/vt-protobuf/gen/go/user/v1"
)
```

Чтобы установить изменения в другом проекте, сначала опубликуйте их в этом репозитории. Для фиксирования версии создайте Git-тег, например `v0.1.0`, и укажите его вместо `latest`.

## Генерация

Установите компилятор Protocol Buffers.

Локально установленный компилятор в `bin` можно вызвать командой `./bin/protoc`; цель `make -f MakeFile generate` автоматически добавляет `bin` в `PATH`. Каталоги `bin` и `include` не входят в репозиторий.

Для генерации также необходимы `protoc-gen-go` v1.36.6, `protoc-gen-go-grpc` v1.5.1 и `protoc-gen-grpc-gateway` v2.26.3. Установите плагины в каталог из `PATH`:

```sh
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.36.6
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.5.1
go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-grpc-gateway@v2.26.3
```

Стандартные HTTP-аннотации находятся в `proto/google/api`, поэтому корень импортов для protoc и IDE — каталог `proto`. После изменения контрактов запустите из корня репозитория:

```sh
export PATH="$(go env GOPATH)/bin:$PATH"
protoc -I proto \
  --go_out=. --go_opt=module=github.com/Timurkazan99/vt-protobuf \
  --go-grpc_out=. --go-grpc_opt=module=github.com/Timurkazan99/vt-protobuf \
  --grpc-gateway_out=. --grpc-gateway_opt=module=github.com/Timurkazan99/vt-protobuf \
  proto/*.proto
```


## Gateway

[proto/gateway.proto](proto/gateway.proto) объединяет RPC всех сервисов и задаёт HTTP/JSON-маршруты с помощью `google.api.http`. Сгенерированный пакет `gen/go/gateway/v1` содержит gRPC-интерфейс и обработчики grpc-gateway. Например, регистрация использует `POST /v1/users:register`, а получение заявки — `GET /v1/applications/{application_id}`.

Контракт описывает отдельный сервис `gateway.v1.Gateway`: его реализация должна делегировать вызовы соответствующим сервисам. Для HTTP зарегистрируйте её через `RegisterGatewayHandlerServer` или подключите gRPC-сервер через `RegisterGatewayHandlerFromEndpoint`. Аннотации задают маршруты, а не TLS: для HTTPS необходимо запустить HTTP-сервер с сертификатом и ключом либо завершать TLS на обратном прокси.

## Проверка перед коммитом

Для подключения общего Git-хука один раз выполните:

```sh
make -f MakeFile install-hooks
```

При коммите изменений в `proto/` или `gen/go/` хук запускает генерацию. Если получившийся код отличается от добавленного в индекс, коммит прерывается: проверьте результат, выполните `git add gen/go` и повторите коммит. Хук не добавляет файлы в индекс автоматически. Чтобы не перезаписать незастейдженные изменения, он требует сначала добавить в индекс изменения и новые файлы в этих каталогах. Для работы нужны `protoc`, плагины и `make`; настройка хуков локальна для каждого клона.
