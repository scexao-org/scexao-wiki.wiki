A quick reference for how to set frequently used bench configurations and run useful commands (useful for n00bs).

# General Bench

# VAMPIRES
Run commands on VAMPIRES computer (`sonne`)
### Beamsplitter wheel
Check current position: `conex 8 TP`  

Move to position: `conex 8 PA XX`
where XX is the desired position angle, as per
~~~
45      Polarised beamsplitter cube
224.65  Unpolarised beamsplitter cube
~~~

### Differential filter wheel
Check current position: `conex 9 TP`  

Move to position: `conex 9 PA XX`
where XX is the desired position angle, as per
~~~
0       Differential focusing lenses
45      NORMAL (empty)
135     Halpha differential filter pair, position 1
315     Halpha differential filter pair, position 2
~~~

~~~


