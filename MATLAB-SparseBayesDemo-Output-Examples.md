Below are some examples of the graphical outputs from the original MATLAB program.

Note that the two lines at the beginning of the program

    rand('state',rseed);
    randn('state',rseed);

where replaced with

    rng(rseed)

as recommended by MATLAB, as to use the Mersenne Twister pseudo-random number generator.

Note that the randomly generated data is different than in the Python version, so the exact outputs will be different. Also note that the outputs with dimension 2 contain three 3-dimensional plots. These are not currently working in the Python version.


`SparseBayesDemo('Gaussian', 1)`
<img width="1792" alt="matlab g 1 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8832074/cdf54bb0-3074-11e5-8bd5-b157a50c2456.png">


`SparseBayesDemo('Gaussian', 2)`
<img width="1792" alt="matlab g 2 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8832077/d6487e4a-3074-11e5-9be6-a976f8bb4fe8.png">


`SparseBayesDemo('Bernoulli', 1)`
<img width="1792" alt="matlab b 1 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8832079/e0a52ea6-3074-11e5-96f8-80c160da3b98.png">


`SparseBayesDemo('Bernoulli', 2)`
<img width="1792" alt="matlab b 2 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8832086/e5ea7268-3074-11e5-8242-614824f8a291.png">
