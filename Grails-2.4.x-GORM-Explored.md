## 들어가면서

Grails 의 ORM 인 GORM 을 사용하면서 도메인 모델과 물리적인 DB 모델의 연결이 궁금하였다. 단순한 도메인 모델에서 상대적으로 복잡한 도메인 모델까지, 각 경우의 DB 모델을 확인하는 실험을 진행하고자 한다.

* 개발환경
  * Grails 2.4.4, Hibernate 4, mysql-connector-java 5.1.26
    * runtime(':hibernate4:4.3.6.1')
    * runtime 'mysql:mysql-connector-java:5.1.26'
  * JDK 1.8.0_31
  * MariaDB 5.5.24

## Two Domains

### [[GORM : unidirectional many to one relationship]]

여러 Order1 이 하나의 Payment1 으로 연결된다. hasOne, hasMany, belongsTo 연결을 갖지 않고, Order1 의 속성으로 Payment1 개체를 하나 갖는다.

https://grails.github.io/grails-doc/3.0.x/guide/GORM.html#manyToOneAndOneToOne 에서 언급된 Example A 에 해당한다.

----
작성 중

### [[GORM : bidirectional many to one relationship]]


### [[Grails 2.4.x GORM Explored : One-to-one Case2]]

## Simple Start 1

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

Orders1 domain class

	package com.kakao.buy.experimental

	import com.kakao.buy.BaseDomain

	class Order1 extends BaseDomain {

		static constraints = {
		}

		static mapping = {
			datasource 'experimental'
		}
	}

Generated DDL

    create table order1 (
        id bigint not null auto_increment,
        created_at datetime,
        created_by varchar(255),
        modified_at datetime,
        modified_by varchar(255),
        primary key (id)
    ) ENGINE=InnoDB

    create table payment1 (
        id bigint not null auto_increment,
        created_at datetime,
        created_by varchar(255),
        modified_at datetime,
        modified_by varchar(255),
        note varchar(255) not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment1_order1 (
        payment1_orders_id bigint,
        order1_id bigint
    ) ENGINE=InnoDB

    alter table payment1_order1 
        add constraint FK_cgwp5e0nq2a2jido1ptvj4wvf 
        foreign key (order1_id) 
        references order1 (id)

    alter table payment1_order1 
        add constraint FK_gdwx4oscg0s8sfsotdpo75pcd 
        foreign key (payment1_orders_id) 
        references payment1 (id)