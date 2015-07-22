Below are some examples of the graphical outputs from the original MATLAB program.

Note that the two lines at the beginning of the program

    rand('state',rseed);
    randn('state',rseed);

where replaced with

    rng(rseed)

as recommended by MATLAB, as to use the Mersenne Twister pseudo-random number generator.