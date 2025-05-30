# Usage Guide

This guide covers how to use the Wallpaper Scraper tool effectively, from basic commands to advanced usage patterns.

## Basic Usage

### Command Line Interface

The simplest way to use the scraper is through the command line interface:

```bash
# Basic usage pattern
python main.py --source <source> --query "<search terms>"

# Example: Download 10 nature wallpapers from Unsplash
python main.py --source unsplash --query "nature" --limit 10
```

### Helper Script

For convenience, you can also use the included helper scripts:

#### Linux/macOS
```bash
# Make the script executable first
chmod +x download-wallpapers.sh

# Download wallpapers
./download-wallpapers.sh --nature --source unsplash
```

#### Windows
```cmd
# Download wallpapers using the batch file
download-wallpapers.bat --nature --source unsplash
```

## All Available Options

This section provides a comprehensive list of all command-line options available in the Wallpaper Scraper tool:

### Universal Options

These options are common across most of the scripts in the project:

| Option | Description | Type | Default | Example |
|--------|-------------|------|---------|---------|
| `--query`, `-q` | Search query for finding wallpapers | string | none | `--query "mountain landscape"` |
| `--limit`, `-l` | Maximum number of wallpapers to download | integer | varies | `--limit 20` |
| `--output`, `-o` | Custom download directory | string | From config | `--output ~/Pictures/NewWallpapers` |
| `--config` | Path to custom configuration file | string | none | `--config ~/my-config.json` |
| `--source`, `-s` | Wallpaper source to use | string | `unsplash` | `--source wallhaven` |
| `--help` | Display help message | flag | n/a | `--help` |

### Script-Specific Options

#### Main Script (`main.py`) Additional Options

| Option | Description | Type | Default | Example |
|--------|-------------|------|---------|---------|
| `--category`, `-c` | Category to download (source-specific) | string | none | `--category nature` |
| `--orientation` | Image orientation (landscape, portrait, squarish) | string | `landscape` | `--orientation portrait` |
| `--resolution` | Resolution filter | string | none | `--resolution 1920x1080` |
| `--api-key`, `-k` | API key for the selected source | string | From config | `--api-key YOUR_API_KEY` |
| `--rate-limit`, `-r` | Seconds between API requests | float | From config | `--rate-limit 2.0` |
| `--max-concurrent`, `-m` | Maximum concurrent downloads | integer | From config | `--max-concurrent 5` |
| `--pages`, `-p` | Number of pages to download | integer | `1` | `--pages 3` |
| `--anime` | Download anime wallpapers only | flag | `false` | `--anime` |
| `--verbose`, `-v` | Enable verbose logging | flag | `false` | `--verbose` |

#### Helper Script (download-wallpapers.sh/bat) Specific Options

| Option | Description | Type | Default | Example |
|--------|-------------|------|---------|---------|
| `--nature` | Download nature-themed wallpapers | flag | n/a | `--nature` |
| `--space` | Download space-themed wallpapers | flag | n/a | `--space` |
| `--city` | Download city-themed wallpapers | flag | n/a | `--city` |
| `--abstract` | Download abstract-themed wallpapers | flag | n/a | `--abstract` |
| `--animals` | Download animal-themed wallpapers | flag | n/a | `--animals` |
| `--landscape` | Download landscape-themed wallpapers | flag | n/a | `--landscape` |
| `--anime` | Download anime wallpapers | flag | n/a | `--anime` |
| `--custom` | Download wallpapers with custom query | string | n/a | `--custom "winter snow"` |

#### Multi-Source Downloader (examples/multi_source_downloader.py) Specific Options

| Option | Description | Type | Default | Example |
|--------|-------------|------|---------|---------|
| `--sources` | Specific wallpaper sources to use | list | All sources | `--sources unsplash pixabay` |

### Notes on Options

- **Command Line Behavior**:
  - Universal options can be used across scripts where applicable
  - Command line options always override configuration file values
  - API keys can be provided via command line, environment variables, or config file (in order of precedence)

- **Source-Specific Behavior**:

  | Source | Orientation Options | Category Support | Resolution Filter | API Key | Anime Support |
  |--------|---------------------|-----------------|-------------------|---------|---------------|
  | **Unsplash** | landscape, portrait, squarish | Not used | Basic filtering | Required for production | Limited (query only) |
  | **Wallhaven** | horizontal, vertical | general, anime, people | Exact (e.g. "1920x1080") | Required for NSFW/advanced | Excellent (dedicated category) |
  | **Pixabay** | horizontal, vertical | Multiple categories | Basic filtering | Always required | Limited (query only) |

- **Helper Script Shortcuts**:
  - Theme options like `--nature` are convenient shortcuts for search queries
  - The special `--source all` option invokes the multi-source downloader

## Advanced Usage

### Downloading from Multiple Sources

You can download from multiple sources in two ways:

#### Method 1: Using the helper script with "all" source option

