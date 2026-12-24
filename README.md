**MovieRec: Graph-Based Movie Recommender**

A full-stack movie recommendation app. Ratings are stored as a weighted user–movie bipartite graph, and a Java batch job walks that graph to find people with taste similar to yours, then predicts which unseen movies you will rate highly. A React front end lets you browse a catalog, rate movies, keep a watchlist, and see why each movie was recommended, including an interactive graph of the neighbours behind it.

Built on the MovieLens small dataset (about 9,700 movies and 100,000 ratings from 610 users).

**A. Features
**Personalised recommendations computed from your ratings by user-based collaborative filtering on a bipartite graph
Explainable results: a "Why this movie?" modal shows how many similar users backed the pick, their similarity scores, and the movies you have in common
Neighbour graph visualiser: an interactive force-directed graph of you, your closest neighbours, shared movies, and recommended titles
Cold-start fallback: new users (fewer than 8 ratings) see a globally top-rated list ranked by a Bayesian average
Catalog browsing with search, genre, year, and minimum-rating filters, plus pagination
Half-star ratings (0.5 to 5.0) with one rating per user per movie; re-rating updates in place
Watchlist, live TMDB trending, movie detail pages with cast and trailers from TMDB
Home-page rows such as "Top picks for you", "Trending now", and "Because you loved ..."
Light and dark theme
JWT authentication with bcrypt-hashed passwords
How the recommender works

The recommendation engine lives in compute/ and is plain Java with no ML libraries.
Every rating is an edge in a weighted bipartite graph G = (Users, Movies, Edges), where the edge weight is the star rating. It is stored in compressed adjacency arrays (CSR style) over dense integer indices, with one adjacency list from users to movies and one from movies to users. Each user's list is sorted by movie index, so two users can be compared with a single merge pass.

**B. Pipeline
**The recommender runs these steps for every user:

1. **Find candidate neighbours.** Starting from the target user, we look at the movies they rated, then at the other users who rated those same movies (a 2-hop breadth-first search). Only users who share at least one movie with the target are considered. This is done in `CandidateFinder`.

2. **Measure similarity.** Each candidate is compared to the target using Pearson correlation over the movies both of them rated. If they have too few movies in common, or one of them rated everything the same, the similarity is set to 0. An optional shrinkage factor, n / (n + shrinkage), reduces the similarity when the overlap is small. This is done in `PearsonSimilarity`.

3. **Keep the top K neighbours.** Only users with a positive similarity are kept. A fixed-size min-heap holds the K best ones, so a better candidate simply replaces the weakest one. This is done in `MinHeap`.

4. **Predict ratings.** For each movie the target has not rated yet, we take the ratings of the neighbours who did rate it, subtract each neighbour's own average rating, weight the differences by similarity, and add the result to the target's average rating. Movies rated by too few neighbours are dropped. The formula is:

   predicted = target average + sum(similarity × (neighbour rating − neighbour average)) / sum(|similarity|)

   This is done in `Recommender`.

5. **Attach an explanation.** Each recommendation stores how many neighbours supported it, their average similarity, and the top 3 neighbours along with the movies they share with the user. This feeds the "Why this movie?" popup (`Recommendation.Explanation`).

6. **Handle new users.** Users without enough ratings get a global top-rated list instead. It is ranked by a Bayesian average, (sum of ratings + w × global mean) / (count + w), so a movie with a single 5-star vote cannot beat a well-established favourite. This is done in `PopularMovies`.

**C. Architecture
**<img width="597" height="165" alt="image" src="https://github.com/user-attachments/assets/f5b17ea1-3ca6-4e70-ba6b-e56cca7e9bfd" />
