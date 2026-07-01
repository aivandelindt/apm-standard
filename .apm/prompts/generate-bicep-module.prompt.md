---
description: Scaffold a new Bicep module from a description of the resource it should deploy
---

Generate a production-ready Azure Bicep module for the following resource:

{{input}}

Requirements:
- Declare `targetScope` explicitly.
- Include `@description()` on every parameter and output.
- Apply the org naming convention: `<workload>-<env>-<region>-<resType>` — accept workload, env, and region as parameters.
- Include the required tag set as a parameter with type:
  ```bicep
  param tags object = {
    CostCenter:  ''
    Owner:       ''
    Environment: ''
    ManagedBy:   'bicep'
    Workload:    ''
  }
  ```
- Use an Azure Verified Module (AVM) if one exists for this resource type.
  AVM registry path: `br/public:avm/res/<provider>/<type>:<version>`
- If hand-rolling the resource block, use a recent stable API version.
- Secrets must use Key Vault references — do not accept secrets as plain string params.
- Add a `README.md` section at the bottom (in a comment block) describing:
  - What this module deploys
  - Required parameters
  - Example usage snippet

Output the complete `.bicep` file followed by a brief explanation of any design decisions made.
