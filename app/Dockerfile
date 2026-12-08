# The Dockerfile for the Go application
# Build the Docker image for the Go application
FROM golang:latest AS builder


# Set the working directory
WORKDIR /app

# Install packages
RUN apk upgrade --no-cache && apk add --no-cache bash bash-completion

# Copy the source Go file
COPY main.go .

# Build the Go application
RUN go build -o server main.go


FROM alpine:latest

# Set the working directory
WORKDIR /app

# Apply available security updates to the runtime packages
RUN apk upgrade --no-cache

# Copy the built Go application from the builder stage
COPY --from=builder /app/server .

# Expose the port
EXPOSE 8080

# Run the application
CMD ["./server"]