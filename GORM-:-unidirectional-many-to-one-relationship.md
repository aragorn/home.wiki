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

Order1.groovy
```groovy
package com.kakao.buy.experimental

import com.kakao.buy.BaseDomain

class Order1 extends BaseDomain {
	Integer status

	static constraints = {
	}

	static mapping = {
		datasource 'experimental'
	}
}
```

Domain1IntegrationSpec.groovy
```groovy
package com.kakao.buy.experimental

import grails.test.spock.IntegrationSpec

class Domain1IntegrationSpec extends IntegrationSpec {

	def setup() {
	}

	def cleanup() {
	}

	void "unidirectional many to one"() {
		when:
		Order1 o1= new Order1(status: 100)
		o1.save()

		Payment1 p1 = new Payment1(note: 'first')
		p1.order = o1
		p1.save()

		then:
		Payment1 loaded = Payment1.findByNote('first')
		loaded != null
	}
}

```

Generated DDL
```SQL
    create table order1 (
        id bigint not null auto_increment,
        created_at datetime,
        created_by varchar(255),
        modified_at datetime,
        modified_by varchar(255),
        status integer not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment1 (
        id bigint not null auto_increment,
        created_at datetime,
        created_by varchar(255),
        modified_at datetime,
        modified_by varchar(255),
        note varchar(64) not null,
        order_id bigint not null,
        primary key (id)
    ) ENGINE=InnoDB

    alter table payment1 
        add constraint FK_5jas9jp6oum4b879pj8djrip2 
        foreign key (order_id) 
        references order1 (id)

```