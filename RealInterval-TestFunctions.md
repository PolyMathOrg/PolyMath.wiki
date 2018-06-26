### Hock7
minimize:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;f(<var>x</var>) = log( 1 + <var>x</var><sub>1</sub><sup>2</sup> ) - 
<var>x</var><sub>2</sub><br>
constraints:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;( 1 + <var>x</var><sub>1</sub><sup>2</sup> )<sup>2</sup> + <var>x</var><sub>2</sub><sup>2</sup> = 4 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-4 &le; (<var>x</var><sub>1</sub>, <var>x</var><sub>2</sub>) &le; 4<br>
the global minimum is at f(*x*) = -1.732050808. Found at http://icwww.epfl.ch/~sam/Coconut-benchs/Transcendental/hock7.mod . 
```Smalltalk
f:=[:x|((x at:1)squared + 1)log - (x at:2)].
f1:=[:x|((x at:1)squared + 1)squared + (x at:2)squared].
c1:=Constraint block: f1.
c1 equalToNumber: 4.
i:= -4 hull:4.
box :=IntervalBox with: i with:i.

a:=ConstraintsMinimizer1 function: f box: box constraints: c1.
a desiredPrecision: 1e-8.
a maximumIterations: 100000.
[a evaluate]timeToRun. "-->0:00:01:04.202"
a precision."-->8.944914808850513e-9" "desiredPrecision reached"
a result. "-->an Array(an IntervalBox([-0.00011847893840449902,0.00011847893840449902] [1.7320507994648202,1.732050808409735]) [-1.732050808409735,-1.732050793368516])"
a iterations."-->92561"
r:=a result first midPoint ."-->#(0.0 1.7320508039372777)"
(f value:r) equalsTo:  -1.732050808. "-->true"
f value:r."-->-1.7320508039372777"
f1 value:r."-->3.9999999874197703"
```
Unfortunately the <var>x</var><sub>i</sub> values for the minimum aren't stated, hence I could not check how good the results here really are, but they are obviously ok.

### No Minimization necessary

From http://icwww.epfl.ch/~sam/Coconut-benchs/Linear/supersim.mod :

minimize:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;f(<var>x</var>,<var>y</var>) =<var>x</var> <br>
constraints:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<var>x</var> + 2 <var>y</var> = 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<var>y</var> + 2 <var>x</var> = 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 &le; (<var>x</var>, <var>y</var>) &le; 1<br>
A trick-test, the constraints have only the solution f(2/3,2/3).
```Smalltalk
f:=[:x|x at:1].
f1:=[:x|(x at:1) + ((x at:2)*2)].
f2:=[:x|(x at:2) + ((x at:1)*2)].
c1:=Constraint block: f1.
c1 equalToNumber: 2.
c2:=Constraint block: f2.
c2 equalToNumber: 2.
box:=IntervalBox with: (RealInterval inf:0 sup: 1) with: (RealInterval inf:0 sup: 1).

a:=ConstraintsMinimizer1 function: f box: box constraints: {c1.c2}.
[a evaluate]timeToRun."-->0:00:00:00.418"
r:=a result."-->an Array(an IntervalBox([0.6666666666666663,0.6666666666666665] an IntervalUnion([0.6666666666666667,0.6666666666666671])) [0.6666666666666663,0.6666666666666665])"
mp:=r first midPoint. "-->#(0.6666666666666664 0.666666666666667)"
(f value:r) equalsTo:  (2/3). "-->true"
```
### hs6
a simple quadratic problem.

minimize:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;f(<var>x</var>,<var>y</var>) =(1 - <var>x</var>)<sup>2</sup> <br>
constraints:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10 (<var>y</var> - <var>x</var><sup>2</sup>) = 0 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-2 &le; (<var>x</var>, <var>y</var>) &le; 2<br>
the minimum is at f(1,1)=0.
```Smalltalk
f:=[:x|(1 - x first)squared].
f1:=[:x|((x at:2)- (x at:1)squared)*10].
c1:=Constraint block: f1.
c1 equalToNumber: 0.
box:=IntervalBox with: (RealInterval inf: -2 sup: 2) with: (RealInterval inf: -2 sup: 2).

a:=ConstraintsMinimizer1 function: f box: box constraints: c1.
[a evaluate]timeToRun.
 "0:00:00:06.853"
r:=a result.
 "an Array(an IntervalBox([0.9999999999999999,1.0000000000000002] [0.9999999999999997,1.0000000000000007]) [0,4.930380657631324e-32])"
mp:=r first midPoint. 
 "#(1.0 1.0000000000000002)"
(f value:mp) equalsTo:  0. "true"
```
### Trigonometric Problem
At http://icwww.epfl.ch/~sam/Coconut-benchs/Trigonometric/h77.mod there is this problem:

