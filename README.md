# Unity + LMStudio One-shot Prompting Demo

A minimal Unity 6.0 "stub" project that shows how to call a locally-running LLM (via LM Studio) to create output using one-shot prompting. Use this as a base for your own Unity + LLM experiments!

## Prerequisites

1. **Unity 6.0**  (download at https://unity.com/download)
2. **LM Studio** (download & install from [https://lmstudio.ai](https://lmstudio.ai))  
3. A downloaded model in LM Studio (e.g. gemma-3-4b)
   - Open LM Studio’s **Discover** tab, find your model (e.g. Gemma 3 4B), click **Download**
   - In the **Developer** tab, select the model and click **Start Server**  
   - Note the generated URL (default: `http://127.0.0.1:1234/v1/completions`)

## How to run

1. Download source, e.g. with `git clone https://github.com/YenR/llm-demo-unity.git`
2. Start LLM Server (see above)
3. Start Unity and open the downloaded project
4. If needed, download or update the Newtonsoft Json and TMPro packages
5. Open the script `LLMScript.cs` and adjust `model` and `baseUrl` (or edit them within the Unity inspector)
6. Run the Unity game and press the button

## Screenshot

![Screenshot of the Unity LLM prototype](Screenshot-unity-llm.png)