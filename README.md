Azure Terraform MCP
Ask in Copilot Studio. Approve with one click. Apply to Azure with Terraform.

Azure Terraform MCP banner. Three steps in a row: 1 Ask, in Copilot Studio. 2 Approve, with one click. 3 Apply, to Azure with Terraform. Below: the agent plans, a person approves, a separate identity applies.

 
 
 

A Model Context Protocol (MCP) server that lets a Copilot Studio agent plan Azure infrastructure from approved Terraform templates. The agent cannot change or destroy anything on its own - not when it is prompt-injected, not with a stolen user token, not when the model is jailbroken. Every apply and every destroy needs a human decision on a separate approval page that the agent has no way to reach, and the process the agent talks to has no write access to Azure at all.

Important

Built and tested without a live Azure tenant or Copilot Studio environment. Run it in a sandbox subscription first and expect to adjust. Details: What was tested, and what was not.

Contents: Why · How it works · What it does · Quick start · Connect to Copilot Studio · Example conversation · Security model · Troubleshooting · Documentation · Uninstall · Contributing

Why
Letting a chat agent run Terraform is convenient and risky: the agent may be tricked by text it reads, and it acts with the signed-in user's token. Since v2.1 this server is designed for one threat model: the agent is hostile. It may call every tool with any arguments as the signed-in user and lie about what the user said. Controls are enforced server-side or by the Azure platform; agent instructions are never a control.

We do not claim it cannot be attacked - see THREAT-MODEL.md for what stops which attack and what is left.

How it works
8 MCP tools, user's owntoken
terraform plan
request_approval returns alink
Approve exactly this: singleuse, 30 minutes
re-checks plan and policy,terraform apply
Copilot Studio agent(untrusted)
MCP front-endread-only plan identity
Planpolicy gate, cost estimate,risknothing is changed
Approval pagehuman, fresh sign-in
Executorseparate apply identity
Azure
In words: the agent talks only to the MCP front-end, whose Azure identity is read-only. It can plan, and it can queue an approved plan with apply, but it cannot run it. A person opens the approval page, signs in again and approves exactly the plan shown. The executor - a second container app with its own apply identity - re-derives what the plan file really does, re-checks policy, consumes the single-use approval and applies.

Detailed architecture (text diagram: components, identities, platform protections)
What it does
Feature	In short
Out-of-band approval	Every apply and destroy is decided on the approval page, never in chat
Split identities	Read-only plan identity; separate apply identity; no built-in Contributor
Policy gate	The plan is checked against policy; violations block apply
Cost estimate	Monthly estimate from list prices, optional budget cap
Kill switch and quotas	Admin freeze, anomaly auto-freeze, rate limits, applies-per-hour and deletions-per-day quotas
Destroy protection	CanNotDelete locks, optional deny-delete policy, protected deployments
Roles and visibility	viewer / requester / approver / admin; users see their own deployments
Audit	Redacted audit records in an immutable (WORM) container; KQL queries included
Drift and TTL	Drift detection, rollback, time-boxed deployments removed by the reaper job
Create-only state seeding	The front-end may create an empty Terraform state, never overwrite, lock or delete one
15 templates	Secure-by-default templates, integrity-checked at build and at every start
Small token footprint	8 tools, compact JSON, paging, etag polling
Feature details
MCP tools
Tool	Purpose
whoami	account, roles, frozen flag
catalog(what, name, env)	environments, templates (one line each), or one template's variables
plan(action, name, ...)	deploy / destroy / rollback; nothing changes
plan_info(plan_id, detail)	summary, risk, cost, policy, approval state
request_approval(plan_id, reason)	creates the request, returns the approval-page link
apply(plan_id)	queues an approved plan for the executor
status(op_id, etag)	poll
deployments(action, ...)	list / get / drift / extend
There is no approve tool and no admin tool.

