# Authentication

> [!IMPORTANT]
> Use the official CX Agent Studio (CXAS) web widget for production deployments. `ces-messenger` is intended for testing and development and should be kept internal. Do not expose the sample self-hosted token broker in `utils/token-broker` on a public URL.

All API requests made by the `ces-messenger` web component to Google's backend services must be authenticated with a short-lived token (a Google-managed chat token, an OAuth 2.0 access token, or a signed JWT).

For OAuth 2.0 access tokens and signed JWTs, the associated end-user or service account must have the "Customer Engagement Suite Client" role (`roles/ces.client`) on the project where the agent is deployed.

Prefer the built-in managed token broker (`MANAGED`) or direct end-user OAuth authentication for internal testing.

## Authentication Options

### 1. Managed Token Broker (Preferred)

This option uses the Google-managed token broker built into the CXAS API (`:generateChatToken`), the same broker used by the official web widget.

*   **Use Case**: Testing web chat deployments without running your own token broker or minting GCP service account credentials in a custom endpoint.
*   **How it works**: The widget requests a short-lived, session-scoped chat token directly from the CXAS `:generateChatToken` endpoint for the configured `deployment-id` and current session ID. Tokens are bound to the session ID and cannot be reused across sessions.
*   **Configuration**: Set `token-broker-url="MANAGED"` on the `<ces-messenger>` component.
    ```html
    <ces-messenger
      ...
      token-broker-url="MANAGED"
    ></ces-messenger>
    ```

---

### 2. Proxy Server

This option provides the most flexibility for custom authentication scenarios. You route all API communication through your own backend proxy, which is responsible for attaching the authentication token. You can also use this proxy to hide any details about the agent.

*   **Use Case**: Advanced scenarios where you have a custom authentication system or need to manage tokens in a specific way that doesn't fit the other models.
*   **How it works**: The CES Messenger component sends all its requests to your proxy server instead of directly to Google. Your proxy then forwards the requests to the appropriate Google backend, adding the necessary `Authorization` header with a valid access token.
*   **Implementation**:
    *   For **audio-enabled agents** (which use the Bidirectional Streaming API), you will need a **WebSocket proxy**. We provide a [reference implementation](../utils/websocket-proxy/README.md) for this.
    *   For **text-only agents** (which use the standard HTTPS REST API), you can use this [reference implementation](../utils/web-proxy/README.md).
*   **Configuration**: Set the `api-uri` attribute on the `<ces-messenger>` component to the URL of your proxy.
    ```html
    <!-- For an audio/streaming agent -->
    <ces-messenger
      ...
      api-uri="wss://your-websocket-proxy.example.com"
    ></ces-messenger>

    <!-- For a text-only agent -->
    <ces-messenger
      ...
      api-uri="https://your-web-proxy.example.com"
    ></ces-messenger>
    ```
*   **More Info**: For an examples, see the [websocket proxy](../utils/websocket-proxy/README.md) and the [web proxy](../utils/web-proxy/README.md) documentation pages.

---

### 3. OAuth Client ID

This method uses Google's standard OAuth 2.0 flow to authenticate the end-user directly.

*   **Use Case**: Best for internal applications or websites where your users are already authenticated with a Google identity (e.g., employees within your Google Workspace).
*   **How it works**: When the chat widget is opened, the user will be prompted with a Google sign-in pop-up. After they authenticate, an access token is generated on their behalf, which is then used for API requests. This requires that the end-user's Google account has been granted the "Gemini Enterprise for Customer Experience Client" role (`roles/ces.client`) on the project where the agent is deployed.
*   **Implementation**: You must create an **OAuth 2.0 Client ID** in the Google Cloud Console for your web application. Follow the steps in the Google Cloud [Manage OAuth Clients](https://support.google.com/cloud/answer/15549257) documentation. Use the "Web Applications" application type.
*   **Configuration**: Set the `oauth-client-id` attribute on the `<ces-messenger>` component.
    ```html
    <ces-messenger
      ...
      oauth-client-id="your-client-id.apps.googleusercontent.com"
    ></ces-messenger>
    ```

---

### 4. Passing an access token

Set the access token via Javascript using the `setAccessToken(token, expirationSeconds=3600)` function.

*   **Use Case**: The web page is already authenticated and has a valid GCP access token.
*   **How it works**: Use the `setAccessToken(token, expirationSeconds=3600)` function to pass a valid token.
*   **Implementation**: In your web page, add a script that sets the access token once the ces-messenger widget has been loaded. Make sure you refresh this token and set it again as needed.

```javascript
window.addEventListener('ces-messenger-loaded', () => {
  const cesm = document.querySelector('ces-messenger');
  cesm.setAccessToken('ya29.a0AQQ_BDQ4rxV-bBxjlNAKh...');
});
```

---

### 5. Self-Hosted Token Broker (Internal Testing Only; Not Recommended Publicly)

> [!WARNING]
> Do not expose a self-hosted token broker on a public URL, use it in production, or share a single deployment across multiple projects or consumers. Exposing an HTTP endpoint that vends GCP service account credentials creates security risk (and commonly triggers cloud security alerts), even when the service account starts with minimal permissions. Callers who obtain a token inherit the effective permissions of the broker's service account. If the instance is shared or used by other projects, nothing stops someone from granting that service account broader roles or `roles/iam.serviceAccountTokenCreator` on a highly privileged service account, regardless of how narrowly you intend the broker to be used.

*   **Use Case**: Internal testing and local development only, when the managed token broker cannot be used and access to the endpoint is restricted.
*   **How it works**: A backend service running as a GCP Service Account returns access tokens or signed JWTs to the web component. Keep the endpoint private with caller authentication enabled (`utils/token-broker/script/deploy.sh` defaults to `--no-allow-unauthenticated`).
*   **Implementation**: A sample Cloud Function is available in [utils/token-broker](../utils/token-broker/README.md). Keep any deployment internal and dedicated to a single testing project.
*   **Configuration**: Set the `token-broker-url` attribute on the `<ces-messenger>` component.
    ```html
    <ces-messenger
      ...
      token-broker-url="https://your-internal-token-broker-url.run.app"
    ></ces-messenger>
    ```
*   **More Info**: See the [token broker documentation](../utils/token-broker/README.md).
