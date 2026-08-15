# Orca: The AI Orchestrator for Builders - Full Explanation & Tutorial

Welcome to the comprehensive, standalone guide for **Orca**, the AI Orchestrator designed for modern builders. This document is tailored for developers with zero prior knowledge of the project. It covers the full scope of Orca's capabilities, features, and a step-by-step tutorial to get you up and running efficiently.

---

## 1. Overview & Full Scope

### What is Orca?
Orca is a next-generation Integrated Development Environment (IDE) and orchestrator for parallel agentic development. Its primary purpose is to allow developers to run multiple AI CLI agents (such as Claude Code, Codex, Cursor, and dozens more) side-by-side.

### Core Concept: Isolated Parallel Git Worktrees
Instead of running a single agent in your primary working directory and risking destructive changes, Orca fans out your prompts to multiple agents, placing each agent in its own **isolated Git worktree**. This allows you to:
- Test the same prompt across different AI models simultaneously.
- Safely review the changes (diffs) proposed by each agent.
- Compare results, merge the winning code, and discard the rest without ever breaking your main branch.

---

## 2. Key Features Breakdown

Orca is packed with features designed to accelerate AI-assisted development and remote work:

- **Parallel Worktrees:** Run up to five agents (or more) simultaneously on the same prompt. Each agent gets its own workspace. Compare the diffs, merge the best, and discard the rest.
- **Terminal Splits:** High-performance, WebGL-rendered terminals (Ghostty-class) that support infinite splits and persistent scrollback that survives application restarts.
- **Mobile Companion App:** Monitor and steer your running agents directly from your iOS or Android device. Get notified when tasks finish and issue follow-up prompts on the go.
- **Design Mode:** An embedded real Chromium window allows you to click on UI elements. Orca instantly extracts the HTML, CSS, and a cropped screenshot, piping it straight into your agent's context.
- **Native GitHub & Linear Integration:** Browse PRs, issues, and project boards inside the app. Spawn a fresh worktree directly from a Linear task without context switching.
- **SSH Worktrees:** Run your agents on a powerful remote server while retaining full local editor capabilities, terminals, git integration, and automatic port forwarding.
- **Annotate AI Diffs:** Drop inline comments directly on AI-generated diffs and send them back to the agent for revision. Review and commit without leaving Orca.
- **VS Code-like Editing:** A familiar code editor powered by Monaco, featuring autosave and drag-and-drop file/image support directly into agent prompts.
- **Orca CLI:** Agents can drive Orca too. You can script the IDE using commands like `orca worktree create`, `orca snapshot`, `orca click`, and `orca fill`.

---

## 3. Supported Agents

Orca works seamlessly with **any CLI agent**. If it runs in a terminal, it runs in Orca. Native and tested integrations include:
- Claude Code
- Codex
- Grok
- Cursor & GitHub Copilot CLI
- OpenCode, Devin, Goose, Cline, and many others.

---

## 4. Step-by-Step Tutorial

This tutorial will take you from a fresh installation to orchestrating multiple AI agents in parallel.

### Step 1: Installation

Orca is available for macOS, Windows, and Linux.

**macOS (via Homebrew):**
```bash
brew install --cask stablyai/orca/orca
```

**Linux (Arch via AUR):**
```bash
yay -S stably-orca-bin
```

Alternatively, you can download the direct installers (.dmg, .exe, .AppImage) from the official [Orca website](https://onOrca.dev/download).

### Step 2: First Launch & Setup

1. Open the Orca desktop application.
2. You will be greeted by the workspace launcher.
3. You can sign in to link your account, which syncs your settings and enables usage tracking across models (like Claude and Codex).
4. If you have any CLI agents already installed globally on your system (e.g., `npm install -g @anthropic-ai/claude-code`), Orca will detect them.

### Step 3: Initializing a Project

1. Drag and drop your existing project folder into Orca, or use the **Quick Open** palette to search for a repository.
2. Once your repository is open, Orca acts as a central hub. You will see your files on the left and a rich terminal/editor space in the center.

### Step 4: Running Your First Parallel Worktree

To truly leverage Orca, you will want to fan out a task across multiple agents.

1. **Trigger a Prompt:** Open the agent prompt input at the bottom or side of the screen.
2. **Select Agents:** Choose multiple installed agents (for instance, select both `claude-code` and `codex`).
3. **Submit the Prompt:** Type your request, e.g., *"Refactor the authentication middleware to use standard JWT tokens instead of sessions."*
4. **Watch the Isolation:** Orca instantly creates two isolated Git worktrees under the hood. It spawns an instance of Claude Code in Worktree A and Codex in Worktree B.
5. **Monitor:** You can view the terminal output of both agents side-by-side using the Terminal Splits feature.

### Step 5: Reviewing and Annotating Diffs

1. Once the agents finish generating code, Orca surfaces their proposed changes in the **Changes View**.
2. Compare the diffs produced by Claude Code vs. Codex.
3. If an agent almost got it right, use the **Annotate AI Diffs** feature: click on a specific line of code in the diff, type a comment (e.g., *"Make sure to handle the expired token error here"*), and hit send. The agent will read your annotation and update the file.
4. When you are satisfied with a specific agent's solution, merge its worktree back into your main branch.

### Step 6: Using the Mobile Companion

1. Download the Orca IDE mobile app from the iOS App Store or grab the Android APK.
2. Pair it with your desktop app.
3. Next time you issue a massive prompt that takes 10 minutes to run, you can step away from your desk. The mobile app will send you a push notification when the agent requires input or finishes the task, allowing you to review the terminal output and send follow-up instructions directly from your phone.

### Step 7: Exploring Advanced Workflows (Design Mode & SSH)

- **Design Mode:** Need to fix frontend bugs? Open your app's local preview in Orca's built-in Chromium browser. Click the **Design Mode** crosshairs, click the broken button in the UI, and Orca will automatically feed the button's DOM, styling, and a screenshot to the agent so it knows exactly what to fix.
- **Remote Worktrees:** If you have a beefy cloud server, configure **SSH Worktrees** in the settings. Orca will forward your local ports, sync the file explorer, and run the agents remotely, keeping your local laptop cool.

---

## 5. Conclusion

Orca redefines AI-assisted software engineering by treating AI agents not just as code-completion tools, but as independent workers that require robust orchestration, isolated sandboxes, and modern management interfaces. By adopting Orca, you can leverage the best models side-by-side, dramatically increasing your productivity and code quality.
