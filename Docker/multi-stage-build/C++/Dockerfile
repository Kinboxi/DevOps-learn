FROM gcc:12 AS builder
WORKDIR /app
RUN apt-get update && apt-get install -y \
cmake \
make \
&& rm -rf /var/lib/apt/lists/*
COPY . .
RUN mkdir ./build && cd build && cmake .. && make

FROM debian:bullseye-slim
RUN apt-get update && apt-get install -y \
libstdc++6 \
&& rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/build/cpp_app /usr/local/bin/
CMD ["/usr/local/bin/cpp_app"]