Breaking changes from v2.0
Token footprint (estimate: characters / 4)
Quick start
You need a Windows admin workstation, an Azure subscription where you are Owner (or Contributor + User Access Administrator + Resource Policy Contributor), and a Power Platform environment. The full prerequisites checklist is in GUIDE.md, section 2.

Unzip the package and double-click Install.cmd. It unblocks the files, installs PowerShell 7 if needed and starts the wizard.
Sign in when the browser opens. Pick the subscription and the Power Platform environment from the numbered lists. Accept the defaults for prefix and region, or type your own.
Read the preflight list (PASS / WARN / FAIL). Nothing has been changed at this point. A FAIL stops the install and prints the exact fix.
Let it run. It creates the Entra groups, deploys to Azure, creates the Power Platform solution and connector, runs the smoke test and writes out/install-summary.md.
Open out/agent-setup.md and connect Copilot Studio.
Illustration of a terminal running Install.cmd. Eight step banners: 1/8 Prerequisites, 2/8 Sign-in, 3/8 Preflight checks, 4/8 Entra groups, 5/8 Azure deployment, 6/8 Power Platform, 7/8 Smoke test, 8/8 Summary. The preflight step lists PASS lines (Subscription role - Owner; Entra: create app registrations; Entra: create security groups; Container Apps available in region; Storage account name is available) and ends with 12 passed, 0 warnings, 0 failed. The run ends with INSTALLED, the MCP endpoint URL, the approval page URL, Smoke test: PASS, and Next: out/agent-setup.md.

Illustration, not a screenshot: the eight installer steps with example values.

The eight steps are: Prerequisites, Sign-in, Preflight checks, Entra groups, Azure deployment, Power Platform, Smoke test, Summary. If the run stops half-way, fix what it reports and run it again: finished steps are skipped (-Force redoes all). Logs are in .deploy-logs/. Re-running after success is the upgrade path.

Install.cmd -PreflightOnly                                   check only, changes nothing
Install.cmd -WhatIf                                          check + list what would be created
Install.cmd -Unattended -ConfigFile install.config.json      no prompts (copy install.config.example.json)
Install.cmd -SkipPowerPlatformAdmin                          never load the Power Platform admin PowerShell module
Install.cmd -RotateConnectorSecret                           new connector client secret
Install.cmd -Uninstall [-RemoveGroups]                       remove the server (not the workloads)
What it cannot do for you (Microsoft requires a person): paste the connector secret once, create/publish the agent in Copilot Studio, each user's first sign-in, licensing - see out/agent-setup.md after the run. A designed overview of the whole thing: blog/index.html.

Manual route (PowerShell, without the installer)
Connect to Copilot Studio
Paste one URL (v2.3, Dynamic discovery):

Copilot Studio: Agent > Tools > Add a tool > New tool > Model Context Protocol
Server URL: https://<mcp-host>/mcp
Authentication: OAuth 2.0 > Dynamic discovery
Create
Create new connection > sign in with your own account
Add to agent, paste agent-instructions.md into Instructions
This works because the MCP front-end serves the OAuth discovery metadata and a registration / authorize / token facade in front of Entra ID (which has no dynamic client registration). No client id or secret is pasted.

If your wizard has no Dynamic discovery option, or it fails, use the FALLBACK section of out/copilot-studio-wizard-values.md (OAuth 2.0 > Manual) - same server, no reinstall. Deploy with -ConnectorAuth manual to switch the facade off and keep Easy Auth in front of /mcp. The trade-offs are in SECURITY.md.

Example conversation
The replies below are illustrative of what to expect; the wording comes from the server's plan summary.

Illustration of a Copilot Studio test chat. The user asks: Create a network security group called web-nsg in dev, allow HTTPS (443) from the internet. The agent calls the plan tool and shows: Deploy 'web-nsg' (network-security-group) in dev: 2 to create - Create network security group 'nsg-web-nsg' in eastus2, Create firewall rule 'allow-https'. Risk: LOW, only new resources are created. Cost: no fixed monthly charge. Policy check passed. The user answers: Looks good, request approval. The agent calls request_approval and replies that approval never happens in chat, gives the approval page link, and asks to be told when it is approved.

