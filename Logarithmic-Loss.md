* https://www.kaggle.com/wiki/LogarithmicLoss
  * The logarithm of the likelihood function for a Bernoulli random distribution.
  * 베르누이 임의 분포에 대한 우도 함수의 로그
  * In plain English, this error metric is used where contestants have to predict that something is true or false with a probability (likelihood) ranging from definitely true (1) to equally true (0.5) to definitely false(0).
  * 어떤 값이 참인지 또는 거짓인지 예측하면서, 확실히 참인지, 참 또는 거짓일 확률이 동일한지, 또는 확실히 거짓인지 확률값으로 예측할 때, 이 오류 측정 기준을 사용한다.
  * 오류에 대해 로그를 적용하는 것은 확신하거나 틀린 경우 모두에 대해 강하게 처벌하는 효과가 있다. 최악의 경우, 무엇인가 참인 것으로 확신하는 예측을 했으나 실제로는 그것이 거짓인 경우, 오류 점수에 무한대의 값을 추가하게 되며, 다른 예측값을 모두 무의미하게 만든다.
* ![general logloss](http://mathurl.com/jbhq58p.png)
    where N is the number of examples, M is the number of classes, and ![y_ij](http://mathurl.com/h9k8rs2.png) is a binary variable indicating whether class j was correct for example i.
* In the case where the number of classes is 2 (M=2) then the formula simplifies to:
  ![logloss when M=2](http://mathurl.com/jopfhfs.png)
