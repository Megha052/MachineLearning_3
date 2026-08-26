# NLP Stance Annotation of Vaccine-Related Tweets

## 📌 Project Overview

This project explores **Natural Language Processing (NLP), human annotation, and annotation reliability** using social-media tweets related to vaccines.

The primary goal was to determine the **stance expressed in each tweet** toward vaccines and create a reliable labeled dataset that could potentially be used for training and evaluating an NLP stance-classification model.

The project also investigated the challenges involved in human annotation, including ambiguity, missing context, multilingual tweets, news-sharing posts, and differences in interpretation between annotators.

---

## 🎯 Objectives

The main objectives of the project were to:

- Understand the concept of stance in NLP
- Manually annotate vaccine-related tweets based on expressed stance
- Develop consistent annotation guidelines
- Identify ambiguous and difficult-to-classify tweets
- Compare annotations from multiple annotators
- Measure inter-annotator agreement
- Analyze disagreements between annotators
- Understand how annotation quality affects NLP model performance
- Explore the use of Krippendorff's Alpha as an agreement metric

---

## 🧠 What is Stance Annotation?

**Stance** refers to the position or attitude that a person expresses toward a particular topic.

In this project, the topic was **vaccines**.

For each tweet, the objective was to determine whether the tweet provided enough information to identify the author's position.

The annotation process can be represented as:

```text
Tweet
   ↓
Read and understand context
   ↓
Identify the expressed position
   ↓
Apply annotation guidelines
   ↓
Assign stance label
