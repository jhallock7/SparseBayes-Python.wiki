This page shows some typical numerical and graphical outputs from the SparseBayesDemo file. The function takes three arguments:

1. The likelihood function, either Gaussian or Bernoulli, which effectively chooses between regression and classification.
2. The dimension of the synthetic data. Must be either 1 or 2.
3. (Optional) The signal-to-noise ratio. By default it is 0.2.


`SparseBayesDemo('Gaussian', 1)`(Numerical):
<img width="800" alt="g 1 numerical" src="https://cloud.githubusercontent.com/assets/13423315/8830598/0c5b8090-306b-11e5-8c63-50e667dfec0a.png">

`SparseBayesDemo('Gaussian', 1)`(Graphical):
<img width="1792" alt="g 1 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8830604/12914e90-306b-11e5-94ec-9f8295dc4318.png">


`SparseBayesDemo('Gaussian', 1, 1)`(Numerical):
<img width="651" alt="g 1 1 numerical" src="https://cloud.githubusercontent.com/assets/13423315/8830607/19b8c036-306b-11e5-8165-0550747d2b41.png">

`SparseBayesDemo('Gaussian', 1, 1)`(Graphical):
<img width="1792" alt="g 1 1 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8830610/1f92ae0e-306b-11e5-9dae-add6d03a6ecb.png">


`SparseBayesDemo('Bernoulli', 1)`(Numerical):
<img width="745" alt="b 1 numerical" src="https://cloud.githubusercontent.com/assets/13423315/8830618/2633912e-306b-11e5-8b52-7109ca95ba86.png">

`SparseBayesDemo('Bernoulli', 1)`(Graphical):
<img width="1792" alt="b 1 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8830627/2a768dfe-306b-11e5-8770-3b6ff45b956b.png">


`SparseBayesDemo('Gaussian', 2)`(Numerical):
<img width="748" alt="g 2 numerical" src="https://cloud.githubusercontent.com/assets/13423315/8830630/34cb2f6c-306b-11e5-9516-92e7f59017b8.png">

`SparseBayesDemo('Gaussian', 2)`(Graphical):
<img width="1792" alt="g 2 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8830634/3983f11a-306b-11e5-8722-90d4b2b4f7c5.png">


`SparseBayesDemo('Bernoulli', 2)`(Numerical):
<img width="796" alt="b 2 numerical" src="https://cloud.githubusercontent.com/assets/13423315/8830639/498fa2f2-306b-11e5-82c6-38846a8a7955.png">

`SparseBayesDemo('Bernoulli', 2)`(Graphical):
<img width="1792" alt="b 2 graphical" src="https://cloud.githubusercontent.com/assets/13423315/8830641/4efe2196-306b-11e5-9bbc-585f55a07b27.png">
