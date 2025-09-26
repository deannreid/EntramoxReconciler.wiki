# Entra Setup

## What you’ll configure

* An **App registration** (Client ID)
* A **Client secret**
* **Microsoft Graph → Application permissions**

  * `GroupMember.Read.All` ✅ (required)
  * `User.Read.All` ✅ (required for `userPrincipalName`)
  * `Member.Read.Hidden` (optional; only if your group hides membership)
* (Optional) **Delegated**: `email`, `openid`, `profile` — if you want interactive sign-in/testing
* The **Group Object ID** Sudomatic should enforce

---

## 1) Register the application

1. Portal → **Microsoft Entra ID** → **App registrations** → **New registration**

   * Name: `Sudomatic 5000`
   * Supported account types: *Accounts in this organizational directory only*
   * Click **Register**

<br>
<img width="905" height="680" alt="image" src="https://github.com/user-attachments/assets/d2d3d930-a404-4dc9-b8d7-48eb44e63e44" />

<img width="720" height="558" alt="image" src="https://github.com/user-attachments/assets/e1b2d19d-9e05-415b-8ccf-cec6c6db9cd0" />

<br>
<br>

---

## 2) Create a client secret

1. App → **Certificates & secrets** → **Client secrets** → **New client secret**
2. Copy the **Value** now — it won’t be shown again.


<br>
<br>

<img width="562" height="185" alt="image" src="https://github.com/user-attachments/assets/7a9267c8-453f-4cb9-b117-48ee6f8bc9b8" />
<img width="1014" height="221" alt="image" src="https://github.com/user-attachments/assets/61dc4bd6-f8e7-4c90-b85b-8fa2c37ec0cd" />

<br>
<br>

---

## 3) Add Microsoft Graph **Application** permissions

1. App → **API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions**

2. Add:

   * `GroupMember.Read.All`
   * `User.Read.All`
   * *(Optional, only if the group’s membership is hidden)* `Member.Read.Hidden`

3. Click **Grant admin consent** for your tenant.

<br>
<img width="1029" height="299" alt="image" src="https://github.com/user-attachments/assets/3c4af9e7-235c-47d1-a851-637b5805791e" />
<img width="1022" height="311" alt="image" src="https://github.com/user-attachments/assets/a9f87116-3eda-45f5-b71c-00f232d6ba37" />

<br>
<br>

> **Note:** Sudomatic uses the **client-credentials** flow (app-only token). Without **User.Read.All (Application)**, `userPrincipalName` may be `null` even for real users.

---

## 4) Collect the IDs

* **Tenant ID** (Directory ID): Entra ID → **Overview**
* **Application (client) ID**: App → **Overview**
* **Group Object ID**: Entra ID → **Groups** → select your group → **Object ID**

<br>
<img width="1122" height="176" alt="image" src="https://github.com/user-attachments/assets/c27f0a7b-35bd-4c5a-bf8e-c9e4f9ef3f66" />

<br>

---

## 5) Plug into the service

You can **re-run the installer** (recommended) or set the env file manually.

### Option A — Re-run the installer

```bash
cd /opt/sudomatic
sudo ./installer.py install      # first time
# or
sudo ./installer.py update --restart
```

The installer will (re)create `/etc/sudomatic.env` and wire the service.

### Option B — Environment file (if you manage it yourself)

Ensure the service uses an env file:

```ini
# sudo systemctl edit sudomatic.service
[Service]
EnvironmentFile=/etc/sudomatic.env
```

And set values (file should be `0600 root:root`):

```ini
# /etc/sudomatic.env
ENTR_TENANT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
ENTR_CLNT_ID=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
ENTR_CLNT_SEC=your-super-secret
ENTR_SUPERUSR_ID=75a68561-7a39-4eef-9a59-d9666d7533b3
```

Restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart sudomatic.service
```

---

## 6) Quick verification (same flow the service uses)

### Get an **Application** token

```bash
TENANT="$ENTR_TENANT_ID"
CLIENT="$ENTR_CLNT_ID"
SECRET="$ENTR_CLNT_SEC"

ACCESS_TOKEN=$(curl -sS -X POST "https://login.microsoftonline.com/$TENANT/oauth2/v2.0/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=$CLIENT" \
  -d "client_secret=$SECRET" \
  -d "grant_type=client_credentials" \
  -d "scope=https%3A%2F%2Fgraph.microsoft.com%2F.default" \
  | jq -r .access_token)
```

### List **strict UPNs** for your group

```bash
GROUP_ID="$ENTR_SUPERUSR_ID"
curl -sS -H "Authorization: Bearer $ACCESS_TOKEN" -H "Accept: application/json" \
  "https://graph.microsoft.com/v1.0/groups/$GROUP_ID/members/microsoft.graph.user?\$select=id,displayName,userPrincipalName&\$top=999" \
| jq -r '.value[] | select(.userPrincipalName!=null) | .userPrincipalName'
```

* **403 Authorization_RequestDenied** → admin consent/permissions missing
* **All UPNs null** → add **User.Read.All (Application)** and consent
* **Hidden membership** → add **Member.Read.Hidden (Application)**

---

## 7) Optional: Delegated permissions (for sign-in/UI/testing)

If you want users to sign in (or you’re testing with a **delegated** user token), add **Delegated** scopes:

* `email`, `openid`, `profile`
* (Optional for testing via user token) `GroupMember.Read.All`

> Sudomatic’s service does **not** use delegated tokens; this is only for interactive sign-in or Graph Explorer/Azure CLI testing.


<img width="1044" height="279" alt="image" src="https://github.com/user-attachments/assets/5bae9923-fc2f-46b2-b7ef-811b69e02b3c" />

<br>

---

## Troubleshooting

* **“Insufficient privileges” (403)**
  Ensure **Application** permissions include `GroupMember.Read.All` **and** `User.Read.All`; click **Grant admin consent**.

* **UPNs are null with app token**
  Missing **User.Read.All (Application)** or consent not granted.

* **Hidden membership group**
  Add **Member.Read.Hidden (Application)** and consent.

* **Service doesn’t see env values**
  Confirm `EnvironmentFile=/etc/sudomatic.env` in the unit; restart the service.

* **Still testing with a personal token?**
  Export it as `GRAPH_ACCESS_TOKEN` and run the script manually with `sudo -E`; delegated tokens often show UPNs even when app tokens don’t.

---

That’s it—once the app has **GroupMember.Read.All** + **User.Read.All** (and consent), Sudomatic will fetch strict `userPrincipalName` members and enforce them safely.
