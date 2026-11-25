# API

Web service communication styles, contracts & tooling (REST, RPC, GraphQL, real-time protocols)

## Quick Tips

* [Microsoft Learn: Best practices for RESTful web API design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)

## Glossary

* **GraphQL** (by *Meta*) = open-source data query/manipulation language for APIs
* **REST** (Representational State Transfer) = architecture style for networked/web applications/APIs (stateless, client-server separation, uniform URL/JSON/HTTP methods, cacheable, layered eg transparent intermediate load balancer)
  * **Endpoint** = action/operation on a specific resource (ie HTTP method + URL path)
  * **HATEOAS** (Hypermedia As The Engine Of Application State) = REST constraint where responses embed links to related resources/available actions, so clients navigate API dynamically instead of hardcoding URLs
    * Eg `"_links": { "self": { "href": "/orders/1" }, "cancel": { "href": "/orders/1/cancel" } }`
  * **Method** = create (POST), read (GET), update (PATCH/PUT for partial/full), delete (DELETE)
  * **Resource** = conceptual entity identified by a URL (eg a user, list of users, a product, a shopping cart)
* **RPC** (Remote Procedure Call) = style where a remote call looks like a local function/method call, hiding serialization & network plumbing (action-oriented, vs resource-oriented REST)
  * **Stubs** = generated code (from an IDL contract) hiding that plumbing
    * **Client stub** (aka proxy) = serializes (marshals) arguments, sends request, deserializes result
    * **Server stub** (aka skeleton) = deserializes request, invokes real handler, serializes response
  * **Interceptors** = hooks at client/server endpoints around each call, not stubs (à la middleware, eg logging, metrics, authentication, retries, rate limiting)
  * Transport-agnostic, so speed comes from specifics (eg *gRPC* binary *Protobuf* & HTTP/2 vs JSON over HTTP/1.1), not RPC itself
  * Fits internal tightly-coupled microservices & mobile clients/backends (strict shared IDL contract), but remote failures/latency still leak through
  * Not ideal for loosely-coupled public/external services (cannot use cURL, Postman, IIS), where HTTP REST or GraphQL are friendlier
* **Server-Sent Events** (SSE) = unidirectional (unlike WebSockets) server-to-client push technology (via HTTP connection, once it's initially established)
* **SOAP** (Simple Object Access Protocol) = protocol using XML message format (envelope, encoding rules, call/response convention), communicates over HTTP/TCP/UDP/SMTP application layer
* **WebSocket** = standardized bidirectional communication protocol for two-way simultaneous channel over a single TCP connection

### Tools

* **gRPC** = Google cross-platform open source bi-directional (with codegened client-server stubs) real-time RPC framework using HTTP/2 for transport & Protobuf to encode data
* **Protocol Buffers** (aka **Protobuf**) = FOSS Google cross-platform (efficient binary) IDL used to serialize strongly-typed/structured data
* **Swagger** (aka **OpenAPI**) = framework & tools for designing/documenting/consuming RESTful web services
  * **OpenAPI Specification** (OAS) = machine-readable IDL for describing/producing/consuming/visualizing web services, a language-agnostic (YAML or JSON) format that describes APIs
  * **Swagger Codegen** = generates client libraries, server stubs, API documentation from an OAS
  * **Swagger Editor** = open-source editor to write OAS
  * **Swagger Hub** = commercial platform with a collaborative environment for designing/documenting APIs
  * **Swagger Metadata** = json/yaml file content served dynamically (ie generated at runtime) when hitting its URL (eg *swagger.json*), that enables service discovery (eg for doc/client generation or testing tools eg Postman)
  * **Swagger UI** (aka **swagger-ui**) = web-based UI automatically generated from a OAS, that documents an API and is able to make direct request/response to it

#### .NET Nugets

* **API Versioning** (*Asp.Versioning*) = HTTP versioning for web services methods, typically used alongside MediatR
  * Alternatively use keyed services introduced in .NET 8 (eg `builder.Services.AddKeyedScoped<IOrderService, OrderServiceV1>("v1");`)
  * gRPC handles this via package versioning (eg `package myapp.orders.v1;`)
  * GraphQL does not separate on versioning, appends-only new fields and leaves/marks old ones as deprecated in place (eg `@deprecated(reason: "Use new_field instead")`) while clients can pick & choose
* **NSwag** = open-source library that can generate OpenAPI specification from controllers (à la Swashbuckle), **and** it can generate client code (C#/TypeScript) from any OpenAPI spec
* **Nswag.MSBuild** = integrates NSWag API client/server code generation into MSBuild system (enables automating code generation during build process without running app, useful for CI/CD pipelines)
* **Swashbuckle** = generates OpenAPI specification from controllers & models at runtime (now shifted towards built-in *Microsoft.AspNetCore.OpenApi* package)
  * Also packs an embedded version of swagger-ui that is served up
