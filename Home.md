# Predicting La Liga Match Outcomes Using Historical Team Performance

CSE 2600 | Group 8 | Eric Trombly, Kevin Hills, Oladapo-Ireayo Osuntokun Jr.

> Working outline for the team. Replace prompts with completed project findings before submission.

## Introduction
- Brief background and motivation for predicting soccer match outcomes.
- Research question: Can historical team performance help predict a match win?
- Scope: 2024–2025 La Liga season; logistic regression and LDA.
- Can a team’s past performance help predict whether it will win its next home match? We used match results from the 2024–2025 La Liga season to test whether information available before kickoff, such as how many goals each team usually scores or allows, can improve on a simple prediction rule.
- We treated this as a two-outcome prediction problem. The home team either wins, or the match ends in a draw or an away win. We compared logistic regression and linear discriminant analysis (LDA) on the same later matches. We looked at both overall accuracy and how often each model correctly identified a home win, since a model can perform well overall and still miss many wins.

## Table of Contents

- [Data and Preprocessing](Data-and-Preprocessing)
- [Modeling Methods](Modeling-Methods)
- [Results](Results)
- [Discussion](Discussion)

[Project repository and code](https://github.com/kevin5290/cse2600-laliga-project)
