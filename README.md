# Optional: generates the dense "GitHub metrics" dashboard SVG
# (isometric contribution calendar, coding habits, achievements)
# like the reference screenshot.
#
# Setup (one time):
#   1. GitHub > Settings > Developer settings > Personal access tokens
#      > Tokens (classic) > Generate new token with "repo" + "read:user" scope
#   2. In your sufiyan-shaikh-git repo: Settings > Secrets and variables
#      > Actions > New repository secret
#      Name: METRICS_TOKEN   Value: the token from step 1
#   3. Put this file at .github/workflows/metrics.yml in that repo
#   4. Actions tab > Metrics > Run workflow
#   5. Once github-metrics.svg appears in the repo, add this to README.md:
#      <img src="./github-metrics.svg" width="100%" alt="GitHub metrics"/>

name: Metrics
on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches: ["main", "master"]

jobs:
  github-metrics:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: lowlighter/metrics@latest
        with:
          token: ${{ secrets.METRICS_TOKEN }}
          user: sufiyan-shaikh-git
          filename: github-metrics.svg
          template: classic
          base: header, activity, community, repositories, metadata
          config_timezone: Asia/Kolkata
          plugin_isocalendar: yes
          plugin_isocalendar_duration: full-year
          plugin_languages: yes
          plugin_languages_limit: 8
          plugin_habits: yes
          plugin_habits_facts: yes
          plugin_habits_charts: yes
          plugin_achievements: yes
          plugin_achievements_display: compact
          plugin_followup: yes
