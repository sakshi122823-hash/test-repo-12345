SmartHire — AI Mock Interview Agent

A text-based AI mock interview agent that asks technical questions, evaluates a candidate's answers using a locally running LLM (Llama3 via Ollama), and generates a detailed performance report.

Author: Sakshi Sanjay Joshi

Overview

SmartHire simulates a technical interview: it asks the candidate questions from a topic-wise question bank, sends each answer to a local LLM for evaluation, extracts a numeric score, tracks interview history, and produces a final formatted report with per-question feedback and overall performance analysis.

Features


Full Interview Mode — runs through the entire question bank
Topic-wise Interview Mode — lets the candidate pick a specific topic (Python, OOP, Machine Learning, Deep Learning, Transformer, LLM, RAG, AI Agent)
LLM-Powered Evaluation — each answer is evaluated by a local Llama3 model (via Ollama) using a structured prompt covering correctness, missing points, an improved sample answer, and an interview tip
Automatic Score Extraction — parses the score (out of 10) out of the LLM's free-text response
Interview History Tracking — stores topic, question, answer, evaluation, and score for every question asked
Final Report Generation — summarizes total/average score, an overall performance verdict, and a full question-by-question breakdown
Report Export — saves the final report as a timestamped .txt file inside a reports/ folder


Project Structure

FilePurposemain.pyEntry point — CLI menu, interview flow, mode selectioninterview_agent.pyMockInterviewAgent class — prompt building, evaluation, scoring, and report generation logicllm_engine.pyHandles communication with the local Llama3 model through the Ollama APIquestions.pyQuestion bank (topic + question pairs)report_generator.pyFormats and saves the final report to the reports/ folder

Requirements


Python 3.13 (compiled .pyc files present are for this version)
Ollama installed and running locally
The llama3 model pulled in Ollama
Python package:


bash  pip install requests

Setup


Install Ollama and pull the model:


bash   ollama pull llama3


Start the Ollama server (it listens on http://localhost:11434 by default).
Install the Python dependency:


bash   pip install requests

Usage

Run the agent:

bashpython main.py

You'll be prompted to:


Enter your name
Choose an interview mode:

1 — Full Interview (all questions)
2 — Topic-wise Interview (pick a topic)
3 — Exit





For each question, type your answer in the terminal. The agent sends it to the LLM, prints the evaluation (score, correctness, missing points, improved answer, and a suggestion), and asks if you want to continue.

At the end, a full report is printed to the console and saved automatically to:

reports/<AuthorTag>_<StudentName>_Interview_Report_<DD_MM_YYYY_HH_MM_SS>.txt

How Scoring Works


MockInterviewAgent.evaluate_answer() builds a structured prompt and sends it to the LLM via ask_llm().
extract_score() scans the LLM's response line by line, looking for a line containing "score", then pulls out the first valid number between 0–10.
Scores accumulate in self.total_score and per-question detail is stored in self.history.
generate_final_report() computes the average score and assigns an overall performance verdict:
Average ScoreVerdict≥ 8Excellent performance6 – 7.9Good performance4 – 5.9Average performance< 4Needs improvement




Sample Report

A sample generated report (..._Interview_Report_16_07_2026_11_59_37.txt) shows the format: header, student info, total/average score, overall performance verdict, and a detailed section per question with the topic, question text, student's answer, extracted score, and full LLM evaluation.

Notes / Known Limitations


Requires Ollama and the llama3 model to be running locally — if the connection fails, the agent returns a clear error message instead of crashing.
Score extraction relies on the LLM including a line with the word "score" and a number 0–10; unusual LLM phrasing could cause a score of 0 to be recorded by default.
The reports/ folder is created automatically in the working directory if it doesn't exist.
Currently only supports one LLM backend (Llama3 via Ollama) and one question bank (questions.py) — both are hardcoded rather than configurable via CLI arguments.
