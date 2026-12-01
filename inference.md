# Inference

Inference means running a trained AI model to get an output from it. It's the "using" phase of a model, as opposed to the "training" phase.

**Training vs. inference**
- **Training** is when a model learns from huge amounts of data. It's done once (or occasionally), costs enormous compute, and produces the model's weights.
- **Inference** is when you send a prompt to the already-trained model and it generates a response. This happens every time you chat with a model, ask it to write code, and so on.

OpenCode is a coding tool, and its console appears to offer a service where you can use AI models without hosting them yourself. "High-quality inference for frontier and open-weight models" means they run models for you and return the results, with an emphasis on quality (accurate, reliable outputs, not heavily degraded to save cost).

- **Frontier models** are the most capable models, typically from major labs (e.g., Claude, GPT, Gemini).
- **Open-weight models** are models whose trained weights are publicly downloadable (e.g., Llama, Qwen, DeepSeek), so anyone can host them.

Inference providers can vary in quality. Some use aggressive quantization (reducing numerical precision to run cheaper and faster) or other shortcuts that can subtly hurt output quality, especially for open-weight models served by third parties. Advertising "high-quality inference" signals that they aim to serve models faithfully, without those quality trade-offs.

## OpenCode Console

Anthropic and OpenAI don't give their frontier model weights to other companies or customers. You can't download Claude or GPT and run it on your own hardware. The models run on infrastructure the labs control or have contractually authorized.

**Cloud partners host them.** Claude is available through Amazon Bedrock and Google Vertex AI, and OpenAI's models through Microsoft Azure. Those companies run the models in their own data centers under agreements with the labs. Customers still never get the weights, but it isn't only the labs' own servers.

**Some "frontier lab" models are open-weight.** OpenAI has released open-weight models (the gpt-oss family), which anyone can download and host. The flagship models are not among them.

**How OpenCode Console can offer them?.** The page doesn't spell out its sourcing, so part of this is inference on my part. It lists Claude, GPT and Gemini models alongside open-weight ones, and says you can "connect your existing providers or a custom gateway," that "OpenCode's inference is optional," and that Console supports more than 30 providers.

That fits a gateway or reseller model:
- **Frontier models:** OpenCode most likely doesn't run these itself. It would send your request to the official API (Anthropic, OpenAI, Google) or to a cloud partner like Bedrock or Vertex, then pass the response back. You'd get one interface, one bill and team spending controls instead of separate accounts with each lab. Per-token prices usually track the labs' own list prices.
- **Open-weight models:** OpenCode likely does host these, or uses specialized inference providers. This is where the page's claims of being "the world's largest provider of open source models" and "the cheapest inference on the planet" make sense, since anyone can run those weights.

So "inference" on the page covers two different things. For open-weight models it may mean OpenCode actually running the model. For frontier models it more likely means brokering access to someone else's servers.

If you want to know exactly how a particular model is served, the Console docs or the Terms and Privacy pages are the places to check, especially if data handling matters to you. Those documents should say which upstream providers see your prompts.