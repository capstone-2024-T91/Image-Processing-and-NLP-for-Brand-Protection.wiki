# Backend Wiki Page

## **Overview**
This page provides a detailed guide to the backend, including examples of Postman requests, explanations of phishing detection models, deployment steps with screenshots, and descriptions of key backend files.

---

## **1. Postman Request Examples**

### **Example: Phishing Email Detection with OpenAI Model**
```plaintext
POST http://g30.xyz/detect_phishing
```
**Headers:**
- `Content-Type: application/json`

**Request Body:**
```json
{
    "email_text": "Congratulations! You've won a lottery. Click the link to claim your prize.",
    "model_option": "openai"
}
```
**Response Example:**
```json
{
    "prediction": "Phishing Email",
    "status": "success"
}
```

### **Example: Legitimate Email Detection with Local Model**
```plaintext
POST http://g30.xyz/detect_phishing
```
**Headers:**
- `Content-Type: application/json`

**Request Body:**
```json
{
    "email_text": "Your account balance is updated. Thank you for banking with us.",
    "model_option": "local"
}
```
**Response Example:**
```json
{
    "prediction": "Legitimate Email",
    "status": "success"
}
```

---

## **2. Phishing Detection Models**

### **Available Model Options:**
- **`openai`**:
  Utilizes OpenAI's fine-tuned GPT-based models for phishing detection. Best for handling nuanced and complex email text with high accuracy.

- **`local`**:
  Uses a locally deployed fine-tuned DistilBERT model. Ideal for lightweight deployments without reliance on external APIs.

- **`roberta`**:
  Employs the RoBERTa transformer model, optimized for textual classification tasks. Provides a balance of speed and performance.

- **`ollama`**:
  Uses Ollama’s lightweight models for low-resource environments. Suitable for basic phishing detection tasks.

### **How to Choose a Model**
The `model_option` parameter in the API request allows you to specify the model. Choose based on:
- **Accuracy Needs**: Use `openai` or `roberta` for the best performance.
- **Cost Constraints**: Use `local` to avoid API costs.
- **Infrastructure**: Use `local` or `ollama` for self-contained deployments.

---

## **3. Deployment Details**

### **Deployment Steps**

1. **VPS Setup**
   - Provision a VPS on Hetzner.
   - Ensure Docker is installed on the server.

2. **Docker Image Deployment**
   - Push the Docker image to Docker Hub (from personal computer):
     ```bash
     docker push yourusername/phishing-email-detector
     ```
   - SSH into the VPS and pull the image:
     ```bash
     docker pull yourusername/phishing-email-detector
     ```

3. **Run the Docker Container**
   Run the container with environment variables:
   ```bash
   docker run -p 8080:5000 -e OPENAI_API_KEY="your_openai_key" -e HUGGINGFACE_ACCESS_TOKEN="your_huggingface_key" phishing-email-detector
   ```

4. **Nginx Configuration**
   - Set up Nginx to act as a reverse proxy.
   - Add SSL certificates with Certbot for HTTPS support.

### **Deployment Workflow Screenshots**
#### **Running the Container on VPS**

![](https://lh7-rt.googleusercontent.com/slidesz/AGV_vUcqs4NqlapeeWTveR1pr0eNhE_qsEaV0tRW_NHgIFoFwLz9s8uHdr7IdJlXyIYH0zbywVHQAaSRGTZ1FjhR35TEdMqHOua4lYGpLj-M-OfsAznSQV1p1JlUfM4Kkyw70ifF33u8=nw?key=7RwLG1LEDDRK1FNwj8ejyQwG)



---

## **4. Key Backend Files and Their Purpose**

### **`api.py`**
The main entry point for the backend API. It initializes the Flask application and preloads models during startup. Routes include:
- `/detect_phishing`: Handles phishing detection requests.

### **`models/` Directory**
Contains model-specific implementations:
- **`local_llm.py`**: Implements a locally fine-tuned DistilBERT model.
- **`openai_model.py`**: Integrates OpenAI's GPT models.
- **`roberta_model.py`**: Uses the RoBERTa transformer model for classification.

### **`utils/` Directory**
Contains utility functions for preprocessing and model operations:
- **`preprocess.py`**: Handles email text cleaning and tokenization.
- **`data_loader.py`**: Loads datasets for training and evaluation.

### **`Dockerfile`**
Defines the containerization setup for the backend. Includes:
- Base image selection (`python:3.10-slim`).
- Installation of dependencies and model files.

### **`.env` File**
Stores environment variables such as API keys and configuration settings. Example:
```plaintext
OPENAI_API_KEY=your_openai_api_key
HUGGINGFACE_ACCESS_TOKEN=your_huggingface_token
```

---

## **5. Next Steps**
- Add advanced analytics for phishing detection.
- Optimize deployment for Kubernetes.
- Expand documentation to include frontend integration.