# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Build a specific Lambda function
go build ./functions/apartment-get/...

# Build all functions
go build ./...

# Run linter
golangci-lint run

# Run tests
go test ./...

# Run a single test
go test ./domain/... -run TestFunctionName
```

## Architecture

This is a Go backend for a rental apartment management system deployed as AWS Lambda functions. Each Lambda function has its own `main.go` under `functions/` and wires up its own dependency graph.

### Layered structure (hexagonal/ports-and-adapters)

```
functions/<name>/main.go   ← Lambda entrypoint, wires dependencies
handlers/                  ← Parses APIGatewayProxyRequest, calls domain
domain/                    ← Business logic (apartment.go, agreement.go)
domain/entity/             ← Pure data types (Apartment, Agreement, User, Template)
ports/ports.go             ← All interfaces (Input + Output ports)
store/                     ← DynamoDB implementations of store ports
bus/                       ← EventBridge implementation of Bus port
clients/tuya.go            ← Tuya IoT SDK client (TuyaClient port)
sms/sms.go                 ← AWS Pinpoint SMS client (SmsSender port)
templater/templater.go     ← Go template rendering (Templater port)
```

### Key domain flows

- **Apartment**: CRUD + `SwitchDevices` — switches IoT devices either via Tuya API or via SMS (when `Device.PhoneNumber` is set).
- **Agreement**: Create (fills template from DynamoDB, stores as Draft) → Sign (stores as Signed, publishes bus event → turns apartment ON) → Complete (batch job, marks Signed→Completed, publishes bus event → turns apartment OFF).
- **Bus** (`bus/EventBridgeBus`): `PublishAgreementEvent` does not actually publish to EventBridge yet — it directly calls `Apartment.SwitchDevices` based on agreement status.

### Device switching logic

`clients/tuya.go:buildCmd` contains a hardcoded `switch` on device IDs that maps each device to its Tuya command codes. New devices must be added here.

Devices with a non-empty `PhoneNumber` field are switched via SMS instead of Tuya.

### DynamoDB tables

- `apartments` — keyed by `id` (string), paginated scan with limit 20 and cursor via `next` query param.
- `agreements` — keyed by `id` (string), supports `GetAllByStatus` for the complete-all batch flow.
- Templates are stored in a separate DynamoDB table (queried by `entity.AgreementTemplateName`).

### Linting

golangci-lint is enforced in CI on every push/PR to `main`. Config is in `.golangci.yml`. Line length limit is 140. `github.com/pkg/errors` is banned — use stdlib `errors`/`fmt.Errorf`.
