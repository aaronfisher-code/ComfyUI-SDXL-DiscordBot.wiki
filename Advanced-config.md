# Advanced config with `config.properties`

The `config.properties` file is a configuration file that allows users to customize the behavior and settings of the SDXL-DiscordBot. This wiki provides a detailed breakdown of each section in the file.

## Sections:

### 1. [LOCAL_TEXT2IMG]

This section is for configurations related to text-to-image generation when running the bot locally using ComfyUI.

- **CONFIG**: Path to the JSON configuration file for text-to-image generation.
- **PROMPT_NODES**: Comma-separated list of node IDs for positive text prompts.
- **NEG_PROMPT_NODES**: Comma-separated list of node IDs for negative text prompts.
- **RAND_SEED_NODES**: Comma-separated list of node IDs where random seeds will be injected.

### 2. [LOCAL_IMG2IMG]

This section is for configurations related to image-to-image transformations when running the bot locally using ComfyUI.

- **CONFIG**: Path to the JSON configuration file for image-to-image transformations.
- **PROMPT_NODES**: Node ID for the primary image input.
- **NEG_PROMPT_NODES**: Node ID for the negative image input.
- **RAND_SEED_NODES**: Node ID where a random seed will be injected for variations.
- **FILE_INPUT_NODES**: Node ID for file-based image inputs.

### 3. [LOCAL_UPSCALE]

This section is for configurations related to image upscaling when running the bot locally using ComfyUI.

- **CONFIG**: Path to the JSON configuration file for image upscaling.
- **FILE_INPUT_NODES**: Node ID for file-based image inputs.

### 4. [API_TEXT2IMG]

This section is for configurations related to text-to-image generation when using the Stability AI API.

- **ENGINE**: The specific engine version to use for the text-to-image generation.
- **CFG**: Configuration scale for the model.
- **WIDTH**: Desired width of the generated image.
- **HEIGHT**: Desired height of the generated image.
- **SAMPLES**: Number of sample images to generate.
- **SAMPLER**: The sampling method to use.
- **STEPS**: Number of steps for the generation process.

### 5. [API_IMG2IMG]

This section is for configurations related to image-to-image transformations when using the Stability AI API.

- **ENGINE**: The specific engine version to use for the image-to-image transformation.
- **INIT_IMAGE_MODE**: The mode to initialize the image.
- **IMAGE_STRENGTH**: Strength of the initial image.
- **CFG**: Configuration scale for the model.
- **SAMPLES**: Number of sample images to generate.
- **SAMPLER**: The sampling method to use.
- **STEPS**: Number of steps for the transformation process.

### 6. [API_UPSCALE]

This section is for configurations related to image upscaling when using the Stability AI API.

- **ENGINE**: The specific engine version to use for the image upscaling.
- **WIDTH**: Desired width of the upscaled image.
- **SEED**: Seed value for the upscaling process.
- **STEPS**: Number of steps for the upscaling process.
- **CFG**: Configuration scale for the model.

---

Users can modify the values in this file to tailor the bot's behavior to their specific needs. Always ensure to save the file after making any changes and restart the bot to apply the new configurations.