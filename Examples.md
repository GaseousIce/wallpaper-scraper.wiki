# Examples

This page provides practical examples of using the Wallpaper Scraper tool for various common scenarios.

## Basic Examples

### Downloading Nature Wallpapers

To download 20 nature-themed wallpapers from Unsplash:

```bash
python main.py --source unsplash --query "nature" --limit 20
```

### Downloading High-Resolution Wallpapers

To download wallpapers with a specific resolution (1920x1080):

```bash
python main.py --source wallhaven --resolution 1920x1080 --limit 10
```

### Downloading Anime Wallpapers

To download anime wallpapers from Wallhaven (recommended source):

```bash
# Basic anime wallpaper download
python main.py --source wallhaven --anime --limit 20

# Anime wallpapers with specific query
python main.py --source wallhaven --anime --query "fantasy" --limit 15

# High-resolution anime wallpapers
python main.py --source wallhaven --anime --resolution 1920x1080
```

### Downloading from Multiple Sources

Use the script to download from all supported sources:

```bash
# Create a script named download-all-sources.sh
#!/bin/bash

# Download space wallpapers from all sources
python main.py --source unsplash --query "space" --limit 5
python main.py --source wallhaven --query "space" --limit 5
python main.py --source pixabay --query "space" --limit 5

echo "Downloaded wallpapers from all sources!"
```

Make the script executable and run it:

```bash
chmod +x download-all-sources.sh
./download-all-sources.sh
```

## Advanced Examples

### Custom Download Directory Structure

Download different categories to specific folders:

```bash
# Create a script named categorized-download.sh
#!/bin/bash

# Create category directories
mkdir -p ~/Pictures/Wallpapers/{nature,abstract,city}

# Download wallpapers by category
python main.py --source unsplash --query "forest mountains" --output ~/Pictures/Wallpapers/nature --limit 10
python main.py --source wallhaven --query "abstract digital" --output ~/Pictures/Wallpapers/abstract --limit 10
python main.py --source pixabay --query "city skyline" --output ~/Pictures/Wallpapers/city --limit 10

echo "Downloaded categorized wallpapers!"
```

### Automated Daily Downloads

Create a script to download fresh wallpapers daily:

```bash
# Create a script named daily-wallpapers.sh
#!/bin/bash

# Set date for unique folder
TODAY=$(date +"%Y-%m-%d")
DOWNLOAD_DIR=~/Pictures/Wallpapers/daily/$TODAY

# Create the directory
mkdir -p $DOWNLOAD_DIR

# Download today's wallpapers - different query each day of week
DAY_OF_WEEK=$(date +"%u")

case $DAY_OF_WEEK in
  1) QUERY="mountains" ;;  # Monday
  2) QUERY="ocean" ;;      # Tuesday
  3) QUERY="forest" ;;     # Wednesday
  4) QUERY="desert" ;;     # Thursday
  5) QUERY="city" ;;       # Friday
  6) QUERY="space" ;;      # Saturday
  7) QUERY="abstract" ;;   # Sunday
esac

echo "Today's wallpaper theme: $QUERY"
python main.py --source unsplash --query "$QUERY" --output $DOWNLOAD_DIR --limit 3

# Optional: Set a random wallpaper as desktop background
# Uncomment and modify the line below for your desktop environment
# RANDOM_WALLPAPER=$(find $DOWNLOAD_DIR -type f | shuf -n 1)
# gsettings set org.gnome.desktop.background picture-uri "file://$RANDOM_WALLPAPER"

echo "Downloaded daily wallpapers to $DOWNLOAD_DIR"
```

Add it to your crontab to run daily:

```bash
# Add to crontab (runs at 9 AM every day)
crontab -e
# Add this line:
0 9 * * * /path/to/your/daily-wallpapers.sh >> ~/wallpaper-logs.txt 2>&1
```

## Programmatic Usage Examples

### Basic Script

Here's a simple Python script to download wallpapers programmatically:

```python
# simple_script.py
import asyncio
import os
from pathlib import Path
from src.scrapers.unsplash_scraper import UnsplashScraper

async def main():
    # Configure the scraper
    download_dir = Path("~/Pictures/Wallpapers").expanduser()
    api_key = os.environ.get("UNSPLASH_API_KEY")
    
    # Create the scraper
    scraper = UnsplashScraper(
        download_directory=download_dir,
        api_key=api_key,
        rate_limit=1.0,
        max_concurrent_downloads=3
    )
    
    # Get wallpaper list
    wallpapers = await scraper.get_wallpaper_list(
        query="minimal",
        orientation="landscape",
        per_page=10
    )
    
    print(f"Found {len(wallpapers)} wallpapers")
    
    # Download all wallpapers
    downloaded = await scraper.download_all()
    
    print(f"Successfully downloaded {len(downloaded)} wallpapers")

if __name__ == "__main__":
    asyncio.run(main())
```

### Multi-Source Downloader

A more advanced example that downloads from multiple sources:

```python
# multi_source.py
import asyncio
import os
from pathlib import Path
import logging

# Configure logging
logging.basicConfig(level=logging.INFO)

# Import scrapers
from src.scrapers.unsplash_scraper import UnsplashScraper
from src.scrapers.wallhaven_scraper import WallhavenScraper
from src.scrapers.pixabay_scraper import PixabayScraper

async def download_from_source(scraper_class, api_key, query, limit, download_dir, anime=False):
    """Download wallpapers from a specific source."""
    # Create download directory
    source_dir = download_dir / scraper_class.__name__.replace("Scraper", "").lower()
    source_dir.mkdir(exist_ok=True)
    
    # Initialize scraper
    scraper = scraper_class(
        download_directory=source_dir,
        api_key=api_key,
        rate_limit=1.0
    )
    
    # Set parameters based on source and anime flag
    params = {"query": query}
    
    # Add anime-specific parameters if requested
    if anime:
        if scraper_class.__name__ == "WallhavenScraper":
            params["categories"] = "010"  # Anime only for Wallhaven
        elif query:
            # For other sources, append "anime" to the query
            params["query"] = f"{query} anime"
        else:
            params["query"] = "anime"
    
    # Get and filter wallpapers
    wallpapers = await scraper.get_wallpaper_list(**params)
    if limit and len(wallpapers) > limit:
        wallpapers = wallpapers[:limit]
    
    # Download wallpapers
    downloaded = await scraper.download_all()
    
    return len(downloaded)

async def main():
    # Configuration
    download_dir = Path("~/Pictures/MultiSource").expanduser()
    download_dir.mkdir(exist_ok=True, parents=True)
    
    query = "minimal landscape"
    limit = 5
    anime = True  # Set to True to download anime wallpapers
    
    # API keys
    unsplash_key = os.environ.get("UNSPLASH_API_KEY")
    wallhaven_key = os.environ.get("WALLHAVEN_API_KEY")
    pixabay_key = os.environ.get("PIXABAY_API_KEY")
    
    # Create tasks for each source
    tasks = [
        download_from_source(UnsplashScraper, unsplash_key, query, limit, download_dir, anime),
        download_from_source(WallhavenScraper, wallhaven_key, query, limit, download_dir, anime),
        download_from_source(PixabayScraper, pixabay_key, query, limit, download_dir, anime)
    ]
    
    # Run all tasks concurrently
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    # Process results
    total_downloaded = sum(r for r in results if isinstance(r, int))
    errors = [r for r in results if isinstance(r, Exception)]
    
    print(f"Downloaded {total_downloaded} wallpapers from {len(tasks) - len(errors)} sources")
    if errors:
        print(f"Encountered {len(errors)} errors")
        for error in errors:
            print(f"Error: {error}")

if __name__ == "__main__":
    asyncio.run(main())
```

### Anime Wallpaper Downloader

This example demonstrates how to programmatically download anime wallpapers from Wallhaven:

