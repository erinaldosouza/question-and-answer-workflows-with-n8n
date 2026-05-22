# Repository Structure
```text
.
├── workflows/
│   ├── workflow-01.json
│   ├── workflow-N.json
│   └── ...
├── datatables/
│   ├── datatable-01.csv
│   ├── datatable-N.csv
│   └── ...
├── docker/
│   └── compose.yaml
└── README.md
```

# Requirements

Before importing and running the workflows, ensure you have:
- A valid n8n instance
- Configured credentials/connections for:
- Microsoft Outlook
- Groq AI
- Microsoft Excel
- Gmail
- Google Drive

Some workflows may also require additional integrations depending on the implementation.

# Running n8n

## Option 1 — n8n Cloud
You can use the hosted version provided by n8n:
https://n8n.io/cloud

## Option 2 — Self-Hosted n8n

This repository includes a Docker Compose file that can be used to self-host the platform locally or in cloud environments.
Self-hosting is recommended for:
- Full infrastructure control
- Internal/private workflows
- Custom networking
- Advanced security requirements
- Cost optimization at scale

Documentation:
https://docs.n8n.io/hosting/

# Starting the Self-Hosted Environment

Navigate to the Docker directory:
```
cd docker
```

Start the stack:
```
docker compose up -d
```

After startup, access the n8n instance through the configured host and port.
```
http://localhost:5678
```
# Importing Datatables

Some workflows depend on n8n datatables for persistence, lookup operations, caching, or configuration management.

Datatables should be imported before importing dependent workflows.

Import Process
- Open n8n
- Navigate to Datatables
- Select Import
- Choose the corresponding datatable .json file from the datatables/ directory

Ensure the imported datatable names match the names expected by the workflows.

# Importing Workflows into n8n
## 1. Open n8n

Access your n8n environment.

Example local URL:
```
http://localhost:5678]
```

## 2. Import Workflow

Inside n8n:
- Open the workflow dashboard
- Click Import from File
- Select one of the exported .json workflow files

The workflow structure, nodes, and connections will be recreated automatically.

# Required Credentials

After importing a workflow, n8n will request credential configuration for external services.
You must configure the required providers before executing workflows successfully.

- Microsoft Outlook
- Microsoft Excel
- Google Drive
- Google Gmail
- Groq AI

# Running Workflows

After configuring all required credentials:
- Open the imported workflow
- Review nodes and parameters
- Validate environment variables and credentials
- Execute test runs
- Enable the workflow for production usage

# Customization

All workflows are fully editable inside n8n.

You can:
- Add or remove nodes
- Modify AI prompts
- Change business rules
- Replace integrations/providers
- Extend orchestration logic
- Add schedules and triggers
- Implement custom webhook flows

# Troubleshooting
## Missing Credentials

If nodes appear with warnings after import:
- Open the affected node
- Configure or reassign credentials
- Save the workflow again

# Recommended Workflow
1. Start the n8n environment
2. Import workflow
3. Configure credentials
4. Validate nodes and mappings
5. Execute test runs