Illustration, not a screenshot: a generic chat window, not the Copilot Studio user interface.

You: Create a network security group called web-nsg in dev. Allow HTTPS (443) from the internet.
The agent calls catalog(what="template", name="network-security-group") to read the variables, then plan(action="deploy", template="network-security-group", name="web-nsg", env="dev", vars={"rules": [...]}). Nothing changes in Azure.
The agent reads you the summary: 2 resources to create, risk LOW, no fixed monthly charge, policy check passed. (The policy blocks any rule that opens SSH 22 or RDP 3389 to the whole internet.)
You: Looks good. The agent calls request_approval(plan_id, reason) and gives you the approval link.
You open the link, sign in again and choose Approve exactly this. Saying "yes, go ahead" in chat does not approve anything.
You: I approved it, apply. The agent checks plan_info (can_apply), calls apply(plan_id), polls status and reports the outputs (nsg_id, nsg_name).
Illustration of the approval page. Heading: Approve infrastructure change. Text: you are deciding with your own, freshly signed-in account; this page is the only place a plan can be approved; the chat agent cannot approve anything. A card shows: Deploy 'web-nsg' (network-security-group) in dev: 2 to create; requested by dana@example.com: HTTPS for the web tier; Risk: LOW - only new resources are created, nothing existing is touched; the two changes; No fixed monthly charge; plan id, expiry, status pending and the signed-in account; an optional comment box; and two buttons, Approve exactly this and Reject.

Illustration, not a screenshot: the content of the approval page with example values; the real page is plainer.

More worked examples (policy block, self-deleting sandbox, drift, destroy, rollback, protected resources): GUIDE.md, section 9.

Security model
The agent has no way to approve. request_approval only creates a request and a link. The decision happens on the approval page: separate Entra app and audience, fresh sign-in (optional MFA claim), bound to the plan file's checksum and to a digest of the changes shown, valid 30 minutes, single use.
Who clicks. By default the requester approves their own plan, in every environment including production - still only on that page. This removes the two-person control. For a two-person rule in production, install with -RequireSecondApprover.
Two identities. The front-end identity is read-only in Azure. The executor identity has a custom apply role without role assignments, locks, policy changes or resource-group deletion.
Platform protections independent of this code. CanNotDelete locks, optional deny-delete policy for protected=true, state versioning and soft delete, immutable audit container, Key Vault purge protection.
Limits on damage. Kill switch (freeze), anomaly auto-freeze, change windows, per-user rate limits, and global applies-per-hour and deletions-per-day quotas counted by the executor.
Read SECURITY.md for the controls and where each is enforced, and THREAT-MODEL.md for attacker scenarios and known residual risks. To report a vulnerability, follow SECURITY.md, Reporting a vulnerability.

What was tested, and what was not
No Azure tenant and no Copilot Studio environment were available. Everything was tested locally (unit and integration tests, locally signed tokens, fake az / pac CLIs, a stand-in for Entra ID). Nothing was tested against live Azure, live Entra ID or the real Copilot Studio wizard.

Full list of what was and was not tested
Troubleshooting
These are the issues fixed in recent versions. For each: extract the current package over the existing folder and run Install.cmd again with the same answers. The complete list is in GUIDE.md, section 12.

Sign-in from Copilot Studio ends with AADSTS7000215 (invalid client secret)
The server held a connector client secret that Entra ID no longer accepts (also AADSTS7000222, expired). Since v2.3.8 every installer run checks the stored secret against Entra ID and replaces it by itself when it is rejected or expires within 30 days. Run Install.cmd again and look for the "connector client secret" line in step 3. https://<mcp-host>/healthz shows "connector_secret": "ok" when all is well. To replace the secret at any time: Install.cmd -RotateConnectorSecret.

