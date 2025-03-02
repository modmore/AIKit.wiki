Mistral is largely compatible with OpenAI but requires minor adjustments. 

Required configuration for Mistral:

- `aikit.model`: `modmore\AIKit\LLM\Models\OpenAILegacy`
- `aikit.openai_endpoint`: `https://api.mistral.ai/v1/`
- `aikit.openai_api_key`: your API Key from the [Mistral's La Plateforme](https://console.mistral.ai/home)
- `aikit.openai_model`: a valid model [from here](https://docs.mistral.ai/getting-started/models/models_overview/) - e.g. `mistral-small-latest`
