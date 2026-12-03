# Market Research Agent (n8n)

An n8n workflow that turns a form submission into an AI-generated market research report and emails it automatically.

## How it works

1. **On form submission:** Collects the research request
2. **Edit Fields:** Cleans and prepares the input
3. **Google Maps search (SerpApi):** Finds relevant businesses
4. **Enhanced Extract Data (Code node):** Extracts the key business details
5. **Loop Over Items + HTTP Request:** Fetches extra information for each business
6. **Enhanced Combine Data (Code node):** Merges the extra information with the original data
7. **Aggregate + Code in JavaScript:** Builds one structured context for the AI
8. **AI Agent (OpenAI Chat Model):** Analyzes the context and writes the market research report
9. **Gmail:** Sends the final report by email

## What I learned

- Context Engineering: an AI agent needs a clear role, goal, relevant data, constraints, and an output format
- Looping over multiple records and combining data with JavaScript in n8n
- Using HTTP requests to enrich data
- Connecting AI output with Gmail

## Requirements

- An n8n account or a self-hosted n8n
- SerpApi API key
- OpenAI API key
- Gmail account connected to n8n

## How to use

1. Download `Market Research Agent.json` from this repository
2. In n8n, create a new workflow, click the three dots menu, and choose **Import from file**
3. Add your own credentials for SerpApi, OpenAI, and Gmail
4. Update the recipient email in the Gmail node
5. Run the workflow and submit the form

## Note

This is a learning project. Feedback and suggestions are welcome!

## Author

Built by laila-noor30 as part of my AI Automation learning journey.
