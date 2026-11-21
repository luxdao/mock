<p align="center"><img src=".github/hero.svg" alt="mock" width="880"></p>

# Lux Mock Library

[![Open in Hanzo](https://hanzo.app/badges/open-in-hanzo.svg)](https://hanzo.app/dev/open?repo=github.com/luxfi/mock&ref=main&action=open) [![Edit with Hanzo](https://hanzo.app/badges/edit-with-hanzo.svg)](https://hanzo.app/dev/open?repo=github.com/luxfi/mock&ref=main&action=edit) [![Deploy with Hanzo](https://hanzo.app/badges/deploy-with-hanzo.svg)](https://hanzo.app/dev/open?repo=github.com/luxfi/mock&ref=main&action=deploy)

Centralized mock utilities and helpers for the Lux ecosystem.

## Features

- **GoMock utilities**: Simplified gomock controller and matcher utilities
- **Mock generators**: Tools for generating mocks
- **Test helpers**: Common testing utilities

## Installation

```bash
go get github.com/luxfi/mock
```

## Usage

```go
import (
    "github.com/luxfi/mock/gomock"
)

func TestExample(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()
    
    // Use your mocks here
}
```

## Generating Mocks

Use the standard mockgen tool:

```bash
mockgen -source=interface.go -destination=mocks/mock_interface.go -package=mocks
```

## License

See the LICENSE file for licensing terms.