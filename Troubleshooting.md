# Troubleshooting

This guide addresses common issues you might encounter when using the Wallpaper Scraper tool and provides solutions to resolve them.

## Common Issues

### API Key Problems

#### Issue: "No API key provided" error

**Symptoms:**
```
ERROR - Cannot fetch wallpapers: No API key provided
```

**Solutions:**
1. Ensure you've obtained an API key from the relevant service (see [API Keys](API-Keys.md))
2. Check that your API key is correctly set in one of these locations:
   - Environment variable (`UNSPLASH_API_KEY`, `WALLHAVEN_API_KEY`, or `PIXABAY_API_KEY`)
   - Configuration file (`config.json`)
   - Command line argument (`--api-key`)

#### Issue: "Invalid API key" or authentication errors

**Symptoms:**
```
ERROR - Failed to fetch wallpapers: HTTP 401
Error details: {"errors":["OAuth error: The access token is invalid"]}
```

**Solutions:**
1. Verify your API key is correct by checking it on the service's website
2. Ensure the key hasn't expired or been revoked
3. If you recently created the key, some services have a small delay before activation

### Download Issues

#### Issue: No wallpapers found for a search query

**Symptoms:**
```
INFO - Found 0 wallpapers on page 1
INFO - Successfully downloaded 0 wallpapers
```

**Solutions:**
1. Try a different or more general search query
2. Check if you're using too specific filters (resolution, orientation)
3. Try a different wallpaper source
4. Use the `--verbose` flag to see more details about the search request

#### Issue: Downloads are very slow

**Symptoms:**
- Downloads take much longer than expected
- Progress bars move very slowly

**Solutions:**
1. Increase concurrent downloads (if your connection supports it):
   ```bash
   python main.py --source pixabay --max-concurrent 5
   ```
2. Check your network connection
3. Ensure the rate limit isn't set too high in your configuration
4. Try a different wallpaper source

#### Issue: Downloads fail with timeout errors

**Symptoms:**
```
ERROR - Failed to download wallpaper: Timeout error
```

**Solutions:**
1. Increase the timeout value in your `config.json`:
   ```json
   {
     "timeout": 120
   }
   ```
2. Check your network connection
3. Try downloading at a less busy time

### Configuration Issues

#### Issue: Configuration file not found

**Symptoms:**
```
WARNING - Configuration file not found, using defaults
```

**Solutions:**
1. Create a configuration file:
   ```bash
   cp config.json.example config.json
   ```
2. Specify a configuration file path:
   ```bash
   python main.py --config /path/to/your/config.json
   ```

#### Issue: Invalid JSON in configuration file

**Symptoms:**
```
ERROR - Failed to parse configuration file: Expecting ',' delimiter
```

**Solutions:**
1. Check your JSON syntax with a validator
2. Restore from the example configuration:
   ```bash
   cp config.json.example config.json
   ```
3. Make sure all strings are properly quoted and all commas are in place

### File System Issues

#### Issue: Permission denied when saving wallpapers

**Symptoms:**
```
ERROR - Failed to save file: Permission denied
```

**Solutions:**
1. Check if you have write permissions to the download directory
2. Specify a different output directory:
   ```bash
   python main.py --output ~/Pictures/Wallpapers
   ```
3. Run the script with appropriate permissions

#### Issue: Disk space running out

**Symptoms:**
```
ERROR - Failed to save file: No space left on device
```

**Solutions:**
1. Free up disk space
2. Specify a different output directory on a drive with more space
3. Limit the number of wallpapers to download:
   ```bash
   python main.py --source unsplash --limit 10
   ```

## Debugging Techniques

### Enable Verbose Logging

Add the `--verbose` flag to see detailed logging information:

```bash
python main.py --source unsplash --query "nature" --verbose
```

This will show detailed API request/response information and more error details.

### Check API Status

If you're experiencing issues with a specific source, check if their API status page reports any outages:

- [Unsplash Status](https://status.unsplash.com/)
- [Pixabay Status](https://pixabay.com/blog/) (They may post about outages)

### Run Tests

Run the included tests to verify your environment is working correctly:

```bash
python -m tests.test_scraper
```

### Network Debugging

If you suspect network issues:

1. Check your internet connection
2. Verify you can reach the API endpoints in a browser
3. Check if a proxy or firewall is blocking requests

## Advanced Troubleshooting

### Clearing the Cache

Some scrapers may cache results. Try clearing any cache directories:

```bash
rm -rf ~/.cache/wallpaper-scraper/
```

### Reinstalling Dependencies

If you suspect dependency issues:

```bash
pip uninstall -r requirements.txt -y
pip install -r requirements.txt
```

### Environment Isolation

If you're experiencing unusual issues, try creating a fresh virtual environment:

```bash
python -m venv fresh_venv
source fresh_venv/bin/activate
pip install -r requirements.txt
```

## Getting Help

If you've tried the solutions here and still have issues:

1. Check the [GitHub Issues](https://github.com/GaseousIce/wallpaper-scraper/issues) for similar problems
2. Create a new issue with:
   - A clear description of the problem
   - Steps to reproduce
   - Full error messages
   - Your OS and Python version
   - Configuration settings (without API keys)

## Next Steps

- Return to the [Home](Home.md) page
- Check the [API Keys](API-Keys.md) guide
- Review [Configuration Options](Configuration.md)
