#### [MulticutInTrees](home 'home')
## MulticutInTrees.ReductionRules Namespace
This part of the project contains the reduction rules used for kernelisation algorithms.  
### Classes

***
[BidimensionalDominatingWingspan](XmH4KpT9ITto_+6nSLUibg 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan')

Implementation of the Bidimensional Dominating Wingspan reduction rule.  
<br /><b>Rule:</b> If u is an L2-leaf of a caterpillar C with a wingspan W such that W ∩ C dominates at least k + 1 endpoint-disjoint demand pairs, then contract the edge connected to u.  

***
[CommonFactor](+xi3viUw4T1llu1LDu8QpA 'MulticutInTrees.ReductionRules.CommonFactor')

[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that removes [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s when they intersect enough other [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to be automatically separated.  
            <br /><b>Rule:</b> Let P0 be a demand path. If k + 1 demand paths P1, ..., P(k + 1) different from P0 but intersecting P0 are such that for every i != j, the common factor of Pi and Pj is a subset of P0, i.e. (Pi ∩ Pj) ⊆ P0, then delete P0 from the set of demand paths.  
            

***
[DisjointPaths](_Ykzm9pmQfU99c+UC96F+g 'MulticutInTrees.ReductionRules.DisjointPaths')

Implementation of the Disjoint Paths reduction rule.  
<br /><b>Rule:</b> If there are more than k pairwise edge-disjoint demand paths, then there is no solution with parameter value k.  

***
[DominatedEdge](cSbKBFJeSUz08mQngMpoHQ 'MulticutInTrees.ReductionRules.DominatedEdge')

[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that contracts an edge if all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s whose path go over this edge also go over another edge.  
            <br />  
            Rule: If all demand paths that pass through edge e_1 also pass through edge e_2, then contract e_1.  
            

***
[DominatedPath](umsoHJ2Eqq8pbIFLZ11Kgw 'MulticutInTrees.ReductionRules.DominatedPath')

[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that gets rid of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s with a path that is a superset of the path of another [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
            <br />  
            Rule: If Pi is a subset of Pj for two distinct demand pairs Pi, Pj, then delete Pj.  
            

***
[GeneralisedDominatingWingspan](uQdmTM4Qm7cu+wuyHzSfGw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan')

Implementation of the Generalised Dominating Wingspan reduction rule.  
<br /><b>Rule:</b> Assume that u is an L2-leaf of the caterpillar C, and that u covers C. Assume that for every closest neighbour v of u in A(u), there exist k+1 endpoint-disjoint demand paths between a node lying toward b(u) from u and a node toward v from a(u). Then we contract the edge connected to u.  

***
[IdleEdge](CDUZIEDqr5251hkh_w5O4A 'MulticutInTrees.ReductionRules.IdleEdge')

[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that contracts edges that are not used by any [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.  
            <br />  
            Rule: If there is a tree edge with no demand path passing through it, contract this edge.  
            

***
[OverloadedCaterpillar](jRI6KYMDcanY9uoWjIwc4Q 'MulticutInTrees.ReductionRules.OverloadedCaterpillar')

Implementation of the Overloaded Caterpillar [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
<br /><b>Rule:</b> If there are k+1 demand pairs (v,u1), (v,u2), ..., (v,u(k+1)) such that nodes u1, ..., u(k+1) belong to the same caterpillar component that does not contain v, then (one of) the longest of these demand paths can be deleted.  

***
[OverloadedEdge](yMH56WbTlPr3R_F+xIpVww 'MulticutInTrees.ReductionRules.OverloadedEdge')

Implementation of the Overloaded Edge [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
<br /><b>Rule:</b> If more than k length-two demand paths pass through an edge e, then cut e.  

***
[OverloadedL3Leaves](Ce8Fte+H29Bv+cweHVj_YA 'MulticutInTrees.ReductionRules.OverloadedL3Leaves')

Implementation of the Overloaded L3-Leaves [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
<br /><b>Rule:</b> If there are k+1 demand pairs (v,u1), (v,u2), ..., (v,u(k+1)) such that nodes u1, ..., u(k+1) are all L3-leaves of an I3-node u, then remove all these demand paths and add a new demand path between v and u.  

***
[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule')

Abstract class to be used as baseclass for each reduction rule.  

***
[UniqueDirection](4bN++fD6+sA9znsqlE88uQ 'MulticutInTrees.ReductionRules.UniqueDirection')

[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that contracts edges when all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s starting at a node go in the same direction.  
            <br /><b>Rule:</b> If all the demand paths starting at a leaf u have the same direction (for at least 2 edges), then contract the edge that is connected to u. If all the demand paths starting at an internal node u without leaves and degree 2 have the same direction (for at least 1 edge), then contract the edge e adjacent to u which does not belong to any demand path starting at u.  
            

***
[UnitPath](BEoGvx11JTxhGL0scGsCKw 'MulticutInTrees.ReductionRules.UnitPath')

[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that finds paths of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s of length one and cuts the corresponding edges.  
            <br />  
            Rule: If a demand path has length one, cut its edge e.  
            
