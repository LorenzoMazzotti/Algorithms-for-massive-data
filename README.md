## FINDING SIMILAR BOOK REVIEWS WITH JACCARD SIMILARITY AND MINHASH LSH

 
 This project represent each review as a set of words and use the Jaccard similarity to quantify
 overlap. To avoid quadratic costs, the system relies on MinHash LSH, which produces compact
 signatures that preserve Jaccard similarity and makes it possible to locate likely matches without
 checking every pair explicitly.

This Jupyter notebook is fully functional in Google Colab, just fill API key and username.

 data: https://www.kaggle.com/datasets/mohamedbakhet/amazon-books-reviews
