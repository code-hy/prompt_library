# ATO Contact Centre Prompt Library

This repository contains a complete GitHub Copilot prompt library designed to support teams working with Australian Taxation Office (ATO) contact centre topics.
It provides reusable, structured prompts that can be triggered in Copilot Chat using slash-commands.

## Folder Structure

```
.github/
  prompts/
    /tfn
    /link-ato
    /lost-super
    /payment-plan
    /owe-money
    /ato-phones
    /identity-check
    /self-help
    /emergency-support
    /scam-reporting
    /foreign-investment
    /indigenous-helpline
    /international-calling
    /business-enquiries
    /super-enquiries
    /tipoff
    /translating-service
```

Each folder contains a `command.prompt.md` file defining a Copilot Chat command.

## Using the Prompt Library

1. Open Copilot Chat.
2. Type a slash command, for example:

   /tfn

3. Copilot will ask for any required inputs.
4. Copilot generates consistent, structured guidance based on ATO contact-centre topics.

## Custom Instructions

This repository also includes:

- `.github/copilot-instructions.md`
  Repo-wide behavioural rules for Copilot.

## Requirements

- GitHub Copilot Chat (VS Code, Visual Studio, or JetBrains)
- Prompt files must remain inside `.github/prompts/`

## Topics Covered

- TFN lookup
- Linking ATO to myGov
- Lost super
- Payment plans
- Why someone owes money
- ATO phone numbers
- Identity verification
- Self-help phone services
- Emergency support
- Scam reporting
- Foreign investment
- Indigenous helpline
- International callers
- Business enquiries
- Superannuation enquiries
- Tip-offs
- Translating & interpreting services

## License

Internal use only unless otherwise specified.
