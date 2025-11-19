# Setting up your development environment
## Preparing the environment
Start setting up the environment by creating a Python virtual environment and installing the required libraries. Use the following commands in the terminal:

pip3 install virtualenv 
virtualenv my_env # create a virtual environment my_env
source my_env/bin/activate # activate my_env

Install the required libraries in the environment (NOTE: This will take several minutes. Please be patient. You can go grab a quick coffee and come back!).

# installing required libraries in my_env
pip install transformers==4.35.2 \
torch==2.1.1 \
gradio==5.9.0 \
langchain==0.3.12 \
langchain-community==0.3.12 \
langchain_ibm==0.3.5 \
ibm-watsonx-ai==1.1.16 \
pydantic==2.10.3

Install ffmpeg so that you can work with audio files in Python. Run this command first to update the package lists for the Advanced Package Tool.

sudo apt update

Then, install ffmpeg.

sudo apt install ffmpeg -y

## Congratulations on Completing This Project!
You've successfully built a solid foundation for leveraging powerful LLMs for speech-to-text and text-processing tasks. Let's recap what you accomplished:

### Text generation with LLMs:
You developed a Python script to generate text using an advanced model from IBM watsonx .ai. You also explored key parameters that influence the model's output and learned how to switch between different LLMs.

### Speech-to-text conversion:
You leveraged OpenAI's Whisper model to accurately convert audio recordings, such as lectures or meetings, into text—showcasing the power of modern transcription tools.

### Content summarization:
By integrating IBM watsonx.ai, you summarized transcribed content effectively, extracting key points and actionable tasks, making the information concise and easy to follow.

### User interface development:
You designed an intuitive, user-friendly interface using Gradio, ensuring the application is accessible and easy to use for users—students, professionals, or educators.

Well done on completing this hands-on project! You've gained valuable experience in integrating cutting-edge AI tools into practical applications. Happy Learning! 
