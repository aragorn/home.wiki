### note

#### apr_pools.h is NOT thread safe

http://apr.apache.org/docs/apr/1.5/apr__pools_8h.html
> Note that most operations on pools are not thread-safe: a single pool should only be accessed by a single thread at any given time. The one exception to this rule is creating a subpool of a given pool: one or more threads can safely create subpools at the same time that another thread accesses the parent pool.

#### thread pool

* 활용 사례 확인을 하고 싶은데 잘 안 찾아진다.
* data race 오류를 어떻게 해결하는 것인지?
