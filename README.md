# Retail Link AI: Supplier Scoring System


Welcome to **Retail Link AI**, the Supplier Scoring System developed for the Sparkathon Hackathon. In today's competitive business landscape, making informed decisions about suppliers is crucial. Retail Link AI simplifies this process by offering a comprehensive scoring system that evaluates suppliers based on various factors, allowing you to choose the best partners for your organization.

---

## Introduction

In the realm of procurement and supply chain management, selecting the right suppliers can significantly impact an organization's success. **Retail Link AI** is a solution designed to simplify and enhance the supplier evaluation process. By considering a range of factors such as quality, cost, delivery accuracy, and proximity, the system provides a comprehensive score for each supplier and visualizes performance in a clear, user-friendly way.

---

## Features

- **Factor-Based Evaluation:** Assess suppliers using criteria like cost, quality, delivery accuracy, and proximity.  
- **Advanced Scoring Algorithm:** Calculates unbiased scores based on supplier factor ratings.  
- **User-Centric Interface:** Simple and intuitive React.js interface for entering supplier details.  
- **Visual Data Analysis:** Interactive charts and graphs powered by Chart.js for supplier comparison.  

---

## How Retail Link AI Works

1. **Input Supplier Data:** Users enter supplier details and rate them on multiple factors.  
2. **Automated Scoring:** A Python-based backend processes ratings and computes supplier scores.  
3. **Data Visualization:** Results are displayed in real time with interactive charts for easy comparison.  

---

## Installation Guide

### 1. Clone the Repository
```bash
    git clone https://github.com/tanich04/Retail-Link-AI
    cd Retail-Link-AI
```
### 2. Frontend Setup
```bash
    cd frontend
    npm install
    npm run start
```
### 3. Backend Setup
```bash
    cd backend
    pip install -r requirements.txt
    python app.py
```
### Usage Instructions
Run both the frontend and backend servers.

Open your browser and navigate to http://localhost:3000.

Enter supplier details and ratings through the frontend.

View computed scores and supplier performance comparisons with interactive charts.