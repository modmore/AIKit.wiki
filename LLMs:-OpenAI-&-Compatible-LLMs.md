OpenAI is the main and original integration through the Chat Completions API.

Required configuration for OpenAI:

- `aikit.model`: `modmore\AIKit\LLM\Models\OpenAI`
- `aikit.openai_endpoint`: `https://api.openai.com/v1/`
- `aikit.openai_api_key`: your API Key from the [OpenAI Platform](https://platform.openai.com/)
- `aikit.openai_model`: a valid model [from here](https://platform.openai.com/docs/models) - e.g. [gpt-4o-mini](https://platform.openai.com/docs/models#gpt-4o-mini)

## OpenRouter.ai

OpenRouter.ai offers a variety of models following the OpenAI standard. For example, we've had successful tests using the [Claude 3.7 Sonnet model](https://openrouter.ai/anthropic/claude-3.7-sonnet). 

Because OpenRouter supports a wide range of models, it's useful to experiment with. 

Note that Claude 3.5 does not support function calls, limiting its capabilities in AI Kit. However, when combined with Vector Storage, it will still be knowledgeable. 

Required configuration for OpenRouter:

- `aikit.model`: `modmore\AIKit\LLM\Models\OpenAI`
- `aikit.openai_endpoint`: `https://openrouter.ai/api/v1/`
- `aikit.openai_api_key`: your API Key from the OpenRouter dashboard. 
- `aikit.openai_model`: a valid model [from here](https://openrouter.ai/models) - e.g. anthropic/claude-3.7-sonnet

## Scaleway

Successful tests using Mistral via [Scaleway](https://www.scaleway.com/en/generative-apis/)