The simplest way to download from all sources at once:

```bash
# Download nature wallpapers from all sources
./download-wallpapers.sh --nature --source all
```

```cmd
# For Windows users
download-wallpapers.bat --nature --source all
```

This will use the multi-source downloader behind the scenes.

#### Method 2: Using the multi-source downloader directly

For more control, you can use the multi-source downloader directly:

```bash
# Download from all sources
python examples/multi_source_downloader.py --query "mountain landscape" --limit 10

# Download from specific sources only
python examples/multi_source_downloader.py --query "sunset beach" --sources unsplash pixabay --limit 5
```

#### Method 3: Running commands in sequence

You can also run the script multiple times for complete control:

```bash
# Create a script to download from all sources
python main.py --source unsplash --query "nature" --limit 10
python main.py --source wallhaven --query "nature" --limit 10
python main.py --source pixabay --query "nature" --limit 10
```

### Pagination and Bulk Downloads

For larger collections, you can specify the number of pages to download:

```bash
# Download 3 pages of results (up to 90 wallpapers)
python main.py --source unsplash --query "space" --pages 3
```

### Custom Rate Limiting

If you're concerned about API usage or bandwidth, you can adjust the rate limiting:

```bash
# Wait 2 seconds between requests
python main.py --source wallhaven --query "abstract" --rate-limit 2.0
```

### Concurrent Downloads

Control how many downloads happen simultaneously:

```bash
# Increase concurrent downloads to 5
python main.py --source pixabay --query "city" --max-concurrent 5
```

## Configuration File vs. Command Line

The wallpaper scraper can be configured via both command-line options and a configuration file. Here's how they relate:

### Example Configuration File

```json
{
  "download_directory": "~/Pictures/Wallpapers",
  "rate_limit": 1.0,
  "max_concurrent_downloads": 3,
  "timeout": 60,
  "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36",
  "log_level": "INFO",
  "unsplash_api_key": "YOUR_UNSPLASH_API_KEY",
  "wallhaven_api_key": "YOUR_WALLHAVEN_API_KEY",
  "pixabay_api_key": "YOUR_PIXABAY_API_KEY"
}
```

### Command Line Equivalents

| Config File Parameter | Command Line Option | Notes |
|-----------------------|---------------------|-------|
| `download_directory` | `--output`, `-o` | Path where wallpapers will be saved |
| `rate_limit` | `--rate-limit`, `-r` | Seconds between API requests |
| `max_concurrent_downloads` | `--max-concurrent`, `-m` | Number of simultaneous downloads |
| `unsplash_api_key` | `--api-key`, `-k` | When `--source unsplash` is used |
| `wallhaven_api_key` | `--api-key`, `-k` | When `--source wallhaven` is used |
| `pixabay_api_key` | `--api-key`, `-k` | When `--source pixabay` is used |

Command line options always take precedence over configuration file values.

## Programmatic Usage

You can also use the scrapers programmatically in your own Python code:

```python
# Example from examples/programmatic_usage.py
import asyncio
from src.scrapers.unsplash_scraper import UnsplashScraper
from pathlib import Path

async def download_wallpapers():
    # Initialize the scraper
    scraper = UnsplashScraper(
        download_directory=Path("~/Pictures/Wallpapers").expanduser(),
        api_key="YOUR_API_KEY"
    )
    
    # Get wallpaper list
    wallpapers = await scraper.get_wallpaper_list(
        query="mountains",
        orientation="landscape"
    )
    
    # Download all wallpapers
    downloaded = await scraper.download_all()
    
    print(f"Downloaded {len(downloaded)} wallpapers")

# Run the async function
asyncio.run(download_wallpapers())
```

## Additional Examples

The project includes several example scripts in the `examples/` directory:

### Simple Demo (`simple_demo.py`)

A basic demonstration showing how to download wallpapers from Unsplash:

```bash
python examples/simple_demo.py
```

### Pixabay Example (`pixabay_example.py`)

Focused example showing Pixabay-specific features:

```bash
python examples/pixabay_example.py
```

### Multi-Source Downloader (`multi_source_downloader.py`)

Advanced example showing how to download from multiple sources concurrently:

```bash
python examples/multi_source_downloader.py --query "nature" --limit 5
```

### Programmatic Usage (`programmatic_usage.py`)

Shows how to integrate the wallpaper scrapers into your own Python applications.

## Tips and Best Practices

### 1. API Usage Best Practices

- **Respect Rate Limits**: Keep `--rate-limit` at reasonable values (1-2 seconds)
- **API Key Security**: Store API keys in environment variables or config files, not in scripts
  ```bash
  # Set API keys in your environment
  export UNSPLASH_API_KEY="your_key_here"
  export WALLHAVEN_API_KEY="your_key_here"
  export PIXABAY_API_KEY="your_key_here"
  ```
- **Batch Downloads**: Use the `--limit` option to control how many wallpapers you download

### 2. Storage Management

