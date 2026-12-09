# Rebuild the upstream gosu helper with a patched Go toolchain.
FROM golang:1.27.4-alpine@sha256:0a5f7fe796599ff487605987432e7619ae45beeb2fba4c2ce0b907879932aebf AS gosu-builder
RUN apk add --no-cache git
RUN CGO_ENABLED=0 GOBIN=/out go install -trimpath github.com/tianon/gosu@6456aaa

# Keep PostgreSQL major version unchanged to preserve the data format.
FROM postgres:16-alpine
COPY --from=gosu-builder --chmod=0755 /out/gosu /usr/local/bin/gosu
RUN gosu nobody true