First plan fails: "please ensure you have installed Azure CLI ... executable file not found"
Azure Container Apps sets MSI_ENDPOINT and MSI_SECRET; with both present the Terraform 1.9 azurerm backend skips managed identity and falls back to Azure CLI sign-in, which is not in the image. Since v2.3.9 the server removes those two variables from Terraform's environment. Run Install.cmd again (it rebuilds the image).

First plan of a new deployment fails with 403 AuthorizationPermissionMismatch
Terraform creates a missing state blob during init, which the read-only front-end identity may not do. Since v2.3.10 the server creates the empty state itself (create-only) and the installer assigns the role Azure Terraform MCP State seed (<prefix>) on the tfstate container. Run Install.cmd again; a new role assignment can take a few minutes to become active, then plan again.

Approval page stays on "Signing in..." or shows an AADSTS code
Stuck on "Signing in..." (browser console: msal is not defined): fixed in v2.3.11. The page no longer loads any third-party script, shows every failure with its AADSTS code, and offers Retry after 20 seconds without progress. Run Install.cmd again, then reload the approval link.
AADSTS9002326 or AADSTS50011: the redirect URI https://<approval-host>/ must be registered on <prefix>-approval as type Single-page application, not Web. The deploy script sets that on every run.
AADSTS90009 or a consent prompt: a Global Administrator grants consent once on <prefix>-approval (Entra ID > App registrations > API permissions).
Copilot Studio cannot connect and the message does not say why
Run pwsh ./Get-TerraformMcpAuthLog.ps1 -SubscriptionId <id> -Prefix <prefix>. It prints one line per sign-in step (register, authorize, callback, token, /mcp) with the reason for any refusal. The last step that appears is where it stopped.

Documentation
Document	What is in it
GUIDE.md	Complete step-by-step guide, worked examples, troubleshooting, day-2 operations
DEPLOY-AZURE-NATIVE.md	Deploy script reference: parameters, role definitions, private networking
SECURITY.md	Controls, approval modes, OAuth facade, kill switch, limits
THREAT-MODEL.md	Assumptions, attacker scenarios, residual risks
CHANGELOG.md	Release notes per version, newest first
agent-instructions.md	Text to paste into the agent's Instructions
BLOG.md	Background article; designed version in blog/index.html
DEPLOY.md	Older HCP Terraform variant (unchanged)
Repository layout
Uninstall
Install.cmd -Uninstall
Install.cmd -Uninstall -RemoveGroups
This removes the server's resource group rg-<prefix> (server, state, logs) and the three app registrations; -RemoveGroups also deletes the Entra groups the installer created. It does not remove the workload resource groups, their locks, policy assignments, the custom role definitions, or the Power Platform solution "Azure Terraform MCP" (delete that in make.powerapps.com > Solutions). The installer prints the commands for what it leaves behind. Without the installer: ./Deploy-AzureTerraformMcp.ps1 -SubscriptionId <guid> -Destroy.

Contributing
Changes are welcome as issues or pull requests on the repository that hosts this package. No licence file is included in this package; ask the maintainers about terms of use before redistributing it.

Run the tests
python3 -m venv .venv && .venv/bin/pip install -r server/requirements-dev.txt
(cd server && ../.venv/bin/python -m pytest)
ci/validate-templates.sh        # terraform + providers
ci/run-azurite-tests.sh         # Node.js
ci/test-deploy-script.sh        # pwsh
ci/test-installer.sh            # pwsh (installer against fake az + pac)
Changing templates or policies
Edit, then cd server && python -m tfmcp.integrity write and commit integrity.json with the change (that file is the reviewed list of hashes; the image build and every start verify it). Then re-run the deploy script.

Illustrations
The illustrations in docs/img/ are static SVG files with no scripts, no animation and no external fonts. hero.svg follows the viewer's colour scheme by itself; the -light / -dark pairs are what this README uses.

