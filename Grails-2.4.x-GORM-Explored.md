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