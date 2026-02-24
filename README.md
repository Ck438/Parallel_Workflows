# 🚀 Parallel Workflow Projects (LangGraph Practice)

This repository contains two beginner-friendly projects built using **LangGraph** to understand graph-based workflows and state management in Python.

These projects are created for learning purposes while exploring StateGraph and parallel node execution.

---

# 🏏 1. Batsman Performance Analyzer

## 📌 Overview
A simple cricket analytics workflow that calculates batting performance metrics using a graph-based structure.

It demonstrates how to build a state-driven computation pipeline.

## 📊 Input Parameters
- `runs` – Total runs scored  
- `balls` – Total balls faced  
- `fours` – Number of 4s hit  
- `sixes` – Number of 6s hit  

## 📈 Metrics Calculated
- Strike Rate = (Runs / Balls) × 100  
- Boundary per Ball (BPB) = (Fours + Sixes) / Balls  
- Boundary Percentage = ((4×Fours + 6×Sixes) / Runs) × 100  

## 🔁 Workflow
<img width="569" height="333" alt="image" src="https://github.com/user-attachments/assets/cf798deb-ab9a-4d11-a258-003263d6e0ea" />

---

# 📝 2. Essay Evaluation Workflow

## 📌 Overview
A simple essay evaluation system built using parallel workflow nodes.

It accepts a full essay as input and evaluates it in different areas like:
- Language
- Analysis
- Thought / Clarity

All evaluation nodes run in parallel and combine into a final evaluation with an average score.

## 🔁 Workflow
<img width="691" height="393" alt="image" src="https://github.com/user-attachments/assets/b9be2028-6475-4a00-93aa-d1a5f32de6d2" />

---

# 🛠️ Tech Stack
- Python  
- LangGraph  
- TypedDict (State Management)  
- Jupyter Notebook  

---

# 🎯 Purpose

These projects are beginner practice projects to understand:

- StateGraph
- Parallel workflows
- Node connections
- State propagation
- Modular workflow design

More improvements and upgrades will be added as learning continues 🚀
