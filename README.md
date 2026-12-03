# Customer Support Agent

An example customer-support agent built with Google Agent Development Kit (ADK). It is configured as the package's `root_agent` in `agent.py` and uses the `gemini-3.5-flash-lite` model.

## Instruction design

I focused heavily on the agent instructions, organizing them around five patterns: **Identity**, **Mission**, **Methodology**, **Boundaries**, and **Few-Shot Examples**. Together, these define who the agent is, what it should accomplish, how it should help, what it must avoid, and how to respond in representative situations.

## What it does

The agent, Alex Chen, is prompted to help customers resolve technical issues with a professional, friendly, and empathetic tone. Its response flow is to:

1. Acknowledge the customer's situation.
2. Ask focused questions when details are missing.
3. Offer clear, step-by-step troubleshooting.
4. Check whether the issue is resolved.

Responses should generally stay under 200 words unless more detail is needed. The agent is instructed not to invent technical facts, guess at fixes, disclose other customers' information, or provide account access, password resets, or legal, financial, or medical advice.

## Escalation guidance

The instructions direct billing questions to Billing, feature requests to Product, bug reports to Engineering, and account-security issues to Security. This is guidance for the model; this example does not include ticket creation or integrations with those teams.

## Run locally

From the workspace root, install Google ADK in your Python environment, configure the Gemini credentials required by your ADK setup, and run:

```shell
adk run customer_support_agent
```

For the local ADK web interface:

```shell
adk web customer_support_agent
```

The web command starts a development server. Keep it on a trusted network and do not expose it publicly without appropriate authentication and security controls.

## Project files

- `agent.py` — defines the `LlmAgent`, model, description, and behavior instructions.
- `__init__.py` — exposes the agent module for ADK discovery.
- `.gitignore` — excludes local environment and ADK state files.
