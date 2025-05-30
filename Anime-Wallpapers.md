# Anime Wallpapers

This page explains how to use the Wallpaper Scraper to download anime wallpapers specifically.

## Overview

The Wallpaper Scraper supports downloading anime wallpapers with the `--anime` flag. This feature works best with Wallhaven, which has a dedicated anime category, but also works with other providers through search queries.

## Provider-Specific Support

Different wallpaper providers have varying levels of support for anime content:

| Provider | Anime Support | Implementation Method | Recommended |
|----------|---------------|------------------------|------------|
| Wallhaven | Excellent | Dedicated category filter (010) | ✅ Yes |
| Pixabay | Limited | Keyword search | ⚠️ Limited |
| Unsplash | Very Limited | Keyword search | ❌ Not recommended |

## Usage

### Basic Command

To download anime wallpapers:

```bash
# Download anime wallpapers from Wallhaven (recommended)
python main.py --source wallhaven --anime

# Download anime wallpapers with a specific query
python main.py --source wallhaven --anime --query "fantasy"
```

### Helper Scripts

You can also use the included helper scripts:

#### Linux/macOS
```bash
# Download anime wallpapers
./download-wallpapers.sh --anime --source wallhaven
```

#### Windows
```cmd
# Download anime wallpapers
download-wallpapers.bat --anime --source wallhaven
```

### Multi-Source Downloader

The multi-source downloader also supports the anime flag:

```bash
# Download anime wallpapers from all sources
python examples/multi_source_downloader.py --query "fantasy" --anime
```

## Combining with Other Options

The anime flag can be combined with other options:

```bash
# Download anime wallpapers with specific resolution
python main.py --source wallhaven --anime --resolution 1920x1080

# Download limited number of anime wallpapers
python main.py --source wallhaven --anime --limit 10

# Download anime wallpapers with specific query and orientation
python main.py --source wallhaven --anime --query "scenery" --orientation landscape
```

## Technical Implementation

The `--anime` flag works differently depending on the provider:

- **Wallhaven**: Sets the `categories` parameter to "010", which specifically targets the anime category
- **Unsplash/Pixabay**: Adds "anime" to the search query to find anime-related content

## Tips for Finding Anime Wallpapers

- **Best Provider**: Wallhaven is the most reliable source for anime wallpapers
- **Effective Queries**: Try specific terms like "anime scenery", "anime character names", or "anime movie titles"
- **Resolution**: Anime wallpapers are often available in various resolutions
- **Tags**: On Wallhaven, anime wallpapers are well-tagged, making search more effective

## Next Steps

- Check the [Usage Guide](Usage.md) for general usage information
- Explore [Wallhaven Scraper](Scrapers.md#wallhaven-scraper) for more detailed options
- See [Configuration Options](Configuration.md) for customizing your downloads
