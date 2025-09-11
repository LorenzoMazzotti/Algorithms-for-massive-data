 A straightforward approach for finding pairs of similar reviews would be to compare every
 couple and compute a similarity score, but that becomes expensive very quickly: since it scales
 quadratically with the number of reviews.
 This project represent each review as a set of words and use the Jaccard similarity to quantify
 overlap. To avoid quadratic costs, the system relies on MinHash LSH, which produces compact
 signatures that preserve Jaccard similarity and makes it possible to locate likely matches without
 checking every pair explicitly.
