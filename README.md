# Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

## AIM

To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

## PROBLEM STATEMENT

Creating digital images manually requires time, creativity, and specialized design skills. The objective of this experiment is to develop an AI-powered image generation application that automatically generates images based on natural language descriptions.

The application utilizes the Stable Diffusion 1.5 model through a Hugging Face inference endpoint. Users can enter text prompts and customize image generation parameters such as negative prompts, inference steps, guidance scale, width, and height. The Gradio framework provides an interactive interface for generating and displaying images.

## DESIGN STEPS

### STEP 1: Load API Key and Required Libraries

- Import the required Python libraries, including Requests, PIL, Base64, JSON, and Gradio.
- Load the Hugging Face API key using the `dotenv` library.
- Retrieve the text-to-image endpoint URL from environment variables.
- Define a helper function named `get_completion()` to send POST requests to the Hugging Face endpoint.
- Pass the input prompt and optional generation parameters to the API.

### STEP 2: Implement Image Generation

- Define a function named `generate()` to accept the user's text prompt and generation settings.
- Configure parameters such as negative prompt, inference steps, guidance scale, image width, and image height.
- Send the prompt and parameters to the Stable Diffusion endpoint.
- Receive the generated image in Base64 format.
- Decode the Base64 response and convert it into a PIL image using the `base64_to_pil()` function.

### STEP 3: Develop the Advanced Gradio Interface

- Create an interactive application using `gr.Blocks()`.
- Add a textbox for entering the image generation prompt.
- Add a Submit button to initiate image generation.
- Create an advanced options section using `gr.Accordion()`.
- Add sliders for inference steps, guidance scale, image width, and image height.
- Add a negative prompt textbox.
- Display the generated image using the Gradio image component.
- Connect the Submit button to the image generation function using `btn.click()`.
- Launch the application using `demo.launch()`.

## PROGRAM

```python
# ============================================
# IMAGE GENERATION USING STABLE DIFFUSION
# AND GRADIO FRAMEWORK
# ============================================

# STEP 1: IMPORT REQUIRED LIBRARIES

import os
import io
import base64
import json
import requests
import gradio as gr

from PIL import Image
from dotenv import load_dotenv, find_dotenv

# Load environment variables
_ = load_dotenv(find_dotenv())

# Retrieve Hugging Face API key
hf_api_key = os.environ['HF_API_KEY']


# STEP 2: CREATE THE API HELPER FUNCTION

def get_completion(
    inputs,
    parameters=None,
    ENDPOINT_URL=os.environ['HF_API_TTI_BASE']
):

    headers = {
        "Authorization": f"Bearer {hf_api_key}",
        "Content-Type": "application/json"
    }

    data = {
        "inputs": inputs
    }

    if parameters is not None:
        data.update({"parameters": parameters})

    response = requests.request(
        "POST",
        ENDPOINT_URL,
        headers=headers,
        data=json.dumps(data)
    )

    if response.status_code != 200:
        raise Exception(
            f"API Error {response.status_code}: {response.text}"
        )

    return response.json()


# STEP 3: CONVERT BASE64 IMAGE INTO PIL IMAGE

def base64_to_pil(img_base64):

    base64_decoded = base64.b64decode(img_base64)

    byte_stream = io.BytesIO(base64_decoded)

    pil_image = Image.open(byte_stream)

    return pil_image


# STEP 4: DEFINE THE IMAGE GENERATION FUNCTION

def generate(prompt, negative_prompt, steps, guidance, width, height):

    params = {
        "negative_prompt": negative_prompt,
        "num_inference_steps": steps,
        "guidance_scale": guidance,
        "width": width,
        "height": height
    }

    output = get_completion(prompt, params)

    pil_image = base64_to_pil(output)

    return pil_image


# STEP 5: CREATE THE ADVANCED GRADIO INTERFACE

with gr.Blocks() as demo:

    gr.Markdown("# Image Generation with Stable Diffusion")

    with gr.Row():

        with gr.Column(scale=4):

            prompt = gr.Textbox(
                label="Your prompt"
            )

        with gr.Column(scale=1, min_width=50):

            btn = gr.Button("Submit")

    # Advanced options

    with gr.Accordion("Advanced options", open=False):

        negative_prompt = gr.Textbox(
            label="Negative prompt"
        )

        with gr.Row():

            with gr.Column():

                steps = gr.Slider(
                    label="Inference Steps",
                    minimum=1,
                    maximum=100,
                    value=25,
                    info="In how many steps will the denoiser denoise the image?"
                )

                guidance = gr.Slider(
                    label="Guidance Scale",
                    minimum=1,
                    maximum=20,
                    value=7,
                    info="Controls how much the text prompt influences the result"
                )

            with gr.Column():

                width = gr.Slider(
                    label="Width",
                    minimum=64,
                    maximum=512,
                    step=64,
                    value=512
                )

                height = gr.Slider(
                    label="Height",
                    minimum=64,
                    maximum=512,
                    step=64,
                    value=512
                )

    # Generated image output

    output = gr.Image(label="Result")

    # Connect button to generation function

    btn.click(
        fn=generate,
        inputs=[
            prompt,
            negative_prompt,
            steps,
            guidance,
            width,
            height
        ],
        outputs=[output]
    )


# STEP 6: LAUNCH THE APPLICATION

gr.close_all()

demo.launch(
    share=True,
    server_port=int(os.environ['PORT4'])
)
```

## OUTPUT

1. The required Python libraries were imported successfully.
2. The Hugging Face API key and Stable Diffusion endpoint were loaded successfully.
3. The API helper function was created to communicate with the text-to-image inference endpoint.
4. The Stable Diffusion model successfully generated an image from the sample prompt.

**Sample Input Prompt:**

`a dog in a park`

**Sample Output:**


<img width="323" height="314" alt="image" src="https://github.com/user-attachments/assets/61f2a35c-bf87-40f6-a833-860f4c865f27" />


An AI-generated image of a dog playing in a green park.

5. The Base64 image response was successfully converted into a PIL image and displayed in the notebook.
6. An advanced Gradio interface was created successfully with:
   - Text prompt input
   - Submit button
   - Negative prompt textbox
   - Inference Steps slider
   - Guidance Scale slider
   - Width slider
   - Height slider
   - Generated image output

7. The application allows users to customize image generation settings and generate images through an interactive interface.


<img width="544" height="298" alt="image" src="https://github.com/user-attachments/assets/313b173e-2f9f-4f20-b0b3-2a161b8b2623" />





















<img width="512" height="512" alt="image (3)" src="https://github.com/user-attachments/assets/767f10ec-1b26-41fd-9c48-dc6c56984811" />



## RESULT

Thus, a prototype AI-based image generation application was successfully developed using the Stable Diffusion model and Gradio framework. The application accepts natural language prompts, supports customizable image generation parameters, and displays AI-generated images through an interactive user interface.
