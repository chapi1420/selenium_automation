# Selenium Automation

First steps with **Selenium WebDriver**: controlling a real Chrome browser from Python.

| File | What it does |
|---|---|
| [interaction.py](interaction.py) | Opens Wikipedia's main page and reads the current number of English articles from the page |
| [test_selenium.py](test_selenium.py) | Checks the setup: installs the matching ChromeDriver automatically, opens a page and closes the browser |

## Run it

```bash
pip install selenium webdriver-manager
python test_selenium.py     # check the setup
python interaction.py       # scrape the article count
```

You need Google Chrome installed.

## Author

Nahom Temesgen Nadew · [GitHub](https://github.com/chapi1420) · [LinkedIn](https://www.linkedin.com/in/nahom-temesgen-nadew-8b504534b)
