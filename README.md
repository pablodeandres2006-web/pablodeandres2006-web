# Pablo de Andrés | UCL quantitative coursework

## Project repositories

| Coursework project | Code and documentation |
| --- | --- |
| Retail image recommender | [Python PCA and k-nearest neighbours](https://github.com/pablodeandres2006-web/retail-image-recommender) |
| Data Analytics I Scenario Week | [R analysis of Lisbon listings and retail seasonality](https://github.com/pablodeandres2006-web/data-analytics-i-scenario-week) |
| Piecewise functions in Mathematica | [Wolfram Language coursework example](https://github.com/pablodeandres2006-web/mathematica-piecewise-functions) |
| Retail image recommender | [Python PCA and k-nearest neighbours](https://github.com/pablodeandres2006-web/retail-image-recommender) |
| Data Analytics I Scenario Week | [R analysis of Lisbon listings and retail seasonality](https://github.com/pablodeandres2006-web/data-analytics-i-scenario-week) |
| Piecewise functions in Mathematica | [Wolfram Language coursework example](https://github.com/pablodeandres2006-web/mathematica-piecewise-functions) |
| London Airbnb price prediction | [R analysis and model comparison](https://github.com/pablodeandres2006-web/london-airbnb-price-prediction) |
| Healthcare patient segmentation | [Python k-means notebook](https://github.com/pablodeandres2006-web/healthcare-patient-segmentation) |
| Marketing experiments and conjoint analysis | [R experiments and choice modelling](https://github.com/pablodeandres2006-web/marketing-science-experiments-and-conjoint) |
| Pricing and campaign evaluation | [R demand estimation and campaign analysis](https://github.com/pablodeandres2006-web/marketing-science-pricing-and-campaigns) |
| Capital investment appraisal | [Python portfolio adaptation of the Finance II working check](https://github.com/pablodeandres2006-web/capital-investment-appraisal) |


I study Management Science at University College London. My coursework uses R for statistical modelling, Python for algorithms and machine learning, Wolfram Mathematica for calculus and linear algebra, and Excel for financial modelling.

| Module | Project or task | Software |
| --- | --- | --- |
| Data Analytics II | [Predicting London Airbnb prices](#london-airbnb-price-prediction) | R |
| Data Analytics II | [Retail image recommender](#retail-image-recommender) · Scenario Week, group | Python, scikit-learn, Dash |
| Computational Thinking | [Healthcare patient segmentation](#healthcare-patient-segmentation) | Python, Jupyter, pandas, Matplotlib |
| Data Analytics I | [Regression and classification exercises](#data-analytics-i) | R |
| Data Analytics I | [Lisbon Airbnb market analysis](#lisbon-airbnb-and-retail-analysis) · Scenario Week, group | R |
| Mathematics I and II | [Optimisation and linear algebra](#mathematics-i-and-ii) | Wolfram Mathematica |
| Marketing Science | [Experiments, pricing and campaign evaluation](#marketing-science) | R, Quarto |
| Design | [Delivery route prototype specification](#delivery-route-prototype-specification) · Scenario Week, group | Lovable prototype specification |
| Finance II | [Capital investment appraisal](#capital-investment-appraisal) · group | Excel |

## London Airbnb price prediction

**Individual coursework · Data Analytics II**

I used [Inside Airbnb](https://insideairbnb.com/get-the-data/) listing data to predict advertised nightly rates in London. I cleaned the price field, modelled log nightly price and compared multiple linear regression, a pruned regression tree and random forest on held-out listings.

| Model | Held-out RMSE on log price |
| --- | ---: |
| Multiple linear regression | 0.511 |
| Pruned regression tree | 0.505 |
| Random forest | 0.432 |

The random forest reduced test RMSE by about 15.5% relative to the linear model. The prediction target was the listed nightly rate, so the results describe asking prices and associations in the listings data.

A short excerpt from the modelling workflow calculates error on the holdout set:

```r
residuals <- y_true - y_pred
rmse <- sqrt(mean(residuals^2))
mae <- mean(abs(residuals))
```

## Retail image recommender

**Group project · Data Analytics II Scenario Week**

We developed a retail product-image recommender using pixel features, PCA and k-nearest neighbours, with a Dash interface. We compared distance metrics, neighbour counts and weighting, and evaluated the classifier on held-out images using accuracy and a confusion matrix. I helped write the Python code, coordinated work within the group, presented our findings and answered questions from the panel.

## Healthcare patient segmentation

**Individual coursework · Computational Thinking**

My Jupyter project applied k-means to simulated patient profiles using age, clinical risk score and annual cost. The Python implementation scaled the input features, assigned each observation to its closest centroid and updated the centroids iteratively. I used convergence plots and cluster profiles to examine how the algorithm behaved and interpret the segments. The input data were synthetic.

The assignment step compared each patient with every centroid and kept the index of the nearest one:

```python
for i, centroid in enumerate(centroids):
    distance = calculateDistance(patient, centroid)
    if distance < minDistance:
        minDistance = distance
        assignedCluster = i
```

## Data Analytics I

In the regression and classification coursework, I worked with logistic regression for transaction fraud, multiple regression for purchase quantity and bike rentals, and a linear-model versus regression-tree comparison. The exercises covered interpreting coefficients, modelling categorical variables and comparing prediction error.

## Lisbon Airbnb and retail analysis

**Group project · Data Analytics I Scenario Week**

Our group used R to compare Lisbon Airbnb neighbourhoods and explore the relationship between advertised prices and listing availability. We fitted a linear regression and discussed how availability limits what can be inferred about demand. The group's exploratory R work also included using dplyr and ggplot2 to study retail seasonality, basket activity and category sales.

## Mathematics I and II

In Mathematics I, I used Mathematica to apply gradient descent to a fitted model and worked through ridge regression and Bass diffusion modelling. Seminar work also covered single-variable optimisation, contour plots and constrained optimisation with Lagrange multipliers. Mathematics II Mathematica exercises covered row reduction, least-squares projections, eigensystems, Markov chains, principal component analysis and singular value decomposition.

## Marketing Science

I used R in Quarto reports to calculate statistical power and sample size, explore multiple-testing error, compare OLS and two-stage least squares for pricing, and evaluate campaign effects with difference-in-differences and placebo checks.

## Delivery route prototype specification

**Group design work · Scenario Week**

Our design work specified a Lovable prototype for dynamic delivery routing. The specification used a simulated road graph, driver location and road closures to illustrate how the interface would show changes to a planned route. The project record contains the prototype specification.

## Capital investment appraisal

**Group coursework · Finance II**

The coursework used an Excel model to compare investment alternatives using discounted cash flows, NPV, IRR, payback and sensitivity analysis. We examined why rankings changed between criteria and which assumptions could reverse the recommendation.

This portfolio contains project summaries and selected excerpts. Group projects are credited to the team and describe my specific role where documented.
