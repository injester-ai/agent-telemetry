# Agent Telemetry v0.0: OTel Semantic Conventions for A2A and UCP

## Summary

Draft an upstream-style OpenTelemetry semantic convention proposal for A2A and UCP, with no product- or repo-specific references.

The proposal should treat both protocols as layered on top of existing OTel transport conventions:

- Reuse existing OTel RPC and JSON-RPC semantic conventions as the baseline.
- Add a narrow `a2a.*` namespace for protocol concepts not covered by generic RPC semconv.
- Add a narrow `ucp.*` namespace for protocol concepts not covered by generic RPC or HTTP semconv.
- Keep business-operation attributes low-cardinality and make entity identifiers opt-in only.

This file is an initial implementation plan for the first draft spec.

## Key Changes

### A2A conventions

Model:

- Treat A2A wire calls as RPC spans with `rpc.system.name="jsonrpc"`.
- Use `rpc.method` for the wire-level A2A method.
- Represent task progression with events or child spans, not by overloading transport attributes.

New A2A attributes:

- `a2a.protocol.version` string.
- `a2a.method` string for the logical A2A method when an A2A-specific filter is useful alongside `rpc.method`.
- `a2a.skill.id` string for the low-cardinality skill or capability identifier.
- `a2a.message.role` enum: `user`, `agent`.
- `a2a.parts` string array for message part kinds such as `text`, `data`, `file`.
- `a2a.task.state` enum: `submitted`, `working`, `input-required`, `completed`, `canceled`, `failed`, `rejected`, `auth-required`, `unknown`.
- `a2a.response.kind` enum: `message`, `task`, `error`.
- `a2a.task.id`, `a2a.context.id`, `a2a.message.id` as opt-in high-cardinality identifiers.

A2A events:

- `a2a.task.status`
- `a2a.artifact.update`
- `a2a.auth.required`
- `a2a.input.required`

### UCP conventions

Model:

- Treat UCP MCP calls as RPC client or server spans with `rpc.system.name="jsonrpc"` and `rpc.method="tools/call"` when transported over MCP JSON-RPC.
- Record the logical UCP operation with protocol-specific attributes, not by replacing transport-level RPC fields.
- Model token acquisition or other auxiliary auth exchanges as plain HTTP spans, not UCP spans.

New UCP attributes:

- `ucp.protocol.version` string.
- `ucp.transport` enum: `mcp`, `a2a`, `rest`, `embedded`.
- `ucp.profile.url` string, subject to privacy and redaction rules.
- `ucp.capability.name` string such as `dev.ucp.shopping.cart` or `dev.ucp.shopping.checkout`.
- `ucp.capability.version` string.
- `ucp.operation.name` string such as `create_cart`, `get_cart`, `update_cart`, `cancel_cart`, `create_checkout`, `get_checkout`, `update_checkout`, `complete_checkout`, `cancel_checkout`.
- `ucp.session.type` enum: `cart`, `checkout`.
- `ucp.checkout.status` enum: `incomplete`, `requires_escalation`, `ready_for_complete`, `complete_in_progress`, `completed`, `canceled`.
- `ucp.idempotency_key.present` boolean.
- `ucp.message.codes` string array for standardized business-state codes.
- `ucp.message.severities` string array with bounded values such as `recoverable`, `requires_buyer_input`, `requires_buyer_review`, `unrecoverable`.
- `ucp.payment.handler_id` string.
- `ucp.payment.instrument.type` string.
- `ucp.cart.id`, `ucp.checkout.id`, `ucp.order.id` as opt-in high-cardinality identifiers.

UCP events:

- `ucp.negotiation`
- `ucp.status_change`
- `ucp.messages`
- `ucp.escalation.required`

### Spec structure

The eventual markdown spec should include:

- Title and status marker for `v0.0`.
- Brief rationale for why generic RPC semconv is insufficient by itself.
- Proposed A2A attribute table.
- Proposed UCP attribute table.
- Span naming guidance for client and server spans.
- Event guidance for task/status transitions.
- Privacy and cardinality guidance.
- Compatibility guidance describing how these conventions layer on existing OTel RPC and HTTP semconv.
- References section pointing to primary A2A, UCP, Shopify, and OTel docs.

## Test Plan

- Validate all recommended default attributes are low-cardinality.
- Validate all identifiers and URLs with material cardinality risk are explicitly marked opt-in.
- Validate transport failures use standard OTel RPC or HTTP error semantics.
- Validate business-state failures remain expressible without forcing transport-span failure.
- Validate sensitive values are excluded or redacted: bearer tokens, payment tokens, billing details, and sensitive URL query parameters.

## Assumptions

- Scope is traces-first; metrics and logs may reuse the same dimensions later but are not specified here.
- Existing OTel RPC, JSON-RPC, and HTTP semantic conventions remain normative and are not replaced.
- The draft is protocol-generic and should not mention any implementation, service, or repository by name.

## References

- A2A spec: https://a2a-protocol.org/v0.3.0/specification/
- UCP overview: https://ucp.dev/2026-04-08/specification/overview/
- UCP cart: https://ucp.dev/latest/specification/cart/
- UCP checkout: https://ucp.dev/latest/specification/checkout/
- UCP A2A binding: https://ucp.dev/specification/checkout-a2a/
- Shopify agents authentication: https://shopify.dev/docs/agents/get-started/authentication
- Shopify carts and checkout: https://shopify.dev/docs/agents/carts-and-checkout
- OTel RPC semconv: https://opentelemetry.io/docs/specs/semconv/rpc/
- OTel JSON-RPC semconv: https://opentelemetry.io/docs/specs/semconv/rpc/json-rpc/
