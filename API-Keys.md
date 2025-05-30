# API Keys Setup

This guide explains how to obtain and configure the API keys required for each wallpaper source.

## Why API Keys Are Needed

Most wallpaper sources require API keys to:
- Track and limit usage
- Prevent abuse of their services
- Provide attribution to original creators
- Enable access to higher quality images

## Obtaining API Keys

### Unsplash API

1. Create an account at [Unsplash](https://unsplash.com/)
2. Visit the [Unsplash Developers](https://unsplash.com/developers) page
3. Click "Register as a developer"
4. Create a new application
5. Fill in the required details:
   - Application name (e.g., "My Wallpaper Collection")
   - Description (e.g., "Personal tool to download wallpapers")
   - What will you build? (e.g., "Personal wallpaper collector")
6. Accept the terms and create your application
7. You will receive your Access Key (which is your API key)

**Usage Limits**: The free Unsplash API allows 50 requests per hour. Respect these limits to avoid being blocked.

### Wallhaven API

1. Create an account at [Wallhaven](https://wallhaven.cc/)
2. Go to your [Account Settings](https://wallhaven.cc/settings/account)
3. Scroll down to the API Key section
4. Your API key should be displayed there

**Note**: Wallhaven API usage is more lenient but still has rate limits. The scraper respects these limits by default.

### Pixabay API

1. Create an account at [Pixabay](https://pixabay.com/)
2. Visit the [Pixabay API Documentation](https://pixabay.com/api/docs/)
3. Log in and your API key will be displayed on the documentation page

**Usage Limits**: Pixabay allows up to 5,000 requests per hour. The default rate limiting in the scraper is well below this limit.

## Configuring Your API Keys

You have three options for configuring your API keys:

### 1. Environment Variables

Set these environment variables in your shell:

```bash
# Set API keys as environment variables
export UNSPLASH_API_KEY="your_unsplash_key"
export WALLHAVEN_API_KEY="your_wallhaven_key"
export PIXABAY_API_KEY="your_pixabay_key"
```

For permanent configuration, add these to your `.bashrc`, `.zshrc`, or equivalent:

```bash
# Add to your shell profile file
echo 'export UNSPLASH_API_KEY="your_unsplash_key"' >> ~/.bashrc
echo 'export WALLHAVEN_API_KEY="your_wallhaven_key"' >> ~/.bashrc
echo 'export PIXABAY_API_KEY="your_pixabay_key"' >> ~/.bashrc
source ~/.bashrc
```

### 2. Configuration File

Edit your `config.json` file (copy from `config.json.example` if you haven't already):

```json
{
    "download_directory": "~/Pictures/Wallpapers",
    "rate_limit": 1.0,
    "max_concurrent_downloads": 3,
    "timeout": 60,
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36",
    "log_level": "INFO",
    "unsplash_api_key": "your_unsplash_key",
    "wallhaven_api_key": "your_wallhaven_key",
    "pixabay_api_key": "your_pixabay_key"
}
```

### 3. Command Line

Provide the API key directly when running the scraper:

```bash
python main.py --source unsplash --query "nature" --api-key "your_unsplash_key"
```

## Verifying Your API Keys

To verify that your API keys are working correctly:

```bash
# Test Unsplash API key
python main.py --source unsplash --query "test" --limit 1 --verbose

# Test Wallhaven API key
python main.py --source wallhaven --query "test" --limit 1 --verbose

# Test Pixabay API key
python main.py --source pixabay --query "test" --limit 1 --verbose
```

If successful, you should see a wallpaper downloaded. If there's an issue with your API key, you'll see an error message.

## Security Considerations

- Never commit your API keys to public repositories
- Consider using environment variables for security
- If you suspect your key has been compromised, regenerate it on the provider's website

## Next Steps

- Learn about [Configuration Options](Configuration.md)
- Explore the [Usage Guide](Usage.md)
- Check out [Supported Scrapers](Scrapers.md) for source-specific details
