 [![NewsNinja Banner](https://jithendra.in/banner.png)](https://jithendra.in)

# NewsNinja

NewsNinja is a powerful news aggregation and summarization tool that scrapes news from multiple sources, analyzes content, and provides concise summaries. It features audio output for accessibility and supports integration with Reddit and other platforms.

## Features
- **Multi-source News Scraping:** Collects news from various websites and Reddit.
- **Summarization:** Uses advanced models to generate short, informative summaries.
- **Text-to-Speech:** Converts news summaries to audio for hands-free consumption.
- **User-friendly Frontend:** Simple interface for browsing, searching, and listening to news.
- **Extensible Models:** Easily add new sources or improve summarization logic.

## Getting Started

### Prerequisites
- Python 3.8+
- [pipenv](https://pipenv.pypa.io/en/latest/)

### Installation
1. Clone the repository:
	```powershell
	git clone https://github.com/Jithendra1101/NewsNinja.git
	cd NewsNinja/NewsNinja
	```
2. Install dependencies:
	```powershell
	pipenv install
	```
3. Run the frontend:
	```powershell
	python frontend.py
	```
4. Run the backend (if separate):
	```powershell
	python backend.py
	```

## Usage
- Open the frontend in your browser.
- Browse, search, and listen to the latest news.
- Customize sources and models in `news_scraper.py` and `models.py`.

## Project Structure
```
backend.py         # Backend server logic
frontend.py        # Frontend application (Streamlit)
models.py          # ML models for summarization
news_scraper.py    # News scraping logic
reddit_scraper.py  # Reddit integration
utils.py           # Utility functions
audio/             # Generated audio files
Pipfile, Pipfile.lock # Dependency management
README.md          # Project documentation
```

## Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License
This project is licensed under the MIT License.

---

### Made with ❤️ by Jithendra

#### Connect with me:
- [GitHub](https://github.com/Jithendra1101)
- [LinkedIn](https://www.linkedin.com/in/jithendra11)
- [Website](https://jithendra.in)

---

#### Social Links (for UI integration)
```js
GitHub: {
	 name: "GitHub",
	 url: "https://github.com/Jithendra1101",
	 icon: Icons.github,
	 navbar: true,
},
LinkedIn: {
	 name: "LinkedIn",
	 url: "https://www.linkedin.com/in/jithendra11",
	 icon: Icons.linkedin,
}
```