- **Disk Space**: Monitor your download directory size, especially with automation
  ```bash
  # Check disk usage in download directory
  du -h ~/Pictures/Wallpapers
  ```
- **Organize Downloads**: Consider using different output directories for different queries
  ```bash
  # Organize by category
  python main.py --source unsplash --query "mountains" --output ~/Pictures/Wallpapers/Mountains
  ```
- **Cleanup**: Periodically review and remove unwanted wallpapers

### 3. Search Optimization

- **Specific Queries**: Use specific search terms rather than general ones
  - Better: `--query "snowy mountains sunset"` 
  - Worse: `--query "nature"`
- **Try Multiple Sources**: Different sources have different wallpaper collections
- **Combine Categories**: Use both categories and queries when available

### 4. Automation Tips

- **Scheduled Downloads**: Set up cron jobs for regular downloads
  ```bash
  # Example cron job (runs daily at 3 AM)
  0 3 * * * cd /path/to/wallpaper-scraper && source bin/activate && ./download-wallpapers.sh --nature --limit 5
  ```
- **Random Selection**: Combine with other tools to randomly set wallpapers
- **Logging**: Enable `--verbose` when debugging automation issues

## Platform-Specific Usage

### Windows Users

Windows users can use all the functionality available in the tool with some slight differences:

1. **Command Execution**:
   - Use `python main.py` commands as shown in the examples
   - Use `download-wallpapers.bat` instead of `download-wallpapers.sh`
   - No need to make the batch file executable

2. **Virtual Environment**:
   - Activate: `venv\Scripts\activate`
   - Deactivate: `deactivate`
   - The batch script handles this automatically

3. **Path Separators**:
   - Use backslashes for file paths: `--output C:\Users\YourName\Pictures\Wallpapers`
   - Or forward slashes which also work in Python: `--output C:/Users/YourName/Pictures/Wallpapers`

4. **Automation**:
   - Use Task Scheduler instead of cron jobs
   - Create a basic task in Task Scheduler:
     1. Action: Start a program
     2. Program/script: `C:\path\to\download-wallpapers.bat`
     3. Arguments: `--nature --limit 5`

5. **Environment Variables**:
   - Set using System Properties > Advanced > Environment Variables
   - Or temporarily in CMD: `set UNSPLASH_API_KEY=your_key_here`
   - Or in PowerShell: `$env:UNSPLASH_API_KEY="your_key_here"`

### Linux/macOS Users

All examples in this guide use Linux/macOS syntax. Remember to:

1. **Shell Script Usage**:
   - Make scripts executable: `chmod +x download-wallpapers.sh`
   - Run with: `./download-wallpapers.sh` (not just `download-wallpapers.sh`)

2. **Environment Setup**:
   - Activate virtual environment: `source bin/activate` 
   - Add environment variables to `.bashrc` or `.zshrc` for persistence

3. **File Paths**:
   - Use forward slashes: `--output ~/Pictures/Wallpapers`
   - Use the home directory shortcut `~` for convenience

4. **Automation with Cron**:
   - Edit crontab: `crontab -e`
   - Example cron job (download daily at 2 AM):
     ```
     0 2 * * * cd /path/to/wallpaper-scraper && source bin/activate && ./download-wallpapers.sh --nature --limit 5 >> ~/wallpaper-logs.txt 2>&1
     ```
   - Add logging to a file for debugging

## Common Issues and Solutions

When using the command-line interface, you might encounter these issues:

### API Key Problems

```
Error: No API key provided for Unsplash. Please provide an API key.
```

**Solution**: 
1. Set the appropriate environment variable:
   ```bash
   export UNSPLASH_API_KEY="your_key_here"
   ```
2. Or pass it directly:
   ```bash
   python main.py --source unsplash --query "nature" --api-key "your_key_here"
   ```
3. Or add it to your config file at `~/.config/wallpaper-scraper/config.json`

### No Wallpapers Found

```
INFO - Found 0 wallpapers on page 1
```

**Solutions**:
1. Try a different search query
2. Use a more popular source for that topic
3. Check if your API key has proper permissions
4. Try removing filters (orientation, resolution)

### Download Directory Issues

```
Error: Could not create download directory
```

**Solutions**:
1. Check the path permissions
2. Verify the parent directory exists
3. Specify a different output directory:
   ```bash
   python main.py --source unsplash --query "nature" --output ./wallpapers
   ```

### Rate Limit Exceeded

```
Error: Rate limit exceeded. Please try again later.
```

**Solutions**:
1. Increase the rate limit parameter:
   ```bash
   python main.py --source unsplash --query "nature" --rate-limit 5.0
   ```
2. Reduce the number of requests by setting a lower limit
3. Try a different source temporarily

## Next Steps

- Learn about [Configuration Options](Configuration.md)
- Set up your [API Keys](API-Keys.md)
- Explore [Supported Scrapers](Scrapers.md) in detail
