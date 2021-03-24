
<div align="left">
   	 <p><b> k-cluster or densest subgraph problem instances </b></p>

</div>
<blockquote> 
    <hr width="100%">
<div >
     <p><a href="#Description"> Problem Description</a> </p>
      <p><a href="#Format">Files format</a> </p> 
  <p><a href="#solutions"> Solutions of the instances</a> </p> 
    <p><a href="#References">A few references where these instances are used</a> </p>
 </div>

  <p>
  </p><hr width="100%">
    <p><a name="Description"></a> <b>Problem description </b></p>
  <p> Given a valued graph G=(V,E) of n nodes and a number k, the problem is
  to find a subset S of V having a cardinality k and such that the induced subgraph is as dense as possible.</p>
<hr width="100%">
<div >
    <p> <a name="Format"></a> <b>Files format<b> &nbsp; </b></p>
    
  </div>

  <p> Each <b>.smiqp</b> file contains one instance, in the following format : Number 
    of nodes, k, Number of edges, and then, for any edge [i,j] with i < j  wij = 0.5 if and only if an edge links vertices i and j </p>
<blockquote> 
    <font face=courier> <p>  n k nb_non_zero matrix W<br>
       W entries </p>
</font>
  </blockquote>
<hr width="100%">
<p><a name="solutions"></a> <b>Solutions of the instances</b></p>

  <p>The optimal solution values are reported <a href="solutions_k-cluster.html"> here </a> &nbsp; </b>
  <hr>

  <p><a name="References"></a> <b>A few references where these instances are used</b></p>

  <p> [1] A. Billionnet, S. Elloumi, A. Lambert and A. Wiegele. <i> Using a conic bundle method to accelerate both phases of a quadratic convex reformulation</i> Informs Journal on computing. 29 (2), 318-331 (2017) <a href="https://doi.org/10.1287/ijoc.2016.0731" > DOI: 10.1287/ijoc.2016.0731 </a>
<p/>

  <p>[2] A. Billionnet , S. Elloumi , M. Plateau - Quadratic Convex
  Reformulation : a Computational Study of the Graph Bisection Problem, TR CEDRIC No 1003, 2006. <a href="http://cedric.cnam.fr/fichiers/RC1003.pdf">(pdf)</a><br>
  </p>
  <p>[3] A. Billionnet - Different formulations for solving the heaviest k-subgraph problem,  Information Systems and Operational Research, vol. 43(3), pp. 171-186, 2005</p>