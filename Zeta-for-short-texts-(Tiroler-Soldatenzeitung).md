We used the oppose()-function of the stylo package to perform a contrastive analysis between two given sets of texts. On the basis of Burrows's (2007) and Eder’s Zeta (Eder, Kestemont, and Rybicki, 2016) oppose() generates a vector of words significantly preferred or avoided by an author when compared to a set of texts. 

In our analysis, we ran two types of analysis on the texts attributed to Ritter and Musil (see Table 3): First, contrasting the two authors to each other (Fig.12) and second, contrasting each author separately to the remaining training set (Fig. 13a and 13b). 

Figure 12 shows the words that were significantly preferred in the text-sets attributed to Musil and Ritter when directly compared to each other. The two partitions were (a) fourteen texts that could be attributed to Musil and (b) ten texts attributed to Ritter). For both partitions, all texts were merged into single text chunks. Parameters were set to 5,000 words for text slice length, with a moving window of x (text slice overlap was set at ?). The rare occurrences threshold was set at? (default is 2).

> Moving window has two main functions, in my view: 
> 1) keeping all the words in a text, because with 5,000W slices and a 14,999W text, 4,999W are cut off 
--> ok, that is a good argument. 
> 2) offering the opportunity to make much more comparisons (that may be good when we work with relatively small texts).

> Schoech explanation seems to be coherent with Stylo's logic. Most important thing: 
> "its occurrence is created in the segments"
> ...means that we simply count how many segments contain that word 
... I think it means how often that word is contained in each segment.


