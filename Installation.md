# Installation Guide

This guide will walk you through the process of installing and setting up the Wallpaper Scraper tool on different platforms.

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git (optional, for cloning the repository)

## Installation Methods

### Method 1: Standard Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/GaseousIce/wallpaper-scraper.git
   cd wallpaper-scraper
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   
   # On Linux/macOS
   source venv/bin/activate
   
   # On Windows
   venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up your configuration:
   ```bash
   cp config.json.example config.json
   ```
   
5. Edit the `config.json` file to add your API keys and preferences.

### Method 2: Development Installation (Advanced Users Only)

> **⚠️ Warning:** This method is not necessary for most users and only recommended if you're an advanced user with specific packaging needs. For typical development or usage, Method 1 above is sufficient and preferred.

If you're planning to modify the code structure or distribute it as a package, you can install it in development mode:

```bash
# After cloning the repository and activating your virtual environment
pip install -e .
```

This installs the package in "editable" mode, allowing Python to import it as a module from any directory. Only use this if you understand Python packaging or need to import the project in other Python applications.

## Platform-Specific Instructions

### Linux

On Linux, you might want to set up a cron job to automatically download new wallpapers:

```bash
# Example cron job to download nature wallpapers daily at 9am
0 9 * * * cd /path/to/wallpaper-scraper && source venv/bin/activate && python main.py --source unsplash --query "nature" --limit 5
```

The cron format explained:
```
 ┌───────────── minute (0-59)
 │ ┌───────────── hour (0-23)
 │ │ ┌───────────── day of the month (1-31)
 │ │ │ ┌───────────── month (1-12)
 │ │ │ │ ┌───────────── day of the week (0-6) (Sunday to Saturday)
 │ │ │ │ │
 * * * * * command to execute
```

For more information about cron, see this [Cron Tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-cron-to-automate-tasks-on-a-vps).

**Note on persistence across reboots**: 
- Cron jobs persist across system reboots because the cron daemon starts automatically
- If you need to run a task at system startup, you can use `@reboot` instead of the time fields:
  ```bash
  @reboot cd /path/to/wallpaper-scraper && source venv/bin/activate && python main.py --source unsplash --query "nature" --limit 5
  ```
- For more persistent scheduling, consider using systemd timers (on most modern Linux distros) or a system service

### macOS

On macOS, you can set up automated wallpaper downloads using launchd:

1. Create a plist file in `~/Library/LaunchAgents/`
2. Set up a schedule in the plist file

For detailed information on setting up launchd jobs, see [Apple's documentation on Launch Agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html).

### Windows

On Windows, you can set up a scheduled task:

1. Open Task Scheduler
2. Create a new task to run `download-wallpapers.bat` at your preferred schedule
3. Optionally integrate with Windows wallpaper slideshow feature

## Verifying Your Installation

To verify that your installation is working correctly:

```bash
python main.py --source example --limit 1
```

This should download a sample wallpaper to your configured download directory.

## Next Steps

- Set up your [API Keys](API-Keys.md)
- Learn about [Configuration Options](Configuration.md)
- Check out the [Usage Guide](Usage.md) to start downloading wallpapers

## Troubleshooting Installation Issues

If you encounter problems during installation:

- Ensure you have Python 3.8+ installed: `python --version`
- Check that pip is up to date: `pip install --upgrade pip`
- If you get dependency errors, try: `pip install -r requirements.txt --ignore-installed`
- For more help, see the [Troubleshooting](Troubleshooting.md) page
