Perfect Trees
-------------

![](Images/FoodTree.png)

-   Tree has exactly ![2^{h+1} - 1](https://latex.codecogs.com/gif.latex?2%5E%7Bh&plus;1%7D%20-%201) nodes
-   O(log N) for `find`

What's the average depth?

Normally, trees can't be perfect.

Nodes vs height: ![n = 2^{h+1} - 1 \Rightarrow h = \log_2{(n+1)}-1](https://latex.codecogs.com/gif.latex?n%20%3D%202%5E%7Bh&plus;1%7D%20-%201%20%5CRightarrow%20h%20%3D%20%5Clog_2%7B%28n&plus;1%29%7D-1)

Average depth: ![\frac{1}{n} \sum_{i=0}^h i 2^i =\frac{(n+1)}{n} \log_2{(n+1)} -2](https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7Bn%7D%20%5Csum_%7Bi%3D0%7D%5Eh%20i%202%5Ei%20%3D%5Cfrac%7B%28n&plus;1%29%7D%7Bn%7D%20%5Clog_2%7B%28n&plus;1%29%7D%20-2)

Unsuccessful search: ![log_2{(n+1)}](https://latex.codecogs.com/gif.latex?log_2%7B%28n&plus;1%29%7D)

Successful search: ![\frac{n+1}{n} log_2{(n+1)}-1](https://latex.codecogs.com/gif.latex?%5Cfrac%7Bn&plus;1%7D%7Bn%7D%20log_2%7B%28n&plus;1%29%7D-1)

### Perfect Trees: Successful & Unsuccessful Search

![](Images/CompleteBSTSearchPerf.png)

---

# Random Trees

What do they look like?

What are their properties?

![](Images/RandomTree-31-1.png)

![](Images/RandomTree-31-2.png)

![](Images/RandomTree-31-3.png)

### Random Info

Suppose I build a tree from a random permutation of 127 items...

What can we say about the likely trees we'll make...?

![](Images/RandomTree-127-1.png)

![](Images/RandomTree-127-2.png)

![](Images/RandomTree-127-3.png)

- With 127 nodes, how many possible random orders?
- How many possible trees?
- With 63 nodes, how many possible random orders?
- How many possible trees?

#### Numbers

Number of random orders: ![63! \approx 1.98261 \times 10^{87}](https://latex.codecogs.com/gif.latex?63%21%20%5Capprox%201.98261%20%5Ctimes%2010%5E%7B87%7D)

Number of possible trees: ![](https://latex.codecogs.com/gif.latex?C_%7B63%7D%20%5Capprox%209.42959%20%5Ctimes%2010%5E%7B34%7D)

Average number of orders per tree: ![\frac{63!}{C_{63}} \approx 2.10254 \times 10^{52}](https://latex.codecogs.com/gif.latex?%5Cfrac%7B63%21%7D%7BC_%7B63%7D%7D%20%5Capprox%202.10254%20%5Ctimes%2010%5E%7B52%7D)

Number of perfect trees?

Number of sticks?

    Height | Number of Trees
         5 | 2606654998899867556195703676289609067340669424836280320000000000
         6 | 446804614201023961725772317232248054030183920121676633876549389577466413056000000
         7 | 2692139744117456721731468547555054566406121830218134453389447338186365769175426662400
         8 | 87305342709289243943488711106504120363710251286494230201628781945684073416643680665600
         9 | 369668095573737348883692702035671168882081915518203674397093315024293218239133436084224
        10 | 556384251766315582254710215412796256961517859645391699851637112321240895374643045597184
        11 | 471541494749869773723958435659756851719261217165560956423504319957958336015006483611648
        12 | 282337268552228040828587602380827100964529125738149889163439666906841450878424416518144
        13 | 133768564026501664201631819097793236226950024789547804363336072795641960701656247042048
        14 | 53146917470427432811928983020425399001479398253886593928568447520928522618407187644416
        15 | 18270124793933118029069282801777419554553528330714099264764850785347573749423215214592
        16 | 5535220298616002596008713107833081087641891805804204045023814513530663683310242234368
        17 | 1495620783182584646844889709512812663899200744566053160407853401400291182918907199488
        18 | 363433913800132649984361338930842380346137584572343672682332034305950588434879873024
        19 | 79919837832962637878209021502752668645777605696040433170501012585937082955371380736
        20 | 15981744423348176230203889613125317248204984251473283743272165369192027799156686848
        21 | 2917689655422397999461890387378973693226356510084964735461502068265055226387496960
        22 | 487869515031015419237603758821666573348184428477708575639901506121277032946991104
        23 | 74918988308763278410358903510994348945869750906877567502268318700320944207953920
        24 | 10589959958196253776577659822748077756044617064610666042005457707714095408480256
        25 | 1380545531078289932042080634914042007855761556004093502431971427437324093358080
        26 | 166254586492473372480144549535189970812624495980805243628441398350924541329408
        27 | 18521038979217906520563765219061282788676050833578303491555865821832254849024
        28 | 1910868650295691804811225329823682837478175469869954406948743513961855451136
        29 | 182762602976395648554707882910430402311570631152926959490857842059052580864
        30 | 16217038932099932142715497506778434325486170107180760613759311591522697216
        31 | 1335811147521454181026457829594756927634599086761142600757894451247972352

        32 | 102187572259967019402782187709163089335134239392596476441391657994158080
        33 | 7261930621509113601869493564481997176288497738965452282597929067216896
        34 | 479469831330860170777585574003439247193478380435312675744737948336128
        35 | 29411214759843388521523462224933477734965229578393963447640794333184
        36 | 1675818627286653670259887578695997627920537494204223479783308132352
        37 | 88665442655050306902361750717703942106728371900542184639004934144
        38 | 4353860904431778674601935424400282036989104291938406666495590400
        39 | 198285913834180477687239462354983844423053441986878120057110528
        40 | 8368174406306681136135366996018594932327261252466449844273152
        41 | 326910834146782916853407058372619106090070937144603929739264
        42 | 11806786334674382198551703723672690458941606787257494142976
        43 | 393620729072940879567453752787403462942319333114625654784
        44 | 12091824491557941793088378303424447552968720405743271936
        45 | 341558736018894464987011005069560842151211886121582592
        46 | 8849929908818756167724587637790433780763551707693056
        47 | 209739978722076780658423369557062036984818800001024
        48 | 4531581394318337881311574518195763722743497883648
        49 | 88911989532800316432798935890545129144488820736
        50 | 1576996208884625490727616906084787994679574528
        51 | 25148561778077450483139662326807486512758784
        52 | 358263316579999888054082636611927597383680
        53 | 4523834325814484043837569514913965015040
        54 | 50149443228167258309540907129797345280
        55 | 482261796814127452652428228816797696
        56 | 3961938606837308903781808943923200
        57 | 27250187907533835113324280283136
        58 | 152619827255418832669561061376
        59 | 668458784387548982173237248
        60 | 2147323219859280133881856
        61 | 4498699710975916900352
        62 | 4611686018427387904

### Some Observations

For a tree with 63 items:

- Expected height 10.68
- Standard deviation 1.49
- Chance of perfection 1.31 x 10^-24
- Chance of a stick 2.33 x 10^-69
- Perfect tree is more likely than a height > 39

For a tree with 1023 items:

- Expected height 21.13
- Standard deviation 1.92
- Chance of perfection 1.04  x 10^-417
- Chance of a stick 8.49 x 10^-2330
- Perfect tree is more likely than a height > 323

### Analyzing Unsuccessful search

Let's look at some concrete cases!

![](Images/RandomTreeTheory1.png)

![](Images/RandomTreeTheory2.png)

![](Images/RandomTreeTheory3.png)

![](Images/RandomTreeTheory2.png)

![](Images/RandomTreeTheory4.png)

![](Images/RandomTreeTheory5.png)

![](Images/RandomTreeTheory5.png)

![](Images/RandomTreeTheory6.png)

![](Images/RandomTreeTheory5.png)

![](Images/RandomTreeTheory7.png)

![ U(n) = 1 + \frac{1}{n} \sum_{r=1}^n \left(\frac{r}{n+1} U(r-1) + \left(1-\frac{r}{n+1}\right) U(n-r)\right) 
= 2 H_{n+1} - 2 ](https://latex.codecogs.com/gif.latex?U%28n%29%20%3D%201%20&plus;%20%5Cfrac%7B1%7D%7Bn%7D%20%5Csum_%7Br%3D1%7D%5En%20%5Cleft%28%5Cfrac%7Br%7D%7Bn&plus;1%7D%20U%28r-1%29%20&plus;%20%5Cleft%281-%5Cfrac%7Br%7D%7Bn&plus;1%7D%5Cright%29%20U%28n-r%29%5Cright%29%20%3D%202%20H_%7Bn&plus;1%7D%20-%202)

![U(n) = 2 H_{n+1} - 2 \approx 2 \log_e{(n+1)} + 2\gamma - 2](https://latex.codecogs.com/gif.latex?U%28n%29%20%3D%202%20H_%7Bn&plus;1%7D%20-%202%20%5Capprox%202%20%5Clog_e%7B%28n&plus;1%29%7D%20&plus;%202%5Cgamma%20-%202)

where ![\gamma \approx 0.57721566490153286061](https://latex.codecogs.com/gif.latex?%5Cgamma%20%5Capprox%200.57721566490153286061)  is the Euler--Mascheroni constant.

Compared to perfection: ![\lim_{n \to \infty } \frac{2 H_{n+1}-2}{\log_2{(n+1)}} = 2 \log 2 \approx 1.38629](https://latex.codecogs.com/gif.latex?%5Clim_%7Bn%20%5Cto%20%5Cinfty%20%7D%20%5Cfrac%7B2%20H_%7Bn&plus;1%7D-2%7D%7B%5Clog_2%7B%28n&plus;1%29%7D%7D%20%3D%202%20%5Clog%202%20%5Capprox%201.38629)

Let U(n,x) be the cost (number of comparisons) of an unsuccessful search in a tree of size n where our key is greater than the first x elements of the tree: 

U(0,0) = 0 

![U(n,x) = 1 + \frac{1}{n} \sum_{r=x+1}^n U(r-1,x) + \frac{1}{n} \sum_{r=1}^x U(n-r,x-r)](https://latex.codecogs.com/gif.latex?U%28n%2Cx%29%20%3D%201%20&plus;%20%5Cfrac%7B1%7D%7Bn%7D%20%5Csum_%7Br%3Dx&plus;1%7D%5En%20U%28r-1%2Cx%29%20&plus;%20%5Cfrac%7B1%7D%7Bn%7D%20%5Csum_%7Br%3D1%7D%5Ex%20U%28n-r%2Cx-r%29)

![U(n,x) = H_{n-x} + H_{x}](https://latex.codecogs.com/gif.latex?U%28n%2Cx%29%20%3D%20H_%7Bn-x%7D%20&plus;%20H_%7Bx%7D)

Compared to perfection when x = 0 or x = n: 

![\lim_{n \to \infty } \frac{H_n}{\log_2{(n+1)}} = \log 2 \approx 0.693147](https://latex.codecogs.com/gif.latex?%5Clim_%7Bn%20%5Cto%20%5Cinfty%20%7D%20%5Cfrac%7BH_n%7D%7B%5Clog_2%7B%28n&plus;1%29%7D%7D%20%3D%20%5Clog%202%20%5Capprox%200.693147)

### More Properties

The expected node depth for a tree of size n, D(n), is ![D(n) = 2 (1+\frac{1}{n}) H_n - 4](https://latex.codecogs.com/gif.latex?D%28n%29%20%3D%202%20%281&plus;%5Cfrac%7B1%7D%7Bn%7D%29%20H_n%20-%204) where ![H_n](https://latex.codecogs.com/gif.latex?H_n) is the nth harmonic number. We can approximate this as ![D(n) \approx 2 \log n - 4 + 2 \gamma](https://latex.codecogs.com/gif.latex?D%28n%29%20%5Capprox%202%20%5Clog%20n%20-%204%20&plus;%202%20%5Cgamma) where ![\gamma \approx 0.57721566490153286061](https://latex.codecogs.com/gif.latex?%5Cgamma%20%5Capprox%200.57721566490153286061) is the Euler--Mascheroni constant.

Compared to perfection: ![\lim_{n \to \infty } \frac{2 \left(1+\frac{1}{n}\right) H_n-4}{\frac{(n+1)}{n} \log_2 (n+1) -2} =\log 4 \approx 1.38629](https://latex.codecogs.com/gif.latex?%5Clim_%7Bn%20%5Cto%20%5Cinfty%20%7D%20%5Cfrac%7B2%20%5Cleft%281&plus;%5Cfrac%7B1%7D%7Bn%7D%5Cright%29%20H_n-4%7D%7B%5Cfrac%7B%28n&plus;1%29%7D%7Bn%7D%20%5Clog_2%20%28n&plus;1%29%20-2%7D%20%3D%5Clog%204%20%5Capprox%201.38629)

Also, the probability that the construction cost of a randomized BST is more than a factor of α times the average is e^-α.

### Successful search

![S(n) = D(n) + 1 = 2 (1+\frac{1}{n}) H_n - 3](https://latex.codecogs.com/gif.latex?S%28n%29%20%3D%20D%28n%29%20&plus;%201%20%3D%202%20%281&plus;%5Cfrac%7B1%7D%7Bn%7D%29%20H_n%20-%203)

Random Trees Are Good!
----------------------

Observe that *if keys come in in random order*, the tree will tend to be reasonably balanced (about 38% worse than a perfectly balanced tree).
