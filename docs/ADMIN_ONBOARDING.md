# Set up UKG Anywhere for your organization

This guide shows an admin how to turn on UKG Anywhere for your organization. UKG Anywhere has two parts that you set up:

- The **plugin**. It adds the four skills that help Claude handle HR tasks: UKG Directory, Time Off & Accruals, Employee Pay Statement, and Search Documents.
- The **connector**. It connects Claude to the UKG Anywhere MCP server, the UKG service that looks up and updates your UKG data.

Installing the plugin does not add the connector. You add the connector separately with the server URL that UKG gave you. Users then connect with their own UKG account.

UKG Anywhere is generally available as of December 23, 2026. To purchase UKG Anywhere, UKG customer administrators can request purchase information at [https://www.ukg.com/claude](https://www.ukg.com/claude) or contact their UKG Account Manager to inquire about purchasing UKG Anywhere.

## Before you start

You need:

**On the Claude side**

- A Claude Team or Enterprise plan.
- The Owner or Primary Owner role. On Enterprise, a custom role that can manage the organization's libraries also works.

**On the UKG side**

- UKG Pro on UKG Authentication, with UKG Anywhere enabled.
- For Time Off & Accruals: UKG Pro Workforce Management.
- For Search Documents: HR Service Delivery (HRSD) Policy Q&A.
- Each user signs in with their own UKG credentials the first time Claude connects.

### Get your server URL

A UKG System Administrator copies the server URL from UKG:

1. Sign in to UKG.
2. Go to **Application Setup**, then **System Configuration**, then **Bryte Admin Console**.
3. Open **Connect external apps**.
4. Copy the **Connection URL**.

The URL uses this format:

`https://<tenant>.api.ukg.net/mcp`

Use the URL exactly as you copied it, from `https://` through `/mcp`. Do not add a slash at the end, and do not change the capitals. Claude accepts only this format, so a URL on any other host does not work. If you cannot find it, ask your UKG contact.

## Step 1: Install the plugin

The plugin adds the skills, and your users need it installed. Without the plugin, the connector gives Claude no UKG Anywhere skills. Set the plugin to **Added by default** or **Required** so that it is installed for your users, and do not stop at **Available**. With that setting, each user has to install the plugin themselves.

Admins get the UKG Anywhere plugin from the Anthropic Directory in Claude.

1. Open **Organization settings**, then **Library**, then **Plugins**.
2. In **Search by name**, enter `UKG Anywhere`. For the marketplace, choose **Anthropic Directory**.
3. Select the UKG Anywhere plugin when it shows up.
4. Select **Set access** and choose how the plugin installs for your people:

| Setting | What users get | Can users remove it? |
|---|---|---|
| Available | The plugin appears for members to find and install. | Yes |
| Added by default | The plugin is already installed for every member. | Yes, they can turn it off |
| Required | The plugin is installed and always on. | No |

For all users to have UKG Anywhere installed, choose **Added by default** or **Required**. Do this before you make the connector available in Step 2.

On Enterprise, you can give a user group its own setting. Open the plugin's menu, select **Group access…**, and choose the group and its setting. A group setting replaces the organization-wide setting for that group's members.

## Step 2: Make the connector available

Setting access in Step 1 does not make the connector available. An admin must do this one time.

1. Select the UKG Anywhere plugin to open it, and go to its **Connectors** section.
2. Find the **UKG Anywhere** connector and choose **Make available**.
3. In **Server URL**, paste the Connection URL you copied from UKG (see "Get your server URL").
4. Select **Connect**.

After you select **Connect**, you can sign in to your UKG instance if you have UKG credentials. You don't need to sign in to make the connector available for everyone in your organization.

Users then connect with their own UKG account. If UKG gives you a new URL later, remove the connector and add it again with the new URL. Users must then connect again.

## Step 3: Make sure that it works

Settings can take up to an hour to reach users. Test with one account first. The tester needs UKG credentials or a UKG SSO account.

1. Start a new Claude session.
2. Open **Customize**, then **Plugins**. Confirm that UKG Anywhere is installed and shows its four skills. If it is not installed, check the setting in Step 1.
3. Connect UKG Anywhere and sign in to UKG when the browser window opens. If there is nothing to connect, check Step 2.
4. Ask Claude a question that uses the plugin, such as "Who is my manager?" or "How much PTO do I have?". Claude must answer with the tester's UKG data.

If you use Claude Code, run `claude plugin list` and check that `ukg-bryte@ukg` shows as `enabled`.

When this works for one account, tell your other users that they can connect.

## What your users see

- If you chose **Added by default** or **Required**, UKG Anywhere is already in **Customize**, then **Plugins**, with its four skills.
- If you chose **Available**, users must find UKG Anywhere in the plugin marketplace and install it themselves. Most users will not have the skills until they do. Choose **Added by default** or **Required** to avoid this.
- The **Connectors** section of the plugin shows UKG Anywhere as **Not added**, **Not connected**, or **Connected**.
- Each user connects one time and signs in with their own UKG account.

## Optional: Claude Code managed settings

Use this option if your developers use Claude Code and you want the plugin and server URL set for them. The settings are in **Organization settings**, then **Claude Code**, then **Managed settings**. Paste these keys into your existing settings. Do not replace your other settings.

```json
{
  "extraKnownMarketplaces": {
    "ukg": { "source": { "source": "github", "repo": "ukg/ukg-ai-marketplace" } }
  },
  "enabledPlugins": { "ukg-bryte@ukg": true },
  "pluginConfigs": {
    "ukg-bryte@ukg": { "options": { "mcp_url": "https://<tenant>.api.ukg.net/mcp" } }
  }
}
```

Replace the `mcp_url` value with your server URL. Make sure no `<` or `>` characters remain.

If your organization uses an allowlist for plugin marketplaces (`strictKnownMarketplaces`), add `{ "source": "github", "repo": "ukg/ukg-ai-marketplace" }` to it. Otherwise Claude Code refuses the UKG marketplace.

Users get these settings the next time they start Claude Code. To check, run `claude doctor` and look for `Managed settings (remote): loaded`.

## If something goes wrong

| Problem | What to do |
|---|---|
| Claude does not accept the URL when you add the connector | Check the URL against the format in "Get your server URL". It must be `https://<tenant>.api.ukg.net/mcp`, with lowercase letters and no slash after `/mcp`. |
| The Connectors section shows UKG Anywhere as Not added | An admin must make the connector available (Step 2). Users cannot add it for the team. |
| UKG Anywhere shows as Not connected | Connect it and sign in with your UKG account. If there is nothing to connect, ask an admin to make the connector available (Step 2). |
| The connector does not connect, or sign-in fails | Make sure that the URL matches the URL from UKG exactly. Ask your UKG contact to confirm that UKG Anywhere is enabled for your organization. |
| The plugin is not in Customize, then Plugins | Ask an admin to set access to **Added by default** or **Required** (Step 1). |
| `claude doctor` does not show `Managed settings (remote)` | Restart Claude Code and check that the managed settings are saved in the admin console. |
| Time Off or Search Documents does not return results | Ask your UKG contact to confirm that UKG Pro Workforce Management (for Time Off) or HRSD Policy Q&A (for Search Documents) is enabled. |
| In the CLI, the browser shows a redirect error after sign-in | Make sure that no other program uses port 8080. Then sign in again. |

## Use UKG Anywhere in Claude Code without admin settings

A user of Claude Code can add the plugin without the admin settings. The user runs these commands:

```bash
claude plugin marketplace add ukg/ukg-ai-marketplace
claude plugin install ukg-bryte@ukg
```

The plugin adds the skills. The connection comes from the UKG Anywhere connector that your organization added, so an admin must complete Step 2 first. The user needs network access to github.com to install the plugin.

In the CLI, sign-in uses the redirect address `http://localhost:8080/callback`. This is the page where the browser returns after sign-in. Port 8080 must be free on the computer of each CLI user when they sign in. If another program uses port 8080, sign-in fails.

## Limits and removal

- Settings apply to the whole organization. You cannot set UKG Anywhere for one group unless you use Enterprise group access.
- Each connector uses the one URL that you entered.
- Members cannot turn off a plugin that is set to **Required**.
- To turn UKG Anywhere off for your organization:
  1. Remove the UKG Anywhere connector in **Organization settings**, then **Connectors**.
  2. Set the plugin's access so that it is no longer available to members.
- To turn off all plugins and skills, an Owner can change the switch under **Organization settings**, then **Library**, then **Policy**. This affects every plugin, not only UKG Anywhere.

## More help

- [UKG Anywhere](https://library.ukg.com/ukg-anywhere) in the UKG Community Library
- [UKG Anywhere setup and user guide](https://library.ukg.com/ukg-anywhere-setup-and-user-guide)
- [Manage plugins for your organization](https://claude.com/docs/plugins/admin)
- [Connectors directory](https://claude.com/docs/connectors/directory)
