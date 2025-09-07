To use NarratrixAI for your roleplaying and chatting sessions, you need at least one configured model. NarratrixAI works with most API services, whether you're running them locally or in the cloud.

<p align="center">
  <img width="640" alt="image" src="https://github.com/user-attachments/assets/7755ff80-f4fb-46a9-bfcb-f3b39156ee47" />
</p>

> Note  
> You must configure at least one model before starting a chat in NarratrixAI.  
> Image, Audio and Database Models are placeholder <u>and not yet available</u>.

## 1) Supported Engines

Pick the engine that matches how and where you run your model.

- **AWS Bedrock**
  - Works with Bedrock-hosted models (e.g., Anthropic Claude, Nova).
  - Requires: model access in AWS + Access Key ID and Secret.
- **Anthropic Claude**
  - Direct API with an Anthropic API key.
- **OpenAI**
  - Direct API with an OpenAI API key.
- **Google Gemini**
  - API key connection. Currently in testing.
- **OpenAI API Compatible**
  - For local or third-party services that expose an OpenAI-style API (RunPod, koboldcpp, llama.cpp, Ollama, vLLM, etc.).
  - Typical local endpoint: `http://127.0.0.1:8080`
  - Check the tool’s docs for Base URL and API key if required.
- **OpenRouter**:
  - It works same as OpenAI Compatible, but discrimated here for better guidance
  - Requires API Key from OpenRouter

> Tip
> When in doubt, try the “OpenAI API Compatible” option for local setups. Most community tools mimic the OpenAI API.

---

## **2) Create a Model**

1. Open Models and click **Add Model**.
2. Select an engine (e.g., OpenAI, Anthropic, Bedrock, OpenAI Compatible).
3. Fill in required fields:
   - API Key or AWS credentials
   - Base URL (only for OpenAI-compatible services)
   - Default model name (e.g., `gpt-4o-mini`, `claude-3-5-sonnet`, `gemini-1.5-pro`, `llama-3.1-8b-instruct`)
4. Click **Verify Connection**.

<p align="center">
<img width="260" alt="image" src="https://github.com/user-attachments/assets/d14ece18-a87f-4fbe-a710-d4b8bf03ca18" />
</p>

---

## **3) Verify Connection**
After entering your configuration details, click "Verify Connection" to test the integration. NarratrixAI sends a test request for 3 tokens to confirm everything works correctly.

> If you see an error message, it comes directly from the API endpoint, not from NarratrixAI. For example, an "invalid API key" error means the API service rejected your credentials. Check the service's documentation or support forums to resolve these issues.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/f8e61580-9fc5-4d78-8b42-93302eaab33a" />

Common issues:
- Invalid or missing API key
- Wrong Base URL (OpenAI-compatible services)
- Model ID doesn’t exist or you don’t have access
- Network/firewall blocks
- AWS: missing Bedrock permissions or region mismatch

Fix the values and click **Verify Connection** again.

When the verify button turns green, your integration works and you can use this model. Select it when creating new chats through your Chat Template.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/4443fdff-33c5-4112-9efa-fb5b1e73ad94" />


> Tip  
> After a successful verify, start a new chat and choose this model in your Chat Template.

---

## **4) Advanced Configuration**

Click the model card to open advanced options, including inference formatting.

<p align="center">
<img width="640" alt="image" src="https://github.com/user-attachments/assets/816e2a00-3da3-4009-a85d-aae38f181d18" />
</p>

### **Chat Completion vs Text Completion**

New users should stick with Chat Completion mode. It's the default option and the only mode available for API services like OpenAI and Anthropic.

Chat Completion delegates prompt formatting to the LLM provider, which handles the correct syntax for user and assistant message alternation based on how the model was trained. Local engines like llamacpp automatically infer this from the model's tokenization configuration.

Text Completion gives power users complete control over prompt syntax through Inference Templates. You can import templates from other platforms like SillyTavern. This feature deserves its own detailed tutorial.

> Note  
> If you’re new to LLMs or just want reliable results quickly, stick with Chat Completion.

---

## 5) Max Concurrency

Max Concurrency controls how many parallel API calls the system can make. Some services limit request rates - AWS Bedrock Opus allows only two requests per minute, for example. Local users might set this to 1 due to hardware limitations.

> Note  
> Concurrency mainly helps when running multiple chats at once or when using Agents (Agents support is planned).

---

## 6) Inference Templates (Text Completion)

When using Text Completion, configure:
- System/User/Assistant blocks
- Turn separators and stop sequences
- BOS/EOS tokens and special markers (depends on the model)

Recommended steps:
1. Start from a known-good template for your model family (e.g., Llama 3 Instruct).
2. Test short prompts and validate stop conditions.
3. Save template variations for specific use cases (creative RP vs. concise utility).