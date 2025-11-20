# LiteLLM

## 🚀 Getting Started (Conda Environment)

Follow these steps to set up your environment using Conda and run the demos.

### Prerequisites

- [Anaconda](https://www.anaconda.com/download) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed.
- Python 3.8+
- Access to a terminal or Anaconda Prompt.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/omer-satik/LiteLLM
    cd LiteLLM
    ```

2.  **Create and activate a new Conda environment:**
    This command creates an environment named `litellm-demo` with Python 3.10.
    ```bash
    conda create --name litellm-demo python=3.10 -y
    conda activate litellm-demo
    ```

3.  **Install the required libraries:**
    This single command installs everything needed for the demos, including the specific libraries for the providers defined in `config.yaml`.
    ```bash
    pip install "litellm[proxy]" pyyaml openai jupyter google-generativeai
    ```
    *Why `google-generativeai`?* LiteLLM uses the official provider-specific libraries under the hood. To communicate with Google's Gemini models, LiteLLM requires Google's own SDK to be installed in the environment.

## 🔬 How to Run the Demos

The `demo.ipynb` notebook contains all the code for both demonstrations. You can run the cells sequentially to see the results.

### Part 1: LiteLLM Python SDK Demo

This part of the notebook demonstrates how to use LiteLLM as a direct Python library, loading its configuration from the `config.yaml` file.

1.  **Open the Jupyter Notebook:**
    ```bash
    jupyter notebook demo.ipynb
    ```
2.  **Update `config.yaml`:** Ensure the API keys in `config.yaml` are correct for the models you wish to test.
3.  **Run the Cells:** Execute the cells under the "LiteLLM Python SDK" section. You will see:
    - Models being loaded from the config file.
    - Successful calls to multiple providers.
    - A successful fallback from a non-existent model to a working one.
    - The calculated cost for the first successful API call.

### Part 2: LiteLLM Proxy Server Demo

This part demonstrates the client-server architecture, where a simple client communicates with the powerful LiteLLM Proxy.

1.  **Start the LiteLLM Proxy Server:**
    Open a **new terminal window** (and activate the `litellm-demo` conda environment in it), navigate to the project directory, and run the following command. This will start the server using the definitions in your `config.yaml`.
    ```bash
    litellm --config config.yaml
    ```
    Keep this terminal window open. The server is now running at `http://localhost:4000`.

2.  **Run the Proxy Client Code:**
    Go back to your `demo.ipynb` notebook and execute the cells under the "LiteLLM Proxy" section.

3.  **Observe the Results:**
    - In the **Jupyter Notebook**, you will see the client successfully calling different models through a single `localhost:4000` endpoint, without knowing any API keys.
    - In the **Proxy Server terminal**, you will see real-time logs of incoming requests being processed and routed to the correct LLM provider.

4.  **(Optional) Explore the UI:**
    Open a web browser and navigate to `http://localhost:4000`. You will find an interactive API documentation and testing UI (Swagger UI) where you can explore and test your proxy's models without writing any code.

## ⚙️ Configuration

All model configurations are managed in the `config.yaml` file. This is the single source of truth for your LLM fleet.

-   **`model_name`**: This is the alias (e.g., `"gemini-proxy"`) that your client applications will use to call a model through the proxy.
-   **`litellm_params`**: This section contains the actual parameters LiteLLM will use.
    -   **`model`**: The official LiteLLM model string (e.g., `"gemini/gemini-2.5-flash-lite"`). This must include the provider prefix.
    -   **`api_key`**: The secret API key for the provider.
    -   **`api_base`**: (Optional) The specific API endpoint, required for providers like OpenRouter.

## ⚠️ Troubleshooting

-   **Proxy Client Error:** If the proxy client code in the notebook fails, ensure that the LiteLLM Proxy server is still running in its terminal window.
-   **Model `Not Found` Errors:** Some models, especially on the Hugging Face Inference API, may not always be available. If you encounter a `Not Found` error, try replacing the model in `config.yaml` with a more common one.
-   **Authentication Errors:** Double-check that the API keys in `config.yaml` are correct and have not expired.
-   **YAML Loading Error:** The notebook expects the root key in the yaml file to be `model_list`. Ensure your `config.yaml` matches the structure provided.
-   **Proxy Model Not Found Error:** Ensure the `model_name` aliases in `config.yaml` **exactly match** the model names used in the client code in `demo.ipynb`. For example, if your config has `model_name: "gemini-proxy"`, your client must call `"gemini-proxy"`, not `"gemini-2.5-flash-lite"`.
