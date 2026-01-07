# LLM API Cookbook - Comprehensive Python Guide

A complete, hands-on guide to using popular Large Language Model (LLM) APIs with their Python SDKs. This cookbook provides practical, ready-to-run examples for integrating AI capabilities into your applications.

## 📚 What's Included

This cookbook covers **6 major LLM providers** with comprehensive examples:

### 1. **OpenAI SDK**
- ✅ Basic chat completions (GPT-4, GPT-3.5)
- ✅ Streaming responses
- ✅ Function calling / Tool use
- ✅ Vision capabilities (GPT-4 Vision)
- ✅ JSON mode (structured outputs)
- ✅ Multi-turn conversations

### 2. **OpenAI Responses API**
- ✅ Response metadata and token tracking
- ✅ Multiple completions
- ✅ Logprobs and token probabilities
- ✅ Advanced response handling

### 3. **Anthropic SDK** (Claude)
- ✅ Basic message API
- ✅ System prompts
- ✅ Streaming responses
- ✅ Tool use (function calling)
- ✅ Vision (image analysis)
- ✅ Multi-turn conversations with context

### 4. **Google GenAI SDK** (Gemini)
- ✅ Text generation
- ✅ Streaming
- ✅ Chat conversations
- ✅ Vision (Gemini Pro Vision)
- ✅ Function calling
- ✅ Safety settings and content filtering

### 5. **Google Interactions API**
- ✅ Token counting
- ✅ Model listing and capabilities
- ✅ Advanced generation configs
- ✅ Embeddings generation
- ✅ Parameter tuning (temperature, top-p, top-k)

### 6. **LiteLLM** (Unified Interface)
- ✅ Single API for 100+ LLM providers
- ✅ Provider-agnostic code
- ✅ Streaming across all providers
- ✅ Unified function calling
- ✅ Cost tracking and monitoring
- ✅ Fallback and retry logic
- ✅ Batch processing
- ✅ Model comparison tools

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd models_notebooks

# Install dependencies
pip install -r requirements.txt

# Or install individually
pip install openai anthropic google-generativeai litellm python-dotenv
```

### Setup API Keys

Create a `.env` file in the project root:

```bash
OPENAI_API_KEY=your_openai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here
GOOGLE_API_KEY=your_google_key_here
```

### Running the Notebook

```bash
# Start Jupyter
jupyter notebook

# Open llm_api_cookbook.ipynb
```

Or use Google Colab:
1. Upload `llm_api_cookbook.ipynb` to Google Colab
2. Set your API keys in Colab secrets or environment variables
3. Run the cells

## 📖 Usage Examples

### OpenAI - Basic Chat

```python
from openai import OpenAI

client = OpenAI(api_key="your-key")
response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "user", "content": "Explain quantum computing"}
    ]
)
print(response.choices[0].message.content)
```

### Anthropic - Streaming

```python
from anthropic import Anthropic

client = Anthropic(api_key="your-key")
with client.messages.stream(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a poem"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="")
```

### LiteLLM - Unified Interface

```python
from litellm import completion

# Works with any provider!
response = completion(
    model="gpt-4",  # or "claude-3-5-sonnet-20241022" or "gemini-pro"
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

## 🎯 Key Features

### For Beginners
- Step-by-step examples with explanations
- Clear code comments
- Common use cases covered
- Error handling examples

### For Advanced Users
- Function calling / Tool use patterns
- Streaming implementations
- Vision and multimodal examples
- Cost optimization strategies
- Batch processing
- Fallback mechanisms

### For Production
- Environment variable management
- Token tracking and cost monitoring
- Rate limiting examples
- Error handling and retries
- Provider comparison tools

## 📊 Model Comparison

The cookbook includes examples for comparing models across providers:

| Feature | OpenAI | Anthropic | Google |
|---------|--------|-----------|--------|
| Chat | ✅ | ✅ | ✅ |
| Streaming | ✅ | ✅ | ✅ |
| Function Calling | ✅ | ✅ | ✅ |
| Vision | ✅ | ✅ | ✅ |
| JSON Mode | ✅ | ⚠️ | ⚠️ |
| Context Length | 128K | 200K | 1M+ |

## 🔧 Advanced Topics

### Function Calling
Learn how to:
- Define function schemas
- Handle function calls
- Return results to the model
- Chain multiple function calls

### Streaming
Implement real-time responses for better UX:
- Token-by-token generation
- Handling stream errors
- Displaying progress

### Vision & Multimodal
Work with images and text:
- Image analysis
- Visual question answering
- Document understanding

### Cost Optimization
- Token counting
- Model selection strategies
- Caching patterns
- Batch processing

## 🛠️ Troubleshooting

### Common Issues

**API Key Errors**
```python
# Make sure your .env file is loaded
from dotenv import load_dotenv
load_dotenv()
```

**Rate Limits**
```python
# Use LiteLLM's retry logic
from litellm import completion
response = completion(
    model="gpt-4",
    messages=messages,
    num_retries=3
)
```

**Token Limits**
```python
# Count tokens before sending
from litellm import token_counter
tokens = token_counter(model="gpt-4", messages=messages)
print(f"This request uses {tokens} tokens")
```

## 📚 Resources

### Official Documentation
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Anthropic API Docs](https://docs.anthropic.com)
- [Google AI Studio](https://ai.google.dev)
- [LiteLLM Docs](https://docs.litellm.ai)

### Model Information
- **GPT-4**: Best for complex reasoning, coding, creative tasks
- **GPT-3.5-Turbo**: Fast and cost-effective for simpler tasks
- **Claude 3.5 Sonnet**: Excellent for analysis, long context, safety
- **Gemini Pro**: Strong multimodal capabilities, large context

### Pricing (as of 2024)
Check official pricing pages for current rates:
- OpenAI: per 1K tokens
- Anthropic: per 1M tokens
- Google: per 1K characters

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Add your examples
4. Submit a pull request

## 📝 Best Practices

1. **Always use environment variables** for API keys
2. **Implement error handling** for production code
3. **Monitor token usage** to control costs
4. **Use streaming** for long responses
5. **Leverage LiteLLM** for provider flexibility
6. **Test with multiple providers** for redundancy
7. **Set appropriate timeouts** for API calls
8. **Cache responses** when appropriate

## 🔐 Security

- Never commit API keys to version control
- Use environment variables or secret management services
- Rotate API keys regularly
- Monitor API usage for unusual patterns
- Implement rate limiting in your applications

## 📄 License

This cookbook is provided as-is for educational purposes. Please refer to each provider's terms of service for API usage guidelines.

## 🆘 Support

If you encounter issues:
1. Check the troubleshooting section
2. Review the official documentation
3. Open an issue in this repository
4. Check provider status pages

## 🎓 Learning Path

**Beginners**: Start with sections 1, 3, and 4
1. OpenAI SDK basics
2. Anthropic SDK basics
3. Google GenAI basics

**Intermediate**: Move to advanced features
1. Function calling
2. Streaming
3. Vision capabilities

**Advanced**: Explore optimization
1. LiteLLM unified interface
2. Cost tracking
3. Fallback strategies
4. Batch processing

## 🌟 Next Steps

After completing this cookbook, consider:
- Building a RAG (Retrieval Augmented Generation) system
- Implementing multi-agent systems
- Creating production APIs with FastAPI
- Exploring fine-tuning options
- Integrating with LangChain or LlamaIndex
- Building chatbots and AI assistants

---

**Happy Coding! 🚀**

For questions or feedback, please open an issue or contribute to the project.
