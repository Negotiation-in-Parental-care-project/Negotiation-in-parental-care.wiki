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

* **L<sub>i</sub> = ln(P<sub>i</sub>Jk)/V<sub>i</sub> + c + kA**
</br>
</br>
</br>

Nash equilibrium can be found by solving the simultaneous equations for optimal allocation of male and female. Alternatively, curves specified by equation can be plotted. If the curves (straight lines, here) intersect, then point of intersection is the Nash equilibrium.
![HD3](https://user-images.githubusercontent.com/59550697/89847194-f16e2800-dba0-11ea-9d6f-99aa0fb3c5d7.PNG)

Intersection point of lines is the stable point. Any deviation in male and female effort results in evolution towards the intersection allocations. This can be observed in the graph by following the numbers.

## Conclusion

One of the things that I felt this paper lacked was a clear distinction between events that take place over behavioral time and those that take place over evolutionary time. Here, efforts of the parents clearly only change over the course of evolution. In behavioral time, parents should not be able to respond to changes in effort by partner. They should only be capable of a sealed bid. However, the authors note that the model animal _Prunella modularis_ changes allocation circumstantially. Females respond to mate removal or death by partially compensating. Males on the other hand, change allocation based on expectation of paternity. This takes place in the life time of the animal so care does not seem to be strictly genetically encoded. Instead, it seems to depend on social and life history conditions. 

### Important Questions

* _Does the model take into account the outside options available to parents?_ 
</br>
The model only takes into account the case where parents are involved in bi-parental care so outside options are not taken into account. 
</br>
</br>

* _How is negotiation defined?_ 
</br>
</br>
Parents are not capable of negotiating as per model. The efforts of parents are genetically determined and only change over the course of evolution.
</br>

* _Does model predict sex based asymmetry in levels of care?_
</br>
The baseline model does not predict asymmetry in care allocations. However, changing life history conditions like parentage, mortality etc can give results where one sex is selected to care more than the other.

</br>

* _Does model span over evolutionary or behavioral time?_
</br>

Model is strictly over evolutionary time.
</br>

* _What is evolving?_
</br>
The efforts of the parents is subject to evolution. 

 

