## # function [r k]=user_removal_ISTA_BackTracking_0612(A,lambda,beta,gamma,epsilon,task,task_th,eta,a,b,c,phi,task_critical,intercept,beta,q)

## INPUT:
 
* A: user-server request matrix [A]_ij : # of request from user i to server j
* lambda: sparsity regularization parameter  see CCS paper
* epsilon: algo stopping criterion       ususally set to be 10^-5
* task: column vector of curretn tasks/requests of servers
* task_th: column vector of curretn tasks/requests of servers in steady state
* task_critical: critical task (knee point) for inflection of latency-request function
* eta,a,b,c,phi,intercept: parameters for latency-request function and optimization algorithm. See CCS paper for detail
* beta: regularizer on user removal cost
* q: column vector of user removal cost

## OUTPUT:
* r: a score vector of removal recommendation for each user
* k: algorithm iteration 

## function [task]=latency2request(Lavg_steady,a,b,c,intercept,task_critical)

* Purpose: input observed latency and infer tasks handled by servers through a specified latency-request function
* Lavg: latency matrix [Lavg]_ij : Latency of user i at server j
* a,b,c,intercept,task_critical parameters for latency-request function. See CCS paper for detail



