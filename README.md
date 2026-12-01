# Model Arena

An interactive site that teaches high-school students how nine machine-learning models think: random forests, boosted and bagged trees, support vector machines, neural networks, k-nearest neighbours, decision trees, logistic regression and naive Bayes.

Every number comes from my replication of Caruana & Niculescu-Mizil (2006), *An empirical comparison of supervised learning algorithms*: 9 models, 6 UCI datasets and 36,036 trained models. All nine models on the site are coded from scratch in JavaScript and run in the browser.

## What's inside

- **Playground:** place dots, pick a model, tune it, and compare its practice score with its score on hidden test dots. A guided tour runs on the first visit.
- **Five lessons:** practice scores lie (overfitting), no model wins everywhere, more data helps until it doesn't, garbage in, garbage out (label noise), and fast vs. accurate.
- **Challenge:** six real-world scenarios where you pick the right model.

The whole site is one self-contained `index.html` with no build step and no server.
