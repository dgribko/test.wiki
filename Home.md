Welcome to the test wiki!
USE ВАШЕ_ИМЯ_БД
GO
EXEC sp_changedbowner 'casemap'
GO
ALTER USER operations WITH LOGIN = operations
GO
UPDATE Casemap.GeneralSettings
SET PrimaryBaseAddress = 'https://ВАШ_НОВЫЙ_URL_АДРЕС/'
GO
  
USE ВАШЕ_ИМЯ_БД_sys
EXEC sp_changedbowner 'casemap'
GO
ALTER USER caseProSys WITH LOGIN = caseProSys
GO

select "PrimaryBaseAddress" from "CaseMap"."GeneralSettings" gs;

---- Parameters to run:
declare @host nvarchar(max)
--
---- for example:
select
    @host= 'mytest.test.case.one'
 
declare @hostPattern nvarchar(max) = '%//' + @host +'%'
declare @keysToDelete Table ([Key] nvarchar (100) not null)
 
insert into @keysToDelete
select distinct [Key] from hangfire.hash h
where (h.Field = 'Job' AND h.Value LIKE @hostPattern)
 
delete h
from hangfire.hash h
where h.[Key] IN (SELECT [Key] from @keysToDelete)
 
 
delete j
from hangfire.job j
join hangfire.jobparameter p on p.JobId = j.Id
where
    (j.StateName is null or j.StateName not in ('Succeeded','Failed'))
    and p.Value LIKE @hostPattern
    and p.Name = 'Context'
 
 
delete q
from hangfire.JobQueue q
left join hangfire.Job j on j.Id = q.JobId
where j.Id is null