```python
# anime_downloader.py
import asyncio
import os
from pathlib import Path
from src.scrapers.wallhaven_scraper import WallhavenScraper

async def main():
    # Configure the scraper
    download_dir = Path("~/Pictures/Anime").expanduser()
    download_dir.mkdir(exist_ok=True, parents=True)
    api_key = os.environ.get("WALLHAVEN_API_KEY")
    
    # Create the scraper
    scraper = WallhavenScraper(
        download_directory=download_dir,
        api_key=api_key,
        rate_limit=2.0,
        max_concurrent_downloads=3
    )
    
    # Get anime wallpapers (categories=010 selects only anime)
    wallpapers = await scraper.get_wallpaper_list(
        query="fantasy",  # Optional query to filter anime wallpapers
        categories="010",  # This is the key setting for anime wallpapers
        purity="100",     # SFW only
        sorting="relevance",
        limit=20
    )
    
    print(f"Found {len(wallpapers)} anime wallpapers")
    
    # Download all wallpapers
    downloaded = []
    for wallpaper in wallpapers:
        path = await scraper.download_wallpaper(wallpaper)
        if path:
            downloaded.append(path)
    
    print(f"Successfully downloaded {len(downloaded)} anime wallpapers")

if __name__ == "__main__":
    asyncio.run(main())
```

### Custom Resolution Filter

This example filters for specific aspect ratios:

```python
# aspect_ratio_filter.py
import asyncio
import os
from pathlib import Path
from src.scrapers.unsplash_scraper import UnsplashScraper

async def main():
    # Configure the scraper
    download_dir = Path("~/Pictures/Ultrawide").expanduser()
    download_dir.mkdir(exist_ok=True, parents=True)
    api_key = os.environ.get("UNSPLASH_API_KEY")
    
    # Create the scraper
    scraper = UnsplashScraper(
        download_directory=download_dir,
        api_key=api_key
    )
    
    # Get wallpaper list - we'll get more than we need since we'll filter
    wallpapers = await scraper.get_wallpaper_list(
        query="landscape",
        orientation="landscape",
        per_page=30
    )
    
    # Filter for ultrawide aspect ratio (21:9 or similar)
    ultrawide_wallpapers = []
    for wallpaper in wallpapers:
        width = wallpaper.get("width", 0)
        height = wallpaper.get("height", 0)
        
        if width and height:
            aspect_ratio = width / height
            # Approximately 21:9 aspect ratio (with some tolerance)
            if 2.1 <= aspect_ratio <= 2.4:
                ultrawide_wallpapers.append(wallpaper)
    
    print(f"Found {len(ultrawide_wallpapers)} ultrawide wallpapers")
    
    # Download filtered wallpapers
    # We need to modify the scraper's wallpaper list
    scraper._wallpaper_list = ultrawide_wallpapers
    downloaded = await scraper.download_all()
    
    print(f"Successfully downloaded {len(downloaded)} ultrawide wallpapers")

if __name__ == "__main__":
    asyncio.run(main())
```

## Integration Examples

### Desktop Environment Integration

#### GNOME Desktop

Create a script to set a random wallpaper daily:

```bash
#!/bin/bash
# random-wallpaper-gnome.sh

# Directory containing wallpapers
WALLPAPER_DIR=~/Pictures/Wallpapers

# Pick a random wallpaper
WALLPAPER=$(find "$WALLPAPER_DIR" -type f \( -name "*.jpg" -o -name "*.png" \) | shuf -n 1)

# Set as desktop background
gsettings set org.gnome.desktop.background picture-uri "file://$WALLPAPER"
gsettings set org.gnome.desktop.background picture-uri-dark "file://$WALLPAPER"

echo "Set wallpaper: $WALLPAPER"
```

#### KDE Plasma

For KDE Plasma desktops:

```bash
#!/bin/bash
# random-wallpaper-kde.sh

# Directory containing wallpapers
WALLPAPER_DIR=~/Pictures/Wallpapers

# Pick a random wallpaper
WALLPAPER=$(find "$WALLPAPER_DIR" -type f \( -name "*.jpg" -o -name "*.png" \) | shuf -n 1)

# Set as desktop background
qdbus org.kde.plasmashell /PlasmaShell org.kde.PlasmaShell.evaluateScript "
    var allDesktops = desktops();
    for (i=0;i<allDesktops.length;i++) {
        d = allDesktops[i];
        d.wallpaperPlugin = 'org.kde.image';
        d.currentConfigGroup = Array('Wallpaper', 'org.kde.image', 'General');
        d.writeConfig('Image', 'file://$WALLPAPER');
    }
"

echo "Set wallpaper: $WALLPAPER"
```

## Next Steps

- Check the [Usage Guide](Usage.md) for more detailed command options
- Learn about [Configuration Options](Configuration.md)
- Explore [Supported Scrapers](Scrapers.md) for source-specific examples
