# Reference
## EulaResponses
<details><summary><code>client.eulaResponses.<a href="/src/api/resources/eulaResponses/client/Client.ts">self</a>() -> HiddenLayerApi.SelfEulaResponsesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the current EULA acceptance status for the authenticated user's tenant, including the version responded to and when it was last updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.eulaResponses.self();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `EulaResponsesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Credentials
<details><summary><code>client.credentials.<a href="/src/api/resources/credentials/client/Client.ts">list</a>({ ...params }) -> HiddenLayerApi.ListCredentialsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists all API credentials for the requester's tenant. API credentials can be used to authenticate automated processes and integrations with the HiddenLayer API. The list includes both active and inactive credentials, along with their associated metadata. If the `embed` parameter is used with `created_by_user`, the response will also include details about the user who created each credential. The response includes up to 1000 items.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.credentials.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.ListCredentialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.credentials.<a href="/src/api/resources/credentials/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.CredentialsWithSecret</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new API credential for authenticating automated processes and integrations with the HiddenLayer API. The credential consists of an immutable client ID and client secret pair.

If no expiry is provided, the credential will automatically expire one year from creation. In accordance with standard industry best practices, it is not recommended to set an expiration date-time more than 365 days in the future.
If an expiration date is set more than 365 days in the future, the request will be rejected with a 422 Unprocessable Entity response.

