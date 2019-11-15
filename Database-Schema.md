# Database Schema :

**Create Table**  blood_donor(

**Primary key** bdid  Int(11),

                 bid  Int (11),
      
                 blood_group  varchar(10),
    
                 last_donate  varchar(20)

)

**Create Table** _hospital_(


**Primary key** hid  int(11),

                     name  varchar(100),

                     email  varchar(100),

                    category varchar(20),

                    service time varchar(20),

                    ref_key varchar(30)


)

**Create Table**  _doctor_(

**Primary key** did int (11),

                       name  varchar(40),
                       email  varchar(100),
                       specialist  varchar(20),
                       service time varchar(20),
                       ref_key varchar(30),
**foreign key**  hid int (11)

)

**Create Table** _security_ (

**Primary key**  sid int(11),

                 name  varchar(100),
                 category varchar(20),
                 email  varchar(20),
                 ref_key varchar(30),

)

**Create Table** _user_(

**Primary key**   uid int(11),

                  fname varchar(20),
                  lname varchar(20),
                  email  varchar(100),
                  en_pass varchar (80),
                  ref_key varchar(30),
                  salt varchar(10).
	              img_url varchar(50),
                  ref_key varchar(30)
)


**Create Table** _postbox_(

**Primary key** pbid int(11)

)


**Create Table** _fire_brigade_(

**Primary key** fid int(11),

                      name  varchar(20),
                      email  varchar(100),
                      ref_key varchar(30)
)




