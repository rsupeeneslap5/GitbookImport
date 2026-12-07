---
description: >-
  This section covers how to establish your connection to SlapFive from Claude
  Cowork.
---

# Connect to SlapFive from Claude Cowork

### **Authentication Methods**

A SlapFive admin chooses how your organization connects in **Client Settings > Integrations > Authentication mode**. The setup steps depend on that choice:

| Mode                            | How users connect                                         | What data users see                                         |
| ------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------- |
| **Per-User Login (OAuth)**      | Each user signs in with their own SlapFive account.       | Only what their own SlapFive role and permissions allow.    |
| **Organization-Wide (API Key)** | Everyone shares one API key. Nobody logs in individually. | Everyone gets the same role, so they all see the same data. |

If you're not sure which mode your organization uses, ask your SlapFive admin. Then follow **Option A** or **Option B** below.

> **Note for admins:** If you change the Authentication mode, existing connections stop working. Every user will need to set up the connector again using the steps for the new mode. \[Confirm this is how it behaves.]

***

### **Option A: Per-User Login (OAuth)**

1. In Claude Cowork, click **Customize > Connectors**.
2. Click **+** to add a connector, then click **Add custom connector**. Fill in these fields and click **Continue**. You'll find the values in SlapFive under **Client Settings > AI > MCP Connector**.
   * **Name:** Type _SlapFive_.
   * **MCP server URL:** Copy and paste the **MCP SERVER URL**, which is your tenant-specific URL (example: https://yourcompany.slapfive.com/mcp)
3. On the **Add custom connector** screen, fill in these fields and click **Add**:
   * **Authentication:** Leave this set to **Sign in now**.
   * **OAuth client:** Click **Use your own OAuth client**. More fields will appear.
   * **OAuth client ID:** Copy and paste the **CLIENT ID**.
   * **OAuth client secret (optional):** Copy and paste the **CLIENT SECRET**.
4. Click **Connect** in the middle of the screen.
5. When the next screen appears, click **Continue connecting**.
6. The SlapFive login screen appears. If you're already logged in to SlapFive, click your email address. If you're not, enter your username and password and click **Login**. If your company uses single sign-on (SAML), you'll go to your company's login page instead.

Once you're connected, SlapFive appears in your list of connected connectors. For security, SlapFive connections expire after a period of non-use. If your login expires, repeat steps 4 through 6.

> **Legacy Auth0 sign-in:** Some organizations still have the **Authorization server** setting set to **Auth0 (Legacy)**. Users in those organizations see an Auth0 login page in step 6 instead of the SlapFive login. Auth0 support ends on **May 1, 2027**. Before then, admins should switch this setting to **SlapFive Auth** in Client Settings > Integrations.

***

### **Option B: Organization-Wide (API Key)**

With this option, your Claude organization Owner adds SlapFive once, and everyone in the organization shares that connection. Nobody signs in to SlapFive individually.

**1. Configure SlapFive (SlapFive tenant admin)**

1. In SlapFive, open **Settings → Integrations / AI settings → MCP connector**.
2. Select **Organization-wide (API key)**, choose the organization role that should control access, and click **Save mode**.
3. Click **Generate API key**, then copy the key and store it somewhere secure. If a key already exists, click **Reveal API key** to see it.

**2. Add the connector in Claude (Claude organization Owner)**

1. In Claude, go to **Organization settings → Connectors**, click **Add**, choose **Custom**, then choose **Web**.
2. Fill in these fields:
   * **Name:** SlapFive
   * **MCP server URL:** `https://app.slapfive.com/mcp`
   * **Authentication:** No sign-in
   * **Request headers:** Header name `[x-api-key / Authorization]`, value `[your API key / Bearer <your API key>]`
3. Click **Add**.

> **Don't see Request headers?** API-key authentication is in beta in Claude and isn't available to every organization yet. If you don't see it, use Option A (Per-User Login) instead.

**3. Turn on the connector (each user)**

In Claude Cowork, go to **Customize → Connectors** and turn on **SlapFive**. You won't see a SlapFive login screen.

> **Security note:** Everyone in your Claude organization who uses this connector gets the organization role you chose in SlapFive. Pick the least-privileged role that works, and in the SlapFive MCP connector settings, turn on only the tools you need. Treat the API key like a password. If it's exposed, generate a new key and have your Claude Owner update the connector's request header.

Watch this video to see the connection process in action.

{% embed url="https://drive.google.com/file/d/1o_0xzUH6kFVRZP-U0yi2ity0TEzB6Stv/view" %}
