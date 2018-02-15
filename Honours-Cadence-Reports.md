# Yaser Alkayale Honours, supervisor: Dr. Norbert Zeh

<!--- 
## Monday January 15, 2018)
### What did I do this week?
### What did I learn this week?
### Where am I stuck?
### What is the plan for next week?
-->

## Monday February 12, 2018
### What did I do this week?
- Wrote script that will generate the datasets
- Wrote script to generate 5 different datsets and plot them for visualization
- Ran experiments comparing kmeans-consensus with kmeanspp
### What did I learn this week?
- Kmeans preforms INCREDIBLY good when the right number of clusters is selected. It does well in both running time and the accuracy of choosing the clusters if the right number of clusters is picked and the clusters are well separable.
- Exprimental results that kmeans-consensus is as good as kmeanspp.
- For kmeans-consensus, we can just use regular kmeans in the different rounds rather than using kmeanspp.
### Where am I stuck?
- Installing latex and getting it to work
- How do I show mathematically that the new seeding process is good? What are the exact criteria that should be used.

### What is the plan for next week?
- Finish the abstract
- Have code that can help determine the right number of clusters through finding cliques.

***

## Monday January 30, 2018
### What did I do this week?
- Added extra data to different classes and did a bit of cleaning up. *Very proud of how easy it was to do all this*.
- Implemented the new way to pick cluster centres by:
  1. Cluster the centre t times
  2. Each time you cluster run a maximum of m iterations
  3. Take the k*t points that were generated from all the runs, and cluster them, getting k points
  4. Use these k points to start iterations and iterate until convergence
- Learnt how to generate proper 2-d datasets in python

### What did I learn this week?
- The new way of Clustering is not statistically significantly better than kmeans++
- I need to get this done asap
### Where am I stuck?
- I still do not understand how to accurately specify the covariance for the datasets being generated.
- Should I use latex for the thesis or not?

### What is the plan for next week?
- Generate all the datasets.
- Start writing the thesis.
- Book defence date.

***

## Monday January 22, 2018
### What did I do this week?
Rebased the project from my home desktop which now allows me to develop again. YES.
Read a few papers on consensus clustering
### What did I learn this week?


### Where am I stuck?
-Still need to code the findings and run experiments on them.
-Is there any real life datasets that I can use for experimentation?

### What is the plan for next week?
-Construct datasets from scratch.
-Read more papers.
-Start writing the paper.