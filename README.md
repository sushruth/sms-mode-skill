# sms-mode

`sms-mode` makes a coding agent reply like a text message. Each reply carries one point or one question.

```bash
npx skills add sushruth/sms-mode-skill -a github-copilot
```

## Install for another agent

Remove `-a github-copilot` to install into every agent the CLI finds. Add `-g` to install in your home folder.

## Install in Claude Code

This repo is also a Claude Code plugin marketplace. Run these commands in a Claude Code session:

```text
/plugin marketplace add sushruth/sms-mode-skill
/plugin install sms-mode@sms-mode-skill
```

To do both steps in one command (Claude Code 2.1.275 or later):

```text
/plugin install sms-mode --marketplace sushruth/sms-mode-skill
```

The skill name is `/sms-mode:sms-mode`.

### Update in Claude Code

Auto-update is off by default for this marketplace. To turn it on, run `/plugin`, open the **Marketplaces** tab, select `sms-mode-skill`, and turn on auto-update. Claude Code then gets new commits from GitHub after a session starts.

To update manually, run this command in your shell:

```bash
claude plugin update sms-mode@sms-mode-skill
```

You can also run `/plugin`, open the **Installed** tab, select `sms-mode`, and select **Update now**. Run `/reload-plugins` to load the update in an open session.

## Let the agent install it

Paste this prompt into Copilot CLI or another coding agent:

```text
Install the sms-mode skill from https://github.com/sushruth/sms-mode-skill. Run `npx skills add sushruth/sms-mode-skill -g -y -a <your agent id>`, using the id the skills CLI uses for you (github-copilot for Copilot CLI). If npx is unavailable, download SKILL.md from that repo into your user-level skills folder under sms-mode/. Then tell me the path you installed it to.
```

## Turn it on

Say "SMS mode" to the agent. The agent also loads the skill when you ask for short replies.

## What changes

The agent writes in Simplified Technical English (ASD-STE100). Sentences are short and active, with one idea each. The whole skill is `SKILL.md`, under 1 KB. The Claude Code plugin uses the same root `SKILL.md`, so there is only one copy.
