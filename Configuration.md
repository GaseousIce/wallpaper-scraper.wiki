# Configuration Options

This guide details all available configuration options for the Wallpaper Scraper tool, how to set them, and their impact on the scraper's behavior.

## Configuration Methods

You can configure the scraper using:
1. Configuration file (`config.json`)
2. Command line arguments
3. Environment variables
4. Programmatic settings

The priority order is: Command line > Environment variables > Configuration file > Default values

## Configuration File

The configuration file uses JSON format. You can create it by copying the example:

```bash
cp config.json.example config.json
```

Here's a complete `config.json` with all available options:

```json
{
    "download_directory": "~/Pictures/Wallpapers",
    "rate_limit": 1.0,
    "max_concurrent_downloads": 3,
    "timeout": 60,
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36",
    "log_level": "INFO",
    "unsplash_api_key": "",
    "wallhaven_api_key": "",
    "pixabay_api_key": "",
    "default_source": "unsplash",
    "default_orientation": "landscape",
    "default_limit": 20,
    "default_resolution": "",
    "organize_by_source": true,
    "organize_by_query": false,
    "skip_existing": true,
    "notify_on_completion": false
}
```

## Core Settings

### `download_directory`
- **Type**: String (path)
- **Default**: `~/Pictures/Wallpapers`
- **Description**: Location where wallpapers will be saved
- **Command Line**: `--output` or `-o`
- **Example**: `"download_directory": "/home/user/Wallpapers"`

### `rate_limit`
- **Type**: Float (seconds)
- **Default**: `1.0`
- **Description**: Minimum time in seconds between API requests
- **Command Line**: `--rate-limit` or `-r`
- **Example**: `"rate_limit": 2.5` (2.5 seconds between requests)

### `max_concurrent_downloads`
- **Type**: Integer
- **Default**: `3`
- **Description**: Maximum number of wallpapers to download simultaneously
- **Command Line**: `--max-concurrent` or `-m`
- **Example**: `"max_concurrent_downloads": 5`

### `timeout`
- **Type**: Integer (seconds)
- **Default**: `60`
- **Description**: Request timeout in seconds
- **Command Line**: Not available
- **Example**: `"timeout": 30`

## API Keys

### `unsplash_api_key`
- **Type**: String
- **Default**: Empty string
- **Description**: Your Unsplash API key
- **Command Line**: `--api-key` when `--source unsplash`
- **Environment Variable**: `UNSPLASH_API_KEY`
- **Example**: `"unsplash_api_key": "your_api_key_here"`

### `wallhaven_api_key`
- **Type**: String
- **Default**: Empty string
- **Description**: Your Wallhaven API key
- **Command Line**: `--api-key` when `--source wallhaven`
- **Environment Variable**: `WALLHAVEN_API_KEY`
- **Example**: `"wallhaven_api_key": "your_api_key_here"`

### `pixabay_api_key`
- **Type**: String
- **Default**: Empty string
- **Description**: Your Pixabay API key
- **Command Line**: `--api-key` when `--source pixabay`
- **Environment Variable**: `PIXABAY_API_KEY`
- **Example**: `"pixabay_api_key": "your_api_key_here"`

## Default Values

### `default_source`
- **Type**: String
- **Default**: `"unsplash"`
- **Description**: Default wallpaper source when not specified
- **Command Line**: Overridden by `--source`
- **Example**: `"default_source": "wallhaven"`

### `default_orientation`
- **Type**: String
- **Default**: `"landscape"`
- **Description**: Default image orientation
- **Command Line**: Overridden by `--orientation`
- **Valid Values**: `"landscape"`, `"portrait"`, `"squarish"`
- **Example**: `"default_orientation": "portrait"`

### `default_limit`
- **Type**: Integer
- **Default**: `20`
- **Description**: Default maximum number of wallpapers to download
- **Command Line**: Overridden by `--limit`
- **Example**: `"default_limit": 10`

### `default_resolution`
- **Type**: String
- **Default**: Empty string (any resolution)
- **Description**: Default resolution filter
- **Command Line**: Overridden by `--resolution`
- **Example**: `"default_resolution": "1920x1080"`

## Advanced Settings

### `user_agent`
- **Type**: String
- **Default**: A standard browser user agent
- **Description**: User agent string for HTTP requests
- **Command Line**: Not available
- **Example**: `"user_agent": "WallpaperScraper/1.0"`

### `log_level`
- **Type**: String
- **Default**: `"INFO"`
- **Description**: Logging verbosity level
- **Command Line**: Partially affected by `--verbose`
- **Valid Values**: `"DEBUG"`, `"INFO"`, `"WARNING"`, `"ERROR"`, `"CRITICAL"`
- **Example**: `"log_level": "DEBUG"`

### `organize_by_source`
- **Type**: Boolean
- **Default**: `true`
- **Description**: Create subdirectories for each source
- **Command Line**: Not available
- **Example**: `"organize_by_source": false`

### `organize_by_query`
- **Type**: Boolean
- **Default**: `false`
- **Description**: Create subdirectories for each search query
- **Command Line**: Not available
- **Example**: `"organize_by_query": true`

### `skip_existing`
- **Type**: Boolean
- **Default**: `true`
- **Description**: Skip downloading files that already exist
- **Command Line**: Not available
- **Example**: `"skip_existing": false`

### `notify_on_completion`
- **Type**: Boolean
- **Default**: `false`
- **Description**: Show system notification when downloads complete
- **Command Line**: Not available
- **Example**: `"notify_on_completion": true`

## Environment Variables

The following environment variables are recognized:

- `UNSPLASH_API_KEY`: Your Unsplash API key
- `WALLHAVEN_API_KEY`: Your Wallhaven API key
- `PIXABAY_API_KEY`: Your Pixabay API key
- `WALLPAPER_DOWNLOAD_DIR`: Override download directory

## Programmatic Configuration

When using the scrapers programmatically, you can pass configuration directly:

```python
from src.scrapers.unsplash_scraper import UnsplashScraper
from pathlib import Path

scraper = UnsplashScraper(
    download_directory=Path("~/Pictures/Wallpapers").expanduser(),
    api_key="your_api_key",
    rate_limit=1.5,
    max_concurrent_downloads=4,
    timeout=30
)
```

## Example Configurations

### High Quality, Limited Bandwidth

```json
{
    "download_directory": "~/Pictures/HighQuality",
    "rate_limit": 3.0,
    "max_concurrent_downloads": 2,
    "timeout": 120,
    "default_resolution": "3840x2160",
    "log_level": "INFO"
}
```

### Fast Downloads, Less Concern for Limits

```json
{
    "download_directory": "~/Pictures/Wallpapers",
    "rate_limit": 0.5,
    "max_concurrent_downloads": 8,
    "timeout": 30,
    "log_level": "WARNING"
}
```

### Organized Collection

```json
{
    "download_directory": "~/Pictures/WallpaperCollection",
    "organize_by_source": true,
    "organize_by_query": true,
    "skip_existing": true,
    "notify_on_completion": true
}
```

## Next Steps

- Learn about [API Keys Setup](API-Keys.md)
- Check the [Usage Guide](Usage.md) for examples
- Explore [Supported Scrapers](Scrapers.md) for source-specific settings