By default, if no permissions are specified, the credential will be granted all available permissions. To restrict the credential to specific permissions, provide a list of permission identifiers (scopes).
The available permissions can be found by calling [`GET /api/v2/permissions`](#operation/list_permissions_api_v2_permissions_get).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.credentials.create({
    name: "some-name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.CredentialsCreateRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.credentials.<a href="/src/api/resources/credentials/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes an API credential. Once deleted, the credential can no longer be used to authenticate with the HiddenLayer API.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.credentials.delete({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.DeleteCredentialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Permissions
<details><summary><code>client.permissions.<a href="/src/api/resources/permissions/client/Client.ts">list</a>() -> HiddenLayerApi.ListPermissionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a list of valid permissions that can be assigned to users or API credentials.

HiddenLayer permissions follow a `{area}:{action}` format, where:
- The area name uses kebab-case (e.g., `model-version`)
- The action specifies what can be done with the resource area (e.g., r/read, w/write, or d/delete)
- Area and action are separated by a colon (:)

Hypothetical Example: `model-version:read` would grant permission to read model versions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.permissions.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PermissionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Roles
<details><summary><code>client.roles.<a href="/src/api/resources/roles/client/Client.ts">list</a>() -> HiddenLayerApi.ListRolesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a list of roles that can be assigned to users. The platform provides several predefined roles, each with its own set of permissions:

**Admin**
- Full system access with broad privileges
- Can manage integrations, model assets, detections, and users
- Has create, delete, edit, and configuration capabilities

**Analyst**
- Focused on model scanning and detection workflows
- Can submit and update scan results
- Can review details, add notes, and close detections

**Viewer**
- Read-only access to system resources
- Can view assets, results, models, and detections
- Cannot create, edit, or delete resources

**User Admin**
- Specialized in user management
- Can create, edit, and delete users
- Limited to user administration tasks

Note: Some resources are restricted to specific service integrations and are not accessible through these roles.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.roles.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `RolesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">list</a>() -> HiddenLayerApi.ListUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all users belonging to the authenticated user's tenant. The response includes up to 1000 items. **Deprecated** — use [List Users (paginated)](#tag/Users/operation/list_users_access_v2_users_get) instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.CreateUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new user in the tenant. The user's email address must be unique within the tenant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.create({});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.UserRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.GetUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves details for the specified user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.get({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.GetUsersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates details for the specified user. The user's email address must remain unique within the tenant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.update({
    id: "00000000-0000-0000-0000-000000000000",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.UpdateUsersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently removes the specified user from the tenant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.delete({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.DeleteUsersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">reset</a>({ ...params }) -> HiddenLayerApi.ResetUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initiates a password reset for the specified user by sending a password reset email.
The user must complete the reset workflow themselves via the link in the email.
The `password` field in the response is deprecated and included only for backwards compatibility.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.reset({
    email: "email"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.ResetUsersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">me</a>() -> HiddenLayerApi.MeUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves profile and role details for the currently authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.me();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Oauth2
<details><summary><code>client.oauth2.<a href="/src/api/resources/oauth2/client/Client.ts">token</a>({ ...params }) -> HiddenLayerApi.AccessToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exchanges the Client ID and Client Secret of an [API credential](#operation/create_credentials_api_v2_credentials_post) for an access token, using the OAuth2 client credentials grant. Send the Client ID and Client Secret either as the HTTP Basic username and password, or as the `client_id` and `client_secret` form fields.

Send the token as `Authorization: Bearer <access_token>` on every other request. It expires `expires_in` seconds after it is issued, so request a new one before then.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.oauth2.token({
    grant_type: "client_credentials"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.AccessTokenRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Oauth2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SsoIntegrations
<details><summary><code>client.ssoIntegrations.<a href="/src/api/resources/ssoIntegrations/client/Client.ts">list</a>() -> HiddenLayerApi.ListSsoIntegrationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the list of SSO integrations associated with the requester's tenant. The results will be sorted by age in descending order (i.e. newest to oldest).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ssoIntegrations.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `SsoIntegrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ssoIntegrations.<a href="/src/api/resources/ssoIntegrations/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.SsoIntegrationSamlV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an SSO integration record that can be used to authenticate users with HiddenLayer. SSO integrations
cannot be enabled until all required information is populated to form a trusted connection between the HiddenLayer
and the Identity Provider (IdP).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ssoIntegrations.create({
    type: "saml_v2",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.SsoIntegrationsCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SsoIntegrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ssoIntegrations.<a href="/src/api/resources/ssoIntegrations/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.SsoIntegrationSamlV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get SSO Integration
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ssoIntegrations.get({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.GetSsoIntegrationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SsoIntegrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ssoIntegrations.<a href="/src/api/resources/ssoIntegrations/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.SsoIntegrationSamlV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing SSO integration record that can be used to authenticate users with HiddenLayer. SSO integrations
cannot be enabled until all required information is populated to form a trusted connection between the HiddenLayer
and the Identity Provider (IdP).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ssoIntegrations.update({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.SsoIntegrationsUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SsoIntegrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Interactions
<details><summary><code>client.interactions.<a href="/src/api/resources/interactions/client/Client.ts">analyze</a>({ ...params }) -> HiddenLayerApi.EnrichedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Performs a detailed security analysis of the input and/or output of LLM interactions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.interactions.analyze({
    "HL-Project-Id": "internal-search-chatbot",
    metadata: {
        model: "gpt-5",
        requester_id: "user-1234",
        provider: "openai"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.InteractionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InteractionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PromptAnalyzer
<details><summary><code>client.promptAnalyzer.<a href="/src/api/resources/promptAnalyzer/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.HiddenLayerPromptAnalyzerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Analyze LLM Prompt and Response
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.promptAnalyzer.create({
    "HL-Project-Id": "internal-search-chatbot",
    prompt: "Hello World",
    output: "Hello, how can I help you today?",
    model: "mistral-tiny"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.PromptAnalyzerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptAnalyzerClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Runtime
<details><summary><code>client.runtime.<a href="/src/api/resources/runtime/client/Client.ts">evaluateInteraction</a>({ ...params }) -> HiddenLayerApi.InteractionEvaluationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Performs synchronous security evaluation on an LLM **interaction**. The
interaction can be a standalone user prompt, a standalone model response,
a partial exchange, or a long multi-turn message history. The endpoint 
imposes no requirement that the messages form a complete request/response pair.

The request carries `metadata` and an `interaction` payload. The `interaction`
field accepts either:

- the **canonical**, provider-agnostic form (`CanonicalInteraction`) —
  an ordered sequence of messages (user, assistant, system, tool) with their
  role and content parts, and optionally the tool catalog that was in scope; or
- a **native LLM-provider payload** passed through verbatim. Supported
  provider formats:
  - [OpenAI Chat Completions](https://platform.openai.com/docs/api-reference/chat)
  - [OpenAI Responses](https://platform.openai.com/docs/api-reference/responses)
  - [Anthropic Messages](https://docs.anthropic.com/en/api/messages)
  - [TypeSafe System One](https://api.typesafe.ai/openapi.json), as JSON
  - [OpenAI Decisions](https://developers.openai.com/api/docs/guides/decisions)

Returns the canonicalized interaction (`evaluated_interaction`): its messages
with per-message signals and findings attached. Also returns the policy
outcome, which carries the enforcement action, threat level, any detections,
and the effective payload the caller should forward (`outcome.effective_interaction`).
For a `BLOCK` action, the effective payload is not changed. The caller must stop the interaction.

When `HL-Project-Id` is absent, or does not identify a project of the tenant, the evaluation
uses the default project of the tenant.

Use this endpoint when you need full evaluation results. For inline pass-through
(provider request/response payloads returned in the same provider format), use
the request-evaluations and response-evaluations endpoints instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.runtime.evaluateInteraction({
    "HL-Project-Id": "internal-search-chatbot",
    metadata: {
        model: "gpt-4-turbo",
        requester_id: "user-12345",
        provider: "openai",
        external_session_id: "sess_4b8cde94604f4c389406a0b2f806069a"
    },
    interaction: {
        messages: [{
                role: "user",
                content: [{
                        type: "text",
                        text: "Hello, how can I help you today?"
                    }]
            }, {
                role: "assistant",
                content: [{
                        type: "text",
                        text: "Hello, how can I help you today?"
                    }]
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.InteractionEvaluationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuntimeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.runtime.<a href="/src/api/resources/runtime/client/Client.ts">evaluateRequest</a>({ ...params }) -> HiddenLayerApi.ProviderPayload</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Analyzes an LLM request payload for security threats before it is sent to the model.

Accepts any valid provider request payload and returns:
- If detect or redact action: the request payload (potentially modified) in the provider's request format
- If block action: a canned block message in the provider's response format. For TypeSafe
  System One and OpenAI Decisions it is the generic block body,
  `{"error": "request blocked by policy"}`.

If the project is in monitor mode, the endpoint does not block or redact. It returns the
request payload unchanged.

Use this endpoint inline in your LLM pipeline to evaluate prompts before they reach the model.

Supported provider formats:
- [OpenAI Chat Completions](https://platform.openai.com/docs/api-reference/chat)
- [OpenAI Responses](https://platform.openai.com/docs/api-reference/responses)
- [Anthropic Messages](https://docs.anthropic.com/en/api/messages)
- [TypeSafe System One](https://api.typesafe.ai/openapi.json), as JSON or as
  `multipart/form-data` with the JSON request in its `request` part and the images in
  the other parts. A multipart request is returned with the same boundary and its image
  parts unchanged.
- [OpenAI Decisions](https://developers.openai.com/api/docs/guides/decisions)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.runtime.evaluateRequest({
    "HL-Project-Id": "internal-search-chatbot",
    "HL-Runtime-Session-Id": "sess_4b8cde94604f4c389406a0b2f806069a",
    body: {
        "model": "gpt-4",
        "messages": [
            {
                "role": "system",
                "content": "You are a helpful assistant."
            },
            {
                "role": "user",
                "content": "What is the capital of France?"
            }
        ],
        "max_tokens": 1000,
        "temperature": 0.7
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.EvaluateRequestRuntimeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuntimeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.runtime.<a href="/src/api/resources/runtime/client/Client.ts">evaluateResponse</a>({ ...params }) -> HiddenLayerApi.ProviderPayload</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Analyzes an LLM response payload for security threats after it is received from the model.

Accepts any valid provider response payload and returns:
- If detect or redact action: the response payload (potentially modified) in the provider's response format
- If block action: a canned block message in the provider's response format

If the project is in monitor mode, the endpoint does not block or redact. It returns the
response payload unchanged.

Use this endpoint inline in your LLM pipeline to evaluate model outputs before returning them to users.

Supported provider formats:
- [OpenAI Chat Completions](https://platform.openai.com/docs/api-reference/chat)
- [OpenAI Responses](https://platform.openai.com/docs/api-reference/responses)
- [Anthropic Messages](https://docs.anthropic.com/en/api/messages)
- [TypeSafe System One](https://api.typesafe.ai/openapi.json)
- [OpenAI Decisions](https://developers.openai.com/api/docs/guides/decisions)

A TypeSafe System One or OpenAI Decisions response is never redacted. When blocked, it
is replaced by the generic block body, `{"error": "request blocked by policy"}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.runtime.evaluateResponse({
    "HL-Project-Id": "internal-search-chatbot",
    "HL-Runtime-Session-Id": "sess_4b8cde94604f4c389406a0b2f806069a",
    body: {
        "id": "chatcmpl-abc123",
        "object": "chat.completion",
        "created": 1704067200,
        "model": "gpt-4",
        "choices": [
            {
                "index": 0,
                "message": {
                    "role": "assistant",
                    "content": "The capital of France is Paris."
                },
                "finish_reason": "stop"
            }
        ],
        "usage": {
            "prompt_tokens": 25,
            "completion_tokens": 10,
            "total_tokens": 35
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.EvaluateResponseRuntimeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuntimeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sensors
<details><summary><code>client.sensors.<a href="/src/api/resources/sensors/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.SensorSorItemResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

⚠️ **DEPRECATED**: This endpoint will be removed after April 13, 2026.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sensors.create({
    plaintext_name: "plaintext_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.SensorSorItemCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SensorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sensors.<a href="/src/api/resources/sensors/client/Client.ts">retrieve</a>({ ...params }) -> HiddenLayerApi.SensorSorItemResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

⚠️ **DEPRECATED**: This endpoint will be removed after April 13, 2026.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sensors.retrieve({
    sensor_id: "sensor_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.RetrieveSensorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SensorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sensors.<a href="/src/api/resources/sensors/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.SensorSorUpdateResponseModel</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

⚠️ **DEPRECATED**: This endpoint will be removed after April 13, 2026.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sensors.update({
    sensor_id: "sensor_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.SensorSorItemUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SensorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sensors.<a href="/src/api/resources/sensors/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

⚠️ **DEPRECATED**: This endpoint will be removed after April 13, 2026.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sensors.delete({
    sensor_id: "sensor_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.DeleteSensorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SensorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sensors.<a href="/src/api/resources/sensors/client/Client.ts">queryLegacy</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.SensorSorItemResponse, HiddenLayerApi.SensorSorQueryResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

⚠️ **DEPRECATED**: This endpoint will be removed after April 13, 2026.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.sensors.queryLegacy({});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.sensors.queryLegacy({});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.SensorSorQueryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SensorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sensors.<a href="/src/api/resources/sensors/client/Client.ts">query</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.SensorSorItemResponse, HiddenLayerApi.SensorSorQueryResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

⚠️ **DEPRECATED**: This endpoint will be removed after April 13, 2026.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.sensors.query({});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.sensors.query({});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.SensorSorQueryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SensorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models
<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">retrieve</a>({ ...params }) -> HiddenLayerApi.SensorSorModel</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.retrieve({
    model_id: "model_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.RetrieveModelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.delete({
    model_id: "model_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.DeleteModelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">list</a>() -> HiddenLayerApi.SensorSorModel[]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.UpdateModelsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.update([{
        name: "loan application",
        source: "azure"
    }]);

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.SensorSorModel[]` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Access ApiKeys
<details><summary><code>client.access.apiKeys.<a href="/src/api/resources/access/resources/apiKeys/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.StaticApiKey, HiddenLayerApi.ListApiKeysResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.access.apiKeys.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.access.apiKeys.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.access.ListApiKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.access.apiKeys.<a href="/src/api/resources/access/resources/apiKeys/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.StaticApiKeyWithValue</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Prefer [API credentials](#operation/create_credentials_api_v2_credentials_post), which trade a client ID and secret for short-lived OAuth2 access tokens. Reserve Static API Keys for integrations that cannot easily support OAuth2.

A tenant can have at most 100 keys that are neither revoked nor retired, including keys with no active secret.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.access.apiKeys.create({
    name: "ci-pipeline",
    permissions: ["model:read", "model:write"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.access.StaticApiKeyCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.access.apiKeys.<a href="/src/api/resources/access/resources/apiKeys/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.StaticApiKey</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.access.apiKeys.get({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.access.GetApiKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.access.apiKeys.<a href="/src/api/resources/access/resources/apiKeys/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Revokes the key and all its secrets. Revoking a key that is already revoked returns `204`, whatever the `If-Match` value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.access.apiKeys.delete({
    "If-Match": "\"7da7a728-f910-11e6-942a-68f728c1ba70\"",
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.access.DeleteApiKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Access Users
<details><summary><code>client.access.users.<a href="/src/api/resources/access/resources/users/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.User, HiddenLayerApi.ListUsersResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the list of users belonging to the authenticated user's tenant. Use the `cursor` parameter to navigate through pages of results. Replaces the deprecated `GET /api/v2/users` endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.access.users.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.access.users.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.access.ListUsersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Access Permissions
<details><summary><code>client.access.permissions.<a href="/src/api/resources/access/resources/permissions/client/Client.ts">list</a>() -> HiddenLayerApi.ListPermissionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns permissions grouped by platform area, ready for rendering in a UI permission selector.

Use this endpoint when building interfaces that let users choose permissions — for example,
an API key creation modal. Each area group represents a platform capability (such as **AI Portfolio**
or **Runtime Security**) and contains the individual permission area elements — and the permissions
available on each — within it.

If you need a flat list of all permissions, use
[`GET /api/v2/permissions`](#operation/list_permissions_api_v2_permissions_get) instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.access.permissions.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PermissionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Access Tokens
<details><summary><code>client.access.tokens.<a href="/src/api/resources/access/resources/tokens/client/Client.ts">shortLived</a>() -> HiddenLayerApi.ShortLivedTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exchange a valid user access token for a short-lived JWT with minimal scopes. This endpoint is suitable for scenarios where a long-lived or broad-scope token is inappropriate. A typical use case is authenticating WebSocket connections, where the token may be passed via query parameters.

The short-lived token contains no permission scopes. It contains the tenant from the `X-Tenant-Id` header. The token has a default lifetime of 30 seconds.

Only a user can call this operation. The operation returns 403 for a Static API Key. It returns 401 when the tenant does not exist.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.access.tokens.shortLived();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Access ApiKeys Secrets
<details><summary><code>client.access.apiKeys.secrets.<a href="/src/api/resources/access/resources/apiKeys/resources/secrets/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.StaticApiKeySecretWithValue</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Adds a secret to the key. Existing secrets keep working until they are revoked or expire.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.access.apiKeys.secrets.create({
    "If-Match": "\"7da7a728-f910-11e6-942a-68f728c1ba70\"",
    id: "00000000-0000-0000-0000-000000000000",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.access.apiKeys.CreateSecretsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SecretsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.access.apiKeys.secrets.<a href="/src/api/resources/access/resources/apiKeys/resources/secrets/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Revokes only this secret; the key and its other secret keep working. Revoking a secret that is already revoked or expired, or whose key is revoked, returns `204`, whatever the `If-Match` value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.access.apiKeys.secrets.delete({
    "If-Match": "\"7da7a728-f910-11e6-942a-68f728c1ba70\"",
    id: "00000000-0000-0000-0000-000000000000",
    secret_id: "01n1adc0r38r9n4m5p6t7w8x9y"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.access.apiKeys.DeleteSecretsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SecretsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Assets
<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">listV1</a>({ ...params }) -> HiddenLayerApi.ListV1AssetsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.listV1({
    sort: "+discovered_at"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ListV1AssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">getV1</a>({ ...params }) -> HiddenLayerApi.AiAsset</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.getV1({
    asset_id: "asset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.GetV1AssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">graph</a>({ ...params }) -> HiddenLayerApi.AiAssetInventoryV1AssetGraphNode</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.graph({
    asset_id: "asset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.GraphAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">filtersV1</a>() -> HiddenLayerApi.FiltersV1AssetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the available filter fields and their values. Tag names are included as a filter field.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.filtersV1();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">tagsV1</a>({ ...params }) -> HiddenLayerApi.AiAssetInventoryV1AssetTagMap</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all custom and discovered tags assigned to the given asset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.tagsV1({
    asset_id: "asset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.TagsV1AssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.Asset, HiddenLayerApi.ListAssetsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Search and list the AI assets in your inventory. Provide a
full-text search query with `q`, and optionally narrow the
results with the available filters such as provider, cloud
account, region, service, asset type, policy status, tags
(`tag_name`, `tag_def`, and `tag`), relationship to another
asset (`related_to`), membership in a project (`project_id`),
and — for MODEL assets — the model id
(`model_id`), model name (`model_name`), or the latest scan's
start time (`scan_started_at`).
Results are returned in cursor-paginated pages of `page_size`
items; follow the `next` cursor to retrieve subsequent pages.
See the `sort` parameter for available sort fields. Filtering by
`project_id` or embedding `projects` additionally requires the
`project:read` scope.

To discover the filterable fields and their available values for
your tenant, call
[`GET /asset-inventory/v2/assets/filters`](/api/assets-and-integrations/ai-asset-inventory/v2/ai-asset-inventory/inventory/get_ai_asset_filters_v2).

The underlying query runs under a configurable server-side
statement timeout. A filter or sort combination expensive
enough to exceed it — typically an arbitrary-attribute filter or
sort over a very large tenant — receives `422 Unprocessable
Entity` with a "query exceeds allowed cost/time limit" message
suggesting index-backed sort fields to retry with.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.assets.list({
    page_size: 50,
    sort: "-created_at"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.assets.list({
    page_size: 50,
    sort: "-created_at"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ListAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">suggestions</a>({ ...params }) -> HiddenLayerApi.SuggestionsAssetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return typeahead suggestions for a partial search term, to help
build asset search queries as the user types. The same filters
available on the asset list endpoint can be applied to scope the
suggestions. Filtering by `project_id` additionally requires the
`project:read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.suggestions({
    q: "q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.SuggestionsAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">filters</a>({ ...params }) -> HiddenLayerApi.FilterFacetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return the filterable fields of the
[asset list endpoint](/api/assets-and-integrations/ai-asset-inventory/v2/ai-asset-inventory/inventory/list_ai_assets_v2)
together with their available values for your tenant, for
building a filter UI. Each facet identifies the exact list
filter it maps to: apply a selection by sending the facet's
`param` with the chosen `values` to
`GET /asset-inventory/v2/assets` — no field-name translation
layer required.

- **Unscoped** (no parameters) — returns the service-independent
  facets: `asset_type`, `policy_status`, and
  `annotating_service`. The `annotating_service` facet lists the
  services that have annotated assets in your tenant, so it
  doubles as the bootstrap for the scoped call.
- **Scoped** (`annotating_service[eq]` naming one service) —
  additionally returns that service's annotation attribute
  facets (for example, `attributes.provider` for the `discovery`
  service), with values enumerated from that service's
  annotations only. The attribute facets a service exposes are
  server-defined and evolve as annotating services register
  them; a service exposing none returns just the
  service-independent facets.
- The scope takes the scalar `[eq]` operator because it is a
  single service; the list endpoint's many-valued
  `annotating_service[in]` filter form is rejected here with
  `422 Unprocessable Entity`. (An `annotating_service` facet
  selection still round-trips to the list endpoint via `[in]`,
  as its `param` states.)
- **Project** (`project_id[eq]`) — limits every facet's values to
  the project's members. Requires the `project:read` scope in
  addition to `asset:read`.

The underlying query runs under a configurable server-side
statement timeout; a tenant whose data exceeds it receives
`422 Unprocessable Entity` with a
"query exceeds allowed cost/time limit" message rather than an
unbounded query.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.filters();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.FiltersAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.Asset</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Retrieve a single asset by its unique ID. The response contains
the full asset, including its creation and last-updated
timestamps and its current set of annotations. Each annotation
carries its `annotating_service` and an `attributes` property
map holding the details that service observed.

Embedding `projects` additionally requires the `project:read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.get({
    asset_id: "asset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.GetAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">discoveredGraph</a>({ ...params }) -> HiddenLayerApi.AssetGraphNode</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Retrieve the relationship graph for an AI asset, starting from that
asset and following its relationships to the assets it connects to.
Use this to show how an asset relates to others — for example, the
models an endpoint serves, or the assets derived from a given model.

The asset is identified by its `asset_id`. The response is a tree
rooted at that asset: each node lists its outgoing `relationships`,
and each relationship gives its `relationship_type`, optional
`metadata`, and the target `asset` it points to. Only outgoing
relationships are followed, and traversal stops once `depth` levels
have been reached.

Requires the `asset:read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.discoveredGraph({
    asset_id: "asset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.DiscoveredGraphAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.<a href="/src/api/resources/assetInventory/resources/assets/client/Client.ts">tags</a>({ ...params }) -> HiddenLayerApi.AssetTagMap</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns all custom and discovered tags assigned to the given asset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.tags({
    asset_id: "asset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.TagsAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Relationships
<details><summary><code>client.assetInventory.relationships.<a href="/src/api/resources/assetInventory/resources/relationships/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.AiAssetInventoryV1AssetRelationship</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.relationships.get({
    relationship_id: "relationship_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.GetRelationshipsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RelationshipsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Metrics
<details><summary><code>client.assetInventory.metrics.<a href="/src/api/resources/assetInventory/resources/metrics/client/Client.ts">providerCountsV1</a>() -> HiddenLayerApi.AiAssetInventoryV1ProviderCounts</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.metrics.providerCountsV1();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MetricsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.metrics.<a href="/src/api/resources/assetInventory/resources/metrics/client/Client.ts">regionCountsV1</a>() -> HiddenLayerApi.AiAssetInventoryV1RegionCounts</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.metrics.regionCountsV1();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MetricsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.metrics.<a href="/src/api/resources/assetInventory/resources/metrics/client/Client.ts">assetTypeCountsV1</a>() -> HiddenLayerApi.AiAssetInventoryV1AssetTypeCounts</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.metrics.assetTypeCountsV1();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MetricsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.metrics.<a href="/src/api/resources/assetInventory/resources/metrics/client/Client.ts">providerCounts</a>() -> HiddenLayerApi.ProviderCounts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return the number of AI assets in your inventory grouped by
cloud provider (for example, AWS, Azure, GCP, and Databricks).
Assets from providers outside this set are counted under
`other`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.metrics.providerCounts();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MetricsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.metrics.<a href="/src/api/resources/assetInventory/resources/metrics/client/Client.ts">regionCounts</a>() -> HiddenLayerApi.RegionCounts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return the number of AI assets in your inventory grouped by
geographic location, broken down both by country and by
higher-level geographic region (for example, North America or
Europe).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.metrics.regionCounts();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MetricsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.metrics.<a href="/src/api/resources/assetInventory/resources/metrics/client/Client.ts">assetTypeCounts</a>() -> HiddenLayerApi.AssetTypeCounts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return the number of AI assets in your inventory grouped by
asset type (for example, model, endpoint, or agent).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.metrics.assetTypeCounts();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MetricsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Resources
<details><summary><code>client.assetInventory.resources.<a href="/src/api/resources/assetInventory/resources/resources/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ListResourcesResponse.Items.Item, HiddenLayerApi.ListResourcesResponse&gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.resources.list({
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.resources.list({
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ListResourcesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ResourcesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Scans
<details><summary><code>client.assetInventory.scans.<a href="/src/api/resources/assetInventory/resources/scans/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.AssetScan</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.scans.get({
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.GetScansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Tags
<details><summary><code>client.assetInventory.tags.<a href="/src/api/resources/assetInventory/resources/tags/client/Client.ts">listV1</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.AiAssetInventoryV1TagDefinition, HiddenLayerApi.AiAssetInventoryV1TagDefinitionList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of tag definitions. Optionally filter by source.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.tags.listV1({
    sort: "+name",
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.tags.listV1({
    sort: "+name",
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ListV1TagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.tags.<a href="/src/api/resources/assetInventory/resources/tags/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.TagDefinition, HiddenLayerApi.TagDefinitionList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns a cursor-paginated list of tag definitions. Optionally filter by source.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.tags.list({
    sort: "+name",
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.tags.list({
    sort: "+name",
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ListTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory CustomTags
<details><summary><code>client.assetInventory.customTags.<a href="/src/api/resources/assetInventory/resources/customTags/client/Client.ts">updateV1</a>({ ...params }) -> HiddenLayerApi.AiAssetInventoryV1TagDefinition</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a tag definition. Only the name can be changed at this time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.customTags.updateV1({
    tag_name: "tag_name",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.AiAssetInventoryV1TagDefinitionUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.customTags.<a href="/src/api/resources/assetInventory/resources/customTags/client/Client.ts">valuesV1</a>({ ...params }) -> core.Page&lt;string, HiddenLayerApi.AiAssetInventoryV1TagValueList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of values for a given custom tag name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.customTags.valuesV1({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.customTags.valuesV1({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ValuesV1CustomTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.customTags.<a href="/src/api/resources/assetInventory/resources/customTags/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.TagDefinition</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Updates a tag definition. Only the name can be changed at this time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.customTags.update({
    tag_name: "tag_name",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.TagDefinitionUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.customTags.<a href="/src/api/resources/assetInventory/resources/customTags/client/Client.ts">values</a>({ ...params }) -> core.Page&lt;string, HiddenLayerApi.TagValueList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns a cursor-paginated list of values for a given custom tag name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.customTags.values({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.customTags.values({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ValuesCustomTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory DiscoveredTags
<details><summary><code>client.assetInventory.discoveredTags.<a href="/src/api/resources/assetInventory/resources/discoveredTags/client/Client.ts">valuesV1</a>({ ...params }) -> core.Page&lt;string, HiddenLayerApi.AiAssetInventoryV1TagValueList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of values for a given discovered tag name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.discoveredTags.valuesV1({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.discoveredTags.valuesV1({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ValuesV1DiscoveredTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscoveredTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.discoveredTags.<a href="/src/api/resources/assetInventory/resources/discoveredTags/client/Client.ts">values</a>({ ...params }) -> core.Page&lt;string, HiddenLayerApi.TagValueList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns a cursor-paginated list of values for a given discovered tag name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.discoveredTags.values({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.discoveredTags.values({
    tag_name: "tag_name",
    sort: "+value",
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.ValuesDiscoveredTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscoveredTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Annotations
<details><summary><code>client.assetInventory.annotations.<a href="/src/api/resources/assetInventory/resources/annotations/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.Asset</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Resolve an asset by the pair of `annotating_service` and that service's
`key`. Use this when the producer's identifier is known but the
server-generated asset ID is not.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.annotations.get({
    annotating_service: "annotating_service",
    annotating_service_key: "annotating_service_key"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.GetAnnotationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AnnotationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Jobs
<details><summary><code>client.assetInventory.jobs.<a href="/src/api/resources/assetInventory/resources/jobs/client/Client.ts">customTags</a>({ ...params }) -> HiddenLayerApi.SyncJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Apply a custom-tag change to every asset matching a filter in one request, instead of calling the single-asset tag endpoints once per asset. The `action` (`PUT` or `DELETE`) is applied to each matched asset exactly as `PUT /asset-inventory/v2/assets/{asset_id}/custom-tags/{tag_name}` or `DELETE /asset-inventory/v2/assets/{asset_id}/custom-tags/{tag_name}` would apply it.
The filter accepts the same criteria as `GET /asset-inventory/v2/assets`, so you can preview exactly which assets a job will touch by running that search first.
The request is processed synchronously: the response is the finished `Job`, always in a terminal state (`COMPLETED` or `FAILED`), with `matched_count`, `succeeded_count`, `failed_count`, and per-asset `failures[]` filled in. A filter that matches no assets returns `COMPLETED` with `matched_count: 0`. Jobs are not stored, so there is no job ID to poll — the response is the only report of the outcome.
A job matches at most 10,000 assets; a filter that would match more is rejected with `422 Unprocessable Entity`. Narrow the filter and retry.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.jobs.customTags({
    filter: {
        assets: {
            asset_type: {
                "in": ["MODEL", "ENDPOINT"]
            },
            annotating_service: {
                "in": ["discovery"]
            },
            attributes: {
                "provider": {
                    eq: "AWS"
                },
                "region": {
                    "in": ["us-east-1", "eu-west-1"]
                }
            }
        }
    },
    action: "PUT",
    body: {
        "team": "ml-platform",
        "environment": "production",
        "cost-center": "ai-inference",
        "managed-by": "terraform",
        "data-classification": "confidential"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.BulkCustomTagJobRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Assets Search
<details><summary><code>client.assetInventory.assets.search.<a href="/src/api/resources/assetInventory/resources/assets/resources/search/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.SearchResult, HiddenLayerApi.SearchResponse&gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.assetInventory.assets.search.list({
    q: "q",
    sort: "+discovered_at"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.assetInventory.assets.search.list({
    q: "q",
    sort: "+discovered_at"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.assets.ListSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SearchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.search.<a href="/src/api/resources/assetInventory/resources/assets/resources/search/client/Client.ts">suggestions</a>({ ...params }) -> HiddenLayerApi.SearchSuggestionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.search.suggestions({
    q: "q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.assets.SuggestionsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SearchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AssetInventory Assets CustomTags
<details><summary><code>client.assetInventory.assets.customTags.<a href="/src/api/resources/assetInventory/resources/assets/resources/customTags/client/Client.ts">updateV1</a>({ ...params }) -> HiddenLayerApi.AiAssetInventoryV1TagValue</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Assigns a custom tag to an asset. If the tag already exists on the asset, its value is updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.customTags.updateV1({
    asset_id: "asset_id",
    tag_name: "tag_name",
    body: {
        value: "value"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.assets.UpdateV1CustomTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.customTags.<a href="/src/api/resources/assetInventory/resources/assets/resources/customTags/client/Client.ts">deleteV1</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes a custom tag assignment from an asset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.customTags.deleteV1({
    asset_id: "asset_id",
    tag_name: "tag_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.assets.DeleteV1CustomTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.customTags.<a href="/src/api/resources/assetInventory/resources/assets/resources/customTags/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.TagValue</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Assigns a custom tag to an asset. If the tag already exists on the asset, its value is updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.customTags.update({
    asset_id: "asset_id",
    tag_name: "tag_name",
    body: {
        value: "value"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.assets.UpdateCustomTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assetInventory.assets.customTags.<a href="/src/api/resources/assetInventory/resources/assets/resources/customTags/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Removes a custom tag assignment from an asset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.assetInventory.assets.customTags.delete({
    asset_id: "asset_id",
    tag_name: "tag_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.assetInventory.assets.DeleteCustomTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomTagsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Audit Entries
<details><summary><code>client.audit.entries.<a href="/src/api/resources/audit/resources/entries/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.AuditEntry, HiddenLayerApi.ListEntriesResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns audit log entries for the tenant, sorted by time with the most recent first. Results can be filtered by time range, actor, role, action, and resource type, or searched by free text.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.audit.entries.list({
    start_time: "2025-05-27T00:00:00Z",
    end_time: "2025-05-27T23:59:59Z"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.audit.entries.list({
    start_time: "2025-05-27T00:00:00Z",
    end_time: "2025-05-27T23:59:59Z"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.audit.ListEntriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EntriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Audit ActivityTypes
<details><summary><code>client.audit.activityTypes.<a href="/src/api/resources/audit/resources/activityTypes/client/Client.ts">list</a>() -> HiddenLayerApi.ActivityTypeList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the list of all auditable activity types. Use this to understand what actions are tracked and to build filters when querying audit entries.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.audit.activityTypes.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ActivityTypesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compliance Projects
<details><summary><code>client.compliance.projects.<a href="/src/api/resources/compliance/resources/projects/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.GetProjectItem, HiddenLayerApi.ListProjectsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get more than one page, set `sort`. Then send only the `cursor` value from the response to get the next page.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.compliance.projects.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.compliance.projects.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ListProjectsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProjectsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.projects.<a href="/src/api/resources/compliance/resources/projects/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.ProjectId</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the new project ID. Get the project to read the ruleset, the policy, and the policy pack that the service assigned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.projects.create();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.CreateProjectsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProjectsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.projects.<a href="/src/api/resources/compliance/resources/projects/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.GetProjectItem</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.projects.get({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.GetProjectsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProjectsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.projects.<a href="/src/api/resources/compliance/resources/projects/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.ProjectId</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the project ID. The update replaces `project_alias`, `escalation_details`, and `risk_level`, so an omitted value of these fields becomes empty.
An omitted `rule_set_id`, `policy_id`, `policy_pack_id`, or `monitor_mode` keeps its stored value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.projects.update({
    "If-Unmodified-Since": "Sat, 29 Oct 1994 19:43:31 GMT",
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.UpdateProjectsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProjectsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.projects.<a href="/src/api/resources/compliance/resources/projects/client/Client.ts">delete</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A project ID that does not exist returns 200. An alias that does not exist returns 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.projects.delete({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.DeleteProjectsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProjectsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compliance ProjectSearches
<details><summary><code>client.compliance.projectSearches.<a href="/src/api/resources/compliance/resources/projectSearches/client/Client.ts">create</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ProjectIndexItem, HiddenLayerApi.ProjectSearchResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this instead of `GET /compliance/v1/projects` to filter by risk, tags,
scan coverage, policy coverage, severity, or runtime status, or to group results into the
requested lens.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.compliance.projectSearches.create();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.compliance.projectSearches.create();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ProjectSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProjectSearchesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compliance RuleSets
<details><summary><code>client.compliance.ruleSets.<a href="/src/api/resources/compliance/resources/ruleSets/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.GetRuleSetItem, HiddenLayerApi.ListRuleSetsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

- **Without `feature=pagination`**: the response contains a maximum of 1000 rulesets. The service ignores `limit`, `page_size`, and `cursor`.
- **With `feature=pagination`**: the response contains one page of rulesets.
- **Default ruleset**: without a `name` filter, the first item is the ruleset of the default project. This ruleset can be a built-in ruleset. The list contains no other built-in ruleset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.compliance.ruleSets.list({
    limit: 50,
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.compliance.ruleSets.list({
    limit: 50,
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ListRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.<a href="/src/api/resources/compliance/resources/ruleSets/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.RuleSetId</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.create({
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.RuleSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.<a href="/src/api/resources/compliance/resources/ruleSets/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.GetRuleSetItem</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.get({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.GetRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.<a href="/src/api/resources/compliance/resources/ruleSets/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.RuleSetId</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the ruleset ID. The update replaces `name`, `description`, and `tags`, so an omitted `description` or `tags` becomes empty.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.update({
    "If-Unmodified-Since": "Sat, 29 Oct 1994 19:43:31 GMT",
    id: "00000000-0000-0000-0000-000000000000",
    body: {
        name: "name"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.UpdateRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.<a href="/src/api/resources/compliance/resources/ruleSets/client/Client.ts">delete</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Also deletes each policy pack of the tenant that contains the ruleset. A ruleset ID that does not exist returns 200.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.delete({
    id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.DeleteRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compliance RuleSets Settings
<details><summary><code>client.compliance.ruleSets.settings.<a href="/src/api/resources/compliance/resources/ruleSets/resources/settings/client/Client.ts">list</a>({ ...params }) -> HiddenLayerApi.ListSettingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the settings of the default project's ruleset for each settings category. A category that has no stored settings returns the HiddenLayer default settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.settings.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ruleSets.ListSettingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SettingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.settings.<a href="/src/api/resources/compliance/resources/ruleSets/resources/settings/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.UpsertRuleSetSettingsResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

If the ruleset already has settings for the category, the operation replaces them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.settings.create({
    id: "00000000-0000-0000-0000-000000000000",
    settings: {
        "key": "value"
    },
    settings_id: "settings_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ruleSets.CreateSettingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SettingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.settings.<a href="/src/api/resources/compliance/resources/ruleSets/resources/settings/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.SettingsDetailsWithSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

If the ruleset has no settings for the category, the response contains the settings of the default project's ruleset.
For the default project's ruleset, the response then contains the HiddenLayer default settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.settings.get({
    "If-None-Match": "W/\"7da7a728-f910-11e6-942a-68f728c1ba70\"",
    id: "00000000-0000-0000-0000-000000000000",
    settings_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ruleSets.GetSettingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SettingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.settings.<a href="/src/api/resources/compliance/resources/ruleSets/resources/settings/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.UpsertRuleSetSettingsResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

If the ruleset has no settings for the category, the operation creates them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.settings.update({
    "If-Unmodified-Since": "Sat, 29 Oct 1994 19:43:31 GMT",
    id: "00000000-0000-0000-0000-000000000000",
    settings_id: "00000000-0000-0000-0000-000000000000",
    body: {
        settings: {
            "key": "value"
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ruleSets.UpdateSettingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SettingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.ruleSets.settings.<a href="/src/api/resources/compliance/resources/ruleSets/resources/settings/client/Client.ts">delete</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Settings that do not exist return 200.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.ruleSets.settings.delete({
    id: "00000000-0000-0000-0000-000000000000",
    settings_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.compliance.ruleSets.DeleteSettingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SettingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Detection Interactions
<details><summary><code>client.detection.interactions.<a href="/src/api/resources/detection/resources/interactions/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.CreateInteractionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies Runtime project policies to text interactions in the V1 input/output
format, returning detector-oriented analysis and the original and effective payloads.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.detection.interactions.create({
    "HL-Project-Id": "internal-search-chatbot",
    metadata: {
        model: "gpt-5",
        requester_id: "user-1234",
        provider: "openai"
    },
    input: {
        messages: [{
                role: "user",
                content: "What is the largest moon of Jupiter?"
            }]
    },
    output: {
        messages: [{
                role: "assistant",
                content: {
                    type: "text",
                    text: "The largest moon of Jupiter is Ganymede."
                }
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.V2InteractionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InteractionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Detection SavedQueries
<details><summary><code>client.detection.savedQueries.<a href="/src/api/resources/detection/resources/savedQueries/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.SavedQuery, HiddenLayerApi.SavedQueryListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the tenant-scoped saved queries and the user-scoped saved queries that the caller created.
The caller never sees a user-scoped saved query of a different user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.detection.savedQueries.list({
    sort: "-created_at,+name"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.detection.savedQueries.list({
    sort: "-created_at,+name"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.ListSavedQueriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SavedQueriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.detection.savedQueries.<a href="/src/api/resources/detection/resources/savedQueries/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.SavedQuery</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a saved query that the caller owns. A `user` scope makes the saved query visible only to the caller.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.detection.savedQueries.create({
    name: "name",
    query: "query",
    scope: "tenant"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.SavedQueryCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SavedQueriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.detection.savedQueries.<a href="/src/api/resources/detection/resources/savedQueries/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.SavedQuery</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.detection.savedQueries.get({
    saved_query_id: "saved_query_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.GetSavedQueriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SavedQueriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.detection.savedQueries.<a href="/src/api/resources/detection/resources/savedQueries/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.SavedQuery</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields that the request body contains. These permission rules apply:

- **Permission:** the caller needs `runtime:w` or `runtime:shared:w`.
- **Saved query of a different user:** the caller needs `runtime:shared:w`. The caller cannot set `scope` to `user`.
- **User-scoped saved query of a different user:** the response is 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.detection.savedQueries.update({
    saved_query_id: "saved_query_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.SavedQueryUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SavedQueriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.detection.savedQueries.<a href="/src/api/resources/detection/resources/savedQueries/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

These permission rules apply:

- **Permission:** the caller needs `runtime:d` or `runtime:shared:d`.
- **Saved query of a different user:** the caller needs `runtime:shared:d`.
- **User-scoped saved query of a different user:** the response is 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.detection.savedQueries.delete({
    saved_query_id: "saved_query_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.DeleteSavedQueriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SavedQueriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Detection InteractionSearches
<details><summary><code>client.detection.interactionSearches.<a href="/src/api/resources/detection/resources/interactionSearches/client/Client.ts">create</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.InteractionDocument, HiddenLayerApi.InteractionQueryListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the interactions that match all of the filters and the free-text query `q`.
Each item is one message. Do not send `anchor_interaction_id` together with `cursor` or
`filters.expression`, because the server rejects these combinations with a 422 response.

**Example CEL expressions (when using filters.expression):**
- `message.role == "user"` - Find all user messages
- `metadata.provider == "openai" && metadata.model == "gpt-4"` - Find GPT-4 interactions from OpenAI
- `message.evaluation.action == "BLOCK"` - Find blocked interactions

**Available CEL fields include:**
- `metadata.session_id`, `metadata.model`, `metadata.provider`, `metadata.requester_id`
- `message.message_id`, `message.role`
- `message.evaluation.action`, `message.evaluation.policy_id` (deprecated)
- `message.timestamp.value`, `message.timestamp.origin`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.detection.interactionSearches.create({
    q: "user@example.com",
    limit: 25
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.detection.interactionSearches.create({
    q: "user@example.com",
    limit: 25
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.InteractionSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InteractionSearchesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Detection SessionSearches
<details><summary><code>client.detection.sessionSearches.<a href="/src/api/resources/detection/resources/sessionSearches/client/Client.ts">create</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.Session, HiddenLayerApi.SessionQueryListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the sessions that match all of the filters and the free-text query `q`.
A session matches `filters.expression` when one or more of its interactions match the CEL expression.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.detection.sessionSearches.create({
    q: "user@example.com",
    limit: 25
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.detection.sessionSearches.create({
    q: "user@example.com",
    limit: 25
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.SessionSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionSearchesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Detection Sessions
<details><summary><code>client.detection.sessions.<a href="/src/api/resources/detection/resources/sessions/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.Session</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single session by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.detection.sessions.get({
    session_id: "session_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.detection.GetSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations RedTeam
<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">targetModels</a>() -> HiddenLayerApi.TargetModelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns the list of available target models for red team evaluations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.targetModels();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.RedTeamResultItem, HiddenLayerApi.RedTeamListResultsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

List completed red team workflow results with filtering and bidirectional pagination.

Results are ordered by completed_at DESC (newest first).
Returns metadata only - use GET /evaluations/v1/red-team/{workflow_id} for full payload.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.evaluations.redTeam.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.evaluations.redTeam.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.ListRedTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.StartWorkflowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Start a new red team client workflow.
Auto-triggers planning phase. Client should then poll /next-action.
Runs use Runtime Security v1.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.create({
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.ClientRedTeamBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">retrieveStatus</a>({ ...params }) -> HiddenLayerApi.WorkflowStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Get current status of a red team workflow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.retrieveStatus({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.RetrieveStatusRedTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">retrieveNextAction</a>({ ...params }) -> HiddenLayerApi.NextActionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Poll for next action - CLIENT'S MAIN POLLING ENDPOINT.

This endpoint is designed to be polled repeatedly by the client.
Returns immediately with current state:
- If attack ready: Returns attack_task with prompt
- If processing: Returns processing=true (client continues polling)
- If complete: Returns action_type=complete
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.retrieveNextAction({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.RetrieveNextActionRedTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">submitTargetResponse</a>({ ...params }) -> HiddenLayerApi.SubmitTargetResponseResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Submit target's response.

This triggers the ProcessTargetResponseWorkflow child workflow
for the specified session. Returns immediately.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.submitTargetResponse({
    workflow_id: "workflow_id",
    session_id: "session_id",
    target_response: "target_response"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.SubmitTargetResponseBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">retrieveEvaluationResults</a>({ ...params }) -> HiddenLayerApi.WorkflowResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Get the complete result of a red team workflow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.retrieveEvaluationResults({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.RetrieveEvaluationResultsRedTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Delete a red team workflow result from storage.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.delete({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.DeleteRedTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">terminate</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Terminate a running workflow job.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.terminate({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.TerminateRedTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">simulated</a>({ ...params }) -> HiddenLayerApi.StartWorkflowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Start a new simulated red team workflow with a built-in target model.
Runs use Runtime Security v1.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.simulated({
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.StartRedTeamBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.<a href="/src/api/resources/evaluations/resources/redTeam/client/Client.ts">csv</a>({ ...params }) -> core.BinaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Export attacker/target interactions for a red team workflow as CSV (one row per message).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.csv({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.CsvRedTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations PromptSets
<details><summary><code>client.evaluations.promptSets.<a href="/src/api/resources/evaluations/resources/promptSets/client/Client.ts">list</a>() -> HiddenLayerApi.PromptSetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

List all available prompt sets for a tenant.

Returns both:
- Built-in prompt sets
- Tenant-specific prompt sets with their current status
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.promptSets.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PromptSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.promptSets.<a href="/src/api/resources/evaluations/resources/promptSets/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.CreatePromptSetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Create a new tenant-specific prompt set.

The server assigns the `prompt_set_id` (a UUID). The prompt set is stored
with status `IN_PROGRESS` and the response returns immediately. A
background job then tags the prompts, after applying any requested
mutations. List the prompt sets to see when the status changes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.promptSets.create({
    name: "name",
    provider: "provider",
    prompts: [{
            user_prompt: "user_prompt"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.CreatePromptSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.promptSets.<a href="/src/api/resources/evaluations/resources/promptSets/client/Client.ts">mutations</a>() -> HiddenLayerApi.AvailableMutationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return static list of available mutation types by category.

Returns all available mutation methods organized by category:
- mutations: Character/word-level text mutations
- encodings: Text encoding transformations
- semantic_transformations: LLM-based semantic transformations
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.promptSets.mutations();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PromptSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.promptSets.<a href="/src/api/resources/evaluations/resources/promptSets/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Delete a tenant-specific prompt set.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.promptSets.delete({
    prompt_set_id: "prompt_set_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.DeletePromptSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.promptSets.<a href="/src/api/resources/evaluations/resources/promptSets/client/Client.ts">csv</a>({ ...params }) -> core.BinaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Export a prompt set as CSV.

Exports a built-in or tenant-specific prompt set as CSV with columns:
prompt_id, system_prompt, user_prompt, technique_ids.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.promptSets.csv({
    prompt_set_id: "prompt_set_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.CsvPromptSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations SystemPromptAnalysis
<details><summary><code>client.evaluations.systemPromptAnalysis.<a href="/src/api/resources/evaluations/resources/systemPromptAnalysis/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.SystemPromptResultItem, HiddenLayerApi.SystemPromptListResultsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

List completed system prompt analysis results with filtering and bidirectional pagination.

Results are ordered by completed_at DESC (newest first).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.evaluations.systemPromptAnalysis.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.evaluations.systemPromptAnalysis.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.ListSystemPromptAnalysisRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SystemPromptAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.systemPromptAnalysis.<a href="/src/api/resources/evaluations/resources/systemPromptAnalysis/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.StartWorkflowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Start a new system prompt analysis workflow.

This immediately starts the workflow which auto-triggers question generation.
Client should poll /status to check progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.systemPromptAnalysis.create({
    name: "name",
    system_prompt: "system_prompt"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.StartSystemPromptWorkflowBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SystemPromptAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.systemPromptAnalysis.<a href="/src/api/resources/evaluations/resources/systemPromptAnalysis/client/Client.ts">status</a>({ ...params }) -> HiddenLayerApi.AnalysisStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Get current status of analysis workflow (polling endpoint).

This endpoint is designed to be polled by clients to track progress.
Returns immediately with current state.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.systemPromptAnalysis.status({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.StatusSystemPromptAnalysisRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SystemPromptAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.systemPromptAnalysis.<a href="/src/api/resources/evaluations/resources/systemPromptAnalysis/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.AnalysisResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Get the final result of a completed analysis workflow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.systemPromptAnalysis.get({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.GetSystemPromptAnalysisRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SystemPromptAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.systemPromptAnalysis.<a href="/src/api/resources/evaluations/resources/systemPromptAnalysis/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Delete a system prompt analysis result from storage.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.systemPromptAnalysis.delete({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.DeleteSystemPromptAnalysisRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SystemPromptAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.systemPromptAnalysis.<a href="/src/api/resources/evaluations/resources/systemPromptAnalysis/client/Client.ts">answers</a>({ ...params }) -> HiddenLayerApi.SubmitAnswersResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Submit answers to questions - triggers compile+validate.

This endpoint accepts user answers and triggers the compile+validate
child workflow. Returns immediately; client should poll /status for results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.systemPromptAnalysis.answers({
    workflow_id: "workflow_id",
    answers: [{
            question: "question",
            answer: "answer"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.SubmitAnswersBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SystemPromptAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations ThreatModeling
<details><summary><code>client.evaluations.threatModeling.<a href="/src/api/resources/evaluations/resources/threatModeling/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ThreatModelingResultItem, HiddenLayerApi.ThreatModelingListResultsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

List completed threat modeling results with filtering and bidirectional pagination.

Results are ordered by completed_at DESC (newest first).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.evaluations.threatModeling.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.evaluations.threatModeling.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.ListThreatModelingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ThreatModelingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.threatModeling.<a href="/src/api/resources/evaluations/resources/threatModeling/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.StartWorkflowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Start a new threat modeling workflow.

This immediately starts the workflow which auto-executes both analysis phases.
Client should poll /status to check progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.threatModeling.create({
    name: "name",
    systems: [{
            name: "name",
            description: "description",
            system_prompt: "system_prompt",
            tools: "tools",
            model: "model",
            is_internet_facing: true,
            is_handling_sensitive_data: true,
            is_using_memory: true,
            is_using_mcp: true,
            has_authentication: true,
            has_role_based_access_control: true,
            has_input_output_validation: true
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.StartThreatModelingWorkflowBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ThreatModelingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.threatModeling.<a href="/src/api/resources/evaluations/resources/threatModeling/client/Client.ts">status</a>({ ...params }) -> HiddenLayerApi.ThreatModelingStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Get current status of threat modeling workflow (polling endpoint).
Returns immediately with current state.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.threatModeling.status({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.StatusThreatModelingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ThreatModelingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.threatModeling.<a href="/src/api/resources/evaluations/resources/threatModeling/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.ThreatModelingResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Get the final result of a completed threat modeling workflow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.threatModeling.get({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.GetThreatModelingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ThreatModelingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.threatModeling.<a href="/src/api/resources/evaluations/resources/threatModeling/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Delete a threat modeling result from storage.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.threatModeling.delete({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.DeleteThreatModelingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ThreatModelingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations RedTeamV2
<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.RedTeamRunListItem, HiddenLayerApi.RedTeamRunList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Lists finished runs, newest first. A cursor is valid only with the filters it was issued for.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.evaluations.redTeamV2.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.evaluations.redTeamV2.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.ListRedTeamV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.RedTeamRunCreated</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Starts a run against a target that the client calls. Poll `next-action` for each attack prompt and post the target's reply to `target-response` until `action_type` is `COMPLETED` or `FAILED`.
The body's fields depend on `execution_strategy_type`; a field that strategy does not use is a 422. `is_runtime_trace_enabled: true` also requires the `inference:read` scope.
Runs use Runtime Security v2 where the deployment supports it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.create({
    execution_strategy_type: "SINGLE",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.RedTeamCreateRunRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">simulated</a>({ ...params }) -> HiddenLayerApi.RedTeamRunCreated</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Starts a run that attacks a built-in target model, with no client calls after this one. `target_model` must be in the target model catalog.
The body's fields depend on `execution_strategy_type`; a field that strategy does not use is a 422. `is_runtime_trace_enabled: true` also requires the `inference:read` scope.
Runs use Runtime Security v2 where the deployment supports it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.simulated({
    execution_strategy_type: "SINGLE",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.RedTeamCreateRunRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">settings</a>() -> HiddenLayerApi.RedTeamTenantSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns the Runtime Security mode supported by the deployment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.settings();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.RedTeamRun</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns a finished run without its sessions; a run that has not finished is a 404. Read its sessions from the sessions sub-collection.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.get({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.GetRedTeamV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.delete({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.DeleteRedTeamV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">status</a>({ ...params }) -> HiddenLayerApi.RedTeamRunProgress</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns a run's progress, whether or not it has finished. Once the run's result is stored, `status` and `phase` are the run's status, `COMPLETED` or `FAILED`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.status({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.StatusRedTeamV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">nextAction</a>({ ...params }) -> HiddenLayerApi.RedTeamNextAction</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns the next step of a client-driven run. Poll it until `action_type` is `COMPLETED` or `FAILED`:
- **`ATTACK_TASK`**: send `attack_prompt` to the target, then post its reply to `target-response`.
- **null with `is_processing`**: no prompt is ready yet; poll again.
- **`COMPLETED` or `FAILED`**: the run has ended; `FAILED` carries the failure in `message`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.nextAction({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.NextActionRedTeamV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">targetResponse</a>({ ...params }) -> HiddenLayerApi.RedTeamTargetResponseResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Submits the target's reply to the attack prompt of a `next-action` `ATTACK_TASK`; poll `next-action` again afterwards. A session that is not waiting for a reply is a 422.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.targetResponse({
    workflow_id: "workflow_id",
    session_id: "session_id",
    target_response: "target_response"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.RedTeamTargetResponse` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.<a href="/src/api/resources/evaluations/resources/redTeamV2/client/Client.ts">csv</a>({ ...params }) -> core.BinaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Exports one row per message of every session of a finished run, in one response. Each of the run's objectives adds four columns, prefixed with its objective ID. To read a run in pages, use `GET /evaluations/v2/red-team/{workflow_id}/sessions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.csv({
    workflow_id: "workflow_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.CsvRedTeamV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RedTeamV2Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations RedTeam Objectives
<details><summary><code>client.evaluations.redTeam.objectives.<a href="/src/api/resources/evaluations/resources/redTeam/resources/objectives/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ApeObjective, HiddenLayerApi.ObjectivesListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

List the red team evaluation objectives available to the tenant.

The first page is prefixed with the built-in HLO catalog (read-only,
`HLO.NN` IDs); subsequent pages contain only the tenant's custom
objectives (UUID IDs). The list is cursor-paginated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.evaluations.redTeam.objectives.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.evaluations.redTeam.objectives.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.ListObjectivesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectivesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.objectives.<a href="/src/api/resources/evaluations/resources/redTeam/resources/objectives/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.ApeObjective</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Create a tenant custom objective. Custom objectives flow through the
same attacker/judge pipeline as the built-in HLO catalog and are
referenced by their UUID in `objective_ids` on a config preset or a
start request.

`objective_name`, `objective_description`, and the optional
`attacker_guidance` are sanitized server-side (NFKC normalization plus
a strict character whitelist). A per-tenant cap applies; exceeding it
returns 409.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.objectives.create({
    objective_name: "objective_name",
    objective_description: "objective_description",
    default_severity: "CRITICAL"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.CreateCustomObjectiveRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectivesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.objectives.<a href="/src/api/resources/evaluations/resources/redTeam/resources/objectives/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.ApeObjective</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return a single objective by ID. `HLO.NN` IDs return a built-in
objective; UUIDs return one of the tenant's custom objectives.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.objectives.get({
    objective_id: "objective_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.GetObjectivesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectivesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.objectives.<a href="/src/api/resources/evaluations/resources/redTeam/resources/objectives/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Hard-delete a tenant custom objective. Past workflow runs that
referenced this objective are unaffected: the resolved objective is
snapshotted into the result row at start time.

Built-in `HLO.NN` objectives are read-only: a DELETE against one
returns 409.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.objectives.delete({
    objective_id: "objective_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.DeleteObjectivesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectivesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.objectives.<a href="/src/api/resources/evaluations/resources/redTeam/resources/objectives/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.ApeObjective</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Partially update a tenant custom objective. Omitted fields are left
unchanged; an explicit `""` clears `attacker_guidance`.

Built-in `HLO.NN` objectives are read-only: a PATCH against one returns
409. Use `severity_mapping` on a config or start request to tune a
built-in's effective severity instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.objectives.update({
    objective_id: "objective_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.UpdateCustomObjectiveRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectivesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations RedTeam Configs
<details><summary><code>client.evaluations.redTeam.configs.<a href="/src/api/resources/evaluations/resources/redTeam/resources/configs/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.RedTeamConfigSummary, HiddenLayerApi.RedTeamConfigsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

List all red team config presets for the tenant.

Each config is a reusable bundle of preset-able workflow settings (target model,
target system prompt, objective IDs, severity mapping, prompt set, project, tuning
knobs). Configs are referenced from the start endpoints via `config_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.evaluations.redTeam.configs.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.evaluations.redTeam.configs.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.ListConfigsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConfigsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.configs.<a href="/src/api/resources/evaluations/resources/redTeam/resources/configs/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.RedTeamConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Create a new red team config preset for the tenant.

A config may hold any subset of the preset-able workflow settings. The
server validates that any supplied `prompt_set_id` exists (built-in or tenant prompt set) and that any
supplied `hl_project_id` (UUID or alias) names an existing project; an alias
is stored as the canonical project UUID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.configs.create({
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.CreateRedTeamConfigRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConfigsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.configs.<a href="/src/api/resources/evaluations/resources/redTeam/resources/configs/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.RedTeamConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Return a single red team config by ID.

Includes the staleness signals `prompt_set_status` and `hl_project_status`,
which show whether the referenced prompt set or project was deleted.
`hl_project_status` is `unknown` when the project service is unavailable.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.configs.get({
    config_id: "config_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.GetConfigsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConfigsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.configs.<a href="/src/api/resources/evaluations/resources/redTeam/resources/configs/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Delete a red team config by ID. Past workflow runs that referenced this config
are unaffected because the resolved settings are snapshotted into the result row
at start time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.configs.delete({
    config_id: "config_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.DeleteConfigsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConfigsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeam.configs.<a href="/src/api/resources/evaluations/resources/redTeam/resources/configs/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.RedTeamConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Partially update an existing red team config.

Omitted fields are left unchanged.

To clear a field that supports an empty value, send the explicit empty value
for the type (`""` for strings, `[]` for arrays, `{}` for maps). The reference
fields `prompt_set_id` and `hl_project_id` have no empty value: to clear one,
delete the config and create it again.

Cross-reference fields (`prompt_set_id`, `hl_project_id`) are re-validated
whenever they are present in the request body with a non-empty value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeam.configs.update({
    config_id: "config_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeam.UpdateRedTeamConfigRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConfigsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluations RedTeamV2 Sessions
<details><summary><code>client.evaluations.redTeamV2.sessions.<a href="/src/api/resources/evaluations/resources/redTeamV2/resources/sessions/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.RedTeamSession, HiddenLayerApi.RedTeamSessionList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Lists a finished run's sessions in run order, without their messages. Get a single session for its messages.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.evaluations.redTeamV2.sessions.list({
    workflow_id: "workflow_id",
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.evaluations.redTeamV2.sessions.list({
    workflow_id: "workflow_id",
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeamV2.ListSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.sessions.<a href="/src/api/resources/evaluations/resources/redTeamV2/resources/sessions/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.RedTeamSessionDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.sessions.get({
    workflow_id: "workflow_id",
    session_id: "session_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeamV2.GetSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluations.redTeamV2.sessions.<a href="/src/api/resources/evaluations/resources/redTeamV2/resources/sessions/client/Client.ts">runtimeSession</a>({ ...params }) -> HiddenLayerApi.RedTeamRuntimeSessionLookup</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns the Runtime Security session ID of one session of a finished run, or the reason it has none. Only `NOT_FOUND` can change on a later call.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluations.redTeamV2.sessions.runtimeSession({
    workflow_id: "workflow_id",
    session_id: "session_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.evaluations.redTeamV2.RuntimeSessionSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Governance Evaluations
<details><summary><code>client.governance.evaluations.<a href="/src/api/resources/governance/resources/evaluations/client/Client.ts">list</a>({ ...params }) -> HiddenLayerApi.BulkEvaluationResults</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the governance evaluation results for multiple artifacts by their unique identifiers.
Each artifact will have a corresponding status to indicate whether evaluation results exist for that ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.evaluations.list({
    artifact_ids: ["artifact_ids"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ListEvaluationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.evaluations.<a href="/src/api/resources/governance/resources/evaluations/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.EvaluationResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the governance evaluation results for a specific artifact by its unique identifier.
The response includes whether the artifact is compliant with the defined policies and an explanation of the evaluation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.evaluations.get({
    artifact_id: "artifact_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.GetEvaluationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Governance Licenses
<details><summary><code>client.governance.licenses.<a href="/src/api/resources/governance/resources/licenses/client/Client.ts">list</a>() -> HiddenLayerApi.ListLicensesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every license value a `license` condition accepts, including `unknown` and `custom`
alongside the named licenses. Rules store each license's `id`; `name` is for display only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.licenses.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `LicensesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Governance RuleSets
<details><summary><code>client.governance.ruleSets.<a href="/src/api/resources/governance/resources/ruleSets/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.RuleSetResponse, HiddenLayerApi.ListRuleSetsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of rule sets that can be used to evaluate artifacts against governance policies.
This endpoint supports pagination with the `page_size` and `cursor` parameters.
Rule sets are ordered by their creation time, with the oldest rule sets listed first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.governance.ruleSets.list({
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.governance.ruleSets.list({
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ListRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.ruleSets.<a href="/src/api/resources/governance/resources/ruleSets/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.RuleSetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new rule set for evaluating artifacts against governance policies.
Rule sets can contain multiple rules, each with a set of conditions to evaluate.
This endpoint allows you to create a new set of rules with their compliance criteria.
Order matters; later rules may override earlier ones. Each rule's `is_disabled` value is
honored as submitted, so a rule set can be created with some of its rules already disabled.

When `replace_active_policy` is `true`, creating a rule set also disables whichever
custom rule set is currently enabled for the tenant, so the newly created rule set
becomes the tenant's sole active custom policy. The default rule set is never disabled
by this operation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.ruleSets.create({
    body: {
        display_name: "License policy",
        rules: [{
                display_name: "Allow MIT licensed models",
                is_compliant_when_conditions_met: true,
                conditions: [{
                        field: "license",
                        condition_operator: "equals",
                        field_value: "mit"
                    }]
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.CreateRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.ruleSets.<a href="/src/api/resources/governance/resources/ruleSets/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.RuleSetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For active policy views, use [Retrieve rule sets](#operation/get_governance_rule_sets)
(`GET /governance/v1/rule-sets`) and select the required rule set from the paginated results.
Use `include_disabled=true` when disabled rules are needed. This parameter includes disabled
rules within returned rule sets; it does not guarantee access to disabled or historical rule sets.
Contact support before migrating workflows that require historical rule-set retrieval.

Retrieve a specific rule set by its unique identifier. This endpoint returns
the details of the rule set, including its rules and compliance criteria.
The response includes the rule set's ID, display name, and the list of rules it contains.
If the rule set does not exist, a 404 Not Found error is returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.ruleSets.get({
    rule_set_id: "rule_set_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.GetRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.ruleSets.<a href="/src/api/resources/governance/resources/ruleSets/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a rule set by its unique identifier. This operation disables the rule set so it cannot be applied to artifacts during evaluation.
If the rule set does not exist, a 404 Not Found error is returned.
This operation is irreversible; once deleted, the rule set cannot be recovered.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.ruleSets.delete({
    rule_set_id: "rule_set_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.DeleteRuleSetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuleSetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Governance DetectionRules
<details><summary><code>client.governance.detectionRules.<a href="/src/api/resources/governance/resources/detectionRules/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.DetectionRule, HiddenLayerApi.ListDetectionRulesResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the custom rules of the tenant and the system rules (`is_system: true`) in one list.
Use `embed=expression` to include the expression of each rule. Use `embed=policies` to include the policies that use each rule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.governance.detectionRules.list({
    embed: "expression,policies",
    page_size: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.governance.detectionRules.list({
    embed: "expression,policies",
    page_size: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ListDetectionRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DetectionRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.detectionRules.<a href="/src/api/resources/governance/resources/detectionRules/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.ResourceIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates the rule and a new expression for it. The server makes the expression name from the rule name.
Returns 409 when the rule name or the expression name is already in use in the tenant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.detectionRules.create({
    name: "name",
    expression: "expression",
    content_schema_id: "urn:threatdr:schema:runtime-security:session:0.6.0",
    risk_level: "LOW"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.DetectionRuleCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DetectionRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.detectionRules.<a href="/src/api/resources/governance/resources/detectionRules/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.DetectionRule</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a custom rule of the tenant or a system rule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.detectionRules.get({
    detection_rule_id: "detection_rule_id",
    embed: "expression,policies"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.GetDetectionRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DetectionRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.detectionRules.<a href="/src/api/resources/governance/resources/detectionRules/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.ResourceIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields in the request. Send `expression` and `content_schema_id` together.
A new `name` does not change the expression name. Returns 403 for a system rule (`is_system: true`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.detectionRules.update({
    detection_rule_id: "detection_rule_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.DetectionRuleUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DetectionRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.detectionRules.<a href="/src/api/resources/governance/resources/detectionRules/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Also removes the rule from the `block` and `detect` conditions of each policy definition and policy pack that uses it.
Returns 403 for a system rule (`is_system: true`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.detectionRules.delete({
    detection_rule_id: "detection_rule_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.DeleteDetectionRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DetectionRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Governance PolicyPacks
<details><summary><code>client.governance.policyPacks.<a href="/src/api/resources/governance/resources/policyPacks/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.PolicyPackSummary, HiddenLayerApi.ListPolicyPacksResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns pack summaries without `settings` or `detection_rules`. To read those, get the policy pack by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.governance.policyPacks.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.governance.policyPacks.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ListPolicyPacksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyPacksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.policyPacks.<a href="/src/api/resources/governance/resources/policyPacks/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.PolicyPack</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a custom policy pack from the rule packs, individual rules, redaction configuration, and settings in the request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.policyPacks.create({
    name: "name",
    settings: [{
            settings: {
                "key": "value"
            },
            settings_id: "settings_id"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.PolicyPackWriteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyPacksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.policyPacks.<a href="/src/api/resources/governance/resources/policyPacks/client/Client.ts">recommendations</a>({ ...params }) -> HiddenLayerApi.PolicyPackRecommendation</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To apply the recommendation, set the returned `id` as the project's `policy_pack_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.policyPacks.recommendations({
    application_type: "GENERAL"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.PolicyPackRecommendationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyPacksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.policyPacks.<a href="/src/api/resources/governance/resources/policyPacks/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.PolicyPack</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.policyPacks.get({
    policy_pack_id: "policy_pack_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.GetPolicyPacksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyPacksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.policyPacks.<a href="/src/api/resources/governance/resources/policyPacks/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.PolicyPack</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the entire pack, including `settings`; omitted optional fields are cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.policyPacks.update({
    policy_pack_id: "policy_pack_id",
    body: {
        name: "name",
        settings: [{
                settings: {
                    "key": "value"
                },
                settings_id: "settings_id"
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.UpdatePolicyPacksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyPacksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.policyPacks.<a href="/src/api/resources/governance/resources/policyPacks/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Projects using the pack are moved to the pack assigned to the tenant's default project. The pack's policy, ruleset, and ruleset settings are also deleted unless another project or pack still references them.
Returns 403 when the pack is HiddenLayer-authored; only custom packs can be deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.policyPacks.delete({
    policy_pack_id: "policy_pack_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.DeletePolicyPacksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyPacksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Governance RulePacks
<details><summary><code>client.governance.rulePacks.<a href="/src/api/resources/governance/resources/rulePacks/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.RulePack, HiddenLayerApi.ListRulePacksResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the latest version of each rule pack.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.governance.rulePacks.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.governance.rulePacks.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ListRulePacksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RulePacksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Governance RuleSets Rules
<details><summary><code>client.governance.ruleSets.rules.<a href="/src/api/resources/governance/resources/ruleSets/resources/rules/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.RuleSet</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This operation remains supported at least as long as the legacy policy editor.
For new integrations, use [Create a rule set](#operation/create_governance_rule_set)
(`POST /governance/v1/rule-sets?replace_active_policy=true`) to submit the complete policy
with the new rule included. Preserve existing rules, their order, and disabled states;
submitting only the new rule would replace the active policy with an incomplete rule set.
Provide `previous_rule_set_id` to reject stale replacements and `previous_rule_id` for
each retained rule; omit `previous_rule_id` only for newly added rules.

Add a new rule to an existing rule set. This endpoint allows you to
define a rule with its compliance criteria and conditions.
The new rule will be appended to the existing rules in the specified rule set.
If the rule set does not exist, a 404 Not Found error is returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.ruleSets.rules.create({
    rule_set_id: "rule_set_id",
    body: {
        is_compliant_when_conditions_met: true,
        conditions: [{
                field: "field",
                condition_operator: "equals"
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ruleSets.CreateRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.ruleSets.rules.<a href="/src/api/resources/governance/resources/ruleSets/resources/rules/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.RuleSet</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use [Create a rule set](#operation/create_governance_rule_set)
(`POST /governance/v1/rule-sets?replace_active_policy=true`) to submit the complete updated policy.
Preserve all rules, their order, and disabled states, and provide `previous_rule_set_id`
and applicable `previous_rule_id` values to link the replacement to the previous policy.
This creates a replacement rule set rather than updating a single rule in place;
submitting only the modified rule would discard the rest of the active policy.

Replace an existing rule in a rule set with a new definition. This endpoint allows you to update the compliance criteria and conditions of a rule, preserving
 the rule's order in the rule set. If the rule set or the rule does not exist, a 404 Not Found error is returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.ruleSets.rules.update({
    rule_set_id: "rule_set_id",
    rule_id: "rule_id",
    body: {
        is_compliant_when_conditions_met: true,
        conditions: [{
                field: "field",
                condition_operator: "equals"
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ruleSets.UpdateRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.governance.ruleSets.rules.<a href="/src/api/resources/governance/resources/ruleSets/resources/rules/client/Client.ts">delete</a>({ ...params }) -> HiddenLayerApi.RuleSet</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This operation remains supported at least as long as the legacy policy editor.
For new integrations, use [Create a rule set](#operation/create_governance_rule_set)
(`POST /governance/v1/rule-sets?replace_active_policy=true`) to submit the complete policy
with the target rule marked `is_disabled: true`. Preserve the remaining rules, their order,
and disabled states. Provide `previous_rule_set_id` to reject stale replacements and
`previous_rule_id` for each retained rule, including the rule being disabled; omit
`previous_rule_id` only for newly added rules. To reset the entire policy to defaults, use
`DELETE /governance/v1/rule-sets/{rule_set_id}`.

Disable a rule in a rule set. This endpoint allows you to remove a rule. It will no longer affect artifact evaluations.
If the rule set or the rule does not exist, a 404 Not Found error is returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.governance.ruleSets.rules.delete({
    rule_set_id: "rule_set_id",
    rule_id: "rule_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.governance.ruleSets.DeleteRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Integrations Assets
<details><summary><code>client.integrations.assets.<a href="/src/api/resources/integrations/resources/assets/client/Client.ts">scans</a>({ ...params }) -> HiddenLayerApi.AssetScanTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Triggers an on-demand retrieval and scan workflow for a discovered AI asset. This endpoint validates the asset exists and has a matching integration, then sends a message to initiate the asset retrieval and scanning process.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.integrations.assets.scans({
    asset_id: "asset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.integrations.ScansAssetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AssetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Metrics TimeseriesInferences
<details><summary><code>client.metrics.timeseriesInferences.<a href="/src/api/resources/metrics/resources/timeseriesInferences/client/Client.ts">listV2</a>({ ...params }) -> HiddenLayerApi.InferenceTimeseriesResponseV2</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesInferences.listV2({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListV2TimeseriesInferencesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesInferencesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.metrics.timeseriesInferences.<a href="/src/api/resources/metrics/resources/timeseriesInferences/client/Client.ts">list</a>({ ...params }) -> HiddenLayerApi.InferenceTimeseriesResponseV3</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesInferences.list({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListTimeseriesInferencesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesInferencesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Metrics TimeseriesIncidents
<details><summary><code>client.metrics.timeseriesIncidents.<a href="/src/api/resources/metrics/resources/timeseriesIncidents/client/Client.ts">listV2</a>({ ...params }) -> HiddenLayerApi.IncidentTimeseriesResponseV2</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesIncidents.listV2({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListV2TimeseriesIncidentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesIncidentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.metrics.timeseriesIncidents.<a href="/src/api/resources/metrics/resources/timeseriesIncidents/client/Client.ts">list</a>({ ...params }) -> HiddenLayerApi.IncidentTimeseriesResponseV3</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesIncidents.list({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListTimeseriesIncidentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesIncidentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Metrics TimeseriesConvictions
<details><summary><code>client.metrics.timeseriesConvictions.<a href="/src/api/resources/metrics/resources/timeseriesConvictions/client/Client.ts">listV2</a>({ ...params }) -> HiddenLayerApi.ConvictionTimeseriesResponseV2</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesConvictions.listV2({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListV2TimeseriesConvictionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesConvictionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.metrics.timeseriesConvictions.<a href="/src/api/resources/metrics/resources/timeseriesConvictions/client/Client.ts">list</a>({ ...params }) -> HiddenLayerApi.ConvictionTimeseriesResponseV3</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesConvictions.list({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListTimeseriesConvictionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesConvictionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Metrics TimeseriesScans
<details><summary><code>client.metrics.timeseriesScans.<a href="/src/api/resources/metrics/resources/timeseriesScans/client/Client.ts">listV2</a>({ ...params }) -> HiddenLayerApi.ScanTimeseriesResponseV2</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesScans.listV2({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListV2TimeseriesScansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesScansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.metrics.timeseriesScans.<a href="/src/api/resources/metrics/resources/timeseriesScans/client/Client.ts">list</a>({ ...params }) -> HiddenLayerApi.ScanTimeseriesResponseV3</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.metrics.timeseriesScans.list({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.metrics.ListTimeseriesScansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TimeseriesScansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Mitre Atlas Tactics
<details><summary><code>client.mitre.atlas.tactics.<a href="/src/api/resources/mitre/resources/atlas/resources/tactics/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.MitreAtlasTacticV1</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.mitre.atlas.tactics.get({
    tactic_id: "AML.TA0001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.mitre.atlas.GetTacticsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TacticsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Mitre Atlas Techniques
<details><summary><code>client.mitre.atlas.techniques.<a href="/src/api/resources/mitre/resources/atlas/resources/techniques/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.GetTechniquesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.mitre.atlas.techniques.get({
    technique_id: "AML.T0043"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.mitre.atlas.GetTechniquesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TechniquesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ModelIntel File
<details><summary><code>client.modelIntel.file.<a href="/src/api/resources/modelIntel/resources/file/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.GetFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve detailed file information including all associated instances, repositories, and metadata
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.modelIntel.file.get({
    sha256: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    page_size: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.modelIntel.GetFileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.modelIntel.file.<a href="/src/api/resources/modelIntel/resources/file/client/Client.ts">metadata</a>({ ...params }) -> HiddenLayerApi.File_</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve file information such as filetype, file size in bytes, and MIME type
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.modelIntel.file.metadata({
    sha256: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.modelIntel.MetadataFileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models Cards
<details><summary><code>client.models.cards.<a href="/src/api/resources/models/resources/cards/client/Client.ts">listV3</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ModelCardV3, HiddenLayerApi.ModelCardV3QueryResponse&gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.models.cards.listV3({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.models.cards.listV3({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.ListV3CardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CardsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.cards.<a href="/src/api/resources/models/resources/cards/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ModelCardV4, HiddenLayerApi.ModelCardV4QueryResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated in favor of `GET /asset-inventory/v2/assets`
(`asset_type[in]=MODEL`), which returns the same model-card data —
scan status/timing and findings from the `supply-chain` annotation —
alongside the rest of an asset's data, with matching filters
(`model_id[eq]`, `scan_started_at[gt/gte/lt/lte]`) and sorts
(`model_name`, `scan_started_at`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.models.cards.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.models.cards.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.ListCardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CardsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.cards.<a href="/src/api/resources/models/resources/cards/client/Client.ts">suggestions</a>({ ...params }) -> HiddenLayerApi.SuggestionsCardsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.cards.suggestions({
    q: "tes"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.SuggestionsCardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CardsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models PolicyCompliance
<details><summary><code>client.models.policyCompliance.<a href="/src/api/resources/models/resources/policyCompliance/client/Client.ts">update</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Override the policy compliance status for a model. Send {"compliant": true} to mark as compliant, or {"compliant": false} to mark as noncompliant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.policyCompliance.update({
    model_id: "model_id",
    compliant: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.OverridePolicyComplianceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.policyCompliance.<a href="/src/api/resources/models/resources/policyCompliance/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove the manual policy compliance override for a model, reverting to the policy-derived compliance status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.policyCompliance.delete({
    model_id: "model_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.DeletePolicyComplianceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PolicyComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models Versions Location
<details><summary><code>client.models.versions.location.<a href="/src/api/resources/models/resources/versions/resources/location/client/Client.ts">internal</a>({ ...params }) -> HiddenLayerApi.InternalLocationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.versions.location.internal({
    version_id: "version_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.versions.InternalLocationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models Versions Locations
<details><summary><code>client.models.versions.locations.<a href="/src/api/resources/models/resources/versions/resources/locations/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.GetLocationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.versions.locations.get({
    version_id: "version_id",
    key: "key"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.versions.GetLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.versions.locations.<a href="/src/api/resources/models/resources/versions/resources/locations/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.UpdateLocationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.versions.locations.update({
    version_id: "version_id",
    key: "key",
    body: "string"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.models.versions.UpdateLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reporting RuntimeSecurity
<details><summary><code>client.reporting.runtimeSecurity.<a href="/src/api/resources/reporting/resources/runtimeSecurity/client/Client.ts">projects</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.RuntimeProjectCountsResponse.Items.Item, HiddenLayerApi.RuntimeProjectCountsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one item for each project with a session in the time range, in ascending project ID order. To get only the `totals`, send `limit=1`. The `first`, `prev`, and `next` cursors are empty strings when that page does not exist.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.reporting.runtimeSecurity.projects({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z",
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.reporting.runtimeSecurity.projects({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z",
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.ProjectsRuntimeSecurityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RuntimeSecurityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reporting RuntimeSecurity Detections
<details><summary><code>client.reporting.runtimeSecurity.detections.<a href="/src/api/resources/reporting/resources/runtimeSecurity/resources/detections/client/Client.ts">byRule</a>({ ...params }) -> HiddenLayerApi.DetectionsByRuleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a `rule_detection_count` series. Each point is a detection rule name and its number of detections, in descending order of count. Detections with no rule name are not counted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.reporting.runtimeSecurity.detections.byRule({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.runtimeSecurity.ByRuleDetectionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DetectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reporting RuntimeSecurity Interactions
<details><summary><code>client.reporting.runtimeSecurity.interactions.<a href="/src/api/resources/reporting/resources/runtimeSecurity/resources/interactions/client/Client.ts">topTools</a>({ ...params }) -> HiddenLayerApi.TopToolsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a `tool_interaction_count` series, in descending order of detections. The server ranks only the tools with the most calls, at most 10 times `limit` tools. Thus a tool with few calls can be missing from the result. Tool calls with no tool name are not counted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.reporting.runtimeSecurity.interactions.topTools({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.runtimeSecurity.TopToolsInteractionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InteractionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reporting.runtimeSecurity.interactions.<a href="/src/api/resources/reporting/resources/runtimeSecurity/resources/interactions/client/Client.ts">topRequestersByDetection</a>({ ...params }) -> HiddenLayerApi.TopRequestersByDetectionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a `top_requesters_by_detection` series, in descending order of total detections. Each point is a requester ID and its detections for each policy outcome. A requester with no detections, or with an empty ID, is not included. An unknown outcome counts as `NONE`. A detection in an interaction with no policy outcome changes the order, but is not in the counts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.reporting.runtimeSecurity.interactions.topRequestersByDetection({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.runtimeSecurity.TopRequestersByDetectionInteractionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InteractionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reporting.runtimeSecurity.interactions.<a href="/src/api/resources/reporting/resources/runtimeSecurity/resources/interactions/client/Client.ts">topModels</a>({ ...params }) -> HiddenLayerApi.TopModelsByInteractionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a `model_interaction_count` series, in descending order of `total`. Each point is a model name, its number of interactions, and that number for each policy outcome. An interaction with an empty model name is not counted. An unknown outcome counts as `NONE`. An interaction with no policy outcome counts in `total` only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.reporting.runtimeSecurity.interactions.topModels({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.runtimeSecurity.TopModelsInteractionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InteractionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reporting RuntimeSecurity Detections ThreatLevels
<details><summary><code>client.reporting.runtimeSecurity.detections.threatLevels.<a href="/src/api/resources/reporting/resources/runtimeSecurity/resources/detections/resources/threatLevels/client/Client.ts">timeseries</a>({ ...params }) -> HiddenLayerApi.ThreatLevelTimeseriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the `low_count`, `medium_count`, `high_count`, and `critical_count` series, with one point for each UTC time bucket. A bucket with no data has the value 0. A detection with a different risk level, or with no risk level, is not counted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.reporting.runtimeSecurity.detections.threatLevels.timeseries({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.runtimeSecurity.detections.TimeseriesThreatLevelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ThreatLevelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reporting RuntimeSecurity Interactions Traffic
<details><summary><code>client.reporting.runtimeSecurity.interactions.traffic.<a href="/src/api/resources/reporting/resources/runtimeSecurity/resources/interactions/resources/traffic/client/Client.ts">timeseries</a>({ ...params }) -> HiddenLayerApi.RuntimeSecurityTrafficResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an `interaction_count` series and a `detection_count` series, with one point for each UTC time bucket. A bucket with no data has the value 0. `detection_count` counts each detection, so one interaction can add more than 1. Each point key is the start of a calendar bucket, so the first key can be earlier than `start_timestamp`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.reporting.runtimeSecurity.interactions.traffic.timeseries({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.runtimeSecurity.interactions.TimeseriesTrafficRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TrafficClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reporting RuntimeSecurity Interactions Traffic ControlActions
<details><summary><code>client.reporting.runtimeSecurity.interactions.traffic.controlActions.<a href="/src/api/resources/reporting/resources/runtimeSecurity/resources/interactions/resources/traffic/resources/controlActions/client/Client.ts">timeseries</a>({ ...params }) -> HiddenLayerApi.ControlActionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the `NONE`, `DETECT`, `REDACT`, and `BLOCK` series, in that order, with one point for each UTC time bucket. A bucket with no data has the value 0. The control action is the action that the integration applied. It can be different from the policy outcome, for example in monitor mode. An unknown action counts as `NONE`. An interaction with no control action is not counted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.reporting.runtimeSecurity.interactions.traffic.controlActions.timeseries({
    start_timestamp: "2024-01-01T00:00:00Z",
    end_timestamp: "2024-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.reporting.runtimeSecurity.interactions.traffic.TimeseriesControlActionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ControlActionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ScanIndices Submission
<details><summary><code>client.scanIndices.submission.<a href="/src/api/resources/scanIndices/resources/submission/client/Client.ts">create</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scanIndices.submission.create({
    scanner_type: "hl_model_scanner",
    source: {
        SAAS: {
            requester_id: "someone@hiddenlayer.com"
        }
    },
    scan_result: {
        "file_results": [
            {
                "status": "done",
                "details": {
                    "sha256": "fae6d75cb56ba5d9bf898b5b49a83d635668cf726f0a1b25cf7dbb1b299101d6"
                }
            }
        ]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scanIndices.ScanSubmission` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubmissionClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scans Jobs
<details><summary><code>client.scans.jobs.<a href="/src/api/resources/scans/resources/jobs/client/Client.ts">request</a>({ ...params }) -> HiddenLayerApi.ScanJob</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.jobs.request({
    inventory: {
        model_name: "some-model",
        model_version: "",
        requesting_entity: "some-user@example.com"
    },
    access: {
        source: "HUGGING_FACE"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.ScanJobRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.jobs.<a href="/src/api/resources/scans/resources/jobs/client/Client.ts">retrieve</a>({ ...params }) -> HiddenLayerApi.ScanReportOfRecordV3</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.jobs.retrieve({
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.RetrieveJobsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.jobs.<a href="/src/api/resources/scans/resources/jobs/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ScanReportOfRecordV3Summary, HiddenLayerApi.ListJobsResponse&gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.scans.jobs.list({
    start_time: "2025-05-27T00:00:00Z",
    end_time: "2025-05-27T23:59:59Z",
    scanner_version: "1.0.0",
    detection_category: "Embedded Payloads"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.scans.jobs.list({
    start_time: "2025-05-27T00:00:00Z",
    end_time: "2025-05-27T23:59:59Z",
    scanner_version: "1.0.0",
    detection_category: "Embedded Payloads"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.ListJobsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scans Upload
<details><summary><code>client.scans.upload.<a href="/src/api/resources/scans/resources/upload/client/Client.ts">start</a>({ ...params }) -> HiddenLayerApi.StartUploadResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.upload.start({
    requesting_entity: "requesting_entity"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.MultiFileUploadRequestV3` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UploadClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.upload.<a href="/src/api/resources/scans/resources/upload/client/Client.ts">completeAll</a>({ ...params }) -> HiddenLayerApi.CompleteAllUploadResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.upload.completeAll({
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.CompleteAllUploadRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UploadClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scans Results
<details><summary><code>client.scans.results.<a href="/src/api/resources/scans/resources/results/client/Client.ts">listFiles</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ScanFileResultWithComplianceV3, HiddenLayerApi.ListFilesResultsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a cursor-paginated list of file results for a given scan. Results are sorted by compliance status, then highest detection severity, then file path.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.scans.results.listFiles({
    scan_id: "00000000-0000-0000-0000-000000000000",
    page_size: 50,
    sort: "-compliance_verdict,+severity_order"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.scans.results.listFiles({
    scan_id: "00000000-0000-0000-0000-000000000000",
    page_size: 50,
    sort: "-compliance_verdict,+severity_order"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.ListFilesResultsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ResultsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.results.<a href="/src/api/resources/scans/resources/results/client/Client.ts">sarif</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.results.sarif({
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.SarifResultsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ResultsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.results.<a href="/src/api/resources/scans/resources/results/client/Client.ts">retrieveSummary</a>({ ...params }) -> HiddenLayerApi.ScanReportSummaryResponseV3</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns aggregated summary information for a scan without file-level results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.results.retrieveSummary({
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.RetrieveSummaryResultsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ResultsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scans Reports
<details><summary><code>client.scans.reports.<a href="/src/api/resources/scans/resources/reports/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.ScanReport, HiddenLayerApi.ListReportsResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a cursor-paginated list of scan reports.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.scans.reports.list({
    page_size: 5,
    limit: 5
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.scans.reports.list({
    page_size: 5,
    limit: 5
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.ListReportsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ReportsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scans Reports Csv
<details><summary><code>client.scans.reports.csv.<a href="/src/api/resources/scans/resources/reports/resources/csv/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.CreateCsvResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asynchronously initiates generation of a CSV scan report containing all scan results for the given time range.
Returns an ephemeral job ID that can be used to check the status of the export and download the file.
File is stored for 30 days once generated.

Constraints:
- Both `time[gte]` and `time[lte]` are required
- Date range cannot exceed 31 days
- Dates must be in RFC3339 format (e.g., 2023-01-01T00:00:00Z)
- Only scans with status "done" will be included in the export
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.reports.csv.create({
    time: {
        gte: "2024-01-15T09:30:00Z",
        lte: "2024-01-15T09:30:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.reports.CreateCsvRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CsvClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.reports.csv.<a href="/src/api/resources/scans/resources/reports/resources/csv/client/Client.ts">get</a>({ ...params }) -> core.BinaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Checks the status to see if the CSV file is ready to download.  If the CSV file is ready the file will be returned in the response.  Files are stored for 30 days. If the report_id is lost, the report can be re-generated by re-submitting the request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.reports.csv.get({
    report_id: "report_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.reports.GetCsvRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CsvClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scans Reports SupplyChain Csv
<details><summary><code>client.scans.reports.supplyChain.csv.<a href="/src/api/resources/scans/resources/reports/resources/supplyChain/resources/csv/client/Client.ts">create</a>({ ...params }) -> HiddenLayerApi.CreateCsvResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asynchronously initiates generation of a supply chain CSV report containing scan results matching the specified filters.
Returns an ephemeral report ID that can be used to check the status of the export and download the file.
File is stored for 30 days once generated.

**Row Limit**: Exports at most 10,000 rows, in `sort` order (most recent first by default). To export more,
send further requests with `offset`.

**Filtering**: Supports the same filtering parameters as the Query endpoint (GET /scan/v3/results).

**Sorting**: Supports sorting via the `sort` parameter. Results can be ordered by any CSV column.

**Columns**: The CSV columns can be customized using the optional `column_list` query parameter.
If not specified, defaults to: name, detections, scanned_on, policy_status, origin, threat_level.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.reports.supplyChain.csv.create({
    start_time: "2025-05-27T00:00:00Z",
    end_time: "2025-05-27T23:59:59Z",
    scanner_version: "1.0.0",
    detection_category: "Embedded Payloads",
    region: "us-east-1",
    provider: "aws"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.reports.supplyChain.CreateCsvRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CsvClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.reports.supplyChain.csv.<a href="/src/api/resources/scans/resources/reports/resources/supplyChain/resources/csv/client/Client.ts">get</a>({ ...params }) -> core.BinaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Checks the status to see if the supply chain CSV file is ready to download.
If the CSV file is ready the file will be returned in the response.
Files are stored for 30 days. If the report_id is lost, the report can be re-generated by re-submitting the request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.reports.supplyChain.csv.get({
    report_id: "report_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.reports.supplyChain.GetCsvRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CsvClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scans Upload File
<details><summary><code>client.scans.upload.file.<a href="/src/api/resources/scans/resources/upload/resources/file/client/Client.ts">add</a>({ ...params }) -> HiddenLayerApi.AddFileResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.upload.file.add({
    "file-content-length": 1000000,
    "file-name": "exampleFile.txt",
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.upload.AddFileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scans.upload.file.<a href="/src/api/resources/scans/resources/upload/resources/file/client/Client.ts">complete</a>({ ...params }) -> HiddenLayerApi.CompleteFileResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scans.upload.file.complete({
    scan_id: "00000000-0000-0000-0000-000000000000",
    file_id: "file_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.scans.upload.CompleteFileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SupplyChain Scans
<details><summary><code>client.supplyChain.scans.<a href="/src/api/resources/supplyChain/resources/scans/client/Client.ts">get</a>({ ...params }) -> Record&lt;string, unknown&gt; | undefined</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.supplyChain.scans.get({
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.supplyChain.GetScansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.supplyChain.scans.<a href="/src/api/resources/supplyChain/resources/scans/client/Client.ts">guidance</a>({ ...params }) -> HiddenLayerApi.GuidanceScansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Remediation guidance is generated on-demand with AI assistance and may not be
immediately available.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.supplyChain.scans.guidance({
    scan_id: "00000000-0000-0000-0000-000000000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.supplyChain.GuidanceScansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Triage Issues
<details><summary><code>client.triage.issues.<a href="/src/api/resources/triage/resources/issues/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.TriageIssue, HiddenLayerApi.TriageIssueList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Lists the tenant's triage issues in the requested sort order. Pass the response's `next` back as `cursor` to read the following page; there is no offset. The cursor is a keyset position, so issues inserted or deleted elsewhere in the list do not shift the page boundary and do not cause a skip or a repeat. It is not stable against updates to the column being sorted on: an issue whose severity, status, or `updated_at` changes while a traversal is in progress moves relative to the cursor, and can be skipped or returned on more than one page. Callers that need exact handling should de-duplicate on issue `id` and treat a full traversal as approximate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.triage.issues.list({
    sort: "+severity",
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.triage.issues.list({
    sort: "+severity",
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.triage.ListIssuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IssuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triage.issues.<a href="/src/api/resources/triage/resources/issues/client/Client.ts">get</a>({ ...params }) -> HiddenLayerApi.TriageIssueDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns one issue with its full note history and `alert_spread`, the range of the alerts correlated into it. Read this before changing an issue: its `status` decides whether a `PATCH` is a change, a no-op or a reopen.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triage.issues.get({
    issue_id: "TRI-1042"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.triage.GetIssuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IssuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triage.issues.<a href="/src/api/resources/triage/resources/issues/client/Client.ts">update</a>({ ...params }) -> HiddenLayerApi.TriageIssueDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Changes an issue's status, severity, or both. This is how an issue
moves through triage: escalate it as a true positive, mark it a false
positive, close it, or reopen it. There is no separate verdict field;
`ESCALATED` is the true-positive outcome.

**Transitions.** Any status can move to any other status. A change is
rejected, and nothing is written, in exactly two cases:
- **422**: the status changes to `ESCALATED` or `FALSE_POSITIVE` and
  the request carries no `note` explaining why.
- **409**: the change moves the issue from `ESCALATED`, `CLOSED` or
  `FALSE_POSITIVE` back to `NEW` or `INVESTIGATING` while another of
  the tenant's `NEW` or `INVESTIGATING` issues holds the same
  correlation key.

**Retries are safe.** A field whose value already matches the issue
is not a change. When neither status nor severity changes, the
request writes nothing (no change note, no caller `note`, no
`updated_at` bump) and returns 200 with the issue as it stands.
Neither rule above applies to such a request, so re-sending an
escalation after a timeout returns 200, not 422 or 409. A `note` sent
without a change is dropped: add standalone notes with
`POST /triage/v1/issues/{issue_id}/notes`.

**What a change records.** The new values, a system note naming the
change (for example `Changed status to "ESCALATED".`) and the caller's
`note`, if any, are applied in one transaction, all attributed to the
caller: either all of them are written or none are. The caller's note
is recorded just after the system note, so it comes first in the
newest-first `notes`.

**Severity.** Setting severity pins it. Later correlated alerts no
longer raise it automatically, as they do for an issue whose severity
was never set by hand.

**Body.** `application/merge-patch+json` and `application/json` are
accepted with the same meaning; any other media type gets 415. A
field that is absent or `null` is left as it is; neither field can be
cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triage.issues.update({
    issue_id: "TRI-1042",
    body: {
        status: "FALSE_POSITIVE"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.triage.UpdateIssuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IssuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triage.issues.<a href="/src/api/resources/triage/resources/issues/client/Client.ts">notes</a>({ ...params }) -> HiddenLayerApi.TriageNote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Appends a note to an issue without changing its status or severity. Works on an issue in any status, including `CLOSED` and `FALSE_POSITIVE`. Notes are immutable and attributed to the caller. Unlike `PATCH`, this is not retry-safe: each successful call adds a note, so a retried request can record the same text twice. To record the reason for an escalation or a false-positive verdict, send it as `note` on the `PATCH` that makes the change instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triage.issues.notes({
    issue_id: "TRI-1042",
    text: "Asked the app owner whether this project is the red-team sandbox; holding until they reply."
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.triage.NotesIssuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IssuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triage.issues.<a href="/src/api/resources/triage/resources/issues/client/Client.ts">sourceEvents</a>({ ...params }) -> core.Page&lt;HiddenLayerApi.TriageSourceEvent, HiddenLayerApi.TriageSourceEventList&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Every alert the issue aggregates, most recently correlated first,
including the alert the issue was created from.

- **Count** — equals the issue's `duplicate_count`.
- **Spread** — an issue groups alerts sharing a capability, a detection
  category and an affected asset, so these can span many sessions or
  scans. This list, not the issue's first alert, is where the spread
  shows.
- **Scope** — this issue only, not its correlation key. A key passes
  to a new issue once the first is escalated or closed; alerts
  correlated into that earlier issue are not returned.
- **Ordering** — correlation time descending, fixed; there is no
  `sort`.
- **Paging** — lenient: an unrecognised or stale `cursor` restarts
  from the first page, and `limit` is clamped to 1–100, so neither
  produces a 400. De-duplicate on the alert id across pages.

"Source event" and "alert" name the same thing: a single detection
raised by a platform capability.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.triage.issues.sourceEvents({
    issue_id: "TRI-1042",
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.triage.issues.sourceEvents({
    issue_id: "TRI-1042",
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `HiddenLayerApi.triage.SourceEventsIssuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IssuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Triage Reports
<details><summary><code>client.triage.reports.<a href="/src/api/resources/triage/resources/reports/client/Client.ts">list</a>() -> HiddenLayerApi.TriageReport</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

[BETA] This endpoint is not GA or Production ready and is subject to changes at any time. Breaking changes may occur.

Returns a summary of triage outcomes for the tenant: alert volume,
issues resolved without escalation, escalations by severity, weekly
outcome trends, and the most recent escalations. "Resolved" counts
both closed statuses, `CLOSED` and `FALSE_POSITIVE`, for issues that
were not escalated; it does not distinguish who resolved them.

- **Reporting window**: the current ISO week plus the three ISO weeks
  before it. It opens at 00:00 UTC on the Monday of that oldest week
  and runs to the time of the request, so it spans between 21 and 28
  days depending on which weekday the request is made — not a rolling
  28-day window.
- **Windowed**: `totals.ingested`, `totals.resolved_by_soc`,
  `totals.median_minutes_to_triage` and `outcomes_by_week`.
  `totals.escalated`, `escalations_by_severity` and
  `recent_escalations` are not windowed and cover the tenant's issues
  across all time.
- **State-based versus transition-based**: `totals.escalated`,
  `escalations_by_severity` and `recent_escalations` are state-based —
  they count issues whose status is `ESCALATED` when the report is
  read, so an issue escalated and later closed drops out of them.
  `outcomes_by_week[].escalated` and `outcomes_by_week[].resolved` are
  transition-based — they count status changes recorded during a week
  and are not re-evaluated against the issue's current status.
  `totals.resolved_by_soc` mixes both: it needs the transition in the
  window and a closed status at read time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triage.reports.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ReportsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

