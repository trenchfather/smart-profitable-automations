# Daily Automation Manager

Simple Python script that can run daily (cron / n8n / GitHub Actions) to:
- Check for new opportunities
- Generate content drafts
- Send a summary report

Requires: requests, optional openai / anthropic key in env.

## Usage
```bash
export OPENAI_API_KEY=sk-...
python scripts/daily_manager.py
```

Schedule with cron:
```
0 8 * * * cd /path/to/repo && python scripts/daily_manager.py >> /var/log/automation.log
```
