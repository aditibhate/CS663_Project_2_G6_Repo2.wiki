# Section 4 - Comments 

During development, we explored multiple approaches for integrating generative AI into the TrashTalk application. Initially, we attempted to incorporate Gemini fine-tuning directly within the app to generate more personalized recycling suggestions. However, this approach caused repeated crashes due to memory constraints and instability when attempting to load or invoke the fine-tuned model on-device. After testing and evaluating these issues, we switched to a more stable and efficient method using Gemini prompting through the official API.

With prompting, the app sends detected waste labels and the encoded image to Gemini, which returns creative recycling ideas in real time. This approach allowed the app to run smoothly across devices without resource issues. The final build of the app functions end-to-end once a valid Gemini API key is placed in GEMINI_API_KEY.

Overall, the object detection pipeline, ONNX model inference, and Gemini prompting system work reliably together. Future improvements could include optimizing the ONNX model for faster inference, adding offline caching for Gemini responses, and revisiting fine-tuning once a stable on-device implementation becomes feasible.

# Section 5 - Youtube Presentation

Link for Presentation: [https://youtu.be/84LVER6963w?si=dfIhsP6bqZN4GOxB](https://youtu.be/84LVER6963w?si=dfIhsP6bqZN4GOxB)