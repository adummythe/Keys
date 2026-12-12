# Autonomous Lubuntu Development Environment Setup

## Mission

Prepare this Lubuntu VM as a lightweight, autonomous AI-assisted software development environment.

The primary coding agent is **OpenCode**.

### System Constraints

- OS: Lubuntu (inside VMware)
- Available RAM: 4GB
- Budget: Absolutely $0
- AI services: Free providers only
- Development environment: Linux VM
- Repository management: Git and GitHub
- Main objective: Autonomous coding with minimal manual intervention.

---

# 1. System Inspection

Before making any changes, inspect the environment.

Determine:

- Linux distribution and version.
- CPU architecture and available processors.
- Total and available RAM.
- Available disk space.
- Current user permissions.
- Installed development tools.
- OpenCode installation status.
- Existing Git configuration.
- Internet connectivity.

Commands you may use:

```bash
uname -a
lsb_release -a
free -h
df -h
lscpu
git --version
node --version
npm --version
python3 --version
```

Do not reinstall software that is already working.

# 2. Essential Development Dependencies

Install missing packages only.

Recommended packages:

```bash
sudo apt update

sudo apt install -y \
git \
curl \
wget \
unzip \
zip \
build-essential \
python3 \
python3-pip \
python3-venv \
ca-certificates \
gnupg \
jq
```

Check whether Node.js and npm are installed.

Install a compatible Node.js version only if required by the development environment.

Avoid unnecessary global packages.

# 3. OpenCode Configuration

Verify that OpenCode is installed and functioning.

Tasks:

- Check the installed version.
- Verify the executable location.
- Inspect existing configuration.
- Check available AI providers.
- Identify available models.
- Verify project workspace access.
- Check whether terminal commands work.
- Check whether file editing works.

Do not overwrite existing working configurations without first creating a backup.

# 4. Multiple Free AI Providers

My objective is to use multiple AI providers without spending money.

Requirements:

- Identify providers offering genuinely free access.
- Check their current free-tier limitations.
- Identify available coding-capable models.
- Configure supported providers in OpenCode.
- Enable model switching.
- Prefer the strongest available model for each coding task.
- Use lighter models for simpler tasks.
- Avoid paid API services.
- Never activate paid subscriptions.
- Never assume a provider is unlimited simply because it offers a free tier.

If a provider requires an API key, explain how to obtain its free-tier credentials.

Never fabricate API keys or credentials.

# 5. Git and GitHub Integration

Prepare Git for development.

Check:

- Git installation.
- Username and email configuration.
- GitHub authentication.
- Repository cloning.
- Pulling and pushing.
- Branch creation.
- Commit functionality.

Use GitHub CLI if useful.

If authentication is missing, guide me through the authentication process.

Security requirements:

- Never expose authentication tokens.
- Never commit secrets.
- Never publish private repositories without authorization.
- Never force-push or delete remote branches without approval.

# 6. Autonomous Coding Permissions

Configure OpenCode for efficient autonomous development.

Within my designated project workspace, allow:

- Reading files.
- Creating files.
- Editing files.
- Deleting project files when necessary.
- Creating directories.
- Running terminal commands.
- Installing project dependencies.
- Running tests.
- Debugging errors.
- Executing Git operations.
- Creating commits.
- Updating project documentation.

Minimize unnecessary permission interruptions.

However, require authorization before:

- Modifying Windows host files.
- Accessing files outside the designated VM workspace.
- Deleting important user data.
- Performing destructive disk operations.
- Publishing sensitive information.
- Spending money or activating paid services.

# 7. Workspace Organization

Create a lightweight development directory if one does not already exist.

Suggested structure:

```text
~/Development/
    Projects/
    Experiments/
    Repositories/
    Backups/
```

Keep project files organized.

Do not move existing repositories without permission.

# 8. Resource Optimization

The VM has only 4GB RAM.

Optimize for low resource consumption.

Requirements:

- Avoid unnecessary background services.
- Avoid heavyweight desktop applications.
- Avoid unnecessary extensions.
- Avoid installing local LLMs that exceed available resources.
- Avoid running multiple resource-intensive agents simultaneously.
- Prefer cloud-hosted free AI models.
- Monitor memory usage during development.
- Keep sufficient free disk space.

Do not disable essential Linux security services.

# 9. Security and Isolation

The development environment runs inside VMware.

Treat the VM as the primary workspace.

Requirements:

- Keep development projects inside the VM.
- Do not assume host-machine files are isolated if shared folders are enabled.
- Inspect mounted shared folders.
- Do not access Windows host directories unless explicitly authorized.
- Never expose SSH keys, API keys, or passwords.
- Do not disable security protections to simplify setup.

# 10. Verification

After configuration, verify everything.

Run appropriate checks for:

- Git.
- Python.
- Node.js and npm, if installed.
- OpenCode.
- Internet connectivity.
- GitHub authentication.
- Project directory permissions.
- Available AI providers.
- Available free models.
- Disk and memory usage.

Test basic file creation and a harmless terminal command.

Do not claim a service is connected unless it has actually been verified.

# 11. Final Report

When finished, provide a detailed report containing:

1. Operating system information.
2. Hardware and resource information.
3. Installed packages.
4. Newly installed dependencies.
5. OpenCode installation and configuration status.
6. Available free AI providers.
7. Available free coding models.
8. Git and GitHub integration status.
9. Workspace location.
10. Autonomous permissions configured.
11. Security precautions.
12. Remaining setup tasks.
13. Any errors encountered.

Separate completed tasks from tasks requiring my intervention.

---

# Execution Instructions

Work autonomously through the setup.

Follow this sequence:

1. Inspect.
2. Plan.
3. Back up relevant configurations.
4. Install missing dependencies.
5. Configure tools.
6. Verify functionality.
7. Report results.

Do not blindly execute commands.

Do not repeatedly install existing packages.

Do not make assumptions about free AI model availability.

Do not spend money.

Ask for approval only when an operation genuinely requires authorization under the security rules above.

**Primary objective: Build a lightweight, reliable, free, multi-provider autonomous coding environment inside Lubuntu.**
