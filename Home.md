# WIP - Welcome to the 360-news wiki!
**Do not refer to the contents of this wiki at this time**. This is being actively edited. 

This is in support of an educational AI team project. The statements below are PROPOSALS to help to illustrate the idea. The team will work together to ratify the approach once the project begins.

## Problem
Americans are consuming news from increasingly siloed sources. This project aims to surface differing perspectives on a given subject so that the reader is more broadly informed.

## Project goals
Assuming that left, center, and right are the point of view designations, When given a specific article, the product will determine the point of view of the specified artifice and recommend and summarize 2 articles representing the other points of view.
The goal is to provide a more holistic view of what is being discussed on the subject.

## Non-goals
1. Expressing any political opinions.
1. Supporting or challenging any methodologies used within this project.
1. Creating a robust web project.
1. Using any resource that is not free

## Timeline
3 hours, 3 days a week for 2 weeks starting on Monday March 3, 2025 and ending on Thursday, March 13, 2025.

## Project scope
This is an educational project that is a part of the Columbia University AI Bootcamp. Given the 18 hour timeline and lack of financing, the approach will need to be limited.

### MVP
Provide UI. Summarize all articles. Have fixed sources of left, center an right news.

1. Via a Gradio UI, allow the user to copy and paste article text as input.
1. Summarize and identify the topic discussed associated with the input article.
1. Summarize and Identify a left, right and center article associated with that topic
   1. Center - Reuters?
   1. Right - Fox?
   1. Left - New York Times?

## Data source(s)

Output
[Google News API](https://newsapi.org)

[Ad Fontes Media Bias Chart](https://app.adfontesmedia.com/chart/interactive)
- Solution output will be limited to news organizations with an average reliability score that is greater than 40, which indicated that a source if fairly reliable per [their methodology](https://adfontesmedia.com/methodology/?utm_source=WEBAPP).

Reuters
[New York Times](https://developer.nytimes.com/docs/articlesearch-product/1/overview) 

## Pre-trained models
Open AI?

## Other ML Resources
TBC




