# Awesome n8n Monitoring Templates

A curated collection of production-ready n8n workflow templates for monitoring and automation. Download for free and use immediately — no setup complexity.

> More templates and premium monitoring tools at [RootBrief](https://rootbrief.com)

---

## Templates

| File | Name | Description |
|------|------|-------------|
| [ai-root-cause-analyzer.json](workflows/ai-root-cause-analyzer.json) | AI Root Cause Analyzer | Catches workflow errors, runs AI analysis via Claude, and emails a root cause report with fix suggestions |
| [blog-post-auto-publisher.json](workflows/blog-post-auto-publisher.json) | Blog Post Auto-Publisher (RSS → AI Rewrite → WordPress) | Polls an RSS feed, rewrites articles using AI, and auto-publishes to WordPress |
| [daily-health-check.json](workflows/daily-health-check.json) | Daily Health Check | Runs a scheduled ping across your n8n workflows and sends a daily status summary |
| [error-log-to-sheets.json](workflows/error-log-to-sheets.json) | Error Log to Google Sheets | Streams n8n execution errors into a Google Sheets log for tracking and analysis |
| [google-sheets-report-generator.json](workflows/google-sheets-report-generator.json) | Google Sheets Report Generator (DB → Weekly Report) | Queries a database on a weekly schedule and generates a formatted Google Sheets report |
| [invoice-pdf-generator.json](workflows/invoice-pdf-generator.json) | Invoice PDF Generator | Generates PDF invoices from form submissions or webhook payloads and emails them |
| [multi-instance-monitor.json](workflows/multi-instance-monitor.json) | Multi-Instance Monitor | Monitors multiple n8n instances simultaneously and alerts when any goes offline |
| [social-media-repurposer.json](workflows/social-media-repurposer.json) | Social Media Content Repurposer | Takes a blog post or YouTube video and repurposes it into platform-specific social media content |
| [workflow-error-alert.json](workflows/workflow-error-alert.json) | Workflow Error Alert | Sends instant Slack/email alerts whenever a workflow execution fails |
| [youtube-upload-notifier.json](workflows/youtube-upload-notifier.json) | YouTube Upload Notifier + Script Generator | Detects new YouTube uploads and auto-generates a video script or summary |

---

## How to Import

1. Open your n8n instance
2. Go to **Settings** → **Import from File** (or use the top-right menu on the Workflows page)
3. Select the `.json` file from the `workflows/` directory
4. Click **Import** and configure credentials as needed

Each workflow uses `$env.*` environment variable references for secrets — set them in your n8n instance's environment before activating.

---

## Download More

더 많은 템플릿과 프리미엄 모니터링 도구는 [RootBrief](https://rootbrief.com)에서 확인하세요.

Get more templates and premium monitoring dashboards at **[rootbrief.com](https://rootbrief.com)**.

---

## License

MIT — free to use, modify, and distribute.
