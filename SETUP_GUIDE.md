# Setup Guide

How to set up and use the ATO Contact Centre Prompt Library in GitHub Copilot across VS Code, Visual Studio, and JetBrains IDEs.

## Table of Contents

- [Prerequisites](#prerequisites)
- [How the Library Works](#how-the-library-works)
- [VS Code](#vs-code)
- [Visual Studio](#visual-studio)
- [JetBrains IDEs](#jetbrains-ides)
- [Using the Slash Commands](#using-the-slash-commands)
- [Custom Instructions](#custom-instructions)
- [Keeping the Library Updated](#keeping-the-library-updated)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

1. **A GitHub account** with an active **GitHub Copilot** subscription (Copilot Individual, Business, or Enterprise).
2. **Copilot Chat** support in your IDE:
   - VS Code
   - Visual Studio
   - JetBrains IDEs (IntelliJ IDEA, PyCharm, WebStorm, Rider, etc.)
3. **Access to this repository** so you can clone it on your machine.
4. The repository cloned locally (see [Keeping the Library Updated](#keeping-the-library-updated)).

> Note: Prompt files are not supported in GitHub.com's web chat. They work in the desktop IDEs listed above.

---

## How the Library Works

This repository is a GitHub Copilot **prompt library**. When you clone it and open the folder in your IDE, Copilot automatically discovers the prompt files under `.github/prompts/`.

Each folder under `.github/prompts/` defines one reusable slash command:

```
.github/prompts/
  tfn/command.prompt.md        ->  /tfn
  link-ato/command.prompt.md   ->  /link-ato
  lost-super/command.prompt.md ->  /lost-super
  ...
```

Type a slash command in Copilot Chat and Copilot will follow the instructions in that file, asking for any required inputs (e.g. `${input:context}`).

The file `.github/copilot-instructions.md` contains repo-wide behaviour rules that apply to all Copilot responses while the workspace is open.

---

## VS Code

1. **Install GitHub Copilot**
   - Open VS Code.
   - Open the Extensions view (Ctrl+Shift+X).
   - Search for **GitHub Copilot** and install it.
   - Also install **GitHub Copilot Chat**.
   - If prompted, sign in with your GitHub account.

2. **Open the library folder**
   - File > Open Folder, and select the cloned `prompt_library` folder.
   - (VS Code must have the `.github/prompts/` directory within its workspace for the commands to appear.)

3. **Verify setup**
   - Open the Copilot Chat panel (Ctrl+Alt+I).
   - Type `/` to see the list of available commands.
   - You should see commands such as `/tfn`, `/lost-super`, `/payment-plan`, etc.

4. **Use a command**
   - Type `/tfn` and press Enter.
   - Provide the requested inputs.
   - Copilot responds using the prompt definition.

---

## Visual Studio

1. **Install GitHub Copilot**
   - Open Visual Studio (2019 or later recommended; use a current version).
   - Select **Extensions > Manage Extensions**.
   - Search for **GitHub Copilot** and install it (restart when prompted).
   - Sign in with your GitHub account from the Copilot status icon in the top-right toolbar.

2. **Open the library folder**
   - File > Open > Folder and select the cloned `prompt_library` folder.
   - Copilot Chat is available via **View > Other Windows > GitHub Copilot Chat**.

3. **Verify setup**
   - Open the Copilot Chat window.
   - Type `/` to list available commands.
   - You should see commands such as `/tfn`, `/lost-super`, `/payment-plan`, etc.

4. **Use a command**
   - Type `/tfn` and press Enter.
   - Provide the requested inputs.
   - Copilot responds using the prompt definition.

---

## JetBrains IDEs

1. **Install GitHub Copilot**
   - Open your JetBrains IDE (IntelliJ IDEA, PyCharm, WebStorm, Rider, GoLand, etc.).
   - Open **File > Settings > Plugins** (or **IntelliJ IDEA > Preferences > Plugins** on macOS).
   - Search for **GitHub Copilot** and install it.
   - Restart the IDE, then sign in with your GitHub account.
   - Install the **GitHub Copilot Chat** plugin the same way.

2. **Open the library folder**
   - File > Open and select the cloned `prompt_library` folder as a project/workspace.
   - Open the Copilot Chat tool window (**Tools > GitHub Copilot Chat**).

3. **Verify setup**
   - In the Copilot Chat tool window, type `/` to list available commands.
   - You should see commands such as `/tfn`, `/lost-super`, `/payment-plan`, etc.

4. **Use a command**
   - Type `/tfn` and press Enter.
   - Provide the requested inputs.
   - Copilot responds using the prompt definition.

---

## Using the Slash Commands

1. Open Copilot Chat in your IDE.
2. Type `/` and select a command from the list (e.g. `/tfn`).
3. Copilot asks for any required inputs defined in the prompt file (e.g. `${input:context}`).
4. Enter the input and run the command.
5. Copilot generates structured guidance based on the ATO contact-centre topic.

### Available Commands

| Command               | Purpose                                      |
| --------------------- | -------------------------------------------- |
| `/tfn`                | Find a Tax File Number (TFN)                 |
| `/link-ato`           | Link ATO to a myGov account                  |
| `/lost-super`         | Locate lost or unclaimed super               |
| `/payment-plan`       | Set up or manage an ATO payment plan         |
| `/owe-money`          | Why someone may owe the ATO money            |
| `/ato-phones`         | Correct ATO phone numbers                    |
| `/identity-check`     | ATO identity verification requirements       |
| `/self-help`          | ATO self-help phone services                 |
| `/emergency-support`  | ATO emergency support options                |
| `/scam-reporting`     | Report or verify ATO scams                   |
| `/foreign-investment` | Contact the ATO about foreign investment     |
| `/indigenous-helpline`| ATO Indigenous Helpline                      |
| `/international-calling` | Contacting the ATO from outside Australia |
| `/business-enquiries` | ATO business enquiry options                 |
| `/super-enquiries`    | ATO superannuation enquiry options           |
| `/tipoff`             | Make an ATO tip-off                          |
| `/translating-service`| Translating & Interpreting Service (TIS)     |

---

## Custom Instructions

The file `.github/copilot-instructions.md` defines repo-wide behaviour rules. While the library folder is open as your workspace, Copilot applies these rules to every response:

- Never provide legal or financial advice (general information only).
- Avoid quoting ATO content verbatim; summarise instead.
- Provide correct ATO phone numbers based on context.
- Follow the tone: clear, helpful, neutral, professional.

These instructions travel with the repository, so every team member gets consistent behaviour automatically.

---

## Keeping the Library Updated

```bash
# Clone the repository once
git clone https://github.com/code-hy/prompt_library.git

# Pull the latest commands and instructions
cd prompt_library
git pull
```

After pulling, restart Copilot Chat or reload the window if new commands do not appear immediately.

---

## Troubleshooting

| Problem                                  | Solution                                                                  |
| ---------------------------------------- | ------------------------------------------------------------------------- |
| Slash commands do not appear             | Ensure you opened the cloned folder as the workspace, and that `.github/prompts/` is inside it. Reload the IDE window. |
| Prompt files not supported error         | Check you are using Copilot Chat in a desktop IDE, not GitHub.com web chat. |
| Copilot not signed in                    | Sign in to GitHub Copilot via the Copilot status icon in your IDE.         |
| New commands missing after `git pull`    | Reload the window / restart Copilot Chat so it rescans `.github/prompts/`. |
| Commands still missing                   | Confirm the file extension is `command.prompt.md` and is inside `.github/prompts/<name>/`. |

---

## License

Internal use only unless otherwise specified.
