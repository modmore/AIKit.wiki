Deepseek is largely compatible with OpenAI but requires minor adjustments.

Required configuration for Deepseek:

- `aikit.model`: `modmore\AIKit\LLM\Models\OpenAILegacy`
- `aikit.openai_endpoint`: `https://api.deepseek.com/v1/`
- `aikit.openai_api_key`: your API Key from the [Deepseek Platform](https://platform.deepseek.com/)
- `aikit.openai_model`: a valid model [from here](https://api-docs.deepseek.com/quick_start/pricing/) - e.g. `deepseek-chat`

It's also possible to use Deepseek models through other providers, like OpenRouter.ai or Scaleway. 