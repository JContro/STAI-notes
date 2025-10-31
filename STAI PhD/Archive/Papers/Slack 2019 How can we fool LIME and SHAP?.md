Potentially really useful when considering how the lie detector models we build can be "hacked" 

This paper exploits that the "perturbations" in the inputs that are used to test the model come from a different distribution than the actual distribution. The attacker exploits this by adding a "testing" detector that classifies whether a point is off-manifold or out-of-distribution. Then changes its behaviour for those points. 

The result is that in the experiments they manage to conceal the most important feature(s) from LIME and SHAP tests from the top 3. 

Interestingly adversarial networks for SHAP are ineffective against LIME, and vice versa. However, changing the parameters at run time (so after the scaffolding has been set) does not decrease the effectiveness of the attack. 

