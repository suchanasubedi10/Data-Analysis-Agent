# Data Analysis Agent

An intelligent data analysis agent powered by Google's Gemini AI that allows you to analyze CSV and Excel files using natural language queries.

## Features

- 📊 Upload CSV or Excel files
- 🤖 AI-powered data analysis using Google Gemini
- 💬 Natural language query interface
- 🔍 Automatic data preprocessing and type detection
- 📈 Interactive data visualization with Streamlit

## Requirements

- Python 3.8+
- Google API Key (Gemini)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/Data-Analysis-Agent.git
cd Data-Analysis-Agent
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file and add your Google API key:
```
GOOGLE_API_KEY=your_api_key_here
```

## Usage

Run the Streamlit app:
```bash
streamlit run data_analyst.py
```

Then:
1. Upload your CSV or Excel file
2. Enter your query in natural language
3. Get AI-powered insights and analysis

## Technologies Used

- **Streamlit**: Web interface
- **Google Gemini**: AI model for natural language processing
- **Pandas**: Data manipulation and analysis
- **DuckDB**: Fast SQL queries on data
- **Agno**: AI agent framework

## Environment Variables

- `GOOGLE_API_KEY`: Your Google Gemini API key

## License

MIT License
