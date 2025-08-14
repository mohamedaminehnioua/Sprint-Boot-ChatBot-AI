# Chatbot AI

![Java](https://img.shields.io/badge/Java-17%2B-blue?logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?logo=springboot)
![Maven](https://img.shields.io/badge/Maven-Build-blue?logo=apachemaven)

> **A modern, extensible chatbot AI platform built with Spring Boot and Spring AI.**

---

## 🚀 Introduction

Chatbot AI is a robust, production-ready conversational agent that supports natural language interactions, image generation, multimodal input/output, and real-time streaming responses. Built on top of Spring Boot and Spring AI, it is designed for easy integration and rapid prototyping of AI-powered applications.

---

## ✨ Features

- **Conversational AI:** Natural language chatbot with context awareness.
- **Image Generation:** Create images from user prompts using AI models.
- **Multimodal Interactions:** Handle text, images, and more.
- **Streaming Responses:** Real-time, token-by-token streaming replies.
- **Modular Architecture:** Easily extend or customize controllers and models.

---

## 🛠️ Technologies

- Java 17+
- Spring Boot 3.x
- Spring AI
- Maven

---

## 📦 Project Structure

- `controllers/` — REST controllers for AI agent, image generation, multimodal, and streaming features
- `output/` — Model classes for chatbot output
- `resources/` — Application configuration

---

## ⚡ Getting Started

1. **Clone the repository:**
	```sh
	git clone <repository-url>
	```
2. **Build the project:**
	```sh
	./mvnw clean install
	```
3. **Run the application:**
	```sh
	./mvnw spring-boot:run
	```

The application will be available at `http://localhost:8080` by default.

---

## 📚 Usage Examples

### Chatbot Endpoint
Send a POST request to `/ai-agent/chat` with a JSON body:
```json
{
  "message": "Hello, chatbot!"
}
```

### Image Generation Endpoint
Send a POST request to `/image-generation` with a prompt:
```json
{
  "prompt": "A futuristic city skyline at sunset"
}
```

---

## 🧩 API Overview

- `POST /ai-agent/chat` — Chat with the AI agent
- `POST /image-generation` — Generate images from prompts
- `POST /multimodal` — Multimodal input/output
- `GET /streaming` — Stream chatbot responses

