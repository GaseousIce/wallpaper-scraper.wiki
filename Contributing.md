# Contributing Guide

Thank you for your interest in contributing to the Wallpaper Scraper project! This guide will help you understand how to contribute effectively.

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment for everyone. Please be considerate of different perspectives and experiences.

## Ways to Contribute

There are many ways to contribute to this project:

1. **Code Contributions**: Implement new features, fix bugs, or improve performance
2. **Documentation**: Improve or extend the documentation, wiki, or code comments
3. **Testing**: Write tests, report bugs, or verify fixes
4. **Feature Requests**: Suggest new features or improvements
5. **Design**: Improve UI elements, create graphics, or enhance usability
6. **Bug Reports**: Report issues you encounter with detailed steps to reproduce

## Development Setup

### Prerequisites

- Python 3.8 or higher
- Git
- A code editor (VSCode, PyCharm, etc.)

### Local Development Environment

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/GaseousIce/wallpaper-scraper.git
   cd wallpaper-scraper
   ```

3. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt  # If available
   ```

5. Set up pre-commit hooks:
   ```bash
   cp pre-commit-hook .git/hooks/pre-commit
   chmod +x .git/hooks/pre-commit
   ```

### Running Tests

Run the test suite to ensure everything is working correctly:

```bash
python -m tests.test_scraper
```

## Development Workflow

1. **Create a Branch**: Create a branch for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**: Implement your changes, following the coding standards

3. **Test Your Changes**: Run tests and ensure they pass:
   ```bash
   python -m tests.test_scraper
   ```

4. **Commit Your Changes**: Use clear commit messages:
   ```bash
   git commit -m "Add feature: your feature description"
   ```

5. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**: Submit a pull request from your fork to the main repository

## Coding Standards

### Style Guidelines

- Follow [PEP 8](https://pep8.org/) style guidelines
- Use 4 spaces for indentation (no tabs)
- Keep line length to 88 characters or less
- Use meaningful variable and function names
- Write docstrings for all functions, classes, and modules

### Example Code Style

```python
def calculate_aspect_ratio(width: int, height: int) -> float:
    """
    Calculate the aspect ratio of an image.
    
    Args:
        width: The image width in pixels
        height: The image height in pixels
        
    Returns:
        The aspect ratio as a float (width/height)
        
    Raises:
        ValueError: If height is zero
    """
    if height == 0:
        raise ValueError("Height cannot be zero")
        
    return width / height
```

### Type Hints

Use type hints for function parameters and return values:

```python
from typing import List, Dict, Any, Optional
from pathlib import Path

async def download_images(urls: List[str], 
                          output_dir: Path) -> Dict[str, Optional[Path]]:
    ...
```

### Error Handling

- Use proper exception handling
- Create specific exception types when appropriate
- Log exceptions with contextual information

## Adding a New Scraper

To add support for a new wallpaper source:

1. Create a new file in `src/scrapers/` (e.g., `new_source_scraper.py`)
2. Implement the `BaseScraper` interface
3. Add appropriate documentation and tests
4. Register the new scraper in `main.py`

### Scraper Template

```python
from src.scrapers.base_scraper import BaseScraper
from pathlib import Path
from typing import List, Dict, Any, Optional
import logging

logger = logging.getLogger(__name__)

class NewSourceScraper(BaseScraper):
    """
    Scraper implementation for NewSource.
    
    [Add documentation about the source, its features, and limitations]
    """
    
    def __init__(self, 
                 download_directory: Path, 
                 api_key: Optional[str] = None,
                 **kwargs):
        """Initialize the NewSource scraper."""
        super().__init__(
            base_url="https://api.newsource.com",
            download_directory=download_directory,
            **kwargs
        )
        self.api_key = api_key
        
    async def get_wallpaper_list(self, **kwargs) -> List[Dict[str, Any]]:
        """Get a list of available wallpapers from NewSource."""
        # Implementation here
        
    async def download_wallpaper(self, wallpaper_data: Dict[str, Any]) -> Optional[Path]:
        """Download a single wallpaper from NewSource."""
        # Implementation here
```

## Documentation

### Code Documentation

- Document all public methods, classes, and modules
- Explain parameters, return values, and possible exceptions
- Include examples for complex functionality

### Wiki Documentation

When updating features, remember to update the wiki documentation:

1. Update relevant wiki pages with new features or changes
2. Add new wiki pages for major features
3. Keep examples up-to-date

## Pull Request Process

1. **Update Tests**: Add or update tests for your changes
2. **Update Documentation**: Update relevant documentation
3. **Describe Your Changes**: Provide a clear description of what your PR does
4. **Reference Issues**: Link to any related issues
5. **Pass CI Checks**: Ensure all CI checks pass
6. **Review**: Respond to any feedback from maintainers

## Reporting Bugs

When reporting bugs, please include:

1. **Description**: Clear description of the issue
2. **Steps to Reproduce**: Detailed steps to reproduce the problem
3. **Expected Behavior**: What you expected to happen
4. **Actual Behavior**: What actually happened
5. **Environment**: Your OS, Python version, and dependency versions
6. **Logs**: Relevant log output (with sensitive information removed)

## Feature Requests

For feature requests, please include:

1. **Description**: Clear description of the proposed feature
2. **Use Case**: Why this feature would be useful
3. **Alternatives**: Any alternative solutions you've considered
4. **Additional Context**: Any other context or screenshots

## Community

- **Discussions**: Join discussions on GitHub
- **Questions**: Ask questions in the Issues section with the "question" label

## License

By contributing to this project, you agree that your contributions will be licensed under the project's license.

## Attribution

We appreciate all contributors and will maintain an AUTHORS file to acknowledge contributions.

Thank you for helping to improve the Wallpaper Scraper!
