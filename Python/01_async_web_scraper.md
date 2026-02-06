# 🐍 Project 1: Async Web Scraper

## Overview
Build a high-performance asynchronous web scraper that can fetch and parse multiple URLs concurrently while respecting rate limits and handling errors gracefully.

## Learning Objectives
- Master `asyncio` and the event loop
- Understand `aiohttp` for async HTTP requests
- Implement rate limiting and backoff strategies
- Parse HTML with BeautifulSoup
- Handle concurrent I/O efficiently

## Requirements

### Functional Requirements
1. Accept a list of URLs (from file or command line)
2. Fetch all URLs concurrently with configurable concurrency limit
3. Parse HTML and extract specified data (links, text, images, etc.)
4. Respect rate limits per domain
5. Handle timeouts and retries with exponential backoff
6. Save results to JSON/CSV
7. Show progress with live statistics

### Technical Requirements
- Use `asyncio` as the async framework
- Use `aiohttp` for HTTP requests (not `requests`)
- Use `BeautifulSoup4` for HTML parsing
- Implement semaphore-based concurrency control
- Use `asyncio.Queue` for task distribution
- Proper error handling and logging

## Project Structure

```
async_web_scraper/
├── __init__.py
├── main.py              # Entry point and CLI
├── scraper.py           # Core scraping logic
├── rate_limiter.py      # Rate limiting implementation
├── parser.py            # HTML parsing utilities
├── models.py            # Data models (dataclasses)
├── config.py            # Configuration management
├── utils.py             # Helper functions
├── tests/
│   ├── __init__.py
│   ├── test_scraper.py
│   └── test_rate_limiter.py
└── requirements.txt
```

## Implementation Guide

### Step 1: Set Up Project Structure (15 min)

```bash
mkdir async_web_scraper && cd async_web_scraper
python -m venv venv
source venv/bin/activate
pip install aiohttp aiofiles beautifulsoup4 lxml rich
```

Create `requirements.txt`:
```
aiohttp>=3.9.0
aiofiles>=23.0.0
beautifulsoup4>=4.12.0
lxml>=5.0.0
rich>=13.0.0
```

### Step 2: Define Data Models (20 min)

Create `models.py`:

```python
from dataclasses import dataclass, field
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum

class ScrapeStatus(Enum):
    PENDING = "pending"
    SUCCESS = "success"
    FAILED = "failed"
    TIMEOUT = "timeout"
    RATE_LIMITED = "rate_limited"

@dataclass
class ScrapeResult:
    url: str
    status: ScrapeStatus
    status_code: Optional[int] = None
    content: Optional[str] = None
    extracted_data: Dict[str, Any] = field(default_factory=dict)
    error: Optional[str] = None
    elapsed_time: float = 0.0
    timestamp: datetime = field(default_factory=datetime.now)
    retries: int = 0

@dataclass
class ScrapeConfig:
    max_concurrency: int = 10
    timeout: float = 30.0
    max_retries: int = 3
    retry_delay: float = 1.0
    rate_limit_per_domain: float = 1.0  # requests per second
    user_agent: str = "AsyncScraper/1.0"
```

### Step 3: Implement Rate Limiter (45 min)

Create `rate_limiter.py`:

```python
import asyncio
from collections import defaultdict
from urllib.parse import urlparse
import time

class DomainRateLimiter:
    """Per-domain rate limiter using token bucket algorithm."""
    
    def __init__(self, requests_per_second: float = 1.0):
        self.requests_per_second = requests_per_second
        self.min_interval = 1.0 / requests_per_second
        self._last_request: dict[str, float] = defaultdict(float)
        self._locks: dict[str, asyncio.Lock] = defaultdict(asyncio.Lock)
    
    def _get_domain(self, url: str) -> str:
        """Extract domain from URL."""
        parsed = urlparse(url)
        return parsed.netloc
    
    async def acquire(self, url: str) -> None:
        """Wait until request is allowed for this domain."""
        domain = self._get_domain(url)
        
        async with self._locks[domain]:
            now = time.monotonic()
            elapsed = now - self._last_request[domain]
            
            if elapsed < self.min_interval:
                wait_time = self.min_interval - elapsed
                await asyncio.sleep(wait_time)
            
            self._last_request[domain] = time.monotonic()
    
    async def __aenter__(self):
        return self
    
    async def __aexit__(self, *args):
        pass


class AdaptiveRateLimiter(DomainRateLimiter):
    """Rate limiter that adapts based on 429 responses."""
    
    def __init__(self, initial_rps: float = 1.0):
        super().__init__(initial_rps)
        self._domain_rps: dict[str, float] = defaultdict(lambda: initial_rps)
    
    def slow_down(self, url: str, factor: float = 0.5) -> None:
        """Reduce rate for a domain after rate limit hit."""
        domain = self._get_domain(url)
        self._domain_rps[domain] *= factor
        # Minimum 1 request per 10 seconds
        self._domain_rps[domain] = max(self._domain_rps[domain], 0.1)
    
    def speed_up(self, url: str, factor: float = 1.1) -> None:
        """Gradually increase rate after successful requests."""
        domain = self._get_domain(url)
        self._domain_rps[domain] = min(
            self._domain_rps[domain] * factor,
            self.requests_per_second  # Never exceed initial rate
        )
```

