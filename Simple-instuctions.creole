to compile run make

to run ./lbm

To change simulation domain: file structs.cuh variables LsizeX, LsizeY, LsizeZ and brick

Initial conditions: function fill() in file init.cu

Possible DxQy: in file consts.h define macros: D1Q5,D1Q3,D3Q125,D3Q27

To choose exact scheme: file steps.cu function LBMpull() is called for all cases except D3Q125; for D3Q125 function PonDstepD3Q125() is called.

To default scheme for D1Q5,D1Q3 and D3Q27 is the non-fixed stencil over 4 points. To change this replace the function propagate<N>(...) at line 451 of the file steps.cu, where N is the number of interpolation points. The template  function propagate<>(..) realizes non-fixed interpolation stencil.

For fixed interpolation stencil over 3 points : comment line 451 and uncomment line 452 (file steps.cu):
//       newfh = propagate     <4>(make_ftype3(coord)-vi[i], i, uT,M4);
       newfh = propagate3(make_ftype3(coord)-vi[i],coord-make_int3(1,1,1), i, uT);

