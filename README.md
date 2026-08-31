# MLB Pitch Sequence Analysis

A data engineering and machine learning project for analyzing MLB pitch-by-pitch data and exploring how sequences of pitches influence at-bat outcomes.

## Overview

This project uses MLB Statcast data to analyze individual pitches within the context of an entire at-bat rather than treating each pitch as an independent event.

Pitch-level data is collected, processed, and stored in a structured database for analysis. The project explores relationships between pitch sequences, count, pitch selection, and at-bat outcomes, with the goal of applying machine learning to sequential baseball data.

## Technologies

* Python
* SQL
* SQLite
* Pandas
* PyTorch
* Machine Learning
* Data Analysis

## Data

The project uses MLB Statcast pitch-level data containing information about individual pitches and plate appearances.

The data is organized to preserve the sequence of pitches within each at-bat, allowing analysis of both individual pitch characteristics and the context created by previous pitches.

## Data Pipeline

Python is used to process raw Statcast data and prepare it for analysis and modeling.

Processed data is stored in a SQLite database designed to support queries across pitches and at-bats while maintaining the sequential structure of each plate appearance.

## Exploratory Data Analysis

The dataset is used to investigate patterns in MLB pitching and hitting, including:

* Hit rate across different ball-strike counts
* Number of pitches per at-bat
* Pitch selection and sequencing
* Relationships between pitch context and at-bat outcomes

## Machine Learning

The machine-learning portion of the project explores using pitch sequences as model inputs rather than analyzing pitches independently.

A sequence-based deep-learning approach is being developed in PyTorch to model the progression of an at-bat and learn relationships between previous pitches, the current game state, and subsequent outcomes.

## Project Goals

* Build a structured dataset from large-scale MLB pitch-level data
* Analyze pitch and at-bat patterns using Python and SQL
* Preserve sequential information across pitches within an at-bat
* Apply deep learning to sequential baseball data
* Explore whether pitch history provides useful information for predicting future events

## What I Learned

This project combines data engineering, database design, exploratory data analysis, and machine learning. It has provided experience working with large real-world datasets, designing data structures for sequential information, querying data with SQL, and preparing time-ordered data for deep-learning applications.