minimize:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;f(<var>x</var>) =2 <var>x</var><sub>1</sub> (<var>x</var><sub>1</sub> - <var>x</var><sub>2</sub> - 1) + 1 + <var>x</var><sub>2</sub><sup>2</sup> + (<var>x</var><sub>3</sub> - 1)<sup>2</sup> + (<var>x</var><sub>4</sub> - 1)<sup>4</sup> + (<var>x</var><sub>5</sub> - 1)<sup>6</sup><br>
constraints:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<var>x</var><sub>1</sub><sup>2</sup> * <var>x</var><sub>4</sub> + sin(<var>x</var><sub>4</sub> - <var>x</var><sub>5</sub>) = 2<sup>3/2</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<var>x</var><sub>2</sub> + <var>x</var><sub>3</sub><sup>4</sup> * <var>x</var><sub>4</sub><sup>2</sup> = 8 + 2<sup>1/2</sup><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 &le; <var>x</var><sub>i</sub> &le; 4<br>
The minimum is at f(*x*) = 0.2415051288.
The program at the mentioned link couldn't find a solution because it couldn't find a feasable point. Exactly the same problem had *ConstraintsMinimizer1*, which I crosschecked with *ConstraintRefinement*. Nevertheless, this is the code:
```Smalltalk
f:=[:x|2 * x first *(x first - x second -1) + 1 + x second squared + (x third -1)squared + ((x fourth -1)raisedToInteger: 4) + ((x fifth  -1)raisedToInteger: 6)].
f1:=[:x|((x at:4)* (x at:1)squared)+(x fourth -x fifth)sin].
c1:=Constraint block: f1.
c1 equalToNumber: (2 raisedTo: (3/2)).
f2:=[:x|((x at:4)squared * ((x at:3)raisedToInteger:4))+ x second].
c2:=Constraint block: f1.
c2 equalToNumber: 8 + 2sqrt.
a:=(RealInterval inf: 0 sup: 4).
box:=IntervalBox with: a with: a with: a with: a with: a.
f1 value: box.
a:=ConstraintsMinimizer1 function: f box: box constraints: {c1.c2}.
a evaluate."-->an Array([empty] [empty])" 

a:=ConstraintRefinement constraints: {c1.c2} box:box.
a evaluate. "an OrderedCollection()"
```
I did not really look into the problem, but the reason could also be my already explained wrong implementation of the algo.

### A Transcendental Problem
At the same place http://icwww.epfl.ch/~sam/Coconut-benchs/Transcendental/alsotame.mod I found this:

minimize:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;f(<var>x</var>,<var>y</var>) =exp(<var>x</var> - 2 * <var>y</var>)<br>
constraint:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sin(-<var>x</var> + <var>y</var> - 1) = 0<br>
with:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-2 &le; <var>x</var> &le; 2<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1.5 &le; <var>y</var> &le; 1.5<br>

The minimum is at f(*x*) = 0.08208499862. This has also a *sin*() constraint.
```Smalltalk
f:=[:x|(x first - (2 *x second))exp].
f1:=[:x|((x at:2) - (x at:1)-1)sin].
c1:=Constraint block: f1.
c1 equalToNumber: 0.

a:=(RealInterval inf: -2 sup: 2).
b:=(RealInterval inf: -1.5 sup: 1.5).
box:=IntervalBox with: a with: b.
a:=ConstraintsMinimizer1 function: f box: box constraints: c1.
[r:=a evaluate]timeToRun ."-->0:00:00:09.379"
r."-->an Array(an IntervalBox(an IntervalUnion([0.49999999999999917,0.5000000000000001]) [1.4999999999999993,1.5]) [0.08208499862389876,0.08208499862389886])"
r:= r first midPoint ."-->#(0.49999999999999967 1.4999999999999996)"
f value: r."-->0.08208499862389884"
```
That is probably ok.


### Summary
Obviously this algo can't solve every problem it should be able to solve. On the other hand it is not *completely* incapable to solve some simple problems. I'd say as a first rough idea for a constrained minimization algo it seems to be acceptable.

Back to [Examples](https://github.com/SergeStinckwich/SciSmalltalk/wiki/RealInterval-Example-Algos/#optimization-with-constraints)