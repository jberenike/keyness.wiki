We used the oppose()-function of the stylo package to perform a contrastive analysis between two given sets of texts. On the basis of Burrows's (2007) and Eder’s Zeta (Eder, Kestemont, and Rybicki, 2016) oppose() generates a vector of words significantly preferred or avoided by an author when compared to a set of texts. 

In our analysis, we ran two types of analysis on the texts attributed to Ritter and Musil (see Table 3): First, contrasting the two authors to each other (Fig.12) and second, contrasting each author separately to the remaining training set (Fig. 13a and 13b). 

Figure 12 shows the words that were significantly preferred in the text-sets attributed to Musil and Ritter when directly compared to each other. The two partitions were (a) fourteen texts that could be attributed to Musil and (b) ten texts attributed to Ritter). For both partitions, all texts were merged into single text chunks. Parameters were set to 5,000 words for text slice length, with a moving window of x (text slice overlap was set at ?). The rare occurrences threshold was set at? (default is 2).

> I may try with a threshold of 3,000 words (that is the measure used by Hoover, so we can use a reference). 


- Zeta returns the no. of segments in which a given feature (a character-string) occurrs at least once. This is the document frequency (df). Then that value is divided by the no. of segments to obtain the document proportion (dp). 
- So if I have an occurrence of "du" in the C partition at n=40, and it appears in all 5 segments, the df is 5; and the dp(C) is 5/5=1. 
- If the Z partition contains just 10 occurrences of "du", which are present in just 2 of the 5 segments the df is 2; and the dp(Z)=2/5=0.4.

Zeta is substracting V(dp) from Z(dp), thus Z(dp)-C(dp) = 0.4-1=-0.6

Will setting the threshold lower depict more function and really idiosyncratic words, the stuff that Musil uses unconsciously?
> However, I think that the procedure, for how I understand it, may be more useful to individuate conscious uses and content words, than function/subconscious: that is why it may be risky to lower the threshold too much... 
 
`This is how zeta works (Schöch, 2018, my transl.).`

`For each feature i, its occurrence is obtained on the level of segments within of the target partition Z and within the comparison partition V. ("In how many of the segments does the i appear?"). This is the document frequency (df). `

`Next, these values are transformed into proportions by dividing them by the number of segments of the partition, n(Z) resp. n(V).`

`Through this we obtain the document proportions (dp): `
`dpi(Z) = dfi(Z)/n(Z) `
`dpi(V) = dfi(V)/n(V)`

`We obtain zeta by subtracting the proportion of a feature contained in the comparison partition (V) from the proportion of a feature in the target partition (Z).`
 
`Zetai=dpi(Z)−dpi(V)`

> Moving window has two main functions, in my view: 
> 1) keeping all the words in a text, because with 5,000W slices and a 14,999W text, 4,999W are cut off 
--> ok, that is a good argument. 
> 2) offering the opportunity to make much more comparisons (that may be good when we work with relatively small texts).

> Schoech explanation seems to be coherent with Stylo's logic. Most important thing: 
> "its occurrence is created in the segments"
> ...means that we simply count how many segments contain that word 
... I think it means how often that word is contained in each segment.


