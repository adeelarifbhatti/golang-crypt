# golang-crypt

A simple Caesar cipher implementation in Go. It shifts each character's ASCII value by +3 to encrypt, and by -3 to decrypt.

## How it works

- **Encryption**: Each character in the input string has its ASCII code incremented by 3, producing the ciphertext.
- **Decryption**: Each character in the ciphertext has its ASCII code decremented by 3, recovering the original plaintext.

## Project structure

```
golang-crypt/
├── main.go              # Entry point — prompts for input and calls encrypt/decrypt
├── cipher/
│   └── cipher.go        # Encryption logic
├── plaintext/
│   └── plaintext.go     # Decryption logic
└── go.mod
```

## Usage

### Run directly

```bash
go run main.go
```

You will be prompted to enter a string to encrypt, then a string to decrypt.

### Build

```bash
go build -o golang-crypt
./golang-crypt
```

### Run with Docker

```bash
docker run -it --rm -v $(pwd):/go/src/golang-crypt -w /go/src/golang-crypt golang go run main.go
```

## Requirements

- Go 1.21.4 or later
