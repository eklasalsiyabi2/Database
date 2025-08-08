create database Database

use Database

create table Employee(
Fname nvarchar(30) not null,
Lname nvarchar (30),
BDate date ,
Genger bit default 0,

)

create table department (
dName nvarchar (30) not null ,
dLocation varchar (100),
)
 create table project (
 Number int primary key ,
 PLocation varchar (100),
 PName nvarchar (30) not null,
 city varchar (100),
 )
 create table Dependent (
 Dname varchar primary key not null,
 DGenger bit default 0,
 DBDate date ,
 )


 insert into Employee(Fname,Lname,BDate,Genger)
 values ('Eklas' , 'ALsiyabi', '08-09-2002', 'female'),
		('Noor' , 'ALsiyabi', '10-04-2007', 'female'),
		('Ali' , 'ALsiyabi', '13-09-2010', 'male')


 insert into department(dName ,dLocation)
 values ('Enginnering' ,'MEC'),
		('IT' , 'MEC')


 insert into project (Number,PLocation,PName,city)
 values (1 , 'Sultan Qaboos City', 'School development', 'Muscat')
 

insert into Dependent(Dname,DGenger,DBDate)
values ('Ahmed', 'M', '12-07-2017'),
		('Sara', 'F', '10-11-2008')