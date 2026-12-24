FROM golang:1.18-alpine AS builder
ENV GOSUMDB=off
ENV GOFLAGS=-mod=mod
WORKDIR /app
COPY go.mod .
RUN go get github.com/gin-gonic/gin@v1.8.1 && go mod tidy
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -ldflags '-extldflags "-static"'

FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/api-service /api-service
EXPOSE 8080
ENTRYPOINT ["/api-service"]

