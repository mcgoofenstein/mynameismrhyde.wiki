#Project Roadmap
## --Step 1: Gather Market Data--
###Goals:

1)Use a combination of web APIs to find and download news and pricing information in real time for an arbitrary number of stock tickers based on an input list of symbols. 

2)Store the news and pricing data in a way which can be easily transferred to an automated data analysis pipeline.

###Progress
This stage is almost feature-complete as of March 27 2015 (5 months in).

###Components
*The Article Finder continually monitors Yahoo RSS financial news feeds for specific ticker symbols in order to identify when new articles are released to the public on Yahoo finance. When new articles are released, the Article Finder downloads the time, url, article title, article description, and current price of the stock. Complete.
*The Article Fetcher downloads and stores news articles according to the output of the Article Finder. Currently working but not complete. 
## --Step 2: Analyze Data --
###Goal:
After obtaining sufficient market data, the plan is to use various machine learning and statistical approaches to tease out patterns and to learn predictive market indicators from the data. This will involve two stages:

1)Experimental:
At this stage, we will have obtained a large amount of data, and we will not know what to do with it. Several weeks or months should be spent making graphs and experimenting with various machine learning approaches and statistical models, and then playing with the outcomes of those approaches in order to decide which ones can most reliably yield profitable trading indicators.

2)Automated:
After deciding which approach works most reliably, we need to automate that approach, and incorporate that automation into the existing data pipeline.

###Components:
The main component to this stage will be the Analyzer, the automated machine learning module. The Analyzer should perform, at least:
*text extraction from web pages (currently there is potential with HP IDOL)
*sentiment analysis from text (HP IDOL or Watson or custom ApacheNL)
*some other component which learns meta-data from the combination of article sentiment, current price, market sentiment, and factors X, Y, Z..., which are TBA. This component will most likely be a neural net.
*time-series prediction model which learns price movement vectors on the meta-data features extracted from the market data, combined with the price movements training data gathered in the first phase of the project. Most likely some sort of custom Markov Model.

## -- Step 3: Implement Automated Market Decisions --

###Goal:
The Decider will act on the indicators which have been learned from the Analyzer in order to make optimal market trades.

###Components:
The Decider will probably use a simple rule-based system, or maybe Case-Based Reasoning, to figure out whether to buy or sell, and which stock, based on the indicators it receives from the Analyzer, plus a whole slew of other indicators, including available funds, existing positions, confidence of the prediction, etc.

## -- Step 4: Implement Automated Data Gathering and Analysis Pipeline for Making Optimal Trades --

###Goal:
The end goal of the project is to have an automated system which downloads publicly-available predictive data on the financial markets, automatically analyzes that data in real time, makes optimal trading decisions based on the outcome of the analysis and the current trading account state, and then notifies the user of the best course of action in real time.

###Components:
In order to fulfill the final goal, a system must exist which integrates the Gatherer, Analyzer, Decider, and Notifier in a coherent way. Python is probably a good option for this.

###Priority:
Too far away to tell.
   