# Prachin Darr Story Helper

Final project for the Building AI course

## Summary

Building AI course project. An AI helper for "Prachin Darr", a Hindi horror and mythology YouTube Shorts channel. It sorts viewer comments by sentiment and spots which story themes viewers like most, so the next video topics can be chosen with data instead of guesses.

## Background

Prachin Darr is a faceless YouTube Shorts channel that tells Hindi horror stories and mythology tales. Choosing what to make next is hard when you are a one-person channel.

* Picking video topics by gut feeling often misses what viewers actually want
* Comments pile up and nobody has time to read them all
* Hindi and Hinglish comments are hard for most ready-made tools

My motivation is to grow the channel with better decisions. The same approach would help any small creator who makes short videos alone.

## How is it used?

The creator exports the comments and basic stats of each published video, and the tool does two things:

1. Labels each comment as positive, negative or neutral (for example "bahut darawna tha!" is positive, "boring story" is negative).
2. Groups past videos by theme (haunted place, ghost story, mythology, folklore) and shows which themes get the most positive reactions and watch time.

The creator then reads a short report once a week and picks the next topics. The viewers are affected too: their feedback finally gets read.

## Data sources and AI methods

The data is collected by me from my own channel: comments, video titles, themes I tag by hand, and views.

| Task | Method from the course |
| ----------- | ----------- |
| Comment sentiment | Naive Bayes classifier with bag of words |
| Telling important words from filler | tf-idf |
| Finding videos similar to a new idea | Nearest neighbor method |
| Checking the model honestly | Split into training and test data to avoid overfitting |

I would label a few hundred comments by hand to train the classifier, then test it on comments it has never seen.

## Challenges

* A channel that is just starting has little data, so the model may overfit and give shaky results
* Comments mix Hindi, Hinglish and emojis, which are hard for simple word-counting methods
* Sarcasm and jokes are easy to misread
* Comments show what vocal viewers like, not all viewers
* The tool suggests topics but cannot judge story quality or replace creative taste
* Comments belong to real people, so they should only be used for my own analysis and not published with names

## What next?

* Try word embeddings that handle Hindi better
* Predict which title and theme combinations will perform well
* Add a simple dashboard for weekly reports
* Share the tool with other small creators
* I would need help with Hindi language data and some more programming skills

## Acknowledgments

* The Building AI course by Reaktor Innovations and the University of Helsinki, for the methods used here
* Add any other sources of inspiration or open source tools you use, with credit to their creators
