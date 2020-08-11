This paper by Houston and Davies is the first to develop a game theoretical model to describe care allocation between parents. Though the paper often uses the word cooperation, it does not mean that the parents are involved in a harmonious venture to maximize joint fitness by raising the brood. The parents are thought to be in conflict over how much care they should provide to their joint brood. Each faces a trade off between survival of current brood and it's own chances of surviving to another breeding season. Each parent, thus seeks to gain if it's partner cares more. Here, care allocation of parents is allowed to evolve and optimal allocation of both is determined by finding the Nash equilibrium. The model is based on the behavior of the small, passerine bird _Prunella modularis_. 

# Model Basics

## Parameter table:

|  Variable  |  Description  |
|------------|---------------|
|   N        |Clutch size    |
| P<sub>i</sub>| Probability of i being parent|
|k| Relates chick survival to parental effort|
|E<sub>i</sub>|Effort by i|
|E<sub>o</sub>|Effort by o|
|A|Threshold effort|
|J|Maximal Value of asymptotic graph|
|V<sub>i</sub>| Baseline mortality|
|c|Relates effort to mortality of parent|

## Equations:
<br/>
<br/>

* **Young Raised = P<sub>i</sub>NJ(1 - e<sup>(-k(E<sub>i</sub> + E<sub>o</sub> - A))</sup>)**<br/>
<br/>
<br/>

* **Individual's survival = V<sub>i</sub>( 1 - e<sup>(-c(1 - NE<sub>i</sub>))</sup>)**

![HD1](https://user-images.githubusercontent.com/59550697/89845285-ad2c5900-db9b-11ea-9f5f-270001ef801e.png)

![HD2](https://user-images.githubusercontent.com/59550697/89845410-00061080-db9c-11ea-90e5-f7a34cc1112f.PNG)

* **Benefit to i = P<sub>i</sub>NJ(1 - e<sup>(-k(E<sub>i</sub> + E<sub>o</sub> - A))</sup>) + V<sub>i</sub>( 1 - e<sup>(-c(1 - NE<sub>i</sub>))</sup>)**
<br/>
<br/>
Optimal effort for individual i, given effort E<sub>o</sub> by partner can be found by differentiating benefit equation with respect to E<sub>i</sub> and solving for maxima. The graphs for chick survival and mortality of parent are chosen to be exponential so that the optimal effort of parents falls along a straight line with slope -k/Nc+k.
<br/>
<br/>

* **E<sub>i</sub><sup>*</sup> = L<sub>i</sub> - kE<sub>o</sub>/(Nc + k)**
</br>
* **L<sub>i</sub> = ln(P<sub>i</sub>Jk)/V<sub>i</sub> + c + kA
</br>
</br>
</br>

Nash equilibrium can be found by solving the simultaneous equations for optimal allocation of male and female. Alternatively, curves specified by equation can be plotted. If the curves (straight lines, here) intersect, then point of intersection is the Nash equilibrium. 

