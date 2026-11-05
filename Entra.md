# Proxy Support for Mobile Applications — Entra configuration

Use this when **Validate and Save** does not store a token, and the desktop or mobile login URL has no `proxy_skip_access_token`.

Securden uses two Microsoft Entra applications.

| Role | What it is | Value from the failed save |
| --- | --- | --- |
| Caller | The cloud-service profile already saved in Securden (domain id 3). Its client ID, client secret, and tenant ID request the token. | Cloud domain id **3** |
| Proxy API | The app registration whose Application (client) ID you type into Securden. | **e5af3666-d652-47da-a4bb-a9454aab80de** |
| External URL | The Application Proxy address users open in a browser. | **https://localmop-securden.msappproxy.net** |

The token scope Securden requests is:

`api://e5af3666-d652-47da-a4bb-a9454aab80de/.default`

The failed request used `api://api://e5af3666-d652-47da-a4bb-a9454aab80de/.default`. Entra has no resource with that name, so it returned no token and nothing was saved. In Securden, type only the GUID.

---

## 1. Proxy app registration

1. Sign in to [Microsoft Entra admin center](https://entra.microsoft.com).
2. Go to **Identity > Applications > App registrations**.
3. Open the registration whose **Application (client) ID** is `e5af3666-d652-47da-a4bb-a9454aab80de`.
4. Open **Expose an API**.
5. Next to **Application ID URI**, choose **Set** or **Edit**.
6. Set the URI to exactly:

   `api://e5af3666-d652-47da-a4bb-a9454aab80de`

   Save it. Do not add a second `api://`, a path, or `/.default`.
7. Open **App roles > Create app role**.
   - Display name: `Proxy skip`
   - Allowed member types: **Applications**
   - Value: `Proxy.Skip`
   - Description: `Allows Securden to call this application with a client-credentials token.`
   - Enable this app role: selected
8. Apply. Client-credentials `/.default` uses an app role. A delegated scope by itself does not grant this call.

Copy the Application (client) ID from the Overview page. That GUID is the Securden **Application ID**.

---

## 2. Caller app registration and admin consent

This is the app whose client ID and client secret are stored on the Securden cloud domain (domain id 3). It is not the proxy app from step 1.

1. In **App registrations**, open that caller app.
2. Open **Certificates & secrets**.
3. Confirm the client secret saved in Securden is the current secret and that **Expires** is still in the future. An expired or replaced secret makes the token call fail even when the scope is correct.
4. Open **API permissions > Add a permission**.
5. Choose **My APIs**.
6. Select the proxy app from step 1 (`e5af3666-d652-47da-a4bb-a9454aab80de`).
7. Choose **Application permissions**.
8. Select **Proxy.Skip** and add it.
9. On **API permissions**, choose **Grant admin consent** for the tenant.
10. The Proxy.Skip row must show **Granted for** your tenant. A permission that is only added, without consent, still returns no token.

On the caller app Overview page, copy **Directory (tenant) ID**. It must match the tenant ID stored on the same Securden cloud domain. The token URL Securden calls is `https://login.microsoftonline.com/{that-tenant-id}/oauth2/v2.0/token`.

---

## 3. Enterprise application — Application Proxy

1. Go to **Identity > Applications > Enterprise applications**.
2. Open the Application Proxy application published for this PAM server.
3. Open **Properties** or **Application Proxy** and check these values.

| Setting | Required value |
| --- | --- |
| External URL | `https://localmop-securden.msappproxy.net` with no extra path |
| Pre-authentication | Microsoft Entra ID |
| Connector group | The group that contains the connector installed for this PAM server |
| Internal URL | The PAM HTTPS address, including the port |
| Validate Backend SSL certificate | Off when PAM uses a self-signed certificate |

4. Copy the External URL exactly as Entra shows it. That string is the Securden **External URI**.

An earlier browser check used `https://localmsp-securden.msappproxy.net`. The save log used `https://localmop-securden.msappproxy.net`. Use only the host shown on this Enterprise application. The other host will not validate.

The PAM server must be able to reach `https://login.microsoftonline.com` and this External URL. A firewall block shows up as a proxy GET failure, not as an Entra consent error.

---

## 4. Securden cloud-service profile

1. In Securden, open the cloud-service domain used for Microsoft Entra (the profile from the failed save is domain id 3).
2. Confirm the client ID, client secret, and tenant ID are the caller app from step 2.
3. Enable the scope named exactly **Proxy Support for Mobile Applications**.
4. Save the domain.

Only one cloud domain should have that scope. Login looks up the scope by name and uses the first match. A second domain with the same scope can make desktop and mobile login read a profile that has no token.

---

## 5. Securden Proxy Support

1. Open **Admin > Mobile Applications > Proxy Support**.
2. Choose **Add** (or edit the existing row).
3. Fill the form with these values.

| Securden field | Enter |
| --- | --- |
| Configured Proxy Support Profile | The cloud domain from step 4 |
| Application ID | `e5af3666-d652-47da-a4bb-a9454aab80de` |
| External URI | `https://localmop-securden.msappproxy.net` |

4. Choose **Validate and Save**.

Application ID is the GUID only. Do not type `api://` and do not type `/.default`.

Validate and Save succeeds only when both of these are true:

1. Entra returns an access token for `api://e5af3666-d652-47da-a4bb-a9454aab80de/.default`.
2. A GET of the External URI with `Authorization: Bearer {that token}` returns HTTP 200.

If either check fails, the row is not saved and login will not append `proxy_skip_access_token`.

---

## 6. Confirm in the PAM application log

After **Validate and Save**, find the `proxy skip` lines.

Success looks like this:

- `scope=api://e5af3666-d652-47da-a4bb-a9454aab80de/.default` (one `api://`)
- `proxy GET status=200`
- `token saved`

Then sign in from the desktop or mobile app. The success URL includes `proxy_skip_access_token` only after `proxy skip get: returning stored token`.

| Log line | What to fix |
| --- | --- |
| `scope=api://api://...` | Application ID still includes `api://`. Enter the GUID only and save again. |
| `custom scope token request failed` with `invalid_client` | Client secret on the cloud domain does not match the caller app, or the secret has expired. |
| `invalid_resource`, `AADSTS500011`, or resource not found | Application ID URI on the proxy app is not `api://e5af3666-d652-47da-a4bb-a9454aab80de`. |
| Consent or `AADSTS65001` / `AADSTS501051` | Application permission Proxy.Skip is missing, or admin consent was not granted on the caller app. |
| `no scope mapping for 'Proxy Support for Mobile Applications'` | That scope is not enabled on the selected cloud domain. |
| `proxy GET status=` other than 200 | The External URI is wrong, the connector is offline, or Application Proxy did not accept the call. The token is not saved. |
| `proxy GET failed` with a connection error | The PAM server cannot reach the External URI. |
| `token saved`, then login has `proxy skip get: no CustomDomainScope` | Another cloud domain also has **Proxy Support for Mobile Applications**. Remove that scope from every domain except the one you saved. |
