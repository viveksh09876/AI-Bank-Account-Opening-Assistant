# AI Bank Account Opening Assistant

A Python tool that scrapes bank website and uses OpenAI's GPT-4o-mini to recommend type of account to open based on your requirements.

## What It Does

- Scrapes Bank website
- Uses AI to analyze user specific needs
- Provides smart recommendations with reasons why account type matches

## Quick Start

### Prerequisites
- Python 3.7+
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))

### Installation

1. **Install required packages:**
   ```bash
   pip install requests beautifulsoup4 openai python-dotenv ipython
   ```

2. **Set up your API key:**
   
   Create a `.env` file in the same directory as your script:
   ```
   OPENAI_API_KEY=your_openai_api_key_here
   ```

3. **Run the script:**
   ```bash
   python your_script_name.py
   ```

## How to Use

### Basic Usage

The script is pre-configured to search for bank account options available in HDFC bank. Just run it and you'll get AI-powered recommendations!

### Customizing Your Search

**Change the Bank:**
```python
website_url = "{your bank url where account types are listed}"
```

**Update your requirements:**
```python
user_prompt = "i am a salaried professional and want to open an account for saving my salary. Suggest an account for me"
```


## Example Output

```
Starting Banking AI Assistant
Scraping types of accounts options from : https://www.hdfcbank.com/personal/save/accounts/savings-accounts
Savings Account - Open Bank Account Online with Aadhaar | HDFC Bank
Content Length: 40807 characters

# Recommended Bank Account Option

Based on your status as a salaried professional looking to save your salary, I recommend the following account:

## **High-Interest Savings Account**

### Key Features

- **Higher Interest Rates:** Earn more on your savings compared to standard savings accounts.  
- **Easy Access:** With online banking, you can manage your account and transfers easily.  
- **No Monthly Fees:** Often there are no ongoing monthly maintenance fees.  

### Benefits

- **Ideal for Saving Salaries:** Specifically designed to help you maximize your savings.  
- **Safety and Security:** Funds are often FDIC-insured, providing you with peace of mind.  
- **Flexible Withdrawal Options:** While it encourages saving, you can still access funds when needed.  

This account type should cater well to your needs as a salaried professional by allowing you to grow your savings effectively.

```

## Requirements

Create a `requirements.txt` file:
```
requests>=2.28.0
beautifulsoup4>=4.11.0
openai>=1.0.0
python-dotenv>=0.19.0
ipython>=8.0.0
```

Install with: `pip install -r requirements.txt`

## Important Notes

### API Costs
- Uses GPT-4o-mini model (very affordable - ~$0.001 per request)
- Monitor usage at: https://platform.openai.com/usage

### Rate Limits
- Free OpenAI accounts: 3 requests per minute
- The script makes 1 request per run

## How It Works

1. **Web Scraping:** Downloads the property listing page
2. **Text Extraction:** Cleans HTML and extracts property information  
3. **AI Analysis:** Sends your requirements + property data to GPT-4
4. **Smart Recommendations:** AI filters and ranks properties with explanations

## Troubleshooting

**"No API key found"**
- Make sure `.env` file exists in the same folder as your script
- Check the API key has no extra spaces
- Verify it starts with `sk-proj-`

**"Error fetching website"**
- Check your internet connection
- Try a different city URL
- Some websites may temporarily block requests

**No good recommendations**
- Try adjusting your budget or requirements
- Check if the website loaded properly (look at content length)
- Try a different city with more properties

## Possible Improvements

- Make it interactive (ask for user input)
- Support multiple bank websites
- Create a simple web interface

## Disclaimer

This tool is for educational purposes. Respect website terms of service.

---