# ChatAppAI

A **local AI chat application** built with **.NET** and **Ollama**. It allows you to chat with an AI model running directly on your own device without requiring an external AI API.

The project uses **OllamaSharp** to communicate with the locally running Ollama model.

## Features

* 🤖 Run an AI model locally on your device
* 💬 Chat with a local AI model using .NET
* 🔒 No external AI API is required for model inference
* ⚡ Uses Ollama for running the local model
* 🧩 Uses `OllamaSharp` to integrate Ollama with .NET
* 🛠️ Easy to switch between locally available Ollama models

## Prerequisites

Before running the application, make sure you have:

* Windows, Linux, or macOS
* [.NET SDK](https://dotnet.microsoft.com/download)
* [Ollama](https://ollama.com/)
* A local Ollama model such as `phi3:mini`

---

## 1. Install Ollama

Download and install Ollama from:

[https://ollama.com/](https://ollama.com/)

After installation, open **Command Prompt** or **PowerShell** and verify that Ollama is available:

```bash
ollama
```

If Ollama is installed correctly, you should see a list of available commands.

---

## 2. Start Ollama

Start the Ollama server:

```bash
ollama serve
```

Ollama will start its local server.

By default, Ollama runs on:

```text
http://localhost:11434
```

---

## 3. Download the AI Model

For this project, we use Microsoft's `phi3:mini` model.

Pull the model from the Ollama registry:

```bash
ollama pull phi3:mini
```

Wait for the model to finish downloading.

You can check the models installed on your machine with:

```bash
ollama list
```

---

## 4. Run the AI Model

Start the model using:

```bash
ollama run phi3:mini
```

Ollama will start the `phi3:mini` model and provide a prompt where you can interact with the AI.

For example:

```text
>>> Hello
Hello! How can I help you today?
```

You can exit the model using:

```text
/bye
```

---

# Create the .NET Application

You can create a new .NET console application using the .NET CLI.

## 1. Create the Console Application

Open a terminal and navigate to the directory where you want to create the project.

Run:

```bash
dotnet new console -o LocalAI
```

This creates a new console application named `LocalAI`.

---

## 2. Navigate to the Project

```bash
cd LocalAI
```

---

## 3. Install OllamaSharp

Install the `OllamaSharp` NuGet package:

```bash
dotnet add package OllamaSharp
```

`OllamaSharp` provides a .NET client for communicating with Ollama.

---

## 4. Open the Project

If you are using Visual Studio Code:

```bash
code .
```

You can also open the project using Visual Studio or another IDE.

---

# Ollama Configuration

Ollama uses port **11434** by default.

Therefore, the local AI model endpoint is:

```text
http://localhost:11434
```

Your .NET application can use this endpoint to communicate with Ollama.

The general architecture is:

```text
┌──────────────────────┐
│     ChatAppAI        │
│      .NET App        │
└──────────┬───────────┘
           │
           │ OllamaSharp
           ▼
┌──────────────────────┐
│   Ollama Server      │
│ localhost:11434      │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│     phi3:mini        │
│     Local AI Model   │
└──────────────────────┘
```

---

# Available Ollama Models

Ollama supports many models for different use cases, including:

* General-purpose chat
* Code generation
* Image analysis
* Embeddings
* Reasoning
* Text generation

For this project, we use:

```text
phi3:mini
```

You can explore other models on the Ollama website and replace `phi3:mini` with another supported model.

---

# Useful Ollama Commands

### Check Ollama installation

```bash
ollama
```

### Start Ollama server

```bash
ollama serve
```

### Download a model

```bash
ollama pull phi3:mini
```

### Run a model

```bash
ollama run phi3:mini
```

### List installed models

```bash
ollama list
```

### Remove a model

```bash
ollama rm phi3:mini
```

---

# Project Structure

A basic .NET console application will look similar to:

```text
ChatAppAI/
│
├── Program.cs
├── ChatAppAI.csproj
├── ChatAppAI.sln
└── README.md
```

---

# Running the Application

Make sure Ollama is running first:

```bash
ollama serve
```

Make sure the required model is installed:

```bash
ollama list
```

If `phi3:mini` is not available:

```bash
ollama pull phi3:mini
```

Then run the .NET application:

```bash
dotnet run
```

Your application can then communicate with the locally running Ollama model.

---

# Technologies Used

| Technology  | Purpose                      |
| ----------- | ---------------------------- |
| .NET        | Console application          |
| C#          | Application development      |
| Ollama      | Local AI model runtime       |
| OllamaSharp | .NET integration with Ollama |
| phi3:mini   | Local generative AI model    |

---

# Why Local AI?

Running an AI model locally provides several benefits:

* **Privacy** – prompts and responses can remain on your device.
* **No API key required** – you don't need an OpenAI/Azure OpenAI API key for the local model.
* **Offline capability** – after downloading the model, it can generally be used without sending requests to a cloud AI service.
* **Experimentation** – useful for learning and experimenting with local LLMs.

> **Note:** Local AI performance depends on your device's CPU, GPU, RAM, and the size of the model you choose.

---

# License

This project is for **learning and experimentation with local AI, .NET, and Ollama**.
