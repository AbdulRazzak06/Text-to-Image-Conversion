🖼️ Text to Image Conversion using Stable Diffusion

This project generates images from text prompts using deep learning models. It uses Stable Diffusion to convert natural language descriptions into realistic images.

🚀 Features
Convert text prompts into high-quality images
Uses pre-trained Stable Diffusion model
GPU acceleration support (CUDA)
Simple and interactive prompt input
Image visualization using Matplotlib

🛠️ Technologies Used
Python
PyTorch
Diffusers
Transformers
Matplotlib

⚙️ Installation
pip install torch diffusers matplotlib transformers accelerate

▶️ How It Works
Load the Stable Diffusion model
Enter a text prompt (e.g., “a sunset over mountains”)
The model processes the text
Generates a corresponding image
Displays the output

💻 Usage
prompt = input("Enter your prompt: ")
image = pipe(prompt).images[0]
plt.imshow(image)
plt.axis("off")

📌 Example
Input:
virat kohli walking on road in hyderabad
Output:
AI-generated image based on the prompt

👨‍💻 Author
Abdul Razzak

✅ Result
The project successfully generates images from text prompts using AI, demonstrating the power of generative models in computer vision and creativity.
