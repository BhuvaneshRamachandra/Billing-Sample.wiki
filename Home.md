Welcome to the Billing-Sample wiki!
insert into principal (principal_id,principal_name,principal_date_created) values 
(898,'Mars','2018-01-01'),(284,'Diversity','2016-01-16'),(482,'Lidl','2019-01-01');

insert into pricing_categories (pricing_category_code,pricing_category_name,pricing_currency,pricing_start_date,pricing_end_date) values 
(1,'Inbound','EUR','2019-12-01','2020-01-15'),(2,'Packing','EUR','2020-01-16','2020-03-20');

insert into item_details(item_id,item_name,description,billable,pricing_category_code,principal_id) values 
('B001','Inbound','Counting and offload','Y',1,898),('B002','Packing','Warehouse Packing','Y',2,482);

insert into invoice_details(invoice_id,item_id,principal_id,invoice_date_time,date_created,invoice_amount) values 
('I001','B001','898','2019-01-16','2019-03-20',1000),('I002','B002','284','2019-12-05','2019-12-01',1000);

DROP TABLE IF EXISTS principal;
DROP TABLE IF EXISTS billable_item;
DROP TABLE IF EXISTS pricing_categories;
 
/*==============================================================*/
/* table: principal                                        */
/*==============================================================*/
CREATE TABLE principal
(
    principal_id  SERIAL PRIMARY KEY,
    principal_name varchar(30) NOT NULL,
    principal_date_created         date not null default now()
);

/*==============================================================*/
/* table: pricing_categories                                        */
/*==============================================================*/
CREATE TABLE pricing_categories
(
    pricing_category_code varchar(5) PRIMARY KEY,
    pricing_category_name varchar(20) NOT NULL,
    pricing_currency  varchar(20) NOT NULL,
    pricing_start_date    date NOT NULL,
    pricing_end_date      date NOT NULL
);

/*==============================================================*/
/* table: item_details                                        */
/*==============================================================*/
CREATE TABLE item_details
(
    item_id  varchar(30) PRIMARY KEY,
    item_name  varchar(30)  NOT NULL,
    description       varchar(100) NOT NULL,
    billable boolean      NOT NULL,
    pricing_category_code  varchar(1)    NOT NULL REFERENCES pricing_categories (pricing_category_code),
    principal_id varchar(30)    NOT NULL REFERENCES principal (principal_id)
);

/*==============================================================*/
/* table: invoice_details                                        */
/*==============================================================*/
CREATE TABLE invoice_details
(
    invoice_id  varchar(30) PRIMARY KEY,
    item_id  varchar(30)  not null REFERENCES item_details (item_id),
    principal_id       varchar(100)  NOT NULL REFERENCES principal (principal_id),
    invoice_date_time timestamp  not null,
    date_created  date not null,
    invoice_amount integer not null
    
);


