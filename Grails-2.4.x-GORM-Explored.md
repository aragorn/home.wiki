== Simple Start 1

Payment1 domain class

	package com.kakao.buy.experimental

	import com.kakao.buy.BaseDomain

	class Payment1 extends BaseDomain {
		String note

		static hasMany = [
				orders: Order1,
		]

		static constraints = {
		}

		static mapping = {
			datasource 'experimental'
		}
	}
