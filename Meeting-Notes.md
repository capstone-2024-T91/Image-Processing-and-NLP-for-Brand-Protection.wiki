## February 6th:

- Talked about feature engineering and what we did last week regarding that - shared our screen and showed notion doc [[Feature Engineering]
- Client asks about a formal method to use, says graphs are nice but only give the big picture
- Client asks about mathematical methods instead
- Goal is to focus only on the body of the email, not the recipient, sender, metadata etc.
- Lexical features extracted from text are a good thing to look at
- Tawfiq talks about spam email and their correlation with phishing
- Client agrees to let us explore also spam emails
- Client talks about how she worked on URLs by extracting domain, length of URL etc  - this was after youssef asked her if she has any advice for features that we can use, so she mentioned this project that she worked on
- Client still needs to discuss with colleagues about what types of phishing categories she wants us to cluster the emails into
- Client acknowledges the sparsity of good-quality phishing emails, and talks about how we can use spam emails to help
- Client says we need benchmarks, graphs etc maybe later on to do
- Client says only focus on body of email for this term - NLP
- The focus now is to figure out a way to do this project
- Client mentions that it’s iterative process, we see how it is and go back
- Client acknowledges that this process will suck and might be boring, but she iterates how important it is to do this project because companies do care.
- Do not limit ourselves to clients suggestions, we can do our due diligence
- She will talk to Miguel about who keeps the code, do we have to do NDA etc…
- She also said we have to forget about getting a phishing email dataset from bell - not doable
- extractor of data, she will ask Miguel about it
- % of phishing email is way lower, so data will be skewed.  keep in mind that two classes of data are not balanced.  maybe 5% phishing 95 % non phishing. This could affect what method we choose for phishing emails.
- Youssef asks if when we train the model do we train on controlled datasets, can we make the dataset of non-phishing emails smaller so we have less non skewed
- Oversampling of phishing etc, but keep in mind when we test on real data it's actually gonna be skewed

—> Can we have a prototype by next week? youssef mentions midterms - we agree to drop next week's meeting and meet again with the prototype two weeks from now.

## Meeting Canceled - Client changed

will put more meeting notes here when there is a meeting

## **Meeting with TA:**

- We discuss where we are at with project
- We are asked if we have any questions etc…
- We must have consistent code pushes to our GitHub
- TA asks to be added to our documentation, project management etc.
- We specify that we are using Notion and not github issues etc..

## March 14th:

- We talk about implementing a chrome extension
- The extension will help the user decide if an email is of phishing or non phishing
- The extensions backend will communicate with our hosted server with the ML model
- Project is advancing well overall
- Model is improving and we can more success detecting phishing or non phishing emails
- We start crafting a time line of what must be done by what timeline
- We also discuss the presentation and what must be on it, when we will start working on it etc…