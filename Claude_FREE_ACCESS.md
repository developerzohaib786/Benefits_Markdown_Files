# AWS Bedrock + Claude CLI Quick-Start (2026)

---

## 1. Account & Credits

1. Create an account at [aws.amazon.com](https://aws.amazon.com)
2. Join [AWS Educate](https://aws.amazon.com/education/awseducate) with your `.edu` email to get credits (~$100+)
3. Apply credits: **Billing Console → Credits**
4. Set a safety budget: **AWS Budgets → Create "Zero Spend" budget** — alert at $1 to avoid accidental charges

---

## 2. Enable Model Access

1. Switch region to **us-east-1** or **us-west-2**
2. Go to **Amazon Bedrock → Model access → Modify model access**
3. Select **Claude 3.5 Sonnet** or **Amazon Nova**, accept the EULA
4. For the "Use Case" prompt, enter: *"Academic project for AI integration"*
5. Save — wait for status to show **Access granted**

---

## 3. Configure AWS CLI

**Install:**

| OS | Command |
|---|---|
| Windows | `msiexec.exe /i "https://awscli.amazonaws.com/AWSCLIV2.msi"` |
| macOS | `brew install awscli` |
| Linux | `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && unzip awscliv2.zip && sudo ./aws/install` |

**Configure:**
```````bash
aws configure
# Enter: Access Key ID, Secret Access Key, Region (us-east-1), Output (json)
` ``

**Test:**
``````bash
aws bedrock list-foundation-models --region us-east-1
` ``

---

## 5. Install Claude Code CLI

The native installer is now the recommended method — npm installation is deprecated.

**macOS / Linux:**
`````bash
curl -fsSL https://claude.ai/install.sh | bash
source ~/.zshrc   # or ~/.bashrc
claude --version
` ``

**Windows (PowerShell):**
````powershell
irm https://claude.ai/install.ps1 | iex
` ``

**Verify & authenticate:**
```bash
claude doctor   # checks your environment
claude          # opens browser login on first run
` ``

> Requires a paid Anthropic account (Claude Pro at $20/mo or higher). Native installations auto-update in the background — no manual updates needed.
```