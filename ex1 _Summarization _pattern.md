# Exercise 1: Summarization Pattern
***Objective***

Create a reusable prompt for text summarization.

1. Weak Prompt
Summarize this text.

Problem with Weak Prompt:

No length control

No structure

No focus guidance

Output may vary in format and detail

# 2. Refined Reusable Prompt Pattern

**Summarize the following text in 3 bullet points, focusing only on the main arguments and ignoring supporting examples or minor details.**

Why This Is Better

Specifies format (3 bullet points)

Controls length

Defines focus (main arguments only)

Makes output consistent and reusable

# 3. Test Case 1  News Article
Input Text

***The government announced a new economic reform plan aimed at reducing inflation and stabilizing the national currency. The policy includes reducing public spending, encouraging foreign investment, and supporting small businesses. Critics argue that spending cuts may negatively impact public services.***

Output Using Refined Prompt

The government introduced an economic reform plan to reduce inflation and stabilize the currency.

The strategy includes cutting public spending, attracting foreign investment, and supporting small businesses.

Critics are concerned about the potential negative impact on public services.

# 4. Test Case 2  Technical Blog
Input 

***Machine learning models improve performance by learning patterns from data. Supervised learning uses labeled datasets, while unsupervised learning identifies hidden patterns without labels. Model performance depends heavily on data quality and feature selection.***

Output Using Refined Prompt

Machine learning models improve by identifying patterns in data.

Supervised and unsupervised learning are two primary approaches.

Model performance depends strongly on data quality and feature selection.

### Observation

Using the refined prompt pattern:

Output structure remained consistent.

Length was controlled (3 bullet points).

Main ideas were preserved.

Minor examples and extra details were removed.

The prompt works effectively across different domains (news and technical content).

### Conclusion

Refining prompts into reusable patterns improves:

Consistency

Clarity

Focus

Reliability across different inputs
