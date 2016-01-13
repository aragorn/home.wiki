Payment1.groovy

```groovy
package com.kakao.buy.experimental

import com.kakao.buy.BaseDomain

class Payment1 extends BaseDomain {
	String note
	Order1 order

	static constraints = {
		note(size: 0..64,)
	}

	static mapping = {
		datasource('experimental')
	}
}

```