### Step 4: Implement HTML Parser (30 min)

Create `parser.py`:

```python
from bs4 import BeautifulSoup
from typing import List, Dict, Any, Optional
from urllib.parse import urljoin
import re

class HTMLParser:
    """Flexible HTML parser for extracting structured data."""
    
    def __init__(self, html: str, base_url: str):
        self.soup = BeautifulSoup(html, 'lxml')
        self.base_url = base_url
    
    def get_title(self) -> Optional[str]:
        """Extract page title."""
        title_tag = self.soup.find('title')
        return title_tag.get_text(strip=True) if title_tag else None
    
    def get_meta(self, name: str) -> Optional[str]:
        """Extract meta tag content."""
        meta = self.soup.find('meta', attrs={'name': name})
        if meta:
            return meta.get('content')
        # Try property (for Open Graph)
        meta = self.soup.find('meta', attrs={'property': name})
        return meta.get('content') if meta else None
    
    def get_links(self, absolute: bool = True) -> List[Dict[str, str]]:
        """Extract all links from page."""
        links = []
        for a in self.soup.find_all('a', href=True):
            href = a['href']
            if absolute:
                href = urljoin(self.base_url, href)
            links.append({
                'url': href,
                'text': a.get_text(strip=True),
            })
        return links
    
    def get_images(self, absolute: bool = True) -> List[Dict[str, str]]:
        """Extract all images from page."""
        images = []
        for img in self.soup.find_all('img'):
            src = img.get('src', '')
            if absolute and src:
                src = urljoin(self.base_url, src)
            images.append({
                'src': src,
                'alt': img.get('alt', ''),
            })
        return images
    
    def get_text(self, selector: Optional[str] = None) -> str:
        """Extract text content."""
        target = self.soup.select_one(selector) if selector else self.soup.body
        if not target:
            return ""
        # Remove script and style elements
        for script in target(['script', 'style']):
            script.decompose()
        return target.get_text(separator=' ', strip=True)
    
    def select(self, selector: str) -> List[Dict[str, Any]]:
        """Extract elements using CSS selector."""
        results = []
        for el in self.soup.select(selector):
            results.append({
                'tag': el.name,
                'text': el.get_text(strip=True),
                'attrs': dict(el.attrs),
            })
        return results
    
    def extract_structured_data(self) -> Dict[str, Any]:
        """Extract JSON-LD structured data."""
        data = []
        for script in self.soup.find_all('script', type='application/ld+json'):
            try:
                import json
                data.append(json.loads(script.string))
            except (json.JSONDecodeError, TypeError):
                continue
        return {'json_ld': data}
```

### Step 5: Core Scraper Implementation (60 min)

Create `scraper.py`:

```python
import asyncio
import aiohttp
from typing import List, Optional, Callable, Any
import time
from models import ScrapeResult, ScrapeConfig, ScrapeStatus
from rate_limiter import AdaptiveRateLimiter
from parser import HTMLParser

class AsyncScraper:
    """High-performance async web scraper."""
    
    def __init__(self, config: Optional[ScrapeConfig] = None):
        self.config = config or ScrapeConfig()
        self.rate_limiter = AdaptiveRateLimiter(
            self.config.rate_limit_per_domain
        )
        self._session: Optional[aiohttp.ClientSession] = None
        self._semaphore: Optional[asyncio.Semaphore] = None
    
    async def __aenter__(self):
        await self.start()
        return self
    
    async def __aexit__(self, *args):
        await self.close()
    
    async def start(self) -> None:
        """Initialize session and semaphore."""
        timeout = aiohttp.ClientTimeout(total=self.config.timeout)
        headers = {'User-Agent': self.config.user_agent}
        self._session = aiohttp.ClientSession(
            timeout=timeout,
            headers=headers,
        )
        self._semaphore = asyncio.Semaphore(self.config.max_concurrency)
    
    async def close(self) -> None:
        """Clean up resources."""
        if self._session:
            await self._session.close()
    
    async def fetch_one(
        self,
        url: str,
        extractor: Optional[Callable[[HTMLParser], dict]] = None,
    ) -> ScrapeResult:
        """Fetch and parse a single URL."""
        result = ScrapeResult(url=url, status=ScrapeStatus.PENDING)
        
        for attempt in range(self.config.max_retries + 1):
            result.retries = attempt
            start_time = time.monotonic()
            
            try:
                # Rate limiting
                await self.rate_limiter.acquire(url)
                
                # Concurrency limiting
                async with self._semaphore:
                    async with self._session.get(url) as response:
                        result.status_code = response.status
                        
                        if response.status == 429:
                            # Rate limited - back off
                            self.rate_limiter.slow_down(url)
                            result.status = ScrapeStatus.RATE_LIMITED
                            await asyncio.sleep(
                                self.config.retry_delay * (2 ** attempt)
                            )
                            continue
                        
                        response.raise_for_status()
                        content = await response.text()
                        result.content = content
                        
                        # Parse and extract if extractor provided
                        if extractor:
                            parser = HTMLParser(content, url)
                            result.extracted_data = extractor(parser)
                        
                        result.status = ScrapeStatus.SUCCESS
                        self.rate_limiter.speed_up(url)
                        break
                        
            except asyncio.TimeoutError:
                result.status = ScrapeStatus.TIMEOUT
                result.error = "Request timed out"
                
            except aiohttp.ClientError as e:
                result.status = ScrapeStatus.FAILED
                result.error = str(e)
                
            except Exception as e:
                result.status = ScrapeStatus.FAILED
                result.error = f"Unexpected error: {e}"
            
            finally:
                result.elapsed_time = time.monotonic() - start_time
            
            # Retry with backoff
            if attempt < self.config.max_retries:
                await asyncio.sleep(
                    self.config.retry_delay * (2 ** attempt)
                )
        
        return result
    
    async def fetch_many(
        self,
        urls: List[str],
        extractor: Optional[Callable[[HTMLParser], dict]] = None,
        progress_callback: Optional[Callable[[int, int], None]] = None,
    ) -> List[ScrapeResult]:
        """Fetch multiple URLs concurrently."""
        total = len(urls)
        completed = 0
        results = []
        
        async def fetch_with_progress(url: str) -> ScrapeResult:
            nonlocal completed
            result = await self.fetch_one(url, extractor)
            completed += 1
            if progress_callback:
                progress_callback(completed, total)
            return result
        
        tasks = [fetch_with_progress(url) for url in urls]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # Convert exceptions to failed results
        final_results = []
        for url, result in zip(urls, results):
            if isinstance(result, Exception):
                final_results.append(ScrapeResult(
                    url=url,
                    status=ScrapeStatus.FAILED,
                    error=str(result),
                ))
            else:
                final_results.append(result)
        
        return final_results
```

### Step 6: CLI Interface (30 min)

Create `main.py`:

