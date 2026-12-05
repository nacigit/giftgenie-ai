# giftgenie-ai
# GiftGenie

GiftGenie: explore how AI can help people find thoughtful, practical gifts. It generates gift ideas based on a recipient's interests and can refine them with follow-up constraints such as a budget.



## Run locally

You need Node.js and npm installed.

1. Install the project dependencies:

   ```bash
   npm install
   ```

2. Create `.env.local` in the project root (or copy `.env.example`) and set:

   ```dotenv
   AI_URL=your_openai_compatible_api_base_url
   AI_MODEL=your_provider_model_id
   AI_KEY=your_provider_api_key
   ```

   Use values from your AI provider. Restart the Vite server after changing the
   file so the variables are picked up.

3. Start the development server:

   ```bash
   npm start
   ```

The API key is bundled into this browser-based demo, so do not use a production
key or deploy it publicly with a real key.