# go-taillard

Solves Taillard flowshop scheduling instances in Go.

The permutation flowshop implementation lives in `pfsp/`, with the instance runner in `main.go`. It reads the standard Taillard benchmark format and computes a schedule for the configured instance.

## Run

```bash
go run .
```

The module targets Go 1.18 or newer.

## License

MIT
