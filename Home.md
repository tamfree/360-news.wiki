# WIP - Welcome to the 360-news wiki!
**Do not refer to the contents of this wiki at this time**. This is being actively edited. 

## Problem
Americans are consuming news increasingly siloed sources. Democracy requires informed citizens. This project aims to surface differing perspectives on a given subject so that the reader is more broadly informed.

## Project goals
When given a specific article, this project aims to surface similar articles from reliable news sources deemed to present left, center and right viewpoints. The goal is to provide the user with visibility into what other information sources have to say on the subject.

## Project scope
Given the 18 hour timeline and lack of financing, the approach will need to be limited.

### MVP
1. Via a Gradio UI, accept text from an article.
1. Generate a summary and try to identify the topic.
1. Search for articles that cover a similar topic

## Data source(s)



Output
[News API AI](https://newsapi.ai)
[Ad Fontes Media Bias Chart](https://app.adfontesmedia.com/chart/interactive)
- Solution output will be limited to news organizations with an average reliability score that is greater than 40, which indicated that a source if fairly reliable per [their methodology](https://adfontesmedia.com/methodology/?utm_source=WEBAPP).

Reuters [center/middle/balanced bias]

## Other ML Resources
Pytorch


## Approach
We have 18 hours to design, build, test and present a solution.  The below approach is less than ideal due to time and other constraints.

1. Use Gradio for the UI
1. Refer to the Ad Fontes Media Bias Chart to determine which news outlets to select for left, right and center news suggestions.
   1. A fixed list
1. 

## Non-goals
1. Expressing any opinions about political leanings
1. Supporting or challenging any methodologies used
1. Creating a robust web project
1. To use any resource that is not free


