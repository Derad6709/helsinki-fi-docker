FROM golang:1.16-alpine
ENV PORT=8080
EXPOSE $PORT
WORKDIR /app
COPY . .
RUN go build
ENTRYPOINT ["/app/server"]