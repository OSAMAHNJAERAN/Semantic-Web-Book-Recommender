# 📚 Semantic Book Recommender

### 📘 Course Project: TSW6223-SEMANTIC WEB TECHNOLOGY

[![Tech: Web](https://img.shields.io/badge/Stack-Web_Technologies-E34F26?style=for-the-badge&logo=html5)]()
[![Course: Semester 4](https://img.shields.io/badge/Course-Semester_4-blueviolet?style=for-the-badge)]()

## 🌐 Project Overview
The **Semantic Book Recommender** leverages the power of Semantic Web Technologies to move beyond simple keyword searches. By utilizing RDF (Resource Description Framework) and advanced ontologies, this application intelligently infers relationships between books, authors, genres, and reader preferences to provide highly targeted and context-aware book recommendations.

## 🧠 Key Features
*   **Ontology-Based Engine:** Uses formalized vocabularies to understand the intrinsic properties of literature.
*   **RDF Data Integration:** Stores and parses knowledge graphs in interoperable data serialization formats (RDF/XML).
*   **Dynamic Inference Engine:** Resolves deep semantic relationships directly on the client side using JavaScript mapping.
*   **Responsive UI:** A clean, engaging user interface to query the system and visualize the recommendation graph.

## 🖥️ Tech Stack
*   **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
*   **Semantic Data:** RDF, XML, OWL (Web Ontology Language)

## 🖼️ Screenshots

![Semantic Recommender](media/web_interface.png)
*Figure 1: User interface displaying personalized semantic book recommendations based on knowledge graphs.*

## 🗂️ Project Structure
```text
SEMANTIC_WEB_TECHNOLOGY/
├── src/            # HTML, CSS, and interactive JavaScript inference logic
├── data/           # Ontologies and RDF/XML datasets
├── docs/           # Documentation detailing the semantic model
└── assets/         # Application screenshots
```

## ⚙️ Installation & Setup
1. Clone the repository to your local machine.
2. Since the engine runs heavily on the client side via browser inferences, no major backend server is strictly required. A simple local server helps bypass CORS restrictions for fetching XML graphs.

## 🚀 How to Run
1. Use any local development server (e.g., Live Server extension in VSCode, or `python -m http.server 3001`).
2. Navigate to `http://localhost:3001/` in your web browser.
3. Select your criteria and watch the semantic engine infer your reading list!
