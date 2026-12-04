# Free_AI_API_Key_Hub_Mini_project
Creates a single dashboard that lists AI API providers, their free/trial access information, official websites, and API-key creation links.

#### How to run:
1. Download the notebook.
2. Open it in Jupyter Notebook.
3. Run cells from top to bottom.
4. If required, install ipywidgets.
5. Use the search box to explore providers.

**Important:** This project does not discover, scrape, or expose other people's API keys. API keys are private credentials. You can optionally enter your own key for local use; this notebook masks it and does not save it to a file.

> Free tiers, quotas, and eligibility change. Always verify current terms on the provider's official website.

#### Personal API key manager (session-only)

Enter **your own** API key. The notebook stores it only in the current Python kernel's memory and displays a masked version. It does not write the key to disk or validate it automatically.

For shared notebooks, cloud notebooks, or screen sharing, avoid entering secrets. Prefer environment variables or your platform's secret manager for real projects.

#### In your Jupyter Notebook, click the green 🔑 Add my API key button.

Then:
1. A hidden password-style input prompt will appear in the Jupyter cell output, usually below the button.
2. Click inside the prompt area.
3. Paste your Google Gemini API key.
4. Press Enter.
5. The notebook will show a masked version of your key.

#### Project conclusion

This notebook provides:
- A centralized directory of AI API providers.
- Search and category filtering.
- Official links to provider websites and API-key pages.
- A session-only manager for the user's own keys, with masked display.
- A simple summary of the listed providers.

### Scope for improvement
1. Add more providers after verifying their official API documentation.
2. Add provider-specific API connectivity tests using documented endpoints.
3. Store secrets using environment variables or a secure secrets manager for deployment.
4. Add provider quota and pricing information with a last-verified date.
5. Export the non-secret provider directory to CSV.

**Security note:** Never publish API keys in a notebook, GitHub repository, screenshots, or shared output. Clear notebook outputs and restart the kernel when finished if you entered a secret.


