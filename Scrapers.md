# Supported Scrapers

This page provides detailed information about each supported wallpaper source, their specific features, limitations, and configuration options.

## Overview

The Wallpaper Scraper tool currently supports the following sources:

1. **Unsplash**: High-quality, freely-usable photos
2. **Wallhaven**: Extensive wallpaper community collection
3. **Pixabay**: Free stock photos and wallpapers
4. **Example**: A demo scraper for testing purposes

Each scraper implements the `BaseScraper` interface and provides specific functionality for its respective source.

## Base Scraper Interface

All scrapers share common functionality defined in the `BaseScraper` abstract class:

```python
class BaseScraper(ABC):
    @abstractmethod
    async def get_wallpaper_list(self, **kwargs) -> List[Dict[str, Any]]:
        """Get a list of available wallpapers."""
        pass
    
    @abstractmethod
    async def download_wallpaper(self, wallpaper_data: Dict[str, Any]) -> Optional[Path]:
        """Download a single wallpaper."""
        pass
    
    async def download_all(self, **kwargs) -> List[Path]:
        """Download all wallpapers matching the criteria."""
        pass
```

## Unsplash Scraper

### Overview
Unsplash provides high-quality, freely-usable photos. Their API is well-documented and reliable.

### API Documentation
- [Unsplash API Documentation](https://unsplash.com/documentation)
- Registration: [Unsplash Developers](https://unsplash.com/developers)

### Specific Features
- **Random Photos**: Can fetch random photos matching criteria
- **Collections**: Can download from curated collections
- **Orientation Filtering**: Supports landscape, portrait, squarish
- **Topics**: Organize photos by predefined topics

### Usage Examples

```bash
# Basic usage
python main.py --source unsplash --query "mountains"

# With orientation and limiting
python main.py --source unsplash --query "ocean" --orientation landscape --limit 10

# Using collections (requires collection ID)
python main.py --source unsplash --collection 123456 --limit 20
```

### Limitations
- **Rate Limits**: 50 requests per hour on free plan
- **Download Tracking**: API requires tracking download events

## Wallhaven Scraper

### Overview
Wallhaven is a community-driven wallpaper collection with extensive filtering options.

### API Documentation
- [Wallhaven API Documentation](https://wallhaven.cc/help/api)
- Registration: [Wallhaven Signup](https://wallhaven.cc/join)

### Specific Features
- **Categories**: General, Anime, People
- **Purity Levels**: SFW, Sketchy (requires login)
- **Color Search**: Filter by dominant color
- **Resolution Filters**: Precise resolution filtering
- **Ratio Filtering**: Filter by aspect ratio
- **Anime Support**: Dedicated anime category available with `--anime` flag

### Usage Examples

```bash
# Basic usage
python main.py --source wallhaven --query "cyberpunk"

# With category and resolution
python main.py --source wallhaven --category general --resolution 1920x1080

# Download anime wallpapers
python main.py --source wallhaven --anime

# Download anime wallpapers with specific query
python main.py --source wallhaven --anime --query "fantasy"

# Advanced filtering
python main.py --source wallhaven --query "nature" --purity sfw --sorting relevance
```

### Limitations
- **API Key Required**: For non-SFW content and higher rate limits
- **Complex Filtering**: Some advanced filters require multiple parameters

## Pixabay Scraper

### Overview
Pixabay offers free stock photos and wallpapers under permissive licenses.

### API Documentation
- [Pixabay API Documentation](https://pixabay.com/api/docs/)
- Registration: [Pixabay Signup](https://pixabay.com/accounts/register/)

### Specific Features
- **Image Type**: Photo, Illustration, Vector
- **Categories**: Multiple predefined categories
- **Orientation**: Horizontal, Vertical, All
- **Colors**: Filter by main color

### Usage Examples

```bash
# Basic usage
python main.py --source pixabay --query "space"

# With image type and category
python main.py --source pixabay --query "abstract" --image_type illustration --category science

# Color filtering
python main.py --source pixabay --query "minimalist" --colors black
```

### Limitations
- **API Key Required**: For all requests
- **Content Variety**: More focused on stock photos than wallpapers

## Example Scraper

### Overview
The Example Scraper is a demonstration scraper that doesn't connect to any real service. It's useful for testing and development.

### Usage

```bash
# Test the example scraper
python main.py --source example --limit 5
```

### Features
- Generates dummy wallpaper data
- No API key required
- Useful for testing download functionality

## Adding Custom Scrapers

You can extend the Wallpaper Scraper by creating your own scraper classes:

1. Create a new file in `src/scrapers/` (e.g., `my_custom_scraper.py`)
2. Implement the `BaseScraper` interface
3. Register your scraper in `main.py`

Example template for a custom scraper:

```python
from src.scrapers.base_scraper import BaseScraper
from pathlib import Path
from typing import List, Dict, Any, Optional

class MyCustomScraper(BaseScraper):
    def __init__(self, download_directory: Path, **kwargs):
        super().__init__(
            base_url="https://my-wallpaper-site.com/api",
            download_directory=download_directory,
            **kwargs
        )
        
    async def get_wallpaper_list(self, **kwargs) -> List[Dict[str, Any]]:
        # Implementation here
        pass
        
    async def download_wallpaper(self, wallpaper_data: Dict[str, Any]) -> Optional[Path]:
        # Implementation here
        pass
```

Then register it in `main.py`:

```python
# Add to SCRAPERS dictionary
SCRAPERS = {
    # Existing scrapers...
    'mycustom': MyCustomScraper
}
```

## Next Steps

- Learn about [API Keys Setup](API-Keys.md)
- Check the [Usage Guide](Usage.md) for examples
- Explore [Configuration Options](Configuration.md) for customization