```python
import asyncio
import argparse
import json
from pathlib import Path
from rich.console import Console
from rich.progress import Progress, SpinnerColumn, TextColumn, BarColumn
from rich.table import Table
from scraper import AsyncScraper
from models import ScrapeConfig, ScrapeStatus
from parser import HTMLParser

console = Console()

def default_extractor(parser: HTMLParser) -> dict:
    """Default data extractor."""
    return {
        'title': parser.get_title(),
        'description': parser.get_meta('description'),
        'links_count': len(parser.get_links()),
        'images_count': len(parser.get_images()),
    }

async def main():
    parser = argparse.ArgumentParser(description='Async Web Scraper')
    parser.add_argument('urls', nargs='*', help='URLs to scrape')
    parser.add_argument('-f', '--file', help='File containing URLs (one per line)')
    parser.add_argument('-o', '--output', default='results.json', help='Output file')
    parser.add_argument('-c', '--concurrency', type=int, default=10)
    parser.add_argument('-t', '--timeout', type=float, default=30.0)
    parser.add_argument('-r', '--rate-limit', type=float, default=2.0)
    parser.add_argument('--extract-links', action='store_true')
    args = parser.parse_args()
    
    # Collect URLs
    urls = list(args.urls)
    if args.file:
        urls.extend(Path(args.file).read_text().strip().split('\n'))
    
    if not urls:
        console.print("[red]No URLs provided![/red]")
        return
    
    console.print(f"[bold]Scraping {len(urls)} URLs...[/bold]\n")
    
    config = ScrapeConfig(
        max_concurrency=args.concurrency,
        timeout=args.timeout,
        rate_limit_per_domain=args.rate_limit,
    )
    
    with Progress(
        SpinnerColumn(),
        TextColumn("[progress.description]{task.description}"),
        BarColumn(),
        TextColumn("[progress.percentage]{task.percentage:>3.0f}%"),
        console=console,
    ) as progress:
        task = progress.add_task("Scraping...", total=len(urls))
        
        def update_progress(completed: int, total: int):
            progress.update(task, completed=completed)
        
        async with AsyncScraper(config) as scraper:
            results = await scraper.fetch_many(
                urls,
                extractor=default_extractor,
                progress_callback=update_progress,
            )
    
    # Display summary
    table = Table(title="Scrape Results")
    table.add_column("URL", style="cyan", max_width=50)
    table.add_column("Status", style="green")
    table.add_column("Time", justify="right")
    table.add_column("Title", max_width=30)
    
    success = failed = 0
    for r in results:
        status_style = "green" if r.status == ScrapeStatus.SUCCESS else "red"
        table.add_row(
            r.url[:50],
            f"[{status_style}]{r.status.value}[/{status_style}]",
            f"{r.elapsed_time:.2f}s",
            (r.extracted_data.get('title') or '')[:30],
        )
        if r.status == ScrapeStatus.SUCCESS:
            success += 1
        else:
            failed += 1
    
    console.print(table)
    console.print(f"\n[bold green]Success: {success}[/bold green] | [bold red]Failed: {failed}[/bold red]")
    
    # Save results
    output_data = [
        {
            'url': r.url,
            'status': r.status.value,
            'status_code': r.status_code,
            'elapsed_time': r.elapsed_time,
            'data': r.extracted_data,
            'error': r.error,
        }
        for r in results
    ]
    
    Path(args.output).write_text(json.dumps(output_data, indent=2))
    console.print(f"\n[dim]Results saved to {args.output}[/dim]")

if __name__ == '__main__':
    asyncio.run(main())
```

### Step 7: Testing (30 min)

Create `tests/test_rate_limiter.py`:

```python
import pytest
import asyncio
import time
from rate_limiter import DomainRateLimiter

@pytest.mark.asyncio
async def test_rate_limiter_delays_requests():
    limiter = DomainRateLimiter(requests_per_second=2.0)  # 0.5s between requests
    
    url = "https://example.com/page1"
    
    start = time.monotonic()
    await limiter.acquire(url)
    await limiter.acquire(url)
    elapsed = time.monotonic() - start
    
    assert elapsed >= 0.4  # Should have waited ~0.5s

@pytest.mark.asyncio
async def test_rate_limiter_per_domain():
    limiter = DomainRateLimiter(requests_per_second=1.0)
    
    # Different domains should not block each other
    start = time.monotonic()
    await asyncio.gather(
        limiter.acquire("https://example.com/1"),
        limiter.acquire("https://other.com/1"),
    )
    elapsed = time.monotonic() - start
    
    assert elapsed < 0.1  # Should be nearly instant
```

## Testing Your Implementation

```bash
# Run with test URLs
python main.py https://example.com https://httpbin.org/html

# Run with URL file
echo "https://example.com
https://httpbin.org/html
https://python.org" > urls.txt
python main.py -f urls.txt -c 5 -o output.json

# Run tests
pytest tests/ -v
```

## Extensions & Challenges

1. **Add proxy support** - Rotate through proxy list
2. **JavaScript rendering** - Integrate with Playwright/Puppeteer
3. **Distributed scraping** - Use Redis for task queue across workers
4. **Politeness** - Parse and respect robots.txt
5. **Caching** - Cache responses to avoid duplicate requests
6. **Export formats** - Add CSV, SQLite, and Parquet output

## Key Concepts Demonstrated

- **asyncio event loop** - Understanding how async/await works
- **aiohttp sessions** - Connection pooling and reuse
- **Semaphores** - Limiting concurrent operations
- **Rate limiting** - Token bucket algorithm
- **Error handling** - Retry logic with exponential backoff
- **Data extraction** - BeautifulSoup parsing patterns
